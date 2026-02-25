netshunt integrates with the [v2fly domain-list-community](https://github.com/v2fly/domain-list-community) — a curated database of 1400+ domain categories (google, netflix, facebook, tiktok, etc.). Instead of manually adding domains, you can import entire categories as shunts with one click.

## How It Works

1. netshunt downloads the compiled `dlc.dat` database from v2fly's GitHub releases
2. The database is parsed locally (protobuf format, ~10 MB)
3. You browse categories and import the ones you need
4. Each imported category becomes a shunt with all its domains pre-populated
5. Imported shunts are marked as read-only — entries are managed by geosite, not manually

## Web UI

Navigate to `/geosite` in the web dashboard.

### First Use

If no database has been downloaded yet, click **Download Database** to fetch the latest `dlc.dat` from GitHub.

### Browsing Categories

After downloading, you'll see:

- **Category count** and **last updated** date
- A searchable table of all categories with domain counts
- **Import** button next to each category

Use the search box to filter categories by name (e.g., type "youtube" to find it quickly).

### Importing a Category

Click **Import** next to a category name. This creates a new shunt with the category name containing all its domains. The shunt is enabled by default and appears on the Shunts page with a **geosite** badge.

### Removing an Import

Click **Remove** next to an already-imported category. This deletes the corresponding shunt.

### Updating the Database

Click **Update Database** to re-download the latest `dlc.dat` and refresh all imported shunts with updated domain lists. This is useful when v2fly adds new domains to categories you've imported.

## Geosite Shunts on the Shunts Page

Imported geosite shunts appear on the Shunts page like regular shunts but with differences:

- A yellow **geosite** badge next to the name
- Entries are read-only — no add/delete buttons
- Enable/disable toggle still works
- Delete still works (same as removing from the Geosite page)

To modify which domains are routed, manage the import from the Geosite page. To add custom domains alongside a geosite category, create a separate manual shunt.

## Domain Filtering

All four v2fly entry types are imported with their corresponding match type:

- **Domain** entries → suffix match (e.g., `google.com` matches all subdomains)
- **Full** entries → exact match (imported with `full:` prefix, e.g., `full:specific.google.com`)
- **Keyword** entries → substring match (imported with `keyword:` prefix, e.g., `keyword:google`)
- **Regex** entries → regular expression match (imported with `regexp:` prefix, e.g., `regexp:\.google\.`)

## Storage

The downloaded database is stored at `/opt/etc/netshunt/dlc.dat`. Imported categories are stored in the regular shunts file (`/opt/etc/netshunt/shunts.yaml`) with a `source` field that links them to their geosite category.

```yaml
shunts:
  - name: NETFLIX
    enabled: true
    source: "geosite:netflix"
    entries:
      - value: netflix.com
      - value: nflxext.com
      - value: nflximg.com
      # ...
```
