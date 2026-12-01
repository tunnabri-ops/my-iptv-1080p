# my-iptv-1080p

my-iptv-1080p is a Docker setup that loops video sources into a 24/7 live HLS channel at 720p. `start.sh` re-encodes the sources listed in `playlist.txt` with FFmpeg (1280x720, 25 fps) into an HLS stream served by Nginx on port 80, with a `Dockerfile` for container builds and a `fly.toml` for deploying to Fly.io. The current `playlist.txt` lists three source streams.
