# Activity Diagram Fitur Playlist dan Favorit (F4)

Kembali ke [Ringkasan Utama](./README.md).

Dokumen ini memodelkan alur aktivitas fitur **F4 (Playlist CRUD, Penambahan/Penghapusan Lagu Playlist, dan Toggle Favorit)** dalam tiga sudut pandang:
1. High-Level
2. Detail Frontend
3. Detail Backend

---

## 1. High-Level Activity Diagram

```mermaid
flowchart TD
    Start([Mulai]) --> Choice{Aksi Playlist / Favorit}

    Choice -->|Toggle Favorit| ToggleFav["Ubah Status is_favorite Lagu di SQLite"]
    ToggleFav --> FastUI["Perbarui Baris Lagu & PlayerBar Tanpa Rebuild List"]

    Choice -->|Buat / Ubah / Hapus Playlist| DialogInput["Input Nama atau Konfirmasi via Modal Dialog"]
    DialogInput --> ValidInput{Dikonfirmasi?}
    ValidInput -->|Tidak| EndNode([Selesai])
    ValidInput -->|Ya| MutatePl["Simpan Perubahan Playlist di SQLite"]
    MutatePl --> EmitPl["Publish playlist_changed Event"]

    Choice -->|Tambah / Hapus Lagu Playlist| MutateLink["Tambah atau Hapus Relasi PlaylistSongLink"]
    MutateLink --> EmitPl

    EmitPl --> RefreshPl["Perbarui Tampilan Playlist / Detail Playlist"]
    FastUI --> EndNode
    RefreshPl --> EndNode

    classDef terminal fill:#0F172A,stroke:#0F172A,color:#F8FAFC
    classDef process fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A
    classDef decision fill:#FEF3C7,stroke:#B45309,color:#78350F

    class Start,EndNode terminal
    class ToggleFav,FastUI,DialogInput,MutatePl,EmitPl,MutateLink,RefreshPl process
    class Choice,ValidInput decision
```

---

## 2. Detail Frontend Activity Diagram (`views/`)

Menjelaskan penggunaan modal dialog (`ask_text`, `choose_playlist`, `confirm` pada `views/widgets/dialogs.py`) yang hanya mengembalikan nilai ke widget pemanggil tanpa mengakses service secara langsung, serta jalur cepat `refresh_song_row` untuk favorit.

```mermaid
flowchart TD
    Start([UI Aktif]) --> UIAct{Aksi Pengguna}

    UIAct -->|Klik Tombol Hati di SongRow / PlayerBar| FavCb["Panggil on_favorite(song_id)"]
    FavCb --> FastRefresh["View.refresh_song_row(song) -> SongRow.refresh() & PlayerBar.set_favorite()"]

    UIAct -->|Klik Buat Playlist| AskNew["dialogs.ask_text('Buat Playlist')"]
    AskNew --> NewOk{Nama Diisi?}
    NewOk -->|Ya| CbCreate["PlaylistOverview.on_create(name)"]
    NewOk -->|Tidak| Done([Selesai])

    UIAct -->|Klik Rename Playlist| AskRen["dialogs.ask_text('Ubah Nama', initial)"]
    AskRen --> RenOk{Nama Baru Valid?}
    RenOk -->|Ya| CbRen["PlaylistOverview.on_rename(id, name)"]
    RenOk -->|Tidak| Done

    UIAct -->|Klik Hapus Playlist| AskDel["dialogs.confirm('Hapus Playlist?')"]
    AskDel --> DelOk{Konfirmasi Ya?}
    DelOk -->|Ya| CbDel["PlaylistOverview.on_delete(id)"]
    DelOk -->|Tidak| Done

    UIAct -->|Klik Tambah ke Playlist pada SongRow| ChoosePl["dialogs.choose_playlist(playlists, song_title)"]
    ChoosePl --> PlChosen{Playlist Dipilih?}
    PlChosen -->|Ya| CbAddSong["MainContent.on_add_to_playlist(playlist_id, song_id)"]
    PlChosen -->|Tidak| Done

    UIAct -->|Klik Hapus dari Playlist| CbRemSong["MainContent.on_remove_from_playlist(playlist_id, song_id)"]

    CbCreate --> ReRender["View.show_playlists() / show_playlist_songs()"]
    CbRen --> ReRender
    CbDel --> ReRender
    CbAddSong --> ReRender
    CbRemSong --> ReRender
    FastRefresh --> Done
    ReRender --> Done

    classDef terminal fill:#0F172A,stroke:#0F172A,color:#F8FAFC
    classDef ui fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A
    classDef decision fill:#FEF3C7,stroke:#B45309,color:#78350F

    class Start,Done terminal
    class FavCb,FastRefresh,AskNew,CbCreate,AskRen,CbRen,AskDel,CbDel,ChoosePl,CbAddSong,CbRemSong,ReRender ui
    class UIAct,NewOk,RenOk,DelOk,PlChosen decision
```

---

## 3. Detail Backend Activity Diagram (`controllers/`, `services/`, `infrastructure/`)

Menjelaskan bagaimana `MainController` memisahkan jalur cepat favorit dari mutasi playlist, serta bagaimana `PlaylistService` memublikasikan `PLAYLIST_CHANGED_EVENT` setelah transaksi SQLite selesai.

```mermaid
flowchart TD
    Start([Masuk Backend]) --> Op{Jenis Handler}

    Op -->|handle_toggle_favorite| SvcFav["LibraryService.toggle_favorite(song_id)"]
    SvcFav --> RepoFav["SqlSongRepository.toggle_favorite(song_id) -> Toggle & Commit"]
    RepoFav --> FetchSong["LibraryService.get_song(song_id)"]
    FetchSong --> CheckFilter{favorites_only Aktif & Batal Favorit?}
    CheckFilter -->|Ya| FullRefresh["refresh_current_view()"]
    CheckFilter -->|Tidak| RowRefresh["view.refresh_song_row(song)"]

    Op -->|handle_create / rename / delete_playlist| SvcPl["PlaylistService.create / rename / delete_playlist()"]
    SvcPl --> RepoPl["SqlPlaylistRepository Operasi + Commit (CASCADE Link saat Delete)"]
    RepoPl --> PubPl["EventBus.publish(PLAYLIST_CHANGED_EVENT)"]

    Op -->|handle_add / remove_from_playlist| SvcLink["PlaylistService.add_song / remove_song()"]
    SvcLink --> RepoLink["SqlPlaylistRepository Kelola PlaylistSongLink & Commit"]
    RepoLink --> PubPl

    PubPl --> OnPlChanged["MainController._on_playlist_changed -> view.after(0, refresh_current_view)"]
    OnPlChanged --> CheckView{current_view?}
    CheckView -->|VIEW_PLAYLISTS| ShowPls["view.show_playlists(playlists)"]
    CheckView -->|VIEW_PLAYLIST_DETAIL| ShowDetail["view.show_playlist_songs(playlist, songs)"]
    CheckView -->|VIEW_LIBRARY| EndNode([Selesai])

    RowRefresh --> EndNode
    FullRefresh --> EndNode
    ShowPls --> EndNode
    ShowDetail --> EndNode

    classDef terminal fill:#0F172A,stroke:#0F172A,color:#F8FAFC
    classDef ctrl fill:#E0E7FF,stroke:#4338CA,color:#312E81
    classDef svc fill:#DCFCE7,stroke:#15803D,color:#14532D
    classDef infra fill:#F1F5F9,stroke:#475569,color:#0F172A
    classDef decision fill:#FEF3C7,stroke:#B45309,color:#78350F

    class Start,EndNode terminal
    class FetchSong,FullRefresh,RowRefresh,OnPlChanged,ShowPls,ShowDetail ctrl
    class SvcFav,SvcPl,PubPl,SvcLink svc
    class RepoFav,RepoPl,RepoLink infra
    class Op,CheckFilter,CheckView decision
```
