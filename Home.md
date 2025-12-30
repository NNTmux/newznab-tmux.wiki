# Welcome to the NNTmux Wiki

NNTmux is a modern Usenet indexer built on Laravel 12, designed for high performance and scalability. It automatically scans Usenet, collects headers, and organizes them into searchable releases with rich metadata from TMDB, TVDB, IMDB, and more.

---

## Quick Links

### Getting Started
- [Ubuntu Install Guide](Ubuntu-Install-guide) - Complete installation walkthrough
- [Installing Composer](Installing-Composer) - Composer setup instructions
- [Configuration Guide](Configuration) - All `.env` settings explained

### Core Documentation
- [Console Commands](Console-Commands) - All artisan commands reference
- [Database Tuning](Database-Tuning) - MariaDB/MySQL optimization
- [Search Engines](Search-Engines) - ManticoreSearch & Elasticsearch setup

### Features
- [TV & Movie Processing](TV-Movie-Processing) - How metadata matching works
- [IRC Pre Channels](IRC-Pre-Channels) - Pre-scraping configuration
- [Laravel Horizon](Laravel-Horizon) - Queue management dashboard

### Reference
- [API Documentation](NNTmux-API-version-2) - Newznab-compatible API
- [Maintenance Mode](Maintenance-mode) - Taking your site offline
- [Email Queue](Email-queue) - Email configuration
- [Troubleshooting](Troubleshooting) - Common issues and solutions

---

## Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| PHP | 8.2+ | 8.3+ |
| MariaDB | 10.6+ | 11.4+ |
| MySQL | 8.0+ | 8.0+ |
| Composer | 2.x | Latest |
| Node.js | 18+ | 20+ |
| OS | Ubuntu 22.04 | Ubuntu 24.04 |
| RAM | 4GB | 16GB+ |
| Disk | 50GB | 250GB+ SSD |

---

## Quick Start

```bash
# Clone repository
git clone https://github.com/NNTmux/newznab-tmux.git
cd newznab-tmux

# Install dependencies
composer install --no-dev --optimize-autoloader
npm install && npm run build

# Configure environment
cp .env.example .env
php artisan key:generate
nano .env  # Edit with your settings

# Setup database
php artisan migrate

# Run installer
php artisan nntmux:install

# Start processing
php artisan tmux:start
```

For detailed instructions, see the [Ubuntu Install Guide](Ubuntu-Install-guide).

---

## Key Features

### Processing
- **Multi-threaded processing** via tmux with parallel header retrieval, release creation, and post-processing
- **Multiprocessing commands** for high-performance parallel operations
- **Smart categorization** using pipeline-based release categorization

### Metadata
- **TV matching** from TMDB, TVDB, TVMaze, and Trakt
- **Movie matching** from TMDB, OMDB, and IMDB
- **Anime support** via AniList integration
- **Game metadata** from Steam and GiantBomb

### Search
- **ManticoreSearch** integration for fast full-text search
- **Elasticsearch** support as alternative
- **Offset-based parallel indexing** for high-performance population

### Monitoring
- **Laravel Horizon** for queue monitoring and management
- **Laravel Pulse** for application performance monitoring
- **Laravel Telescope** for debugging (development)

---

## Common Commands

### Processing Control
```bash
php artisan tmux:start          # Start processing
php artisan tmux:stop           # Stop processing
php artisan tmux:attach         # View processing
```

### TV Reprocessing
```bash
php artisan tv:reprocess-unmatched         # Reprocess unmatched TV releases
php artisan tv:reprocess-missing-episodes  # Fix releases with missing episodes
php artisan tv:reprocess --guid=xxx        # Reprocess specific release
```

### Maintenance
```bash
php artisan nntmux:optimize-tables   # Optimize database tables
php artisan pulse:clear              # Clear Pulse monitoring data
php artisan optimize:clear           # Clear all caches
```

### Search Indexes
```bash
php artisan manticore:create-indexes              # Create Manticore indexes
php artisan nntmux:populate --manticore --releases  # Populate releases
php artisan nntmux:populate --manticore --predb     # Populate PreDB
```

See [Console Commands](Console-Commands) for the complete reference.

---

## Getting Help

- **Discord:** [Join our server](https://discord.gg/GjgGSzkrjh)
- **IRC:** [Synirc](https://www.synirc.net/servers) - Channel **#tmux**
- **GitHub Issues:** [Report bugs](https://github.com/NNTmux/newznab-tmux/issues)
- **GitHub Discussions:** [Ask questions](https://github.com/NNTmux/newznab-tmux/discussions)

---

## Recent Updates

### Framework
- Updated to **Laravel 12** with latest features
- PHP 8.3 support with improved performance
- Modern frontend stack with Vite, Tailwind CSS, and Vue 3

### TV & Movie Processing
- Pipeline-based TV postprocessing with `postprocess:tv-pipeline`
- Commands for targeted reprocessing:
  - `tv:reprocess-unmatched` - Releases with no show match
  - `tv:reprocess-missing-episodes` - Releases with show but no episode match
- Reset shows for reprocessing with `nntmux:reset-tv-show`

### Search & Performance
- ManticoreSearch integration with `manticore:create-indexes`
- High-performance offset-based parallel index population
- Elasticsearch reindexing improvements

### Monitoring
- Laravel Pulse integration for real-time metrics
- Laravel Horizon for queue management
- System metrics collection with `metrics:collect`

### Processing
- Multiprocessing commands for parallel operations
- Improved release name fixing with multiple methods
- Enhanced categorization with pipeline architecture

---

## Project Links

- **Repository:** https://github.com/NNTmux/newznab-tmux
- **Packagist:** https://packagist.org/packages/nntmux/newznab-tmux
- **Patreon:** https://www.patreon.com/bePatron?u=6160908
