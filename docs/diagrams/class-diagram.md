# Class Diagram - Wave Music Player

Kembali ke [Ringkasan Utama](./README.md).

Dokumen ini menyajikan Class Diagram dalam dua tingkat kedalaman:
1. **Versi Singkat**: Fokus pada entitas domain, kontrak, dan kolaborasi antar-komponen utama.
2. **Versi Detail**: Menjabarkan atribut, metode publik, dan relasi implementasi pada setiap layer.

---

## 1. Class Diagram Versi Singkat

```mermaid
classDiagram
    class Song {
        +int id
        +str title
        +str artist
        +str album
        +float duration
        +bool is_favorite
    }

    class Playlist {
        +int id
        +str name
        +str description
        +int song_count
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
    class EventBus {
        +subscribe(event, listener)
        +publish(event)
    }

    MainController --> LibraryService
    MainController --> PlayerService
    MainController --> PlaylistService
    LibraryService --> SongRepository
    LibraryService --> AudioTagger
    LibraryService --> EventBus
    PlayerService --> PlayerBackend
    PlaylistService --> PlaylistRepository
    PlaylistService --> EventBus
    Playlist "0..*" o-- "0..*" Song
```

---

## 2. Class Diagram Versi Detail

Untuk menjaga keterbacaan, versi detail dibagi menjadi dua bagian: **Domain, Services & Infrastructure** serta **Controllers & Views**.

### 2A. Domain, Services, dan Infrastructure

```mermaid
classDiagram
    class SongDraft {
        <<dataclass>>
        +str title
        +str artist
        +str album
        +str file_path
        +float duration
    }

    class Song {
        <<dataclass>>
        +int | None id
        +str title
        +str artist
        +str album
        +str file_path
        +float duration
        +bool is_favorite
        +datetime added_at
    }

    class Playlist {
        <<dataclass>>
        +int | None id
        +str name
        +str description
        +int song_count
        +datetime created_at
    }

    class SongRepository {
        <<abstract>>
        +add_all(drafts: list~SongDraft~) int
        +list_all(query: str, favorites_only: bool) list~Song~
        +get_by_id(song_id: int) Song | None
        +toggle_favorite(song_id: int) bool | None
    }

    class PlaylistRepository {
        <<abstract>>
        +create(name: str, description: str) Playlist
        +rename(playlist_id: int, name: str) Playlist | None
        +delete(playlist_id: int) bool
        +list_all() list~Playlist~
        +get_by_id(playlist_id: int) Playlist | None
        +add_song(playlist_id: int, song_id: int) bool
        +remove_song(playlist_id: int, song_id: int) bool
        +songs_in_playlist(playlist_id: int) list~Song~
    }

    class AudioTagger {
        <<protocol>>
        +read(path: str) SongDraft | None
    }

    class CoverArtReader {
        <<protocol>>
        +read_cover(path: str) bytes | None
    }

    class PlayerBackend {
        <<abstract>>
        +load(file_path: str) None
        +play() None
        +pause() None
        +stop() None
        +seek(seconds: float) None
        +set_volume(level: float) None
        +get_pos() float
        +get_duration() float
        +is_playing() bool
        +on_end(callback) None
        +close() None
    }

    class EventBus {
        +subscribe(event: str, listener: Callable) Callable
        +publish(event: str, *args, **kwargs) None
    }

    class LibraryService {
        -SongRepository _repo
        -AudioTagger _tagger
        -EventBus | None _bus
        +scan_folder(folder_path: str, progress) int
        +list_songs(query: str, favorites_only: bool) list~Song~
        +get_song(song_id: int) Song | None
        +get_cover(song_id: int) bytes | None
        +toggle_favorite(song_id: int) bool | None
    }

    class PlayerService {
        -PlayerBackend _backend
        +current: Song | None
        +is_playing: bool
        +is_shuffled: bool
        +is_repeating: bool
        +volume: float
        +play_queue(songs: list~Song~, index: int) Song | None
        +play_pause() bool
        +next() Song | None
        +prev() Song | None
        +seek(seconds: float) float
        +set_volume(level: float) float
        +toggle_mute() bool
        +toggle_shuffle() bool
        +toggle_repeat() bool
        +shutdown() None
    }

    class PlaylistService {
        -PlaylistRepository _repo
        -EventBus | None _bus
        +create_playlist(name: str, description: str) Playlist
        +rename_playlist(playlist_id: int, name: str) Playlist | None
        +delete_playlist(playlist_id: int) bool
        +list_playlists() list~Playlist~
        +add_song(playlist_id: int, song_id: int) bool
        +remove_song(playlist_id: int, song_id: int) bool
        +songs_in_playlist(playlist_id: int) list~Song~
    }

    class SqlSongRepository
    class SqlPlaylistRepository
    class TinyTagAudioTagger
    class VlcBackend
    class MiniaudioBackend

    SqlSongRepository ..|> SongRepository
    SqlPlaylistRepository ..|> PlaylistRepository
    TinyTagAudioTagger ..|> AudioTagger
    TinyTagAudioTagger ..|> CoverArtReader
    VlcBackend ..|> PlayerBackend
    MiniaudioBackend ..|> PlayerBackend

    LibraryService --> SongRepository
    LibraryService --> AudioTagger
    LibraryService --> EventBus
    PlayerService --> PlayerBackend
    PlaylistService --> PlaylistRepository
    PlaylistService --> EventBus
    SongRepository ..> SongDraft
    SongRepository ..> Song
    PlaylistRepository ..> Playlist
```

### 2B. Controllers dan Views

```mermaid
classDiagram
    class MainController {
        +View view
        +LibraryService library
        +PlayerService player
        +PlaylistService playlists
        +str current_view
        +int | None current_playlist_id
        +str search_query
        +bool favorites_only
        +bool seeking
        +run() None
        +shutdown() None
        +bind() None
        +refresh_library_view() None
        +refresh_current_view() None
        +handle_add_folder(folder_path: str) None
        +handle_select_song(song_id: int) None
        +handle_play_pause() None
        +handle_next() None
        +handle_prev() None
        +handle_seek(seconds: float) None
        +handle_toggle_favorite(song_id: int) None
        +handle_create_playlist(name: str) None
    }

    class View {
        +Sidebar sidebar
        +MainContent main_content
        +PlaylistOverview playlist_overview
        +PlayerBar player_bar
        +ScanDialog scan_dialog
        +set_controller(controller) None
        +show_songs(songs) None
        +show_playlists(playlists) None
        +show_playlist_songs(playlist, songs) None
        +refresh_song_row(song) None
        +show_track(song) None
        +set_progress(seconds, total) None
        +set_playing(playing) None
        +set_muted(muted) None
    }

    class Sidebar {
        +on_add_folder: Callable
        +on_navigate: Callable
        +open_add_music_window() None
    }

    class MainContent {
        +int MAX_VISIBLE_ROWS
        +on_select: Callable
        +on_favorite: Callable
        +on_search: Callable
        +set_songs(songs, playlist_mode) None
        +update_song(song) None
    }

    class PlaylistOverview {
        +on_select: Callable
        +on_create: Callable
        +on_rename: Callable
        +on_delete: Callable
        +set_playlists(playlists) None
    }

    class PlayerBar {
        +on_play: Callable
        +on_next: Callable
        +on_prev: Callable
        +on_seek: Callable
        +set_track(song) None
        +set_progress(seconds, total) None
        +set_playing(playing) None
    }

    class SongRow {
        +on_select: Callable
        +on_favorite: Callable
        +refresh(song) None
        +set_highlight(active) None
    }

    MainController <--> View : callbacks & UI updates
    View *-- Sidebar
    View *-- MainContent
    View *-- PlaylistOverview
    View *-- PlayerBar
    MainContent *-- SongRow
```
