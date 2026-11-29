# Architecture Diagram - Wave Music Player

Kembali ke [Ringkasan Utama](./README.md).

Dokumen ini memisahkan arsitektur Wave Music Player ke dalam tiga sudut pandang:
1. **Highlight Arsitektur** (gambaran lintas layer dan *composition root*).
2. **Detail Frontend** (struktur widget `views/` dan mekanisme *callback* UI).
3. **Detail Backend** (orkestrasi `controllers/`, logika `services/`, kontrak `domain/`, dan adaptor `infrastructure/`).

---

## 1. Architecture Highlight

`main.py` bertindak sebagai titik masuk aplikasi yang menyiapkan logging (`loguru`), menginisialisasi SQLite melalui `init_db()`, membuat `View`, merakit dependensi melalui `build_container()`, lalu mengikat `MainController` ke `View`.

```mermaid
flowchart TB
    Entry["main.py (Bootstrap & Mainloop)"]
    Container["app/container.py (Composition Root)"]

    subgraph Layers["Arsitektur Berlapis"]
        Views["views/ (CustomTkinter UI)"]
        Ctrl["controllers/ (MainController)"]
        Svcs["services/ (Library, Player, Playlist)"]
        Dom["domain/ (Entities, Interfaces, EventBus)"]
        Infra["infrastructure/ (SQLModel, TinyTag, VLC, Miniaudio)"]
    end

    Entry --> Container
    Entry --> Views
    Entry --> Ctrl
    Container --> Svcs
    Container --> Infra
    Container --> Dom

    Views -->|Callbacks| Ctrl
    Ctrl -->|Command & Query| Svcs
    Svcs -->|Contract & Events| Dom
    Infra -.->|Implements| Dom

    classDef entry fill:#F1F5F9,stroke:#334155,stroke-width:2px,color:#0F172A
    classDef ui fill:#DBEAFE,stroke:#1D4ED8,stroke-width:2px,color:#1E3A8A
    classDef ctrl fill:#E0E7FF,stroke:#4338CA,stroke-width:2px,color:#312E81
    classDef svc fill:#DCFCE7,stroke:#15803D,stroke-width:2px,color:#14532D
    classDef dom fill:#FEF3C7,stroke:#B45309,stroke-width:2px,color:#78350F
    classDef infra fill:#E2E8F0,stroke:#475569,stroke-width:2px,color:#0F172A

    class Entry,Container entry
    class Views ui
    class Ctrl ctrl
    class Svcs svc
    class Dom dom
    class Infra infra
```

---

## 2. Detail Frontend (`views/`)

Layer frontend sepenuhnya terisolasi dari `services/` maupun `infrastructure/`. `View` (`views/window.py`) menyusun tata letak grid 2x2 dan meneruskan aksi pengguna melalui *callable hooks* (`on_*`) ke `MainController`. Seluruh token warna, tipografi, dan ikon bersumber dari `views/theme.py` dan `views/icons.py`.

```mermaid
flowchart TB
    subgraph Root["View (views/window.py - ctk.CTk)"]
        direction TB
        Grid["Grid 2x2: Sidebar (Col 0) | Content Area (Col 1) | PlayerBar (Row 1)"]
    end

    subgraph PrimaryWidgets["Komponen Utama"]
        Sidebar["Sidebar (views/widgets/sidebar.py)<br/>on_add_folder, on_navigate"]
        MainContent["MainContent (views/widgets/main_content.py)<br/>MAX_VISIBLE_ROWS=300, SEARCH_DEBOUNCE_MS=200"]
        PlaylistOverview["PlaylistOverview (views/widgets/playlist_overview.py)<br/>on_select, on_create, on_rename, on_delete"]
        PlayerBar["PlayerBar (views/widgets/player_bar.py)<br/>on_play, on_next, on_prev, on_seek, on_volume, on_mute, on_shuffle, on_repeat"]
    end

    subgraph SubWidgets["Sub-Komponen & Dialog Modal"]
        SongRow["SongRow (views/widgets/song_row.py)"]
        Dialogs["dialogs.py: ask_text, choose_playlist, confirm"]
        ScanDialog["ScanDialog (views/widgets/scan_dialog.py)"]
        Splash["SplashScreen & Tooltip"]
        ScrollHelper["scroll_helper.py (Mousewheel & Keyboard)"]
    end

    subgraph Assets["Sistem Desain & Ikon"]
        Theme["views/theme.py (Colors, Fonts, Spacing, format_duration)"]
        Icons["views/icons.py & IconManager (assets/icons)"]
    end

    Root --> Sidebar
    Root --> MainContent
    Root --> PlaylistOverview
    Root --> PlayerBar
    Root --> ScanDialog
    Root --> Splash

    MainContent --> SongRow
    MainContent --> ScrollHelper
    PlaylistOverview --> Dialogs
    MainContent --> Dialogs

    PrimaryWidgets --> Theme
    PrimaryWidgets --> Icons
    SubWidgets --> Theme

    classDef root fill:#1E3A8A,stroke:#1D4ED8,stroke-width:2px,color:#FFFFFF
    classDef widget fill:#DBEAFE,stroke:#2563EB,stroke-width:1.5px,color:#1E3A8A
    classDef sub fill:#EFF6FF,stroke:#60A5FA,stroke-width:1.5px,color:#1E40AF
    classDef asset fill:#F1F5F9,stroke:#64748B,stroke-width:1.5px,color:#0F172A

    class Root,Grid root
    class Sidebar,MainContent,PlaylistOverview,PlayerBar widget
    class SongRow,Dialogs,ScanDialog,Splash,ScrollHelper sub
    class Theme,Icons asset
```

---

## 3. Detail Backend (`controllers/`, `services/`, `domain/`, `infrastructure/`)

Backend menangani orkestrasi state UI, pemrosesan bisnis, eksekusi *background thread* saat pemindaian folder, serta abstraksi persistensi dan audio backend.

```mermaid
flowchart TB
    subgraph Orchestration["Orchestration (controllers/)"]
        MainCtrl["MainController<br/>State: current_view, current_playlist_id, search_query, favorites_only, seeking<br/>Ticker: _tick (1000 ms) via view.after"]
    end

    subgraph Services["Application Services (services/)"]
        LibSvc["LibraryService<br/>scan_folder (two-pass os.walk), list_songs, get_cover, toggle_favorite"]
        PlaySvc["PlayerService<br/>play_queue, play_pause, next, prev, seek, shuffle, repeat"]
        PlSvc["PlaylistService<br/>create, rename, delete, add_song, remove_song, songs_in_playlist"]
    end

    subgraph Domain["Domain Contracts & Bus (domain/)"]
        Bus["EventBus<br/>library_changed, playlist_changed"]
        Contracts["ABCs & Protocols<br/>SongRepository, PlaylistRepository, PlayerBackend, AudioTagger, CoverArtReader"]
    end

    subgraph Infra["Infrastructure Adapters (infrastructure/)"]
        SqlSong["SqlSongRepository"]
        SqlPl["SqlPlaylistRepository"]
        TinyTag["TinyTagAudioTagger (.mp3, .flac)"]
        VLC["VlcBackend (Primary, libvlc 3.x)"]
        Mini["MiniaudioBackend (Fallback)"]
        Probe["probe.py (Subprocess Backend Check)"]
        SQLite[(SQLite: data/app.db<br/>song, playlist, playlistsonglink)]
    end

    MainCtrl --> LibSvc
    MainCtrl --> PlaySvc
    MainCtrl --> PlSvc

    LibSvc --> Contracts
    LibSvc --> Bus
    PlSvc --> Contracts
    PlSvc --> Bus
    PlaySvc --> Contracts
    PlaySvc -.->|track_changed, state_changed| MainCtrl
    Bus -.->|notify| MainCtrl

    SqlSong -.->|implements| Contracts
    SqlPl -.->|implements| Contracts
    TinyTag -.->|implements| Contracts
    VLC -.->|implements| Contracts
    Mini -.->|implements| Contracts

    Probe --> VLC
    Probe --> Mini
    SqlSong --> SQLite
    SqlPl --> SQLite

    classDef ctrl fill:#E0E7FF,stroke:#4338CA,stroke-width:2px,color:#312E81
    classDef svc fill:#DCFCE7,stroke:#15803D,stroke-width:2px,color:#14532D
    classDef dom fill:#FEF3C7,stroke:#B45309,stroke-width:2px,color:#78350F
    classDef infra fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A

    class MainCtrl ctrl
    class LibSvc,PlaySvc,PlSvc svc
    class Bus,Contracts dom
    class SqlSong,SqlPl,TinyTag,VLC,Mini,Probe,SQLite infra
```
