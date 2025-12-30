# TV & Movie Processing

NNTmux automatically matches releases to TV shows and movies using multiple metadata providers. This guide explains how the system works and how to troubleshoot issues.

## Overview

The TV and movie processing pipeline:

1. **Release Creation:** A release is created from collected Usenet headers
2. **Name Parsing:** The release name is parsed to extract show/movie name, season, episode, year, etc.
3. **Provider Lookup:** The system queries configured providers (TMDB, TVDB, TVMaze, Trakt)
4. **Matching:** The release is matched to a known show/movie in the database
5. **Episode Fetching:** For TV, episode information is downloaded if not already cached
6. **Metadata Storage:** Information is stored locally for future releases

## Metadata Providers

### Provider Priority

NNTmux queries providers in this order:

1. **TMDB (The Movie Database)** - Primary source for both movies and TV
2. **TVDB (TheTVDB)** - Fallback for TV shows
3. **TVMaze** - Additional TV metadata and scheduling
4. **Trakt** - User ratings and social features
5. **OMDB/IMDB** - Legacy movie data and ratings

### Configuring API Keys

All API keys are configured in your `.env` file:

```env
TMDB_API_KEY=your_key_here
TVDB_API_KEY=your_key_here
TRAKT_CLIENT_ID=your_key_here
TRAKT_CLIENT_SECRET=your_secret_here
OMDB_API_KEY=your_key_here
```

### Getting API Keys

| Service | URL | Purpose |
|---------|-----|---------|
| TMDB | https://www.themoviedb.org/settings/api | Movies & TV (Primary) |
| TVDB | https://thetvdb.com/dashboard/account/apikey | TV Shows (Fallback) |
| Trakt | https://trakt.tv/oauth/applications | User ratings |
| OMDB | https://www.omdbapi.com/apikey.aspx | Movie ratings |

---

## TV Processing

### How TV Matching Works

1. Release name is parsed: `Show.Name.S01E05.720p.HDTV.x264-GROUP`
   - Show: "Show Name"
   - Season: 1
   - Episode: 5

2. System searches local `videos` table for the show

3. If not found locally, queries TMDB/TVDB/TVMaze APIs

4. Once matched, fetches all episodes for the show

5. Links release to specific episode in `tv_episodes` table

### TV Processing Commands

| Command | Description |
|---------|-------------|
| `php artisan tv:reprocess-unmatched` | Reprocess all TV releases not matched to any show (videos_id = 0) |
| `php artisan tv:reprocess-missing-episodes` | Reprocess TV releases with matched shows but missing episodes |
| `php artisan tv:reprocess` | Reprocess a specific TV release by GUID |
| `php artisan postprocess:tv-pipeline` | Post process TV releases using pipelined providers |
| `php artisan nntmux:reset-tv-show` | Reset postprocessing for all releases of a specific show |

### Reprocessing Unmatched Releases

If you have TV releases that didn't match any show:

```bash
# Reprocess all unmatched TV releases (videos_id = 0)
php artisan tv:reprocess-unmatched
```

### Reprocessing Releases with Missing Episodes

If shows are matched but specific episodes aren't linked:

```bash
# Reprocess releases where show matched but episode didn't (videos_id > 0, tv_episodes_id = 0)
php artisan tv:reprocess-missing-episodes
```

### Reprocessing a Single Release

```bash
# Reprocess by GUID
php artisan tv:reprocess --guid=abc123def456
```

### Resetting a Show for Reprocessing

If a show's data is corrupted or you want to re-fetch everything:

```bash
# Reset all releases for a specific show
php artisan nntmux:reset-tv-show --videos_id=12345
```

### Finding Video IDs

To find a show's video ID:

```bash
php artisan tinker
>>> DB::table('videos')->where('title', 'like', '%Show Name%')->get(['id', 'title', 'tmdb', 'tvdb']);
```

Or via SQL:

```sql
SELECT id, title, tmdb, tvdb, tvmaze 
FROM videos 
WHERE title LIKE '%Show Name%';
```

### Check What Episodes Exist

```sql
SELECT series AS season, COUNT(*) AS episodes 
FROM tv_episodes 
WHERE videos_id = 12345 
GROUP BY series 
ORDER BY series;
```

---

## Movie Processing

### How Movie Matching Works

1. Release name is parsed: `Movie.Name.2023.1080p.BluRay.x264-GROUP`
   - Title: "Movie Name"
   - Year: 2023

2. System searches local `movieinfo` table

3. If not found, queries TMDB (primary) or OMDB

4. Stores movie metadata including:
   - Plot, cast, director
   - Ratings (IMDB, TMDB, Metacritic)
   - Poster and backdrop images
   - Genres, runtime, release date

### Movie Processing Commands

| Command | Description |
|---------|-------------|
| `php artisan nntmux:fetch-movie` | Force fetch/update movie data for a specific IMDb ID |
| `php artisan postprocess:guid` | Post process releases by GUID character |
| `php artisan nntmux:process-adult` | Process adult movie releases |

### Fetching Movie Data

```bash
# Fetch movie data for specific IMDb ID
php artisan nntmux:fetch-movie --imdb=tt1234567
```

### Post Processing

```bash
# Run general postprocessing by GUID
php artisan postprocess:guid
```

---

## Troubleshooting

### Release Not Matching

**1. Check the release name parsing:**

```bash
php artisan tinker
>>> use Blacklight\processing\tv\TvParser;
>>> $parser = new TvParser();
>>> $parser->parse('Show.Name.S01E05.720p.HDTV.x264-GROUP');
```

**2. Check if show exists in database:**

```sql
SELECT id, title, tmdb, tvdb FROM videos WHERE title LIKE '%Show Name%';
```

**3. Check release status:**

```sql
SELECT id, name, videos_id, tv_episodes_id 
FROM releases 
WHERE name LIKE '%Show.Name%' 
LIMIT 10;
```

### Episodes Missing for Specific Season

This is a common issue where Season 1 episodes exist but Season 2/3 don't.

**1. Check what seasons exist:**

```sql
SELECT series AS season, COUNT(*) AS episodes 
FROM tv_episodes 
WHERE videos_id = 12345 
GROUP BY series;
```

**2. Reprocess releases with missing episodes:**

```bash
php artisan tv:reprocess-missing-episodes
```

**3. Or reset the entire show:**

```bash
php artisan nntmux:reset-tv-show --videos_id=12345
```

### Wrong Show Matched

Sometimes a release matches the wrong show (common with short or generic names):

**1. Find the release:**

```sql
SELECT id, name, videos_id FROM releases WHERE name LIKE '%Release.Name%';
```

**2. Find the correct show:**

```sql
SELECT id, title FROM videos WHERE title LIKE '%Correct Show%';
```

**3. Update the release manually:**

```sql
UPDATE releases SET videos_id = correct_id, tv_episodes_id = 0 WHERE id = release_id;
```

**4. Reprocess the release:**

```bash
php artisan tv:reprocess --guid=<release_guid>
```

### German/Foreign Language Shows

Foreign language shows often have issues because:
- Different naming conventions
- Multiple language versions on providers
- Year suffixes vs original titles

**Solution:** 

1. Search TMDB directly for the correct show ID
2. Check if the show exists locally with a different name:
   ```sql
   SELECT * FROM videos WHERE tmdb = <tmdb_id>;
   ```
3. If needed, manually add or update the show

### API Rate Limiting

If you're hitting API rate limits:

- **TMDB:** 50 requests/second (usually not an issue)
- **TVDB:** Varies by subscription level
- **TVMaze:** No official limit but be respectful

**Solutions:**
- Reduce tmux processing threads
- Add delays between API calls in scheduler
- Use multiprocessing commands with lower thread counts

---

## Database Schema

### Key Tables

**videos** - TV show metadata
```sql
id              -- Internal ID
title           -- Show title
type            -- 0 = TV, 1 = Film
source          -- Provider source
tmdb            -- TMDB ID
tvdb            -- TVDB ID  
tvmaze          -- TVMaze ID
trakt           -- Trakt ID
imdb            -- IMDB ID
summary         -- Show description
started         -- First air date
finished        -- Last air date (if ended)
```

**tv_episodes** - Episode information
```sql
id              -- Internal ID
videos_id       -- FK to videos table
series          -- Season number
episode         -- Episode number
se_complete     -- Formatted string (S01E05)
title           -- Episode title
summary         -- Episode description
firstaired      -- Air date
tmdb            -- TMDB episode ID
tvdb            -- TVDB episode ID
```

**movieinfo** - Movie metadata
```sql
id              -- Internal ID
imdbid          -- IMDB ID
tmdbid          -- TMDB ID
title           -- Movie title
year            -- Release year
rating          -- Rating value
plot            -- Movie description
tagline         -- Movie tagline
genre           -- Genres
director        -- Director name
actors          -- Cast list
cover           -- Poster image flag
backdrop        -- Backdrop image flag
```

**releases** - Links to metadata
```sql
id              -- Release ID
name            -- Release name
guid            -- Unique identifier
videos_id       -- FK to videos (TV shows)
tv_episodes_id  -- FK to tv_episodes
movieinfo_id    -- FK to movieinfo
imdbid          -- IMDB ID (for movies)
categories_id   -- Category
```

---

## Best Practices

### 1. Keep API Keys Current

Expired or invalid keys cause silent failures. Test periodically:

```bash
# Check in tinker if keys work
php artisan tinker
>>> config('nntmux_api.tmdb_key');
```

### 2. Run Periodic Reprocessing

New episodes are added to shows regularly. Schedule weekly:

```bash
# Add to cron
0 3 * * 0 cd /var/www/nntmux && php artisan tv:reprocess-missing-episodes >> /dev/null 2>&1
```

### 3. Monitor Logs

Watch for API errors:

```bash
tail -f storage/logs/laravel.log | grep -iE "tv|movie|tmdb|tvdb|api"
```

### 4. Handle Anime Separately

Anime often uses absolute numbering (Episode 150) instead of S01E01 format. NNTmux has specific anime handling:

```bash
# Refresh anime data
php artisan anime:refresh

# Populate AniList data
php artisan nntmux:populate-anidb
```

### 5. Use Multiprocessing for Large Batches

For reprocessing many releases:

```bash
# Use multiprocessing for better performance
php artisan multiprocessing:postprocess
```

---

## Common Queries

### Find Unmatched TV Releases

```sql
SELECT COUNT(*) 
FROM releases r
JOIN categories c ON r.categories_id = c.id
WHERE c.parentid = 5000  -- TV category
AND r.videos_id = 0;
```

### Find Releases with Missing Episodes

```sql
SELECT COUNT(*) 
FROM releases r
JOIN categories c ON r.categories_id = c.id
WHERE c.parentid = 5000
AND r.videos_id > 0 
AND r.tv_episodes_id = 0;
```

### Find Shows Missing Seasons

```sql
SELECT v.id, v.title, 
       GROUP_CONCAT(DISTINCT te.series ORDER BY te.series) as seasons_in_db,
       COUNT(DISTINCT r.id) as release_count
FROM videos v
JOIN releases r ON r.videos_id = v.id
LEFT JOIN tv_episodes te ON te.videos_id = v.id
WHERE r.tv_episodes_id = 0
GROUP BY v.id, v.title
HAVING release_count > 5
ORDER BY release_count DESC
LIMIT 20;
```

### Find Unmatched Movies

```sql
SELECT COUNT(*) 
FROM releases r
JOIN categories c ON r.categories_id = c.id
WHERE c.parentid = 2000  -- Movie category
AND (r.imdbid IS NULL OR r.imdbid = '');
```
