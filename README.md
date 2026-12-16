<h4 align="center">Maltego-powered OSINT tool for investigating Telegram<br></h4>

---

<p align="center">
<img src="static/maltego-telegram.png" alt="maltego-telegram" width="500px">
</p>

<p align="center">
  <a href="#features">Features</a> •
  <a href="#install">Install</a> •
  <a href="#usage">Usage</a>
</p>

---

**Maltego Telegram** is an OSINT utility that enables investigations on Telegram through a collection of Maltego Transforms. It brings Telegram data into Maltego, helping investigators explore connections and visualize relationships. Maltego Telegram is built for one thing — Telegram investigations — and makes them simple and intuitive.

# Features

## Sticker and custom emoji pack owners

<h1 align="left">
  <img src="static/stickers.png" alt="maltego-telegram"></a>
  <br>
</h1>

Identify the accounts behind sticker and custom emoji packs and retrieve their profiles when available. If a channel uses its own branded stickers or emoji, the pack owner may be the channel owner, an administrator, or another member of the team.

## The real IP behind a Telegram profile

<h1 align="left">
  <img src="static/ip.png" alt="maltego-telegram"></a>
  <br>
</h1>

Telegram enables peer-to-peer calls between contacts by default. With a single click, you can uncover the real IP address of a profile behind a direct call.

## The sender’s OS from images without metadata

<h1 align="left">
  <img src="static/os.png" alt="maltego-telegram"></a>
  <br>
</h1>

Telegram uses different image encoders across operating systems. Each encoder leaves distinctive compression patterns that can help identify the sender’s OS, even after all image metadata has been removed.

Combined with publication timestamps, these findings can help build a behavioral profile of the sender, revealing which devices they use, when they use them, and providing clues about their likely time zone.

## The profiles behind forwarded messages, even with «Nobody» selected

<h1 align="left">
  <img src="https://github.com/user-attachments/assets/6f2d875a-c0d1-48da-b5c2-82a5912c1c71" alt="maltego-telegram"></a>
  <br>
</h1>

Discover personal accounts associated with a channel through forwarded messages. When Telegram preserves a reference to the original author, their profile can be retrieved and linked to the channel.

Older messages may retain author references even after privacy settings change.

## Deleted posts and archived content

<h1 align="left">
  <img src="https://github.com/user-attachments/assets/f3708918-4c9f-44f2-8be9-483e4f19cbea" alt="maltego-telegram"></a>
  <br>
</h1>

Detect gaps in a channel’s message history that may indicate deleted posts. Check public Telegram archives for matching records and retrieve the original text, media, and publication date when available.

---

With over 20 Transforms available, there’s plenty more to explore. Browse the [full collection](https://github.com/vognik/maltego-telegram/tree/main/transforms) for additional capabilities.

# Install

1. Clone the repository
```bash
git clone https://github.com/vognik/maltego-telegram
cd maltego-telegram
```

2. Install dependencies
```bash
pip install -r requirements.txt
```

3. Configure Telegram API credentials

Obtain your `api_id` and `api_hash` from [Telegram](https://core.telegram.org/api/obtaining_api_id), then add them to `config.ini`.


4. Log in to Telegram
```bash
python login.py
```

Follow the prompts to authenticate your Telegram account.

5. Generate Maltego Transform files
```bash
python project.py
```

6. Import into Maltego

In Maltego, open **Import Config** and import both generated files:
- `entities.mtz`
- `telegram.mtz`

![imports](https://github.com/user-attachments/assets/e9ce7b6f-b14e-4239-83cd-2510ac3db9d5)

# Usage

1. Drag an entity from the **Entity Palette** onto the graph.
2. Right-click the entity to view available Transforms.
3. Select a Transform to run it.

https://github.com/user-attachments/assets/dba4b5b1-a82d-4e26-b8e4-d063f5456f88

## License

Maltego Telegram is licensed under the [GNU General Public License v3.0](README.md).

Built for the OSINT community. Contributions, ideas, and feedback are welcome.

Use responsibly and only for lawful investigations.
