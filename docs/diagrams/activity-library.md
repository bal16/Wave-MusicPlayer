# Activity Diagram Fitur Library (F1 & F2)

Kembali ke [Ringkasan Utama](./README.md).

Dokumen ini memodelkan alur aktivitas untuk fitur **F1 (Add Library / Scan Folder)** dan **F2 (List Library, Search, & Filter)** dalam tiga sudut pandang:
1. High-Level
2. Detail Frontend
3. Detail Backend

---

## 1. High-Level Activity Diagram

```mermaid
flowchart TD
    Start([Mulai]) --> Choice{Aksi Library}

    Choice -->|Tambah Folder| PickFolder["Pilih Folder Musik dari File Dialog"]
    PickFolder --> ValidDir{Folder Dipilih?}
    ValidDir -->|Tidak| EndNode([Selesai])
    ValidDir -->|Ya| ScanBG["Scan Rekursif di Worker Thread"]
    ScanBG --> ParseTag["Baca Metadata .mp3 / .flac via TinyTag"]
    ParseTag --> Deduplicate["Deduplikasi dan Simpan Batch ke SQLite"]
    Deduplicate --> EmitEvent["Publish library_changed Event"]
    EmitEvent --> RenderList["Perbarui Daftar Lagu di UI"]

    Choice -->|Cari / Filter| FilterInput["Ketik Query atau Toggle Filter Favorit"]
    FilterInput --> QueryDB["Ambil Daftar Lagu Terfilter"]
    QueryDB --> RenderList

    RenderList --> EndNode

    classDef terminal fill:#0F172A,stroke:#0F172A,color:#F8FAFC
    classDef process fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A
    classDef decision fill:#FEF3C7,stroke:#B45309,color:#78350F

    class Start,EndNode terminal
    class PickFolder,ScanBG,ParseTag,Deduplicate,EmitEvent,RenderList,FilterInput,QueryDB process
    class Choice,ValidDir decision
```

---

## 2. Detail Frontend Activity Diagram (`views/`)

Menjelaskan interaksi pengguna pada `Sidebar`, `ScanDialog`, dan `MainContent` (termasuk mekanisme *search debounce* `200 ms`, *chunked rendering* di atas `80` baris, serta batas `MAX_VISIBLE_ROWS = 300`).

```mermaid
flowchart TD
    Start([Mulai di UI]) --> UIAction{Interaksi Widget}

    UIAction -->|Klik Add Folder| OpenDialog["Sidebar.open_add_music_window()"]
    OpenDialog --> HasPath{Path Terpilih?}
    HasPath -->|Batal| Done([Selesai])
    HasPath -->|Ada| CbAdd["Panggil on_add_folder(folder_path)"]
    CbAdd --> ShowScan["View.show_scan_started() -> ScanDialog"]
    ShowScan --> UpdateProg["View.show_scan_progress(done, total)"]
    UpdateProg --> ScanDone{Scan Berhasil?}
    ScanDone -->|Ya| ShowFinish["ScanDialog.show_finished(added)"]
    ScanDone -->|Gagal| ShowFail["ScanDialog.show_failed(error)"]

    UIAction -->|Ketik Search Bar| Debounce["MainContent Tunggu Debounce 200 ms"]
    Debounce --> CbSearch["Panggil on_search(query)"]

    UIAction -->|Klik Filter Favorit| CbFavFilter["Panggil on_toggle_favorites_filter()"]

    ShowFinish --> ReceiveSongs["View.show_songs(songs)"]
    CbSearch --> ReceiveSongs
    CbFavFilter --> ReceiveSongs

    ReceiveSongs --> CheckCount{Jumlah Lagu > 80?}
    CheckCount -->|Tidak| RenderDirect["Render SongRow Langsung"]
    CheckCount -->|Ya| RenderChunk["MainContent._render_chunked (40 baris/chunk, maks 300 baris)"]
    RenderDirect --> Done
    RenderChunk --> Done
    ShowFail --> Done

    classDef terminal fill:#0F172A,stroke:#0F172A,color:#F8FAFC
    classDef ui fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A
    classDef decision fill:#FEF3C7,stroke:#B45309,color:#78350F

    class Start,Done terminal
    class OpenDialog,CbAdd,ShowScan,UpdateProg,ShowFinish,ShowFail,Debounce,CbSearch,CbFavFilter,ReceiveSongs,RenderDirect,RenderChunk ui
    class UIAction,HasPath,ScanDone,CheckCount decision
```

---

## 3. Detail Backend Activity Diagram (`controllers/`, `services/`, `infrastructure/`)

Menjelaskan pengamanan *re-entry* di `MainController`, dua fase `os.walk` pada `LibraryService.scan_folder`, pembacaan tag `TinyTagAudioTagger`, deduplikasi `file_path` di `SqlSongRepository`, dan marshaling kembali ke main thread UI.

```mermaid
flowchart TD
    Start([Masuk Backend]) --> Entry{Handler Dipanggil}

    Entry -->|handle_add_folder| CheckScan{Sedang _scanning?}
    CheckScan -->|Ya| Ignore([Abaikan Re-entry])
    CheckScan -->|Tidak| SetFlag["Set _scanning = True & Spawn Daemon Thread"]
    SetFlag --> ValidateDir{Direktori Valid?}
    ValidateDir -->|Tidak| RaiseErr["Log Error -> view.after(0, show_scan_failed)"]
    ValidateDir -->|Ya| WalkPass1["Pass 1: os.walk Kumpulkan Path .mp3 / .flac"]
    WalkPass1 --> LoopFiles["Pass 2: Iterasi File & TinyTagAudioTagger.read()"]
    LoopFiles --> ReportProg["Callback progress(done, total) -> view.after(0, ...)"]
    ReportProg --> BatchAdd["SqlSongRepository.add_all(drafts)"]
    BatchAdd --> Dedup["Cek file_path Ter-normalisasi di SQLite & Batch Commit"]
    Dedup --> CheckAdded{added > 0?}
    CheckAdded -->|Ya| PublishBus["EventBus.publish(LIBRARY_CHANGED_EVENT)"]
    CheckAdded -->|Tidak| FinishScan["view.after(0, show_scan_finished)"]
    PublishBus --> OnLibChanged["_on_library_changed -> view.after(0, refresh_current_view)"]
    OnLibChanged --> FinishScan
    FinishScan --> ResetFlag["Reset _scanning = False"]
    RaiseErr --> ResetFlag

    Entry -->|handle_search / filter| UpdateState["Update search_query / favorites_only"]
    UpdateState --> QueryRepo["LibraryService.list_songs(query, favorites_only)"]
    QueryRepo --> SqlSelect["SELECT song WHERE title/artist/album LIKE query ORDER BY added_at DESC"]
    SqlSelect --> PushUI["view.show_songs(songs)"]

    ResetFlag --> EndNode([Selesai])
    PushUI --> EndNode

    classDef terminal fill:#0F172A,stroke:#0F172A,color:#F8FAFC
    classDef ctrl fill:#E0E7FF,stroke:#4338CA,color:#312E81
    classDef svc fill:#DCFCE7,stroke:#15803D,color:#14532D
    classDef infra fill:#F1F5F9,stroke:#475569,color:#0F172A
    classDef decision fill:#FEF3C7,stroke:#B45309,color:#78350F

    class Start,Ignore,EndNode terminal
    class SetFlag,ReportProg,RaiseErr,OnLibChanged,FinishScan,ResetFlag,UpdateState,PushUI ctrl
    class WalkPass1,LoopFiles,PublishBus,QueryRepo svc
    class BatchAdd,Dedup,SqlSelect infra
    class Entry,CheckScan,ValidateDir,CheckAdded decision
```
