# ScoreFirst - AI Scorer & Ad Detector | YouTube, Bilibili, RedNote, Douyin (Anti-Clickbait)

[简体中文](./README.md) | English

> Version: `v1.9.36` · License: `MIT` · Built-in Chinese / English UI (auto-detects browser language)

A userscript for **YouTube, Bilibili, RedNote, and Douyin** web feeds and watch/detail pages. It injects multimodal AI score badges onto cards and video pages so you can tell **high-value knowledge, casual entertainment, sponsored ads / hidden plugs**, and **clickbait / AI slop** apart at a glance.

## Quick Start (3 Steps)

1. **Browser extension**: Use Tampermonkey or Violentmonkey on Chrome, Edge, or Firefox.
2. **Add this script (choose one)**:
   - **Greasy Fork (recommended, auto-updates)**: Search script ID `610466` on Greasy Fork (or click the Greasy Fork link in the Chinese README).
   - **GitHub repository**: Open [`bilibili-gemini-decision-scorer.user.js`](./bilibili-gemini-decision-scorer.user.js) and click the **Raw** button at the top right.
3. **Configure your model provider**:
   - Open YouTube, Bilibili, RedNote, or Douyin, hover over **`🎯 Score`** at the bottom right, and click **`⚙️`** to open Settings.
   - **Gemini Decisions Engine (Recommended, Free Tier Available)**: Click **`Get Key ↗`** in Settings to obtain a free Google AI Studio key. `gemini-decision-1` offers an official Free Tier that is typically plenty for personal daily browsing (subject to Google AI Studio's current quota and data policy; set Critique to `Off` to save the most quota).
   - **OpenAI-Compatible Engine**: Built-in presets for DeepSeek, OpenRouter, Alibaba Bailian (Qwen), Zhipu AI (GLM), OpenAI, Google Gemini (OpenAI Compat), Moonshot (Kimi), SiliconFlow, Groq, xAI, and local Ollama. Pick a provider, click **`Get Key ↗`** to open its console, and enter your key (auto-saves as you type).

## Key Features

> **New in v1.9.36**: dark liquid-glass compact badges (rarity glow dots + 8.5+ golden breathing border, concise `Info 6.3` labels), Douyin full-screen feed 1.5s dwell auto-scan (cancels on swipe), anti-knowledge-cutoff prompt fix, and 140-char English critique truncation fix.
### 1. Dual AI Engines & Multimodal Analysis
- **Gemini Decisions Engine**: Uses `gemini-decision-1` for structured, calibrated multi-dimensional scoring, with an optional `gemini-3.5-flash-lite` one-line critique (`Always On` / `Low/Ad/Manual Only` / `Off`).
- **OpenAI-Compatible Engine**: Auto-detects providers and vision capability, and supports any custom Base URL or local Ollama instance.
- **Bilingual UI & Critiques**: Automatically follows your browser language (`Auto` / `简体中文` / `English`), switching panels, badges, ranking drawer, and AI critique language live without reloading the page.

### 2. Platform-Specific Data & Vision Pipelines

| Platform | Data & Visual Pipeline | Badge Placement |
| :--- | :--- | :--- |
| **YouTube** | Fetches video metadata and caption tracks; Gemini sends native video streams for short clips below your threshold, and falls back to captions + thumbnail for longer videos or economy mode | Feed cards, Shorts overlay/player, watch page action bar |
| **Bilibili** | Extracts video metadata, WBI-signed subtitles, preview sprites, and tags; optionally bridges to linked YouTube originals in the description for native video analysis under Gemini | Feed cards, top-bar dynamic/history/fav popovers, watch page title |
| **RedNote** | Reads post body, up to 3 images, top comments, commerce cards, and creator profile context to spot hidden promos and sponsored posts | Masonry feed covers, post detail modal/page |
| **Douyin** | Read-only early-stage capture of public `aweme_list` feed metadata (with SSR/Fiber fallback); sends multi-image posts or preview sprites and flags `is_ads` / commerce anchors | Feed card covers, player and preview modal descriptions |

### 3. Category Routing & Noise Reduction
- **Four Content Categories**: `Info` (Knowledge), `Ent` (Entertainment), `Rev` (Review/Visual), and `Ad` (Sponsored/Ad — still scored fairly on actual production and usefulness).
- **Three Global Modes**: `Smart Auto (Recommended)` / `Deep Knowledge Only` / `Casual & Fun Only`. Switching modes recalculates instantly from local cache with **zero extra API calls**.
- **Auto-Scan with Safeguards**: Independent per-platform toggle, `1.2s` viewport dwell trigger, per-page cap (8 / 16 / 24 / 40), continues scanning in background tabs, consecutive-error circuit breaker, and forced economy mode (captions + thumbnail) on YouTube auto-scan.
- **Low-Score Cards Display**: Keeps cards normal by default, with an optional setting to dim cards scored `< 4.0` or marked `Skip` (hover to restore full opacity).
- **Tiered Ranking Drawer**: Click `📋 Ranking` to open a side drawer grouped by `Top Picks → Watchable → Sponsored (Ad) → Low Score / Skip`, with `All / No Ads / Watchable` filters and one-click card locate.

## Handy Tips
- **Force Re-Score**: Hold `Shift` and click any scored badge to bypass cache and re-evaluate.
- **Batch Scan Current Screen**: Click `⚡ Scan Screen` to score up to 8 unscored visible cards at once.
- **Draggable Dock**: Drag the `🎯 Score` floating button anywhere on the screen; its position is remembered.

## Privacy & Permissions
- **100% Client-Side**: No backend server or telemetry. Your keys and score cache stay strictly in your browser's local script storage (`GM_setValue`).
- **Cross-Origin Requests**: Wildcard connect permission is used so you can configure any OpenAI-compatible endpoint or local Ollama server; your userscript manager prompts for approval on each new domain.
- **Page Read-Only Access**: Used solely on Douyin to passively read public feed metadata without modifying requests or account state.

## License

Released under the [MIT License](./LICENSE).
