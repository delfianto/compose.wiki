# Plex Media Server

Plex Media Server with Tautulli analytics for streaming your personal media library with GPU-accelerated transcoding and detailed usage monitoring.

## Overview

**Services**: `plex` (`/srv/compose/plex`)

The Plex stack provides two integrated services:

- **Plex Media Server** - Stream movies, TV shows, music, and photos
- **Tautulli** - Analytics and monitoring for Plex activity

Both services use LinuxServer.io container images and integrate with Traefik for secure HTTPS access.

## Services

### Plex Media Server

**Purpose**: Personal media streaming server with apps for all platforms

**Features:**

- **Media Organization** - Automatic metadata fetching and organization
- **Multi-Platform** - Apps for web, mobile, TV, game consoles
- **GPU Transcoding** - Hardware-accelerated video transcoding (NVIDIA)
- **User Management** - Multiple users with managed or home accounts
- **Remote Access** - Stream outside your home network
- **Live TV & DVR** - With compatible tuner hardware
- **Plugins** - Extend functionality with channels and agents

**Access:**

- Web UI: `https://plex.${TRAEFIK_ACME_DOMAIN}`
- Direct: `http://localhost:32400/web`
- Plex Apps: Search "your server name" in app

### Tautulli

**Purpose**: Monitoring and analytics for Plex Media Server

**Features:**

- **Activity Monitoring** - See who's watching what in real-time
- **Play History** - Detailed history of all media plays
- **Statistics** - Most watched, popular content, user activity
- **Notifications** - Discord, email, webhook alerts
- **Graphs and Charts** - Visualize usage patterns
- **User Management** - Track individual user statistics

**Access:**

- Web UI: `https://tautulli.${TRAEFIK_ACME_DOMAIN}`
- Direct: `http://localhost:8181`

## Requirements

### Hardware

**Minimum:**

- CPU: 4 cores (for software transcoding)
- RAM: 4 GB
- Storage: Space for your media library

**Recommended:**

- CPU: 6+ cores
- RAM: 8+ GB
- GPU: NVIDIA GPU for hardware transcoding
- Storage: Large HDD/SSD array for media

### GPU Transcoding

**Benefits:**

- 10-20x faster than CPU transcoding
- Lower CPU usage
- Support more simultaneous streams
- Better quality at same bitrate

**Requirements:**

- NVIDIA GPU (most GTX/RTX cards supported)
- NVIDIA drivers on host
- NVIDIA Container Toolkit installed
- Plex Pass subscription (for hardware transcoding)

**Supported GPUs:**

- GTX 10-series and newer
- RTX 20, 30, 40-series
- Quadro cards
- See: [Plex Hardware Transcoding Guide](https://support.plex.tv/articles/115002178853-using-hardware-accelerated-streaming/)

## Configuration

### Environment Variables

**File**: `/srv/compose/plex/.env.local`

```bash
# User/group IDs
PUID=1000
PGID=1000
UMASK=022

# Timezone
PLEX_TZ=America/New_York

# Plex server IP (for remote access)
PLEX_ADVERTISE_IP=http://192.168.1.100:32400

# Data directories
DATA_DIR=/srv/appdata      # Config and transcode
FILE_DIR=/mnt/media         # Media library location

# Domain (or inherit from global)
TRAEFIK_ACME_DOMAIN=yourdomain.com
```

**Important Variables:**

- **PUID/PGID** - Must match file ownership of media library
- **PLEX_TZ** - Timezone for scheduling and logs
- **PLEX_ADVERTISE_IP** - Your server's IP for remote access
- **FILE_DIR** - Where your movies, TV shows, music are stored

### Directory Structure

```
${DATA_DIR}/           # Application data
├── plex/
│   ├── config/       # Plex configuration and database
│   └── transcode/    # Temporary transcoding files
└── tautulli/         # Tautulli configuration and database

${FILE_DIR}/          # Media library
├── Movies/
│   ├── Movie Name (Year)/
│   │   └── Movie Name (Year).mkv
│   └── ...
├── TV Shows/
│   ├── Show Name (Year)/
│   │   ├── Season 01/
│   │   │   ├── S01E01.mkv
│   │   │   └── ...
│   │   └── Season 02/
│   └── ...
├── Music/
│   ├── Artist/
│   │   ├── Album/
│   │   │   └── Track.mp3
│   └── ...
└── Photos/
```

**Media Naming Conventions:**

See: [Plex Media Naming Guide](https://support.plex.tv/articles/naming-and-organizing-your-movie-media-files/)

### Network Configuration

- **Ports**:
    - Plex: 32400 (main), additional ports for discovery/DLNA
    - Tautulli: 8181
- **Networks**: `proxy` (for Traefik)
- **GPU**: Mounted as `/dev/dri` for hardware transcoding

## Deployment

### Prerequisites

```bash
# Ensure networks exist
docker network ls | grep proxy

# Create media directory structure
mkdir -p ${FILE_DIR}/{Movies,TV\ Shows,Music,Photos}

# Set correct ownership
sudo chown -R 1000:1000 ${FILE_DIR}

# Verify GPU (optional but recommended)
docker smi
```

### Start Services

```bash
# Start Plex and Tautulli
sudo composectl start plex

# Check status
composectl status plex

# View logs
composectl logs -f plex

# Enable auto-start
sudo composectl enable plex
```

### First-Time Setup

**Plex:**

1. Navigate to `http://localhost:32400/web`
2. Sign in with Plex account (or create one)
3. Complete setup wizard:
    - Name your server
    - Configure remote access (optional)
    - Add media libraries:
        - Type: Movies, TV Shows, Music, or Photos
        - Folder: `/media/Movies`, `/media/TV Shows`, etc.
        - Agent: Plex Movie, TheTVDB, or Plex Music
4. Enable hardware transcoding:
    - Settings → Transcoder
    - Check "Use hardware acceleration when available"
    - Save changes

**Tautulli:**

1. Navigate to `http://localhost:8181`
2. Complete setup wizard:
    - Select Plex server (should auto-detect)
    - Verify connection
    - Configure notification options
3. Configure settings:
    - Enable activity tracking
    - Set up notifications (optional)

## Usage

### Managing Media

**Adding Content:**

1. Copy media files to appropriate directory (Movies, TV Shows, etc.)
2. Follow naming conventions
3. Plex automatically scans and adds (or manual scan in UI)

**Manual Library Scan:**

- Settings → Manage → Libraries → [Library] → Scan Library Files

**Fix Metadata:**

- If wrong match, click "..." → "Fix Match"
- Search for correct title
- Select and apply

### Hardware Transcoding

**Enable in Plex:**

1. Settings → Transcoder
2. Check "Use hardware acceleration when available"
3. Save

**Verify it's working:**

- Play a video that requires transcoding (e.g., 4K to 1080p)
- Check GPU usage: `nvidia-smi`
- Look for ffmpeg process using GPU
- Tautulli shows "hw" in stream info

**Transcoding Formats:**

- Decode: H.264, HEVC (H.265), VP9, MPEG-2
- Encode: H.264, HEVC

### Tautulli Monitoring

**Real-Time Activity:**

- Home → Activity
- See current streams, bandwidth, transcoding status

**History:**

- History → Play history
- Filter by user, media type, date range

**Statistics:**

- Libraries → Stats
- Most watched, play counts, user activity

**Notifications:**

- Settings → Notification Agents
- Configure Discord, email, webhooks
- Set triggers: "User starts streaming", "Server goes down", etc.

## Remote Access

### Plex Remote Access

**Setup:**

1. Plex Settings → Remote Access
2. Click "Enable Remote Access"
3. Plex automatically configures (if possible)

**Manual Port Forwarding:**

- Forward port 32400 to your server IP
- Enable in Plex settings
- Verify with "Check connectivity"

**Secure Alternative:**

- Use Traefik reverse proxy (already configured)
- Access via: `https://plex.yourdomain.com`
- No port forwarding needed

### Sharing Libraries

**Managed Users:**

- Settings → Users → Invite Friend
- Enter email address
- Select libraries to share
- Set restrictions (if desired)

**Home Users:**

- Shared within Plex Home
- No separate account needed
- Settings → Users → Create Home User

## Performance Optimization

### Transcoding Performance

**GPU Transcoding** (recommended):

- Enable hardware acceleration in Plex
- Reduces CPU usage by 90%+
- Supports multiple concurrent streams

**Optimize Settings:**

- Settings → Transcoder → Transcoder quality: "Automatic"
- Temporary transcode directory: Fast SSD if possible

**Monitor Performance:**

```bash
# GPU usage
watch -n 1 nvidia-smi

# CPU and memory
htop

# Transcoding activity
docker logs plex | grep -i transcode
```

### Storage Optimization

**Database Maintenance:**

- Settings → Scheduled Tasks → "Optimize Database"
- Run weekly for best performance

**Transcode Location:**

- Use fast SSD for `${DATA_DIR}/plex/transcode`
- Cleared automatically after streams end

**Media Format:**

- Direct Play (no transcoding) is fastest
- H.264/HEVC in MP4/MKV containers
- Match client capabilities when possible

## Troubleshooting

### Plex Won't Start

```bash
# Check logs
composectl logs plex

# Verify GPU access (if using hardware transcoding)
docker smi

# Check data directory permissions
ls -la ${DATA_DIR}/plex

# Verify port 32400 is available
sudo netstat -tlnp | grep 32400

# Restart service
sudo composectl restart plex
```

### Media Not Appearing

**Solutions:**

- Verify file permissions: `ls -la ${FILE_DIR}`
- Check naming matches Plex conventions
- Manual library scan: Settings → Libraries → Scan
- Check Plex logs: Settings → Troubleshooting → Download Logs

### Hardware Transcoding Not Working

```bash
# Verify GPU access
docker exec plex nvidia-smi

# Check Plex logs for errors
composectl logs plex | grep -i "hardware\|transcode"

# Ensure Plex Pass subscription is active

# Verify driver version (450+ recommended)
nvidia-smi
```

### Remote Access Not Working

**Solutions:**

- Check Traefik is running: `docker ps | grep traefik`
- Verify DNS points to your server
- Check firewall allows ports 80/443
- Test local access first: `http://localhost:32400`
- Disable and re-enable Remote Access in settings

### Tautulli Can't Connect to Plex

```bash
# Verify Plex is running
docker ps | grep plex

# Check Tautulli logs
composectl logs plex | grep -i tautulli

# Verify connection settings in Tautulli
# Should use: http://plex:32400 (container network)

# Restart both services
sudo composectl restart plex
```

## Best Practices

1. **Use proper naming** - Follow Plex conventions for auto-matching
2. **Enable hardware transcoding** - Requires Plex Pass but worth it
3. **Regular library scans** - Set up scheduled tasks
4. **Optimize database** - Weekly maintenance task
5. **Monitor with Tautulli** - Track usage and issues
6. **Backup Plex database** - `${DATA_DIR}/plex/config/Library/`
7. **Use SSD for transcode** - Much faster than HDD
8. **Keep media organized** - Easier to manage and scan

## Security Considerations

### Access Control

- **Plex Accounts** - Require Plex account for access
- **Home Users** - For family members without separate accounts
- **Library Sharing** - Grant only necessary libraries to users
- **Traefik Auth** - Optional basic auth on Traefik routes

### Network Security

- **No Port Forwarding** - Use Traefik reverse proxy instead
- **HTTPS Only** - Traefik provides SSL/TLS
- **VPN Access** - Consider VPN for remote access
- **Firewall Rules** - Restrict access to trusted IPs

## Related Documentation

- [Core Infrastructure](Core-Infrastructure) - Traefik reverse proxy
- [Service Management](Service-Management) - Using composectl
- [Docker Configuration](Docker-Configuration) - GPU setup
- [Troubleshooting](Troubleshooting) - Common issues

## Quick Reference

### Service Management

```bash
# Start/stop/restart
sudo composectl start plex
sudo composectl stop plex
sudo composectl restart plex

# Status and logs
composectl status plex
composectl logs -f plex

# Enable auto-start
sudo composectl enable plex
```

### Access URLs

```bash
# Plex
https://plex.yourdomain.com
http://localhost:32400/web

# Tautulli
https://tautulli.yourdomain.com
http://localhost:8181
```

### Common Directories

```bash
# Plex config and database
${DATA_DIR}/plex/config/Library/Application Support/Plex Media Server/

# Plex transcode temp
${DATA_DIR}/plex/transcode/

# Tautulli config
${DATA_DIR}/tautulli/

# Media library
${FILE_DIR}/Movies/
${FILE_DIR}/TV Shows/
${FILE_DIR}/Music/
```

### GPU Check

```bash
# Verify GPU access
docker smi
docker exec plex nvidia-smi

# Monitor GPU during transcoding
watch -n 1 nvidia-smi
```

---

**Next**: [StashApp](StashApp) - Personal media server →
