# Database Schema

Recipe Keeper uses a relational database (PostgreSQL or SQLite) to store recipes, cookbooks, tags, and video metadata. This document describes the complete schema.

## Overview

The core tables are:
- **recipes** — Recipe definitions with ingredients, steps, metadata
- **recipe_tags** — Tag associations for recipes (cuisine, technique, diet, etc.)
- **cookbooks** — Compiled cookbook metadata and PDF tracking
- **video_queue** — Video production queue with narration and distribution status

All table names are prefixed with `recipes_` to avoid conflicts.

---

## Tables

### recipes

Stores complete recipe information including ingredients, steps, stories, and cooking metadata.

```sql
CREATE TABLE recipes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title TEXT NOT NULL,
    slug TEXT UNIQUE NOT NULL,
    story TEXT,
    cuisine TEXT,
    meal_type TEXT CHECK (meal_type IN ('breakfast','lunch','dinner','snack','dessert')),
    occasion TEXT CHECK (occasion IN ('weeknight','sunday','holiday','party','quick')),
    prep_time INTEGER,
    cook_time INTEGER,
    servings INTEGER DEFAULT 4,
    difficulty TEXT DEFAULT 'easy' CHECK (difficulty IN ('easy','medium')),
    ingredients JSONB NOT NULL DEFAULT '[]',
    steps JSONB NOT NULL DEFAULT '[]',
    pro_tip TEXT,
    flavor_profile JSONB DEFAULT '{}',
    source TEXT DEFAULT 'generated' CHECK (source IN ('generated','scraped','original')),
    source_url TEXT,
    video_id TEXT,
    video_status TEXT DEFAULT 'pending',
    cookbook_volume INTEGER,
    featured BOOLEAN DEFAULT false,
    published BOOLEAN DEFAULT false,
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now()
);
```

**Columns:**

| Column | Type | Nullable | Default | Notes |
|--------|------|----------|---------|-------|
| `id` | UUID | No | `gen_random_uuid()` | Unique recipe identifier |
| `title` | TEXT | No | — | Recipe name (e.g., "Classic Lasagna") |
| `slug` | TEXT | No | — | URL-friendly version of title (e.g., "classic-lasagna"), auto-generated, unique |
| `story` | TEXT | Yes | NULL | 2-3 sentence personal narrative about the recipe |
| `cuisine` | TEXT | Yes | NULL | Cuisine type (e.g., "italian", "mexican", "american") |
| `meal_type` | TEXT | Yes | NULL | **Enum:** breakfast, lunch, dinner, snack, dessert |
| `occasion` | TEXT | Yes | NULL | **Enum:** weeknight, sunday, holiday, party, quick |
| `prep_time` | INTEGER | Yes | NULL | Prep time in minutes |
| `cook_time` | INTEGER | Yes | NULL | Cook time in minutes |
| `servings` | INTEGER | No | 4 | Number of servings produced |
| `difficulty` | TEXT | No | 'easy' | **Enum:** easy, medium |
| `ingredients` | JSONB | No | '[]' | Array of ingredient objects (see below) |
| `steps` | JSONB | No | '[]' | Array of instruction step objects (see below) |
| `pro_tip` | TEXT | Yes | NULL | Single most important technique for success |
| `flavor_profile` | JSONB | No | '{}' | Flavor dimensions (see below) |
| `source` | TEXT | No | 'generated' | **Enum:** generated (AI), scraped (web), original (manual) |
| `source_url` | TEXT | Yes | NULL | URL if scraped from web |
| `video_id` | TEXT | Yes | NULL | YouTube/TikTok video identifier |
| `video_status` | TEXT | No | 'pending' | Status of video production (pending, rendering, published, failed) |
| `cookbook_volume` | INTEGER | Yes | NULL | If included in a cookbook, which volume number |
| `featured` | BOOLEAN | No | false | Highlight in collection index |
| `published` | BOOLEAN | No | false | Include in public outputs (cookbooks, videos) |
| `created_at` | TIMESTAMPTZ | No | `now()` | Record creation timestamp |
| `updated_at` | TIMESTAMPTZ | No | `now()` | Last modification timestamp |

**Indexes:**
```sql
CREATE INDEX recipes_slug_idx ON recipes (slug);
CREATE INDEX recipes_cuisine_idx ON recipes (cuisine);
CREATE INDEX recipes_meal_type_idx ON recipes (meal_type);
CREATE INDEX recipes_published_idx ON recipes (published);
```

---

### Ingredient JSON Structure

Each recipe's `ingredients` column contains a JSONB array of ingredient objects:

```json
[
  {
    "amount": "2",
    "unit": "pounds",
    "item": "chicken thighs",
    "note": "bone-in works best"
  },
  {
    "amount": "3",
    "unit": "tablespoons",
    "item": "olive oil"
  }
]
```

**Fields:**
- `amount` (string) — Quantity (e.g., "2", "1.5", "3-4")
- `unit` (string) — Measurement unit (e.g., "pounds", "cups", "tablespoons", "cloves")
- `item` (string) — Ingredient name
- `note` (string, optional) — Special instructions (e.g., "finely diced", "room temperature")

---

### Steps JSON Structure

Each recipe's `steps` column contains a JSONB array of instruction objects:

```json
[
  {
    "number": 1,
    "instruction": "Preheat oven to 375°F.",
    "tip": null
  },
  {
    "number": 2,
    "instruction": "Season chicken with salt and pepper on both sides.",
    "tip": "Don't skip this step—it's where flavor begins."
  }
]
```

**Fields:**
- `number` (integer) — Step sequence number (1, 2, 3, ...)
- `instruction` (string) — Instruction text (1-2 sentences)
- `tip` (string, optional) — Technique tip or hint for this step

---

### Flavor Profile JSON Structure

Each recipe's `flavor_profile` column contains a JSONB object with flavor dimensions (0-10 scale):

```json
{
  "savory": 8,
  "acid": 6,
  "heat": 2,
  "sweet": 1,
  "rich": 7
}
```

**Dimensions:**
- `savory` (0-10) — Salty, umami, savory notes
- `acid` (0-10) — Citrus, vinegar, tangy brightness
- `heat` (0-10) — Spice level (0 = no heat, 10 = very spicy)
- `sweet` (0-10) — Sugar, honey, sweetness
- `rich` (0-10) — Fat, creaminess, heaviness

---

### recipe_tags

Maps tags (keywords) to recipes for categorization and search.

```sql
CREATE TABLE recipe_tags (
    recipe_id UUID REFERENCES recipes(id) ON DELETE CASCADE,
    tag TEXT NOT NULL,
    PRIMARY KEY (recipe_id, tag)
);
```

**Columns:**

| Column | Type | Notes |
|--------|------|-------|
| `recipe_id` | UUID | Foreign key to `recipes(id)` |
| `tag` | TEXT | Lowercase keyword (e.g., "chicken", "quick", "gluten-free") |

**Usage:**
- Tags are case-insensitive (stored lowercase)
- Common examples: "comfort-food", "one-pot", "vegetarian", "family-classic", "summer-fresh"
- One recipe can have many tags; one tag can apply to many recipes

**Example:**
```sql
-- Recipe "Classic Lasagna" is tagged as:
INSERT INTO recipe_tags VALUES
  ('550e8400-e29b-41d4-a716-446655440000', 'comfort-food'),
  ('550e8400-e29b-41d4-a716-446655440000', 'italian'),
  ('550e8400-e29b-41d4-a716-446655440000', 'family-classic');
```

---

### cookbooks

Stores compiled cookbook metadata and publication status.

```sql
CREATE TABLE cookbooks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title TEXT NOT NULL,
    subtitle TEXT,
    volume INTEGER NOT NULL,
    theme TEXT,
    recipe_count INTEGER DEFAULT 0,
    status TEXT DEFAULT 'building',
    pdf_url TEXT,
    cover_image_url TEXT,
    published_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT now()
);
```

**Columns:**

| Column | Type | Nullable | Default | Notes |
|--------|------|----------|---------|-------|
| `id` | UUID | No | `gen_random_uuid()` | Unique cookbook identifier |
| `title` | TEXT | No | — | Cookbook title (max 120 chars) |
| `subtitle` | TEXT | Yes | NULL | Cookbook subtitle (max 120 chars) |
| `volume` | INTEGER | No | — | Volume number (1, 2, 3, ...) |
| `theme` | TEXT | Yes | NULL | Theme/category (e.g., "seasonal", "holiday", "weeknight-dinners") |
| `recipe_count` | INTEGER | No | 0 | Number of recipes included |
| `status` | TEXT | No | 'building' | **Enum:** building, rendering, published, failed |
| `pdf_url` | TEXT | Yes | NULL | URL or local path to generated PDF |
| `cover_image_url` | TEXT | Yes | NULL | URL to cover image asset |
| `published_at` | TIMESTAMPTZ | Yes | NULL | When the cookbook was published |
| `created_at` | TIMESTAMPTZ | No | `now()` | Record creation timestamp |

**Workflow:**
1. Create cookbook with `status = 'building'`
2. Compile recipes and render PDF → `status = 'rendering'`
3. Store PDF location in `pdf_url`
4. Mark `status = 'published'` and set `published_at = now()`

---

### video_queue

Tracks recipe video production, narration, and social media distribution.

```sql
CREATE TABLE video_queue (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    recipe_id UUID REFERENCES recipes(id),
    status TEXT DEFAULT 'queued',
    script TEXT,
    audio_path TEXT,
    video_path TEXT,
    youtube_url TEXT,
    tiktok_url TEXT,
    instagram_url TEXT,
    priority INTEGER DEFAULT 3,
    scheduled_for TIMESTAMPTZ,
    error_message TEXT,
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now()
);
```

**Columns:**

| Column | Type | Nullable | Default | Notes |
|--------|------|----------|---------|-------|
| `id` | UUID | No | `gen_random_uuid()` | Unique queue entry identifier |
| `recipe_id` | UUID | Yes | NULL | Foreign key to recipe being filmed |
| `status` | TEXT | No | 'queued' | **Enum:** queued, narrating, rendering, published, failed |
| `script` | TEXT | Yes | NULL | AI-generated narration script |
| `audio_path` | TEXT | Yes | NULL | Local path to generated audio file |
| `video_path` | TEXT | Yes | NULL | Local path to rendered video file |
| `youtube_url` | TEXT | Yes | NULL | Published YouTube video URL |
| `tiktok_url` | TEXT | Yes | NULL | Published TikTok video URL |
| `instagram_url` | TEXT | Yes | NULL | Published Instagram Reels URL |
| `priority` | INTEGER | No | 3 | Priority level (1 = highest, 5 = lowest) |
| `scheduled_for` | TIMESTAMPTZ | Yes | NULL | When to process this entry (NULL = process immediately) |
| `error_message` | TEXT | Yes | NULL | Error details if narration/rendering failed |
| `created_at` | TIMESTAMPTZ | No | `now()` | Entry creation timestamp |
| `updated_at` | TIMESTAMPTZ | No | `now()` | Last update timestamp |

**Workflow:**
1. Insert recipe into `video_queue` with `status = 'queued'`
2. Generate script and narration → `status = 'narrating'`, store `audio_path`
3. Render video from recipe + audio → `status = 'rendering'`, store `video_path`
4. Distribute to platforms → Update `youtube_url`, `tiktok_url`, `instagram_url`
5. Mark `status = 'published'`

**Index:**
```sql
CREATE INDEX video_queue_status_idx ON video_queue (status, priority);
```

---

## Relationships

```
recipes (1) ─── (many) recipe_tags
  ↓
  ├─ Linked in cookbooks via cookbook_volume
  └─ Linked in video_queue via recipe_id
```

- **recipes → recipe_tags:** One recipe can have many tags
- **recipes → cookbooks:** Via `cookbook_volume` field (a recipe can appear in multiple cookbook volumes)
- **recipes → video_queue:** One recipe can have one active video job in the queue

---

## Example Queries

### Find all published dinner recipes
```sql
SELECT id, title, slug, cuisine, prep_time + cook_time AS total_time
FROM recipes
WHERE published = true
  AND meal_type = 'dinner'
ORDER BY created_at DESC;
```

### List Italian recipes with quick prep time
```sql
SELECT r.title, r.prep_time + r.cook_time AS total_time, COUNT(t.tag) AS tags
FROM recipes r
LEFT JOIN recipe_tags t ON r.id = t.recipe_id
WHERE r.cuisine = 'italian'
  AND r.prep_time + r.cook_time <= 45
GROUP BY r.id
ORDER BY r.updated_at DESC;
```

### Find recipes ready for cookbook inclusion
```sql
SELECT id, title, difficulty
FROM recipes
WHERE published = true
  AND cookbook_volume IS NULL
ORDER BY created_at DESC
LIMIT 20;
```

### Get video queue status
```sql
SELECT
  r.title,
  v.status,
  v.priority,
  v.error_message
FROM video_queue v
LEFT JOIN recipes r ON v.recipe_id = r.id
WHERE v.status IN ('queued', 'rendering', 'failed')
ORDER BY v.priority ASC, v.created_at ASC;
```

---

## Indexes

For optimal query performance:

```sql
CREATE INDEX recipes_slug_idx ON recipes (slug);
CREATE INDEX recipes_cuisine_idx ON recipes (cuisine);
CREATE INDEX recipes_meal_type_idx ON recipes (meal_type);
CREATE INDEX recipes_published_idx ON recipes (published);
CREATE INDEX video_queue_status_idx ON video_queue (status, priority);
```

---

## Data Type Notes

### UUIDs
- PostgreSQL: Native `UUID` type
- SQLite: TEXT (store as string)

### JSONB
- PostgreSQL: Native `JSONB` for efficient querying
- SQLite: TEXT (store as JSON string)

### TIMESTAMPTZ
- PostgreSQL: Native timestamp with timezone
- SQLite: TEXT (ISO 8601 format: `2026-03-21T12:00:00Z`)

---

## Constraints & Validation

### Hard Constraints (Database Level)
- Recipe `title` is required (NOT NULL)
- Recipe `slug` is unique (avoid duplicates)
- `meal_type` and `occasion` must match allowed enums
- Tags are unique per recipe (PRIMARY KEY on recipe_id + tag)
- Foreign keys cascade on recipe deletion

### Application-Level Validation
See `recipe_engine/validator.py` for rules:
- **Max 10 ingredients** — Keeps recipes simple
- **Max 7 steps** — Ensures clarity
- **Total time ≤ 180 minutes** — Reasonable cook time
- **No obscure ingredients** — Uses common grocery items
- **Soft scoring:** Recipes should include aromatics, acid, fat, and umami elements

---

## Backup & Recovery

### PostgreSQL
```bash
# Backup
pg_dump -U user dbname > recipe-keeper-backup.sql

# Restore
psql -U user dbname < recipe-keeper-backup.sql
```

### SQLite
```bash
# Backup
cp recipes.db recipes-backup.db

# Restore
cp recipes-backup.db recipes.db
```

---

## Migration Path

The single migration file `001_initial_schema.sql` creates all tables on first run. Future schema changes should:
1. Create a new migration file: `002_add_column.sql`
2. Document the change in CHANGELOG.md
3. Provide rollback instructions

---

## Pre-Publish Cleanup

**No personal references found in schema.** All table and column names are generic and reusable. No hardcoded paths or user information.
