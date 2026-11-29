# Dokumentasi Diagram Sistem Wave Music Player

Dokumen ini berfungsi sebagai **ringkasan utama (highlight)** sekaligus **router navigasi** menuju seluruh diagram arsitektur, use case, struktur kelas, alur aktivitas, dan interaksi sekuensial pada aplikasi **Wave Music Player**.

Seluruh diagram disusun berdasarkan implementasi aktual pada kode sumber (`main.py`, `app/`, `domain/`, `services/`, `controllers/`, `views/`, dan `infrastructure/`).

---

## Peta Navigasi Dokumen (Router)

| Kategori | Cakupan | Dokumen Detail |
| --- | --- | --- |
| Use Case | Aktor pengguna dan seluruh skenario fitur F1 hingga F4 | [use-case.md](./use-case.md) |
| Arsitektur | Diagram highlight, detail frontend (`views/`), dan detail backend (`controllers/`, `services/`, `domain/`, `infrastructure/`) | [architecture.md](./architecture.md) |
| Class Diagram | Versi singkat (antar-layer) dan versi detail (atribut, metode, relasi per layer) | [class-diagram.md](./class-diagram.md) |
| Activity: Library (F1 & F2) | Scan folder audio, deduplikasi, listing, pencarian, dan filter favorit (High-Level, Frontend, Backend) | [activity-library.md](./activity-library.md) |
| Activity: Playback (F3) | Pemutaran antrean, play/pause, seek, next/prev, shuffle/repeat, volume (High-Level, Frontend, Backend) | [activity-playback.md](./activity-playback.md) |
| Activity: Playlist & Favorit (F4) | CRUD playlist, tambah/hapus lagu playlist, toggle favorit (High-Level, Frontend, Backend) | [activity-playlist.md](./activity-playlist.md) |
| Sequence: Library (F1 & F2) | Interaksi scan background thread, TinyTag, repository batch commit, dan EventBus | [sequence-library.md](./sequence-library.md) |
| Sequence: Playback (F3) | Interaksi play queue, ticker progres 1000 ms, seek slider, dan event `media_end` | [sequence-playback.md](./sequence-playback.md) |
| Sequence: Playlist & Favorit (F4) | Interaksi modal dialog, `PlaylistService`, `PLAYLIST_CHANGED_EVENT`, dan fast-path `refresh_song_row` | [sequence-playlist.md](./sequence-playlist.md) |

---

## 1. Highlight Arsitektur Sistem

Wave Music Player menerapkan **Layered Architecture** dengan arah dependensi satu arah menuju layer `domain/`. `app/container.py` berperan sebagai *composition root* yang merakit implementasi konkret dari `infrastructure/` ke dalam `services/` dan `controllers/`.

```mermaid
flowchart TB
    User([Pengguna Desktop])

    subgraph Presentation["Presentation Layer"]
        View["View (CustomTkinter)"]
    end

    subgraph Orchestration["Orchestration Layer"]
        Controller["MainController"]
    end

    subgraph Application["Application Layer"]
        LibSvc["LibraryService"]
        PlaySvc["PlayerService"]
        PlSvc["PlaylistService"]
    end

    subgraph Domain["Domain Layer"]
        Entities["Entities: Song, Playlist, SongDraft"]
        Contracts["Contracts: Repositories, PlayerBackend, AudioTagger, EventBus"]
    end

    subgraph Infrastructure["Infrastructure Layer"]
        SQLRepo["SqlSongRepository & SqlPlaylistRepository"]
        Tagger["TinyTagAudioTagger"]
        Audio["VlcBackend / MiniaudioBackend"]
        DB[(SQLite: data/app.db)]
    end

    User -->|Interaksi UI| View
    View -->|Callbacks| Controller
    Controller -->|Delegasi Use Case| LibSvc
    Controller -->|Delegasi Use Case| PlaySvc
    Controller -->|Delegasi Use Case| PlSvc

    LibSvc --> Contracts
    PlaySvc --> Contracts
    PlSvc --> Contracts
    LibSvc --> Entities
    PlaySvc --> Entities
    PlSvc --> Entities

    SQLRepo -.->|implements| Contracts
    Tagger -.->|implements| Contracts
    Audio -.->|implements| Contracts
    SQLRepo --> DB

    classDef actor fill:#E2E8F0,stroke:#334155,stroke-width:2px,color:#0F172A
    classDef ui fill:#DBEAFE,stroke:#1D4ED8,stroke-width:2px,color:#1E3A8A
    classDef ctrl fill:#E0E7FF,stroke:#4338CA,stroke-width:2px,color:#312E81
    classDef svc fill:#DCFCE7,stroke:#15803D,stroke-width:2px,color:#14532D
    classDef dom fill:#FEF3C7,stroke:#B45309,stroke-width:2px,color:#78350F
    classDef infra fill:#F1F5F9,stroke:#475569,stroke-width:2px,color:#0F172A

    class User actor
    class View ui
    class Controller ctrl
    class LibSvc,PlaySvc,PlSvc svc
    class Entities,Contracts dom
    class SQLRepo,Tagger,Audio,DB infra
```

Lihat detail lengkap frontend dan backend pada [architecture.md](./architecture.md).

---

## 2. Highlight Use Case

Sistem memiliki satu aktor utama (**Pengguna**) yang berinteraksi secara lokal dan offline untuk mengelola pustaka musik, memutar lagu, dan mengatur playlist.

```mermaid
flowchart LR
    User([Pengguna])

    subgraph WaveSystem["Wave Music Player"]
        UC1([F1: Tambah Folder Musik])
        UC2([F2: Lihat, Cari, dan Filter Library])
        UC3([F3: Putar dan Kontrol Audio])
        UC4([F4: Kelola Favorit dan Playlist])
    end

    User --> UC1
    User --> UC2
    User --> UC3
    User --> UC4

    classDef actor fill:#E2E8F0,stroke:#334155,stroke-width:2px,color:#0F172A
    classDef uc fill:#F8FAFC,stroke:#0F766E,stroke-width:2px,color:#134E4A

    class User actor
    class UC1,UC2,UC3,UC4 uc
```

Lihat rincian seluruh sub-use case dan spesifikasi skenario pada [use-case.md](./use-case.md).

---

## 3. Highlight Class Diagram (Ringkas)

Diagram kelas ringkas ini menampilkan relasi inti antar-komponen tanpa detail atribut internal.

```mermaid
classDiagram
    class View {
        +show_songs(songs)
        +show_playlists(playlists)
        +show_track(song)
        +set_progress(seconds, total)
    }

    class MainController {
        +current_view: str
        +handle_add_folder(folder_path)
        +handle_select_song(song_id)
        +handle_toggle_favorite(song_id)
        +handle_create_playlist(name)
    }

    class LibraryService {
        +scan_folder(folder_path, progress) int
        +list_songs(query, favorites_only) list~Song~
        +toggle_favorite(song_id) bool
    }

    class PlayerService {
        +play_queue(songs, index) Song
        +play_pause() bool
        +next() Song
        +seek(seconds) float
    }

    class PlaylistService {
        +create_playlist(name, description) Playlist
        +add_song(playlist_id, song_id) bool
        +songs_in_playlist(playlist_id) list~Song~
    }

    class SongRepository {
        <<interface>>
    }
    class PlaylistRepository {
        <<interface>>
    }
    class PlayerBackend {
        <<interface>>
    }
    class AudioTagger {
        <<interface>>
    }

    View <--> MainController : callbacks & render
    MainController --> LibraryService
    MainController --> PlayerService
    MainController --> PlaylistService
    LibraryService --> SongRepository
    LibraryService --> AudioTagger
    PlayerService --> PlayerBackend
    PlaylistService --> PlaylistRepository
```

Lihat versi detail lengkap per layer pada [class-diagram.md](./class-diagram.md).

---

## 4. Highlight Activity Diagram

Alur aktivitas utama aplikasi dari proses startup, pemindaian pustaka, hingga pemutaran dan pengelolaan playlist.

```mermaid
flowchart TD
    Start([Mulai Aplikasi]) --> Init["Inisialisasi DB, View, Container, dan Controller"]
    Init --> LoadLib["Muat Daftar Lagu dari SQLite"]
    LoadLib --> Idle{Aksi Pengguna}

    Idle -->|Tambah Folder| Scan["Scan Folder di Worker Thread + TinyTag"]
    Scan --> SaveDB["Simpan Lagu Baru ke SQLite + Publish library_changed"]
    SaveDB --> RefreshUI["Perbarui Tampilan Daftar Lagu"]
    RefreshUI --> Idle

    Idle -->|Pilih Lagu| Play["Bentuk Antrean + Putar via PlayerBackend"]
    Play --> Tick["Ticker 1000 ms Perbarui Seek Bar"]
    Tick -->|Lagu Selesai| AutoNext["Putar Lagu Berikutnya (Wrap-around)"]
    AutoNext --> Tick
    Tick -->|Selesai / Stop| Idle

    Idle -->|Kelola Playlist / Favorit| Mutate["Perbarui Data via Service + Publish Event"]
    Mutate --> RefreshUI

    Idle -->|Tutup Aplikasi| Shutdown["Hentikan Ticker, Tutup Backend, Destroy View"]
    Shutdown --> Stop([Selesai])

    classDef terminal fill:#0F172A,stroke:#0F172A,color:#F8FAFC
    classDef process fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A
    classDef decision fill:#FEF3C7,stroke:#B45309,color:#78350F

    class Start,Stop terminal
    class Init,LoadLib,Scan,SaveDB,RefreshUI,Play,Tick,AutoNext,Mutate,Shutdown process
    class Idle decision
```

Detail Activity Diagram (masing-masing terdiri dari **High-Level**, **Detail Frontend**, dan **Detail Backend**) tersedia pada:
- [activity-library.md](./activity-library.md)
- [activity-playback.md](./activity-playback.md)
- [activity-playlist.md](./activity-playlist.md)

---

## 5. Highlight Sequence Diagram

Gambaran umum komunikasi lintas layer mulai dari aksi pengguna di `View`, orkestrasi `MainController`, eksekusi `Service`, hingga persistensi atau pemutaran audio dan pembaruan UI melalui `EventBus`.

```mermaid
sequenceDiagram
    actor User as Pengguna
    participant View as View (CustomTkinter)
    participant Ctrl as MainController
    participant Svc as Service Layer
    participant Infra as Infrastructure (Repo / Backend)
    participant Bus as EventBus

    User->>View: Lakukan aksi (klik lagu / tambah folder / ubah playlist)
    View->>Ctrl: Panggil handler callback (handle_*)
    Ctrl->>Svc: Jalankan use case bisnis

    alt Operasi Persistensi / Scan
        Svc->>Infra: Baca tag audio / Query atau Commit SQLite
        Infra-->>Svc: Hasil data / jumlah entri
        Svc->>Bus: publish(event_name)
        Bus-->>Ctrl: Notifikasi listener (_on_*_changed)
        Ctrl->>View: view.after(0, refresh_current_view)
    else Operasi Pemutaran Audio
        Svc->>Infra: load(file_path) dan play()
        Svc->>Svc: _publish(track_changed / state_changed)
        Svc-->>Ctrl: Callback _on_track_changed / _on_player_state
        Ctrl->>View: show_track() / set_playing() + _ensure_ticker()
    end

    View-->>User: Tampilan UI terbarui
```

Detail Sequence Diagram per fitur tersedia pada:
- [sequence-library.md](./sequence-library.md)
- [sequence-playback.md](./sequence-playback.md)
- [sequence-playlist.md](./sequence-playlist.md)
