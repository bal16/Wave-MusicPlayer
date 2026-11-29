# Activity Diagram Fitur Playback (F3)

Kembali ke [Ringkasan Utama](./README.md).

Dokumen ini memodelkan alur aktivitas fitur **F3 (Audio Playback, Queue, Seek, Shuffle/Repeat, Volume)** dalam tiga sudut pandang:
1. High-Level
2. Detail Frontend
3. Detail Backend

---

## 1. High-Level Activity Diagram

```mermaid
flowchart TD
    Start([Mulai]) --> Pick["Pengguna Memilih Lagu di Tampilan Aktif"]
    Pick --> BuildQueue["Bentuk Antrean Lagu dari Daftar Aktif"]
    BuildQueue --> LoadPlay["Muat File Audio dan Putar via Audio Backend"]
    LoadPlay --> PlayingLoop{Status Pemutaran}

    PlayingLoop -->|Berjalan| UpdateSeek["Perbarui Progress Bar Tiap 1000 ms"]
    UpdateSeek --> PlayingLoop

    PlayingLoop -->|Klik Pause / Play| TogglePlay["Pause atau Resume Audio"]
    TogglePlay --> PlayingLoop

    PlayingLoop -->|Geser Seek / Next / Prev| AdjustPos["Ubah Posisi Lagu atau Pindah Indeks Antrean"]
    AdjustPos --> PlayingLoop

    PlayingLoop -->|Lagu Habis Alami| CheckRepeat{Repeat Aktif?}
    CheckRepeat -->|Ya| Replay["Putar Ulang Lagu Saat Ini"]
    CheckRepeat -->|Tidak| NextWrap["Pindah ke Lagu Berikutnya (Wrap-around)"]
    Replay --> PlayingLoop
    NextWrap --> PlayingLoop

    PlayingLoop -->|Stop / Tutup Aplikasi| StopNode([Selesai])

    classDef terminal fill:#0F172A,stroke:#0F172A,color:#F8FAFC
    classDef process fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A
    classDef decision fill:#FEF3C7,stroke:#B45309,color:#78350F

    class Start,StopNode terminal
    class Pick,BuildQueue,LoadPlay,UpdateSeek,TogglePlay,AdjustPos,Replay,NextWrap process
    class PlayingLoop,CheckRepeat decision
```

---

## 2. Detail Frontend Activity Diagram (`views/`)

Menjelaskan interaksi pengguna pada `SongRow` dan `PlayerBar`, termasuk mekanisme penahanan ticker (`seeking = True`) selama pengguna menekan tombol mouse pada slider seek (`<ButtonPress-1>` hingga `<ButtonRelease-1>`).

```mermaid
flowchart TD
    Start([UI Siap]) --> Action{Aksi Pengguna di UI}

    Action -->|Klik SongRow| RowCb["SongRow.on_select(song_id)"]
    RowCb --> UpdateTrack["View.show_track(song) -> PlayerBar.set_track & Cover Art"]
    UpdateTrack --> HighlightRow["MainContent.set_playing(song_id)"]

    Action -->|Klik Play / Pause| PlayCb["PlayerBar.on_play()"]
    PlayCb --> SyncPlayBtn["View.set_playing(is_playing) -> Ubah Ikon Play/Pause"]

    Action -->|Klik Next / Prev| NavCb["PlayerBar.on_next() / on_prev()"]
    NavCb --> UpdateTrack

    Action -->|Tekan Seek Slider| PressSeek["Set controller.seeking = True"]
    PressSeek --> DragSeek["Geser Slider Tanpa Tertimpa Ticker"]
    DragSeek --> ReleaseSeek["<ButtonRelease-1> -> Set seeking = False & Panggil on_seek(sec)"]

    Action -->|Ubah Volume / Mute| VolCb["PlayerBar.on_volume(level) / on_mute()"]
    VolCb --> SyncMute["View.set_muted(muted)"]

    Action -->|Toggle Shuffle / Repeat| ModeCb["PlayerBar.on_shuffle() / on_repeat()"]
    ModeCb --> SyncMode["PlayerBar.set_shuffle() / set_repeat()"]

    HighlightRow --> ProgressUI["PlayerBar.set_progress(seconds, total)"]
    SyncPlayBtn --> Done([Menunggu Aksi Berikutnya])
    ReleaseSeek --> ProgressUI
    SyncMute --> Done
    SyncMode --> Done
    ProgressUI --> Done

    classDef terminal fill:#0F172A,stroke:#0F172A,color:#F8FAFC
    classDef ui fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A
    classDef decision fill:#FEF3C7,stroke:#B45309,color:#78350F

    class Start,Done terminal
    class RowCb,UpdateTrack,HighlightRow,PlayCb,SyncPlayBtn,NavCb,PressSeek,DragSeek,ReleaseSeek,VolCb,SyncMute,ModeCb,SyncMode,ProgressUI ui
    class Action decision
```

---

## 3. Detail Backend Activity Diagram (`controllers/`, `services/`, `infrastructure/`)

Menjelaskan manajemen antrean di `PlayerService`, logika `prev()` (ulang lagu jika posisi > `3.0` detik), *loop* ticker `1000 ms` di `MainController._tick()`, serta callback `media_end` dari `VlcBackend` / `MiniaudioBackend`.

```mermaid
flowchart TD
    Start([Masuk Backend]) --> Trigger{Jenis Trigger}

    Trigger -->|handle_select_song| GetQueue["_current_songs() dari Active View"]
    GetQueue --> CallPlayQ["PlayerService.play_queue(songs, index)"]
    CallPlayQ --> CheckShuffle{is_shuffled?}
    CheckShuffle -->|Ya| ShuffleQ["Taruh Lagu Terpilih di Index 0, Acak Sisanya"]
    CheckShuffle -->|Tidak| KeepOrder["Pertahankan Urutan Asli"]
    ShuffleQ --> PlayCur["_play_current() -> backend.load() & backend.play()"]
    KeepOrder --> PlayCur
    PlayCur --> EmitTrack["Publish TRACK_CHANGED_EVENT & STATE_CHANGED_EVENT"]
    EmitTrack --> EnsureTick["_ensure_ticker() Mulai Loop _tick() 1000 ms"]

    Trigger -->|Ticker _tick| CheckWin{Window Masih Ada?}
    CheckWin -->|Tidak| StopTick([Hentikan Ticker])
    CheckWin -->|Ya| CheckSeeking{controller.seeking?}
    CheckSeeking -->|Ya| Reschedule["view.after(1000, _tick)"]
    CheckSeeking -->|Tidak| ReadPos["Ambil player.get_pos() & get_duration()"]
    ReadPos --> UpdateView["view.set_progress(pos, total)"]
    UpdateView --> Reschedule

    Trigger -->|handle_prev| CheckPos{pos > 3.0 detik?}
    CheckPos -->|Ya| SeekZero["player.seek(0.0)"]
    CheckPos -->|Tidak| PrevIdx["Mundur Index Antrean (Wrap-around) & _play_current()"]

    Trigger -->|backend media_end| OnEnd["PlayerService._on_media_end()"]
    OnEnd --> IsRep{is_repeating?}
    IsRep -->|Ya| PlayCur
    IsRep -->|Tidak| NextIdx["Majukan Index (Wrap-around) & _play_current()"]

    EnsureTick --> Done([Selesai])
    Reschedule --> Done
    SeekZero --> Done
    PrevIdx --> Done
    NextIdx --> Done

    classDef terminal fill:#0F172A,stroke:#0F172A,color:#F8FAFC
    classDef ctrl fill:#E0E7FF,stroke:#4338CA,color:#312E81
    classDef svc fill:#DCFCE7,stroke:#15803D,color:#14532D
    classDef decision fill:#FEF3C7,stroke:#B45309,color:#78350F

    class Start,StopTick,Done terminal
    class GetQueue,EnsureTick,Reschedule,UpdateView ctrl
    class CallPlayQ,ShuffleQ,KeepOrder,PlayCur,EmitTrack,ReadPos,SeekZero,PrevIdx,OnEnd,NextIdx svc
    class Trigger,CheckShuffle,CheckWin,CheckSeeking,CheckPos,IsRep decision
```
