# Console Commands

NNTmux provides numerous Artisan commands for managing your indexer. Run any command with `-h` for help.

## Tmux Processing Engine

The main processing engine runs in tmux for multi-threaded operation.

```bash
# Start the tmux processing engine
php artisan tmux:start

# Stop tmux processing
php artisan tmux:stop

# Restart tmux processing
php artisan tmux:restart

# View tmux status
php artisan tmux:status
```

## Release Processing

### Header & Release Collection

```bash
# Update all active groups (download new headers)
php artisan nntmux:update

# Update specific group
php artisan nntmux:update --group="alt.binaries.teevee"

# Backfill groups (download older headers)
php artisan nntmux:backfill

# Create releases from collected headers
php artisan nntmux:releases

# Run post-processing on releases
php artisan nntmux:postprocess
```

### Release Management

```bash
# Process releases (complete workflow)
php artisan nntmux:process-releases

# Update release names using NFO, filenames, etc.
php artisan nntmux:update-releases

# Reprocess a specific release
php artisan nntmux:reprocess-release --id=12345

# Delete releases older than X days
php artisan nntmux:cleanup --days=365

# Delete releases by regex pattern
php artisan nntmux:delete-releases --regex="^SAMPLE"

# Remove duplicate releases
php artisan nntmux:remove-duplicates
```

## TV & Movie Processing

### TV Show Commands

```bash
# Reprocess all unmatched TV releases
php artisan nntmux:reprocess-tv

# Refresh TV episodes for a specific show by video ID
php artisan tv:refresh-episodes --video-id=12345

# Refresh episodes for all shows with missing seasons
php artisan tv:refresh-episodes --missing-seasons

# Search by title and refresh matching shows
php artisan tv:refresh-episodes --title="Breaking Bad"

# Delete existing episodes and re-fetch from specific provider
php artisan tv:refresh-episodes --video-id=12345 --provider=tmdb --delete-existing

# Preview what would be processed (dry run)
php artisan tv:refresh-episodes --missing-seasons --dry-run

# Update TV show information
php artisan nntmux:update-tv

# Fetch missing TV images/posters
php artisan nntmux:fetch-tv-images
```

### Movie Commands

```bash
# Reprocess unmatched movie releases
php artisan nntmux:reprocess-movies

# Update movie information
php artisan nntmux:update-movies

# Fetch missing movie images/posters
php artisan nntmux:fetch-movie-images
```

### Metadata Providers

```bash
# Test API connections
php artisan nntmux:test-apis

# Update data from TMDB
php artisan nntmux:tmdb-update

# Update data from TVDB
php artisan nntmux:tvdb-update

# Import TVMaze data
php artisan nntmux:tvmaze-import
```

## Search Engine Commands

### ManticoreSearch

```bash
# Create/rebuild ManticoreSearch indexes
php artisan nntmux:index-manticore

# Update ManticoreSearch indexes (incremental)
php artisan nntmux:index-manticore --update

# Optimize ManticoreSearch indexes
php artisan nntmux:manticore-optimize
```

### Elasticsearch

```bash
# Create/rebuild Elasticsearch indexes
php artisan nntmux:index-elasticsearch

# Update Elasticsearch indexes (incremental)
php artisan nntmux:index-elasticsearch --update

# Delete and recreate indexes
php artisan nntmux:index-elasticsearch --fresh
```

## Database Commands

### Maintenance

```bash
# Optimize database tables
php artisan nntmux:optimize-tables

# Analyze tables for query optimization
php artisan nntmux:analyze-tables

# Check and repair tables
php artisan nntmux:repair-tables

# Convert database collation
php artisan nntmux:convert-collation utf8mb4_unicode_ci
```

### Data Management

```bash
# Truncate pre-database table
php artisan nntmux:truncate-predb

# Import pre-database from external source
php artisan nntmux:import-predb --file=/path/to/predb.csv

# Export releases to CSV
php artisan nntmux:export-releases --output=/path/to/export.csv

# Purge old data from tables
php artisan nntmux:purge-old-data --days=365
```

### Laravel Pulse (if enabled)

```bash
# Purge old Pulse monitoring data
php artisan pulse:purge

# Clear all Pulse data
php artisan pulse:clear

# Check Pulse table sizes
php artisan pulse:check
```

## User Management

```bash
# Create admin user
php artisan nntmux:create-admin

# Create regular user
php artisan nntmux:create-user

# Reset user password
php artisan nntmux:reset-password --email=user@example.com

# List all users
php artisan nntmux:list-users

# Disable user account
php artisan nntmux:disable-user --email=user@example.com

# Enable user account
php artisan nntmux:enable-user --email=user@example.com

# Generate new API key for user
php artisan nntmux:regen-api-key --email=user@example.com
```

## Group Management

```bash
# List all groups
php artisan nntmux:list-groups

# Activate group
php artisan nntmux:activate-group "alt.binaries.teevee"

# Deactivate group
php artisan nntmux:deactivate-group "alt.binaries.spam"

# Reset group (delete all headers/releases)
php artisan nntmux:reset-group "alt.binaries.teevee"

# Import groups from preset
php artisan nntmux:import-groups --preset=standard
```

## IRC Commands

```bash
# Start IRC pre-scraper
php artisan nntmux:irc

# Test IRC connection
php artisan nntmux:irc-test

# Import pre-data from IRC logs
php artisan nntmux:import-pre-logs
```

## Cache & Queue Commands

```bash
# Clear all caches
php artisan cache:clear
php artisan config:clear
php artisan route:clear
php artisan view:clear

# Rebuild caches (production)
php artisan config:cache
php artisan route:cache
php artisan view:cache

# Process queued jobs
php artisan queue:work

# List failed jobs
php artisan queue:failed

# Retry failed jobs
php artisan queue:retry all

# Clear failed jobs
php artisan queue:flush
```

## Testing & Diagnostics

```bash
# Test NNTP server connection
php artisan nntmux:test-nntp

# Test all configured API keys
php artisan nntmux:test-apis

# Show system information
php artisan nntmux:info

# Check system requirements
php artisan nntmux:check-requirements

# Run all tests
php artisan test
```

## Scheduler

For automated processing, add to your crontab:

```bash
* * * * * cd /var/www/nntmux && php artisan schedule:run >> /dev/null 2>&1
```

The scheduler will automatically run configured tasks like:
- Updating groups
- Post-processing releases
- Cleaning old data
- Optimizing tables
- Updating metadata

View scheduled tasks:

```bash
php artisan schedule:list
```
