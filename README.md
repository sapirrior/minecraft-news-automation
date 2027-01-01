# AI Trend Automation (Notch)

Automated daily **Minecraft Trends & News** research and AI summarization workflow powered by [Notch](https://github.com/notch-io/notch), Gemini, and Discord.

## What It Does

Every day at **6:00 AM IST** (`Asia/Kolkata`), `minecraft-trends-daily.yaml`:

1. **Researches** multiple live Minecraft sources in parallel:
   - **Google News RSS** (recent Minecraft news from the past 2 days)
   - **Bing News RSS** (additional Minecraft news coverage)
   - **Mojang Version Manifest** (`piston-meta.mojang.com`) for the latest official release & snapshot
   - **Modrinth API** for trending / recently updated Minecraft mods
2. **Merges & Deduplicates** the collected items into a structured research dossier.
3. **Summarizes with AI** using **Gemini 2.5 Flash** into a Discord-ready briefing.
4. **Posts to Discord** as a formatted embed via the Discord REST API.

## Prerequisites

- [Notch CLI](https://github.com/notch-io/notch) (`notch 1.0.1` or newer)
- A **Google Gemini API key**
- A **Discord Bot Token** and target **Channel ID** (with permission to send messages and embed links)

## Setup

1. **Configure Notch secrets** in `~/.notch/secrets.yaml` (`chmod 600 ~/.notch/secrets.yaml`):

   ```yaml
   discord:
     botToken: YOUR_DISCORD_BOT_TOKEN
     channelId: "YOUR_DISCORD_CHANNEL_ID"
   gemini:
     apiKey: YOUR_GEMINI_API_KEY
   ```

2. **Test the workflow manually**:

   ```bash
   notch run /absolute/path/to/minecraft-trends-daily.yaml
   ```

3. **Register & run on schedule (6:00 AM IST daily)**:

   ```bash
   notch workflow add /absolute/path/to/minecraft-trends-daily.yaml
   notch serve
   ```

## Useful Commands

```bash
notch workflow status              # Check loaded workflows on the daemon
notch logs minecraft-trends-daily  # View execution logs (secrets redacted)
notch nodes list                   # List installed Notch nodes
```
