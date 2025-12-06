# StashApp

StashApp is a self-hosted personal media server and organizer for managing, tagging, and browsing your personal media collection with a modern web interface.

## Overview

**Service**: `stash` (`/srv/compose/stash`)

StashApp provides a web-based interface for organizing and browsing personal media with features like:

- Media library management with tagging and ratings
- Metadata scraping and organization
- Web-based player
- Advanced search and filtering
- Plugin system for extensions

## Features

- **Web Interface** - Modern, responsive design
- **Media Organization** - Tag, rate, and organize content
- **Metadata Scraping** - Automatic info retrieval
- **Search and Filter** - Find content quickly
- **Plugin Support** - Extend functionality
- **Multi-User** - User accounts and permissions (via plugins)

## Configuration

### Environment Variables

**File**: `/srv/compose/stash/.env.local`

```bash
# User/group IDs
UID=1000
GID=1000

# Data directories
DATA_DIR=/srv/appdata/stash     # Database and config
FILE_DIR=/mnt/media/collection  # Media library location

# Domain
TRAEFIK_ACME_DOMAIN=yourdomain.com
```

### Directory Structure

```
${DATA_DIR}/           # StashApp data
├── database/         # SQLite database
├── generated/        # Thumbnails and previews
├── cache/            # Cached data
└── config/           # Configuration

${FILE_DIR}/          # Media collection
└── (your content organization)
```

## Deployment

### Start Service

```bash
# Start StashApp
sudo composectl start stash

# Check status
composectl status stash

# View logs
composectl logs -f stash

# Access: https://stash.yourdomain.com
```

### First-Time Setup

1. Navigate to `https://stash.yourdomain.com`
2. Complete initial setup wizard
3. Configure library paths
4. Set up scrapers and metadata sources
5. Scan library

## Usage

### Library Management

**Adding Content:**

1. Place files in `${FILE_DIR}`
2. Settings → Library → Scan
3. StashApp indexes and organizes

**Organizing:**

- Tag content for categorization
- Rate and mark favorites
- Add custom metadata
- Create galleries and collections

### Metadata

**Scraping:**

- Configure scrapers in settings
- Auto-scrape during library scan
- Manual scrape via context menu

**Manual Editing:**

- Click content to open details
- Edit tab to modify metadata
- Save changes

### Search and Filtering

**Search:**

- Use search bar for text queries
- Filter by tags, performers, studios
- Advanced filters for detailed queries

**Saved Filters:**

- Create and save common filters
- Quick access to filtered views

## Performance

### Optimization

**Database:**

- Use SSD for `${DATA_DIR}` if possible
- Regular database optimization in settings

**Previews:**

- Generated thumbnails stored in `generated/`
- Takes space but improves performance
- Can regenerate if deleted

**Scanning:**

- Large libraries take time to scan
- Run scans during off-peak hours
- Use incremental scans for updates

## Troubleshooting

### Service Won't Start

```bash
# Check logs
composectl logs stash

# Verify permissions
ls -la ${DATA_DIR}
ls -la ${FILE_DIR}

# Ensure port 9999 is available
sudo netstat -tlnp | grep 9999

# Restart service
sudo composectl restart stash
```

### Library Not Scanning

**Solutions:**

- Check file permissions: `ls -la ${FILE_DIR}`
- Verify UID/GID in .env.local match owner
- Check logs for errors
- Try manual scan from settings

### Database Errors

```bash
# Backup database first
cp ${DATA_DIR}/database/stash-go.sqlite ${DATA_DIR}/database/stash-go.sqlite.backup

# Check database integrity (from container)
docker exec stash sqlite3 /root/.stash/database/stash-go.sqlite "PRAGMA integrity_check;"

# Optimize database
# Settings → System → Optimize Database
```

### Access Denied

**Solutions:**

- Check Traefik configuration
- Verify domain DNS
- Check firewall rules
- Try direct access: `http://localhost:9999`

## Best Practices

1. **Regular backups** - Backup database regularly
2. **Organize files** - Consistent naming helps metadata matching
3. **Tag content** - Makes searching easier
4. **Use scrapers** - Automate metadata retrieval
5. **Monitor disk space** - Generated previews can be large
6. **Secure access** - Use Traefik auth or StashApp auth
7. **Update regularly** - Check for updates periodically

## Security Considerations

### Access Control

- Enable authentication in StashApp settings
- Use strong passwords
- Consider Traefik basic auth as additional layer
- Use HTTPS only (via Traefik)

### Network Security

- Keep service behind Traefik (no direct exposure)
- Use VPN for remote access if desired
- Restrict access with firewall rules

### Privacy

- All data stays on your server
- No external API calls (except for scrapers if enabled)
- Full control over your content

## Related Documentation

- [Core Infrastructure](Core-Infrastructure) - Traefik reverse proxy
- [Service Management](Service-Management) - Using composectl
- [Plex Media Server](Plex-Media-Server) - Alternative media server
- [Security Best Practices](Security-Best-Practices) - Securing services

## Quick Reference

### Service Management

```bash
# Start/stop/restart
sudo composectl start stash
sudo composectl stop stash
sudo composectl restart stash

# Status and logs
composectl status stash
composectl logs -f stash

# Enable auto-start
sudo composectl enable stash
```

### Access

```bash
# Web interface
https://stash.yourdomain.com
http://localhost:9999

# Default port: 9999
```

### Important Directories

```bash
# StashApp data
${DATA_DIR}/database/         # SQLite database
${DATA_DIR}/generated/        # Thumbnails and previews
${DATA_DIR}/cache/            # Cached data

# Media library
${FILE_DIR}/                  # Your media collection
```

### Configuration Files

```bash
# Environment
/srv/compose/stash/.env.local

# Container config
/srv/compose/stash/compose.yml
```

---

**Next**: [Service Management](Service-Management) - Managing services with composectl →
