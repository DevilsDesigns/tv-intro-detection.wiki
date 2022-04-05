## Running in Docker

  ### Docker Compose - Scanner & Skipper 
```
---
version: "3.8"

services:
  Jellyfin-Intro-Scanner:
    image: ghcr.io/mueslimak3r/jellyfin-intro-scanner:latest

    container_name: Jellyfin-Intro-Scanner
    environment:
      - JELLYFIN_URL=http://Jellyfin:port
      - JELLYFIN_USERNAME=username
      - JELLYFIN_PASSWORD=password
    volumes:
      - /path/to/media/on/host:/path/to/media/on/Jellyfin/container
      - /path/to/config:/app/config
    restart: unless-stopped

  Jellyfin-Intro-Skipper:
    image: ghcr.io/mueslimak3r/jellyfin-intro-skipper:latest

    container_name: Jellyfin-Intro-Skipper
    environment:
      - JELLYFIN_URL=http://Jellyfin:port
      - JELLYFIN_USERNAME=username
      - JELLYFIN_PASSWORD=password
    volumes:
      - /path/to/config:/app/config
    restart: unless-stopped
```

  ### Scanner - Docker Run
```
docker run -d \
    --name=Jellyfin-Intro-Scanner \
    -e JELLYFIN_URL=http://Jellyfin:port \
    -e JELLYFIN_USERNAME=username \
    -e JELLYFIN_PASSWORD='password' \
    -v /path/to/media/on/host:/path/to/media/on/Jellyfin/container \
    -v /path/to/config:/app/config \
    --restart unless-stopped \
    ghcr.io/mueslimak3r/jellyfin-intro-scanner:latest
```
  ### Skipper - Docker Run
```
docker run -d \
  --name=Jellyfin-Intro-Skipper \
  -e JELLYFIN_URL=http://Jellyfin:port \
  -e JELLYFIN_USERNAME=username \
  -e JELLYFIN_PASSWORD='password' \
  -v /path/to/config:/app/config \
  --restart unless-stopped \
  ghcr.io/mueslimak3r/jellyfin-intro-skipper:latest
```