# Search Engines

NNTmux supports full-text search through two search engines: ManticoreSearch (recommended) and Elasticsearch.

## Overview

Full-text search enables:
- Fast release name searching
- Fuzzy matching for typos
- Weighted relevance scoring
- Advanced query syntax

Without a search engine, NNTmux falls back to MySQL LIKE queries which are significantly slower.

## ManticoreSearch (Recommended)

ManticoreSearch is a fork of Sphinx optimized for modern workloads. It's lighter than Elasticsearch and well-suited for NNTmux.

### Installation

```bash
# Add repository (Debian/Ubuntu)
wget https://repo.manticoresearch.com/manticore-repo.noarch.deb
sudo dpkg -i manticore-repo.noarch.deb
sudo apt update

# Install
sudo apt install manticore manticore-columnar-lib

# Start service
sudo systemctl enable manticore
sudo systemctl start manticore

# Verify
mysql -h 127.0.0.1 -P 9306 -e "SHOW STATUS"
```

### Configuration

Add to your `.env`:

```env
SEARCH_ENGINE=manticore
MANTICORE_HOST=127.0.0.1
MANTICORE_PORT=9308
MANTICORE_INDEX=releases
```

ManticoreSearch configuration file (`/etc/manticoresearch/manticore.conf`):

```
searchd {
    listen = 127.0.0.1:9306:mysql
    listen = 127.0.0.1:9308:http
    
    log = /var/log/manticore/searchd.log
    query_log = /var/log/manticore/query.log
    pid_file = /run/manticore/searchd.pid
    
    # Memory settings
    rt_mem_limit = 512M
    
    # Query settings
    max_packet_size = 128M
    
    # Threading
    workers = threads
    binlog_path = /var/lib/manticore/binlog
}
```

### Building Indexes

```bash
# Create/rebuild full index
php artisan nntmux:index-manticore

# Update index incrementally (faster)
php artisan nntmux:index-manticore --update

# Rebuild specific tables only
php artisan nntmux:index-manticore --table=releases
```

### Index Maintenance

```bash
# Optimize indexes (run weekly)
php artisan nntmux:manticore-optimize

# Check index status
mysql -h 127.0.0.1 -P 9306 -e "SHOW INDEX releases STATUS"

# Truncate and rebuild
php artisan nntmux:index-manticore --fresh
```

### Query Testing

```sql
-- Connect to ManticoreSearch
mysql -h 127.0.0.1 -P 9306

-- Test search
SELECT id, name, WEIGHT() as relevance 
FROM releases 
WHERE MATCH('game of thrones')
ORDER BY relevance DESC
LIMIT 10;

-- With filters
SELECT * FROM releases 
WHERE MATCH('ubuntu') 
AND categories_id = 5000
LIMIT 20;
```

## Elasticsearch

Elasticsearch is more feature-rich but requires more resources.

### Installation

```bash
# Add repository
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
echo "deb https://artifacts.elastic.co/packages/8.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-8.x.list

# Install
sudo apt update
sudo apt install elasticsearch

# Configure memory (edit /etc/elasticsearch/jvm.options)
# -Xms2g
# -Xmx2g

# Start service
sudo systemctl enable elasticsearch
sudo systemctl start elasticsearch

# Verify
curl -X GET "localhost:9200/_cluster/health?pretty"
```

### Configuration

Add to your `.env`:

```env
SEARCH_ENGINE=elasticsearch
ELASTICSEARCH_HOST=127.0.0.1
ELASTICSEARCH_PORT=9200
ELASTICSEARCH_INDEX=nntmux
ELASTICSEARCH_USERNAME=              # Optional
ELASTICSEARCH_PASSWORD=              # Optional
```

Elasticsearch configuration (`/etc/elasticsearch/elasticsearch.yml`):

```yaml
cluster.name: nntmux
node.name: node-1

path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch

network.host: 127.0.0.1
http.port: 9200

# Disable security for local-only access
xpack.security.enabled: false

# Index settings
indices.memory.index_buffer_size: 20%

# Search settings
search.max_buckets: 100000
```

### Building Indexes

```bash
# Create/rebuild index
php artisan nntmux:index-elasticsearch

# Update incrementally
php artisan nntmux:index-elasticsearch --update

# Delete and recreate
php artisan nntmux:index-elasticsearch --fresh
```

### Index Maintenance

```bash
# Check index status
curl -X GET "localhost:9200/_cat/indices?v"

# Check index health
curl -X GET "localhost:9200/nntmux/_stats?pretty"

# Force merge (optimize)
curl -X POST "localhost:9200/nntmux/_forcemerge?max_num_segments=1"
```

### Query Testing

```bash
# Simple search
curl -X GET "localhost:9200/nntmux/_search?pretty" -H 'Content-Type: application/json' -d'
{
  "query": {
    "match": {
      "name": "game of thrones"
    }
  }
}'

# With filters
curl -X GET "localhost:9200/nntmux/_search?pretty" -H 'Content-Type: application/json' -d'
{
  "query": {
    "bool": {
      "must": { "match": { "name": "ubuntu" } },
      "filter": { "term": { "categories_id": 5000 } }
    }
  }
}'
```

## Comparison

| Feature | ManticoreSearch | Elasticsearch |
|---------|-----------------|---------------|
| Memory Usage | Lower | Higher |
| Setup Complexity | Simple | Moderate |
| Query Speed | Fast | Fast |
| Relevance Tuning | Good | Excellent |
| Clustering | Limited | Full Support |
| Resource Cost | Low | High |
| NNTmux Integration | Native | Native |

**Recommendation:** Use ManticoreSearch for single-server setups. Use Elasticsearch if you need advanced features or clustering.

## Keeping Indexes Updated

### Automatic Updates

Add to your Laravel scheduler (`app/Console/Kernel.php`):

```php
// Update search index every 5 minutes
$schedule->command('nntmux:index-manticore --update')
    ->everyFiveMinutes()
    ->withoutOverlapping();
```

Or via cron:
```bash
*/5 * * * * cd /var/www/nntmux && php artisan nntmux:index-manticore --update >> /dev/null 2>&1
```

### Manual Sync

If releases aren't appearing in search:

```bash
# Check last indexed release
php artisan tinker
>>> DB::table('releases')->max('searchsynced');

# Force full reindex
php artisan nntmux:index-manticore --fresh
```

## Troubleshooting

### Search Returns No Results

1. **Check index exists:**
   ```bash
   # ManticoreSearch
   mysql -h 127.0.0.1 -P 9306 -e "SHOW TABLES"
   
   # Elasticsearch
   curl localhost:9200/_cat/indices
   ```

2. **Check index has data:**
   ```bash
   # ManticoreSearch
   mysql -h 127.0.0.1 -P 9306 -e "SELECT COUNT(*) FROM releases"
   
   # Elasticsearch
   curl localhost:9200/nntmux/_count
   ```

3. **Rebuild index:**
   ```bash
   php artisan nntmux:index-manticore --fresh
   ```

### Search is Slow

1. **Check memory allocation**
2. **Optimize indexes:**
   ```bash
   php artisan nntmux:manticore-optimize
   # Or for Elasticsearch:
   curl -X POST "localhost:9200/nntmux/_forcemerge"
   ```
3. **Check for complex queries in logs**

### Index Out of Sync

New releases not appearing in search:

1. Check cron/scheduler is running
2. Check for errors in logs
3. Run manual update:
   ```bash
   php artisan nntmux:index-manticore --update
   ```

### Connection Refused

1. **Check service is running:**
   ```bash
   sudo systemctl status manticore
   # or
   sudo systemctl status elasticsearch
   ```

2. **Check port is listening:**
   ```bash
   ss -tlnp | grep 9308   # ManticoreSearch HTTP
   ss -tlnp | grep 9200   # Elasticsearch
   ```

3. **Check firewall:**
   ```bash
   sudo ufw status
   ```

## Performance Tuning

### ManticoreSearch

```conf
# /etc/manticoresearch/manticore.conf
searchd {
    # Increase for large indexes
    rt_mem_limit = 1G
    
    # Thread pool
    workers = threads
    
    # Binary log for crash recovery
    binlog_path = /var/lib/manticore/binlog
}
```

### Elasticsearch

```yaml
# /etc/elasticsearch/elasticsearch.yml

# Heap size (set in jvm.options too)
# Should be max 50% of RAM, never more than 31GB

# Index settings
indices.memory.index_buffer_size: 30%
indices.queries.cache.size: 20%

# Thread pools
thread_pool.search.size: 8
thread_pool.search.queue_size: 1000
```

JVM options (`/etc/elasticsearch/jvm.options`):
```
-Xms4g
-Xmx4g
```
