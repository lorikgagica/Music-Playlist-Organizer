# 🎵 Music Playlist Organizer (Python CLI)

A command-line music management tool to **scan**, **extract metadata**, **auto-organize your music library into folders by artist/album**, and **generate a JSON summary** of your collection. Works with `.mp3`, `.flac`, and `.wav` files—perfect for cleaning up a messy music folder!

---

## ✨ Features

- **Scans all subfolders** for supported music files
- **Extracts metadata** (title, artist, album, genre) using [mutagen]
- **Auto-organizes files** into Artist/Album folder structure
- **Handles all files intelligently:** creates directories as needed
- **Saves a `musicsummary.json`** with details for your whole music library

---

## 🚀 How to Run

1. **Install Python 3**
2. **Install dependencies:**
    ```
    pip install mutagen
    ```
3. **Save the script as `playlist.py`**
4. **Run in terminal:**
    ```
    python playlist.py
    ```
5. **Follow the prompts:**
    - Enter the folder to scan for music files
    - Enter the folder where organized files should be saved

---

## 🧑‍💻 Usage Example

- Put all your loose music files in a folder (can have subfolders)
- Run this tool; it will sort everything into new folders like:
OrganizedMusic/
|- Artist Name/
|- Album Name/
|- Song1.mp3
|- Song2.flac
- A summary file called `musicsummary.json` will be saved in your current directory

---

## 🗂️ How It Works

- Uses `os.walk` to recursively locate all files with supported extensions
- Calls `mutagen` to extract title, artist, album, and genre from each file’s tags
- Moves each file into the appropriate artist/album folder in your chosen output path
- Outputs errors for files it can’t process, but continues with others
- Writes a pretty-printed JSON list of all successfully processed files and their metadata

---

## 📄 License

MIT License — free for learning, teaching, and tinkering.

---

A practical beginner project to keep your music library neat and tidy!
