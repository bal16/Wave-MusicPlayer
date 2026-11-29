# Sequence Diagram Fitur Playback (F3)

Kembali ke [Ringkasan Utama](./README.md).

Dokumen ini memodelkan urutan interaksi pemutaran lagu, pembaruan progres oleh ticker, *seek*, serta transisi otomatis saat lagu selesai (`media_end`).

---

## 1. Sequence Diagram: Pilih Lagu, Ticker, dan Seek

```mermaid
sequenceDiagram
    actor User as Pengguna
    participant Row as SongRow
    participant Bar as PlayerBar
    participant View as View
    participant Ctrl as MainController
    participant Player as PlayerService
    participant Backend as PlayerBackend (VLC/Miniaudio)

    User->>Row: Klik lagu
    Row->>Ctrl: handle_select_song(song_id)
    Ctrl->>Ctrl: Ambil _current_songs() & cari index
    Ctrl->>Player: play_queue(songs, index)
    Player->>Player: Salin antrean (acak jika is_shuffled)
    Player->>Backend: load(song.file_path)
    Player->>Backend: play()
    Player->>Ctrl: Emit "track_changed" & "state_changed"
    Ctrl->>View: show_track(song) & set_playing(True)
    View->>Bar: set_track(song), set_cover(cover_bytes)
    Ctrl->>Ctrl: _ensure_ticker() mulai loop 1000 ms

    loop Setiap 1000 ms selama window aktif
        Ctrl->>Ctrl: Periksa seeking == False
        Ctrl->>Player: get_pos() & get_duration()
        Player->>Backend: get_pos() & get_duration()
        Backend-->>Player: seconds, total
        Ctrl->>View: set_progress(seconds, total)
        View->>Bar: set_progress(seconds, total)
    end

    User->>Bar: Tekan & geser seek slider
    Bar->>Ctrl: Set seeking = True (<ButtonPress-1>)
    User->>Bar: Lepas slider (<ButtonRelease-1>)
    Bar->>Ctrl: Set seeking = False & handle_seek(seconds)
    Ctrl->>Player: seek(seconds)
    Player->>Backend: seek(seconds)
```

---

## 2. Sequence Diagram: Lagu Selesai Alami (`media_end`) dan Auto-Next

```mermaid
sequenceDiagram
    participant Backend as PlayerBackend
    participant Player as PlayerService
    participant Ctrl as MainController
    participant View as View

    Backend->>Player: Invoke callback _on_media_end()
    alt is_repeating == True
        Player->>Player: Pertahankan index saat ini
    else is_repeating == False
        Player->>Player: Majukan index (wrap-around ke 0 di akhir antrean)
    end

    Player->>Backend: load(next_song.file_path)
    Player->>Backend: play()
    Player->>Ctrl: Emit "track_changed" (_on_track_changed)
    Ctrl->>View: view.after(0, _show_track_safe, next_song)
    View->>View: show_track(next_song) & highlight SongRow aktif
```
