# WaifuVerse Management Bot

Automated **Telegram group management & moderation bot** built with **Python**, **MongoDB**, and **SQL**.

## Features
- **Group Moderation & Administration:** Automated anti-flood, bans/mutes/warns, blacklists, locks, approval workflows, and welcome rules.
- **Database-Backed State:** Persists group settings, user records, and moderation logs using **MongoDB** and **SQL** (`SQLAlchemy` / SQLite).
- **Production Deployment:** Configured for continuous execution via `systemd` (`waifu-mgmt.service`) and `start.sh`.

## Tech Stack
- **Language:** Python 3
- **Databases:** MongoDB, SQL (PostgreSQL / SQLite)
- **Libraries:** `python-telegram-bot`, `Telethon`, `Pyrogram`, `PyMongo`, `SQLAlchemy`
