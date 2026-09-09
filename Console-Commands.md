# Console Commands

NNTmux provides numerous Artisan commands for managing your indexer. Run any command with `-h` or `--help` for detailed options.

```bash
php artisan command:name --help
```

---

## Table of Contents

- [Tmux Processing Engine](#tmux-processing-engine)
- [Update & Backfill](#update--backfill)
- [Release Processing](#release-processing)
- [TV Processing](#tv-processing)
- [Movie Processing](#movie-processing)
- [Multiprocessing](#multiprocessing)
- [Search Engines](#search-engines)
- [Database & Maintenance](#database--maintenance)
- [IRC Scraper](#irc-scraper)
- [User Management](#user-management)
- [Queue Management](#queue-management)
- [Cache & Optimization](#cache--optimization)
- [Installation & Updates](#installation--updates)

---

## Tmux Processing Engine

The main processing engine runs in tmux for multi-threaded operation.

| Command | Description |
|---------|-------------|
| `php artisan tmux:start` | Start tmux processing session |
| `php artisan tmux:stop` | Stop tmux processing session |
| `php artisan tmux:attach` | Attach to the tmux processing session |
| `php artisan tmux:monitor` | Monitor and manage tmux processing panes |

### Usage Examples

```bash
# Start processing
php artisan tmux:start

# Stop processing
php artisan tmux:stop

# Attach to view processing
php artisan tmux:attach

# Monitor panes
php artisan tmux:monitor
```

The main monitor shows `yEnc Decoder:` below `Postprocess:`. See [RapidYenc](RapidYenc#confirm-the-selected-decoder-in-tmux) for building the native library and interpreting this status.

### Tmux Keyboard Shortcuts

Once attached to tmux:
- `Ctrl+A, D` - Detach from session
- `Ctrl+A, [` - Enter scroll mode
- `Ctrl+A, c` - Create new window
- `Ctrl+A, n` - Next window

---

## Update & Backfill

Commands for downloading headers and backfilling groups.

| Command | Description |
|---------|-------------|
| `php artisan update:binaries` | Update binaries for a specific group or all groups |
| `php artisan update:backfill` | Backfill groups by various methods |
| `php artisan update:postprocess` | Post-process releases by type |
| `php artisan backfill:group` | Backfill a specific usenet group |
| `php artisan group:update-all` | Do a single group (update_binaries/backFill/update_releases/postprocess) |
| `php artisan group:update-headers` | Update a single group's article headers |
| `php artisan groups:update` | Update first/last article numbers for all active groups |
| `php artisan articles:get-range` | Get a range of article headers for a group |

### Usage Examples

```bash
# Update all active groups
php artisan update:binaries

# Backfill a specific group
php artisan backfill:group --group="alt.binaries.teevee"

# Update headers for one group
php artisan group:update-headers --group="alt.binaries.movies"

# Run full update cycle for a group
php artisan group:update-all
```

---

## Release Processing

Commands for creating and managing releases.

| Command | Description |
|---------|-------------|
| `php artisan releases:process` | Process releases for a specific group or all groups |
| `php artisan releases:fix-names` | Fix release names using various methods (NFO, filename, Par2, etc.) |
| `php artisan releases:fix-names-group` | Fix release names using group-based processing |
| `php artisan releases:remove-crap` | Remove crap releases based on various criteria |
| `php artisan releases:additional` | Run additional postprocessing for a specific release by GUID or ID |
| `php artisan releases:fetch-samples` | Fetch/generate samples for releases with jpgstatus = 0 |
| `php artisan nntmux:delete-releases` | Delete releases based on specified criteria |
| `php artisan nntmux:recategorize-releases` | Re-categorize releases based on their name and group |
| `php artisan nntmux:remove-bad` | Update releases with passworded files and remove bad releases |
| `php artisan nntmux:nzbclean` | Find NZBs without releases, or releases without NZBs |

### Usage Examples

```bash
# Process releases for all groups
php artisan releases:process

# Fix release names
php artisan releases:fix-names

# Remove unwanted releases
php artisan releases:remove-crap

# Run additional postprocessing for a specific release
php artisan releases:additional --guid=abc123

# Recategorize releases
php artisan nntmux:recategorize-releases

# Delete releases matching criteria
php artisan nntmux:delete-releases --help
```

---

## TV Processing

Commands for TV show matching and processing.

| Command | Description |
|---------|-------------|
| `php artisan tv:reprocess` | Reprocess a specific TV release by GUID to rematch it |
| `php artisan tv:reprocess-unmatched` | Reprocess all TV releases not matched to any show (videos_id = 0) |
| `php artisan tv:reprocess-missing-episodes` | Reprocess TV releases with matched shows but missing episodes (videos_id > 0, tv_episodes_id = 0) |
| `php artisan postprocess:tv-pipeline` | Post process TV releases by GUID character using pipelined providers |
| `php artisan nntmux:reset-tv-show` | Reset postprocessing for all TV releases belonging to a specific videos_id |

### Usage Examples

```bash
# Reprocess all unmatched TV releases
php artisan tv:reprocess-unmatched

# Reprocess releases with shows matched but episodes missing
php artisan tv:reprocess-missing-episodes

# Reprocess a specific TV release by GUID
php artisan tv:reprocess --guid=abc123def456

# Reset a TV show for reprocessing
php artisan nntmux:reset-tv-show --videos_id=12345

# Run TV pipeline postprocessing
php artisan postprocess:tv-pipeline
```

### Finding Video IDs

To find a show's video ID for use with reset commands:

```bash
php artisan tinker
>>> DB::table('videos')->where('title', 'like', '%Show Name%')->get(['id', 'title', 'tmdb', 'tvdb']);
```

---

## Movie Processing

Commands for movie matching and processing.

| Command | Description |
|---------|-------------|
| `php artisan nntmux:fetch-movie` | Force fetch/update movie data for a specific IMDb ID from external providers |
| `php artisan nntmux:process-adult` | Process adult movie releases using the pipeline-based scraper |
| `php artisan postprocess:guid` | Post process releases by GUID character |

### Usage Examples

```bash
# Fetch movie data for specific IMDb ID
php artisan nntmux:fetch-movie --imdb=tt1234567

# Process adult releases
php artisan nntmux:process-adult

# Post process by GUID
php artisan postprocess:guid
```

---

## Multiprocessing

Commands for parallel processing using multiple threads.

| Command | Description |
|---------|-------------|
| `php artisan multiprocessing:binaries` | Download new headers for all active groups using multiprocessing |
| `php artisan multiprocessing:backfill` | Backfill all backfill-enabled groups using multiprocessing |
| `php artisan multiprocessing:releases` | Create releases, delete unwanted releases, and categorize using multiprocessing |
| `php artisan multiprocessing:postprocess` | Post-process releases using multiprocessing |
| `php artisan multiprocessing:fixrelnames` | Fix release names using multiprocessing |
| `php artisan multiprocessing:safe` | Safe binaries or backfill update using multiprocessing |
| `php artisan multiprocessing:update-per-group` | Download headers, backfill, create releases, and post-process per group |

### Usage Examples

```bash
# Download headers with multiprocessing
php artisan multiprocessing:binaries

# Create releases with multiprocessing
php artisan multiprocessing:releases

# Full per-group processing
php artisan multiprocessing:update-per-group
```

---

## Search Engines

Commands for ManticoreSearch and Elasticsearch.

### ManticoreSearch

| Command | Description |
|---------|-------------|
| `php artisan manticore:create-indexes` | Create Manticore Search indexes based on configuration |
| `php artisan nntmux:populate --manticore --releases` | Populate Manticore with releases |
| `php artisan nntmux:populate --manticore --predb` | Populate Manticore with PreDB data |
| `php artisan nntmux:check-index` | Check if data exists in search indexes |

### Elasticsearch

| Command | Description |
|---------|-------------|
| `php artisan nntmux:create-es-indexes` | Create ElasticSearch indexes |
| `php artisan nntmux:populate --elastic --releases` | Populate Elasticsearch with releases |
| `php artisan nntmux:populate --elastic --predb` | Populate Elasticsearch with PreDB data |
| `php artisan nntmux:reindex_es` | Reindex Elasticsearch releases and predb indexes |

### Offset-based Population (High Performance)

| Command | Description |
|---------|-------------|
| `php artisan nntmux:offset-populate` | Populate search indexes using offset-based parallel processing |
| `php artisan nntmux:offset-worker` | Offset-based worker process for parallel index population |

### Usage Examples

```bash
# ManticoreSearch setup
php artisan manticore:create-indexes
php artisan nntmux:populate --manticore --releases
php artisan nntmux:populate --manticore --predb

# Elasticsearch setup
php artisan nntmux:create-es-indexes
php artisan nntmux:populate --elastic --releases
php artisan nntmux:populate --elastic --predb

# Check index status
php artisan nntmux:check-index

# High-performance parallel population
php artisan nntmux:offset-populate
```

---

## Database & Maintenance

Commands for database maintenance and optimization.

| Command | Description |
|---------|-------------|
| `php artisan nntmux:optimize-tables` | Check and optimize database tables |
| `php artisan nntmux:resetdb` | Reset database to blank state (retains settings) |
| `php artisan nntmux:reset-truncate` | Remove releases with no NZBs, reset groups, truncate article tables |
| `php artisan nntmux:resetpp` | Reset all, multiple, or single release category postprocessing |
| `php artisan nntmux:import-nzbs` | Import NZB files for indexing |
| `php artisan nntmux:find-size-mismatches` | Find releases where size differs from release_files total |
| `php artisan clean:directories` | Clean up directories |

### PreDB Commands

| Command | Description |
|---------|-------------|
| `php artisan predb:check` | Check releases against PreDB for matches |
| `php artisan match:prefiles` | Try to match release filenames to PreDB filenames |

### Usage Examples

```bash
# Optimize tables
php artisan nntmux:optimize-tables

# Reset postprocessing for a category
php artisan nntmux:resetpp --category=5000

# Check releases against PreDB
php artisan predb:check

# Import NZB files
php artisan nntmux:import-nzbs --path=/path/to/nzbs

# Find size mismatches
php artisan nntmux:find-size-mismatches --direction=bigger
```

---

## IRC Scraper

Command for scraping IRC pre-channels.

| Command | Description |
|---------|-------------|
| `php artisan irc:scrape` | Scrape IRC for PRE information |

### Usage

```bash
# Start IRC scraper
php artisan irc:scrape
```

Configure IRC settings in your `.env` file:

```env
SCRAPE_IRC_SERVER=irc.synirc.net
SCRAPE_IRC_PORT=6697
SCRAPE_IRC_TLS=true
SCRAPE_IRC_USERNAME=YourUniqueNickname
```

---

## User Management

Commands for managing users and roles.

| Command | Description |
|---------|-------------|
| `php artisan nntmux:delete-unverified-users` | Delete unverified users from site |
| `php artisan nntmux:purge-deleted-accounts` | Permanently remove accounts soft deleted 6+ months ago |
| `php artisan nntmux:update-expired-roles` | Update users whose role has expired |
| `php artisan nntmux:disable-expired-promotions` | Disable role promotions past their end date |
| `php artisan nntmux:backfill-user-activity-stats` | Backfill user activity stats from existing data |
| `php artisan role:manage` | Manage role stacking for users |
| `php artisan permission:create-role` | Create a role |
| `php artisan permission:create-permission` | Create a permission |
| `php artisan permission:assign-role` | Assign a role to a user |
| `php artisan permission:show` | Show table of roles and permissions |
| `php artisan permission:cache-reset` | Reset the permission cache |

### Usage Examples

```bash
# Delete unverified users
php artisan nntmux:delete-unverified-users

# Update expired user roles
php artisan nntmux:update-expired-roles

# Show roles and permissions
php artisan permission:show
```

---

## Queue Management

Commands for managing Laravel queues.

| Command | Description |
|---------|-------------|
| `php artisan queue:work` | Start processing jobs on the queue |
| `php artisan queue:listen` | Listen to a given queue |
| `php artisan queue:failed` | List all failed queue jobs |
| `php artisan queue:retry` | Retry a failed queue job |
| `php artisan queue:flush` | Flush all failed queue jobs |
| `php artisan queue:clear` | Delete all jobs from the specified queue |
| `php artisan queue:restart` | Restart queue worker daemons |
| `php artisan queue:monitor` | Monitor the size of specified queues |
| `php artisan queue:pause` | Pause job processing for a queue |
| `php artisan queue:resume` | Resume job processing for a paused queue |

### Laravel Horizon

| Command | Description |
|---------|-------------|
| `php artisan horizon` | Start Horizon supervisor |
| `php artisan horizon:status` | Get current status of Horizon |
| `php artisan horizon:pause` | Pause the master supervisor |
| `php artisan horizon:continue` | Continue processing jobs |
| `php artisan horizon:terminate` | Terminate the master supervisor |
| `php artisan horizon:snapshot` | Store a snapshot of queue metrics |
| `php artisan horizon:clear` | Delete all jobs from specified queue |
| `php artisan horizon:purge` | Terminate rogue Horizon processes |
| `php artisan horizon:list` | List all deployed machines |
| `php artisan horizon:supervisors` | List all supervisors |

### Laravel Pulse (Monitoring)

| Command | Description |
|---------|-------------|
| `php artisan pulse:check` | Take a snapshot of current server pulse |
| `php artisan pulse:work` | Process incoming Pulse data |
| `php artisan pulse:clear` | Delete all Pulse data from storage |
| `php artisan pulse:restart` | Restart running work and check commands |

### Usage Examples

```bash
# Start queue worker
php artisan queue:work

# List failed jobs
php artisan queue:failed

# Retry all failed jobs
php artisan queue:retry all

# Clear failed jobs
php artisan queue:flush

# Clear Pulse data (helps with disk space)
php artisan pulse:clear

# Start Horizon
php artisan horizon
```

---

## Cache & Optimization

Commands for managing application cache and optimization.

| Command | Description |
|---------|-------------|
| `php artisan cache:clear` | Flush the application cache |
| `php artisan cache:forget` | Remove an item from the cache |
| `php artisan config:cache` | Create a cache file for faster configuration loading |
| `php artisan config:clear` | Remove the configuration cache file |
| `php artisan route:cache` | Create a route cache file |
| `php artisan route:clear` | Remove the route cache file |
| `php artisan view:cache` | Compile all Blade templates |
| `php artisan view:clear` | Clear all compiled view files |
| `php artisan optimize` | Cache framework bootstrap, configuration, and metadata |
| `php artisan optimize:clear` | Remove all cached bootstrap files |

### Usage Examples

```bash
# Clear all caches
php artisan optimize:clear

# Rebuild caches for production
php artisan optimize
php artisan config:cache
php artisan route:cache
php artisan view:cache

# Clear specific cache
php artisan cache:clear
```

---

## Installation & Updates

Commands for installing and updating NNTmux.

| Command | Description |
|---------|-------------|
| `php artisan nntmux:install` | Install NNTmux |
| `php artisan nntmux:all` | Update NNTmux installation with improved performance |
| `php artisan nntmux:git` | Update NNTmux from git repository |
| `php artisan nntmux:composer` | Update composer dependencies with optimizations |
| `php artisan nntmux:db` | Update NNTmux database with enhanced safety |
| `php artisan migrate` | Run database migrations |
| `php artisan migrate:status` | Show status of each migration |

### Usage Examples

```bash
# Fresh installation
php artisan nntmux:install

# Update from git and run all updates
php artisan nntmux:all

# Just update git
php artisan nntmux:git

# Just run migrations
php artisan migrate
```

---

## Additional Commands

### Anime

| Command | Description |
|---------|-------------|
| `php artisan anime:refresh` | Fetch and refresh AniList data for anime releases |
| `php artisan anime:migrate-covers` | Migrate anime cover files to new format |
| `php artisan nntmux:populate-anidb` | Populate AniList table (replaces AniDB) |

### Steam/Games

| Command | Description |
|---------|-------------|
| `php artisan nntmux:populate-steam-apps` | Populate Steam apps table |
| `php artisan steam:lookup` | Look up a game on Steam by title |
| `php artisan steam:search` | Search for games in local Steam database |

### Statistics

| Command | Description |
|---------|-------------|
| `php artisan nntmux:collect-stats` | Collect and store various statistics about the site |
| `php artisan metrics:collect` | Collect and store current system metrics (CPU/RAM) |

### Binaries

| Command | Description |
|---------|-------------|
| `php artisan binaries:part-repair` | Do part repair for a group |

### Cloudflare

| Command | Description |
|---------|-------------|
| `php artisan cloudflare:reload` | Reload trust proxies IPs and store in cache |
| `php artisan cloudflare:view` | View list of trust proxies IPs stored in cache |

### Testing

| Command | Description |
|---------|-------------|
| `php artisan nntmux:test-categorization` | Test the pipeline-based categorization service |
| `php artisan captcha:status` | Check CAPTCHA configuration status |

---

## Scheduler

For automated processing, add to your crontab:

```bash
crontab -e
```

Add this line:

```
* * * * * cd /var/www/nntmux && php artisan schedule:run >> /dev/null 2>&1
```

View scheduled tasks:

```bash
php artisan schedule:list
```

---

## Getting Help

For any command, use `--help` to see all available options:

```bash
php artisan tv:reprocess-unmatched --help
php artisan nntmux:populate --help
php artisan releases:fix-names --help
```
