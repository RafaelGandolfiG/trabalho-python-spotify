# Spotify CLI

A Python music player that runs in the terminal. Browse artists, play local MP3 files, and build playlists using numbered menus in Brazilian Portuguese. The player works offline and requires no Spotify account or API key.

## Quick start

Use Python 3.10 or later. The menu code uses Python's `match` statement.

```bash
git clone https://github.com/RafaelGandolfiG/trabalho-python-spotify.git
cd trabalho-python-spotify
python -m pip install playsound==1.2.2
python spotify.py
```

Run the last command from the project directory so Python can find the data files and the `musicas/` folder. On Windows, you can use `py` in place of `python`.

> **Use a test account.** The original program stores passwords in plain text. Use a made-up email and a disposable password. Keep personal credentials out of Git.

## Play your first track

1. Choose **2 – criar conta** to create a local account. The password stays hidden while you type.
2. In the main menu, choose **2 – pesquisar músicas**.
3. Choose **1 – pesquisar músicas** and enter `Michael Jackson`.
4. Enter `Beat It` exactly as shown, without the duration. The player returns to the menu when playback finishes.

## Menu guide

| Option | Portuguese label | What you can do |
| --- | --- | --- |
| 1 | Pesquisar artistas | List artists and look up an artist's nationality. |
| 2 | Pesquisar músicas | Browse tracks by artist, play a song, or mark it as liked or disliked. |
| 3 | Playlists | View, create, or delete playlists and add tracks to an existing playlist. |
| 4 | Músicas curtidas/descurtidas | Review liked and disliked tracks. |
| 5 | Sair | Sign out and return to the welcome screen. |

When creating a playlist, enter one song title at a time. Type `0` to finish. You can add tracks from other artists later through **editar playlist**. Playlists, likes, and dislikes are shared across local accounts.

## Local storage

Check the filenames in `spotify.py` to see which format your copy uses. The original implementation reads TXT files. The JSON migration changes the Python code and the data structure, so renaming the files alone will not convert them.

| Data | Original files | JSON migration |
| --- | --- | --- |
| Local accounts | `usuarios.txt` | `usuarios.json` |
| Artists | `artistas.txt` | `artistas.json` |
| Track catalog | `musicas.txt` | `musicas.json` |
| Playlists | `playlists.txt` | `playlists.json` |
| Liked songs | `musicas_curtidas.txt` | `musicas_curtidas.json` |
| Disliked songs | `musicas_descurtidas.txt` | `musicas_descurtidas.json` |

### JSON format

The JSON version uses UTF-8 arrays. Each track links to a file inside `musicas/`. For example, this entry in `musicas.json` points to `musicas/beat_it.mp3`.

```json
[
    {
        "nome": "Beat It",
        "duracao": "4:18",
        "artista": "Michael Jackson",
        "arquivo": "beat_it.mp3"
    }
]
```

Each playlist stores a name and a list of track titles.

```json
[
    {
        "nome": "Favorites",
        "musicas": ["Beat It", "Thriller"]
    }
]
```

For a fresh JSON setup, populate the artist and track catalogs first. Use `[]` for empty account, playlist, like, and dislike files. Back up existing data before converting it.

## Troubleshooting

- **File not found** — Run `python spotify.py` from the folder containing the script. Check that the catalog filename matches the MP3 filename, including capitalization.
- **No matching song** — Copy the title exactly as listed, including punctuation. Leave out the duration.
- **JSONDecodeError** — Check that the file contains valid JSON. An empty list is written as `[]`. A blank file is invalid.
