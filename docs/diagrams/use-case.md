# Use Case Diagram - Wave Music Player

Kembali ke [Ringkasan Utama](./README.md).

Dokumen ini mendefinisikan aktor serta seluruh skenario *use case* yang didukung oleh Wave Music Player berdasarkan ruang lingkup MVP pada `docs/PRD.md` dan implementasi aktual di `controllers/main_controller.py`.

---

## Diagram Use Case

```mermaid
flowchart LR
    User([Pengguna])

    subgraph Boundary["Wave Music Player (Offline Desktop App)"]
        subgraph F1["F1: Add Library"]
            UC_AddFolder([Pilih dan Scan Folder Musik])
        end

        subgraph F2["F2: List Library"]
            UC_List([Lihat Daftar Lagu])
            UC_Search([Cari Lagu berdasarkan Judul / Artis / Album])
            UC_FilterFav([Filter Lagu Favorit])
        end

        subgraph F3["F3: Playback"]
            UC_Play([Putar Lagu dari Antrean Aktif])
            UC_Control([Play / Pause / Next / Previous])
            UC_Seek([Geser Posisi Lagu / Seek])
            UC_Volume([Atur Volume dan Mute])
            UC_Mode([Toggle Shuffle dan Repeat])
        end

        subgraph F4["F4: Playlist dan Favorit"]
            UC_Fav([Toggle Favorit Lagu])
            UC_PlView([Lihat Daftar dan Detail Playlist])
            UC_PlCrud([Buat, Ubah Nama, dan Hapus Playlist])
            UC_PlSong([Tambah dan Hapus Lagu dari Playlist])
        end
    end

    User --> UC_AddFolder
    User --> UC_List
    User --> UC_Search
    User --> UC_FilterFav
    User --> UC_Play
    User --> UC_Control
    User --> UC_Seek
    User --> UC_Volume
    User --> UC_Mode
    User --> UC_Fav
    User --> UC_PlView
    User --> UC_PlCrud
    User --> UC_PlSong

    UC_Search -.->|extend| UC_List
    UC_FilterFav -.->|extend| UC_List
    UC_Play -.->|include| UC_Control

    classDef actor fill:#E2E8F0,stroke:#334155,stroke-width:2px,color:#0F172A
    classDef uc fill:#F8FAFC,stroke:#0F766E,stroke-width:1.5px,color:#134E4A

    class User actor
    class UC_AddFolder,UC_List,UC_Search,UC_FilterFav,UC_Play,UC_Control,UC_Seek,UC_Volume,UC_Mode,UC_Fav,UC_PlView,UC_PlCrud,UC_PlSong uc
```

---

## Ringkasan Skenario Use Case

| ID | Use Case | Handler Utama | Service Terkait |
| --- | --- | --- | --- |
| UC-01 | Pilih dan Scan Folder Musik | `MainController.handle_add_folder` | `LibraryService.scan_folder` |
| UC-02 | Lihat Daftar Lagu | `MainController.refresh_library_view` | `LibraryService.list_songs` |
| UC-03 | Cari Lagu dan Filter Favorit | `MainController.handle_search`, `handle_toggle_favorites_filter` | `LibraryService.list_songs`, `_filter_songs` |
| UC-04 | Putar Lagu dari Antrean Aktif | `MainController.handle_select_song` | `PlayerService.play_queue` |
| UC-05 | Kontrol Pemutaran (Play/Pause/Next/Prev) | `handle_play_pause`, `handle_next`, `handle_prev` | `PlayerService` |
| UC-06 | Seek, Volume, Mute, Shuffle, Repeat | `handle_seek`, `handle_volume`, `handle_mute`, `handle_toggle_shuffle`, `handle_toggle_repeat` | `PlayerService` |
| UC-07 | Toggle Favorit Lagu | `handle_toggle_favorite`, `handle_toggle_current_favorite` | `LibraryService.toggle_favorite` |
| UC-08 | CRUD Playlist | `handle_create_playlist`, `handle_rename_playlist`, `handle_delete_playlist` | `PlaylistService` |
| UC-09 | Kelola Isi Playlist | `handle_add_to_playlist`, `handle_remove_from_playlist`, `handle_select_playlist` | `PlaylistService` |

**Catatan Batasan Ruang Lingkup (`Non-Goals`):** Streaming online, sinkronisasi cloud, akun pengguna, dan penyuntingan tag audio tidak termasuk dalam sistem ini.
