# Fortnite Update Tracker Bot

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white)

🌐 [العربية](README.ar.md)

A Python script on a GitHub Actions cron that watches the Fortnite build number and sends a Telegram alert the moment a new version or maintenance window shows up.

---

## Overview

The workflow in `.github/workflows/main.yml` runs `tracker.py` every 15 minutes on a free GitHub runner. The script reads the current build string from `fortnite-api.com/v2/aes` and compares it with the version saved in `last_status.txt`. When the build changes it posts a Markdown message to Telegram through the Bot API and writes the new build number back to the file, so the same alert is not repeated on the next run. Both the bot token and the chat id come from GitHub Secrets and never appear in the code.

## Features

- **Free 15-minute polling** through a GitHub Actions cron, plus `workflow_dispatch` to run a check by hand.
- **Change detection without spam**, the last known build is committed back to `last_status.txt` and compared on every run.
- **Telegram alerts** with the new build number and a note that servers are in maintenance or the update is downloadable.
- **No server and no secrets in code**, `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` are read from GitHub Secrets at runtime.
- **Arabic and English** comments throughout the workflow and script.

## Tech Stack

| Area | Stack |
| :--- | :--- |
| Language | Python 3 |
| HTTP | `requests` |
| Scheduling | GitHub Actions (cron + manual dispatch) |
| Data source | [fortnite-api.com](https://fortnite-api.com) `/v2/aes` build endpoint |
| Notifications | Telegram Bot API |

## How it works

1. The GitHub Actions cron fires every 15 minutes and starts `tracker.py` on a fresh runner.
2. The script requests `https://fortnite-api.com/v2/aes` and reads the current build string.
3. It compares that string with the one stored in `last_status.txt`.
4. When they differ, it sends a Markdown message to Telegram with the new build number.
5. It writes the new build into `last_status.txt`, and the workflow commits that file so the next run starts from it.

## Getting Started

### 1. Create the Telegram bot

1. Message **@BotFather** on Telegram and run `/newbot`, then copy the HTTP API token.
2. Get your numeric chat id from **@userinfobot** or **@idbot**.
3. Open your new bot and press **Start**, otherwise it cannot message you.

### 2. Add the secrets

In the repository: **Settings → Secrets and variables → Actions → New repository secret**.

| Secret | Value |
| :--- | :--- |
| `TELEGRAM_BOT_TOKEN` | the token from BotFather |
| `TELEGRAM_CHAT_ID` | your numeric chat id |

### 3. Allow the workflow to save state

In **Settings → Actions → General → Workflow permissions**, select **Read and write permissions** and save. Without this the run cannot commit `last_status.txt` and you will get the same alert every 15 minutes.

### 4. Run it

The schedule starts on its own. To test immediately, open **Actions → Fortnite Update Tracker → Run workflow**.

### Run the script by hand

```bash
git clone https://github.com/mohamedalnatsh/Fortnite_Update_bot.git
cd Fortnite_Update_bot
pip install requests
export TELEGRAM_BOT_TOKEN="..." TELEGRAM_CHAT_ID="..."
python tracker.py
```

## Notes

The scheduled workflow needs the repository to stay public or to have Actions minutes available; a fork with its own secrets works the same way.

## Project Structure

```text
Fortnite_Update_bot/
├── .github/
│   └── workflows/
│       └── main.yml      # cron schedule, Python setup, secrets, state commit
├── tracker.py            # fetches the build, compares, sends the Telegram alert
├── last_status.txt       # last build number seen (written by the workflow)
└── README.md
```

## Author

**Mohamed Abdalnabi (AL-Natsha)**, front-end and software developer.

- GitHub: [@mohamedalnatsh](https://github.com/mohamedalnatsh)
- Portfolio: [mohamedalnatsh.github.io/portfolio](https://mohamedalnatsh.github.io/portfolio/)
- Email: [mohamed.alnatsh@gmail.com](mailto:mohamed.alnatsh@gmail.com)

## License

No license file is included in this repository. Ask the author before reusing the code.
