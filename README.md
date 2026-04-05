# Recipe Keeper

**Recipe Keeper** is an open-source system for preserving family recipes, generating professional cookbooks, and creating narrated video content from recipe collections.

## What It Does

Recipe Keeper combines three core capabilities:

1. **Recipe Database** — Store recipes with structured metadata (cuisine, occasion, prep/cook times, ingredients, steps, personal stories, and flavor profiles)
2. **Cookbook Generation** — Automatically compile recipes into beautifully formatted PDF cookbooks with custom themes and branding
3. **Voice Narration & Video Production** — Generate audio narration using AI voice synthesis (ElevenLabs) and produce short-form videos for social media distribution

Perfect for:
- Documenting family culinary traditions
- Creating gift cookbooks for relatives
- Building recipe content for social platforms
- Sharing cooking knowledge with clear, accessible documentation

## Quick Start

### Installation (15 minutes)

**Prerequisites:**
- Python 3.10+
- PostgreSQL 14+ or SQLite 3.35+
- Git

**Step 1: Clone and setup**
```bash
git clone https://github.com/yourorg/recipe-keeper.git
cd recipe-keeper
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

**Step 2: Configure environment**
```bash
cp .env.example .env
# Edit .env with your settings (see Configuration below)
```

**Step 3: Initialize the database**
```bash
# For PostgreSQL
psql -U postgres -d your_database < migrations/001_initial_schema.sql

# For SQLite (optional)
sqlite3 recipes.db < migrations/001_initial_schema.sql
```

**Step 4: Verify installation**
```bash
python -c "import recipe_engine; print('✓ Ready to go')"
```

### Add a Recipe

Create a JSON file `my-recipe.json`:
```json
{
  "title": "Classic Lasagna",
  "story": "A comforting layered dish that brings everyone to the table.",
  "cuisine": "italian",
  "meal_type": "dinner",
  "occasion": "sunday",
  "prep_time": 30,
  "cook_time": 50,
  "servings": 6,
  "difficulty": "medium",
  "ingredients": [
    {"amount": "1", "unit": "lb", "item": "ground beef"},
    {"amount": "2", "unit": "cups", "item": "ricotta cheese"},
    {"amount": "3", "unit": "cups", "item": "tomato sauce"},
    {"amount": "1", "unit": "box", "item": "lasagna noodles"}
  ],
  "steps": [
    {"number": 1, "instruction": "Brown the ground beef in a large pan."},
    {"number": 2, "instruction": "Mix ricotta with eggs and seasonings."},
    {"number": 3, "instruction": "Layer noodles, sauce, cheese, and beef in a baking dish."},
    {"number": 4, "instruction": "Cover and bake at 375°F for 50 minutes."}
  ],
  "pro_tip": "Don't skip the ricotta layer—it keeps the lasagna moist.",
  "flavor_profile": {"savory": 8, "acid": 6, "rich": 7, "sweet": 1},
  "tags": ["comfort-food", "family-classic"]
}
```

Insert it:
```bash
python -c "
import asyncio
from recipe_engine.database import get_pool, insert_recipe
import json

async def add():
    with open('my-recipe.json') as f:
        recipe = json.load(f)
    pool = await get_pool()
    recipe_id = await insert_recipe(pool, recipe)
    print(f'✓ Recipe added: {recipe_id}')
    await pool.close()

asyncio.run(add())
"
```

### Generate a Cookbook

```bash
python -c "
import asyncio
from recipe_engine.database import get_pool, list_recipes
from cookbook.compiler import compile_cookbook

async def build():
    pool = await get_pool()
    recipes = await list_recipes(pool, {'published': True})
    cookbook = compile_cookbook(
        recipes=recipes,
        title='My Family Recipes',
        subtitle='Tested & Loved',
        output_path='my-cookbook.pdf'
    )
    print(f'✓ Cookbook ready: {cookbook}')
    await pool.close()

asyncio.run(build())
"
```

## Configuration

Recipe Keeper uses environment variables (stored in `.env`). Copy `.env.example` and customize:

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `DATABASE_URL` | Yes | — | PostgreSQL connection string: `postgresql://user:password@host:5432/dbname` or SQLite: `sqlite:///recipes.db` |
| `ANTHROPIC_API_KEY` | Yes | — | Claude API key for recipe generation (`sk-ant-...`) |
| `ELEVENLABS_API_KEY` | No | — | ElevenLabs API key for voice narration (optional) |
| `VOICE_ID` | No | — | ElevenLabs voice UUID to use (e.g., `21m00Tcm4TlvDq8ikWAM` for Rachel) |
| `COLLECTION_NAME` | No | `Family Recipes` | Display name for your recipe collection |
| `AUDIO_OUTPUT_DIR` | No | `./audio` | Directory to save generated audio files |
| `VIDEO_OUTPUT_DIR` | No | `./video-pipeline/output` | Directory to save generated videos |

### Example `.env`
```
DATABASE_URL=postgresql://recipe_user:secure_password@db.example.com:5432/recipe_db
ANTHROPIC_API_KEY=sk-ant-v0-xxxxxxxxxxxxx
ELEVENLABS_API_KEY=sk_xxxxxxxxxxxxxxxx
VOICE_ID=21m00Tcm4TlvDq8ikWAM
COLLECTION_NAME=Grandma's Kitchen
AUDIO_OUTPUT_DIR=./audio
VIDEO_OUTPUT_DIR=./video
```

## Project Structure

```
recipe-keeper/
├── recipe-engine/          # Core recipe logic
│   ├── database.py         # AsyncPG pool, CRUD operations
│   ├── generator.py        # AI recipe generation (Claude API)
│   ├── validator.py        # Recipe validation rules
│
├── cookbook/               # Cookbook compilation
│   ├── compiler.py         # PDF generation engine
│   ├── templates/          # HTML/CSS templates
│
├── migrations/             # Database schema
│   └── 001_initial_schema.sql
│
├── audio/                  # Generated audio files
├── video-pipeline/         # Video rendering output
│
└── requirements.txt        # Python dependencies
```

## Database Schema

See [SCHEMA.md](./SCHEMA.md) for detailed table structure and relationships.

## Requirements

### Core
- **Python 3.10+** — Async/await support (3.10+ required for advanced features)
- **PostgreSQL 14+** or **SQLite 3.35+** — Tested on both
- **asyncpg** — PostgreSQL driver with connection pooling

### Optional
- **ElevenLabs API key** — For AI voice narration (free tier available)
- **Claude API key** — Required for AI recipe generation (low cost with Haiku model)

### Python Dependencies
```
anthropic>=0.25.0          # Claude API client
asyncpg>=0.29.0            # PostgreSQL driver
python-dotenv>=1.0.0       # Environment variable management
elevenlabs>=0.2.0          # Voice synthesis (optional)
httpx>=0.25.0              # HTTP requests
reportlab>=4.0.0           # PDF generation
```

Install all:
```bash
pip install -r requirements.txt
```

## Key Features

### Recipe Storage
- **Flexible schema:** Title, story, cuisine, meal type, occasion, timing, difficulty
- **Structured ingredients:** Amount, unit, item, notes
- **Step-by-step instructions:** Numbered steps with optional tips
- **Flavor profiling:** Savory, acid, heat, sweet, rich dimensions
- **Tagging system:** Organize by cuisine, diet, technique, occasion

### AI Generation
- **Claude Haiku** for cost-effective bulk recipe generation
- **Validation engine** with hard rules (max 10 ingredients, max 7 steps, 180-min limit)
- **Soft scoring** for recipe quality (aromatics, acid, fat, umami)

### Cookbook Compilation
- **Custom titles & branding** — Configure collection name, subtitle, themes
- **Theme support** — Seasonal, holiday, cuisine-specific layouts
- **Professional PDF output** — Table of contents, index by ingredient/tag

### Voice & Video (Optional)
- **AI narration** via ElevenLabs (multiple voice options)
- **Video production** for social platforms (TikTok, Instagram Reels, YouTube Shorts)
- **Queue management** for batch processing

## Usage Examples

### Generate a New Recipe
```python
from recipe_engine.generator import generate_recipe

recipe = await generate_recipe(
    request="something quick for weeknight dinner",
    cuisine="italian",
    occasion="weeknight",
    time_constraint=45
)
print(recipe["title"])  # e.g., "Quick Pasta al Aglio e Olio"
```

### List Recipes by Filter
```python
from recipe_engine.database import get_pool, list_recipes

pool = await get_pool()
dinner_recipes = await list_recipes(
    pool,
    filters={'meal_type': 'dinner', 'published': True}
)
```

### Validate a Recipe
```python
from recipe_engine.validator import validate_recipe

result = validate_recipe(recipe, cuisine="italian")
if result.passed:
    print("✓ Recipe is valid")
else:
    print(f"✗ Errors: {result.errors}")
```

## Development

### Run Tests
```bash
pytest tests/ -v
```

### Check Code Quality
```bash
ruff check recipe_engine/
bandit -r recipe_engine/ -ll
```

### Building from Source

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make changes and test
4. Submit a pull request

## Troubleshooting

### `DATABASE_URL not set`
Ensure `.env` exists and contains a valid `DATABASE_URL`. Example:
```
DATABASE_URL=postgresql://localhost/recipes
```

### `ANTHROPIC_API_KEY not set`
Get a free API key at [console.anthropic.com](https://console.anthropic.com). Add to `.env`:
```
ANTHROPIC_API_KEY=sk-ant-v0-...
```

### Connection Pool Errors
If you see "max connections exceeded," increase the pool size in `recipe_engine/database.py`:
```python
_pool = await asyncpg.create_pool(
    dsn=database_url,
    min_size=5,  # Increase from 2
    max_size=20, # Increase from 10
)
```

### Recipe Validation Failures
Check `validator.py` for the blocklist of obscure ingredients. Common issues:
- **Too many ingredients** (>10): Simplify the recipe
- **Obscure ingredients:** Use common substitutes
- **Non-Asian cuisine + fish sauce:** Use Worcestershire sauce instead

## Contributing

Contributions are welcome! Please:
1. Report bugs and feature requests via GitHub Issues
2. Include test cases for bug fixes
3. Follow the code style (ruff checks: `ruff check .`)
4. Update documentation with new features

## License

Recipe Keeper is released under the [MIT License](./LICENSE). See LICENSE file for details.

## Support

- **Documentation:** [SCHEMA.md](./SCHEMA.md) for database design
- **Issues:** GitHub Issues for bug reports
- **Community:** Discussions welcome in the GitHub Discussions tab

## Changelog

See [CHANGELOG.md](./CHANGELOG.md) for version history and updates.

---

**Built with ❤️ for families who want to preserve and share their culinary heritage.**
