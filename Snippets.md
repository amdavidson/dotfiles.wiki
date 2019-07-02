# Snippets

Various snippets to do various tasks around a computer

## Sys Admin

## Internet

### Download YouTube Playlist
Download a list of YouTube videos (in music.txt) and trim the silence from both ends.

    youtube-dl -x --audio-format "mp3" --audio-quality 0 -o "%(title)s.%(ext)s" -a music.txt
    mp3splt -r *.mp3