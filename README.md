# Chronal Releases

**Latest Version:** 1.0.0 (stable)
**Date:** 2026-12-21

[⬇️ Download APK](https://github.com/trueforgelabs/chronal-releases/releases/download/v1.0.0/chronal_1.0.0.apk)

## Release Notes

# ✨ Chronal v1.0.0

Welcome to **Chronal** — the illustrated chronological biblical reading experience by TrueForge Labs.

- **Complete Pentateuch + Joshua — Genesis (Gn 1–50), Exodus (Êx 1–40), Leviticus (Lv 1–27), Numbers (Nm 1–36), Deuteronomy (Dt 1–34), and Joshua (Js 1–24)**: 211 playable chapters across the first six books of the Bible, with 93 characters, 352 interactive glossary terms, 338 stories, 432 posts, and 245 video scenes.
- **Immersive first-person character voices**: characters share their lived moments in first person while Biblica® Open Nova Bíblia Viva (ONBV) Scripture remains visually separated and complete.
- **Multi-book Timeline & Profiles**: instant cross-book search, collapsible story arcs, rapid chapter grids, and dedicated character profile screens.
- **New app icon**: an open book radiating golden light — "let there be light" — in the app's amber-on-charcoal palette, on Android (including adaptive icons), iOS, and Web.
- **Floating bottom navigation bar & Chronal visual identity**: frosted-glass floating pill navigation leaving the **Scenes** tab full-bleed edge-to-edge while keeping all tabs unobstructed, paired with Chronal's golden-amber story rings.
- **Built-in ONBV Bible reader (center tab)**: clean chapter reader covering all 66 books of the Biblica® Open Nova Bíblia Viva with numbered verses, tappable character names that open profiles and return directly to your reading position, book/chapter picker, font-size adjustment, verse copy/share, and one-tap jump to the dramatized Feed chapter.
- **Interactive Biblical World Map & Journeys**: offline world map with zoom/pan, automatic framing on the current chapter's region, highlighted journeys (Abraham, Jacob, Joseph, Exodus, Wilderness) with directional arrows, recenter/world-view controls, optional **My Location** pin, and tappable place cards.
- **Character genealogy panel**: profiles now include a clean **View genealogy** button opening structured links to parents, spouses, concubines, and children so you can navigate person-by-person across generations without cluttering the profile.
- **User accounts, Profile tab & private Devotionals**: sign in with Google, Apple, or email and password (or keep browsing freely as a guest). The Profile tab replaces Saved in the bottom bar, housing your cloud-synced saved posts, saved passages, likes/shares, and a private **Devotionals** journal where you can pick any Bible chapter, highlight verses, and write personal reflections visible only to you.

### 🛠️ Technical Highlights
- **Supabase database & authentication**: PostgreSQL schema with strict Row Level Security (`profiles`, `post_stats`, `post_likes`, `post_shares`, `saved_posts`, `saved_passages`, and private `devotionals`), while in-world character comments remain static in-app content.
- Hybrid media delivery backed by **Cloudflare R2 CDN**, persistent on-disk caching, and per-book offline downloads in the **Timeline** tab — keeping app install size lean as illustrations and videos scale.
- Simplified chapter loading in `ContentRepository`, automated WebP/MP4 staging & R2 publishing (`tools/publish_media_r2.py`), and unified media auditing (`tools/check_media.py`).

---
*This repository is automatically updated by CI/CD.*
