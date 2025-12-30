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

- **TMDB:** Free at https://www.themoviedb.org/settings/api
- **TVDB:** Free at https://thetvdb.com/dashboard/account/apikey (requires account)
- **Trakt:** Free at https://trakt.tv/oauth/applications (create new app)
- **OMDB:** Free tier available at https://www.omdbapi.com/apikey.aspx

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

### The Episode Fetching Problem

A common issue: Season 1 episodes are fetched when a show is first matched, but when Season 2 releases appear later, those episodes aren't in the database.

**The Solution:** The updated TV processing pipeline now checks:
- Does this show have ANY episodes in the database?
- Does this show have episodes for THIS SPECIFIC SEASON?
- If the season is missing, fetch all episodes again

### Manual Episode Refresh

Use the `tv:refresh-episodes` command to manually refresh episode data:

```bash
# Refresh by video ID
php artisan tv:refresh-episodes --video-id=12345

# Refresh all shows with missing seasons
php artisan tv:refresh-episodes --missing-seasons

# Search by title
php artisan tv:refresh-episodes --title="Game of Thrones"

# Force re-fetch from specific provider
php artisan tv:refresh-episodes --video-id=12345 --provider=tmdb

# Delete existing episodes and re-fetch fresh
php artisan tv:refresh-episodes --video-id=12345 --delete-existing

# Preview without making changes
php artisan tv:refresh-episodes --missing-seasons --dry-run
```

### Finding Video IDs

To find a show's video ID:

```bash
php artisan tinker
>>> DB::table('videos')->where('title', 'like', '%Show Name%')->get(['id', 'title', 'tmdb', 'tvdb']);
```

Or check the `videos` table directly in your database.

### Reprocessing Unmatched Releases

```bash
# Reprocess all unmatched TV releases
php artisan nntmux:reprocess-tv

# Reprocess releases for specific category
php artisan nntmux:reprocess-tv --category=5000

# Limit number of releases to process
php artisan nntmux:reprocess-tv --limit=1000
```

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

### Reprocessing Movies

```bash
# Reprocess all unmatched movie releases
php artisan nntmux:reprocess-movies

# Update movie metadata
php artisan nntmux:update-movies

# Fetch missing movie images
php artisan nntmux:fetch-movie-images
```

## Troubleshooting

### Release Not Matching

**Check the release name parsing:**

```bash
php artisan tinker
>>> use Blacklight\processing\tv\TvParser;
>>> $parser = new TvParser();
>>> $parser->parse('Show.Name.S01E05.720p.HDTV.x264-GROUP');
```

**Check if show exists in database:**

```sql
SELECT * FROM videos WHERE title LIKE '%Show Name%';
```

**Check API connectivity:**

```bash
php artisan nntmux:test-apis
```

### Episodes Missing for Specific Season

1. Find the video ID:
   ```sql
   SELECT id, title, tmdb, tvdb FROM videos WHERE title LIKE '%Show Name%';
   ```

2. Check what episodes exist:
   ```sql
   SELECT series, COUNT(*) as episodes 
   FROM tv_episodes 
   WHERE videos_id = 12345 
   GROUP BY series;
   ```

3. Refresh episodes:
   ```bash
   php artisan tv:refresh-episodes --video-id=12345
   ```

### Wrong Show Matched

Sometimes a release matches the wrong show (common with short or generic names):

1. Find the release:
   ```sql
   SELECT id, name, videos_id FROM releases WHERE name LIKE '%Release.Name%';
   ```

2. Find the correct show:
   ```sql
   SELECT id, title FROM videos WHERE title LIKE '%Correct Show%';
   ```

3. Update the release:
   ```sql
   UPDATE releases SET videos_id = correct_id WHERE id = release_id;
   ```

4. Or add a regex to improve matching in the admin panel.

### German/Foreign Language Shows

Foreign language shows often have issues because:
- Different naming conventions
- Multiple language versions on providers
- Year suffixes vs original titles

**Solution:** Check TMDB directly for the correct show ID, then:

```bash
php artisan tinker
>>> DB::table('videos')->updateOrInsert(
...     ['tmdb' => 12345],
...     ['title' => 'Correct Title', 'source' => 1]
... );
```

### API Rate Limiting

If you're hitting API rate limits:

1. **TMDB:** 50 requests/second (usually not an issue)
2. **TVDB:** Varies by subscription
3. **TVMaze:** No official limit but be respectful

Reduce processing speed in tmux settings or add delays in the scheduler.

## Database Schema

### Key Tables

**videos** - TV show metadata
```
id, title, type, source, tmdb, tvdb, tvmaze, trakt, 
imdb, summary, started, finished
```

**tv_episodes** - Episode information
```
id, videos_id, series (season), episode, se_complete,
title, summary, firstaired, tmdb, tvdb
```

**movieinfo** - Movie metadata
```
id, imdbid, tmdbid, title, year, rating, plot,
tagline, genre, director, actors, cover, backdrop
```

**releases** - Links to metadata
```
id, name, videos_id, tv_episodes_id, movieinfo_id,
categories_id, ...
```

## Best Practices

1. **Keep API keys current** - Expired keys cause silent failures

2. **Run periodic refreshes** - New episodes are added to shows regularly
   ```bash
   # Add to cron weekly
   php artisan tv:refresh-episodes --missing-seasons
   ```

3. **Monitor logs** - Watch for API errors
   ```bash
   tail -f storage/logs/laravel.log | grep -i "tv\|movie\|tmdb\|tvdb"
   ```

4. **Use local caching** - NNTmux caches metadata to reduce API calls

5. **Handle anime separately** - Anime often uses different naming (absolute numbering vs S01E01)
