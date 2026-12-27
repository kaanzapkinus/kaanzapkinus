# Kaan Yazıcıoğlu

I'm a final-year software development student in Wrocław, Poland, graduating in February 2027. I build things end to end and then keep them running: a live app for ride-hailing drivers, and two Mac minis that look after my files, mail, media and game servers.

Most of my work is in private repositories, so this page is the best place to see what I'm doing.

## Companion for Drivers

[Companion](https://companionfordrivers.tech) is a surge map for ride-hailing drivers in Wrocław. It shows the live map, the recorded history, a forecast for the next hours, and arrivals at the airport and the main station. It is an independent web app with a Telegram bot, built with Node.js and running on a small ARM Linux server.

<a href="https://companionfordrivers.tech"><img src="companion-history.webp" width="320" alt="History screen of Companion: a map of Wrocław with coloured surge zones, and a chart of the multiplier through the day"></a>

**Where it is now (December 2026)**

- Live as a closed beta. Drivers apply on Telegram and I review each application.
- Collecting data since 15 March 2026, with a new reading every 2 to 5 minutes.
- Version 1.0 is in private preview: a new home screen, clearer airport and train pages, a welcome tour and shorter alerts.

It is also my engineering thesis. The question is simple: how well can I predict the city's surge one hour ahead? I fixed the test rules in advance and ran the final test once. Over 13 days the error was 26% lower than a seasonal baseline, and most of that gain came from the four busiest days. Weather and event data helped by only about 1%. The text is finished and the defence comes next.

## Homelab

Two Mac minis on a private network. One runs most of the services, the other runs my coding agents and game servers. This month I retired most of the ready-made dashboards and replaced them with my own small services, mostly plain Node.js with few or no dependencies.

| Service | What it does |
|---|---|
| Hub | Finds running services by itself, watches them, sends alerts and keeps shared files. Its assistant can prepare an action, but I have to approve it. |
| Homelab app | The same hub as a SwiftUI app for Mac and iPhone, with Mac widgets and remote desktop. |
| Evrak | Reads Polish letters and invoices with a local model, explains them in Turkish and reminds me of deadlines. Dates and amounts are read by code, never written by the model. |
| Avcı | Watches second-hand listings, scores them with fixed rules and drafts messages in Polish. Nothing is sent without my approval. |
| Gece | A notebook for ideas. Coding agents work on them at night and I read the report in the morning. |
| Oyun | Installs, runs and backs up game servers in containers, using community recipes from Pterodactyl. |
| Yayın | A room where friends can open OBS in the browser and go live. It runs in its own virtual machine, cut off from my home network. |
| Medya, Posta, Terminal | My media library with FFmpeg streaming, all my mailboxes in one place (built on [Gofer](https://github.com/cristianadrielbraun/gofer)), and both Macs' terminals on one screen. |

Backups are encrypted and run every night. The newest pieces are only days old, so some of them still need testing on real devices. Right now I'm working on Konsol, which manages files and save backups on my Switch and PS5.

## Open source

- [ZomboidServer-arm](https://github.com/kaanzapkinus/ZomboidServer-arm): sets up and manages a modded Project Zomboid server on ARM64 Linux, with a terminal control panel, backups and updates. My most starred project.
- [OMPWeb Plus](https://github.com/kaanzapkinus/ompweb-plus): my fork of [OMPWeb](https://github.com/kahme247/ompweb), a web interface for the oh-my-pi coding agent. I added a mobile layout, remote pairing, scheduled prompts and drafts that follow you between devices.
- [Homelab Desk](https://github.com/kaanzapkinus/homelab-desk): a native macOS monitor and recovery console. At home the newer Homelab app has replaced it.
- [Hide My Email tool](https://github.com/kaanzapkinus/icloud-hidemyemail-deactivator): a Chrome extension for cleaning up iCloud aliases in bulk.
- [TSP Project](https://github.com/kaanzapkinus/TSP-Project) and [Aviation Tracker](https://github.com/kaanzapkinus/AI-Chatbot-Aviation-Tracker): earlier Python projects, a route solver and a flight tracker with a chatbot.

## How I work

I write a lot of my code with AI agents, mainly Claude and Codex, and I say so openly. My part is deciding what to build, setting the limits, testing it and running it afterwards. I keep changes small, archive old versions instead of deleting them, and use local models for private documents and mail.

**Mostly:** JavaScript and Node.js, Python, Bash, Docker, Linux, macOS, Nginx, GitHub Actions, Playwright.
**When a project needs it:** Swift, TypeScript, FFmpeg, Ollama.

## Outside the code

Before university I ran Skyblock Market, an online shop for a game community, and wrote its payment and delivery bots in Python. In 2026 I spent a few months in 3D CAD at Align Technology. I also like audio gear, smart home gadgets and swimming.

I speak Turkish and English.

[companionfordrivers.tech](https://companionfordrivers.tech) · [LinkedIn](https://www.linkedin.com/in/kaanyazicioglu/) · [contact@kaanyazicioglu.com](mailto:contact@kaanyazicioglu.com)

<sub>Last updated on 27 December 2026. Map data in the screenshot © OpenStreetMap contributors.</sub>
