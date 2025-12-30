# IRC Pre Channels

NNTmux can scrape IRC pre-channels to get early release information before releases appear on Usenet. This helps with release naming and categorization.

## Overview

Pre-channels announce new scene releases as they're "pred" (released to the scene). This information includes:
- Release name
- Section (category)
- Group name
- File count and size
- NFO availability

## Active IRC Networks

These networks are currently operational and have active pre-channels:

### SynIRC (Recommended - Default)

| Setting | Value |
|---------|-------|
| Server | `irc.synirc.net` |
| Ports | 6667 (plain), 6697/7001 (SSL) |
| SSL | Yes |
| Channels | #PreNNTmux, #nZEDbPRE |

### p2p-net.eu

| Setting | Value |
|---------|-------|
| Server | `irc.p2p-net.eu` |
| Ports | 6697, 7000 (SSL only) |
| SSL | Yes (required) |
| Channels | #pre, #tracers, #pre.search |

### lillesky.org

| Setting | Value |
|---------|-------|
| Server | `irc.lillesky.org` |
| Ports | 6667 (plain), 7000 (SSL) |
| SSL | Yes |
| Channels | #pre, #tracers, #lillesky |

### Abjects

| Setting | Value |
|---------|-------|
| Server | `irc.abjects.net` |
| Ports | 6667 (plain), 6697 (SSL) |
| SSL | Yes |
| Channels | #pre (explore for active channels) |

## Configuration

### Basic Setup

Add these settings to your `.env` file:

```env
# Enable IRC scraping
SCRAPE_IRC_ENABLED=true

# Server settings
SCRAPE_IRC_SERVER=irc.synirc.net
SCRAPE_IRC_PORT=6697
SCRAPE_IRC_TLS=true

# Identity (MUST be unique)
SCRAPE_IRC_USERNAME=YourUniqueNickname
SCRAPE_IRC_PASSWORD=                    # Optional - for registered nicks
SCRAPE_IRC_REALNAME=Your Name

# Channels to join (comma-separated)
SCRAPE_IRC_CHANNELS=#PreNNTmux,#nZEDbPRE
```

### Connecting to Multiple Networks

You can only connect to one IRC network at a time with the built-in scraper. For multiple networks, consider:

1. Running multiple NNTmux instances
2. Using an external IRC bouncer (ZNC)
3. Using PreDB APIs instead (see below)

### Important Notes

1. **Use a unique nickname** - Duplicate nicks will be rejected or banned
2. **Register your nick** - Some channels require registered nicknames
3. **Don't use bot-like names** - Avoid names like "NNTmux-Bot" or similar
4. **Respect channel rules** - Don't spam, flood, or request releases

## Starting the IRC Scraper

### Manual Start

```bash
# Start IRC scraper
php artisan nntmux:irc

# Test connection without scraping
php artisan nntmux:irc-test
```

### Automatic via Tmux

The IRC scraper runs automatically when you start tmux processing:

```bash
php artisan tmux:start
```

Enable/disable in the admin panel under **Tmux Settings**.

### Running as Service

Create a systemd service for persistent IRC scraping:

```ini
# /etc/systemd/system/nntmux-irc.service
[Unit]
Description=NNTmux IRC Pre Scraper
After=network.target

[Service]
Type=simple
User=www-data
WorkingDirectory=/var/www/nntmux
ExecStart=/usr/bin/php artisan nntmux:irc
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable nntmux-irc
sudo systemctl start nntmux-irc
```

## PreDB API Alternatives

If IRC doesn't work for you, use PreDB APIs instead:

### predb.ovh (Recommended)

- **API:** `https://predb.ovh/api/v1/`
- **Features:** RSS feeds, SQL dumps, SphinxSearch
- **Monthly dumps:** `https://predb.ovh/download/`

Example API call:
```bash
curl "https://predb.ovh/api/v1/?q=release.name"
```

### predb.net

- **API:** `https://predb.net/api-documentation/`
- **Features:** Comprehensive release database

### predb.me

- **Features:** Public search, millions of releases
- **Best for:** Manual lookups

### predb.live

- **Features:** NFO database included
- **Best for:** Finding NFO files

## Importing Pre Data

### From IRC Logs

If you have IRC log files:

```bash
php artisan nntmux:import-pre-logs --file=/path/to/irc.log
```

### From PreDB Dumps

Import from predb.ovh SQL dumps:

```bash
# Download latest dump
wget https://predb.ovh/download/predb_dump.csv.gz
gunzip predb_dump.csv.gz

# Import
php artisan nntmux:import-predb --file=predb_dump.csv
```

### From API

Create a scheduled task to poll PreDB APIs:

```php
// In app/Console/Kernel.php
$schedule->command('nntmux:fetch-predb')->hourly();
```

## Troubleshooting

### Can't Connect to IRC

1. **Check firewall** - Ensure outbound ports 6667/6697 are open
2. **Try different port** - Some ISPs block IRC ports
3. **Check SSL** - Try both SSL and non-SSL
4. **Verify server** - Server might be down

```bash
# Test connection manually
nc -zv irc.synirc.net 6667
openssl s_client -connect irc.synirc.net:6697
```

### Nick Already in Use

1. Choose a different nickname
2. Wait for the old connection to timeout
3. Use NickServ GHOST command if registered:
   ```
   /msg NickServ GHOST oldnick password
   ```

### Banned from Channel

1. Your nick may look like a bot - change it
2. You may have been flooding - reduce message rate
3. Contact channel ops if unclear

### Not Receiving Pre Data

1. Verify you're in the correct channels
2. Check channel modes - some require voice (+v)
3. Monitor raw IRC output for debugging:
   ```bash
   php artisan nntmux:irc --debug
   ```

## Pre Data Schema

Pre information is stored in the `predb` table:

```sql
CREATE TABLE predb (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255),          -- Release name
    nfo VARCHAR(255),            -- NFO filename
    size BIGINT,                 -- Size in bytes
    files INT,                   -- File count
    filename VARCHAR(255),       -- Primary filename
    nuked TINYINT DEFAULT 0,     -- Nuke status
    nukereason VARCHAR(255),     -- Why nuked
    category VARCHAR(255),       -- Scene section
    predate DATETIME,            -- When pred
    source VARCHAR(50),          -- IRC/API source
    requestid INT,               -- Request ID if any
    groups_id INT,               -- Matched group
    searched TINYINT DEFAULT 0,  -- Processing flag
    INDEX idx_title (title),
    INDEX idx_predate (predate)
);
```

## Using Pre Data

Pre data is automatically used during:

1. **Release naming** - Better names from pre information
2. **Categorization** - Scene sections map to categories
3. **Dupe checking** - Avoid duplicate releases
4. **Request filling** - Match requests to releases

### Manual Pre Lookup

```bash
php artisan tinker
>>> DB::table('predb')->where('title', 'like', '%Release.Name%')->first();
```

### Pre Statistics

Check your pre database status:

```sql
SELECT 
    DATE(predate) as date,
    COUNT(*) as releases
FROM predb 
WHERE predate > DATE_SUB(NOW(), INTERVAL 7 DAY)
GROUP BY DATE(predate)
ORDER BY date DESC;
```
