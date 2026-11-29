# Sequence Diagram Fitur Library (F1 & F2)

Kembali ke [Ringkasan Utama](./README.md).

Dokumen ini memodelkan urutan interaksi antar-objek untuk fitur **F1 (Scan Folder Musik)** dan **F2 (Pencarian & Filter Daftar Lagu)**.

---

## 1. Sequence Diagram: Scan Folder Musik (F1)

Menunjukkan pemisahan eksekusi I/O pada *daemon worker thread* dan *marshaling* pembaruan UI melalui `view.after(0, ...)` agar widget CustomTkinter selalu dimutasi dari main thread.

```mermaid
sequenceDiagram
    actor User as Pengguna
    participant Sidebar as Sidebar
    participant View as View
    participant Ctrl as MainController
    participant Lib as LibraryService
    participant Tagger as TinyTagAudioTagger
    participant Repo as SqlSongRepository
    participant Bus as EventBus

    User->>Sidebar: Klik Tambah Folder
    Sidebar->>View: open_add_music_window() -> pilih folder
    Sidebar->>Ctrl: handle_add_folder(folder_path)
    Ctrl->>View: show_scan_started()
    Ctrl->>Ctrl: Set _scanning = True & spawn daemon thread

    par Worker Thread
        Ctrl->>Lib: scan_folder(folder_path, progress=_report_scan_progress)
        Lib->>Lib: Pass 1 os.walk kumpulkan .mp3 & .flac
        loop Setiap File Audio
            Lib->>Tagger: read(path)
            Tagger-->>Lib: SongDraft
            Lib->>Ctrl: progress(done, total)
            Ctrl->>View: view.after(0, show_scan_progress, done, total)
        end
        Lib->>Repo: add_all(drafts)
        Repo->>Repo: Normalisasi file_path, dedup & batch commit SQLite
        Repo-->>Lib: added (int)
        opt added > 0
            Lib->>Bus: publish("library_changed", added=added)
            Bus-->>Ctrl: _on_library_changed()
            Ctrl->>View: view.after(0, refresh_current_view)
        end
        Lib-->>Ctrl: added
        Ctrl->>View: view.after(0, show_scan_finished, added)
        Ctrl->>Ctrl: Reset _scanning = False
    end

    View-->>User: Dialog selesai tampil & daftar lagu terbarui
```

---

## 2. Sequence Diagram: Search dan Filter Favorit (F2)

Menunjukkan mekanisme *debounce* `200 ms` pada `MainContent` sebelum memicu kueri ke `LibraryService` dan `SqlSongRepository`.

```mermaid
sequenceDiagram
    actor User as Pengguna
    participant MC as MainContent
    participant View as View
    participant Ctrl as MainController
    participant Lib as LibraryService
    participant Repo as SqlSongRepository

    User->>MC: Ketik kata kunci pada kolom pencarian
    MC->>MC: Tunggu debounce 200 ms
    MC->>Ctrl: handle_search(query)
    Ctrl->>Ctrl: Simpan search_query = query
    Ctrl->>Ctrl: refresh_current_view()

    alt current_view == VIEW_LIBRARY
        Ctrl->>Lib: list_songs(query=search_query, favorites_only=favorites_only)
        Lib->>Repo: list_all(query, favorites_only)
        Repo-->>Lib: list[Song] (urut added_at DESC)
        Lib-->>Ctrl: songs
        Ctrl->>View: show_songs(songs)
        View->>MC: set_songs(songs, playlist_mode=False)
    else current_view == VIEW_PLAYLIST_DETAIL
        Ctrl->>Ctrl: Ambil lagu playlist & terapkan _filter_songs(songs)
        Ctrl->>View: show_playlist_songs(playlist, filtered_songs)
    end

    MC-->>User: Tampilkan hasil filter (maks 300 baris)
```
