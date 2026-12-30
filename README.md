## Disable throttling in order to speedup backup
`sudo sysctl debug.lowpri_throttle_enabled=0`
### Re-enable:
`sudo sysctl debug.lowpri_throttle_enabled=1`

## FFMPEG Scripts
### Add mask to video (from Pi)
`ffmpeg -i video.mp4 -i mask.png -filter_complex "[1:v]scale=1920:1080,format=rgba[resize]; [0:v][resize]overlay=(main_w-overlay_w)/2:(main_h-overlay_h)/2:format=rgb" -c:a copy output.mp4`
### Change framerate of video
`ffmpeg -i input.mp4 -filter:v fps=25 output.mp4`
### Convert from one audio filetype
`ffmpeg -i input.m4a output.wav`
### Normalize audio
#### ffmpeg-normalize
* Install python script: `pip3 install ffmpeg-normalize` (need to add path to .zshrc possibly)
* Run script: `ffmpeg-normalize input.m4a -o output.wav`
* Lower sample rate and mp3: `ffmpeg-normalize input.m4a -o output.mp3 -ar 48000 -c:a libmp3lame`
### Denoise Audio
`ffmpeg -i input.wav -af afftdn output.wav`
### fix audio from resolve (also, can do in resolve by exporting as aac)
```
ffmpeg -i 18_02_26_long.mov \
  -map 0:v:0 -map 0:a:0 \
  -c:v copy \
  -c:a aac -b:a 192k -ar 48000 \
  -movflags +faststart \
  18_02_26_long.mp4
```

#### more basic, just using ffmpeg (above is preferred)
`ffmpeg -i input.wav -filter:a loudnorm output.wav`
### Crop video to square 1080p
`ffmpeg -i desertwater.mp4 -vf "crop=1080:1080:(iw-1080)/2:0"  -c:a copy desertwater_ableton.mp4`

## Git
### gitignore
* Ignore images and videos `printf '*.jpg\n*.jpeg\n*.png\n*.gif\n*.mov\n*.mp4\n*.svg\n' >> .gitignore`

* DS_Store `printf 'DS_Store\n' >> .gitignore`

### cannot push to github problem
`git config http.postBuffer 524288000`

### reset to remote
`git fetch origin`
`git reset --hard origin/master`

## Unix

### add a path to .zshrc
`export PATH=$PATH:/path/to/your/directory`

### find and replace text in all files and in all subdirectories
Basic syntax is:
`find . -type f -name "*.html" -exec sed -i 's|originalText|newText|g' {} \;`

But if on mac need to add `''` after `-i`: `find . -type f -name "*.html" -exec sed -i 's|originalText|newText|g' {} \;`

Examples to find html on my website to change all occurrences (need to escape quotes with `\`):

HTML:

`find . -type f -name "*.html" -exec sed -i 's|<a href=\"https://vimeo.com/aaronsherwood\" target=\"_blank\">vimeo</a><br /><a href=\"https://objkt.com/profile/tz1f9Srx6PyJxBfJuLthPYDojfea6jx4ib1C\" target=\"_blank\">objkt</a>|<a href=\"https://open.spotify.com/artist/73lLN10rfGf7UT6CwMUKMP?si=EdZXEaS8S4uL5zVAKjo0YQ\" target=\"_blank\">spotify</a><br /><a href=\"https://vimeo.com/aaronsherwood\" target=\"_blank\">vimeo</a>|g' {} \;`

PHP:

`find . -type f -name "*.php" -exec sed -i 's|<a href=\"https://vimeo.com/aaronsherwood\" target=\"_blank\">vimeo</a><br /><a href=\"https://objkt.com/profile/tz1f9Srx6PyJxBfJuLthPYDojfea6jx4ib1C\" target=\"_blank\">objkt</a>|<a href=\"https://open.spotify.com/artist/73lLN10rfGf7UT6CwMUKMP?si=EdZXEaS8S4uL5zVAKjo0YQ\" target=\"_blank\">spotify</a><br /><a`

### rsync: transferring files to remote location with knowledge of what is already there and is not
Basic syntax:
`rsync -avz --partial --progress /path/to/local/folder_name user@remote_host:/path/to/remote/destination/`

Example:
`rsync -avz --partial --progress /Users/ags419/Documents/Code/liveCoding/ aaron-sherwood.com:/home/aaronsherwood/aaron-sherwood.com/class_website`

### curl
`curl <URL> --output <FILENAME>`

### python simple server
`python3 -m http.server 8000`

### youtube download
Basic:
`yt-dlp -t mp4 https://vimeo.com/1257852973/cefcc3d78c`
With Cookies:
`yt-dlp -t mp4 --cookies-from-browser "firefox:~/Library/Application Support/zen/Profiles" "https://vimeo.com/1257852973/cefcc3d78c"`
