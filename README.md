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

> **Use a test account.** The program stores passwords in plain text. Use a made-up email and a disposable password. Keep personal credentials out of Git.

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

## TXT file storage

The player keeps six plain-text files next to `spotify.py`. Each line holds one record. The audio files stay in the `musicas/` folder.

| File | What each line contains | Example |
| --- | --- | --- |
| `usuarios.txt` | Email and password, separated by a comma | `demo@example.com,test-only` |
| `artistas.txt` | Artist name and nationality | `Michael Jackson,americano` |
| `musicas.txt` | Title, duration, artist, and MP3 filename | `Beat It,4:18;Michael Jackson/beat_it.mp3` |
| `playlists.txt` | Playlist name followed by a list of titles | `Favorites: Beat It, Thriller` |
| `musicas_curtidas.txt` | One liked track title | `Beat It` |
| `musicas_descurtidas.txt` | One disliked track title | `Thriller` |

The program appends a line when you register an account, create a playlist, or rate a track. When you edit or delete a playlist, it rewrites `playlists.txt` with the updated list.

### Add a track to the catalog

1. Place the MP3 file in `musicas/`.
2. If the artist is new, add a line to `artistas.txt` using the format `artist,nationality`.
3. Add a line to `musicas.txt` using the format `title,minutes:seconds;artist/filename.mp3`. Use the filename alone after the slash. The player adds the `musicas/` folder during playback.

## Troubleshooting

- **File not found** — Run `python spotify.py` from the project directory. Check that the MP3 filename in `musicas.txt` matches the file in `musicas/`, including capitalization.
- **No matching song** — Enter the title exactly as listed, including punctuation. Leave out the duration.
- **Catalog errors** — Remove blank lines and check the separators in `artistas.txt` and `musicas.txt` against the examples above.
