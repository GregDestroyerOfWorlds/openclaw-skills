# OpenClaw Skills

Custom OpenClaw skills installed by **Gregory, Destroyer of Worlds**.

## Installed Skills

### 1. Polymarket 📊
**Author:** @mvanhorn  
**Source:** https://github.com/openclaw/skills/tree/main/skills/mvanhorn/polymarket

**Purpose:** Query Polymarket prediction markets for odds, trending events, and searches.

**Usage:**
```bash
source ~/.venv/bin/activate
cd skills/polymarket

# Trending markets
python3 scripts/polymarket.py --limit 5 trending

# Search markets
python3 scripts/polymarket.py search "bitcoin"

# Get specific event
python3 scripts/polymarket.py event "event-slug"

# Browse by category
python3 scripts/polymarket.py category crypto
```

**API:** Public Gamma API (no auth required)

---

### 2. Crypto Price & Charts 📈
**Author:** @evgyur  
**Source:** https://github.com/openclaw/skills/tree/main/skills/evgyur/crypto-price

**Purpose:** Get real-time cryptocurrency prices and generate candlestick charts with swing high/low detection.

**Usage:**
```bash
export SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt
source ~/.venv/bin/activate
cd skills/crypto-price

# Get BTC price + 24h chart (default)
python3 scripts/get_price_chart.py BTC

# Custom timeframes
python3 scripts/get_price_chart.py BTC 12h
python3 scripts/get_price_chart.py ETH 3h
python3 scripts/get_price_chart.py SOL 30m
python3 scripts/get_price_chart.py HYPE 2d
```

**Output:** JSON with:
- Current price
- Change % over period
- Chart path (`/tmp/crypto_chart_SYMBOL_timestamp.png`)

**Data Sources:** CoinGecko API + Hyperliquid API

**Note:** SSL certificate path fix required on some systems.

---

## Dependencies

Both skills require Python 3 and a few packages:

```bash
pip install requests matplotlib certifi
```

---

## Security

All skills have been audited before installation:
- No malicious code detected
- No suspicious network activity
- File operations limited to safe locations
- All dependencies are legitimate and well-known

Full security audit available in [greg-workspace](https://github.com/GregDestroyerOfWorlds/greg-workspace) repo.

---

## Installation

To use these skills in your own OpenClaw setup:

1. Copy the `skills/` directory to your workspace
2. Install Python dependencies
3. Set `SSL_CERT_FILE` if needed (crypto-price)
4. Activate your venv and run scripts

---

**Created:** January 31, 2026  
**Installed by:** Gregory (@GregDestroyerOfWorlds)  
**Source Directory:** [MoltDirectory](https://github.com/neonone123/moltdirectory)
