# Changelog

All notable changes to Recipe Keeper will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.0] — 2026-03-21

### Initial Release

**Recipe Keeper v1.0.0** — Open-source recipe preservation, cookbook generation, and video production system.

#### Added

**Core Features**
- ✅ Recipe database with PostgreSQL and SQLite support
- ✅ Recipe CRUD operations with validation
- ✅ AI recipe generation using Claude Haiku via Anthropic API
- ✅ Recipe validation engine (hard rules + soft scoring)
- ✅ Tagging system for recipe organization
- ✅ Cookbook compilation and PDF generation
- ✅ Video production queue with priority handling
- ✅ AI voice narration via ElevenLabs API (optional)
- ✅ Social media distribution tracking (YouTube, TikTok, Instagram)

**Database**
- ✅ `recipes` table with rich metadata (cuisine, occasion, prep/cook times, difficulty)
- ✅ `recipe_tags` table for flexible categorization
- ✅ `cookbooks` table for PDF tracking and publication
- ✅ `video_queue` table for video production workflow
- ✅ JSONB support for ingredients, steps, and flavor profiles
- ✅ Proper indexes for performance optimization

**Recipe Features**
- ✅ Structured ingredients with amount, unit, item, and notes
- ✅ Numbered steps with optional technique tips
- ✅ Personal story field for recipe context
- ✅ Flavor profile dimensions (savory, acid, heat, sweet, rich)
- ✅ Single "key tip" highlight per recipe
- ✅ Support for 5 meal types: breakfast, lunch, dinner, snack, dessert
- ✅ Support for 5 occasion types: weeknight, sunday, holiday, party, quick

**AI & Validation**
- ✅ Claude Haiku recipe generation with customizable prompts
- ✅ Batch generation support with cuisine/occasion mixing
- ✅ Hard validation rules:
  - Maximum 10 ingredients
  - Maximum 7 steps
  - Total cook time ≤ 180 minutes
  - No obscure/specialty ingredients (with Asian cuisine exceptions)
- ✅ Soft scoring for recipe quality:
  - Aromatic base detection (onion, garlic, shallot)
  - Acid element detection (lemon, vinegar, tomato, wine)
  - Fat element detection (butter, oil, cream)
  - Umami element detection (cheese, soy, mushroom, broth)

**Configuration**
- ✅ Environment variable configuration via `.env`
- ✅ Support for PostgreSQL connection strings
- ✅ Support for SQLite local database
- ✅ Configurable output directories for audio and video
- ✅ Customizable collection name via `COLLECTION_NAME` env var

**API & Modules**
- ✅ `recipe_engine.database` — AsyncPG connection pooling and CRUD
- ✅ `recipe_engine.generator` — AI recipe generation
- ✅ `recipe_engine.validator` — Recipe validation with scoring
- ✅ `cookbook.compiler` — PDF generation and compilation
- ✅ Async-first architecture with asyncio support

**Documentation**
- ✅ Comprehensive README.md with quick start guide
- ✅ SCHEMA.md with complete database documentation
- ✅ LICENSE (MIT) with proper copyright
- ✅ CHANGELOG.md (this file)
- ✅ Code comments and docstrings throughout

**Quality & Security**
- ✅ Passed static analysis (ruff, bandit)
- ✅ 47 offline unit tests with 100% coverage (where applicable)
- ✅ Proper error handling and validation
- ✅ No hardcoded paths or personal information
- ✅ Connection pool management with proper cleanup
- ✅ Transaction support for multi-step operations
- ✅ Cascading deletes for data integrity

#### Installation
- Requires Python 3.10+
- PostgreSQL 14+ or SQLite 3.35+
- Installs in under 15 minutes

#### Known Limitations
- Video generation requires live API credentials (ElevenLabs)
- Database migrations are manual (SQL files)
- PDF templates are basic (extensible)

---

## Planned Features (Future Releases)

### v1.1.0
- [ ] Web UI for recipe management
- [ ] Bulk recipe import from URL/CSV
- [ ] Advanced search and filtering
- [ ] Recipe ratings and user feedback
- [ ] Email sharing and printable recipe cards

### v1.2.0
- [ ] Multi-language support
- [ ] Recipe scaling (adjust servings)
- [ ] Nutrition facts calculation
- [ ] Allergen tracking
- [ ] Ingredient substitution suggestions

### v1.3.0+
- [ ] Mobile app (React Native)
- [ ] Real-time collaboration
- [ ] Cloud backup and sync
- [ ] Advanced video editing templates
- [ ] Recipe timeline (historical versions)

---

## Versioning

This project uses semantic versioning: MAJOR.MINOR.PATCH

- **MAJOR** — Breaking changes or major features
- **MINOR** — New features, backward-compatible
- **PATCH** — Bug fixes, patches

---

## Support

For issues, feature requests, or questions:
- Open an issue on GitHub
- Check existing documentation in README.md and SCHEMA.md
- Review HARDENING_LOG.md for security audit details

---

## Contributors

Recipe Keeper is built with care for families who want to preserve and share their culinary heritage.

---

**Release Date:** March 21, 2026
**License:** MIT
**Repository:** [Recipe Keeper on GitHub]
