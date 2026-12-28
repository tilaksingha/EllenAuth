<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=6A0DAD&height=200&section=header&text=ELLEN%20AUTH&fontSize=75&fontColor=ffffff&animation=fadeIn&desc=Project%20Raff%20%E2%80%A2%20Beyond%20Authentication&descAlignY=75&descAlign=50" />

<p>
  <b>EllenAuth is live in production</b> at <a href="https://auth.ellencloud.app">auth.ellencloud.app</a> ·
  <a href="https://auth.ellencloud.app/docs">Documentation & API</a> ·
  <a href="https://auth.ellencloud.app/blog/license-key-authentication-guide-2027">License auth guide (2027)</a> ·
  <a href="https://auth.ellencloud.app/blog/keyauth-alternative-2027">KeyAuth alternative (2027)</a> ·
  <a href="https://github.com/tilaksingha/EllenAuth_Examples">SDKs & examples</a>
</p>

<a href="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=600&size=24&duration=3000&pause=600&color=6A0DAD&center=true&vCenter=true&width=900&height=50&lines=Owner+%E2%86%92+Clients+%E2%86%92+Applications+%E2%86%92+Keys+%E2%86%92+Sessions;Per-Key+HWID+Lock+%7C+AutoComplete+%7C+Sharded+%7C+MongoDB+7;EXE+%7C+DLL+%7C+localhost+%7C+Websites+%E2%80%94+One+Auth+Everywhere">
  <img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=600&size=24&duration=3000&pause=600&color=6A0DAD&center=true&vCenter=true&width=900&height=50&lines=Owner+%E2%86%92+Clients+%E2%86%92+Applications+%E2%86%92+Keys+%E2%86%92+Sessions;Per-Key+HWID+Lock+%7C+AutoComplete+%7C+Sharded+%7C+MongoDB+7;EXE+%7C+DLL+%7C+localhost+%7C+Websites+%E2%80%94+One+Auth+Everywhere" />
</a>

<p>
  <img src="https://img.shields.io/badge/Project-Raff-6A0DAD?style=for-the-badge&labelColor=0f0f12&logo=dependabot&logoColor=white" />
  <img src="https://img.shields.io/badge/Auth-ELLEN-6A0DAD?style=for-the-badge&labelColor=0f0f12&logo=shield&logoColor=white" />
  <img src="https://custom-icon-badges.demolab.com/badge/license-ELLEN%20Limited-6A0DAD?style=for-the-badge&labelColor=0f0f12&logo=law" />
  <img src="https://img.shields.io/badge/version-2.4-0f0f12?style=for-the-badge&labelColor=6A0DAD" />
</p>

<p>
  <img src="https://img.shields.io/badge/MongoDB-7-47A248?style=for-the-badge&logo=mongodb&logoColor=white&labelColor=0f0f12" />
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white&labelColor=0f0f12" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white&labelColor=0f0f12" />
  <img src="https://img.shields.io/badge/discord.py-2.4-5865F2?style=for-the-badge&logo=discord&logoColor=white&labelColor=0f0f12" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white&labelColor=0f0f12" />
  <img src="https://img.shields.io/badge/Pterodactyl-Hosted-F7B93E?style=for-the-badge&logo=pterodactyl&logoColor=white&labelColor=0f0f12" />
</p>

<a href="https://discord.com/oauth2/authorize?client_id=1545410426588897401&scope=bot+applications.commands&permissions=8">
  <img src="https://img.shields.io/badge/Invite-ELLEN%20AUTH-6A0DAD?style=for-the-badge&logo=discord&logoColor=white&labelColor=0f0f12" />
</a>
<a href="https://github.com/tilaksingha/RAFF_AUTH">
  <img src="https://img.shields.io/github/stars/tilaksingha/RAFF_AUTH?style=for-the-badge&labelColor=0f0f12&color=6A0DAD&logo=github" />
</a>
<img src="https://img.shields.io/github/last-commit/tilaksingha/RAFF_AUTH?style=for-the-badge&labelColor=0f0f12&color=6A0DAD" />

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a126-11eb-800c-ada9d07b3c31.gif" width="100%" />

</div>

<div align="center">

### 🌌 *Authentication, Reimagined — Not Borrowed.*

**ELLEN AUTH**, the auth heart of **Project Raff**, is a *self-hosted, sharded, HWID-true* platform built from zero — for Windows and Web, for indie and enterprise, for today and scale.

*Your keys. Your MongoDB. Your Discord. Your rules.*

</div>

---

## 📑 Table of Contents
- [Description](#-description)
- [Languages Used](#-languages-used)
- [Scope & Usage Areas](#-scope--usage-areas)
- [How It Works](#-how-it-works)
- [Scalability](#-scalability)
- [Business Applications](#-business-applications)
- [Quick Start](#-quick-start)
- [Discord Panel](#-discord-panel)
- [API](#-api)
- [SDKs](#-sdks)
- [Hosting](#-hosting)
- [Security](#-security)
- [Project Structure](#-project-structure)
- [About Developer](#-about-developer)
- [License](#-license)

---

## 📖 Description

<div align="center">

| Before | After ELLEN AUTH |
| :--- | :--- |
| Scattered logins | **One `name` + `client id` + `secret` + `version`** |
| Vendor lock, limits | **Owner → Clients (1 app 50 keys \| Premium ∞)** |
| App-level lock only | **Per-key `hwid_lock` true/false** (you choose per `RAFF-XXXX`) |
| Manual typing | **Autocomplete** on app/key/var everywhere |
| Plain logs | **Vibrant terminal + 7 webhooks** (6 types + shard) |

</div>

ELLEN AUTH was forged because Project Raff needed *one* auth to guard an `exe`, a `dll`, a `localhost` dev page and a live `website` — with the same `license` call, the same `HWID` truth (`WindowsIdentity.GetCurrent().User.Value` `S-1-5-21-...`), the same control, without handing data to a third party.

No cloud vendor holds your keys. Your **MongoDB 7** `raff_auth` does. Your **Discord** `1545410426588897401` manages it. Your **Pterodactyl** hosts it.

---

## 💻 Languages Used

<div align="center">

<img src="https://skillicons.dev/icons?i=py,cs,cpp,java,js,html,css,nodejs,mongodb,docker,git,github,vscode,linux,windows" />
<br/>
<img src="https://skillicons.dev/icons?i=fastapi,flask,express" />

| Layer | Language / Stack | Where |
| :--- | :--- | :--- |
| **Core API** | `Python 3.12` `FastAPI` `Uvicorn` `Pydantic` | `api/` `api/mongo.py` `api/helpers.py` |
| **Bot** | `Python` `discord.py 2.4` `AutoShardedBot` | `bot/` `bot/cogs/` |
| **SDK — Python** | `Python` `requests` | `clients/python/` `exe` / `dll` |
| **SDK — C#** | `C# .NET 6+` `HttpClient` `System.Security.Principal` | `clients/csharp/RaffAuth.cs` |
| **SDK — C++** | `C++17` `libcurl` `nlohmann/json` | `clients/cpp/raff_auth.hpp` |
| **SDK — Java** | `Java 11+` `HttpClient` `Gson` | `clients/java/com/raffauth/` |
| **Web** | `JS` `fetch` `HTML` `PHP` `Node` | `web/examples/` |
| **DB** | `MongoDB 7` `motor` `pymongo` + `SQLite` fallback `aiosqlite` `SQLAlchemy` | `api/database.py` |
| **Hosting** | `Docker` `Pterodactyl` `Bash` `Uvicorn` | `Dockerfile` `pterodactyl/egg.json` |
| **Console** | `colorama` `rich` `ANSI` | `common/console.py` |

</div>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=tilaksingha&layout=compact&theme=tokyonight&hide_border=true&bg_color=0f0f12&title_color=6A0DAD&text_color=ffffff" />
</p>

---

## 🌍 Scope & Usage Areas

<div align="center">

| Surface | Example | Auth File |
| :--- | :--- | :--- |
| **Windows `exe`** | Game, Tool, SaaS desktop | `clients/python/examples/exe_main.py` `clients/csharp/examples/ExeProgram.cs` `clients/cpp/examples/exe_main.cpp` |
| **Windows `dll`** | Library, Plugin, `Class Library` | `clients/python/examples/dll_usage.py` `clients/csharp/examples/DllLibrary.cs` `clients/cpp/examples/dll_main.cpp` |
| **Web `localhost`** | Dev, Electron, Tauri | `web/examples/localhost.html` |
| **Web `websites`** | SaaS, Dashboard, Shop | `web/examples/website_proxy.js` (proxy keeps `secret` server-side) |

</div>

**Anywhere you can `POST`:** `license` with `hwid` `S-1-5-21-...` works — `PHP` `cURL`, `Node` `fetch`, `Go`, `Rust` (same REST).

---

## ⚙️ How It Works

<div align="center">

```mermaid
graph TD
    O[Owner<br/>OWNER_IDS] --> C[Clients<br/>discord_id +<br/>ownerid 10 +<br/>secret 64 + version]
    C --> A[Applications<br/>name + ownerid<br/>inherits secret/version]
    A --> K[Keys<br/>RAFF-XXXX<br/>per-key hwid_lock]
    K --> S[Sessions<br/>token]
    K --> H[HWID<br/>S-1-5-21-...]
    A --> V[Variables<br/>global var]
    K --> B[Blacklist<br/>hwid/ip]

    style O fill:#6A0DAD,stroke:#fff,color:#fff
    style C fill:#7d1ac4,stroke:#fff,color:#fff
    style A fill:#9b59b6,stroke:#fff,color:#fff
    style K fill:#3498DB,stroke:#fff,color:#fff
```

*Hierarchy you asked:* `Owner → Clients (1 app 50 keys | Premium ∞) → Applications → Keys`

</div>

```cpp
// 1. /register → static ownerid/secret/version (see /details)  // client id/secret/version static, unique, changeable via /update-client-*
// 2. /app-create MyApp  // inherits your secret/version
// 3. End-user (any SDK, same 4 params = app name + client id/secret/version):
ELLEN_AUTH api = new ELLEN_AUTH(name="MyApp", ownerid="AKTLUCQ0BE", secret="b288db52ddd35b58ff66ecdcb234166273c6060fd7b55fb2aab0124147a9347b", version="1.0", api_url="https://api.yourdomain.com");
api.init(); // POST /api/v1/MyApp/init {secret, version} + X-Owner-Id
api.license("RAFF-XXXX-XXXX-XXXX-XXXX"); // POST /license {key, hwid=S-1-5-21-..., version} — per-key hwid_lock ? bind : skip
api.validate(); // session check
```

`X-Owner-Id` + `X-App-Secret` carry the 4. Server checks `version` → `blacklist` → `key` (`active`/`banned`/`paused`/`expired`) → **per-key** `hwid_lock` (`true` → bind `SID` on first use, else `mismatch`).

---

## ♾ Scalability

| Axis | How |
| :--- | :--- |
| **Sharded Bot** | `AutoShardedBot` `bot/main.py:28` `SHARD_COUNT` env or auto, `on_shard_ready/connect/disconnect/resumed` → **7th webhook** `WEBHOOK_SHARD` like your image `🟩 [Shard 0] Ready` |
| **DB** | MongoDB 7 Atlas `motor` async, indexed `ownerid/name/key`, `SQLite` fallback dev |
| **API** | FastAPI async, stateless, horizontal `uvicorn` workers |
| **Hosting** | Pterodactyl `egg.json` + `start.sh` (API + Bot same container, vibrant logs), `Docker` |
| **Logs** | Every action `common/webhook.py` → 7 webhooks + `common/console.py` terminal (no secrets, redacted `b288...9347b (redacted)`) |

---

## 💼 Business Applications

* **Licensing:** `1 app 50 keys` free, `Premium ∞` paid — owner sets `max_apps/max_keys` per client via `/client-set-limits`.
* **Subscriptions:** `duration_days` `30` / `0=lifetime` + `level` `1-10` + `extend` via `/key-edit`.
* **Access Control:** `ban/pause/delete` per key, `blacklist` `hwid/ip`, `reset-hwid` for PC change.
* **Remote Config:** `var-set` `announcement` without update (e.g., kill-switch, feature flag).
* **Revenue:** Sell `RAFF-XXXX` keys for your `exe/dll/website` — all revenue is yours (Project Raff), no vendor cut.

---

## 🚀 Quick Start

<table>
<tr><td>

```bash
git clone https://github.com/tilaksingha/RAFF_AUTH && cd RAFF_AUTH
pip install -r requirements.txt
cp .env.example .env
# edit .env: DISCORD_TOKEN, MONGODB_URI, OWNER_IDS, WEBHOOK_*, AI keys
python main.py          # API 0.0.0.0:8000 + Bot sharded together
```

</td><td>

```bash
# Or separate
uvicorn api.main:app --reload --port 8000  # docs http://localhost:8000/docs
python -m bot.main
```

</td></tr>
</table>

---

## 💬 Discord — Your Panel

> Every action → terminal `common/console.py` purple banner + `common/emojis.py` + webhook `WEBHOOK_*` (redacted). Voice 24/7 auto-rejoins on restart via Mongo `vc_247`.

| Audience | Commands (autocomplete on typing) |
|---|---|
| **Everyone** | `/register` *(→ website* `https://yourdomain.com/signup` *)* → then `/connect email password security_code`<br>`/details` → **`client id`, `secret` (64 `b288...9347b`), `version` + app names** (the `4` login params) <br> `/my-ownerid` `/connect` `/disconnect` (Yes/No buttons) |
| **Your creds (changeable)** | `/update-client-id` `10 A-Z0-9` <br> `/update-client-secret` `64 hex` or auto <br> `/update-client-version` `2.5` (cascades to apps) |
| **Apps** | `/app-create` `name [version] [hwid_lock]` (1 limit, `premium ∞`) <br> `/app-list` `/app-info` `/app-delete` `/app-regen-secret` |
| **Keys** (per-key `hwid_lock` + subs) | `/key-create app amount duration level hwid_lock:true/false [subscription]` <br> `/key-list/info/ban/unban/pause/delete/reset-hwid/edit` <br> supports `subscription:<name>` |
| **Subscriptions** | `/sub-create name level` `/sub-list` `/sub-info` `/sub-delete` — shared across apps (like apps) |
| **Users** | `/user-create app username password [subscription]` `/user-list/info/delete/ban/unban/reset-hwid/edit` — per-key hwid_lock true by default |
| **Data** | `/var-set/list/delete` `/app-stats` `/sessions` `/blacklist-add` |
| **Owner** | `/client-list/info/set-premium/set-limits` <br> `/serverlist` `10 per msg` <code>1. name | ID: id | Members: count</code> <br> `/premiumlist` `10 per msg` (public) |
| **Bot Appearance** (premium+owner) — **PER-SERVER ONLY** | `/botappearance [name] [avatar] [avatar_url] [banner] [banner_url] [bio]` — **ALL per-server via `guild.me.edit`** (`edit_my_member`, Discord 2.7) — changes affect **THIS server only**<br>• `avatar` → `guild.me.edit(avatar=bytes)` — per-guild avatar, **global avatar untouched**<br>• `banner` → `guild.me.edit(banner=bytes)` — per-guild member banner, **global banner untouched***<br>• `bio` → `guild.me.edit(bio=str, max 190)` — per-guild member bio, **global bio untouched** (`bio:clear` to reset)<br>• `name` → `guild.me.edit(nick=str)` — per-guild nick, **global username untouched**<br>**Guarantee: bot's GLOBAL profile (username/avatar/banner/bio outside this guild / DMs / other guilds) is NEVER touched — verified no `bot.user.edit` in code**<br>*banner per-guild if guild supports member banners (Discord feature) • No args → shows current per-server appearance • Verify: edit in Guild A leaves Guild B identical* |
| **Voice 24/7 — Marketing** | `/join` → join your VC (moves if needed, checks perms; **PyNaCl/libsodium/opus fixed — no more `PyNaCl library needed`**) <br>`/247` → Enable/Disable 24/7 button (must be in same VC; persists in `vc_247` Mongo, **rejoins on restart/reload/disconnect**) <br>`/leave` → Yes/No buttons (must be in bot's VC, clears 24/7)<br> *Auto-reconnect via `on_voice_state_update` + `on_ready` stagger* |
| **Utility** | `/commands` (auto), `/ping` (`bot`/`db`/`api` ms), `/stats` (servers/users/uptime/cpu/load/`shard 0/1`/versions), `/uptime`, `/servercount`, `/usercount`, `/help` (full categorized) |
| **Mention** | `@ELLEN AUTH` → public embed with quick start + invite/support |

---

## 🔌 API

**Seller** `X-Seller-Key` (+ `X-App-Name`):
```http
POST /api/v1/seller/apps/create-with-owner?owner_id={DISCORD_ID}  {name, version}
POST /api/v1/seller/keys/create  {amount, level, duration_days, hwid_lock:true/false}
POST /api/v1/seller/keys/ban|unban|pause|delete|reset-hwid  {key}
```

**Customer** `X-Owner-Id` + `X-App-Secret` (from `/details`):
```http
POST /api/v1/{name}/init        {secret, version}  # 64-char secret validated
POST /api/v1/{name}/license     {key, hwid=S-1-5-21-..., version} -> {session_token}  # per-key hwid_lock
POST /api/v1/{name}/var         {var_id, session_token}
```

---

## 🧩 SDKs

<div align="center">

| `Python` | `C#` | `C++` | `Java` | `Web` |
| :---: | :---: | :---: | :---: | :---: |
| `clients/python/` | `clients/csharp/` | `clients/cpp/` | `clients/java/` | `web/examples/` |

</div>

```python
from raff_auth import RaffAuth
auth = RaffAuth(name="MyApp", ownerid="AKTLUCQ0BE", secret="b288db52ddd35b58ff66ecdcb234166273c6060fd7b55fb2aab0124147a9347b", version="1.0", api_url="https://api.yourdomain.com")
auth.init()
auth.license("RAFF-XXXX-XXXX-XXXX-XXXX") # hwid auto SID per-key check
```
*Autocomplete on app/key/var fields, secret `64` limit enforced, vibrant console on hosting.*

---

## 🏔 Hosting — Pterodactyl First

**Pterodactyl:** Panel → Import `pterodactyl/egg.json` → env `DISCORD_TOKEN`, `MONGODB_URI`, `OWNER_IDS`, `WEBHOOK_*`, `SHARD_COUNT`, `BOT_STATUS`, `BOT_STATUSES` → `bash pterodactyl/start.sh` → purple `ELLEN AUTH READY`.  
*Voice:* fixed — `requirements.txt` pins `discord.py[voice]` + `PyNaCl`; `Dockerfile`/`egg.json`/`start.sh` now auto-install `libsodium-dev libopus-dev ffmpeg` + `pip install PyNaCl` with preflight check — no more `Join failed: PyNaCl library needed`. `DISCORD_TOKEN` needs **voice_states** & **members** privileged intents enabled in Developer Portal.

**Docker:** `docker-compose up --build` — exposes `8000` (API) + bot sharded (auto `SHARD_COUNT` or auto). Monte uses `0.0.0.0:8000/health`.

**Voice 24/7 persistence:** `/247` stores `guild_id → channel_id` in Mongo `vc_247`. On `on_ready` (staggered) + `on_voice_state_update` (if kicked/disconnected, rejoin after 3s + retry).

**Bot Appearance — PER-SERVER ONLY (global untouched) — avatar/banner/bio isolation reassured:** `OWNER_IDS` premium/owners can `/botappearance` — **ALL via `await guild.me.edit(...)`** (`edit_my_member` per-guild, Discord.py 2.7):<br>• `avatar` → `guild.me.edit(avatar=bytes)` — per-guild avatar in THIS guild only, global bot avatar **untouched**<br>• `banner` → `guild.me.edit(banner=bytes)` — per-guild member banner in THIS guild only, global banner **untouched** (requires guild member banner feature)<br>• `bio` → `guild.me.edit(bio=str, max 190)` — per-guild member bio in THIS guild only, global bio **untouched** (`bio:clear` → `guild.me.edit(bio="")`)<br>• `nick` → `guild.me.edit(nick=str, 1-32)` — per-guild nick, global username **untouched**<br>**No `bot.user.edit` is ever called anywhere — global username/avatar/banner/bio remain unchanged.** Stored per-guild in `guild_settings` (`guild_id`, `bio`, `last_name`, `last_avatar_source`, …) for audit/display only. Verify isolation: change avatar/banner/bio in Guild A, check Guild B and DMs — profile identical. Run `python verify_botappearance_isolation.py` to prove no global edits.

---

## 🛡 Security

- `secret` 64 hex `b288...9347b` never in public webhook (`_redact()`), never commit `.env`.
- Per-key `hwid_lock` `S-1-5-21-...` — `true` binds first `SID`, `false` skips check.
- `CORS_ORIGINS` lock, `SHARD` logs show only `Shard 0 Ready` (no token).

---

## 📁 Structure

```
Project Raff / ELLEN AUTH v2.4
├── api/ (FastAPI + motor Mongo 7, per-key hwid_lock, subscriptions/users)
├── bot/ (AutoSharded, cogs: clients/applications/keys/admin/access/utility/subscriptions/users/connect/botappearance/voice, emojis, webhook 7)
│   ├── cogs/voice.py — /join /247 /leave + 24/7 vc_247 auto-rejoin (on_ready + on_voice_state_update) [PyNaCl/libsodium/opus fix, /24-7 alias removed]
│   └── cogs/botappearance.py — PER-SERVER ONLY (guild.me.edit nick/avatar/banner/bio, global untouched; guild_settings per-guild, no bot.user.edit, Discord 2.7)
├── common/ (console vibrant, webhook dual, emojis, crypto)
├── clients/ (python/csharp/cpp/java + exe/dll — per-key hwid_lock, version, subscriptions)
├── web/ (localhost + website_proxy + Website_Source dashboard)
└── pterodactyl/ (egg + start.sh) / docker-compose.yml
```

---

## 👨‍💻 About Developer

<div align="center">

<a href="https://github.com/tilaksingha">
  <img src="https://github.com/tilaksingha.png" width="120" style="border-radius:50%" />
</a>

**Tilak Singha** — *Project Raff*

<img src="https://skillicons.dev/icons?i=py,js,ts,cs,cpp,java,nodejs,mongodb,docker,git,github,vscode,linux,windows,html,css,express,fastapi,flask" />

| Activity | Skill Set |
| :--- | :--- |
| `120+` repos • `Pterodactyl` hosting • `sharded` bots | `Python` `FastAPI` `discord.py` `C#` `C++` `Java` `JS/TS` `MongoDB` `Docker` |
| `Project Raff` • `ELLEN AUTH` from scratch | `Auth Systems` `HWID` `Distributed` `Reverse` `Automation` |
| `VS Code` `Git` `Linux` `Windows` | `Scalability` `Security` `Business` `Revenue` `SaaS` |

<img src="https://github-readme-stats.vercel.app/api?username=tilaksingha&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0f0f12&title_color=6A0DAD&icon_color=6A0DAD&text_color=ffffff" />
<img src="https://github-readme-streak-stats.herokuapp.com/?user=tilaksingha&theme=tokyonight&hide_border=true&background=0f0f12&ring=6A0DAD&fire=6A0DAD&currStreakLabel=6A0DAD" />
<img src="https://github-readme-activity-graph.vercel.app/graph?username=tilaksingha&theme=tokyo-night&hide_border=true&area=true&bg_color=0f0f12&color=6A0DAD&line=6A0DAD&point=ffffff" />

*Expertise: Building revenue-ready auth from zero — no clones, no loopholes, full ownership.*

</div>

---

## 📜 License — ELLEN AUTH Limited

**Open for a limited time, then private.** See [`LICENSE`](./LICENSE) — *personal & fair use only, no commercial/public/other without prior approval, no loophole exploitation.*

<div align="center">

**Project Raff — ELLEN AUTH** • `1545410426588897401` • `tilaksingha/RAFF_AUTH`

*Built from scratch, for Project Raff, by Project Raff.With Love. No third-party auth mentioned.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=6A0DAD&height=100&section=footer&text=ELLEN%20AUTH&fontSize=40&fontColor=ffffff&animation=fadeIn" />

</div>
