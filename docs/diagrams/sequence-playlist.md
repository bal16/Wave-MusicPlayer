# Sequence Diagram Fitur Playlist dan Favorit (F4)

Kembali ke [Ringkasan Utama](./README.md).

Dokumen ini memodelkan interaksi CRUD playlist, penambahan lagu ke playlist melalui modal dialog, serta *fast-path* pembaruan flag favorit tanpa membangun ulang seluruh daftar lagu.

---

## 1. Sequence Diagram: Buat Playlist dan Tambah Lagu ke Playlist

```mermaid
sequenceDiagram
    actor User as Pengguna
    participant UI as PlaylistOverview / MainContent
    participant Dialog as dialogs.py (Modal)
    participant Ctrl as MainController
    participant PlSvc as PlaylistService
    participant Repo as SqlPlaylistRepository
    participant Bus as EventBus
    participant View as View

    User->>UI: Klik Buat Playlist
    UI->>Dialog: ask_text("Buat Playlist", ...)
    Dialog-->>UI: name (str)
    UI->>Ctrl: handle_create_playlist(name)
    Ctrl->>PlSvc: create_playlist(name)
    PlSvc->>Repo: create(name)
    Repo-->>PlSvc: Playlist
    PlSvc->>Bus: publish("playlist_changed")
    Bus-->>Ctrl: _on_playlist_changed()
    Ctrl->>View: view.after(0, refresh_current_view)
    View-->>User: Daftar playlist terbarui

    User->>UI: Klik Tambah ke Playlist pada SongRow
    UI->>Ctrl: handle_list_playlists()
    Ctrl->>PlSvc: list_playlists()
    PlSvc-->>UI: list[Playlist]
    UI->>Dialog: choose_playlist(parent, playlists, song_title)
    Dialog-->>UI: playlist_id
    UI->>Ctrl: handle_add_to_playlist(playlist_id, song_id)
    Ctrl->>PlSvc: add_song(playlist_id, song_id)
    PlSvc->>Repo: add_song(playlist_id, song_id)
    Repo-->>PlSvc: bool
    PlSvc->>Bus: publish("playlist_changed")
    Bus-->>Ctrl: _on_playlist_changed()
    Ctrl->>View: view.after(0, refresh_current_view)
```

---

## 2. Sequence Diagram: Fast-Path Toggle Favorit

Mengacu pada keputusan arsitektur ADR-0001, perubahan status favorit hanya memperbarui baris `SongRow` terkait dan `PlayerBar` tanpa merender ulang seluruh daftar lagu (kecuali saat filter `favorites_only` sedang aktif).

```mermaid
sequenceDiagram
    actor User as Pengguna
    participant Row as SongRow / PlayerBar
    participant Ctrl as MainController
    participant Lib as LibraryService
    participant Repo as SqlSongRepository
    participant View as View

    User->>Row: Klik ikon hati (toggle favorite)
    Row->>Ctrl: handle_toggle_favorite(song_id)
    Ctrl->>Lib: toggle_favorite(song_id)
    Lib->>Repo: toggle_favorite(song_id)
    Repo->>Repo: Toggle is_favorite & commit SQLite
    Repo-->>Lib: new_state (bool)
    Lib-->>Ctrl: new_state

    Ctrl->>Lib: get_song(song_id)
    Lib-->>Ctrl: updated_song

    alt favorites_only == True dan new_state == False
        Ctrl->>Ctrl: refresh_current_view()
        Ctrl->>View: show_songs(filtered_songs)
    else Jalur Cepat (Fast Path)
        Ctrl->>View: refresh_song_row(updated_song)
        View->>Row: SongRow.refresh(updated_song) & PlayerBar.set_favorite()
    end

    View-->>User: Ikon hati terbarui seketika
```
