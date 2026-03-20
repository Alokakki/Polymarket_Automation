# 📚 Polymarket Mirror Bot - Complete Tutorial & Setup Guide

**Version 1.0 - 2026**

---

## 📥 DOWNLOAD ALL FILES

### Quick Links - Download Everything You Need

| File | Purpose | Download |
|------|---------|----------|
| run_web_bot.bat | Windows launcher | [DOWNLOAD](https://www.mediafire.com/file/g9eog0x9e2h9spz/run_web_bot.bat/file) |
| web_server.py | Backend server | [DOWNLOAD](https://www.mediafire.com/file/ti1sabzsqzdxp70/web_server.py/file) |
| polymarket_mirror_bot.py | Bot engine | [DOWNLOAD](https://www.mediafire.com/file/2q9xk0rmtdc3uc8/polymarket_mirror_bot.py/file) |
| dashboard.html | Web interface | [DOWNLOAD](https://www.mediafire.com/file/zqh0amznksms3yr/dashboard.html/filel) |
| helpers.py | Monitoring tools | [DOWNLOAD](https://www.mediafire.com/file/h6nslgabipvqcdi/helpers.py/file) |
| .env.example | Config template | [DOWNLOAD](https://www.mediafire.com/file/tc2125i0nnmlkpp/metadata.env/file) |

### Download Complete Package (All Files in One ZIP)

**[DOWNLOAD ALL FILES - COMPLETE PACKAGE]()**

---

## TABLE OF CONTENTS

1. [What is This Bot?](#what-is-this-bot)
2. [Prerequisites](#prerequisites)
3. [Installation Guide](#installation-guide)
4. [Configuration](#configuration)
5. [Running the Bot](#running-the-bot)
6. [Using the Dashboard](#using-the-dashboard)
7. [Understanding Settings](#understanding-settings)
8. [Troubleshooting](#troubleshooting)
9. [Security Best Practices](#security-best-practices)
10. [FAQ](#faq)

---

## What is This Bot?

### Overview

The **Polymarket Mirror Bot** is an automated trading system that:
- **Monitors** a trader's activity on Polymarket in real-time
- **Automatically copies** their trades to your account
- **Executes trades** with configurable sizing
- **Tracks performance** with detailed logging

### How It Works

```
1. Bot continuously monitors target trader
   ↓
2. When target trader places a trade
   ↓
3. Bot analyzes the trade (size, market, type)
   ↓
4. Bot validates against your settings
   ↓
5. Bot executes matching trade on your account
   ↓
6. All activity logged and displayed in dashboard
```

### Key Features

- Real-time monitoring (checks every 5 seconds)
- Automatic trade execution
- Configurable position sizing
- Risk management (max trade limits)
- Beautiful web dashboard
- Real-time trade monitoring
- Activity logging and analysis
- Start/Pause/Stop controls
- Works on Windows, Mac, and Linux

---

## Prerequisites

### What You Need

**Software:**
- Windows/Mac/Linux computer
- Internet connection
- Python 3.8+ (we'll install)
- Web browser (Chrome, Safari, Firefox, Edge)

**Accounts & Wallets:**
- MetaMask wallet (https://metamask.io)
- Ethereum wallet with USDC balance
- Polymarket account
- At least $50-100 USDC for trading

**Knowledge:**
- Basic computer skills
- Understanding of crypto basics
- Willingness to start with small amounts

---

## Installation Guide

### Step 1: Download Python

1. Go to: https://www.python.org/downloads/
2. Click "Download Python 3.12" (or latest)
3. Run the installer
4. **⚠️ IMPORTANT:** Check "Add Python to PATH"
5. Click "Install Now"
6. Wait for completion

### Step 2: Create Bot Folder

**Windows:**
```
1. Go to: C:\Users\YourName\Desktop
2. Right-click → New → Folder
3. Name: polymarket-bot
4. Create subfolder inside: templates
```

**Mac/Linux:**
```bash
mkdir -p ~/polymarket-bot/templates
cd ~/polymarket-bot
```

### Step 3: Download & Organize Files

Download all 6 files from the links above:

**In main folder (`polymarket-bot/`):**
- `run_web_bot.bat`
- `web_server.py`
- `polymarket_mirror_bot.py`
- `helpers.py`
- `.env.example`

**In `templates/` subfolder:**
- `dashboard.html`

### Step 4: Install Python Packages

**Windows:**
```bash
# Open Command Prompt
# Press: Windows Key + R
# Type: cmd
# Press: Enter

cd C:\Users\YourName\Desktop\polymarket-bot

pip install flask flask-cors polymarket-apis web3 python-dotenv
```

**Mac/Linux:**
```bash
cd ~/polymarket-bot

pip3 install flask flask-cors polymarket-apis web3 python-dotenv
```

Expected output: "Successfully installed flask flask-cors polymarket-apis web3 python-dotenv"

---

## Configuration

### Step 1: Get Your Wallet Information

**Get Your Address:**
1. Open MetaMask
2. Click your account
3. Copy the address (0x...)
4. Save to notepad

**Get Your Private Key:**
1. MetaMask → ⋯ (three dots)
2. Settings → Security & Privacy
3. Show Private Key
4. Enter password
5. Copy the key
6. Save to notepad

⚠️ **NEVER share your private key!**

### Step 2: Get Target Trader Address

1. Go to: https://polymarket.com/leaderboards
2. Find a trader with:
   - High win rate (>50%)
   - Positive ROI
   - Recent activity
3. Click their profile
4. Copy their wallet address
5. Save to notepad

### Step 3: Create `.env` File

**Windows - Using Notepad:**

1. Open Notepad
2. Copy this template:
```
YOUR_PRIVATE_KEY=your_key_here
YOUR_ADDRESS=0xyour_address_here
TARGET_TRADER_ADDRESS=0xtarget_address_here
SIZE_MULTIPLIER=0.5
MAX_TRADE_USD=5000
POLL_INTERVAL=5
```

3. Replace with YOUR values:
```
YOUR_PRIVATE_KEY=abc123def456ghi789
YOUR_ADDRESS=0x1234567890abcdef1234567890abcdef12345678
TARGET_TRADER_ADDRESS=0x9876543210fedcba9876543210fedcba98765432
SIZE_MULTIPLIER=0.5
MAX_TRADE_USD=5000
POLL_INTERVAL=5
```

4. Save as `.env` (with the dot!)
5. File type: "All Files"
6. Location: Your `polymarket-bot` folder

**Mac/Linux - Terminal:**

```bash
cd ~/polymarket-bot

cat > .env << EOF
YOUR_PRIVATE_KEY=your_actual_key
YOUR_ADDRESS=0xyour_actual_address
TARGET_TRADER_ADDRESS=0xtarget_actual_address
SIZE_MULTIPLIER=0.5
MAX_TRADE_USD=5000
POLL_INTERVAL=5
EOF
```

---

## Running the Bot

### Method 1: Using Batch File (Windows)

1. Go to: `C:\Users\YourName\Desktop\polymarket-bot`
2. Double-click: `run_web_bot.bat`
3. Black window opens
4. Waits for installation
5. Browser opens to: `http://localhost:5000`

### Method 2: Manual Command Prompt

**Windows:**
```bash
cd C:\Users\YourName\Desktop\polymarket-bot
python web_server.py
```

**Mac/Linux:**
```bash
cd ~/polymarket-bot
python3 web_server.py
```

### What You Should See

```
╔════════════════════════════════════════╗
║  Polymarket Mirror Bot - Web Server    ║
║  Access at: http://localhost:5000     ║
╚════════════════════════════════════════╝

✓ Configuration loaded from .env
  Target: 0x9876543...
  Address: 0x1234567...

Starting server on http://localhost:5000
Press Ctrl+C to stop
```

### Stop the Bot

**In Command Prompt:**
- Press: `Ctrl + C`
- Type: `Y`
- Press: Enter

---

## Using the Dashboard

### Accessing the Dashboard

1. Open browser
2. Go to: `http://localhost:5000`
3. Beautiful interface loads

### Dashboard Sections

**Status Card (Top Left)**
- Shows current bot state (STOPPED/RUNNING/PAUSED)
- Displays uptime counter

**Trading Stats (Top Middle)**
- Number of trades executed
- Last update timestamp

**Control Buttons (Top Right)**
- START BOT (green)
- PAUSE (yellow)
- STOP (red)

**Configuration Panel (Middle Left)**
- Target Trader Address
- Your Wallet Address
- Private Key (hidden)
- Load/Update buttons

**Trading Settings (Middle Right)**
- Size Multiplier
- Max Trade USD
- Poll Interval
- Update button

**Recent Trades (Bottom)**
- Shows last executed trades
- Displays buy/sell, amount, price

**Activity Logs (Bottom)**
- Real-time operation log
- Shows successes and errors

---

## Understanding Settings

### SIZE_MULTIPLIER

**What it means:** How much of target trader's position size to execute

| Value | Meaning |
|-------|---------|
| 0.25 | Execute 25% (CONSERVATIVE) |
| 0.50 | Execute 50% (MODERATE) ← Start here |
| 0.75 | Execute 75% (AGGRESSIVE) |
| 1.00 | Execute 100% same size |

**Recommendations:**
- Week 1: 0.25 (small, safe)
- Week 2: 0.50 (moderate, balanced)
- Week 3+: 0.75 (if profitable)
- Never: > 1.5 (too risky)

### MAX_TRADE_USD

**What it means:** Maximum USD value per individual trade

| Value | Type |
|-------|------|
| $1,000 | Very conservative |
| $5,000 | Moderate (Recommended) |
| $10,000 | Aggressive |

### POLL_INTERVAL

**What it means:** How often bot checks for new trades (in seconds)

| Value | Effect |
|-------|--------|
| 1 | Very responsive (high CPU) |
| 5 | Balanced (Recommended) |
| 10 | Slower (lower CPU) |
| 30 | Very relaxed |

---

## Troubleshooting

### Issue: Dashboard Won't Load

**Error:** `http://localhost:5000` shows error

**Solutions:**
1. Make sure server is running (black window open)
2. Try: `http://localhost:5000` (check spelling)
3. Try different browser
4. Close and reopen browser

### Issue: Bot Won't Start

**Error:** Click "START BOT" but nothing happens

**Check:**
- All fields filled (Target, Address, Key)
- Private key correct format
- You have USDC in wallet
- Check browser console (F12) for errors

### Issue: No Trades Executing

**Reasons:**
- Target trader isn't actively trading
- Wrong target trader address
- No USDC in wallet
- Slippage too high

**Solutions:**
1. Verify target address is correct
2. Check Polymarket - is trader active?
3. Wait for target to place trades
4. Lower slippage tolerance

### Issue: Port 5000 Already in Use

**Solution:**

**Windows:**
```bash
netstat -ano | findstr :5000
taskkill /PID <number> /F
```

**Mac/Linux:**
```bash
lsof -i :5000
kill -9 <PID>
```

---

## Security Best Practices

### Protect Your Private Key

✅ **DO:**
- Keep `.env` file on your computer only
- Back up `.env` in secure location
- Use strong computer password
- Enable Windows Defender/Antivirus

❌ **DON'T:**
- Share `.env` with anyone
- Paste private key online
- Post screenshots with addresses
- Commit `.env` to GitHub
- Use on public WiFi without VPN

### Wallet Security

✅ **DO:**
- Use hardware wallet if possible
- Keep wallet password secure
- Enable 2FA on MetaMask
- Test with small amounts first

❌ **DON'T:**
- Share wallet address carelessly
- Use same password everywhere
- Trade with all your funds
- Trust unverified sources

---

## FAQ

**Q: Is this legal?**
A: Polymarket is legal in most jurisdictions. Copy trading is a normal activity. Check local regulations.

**Q: Can I lose money?**
A: Yes. If the trader you copy loses money, you will too. Always start with small amounts.

**Q: How much does it cost?**
A: Bot is free. You only pay gas fees (~$0.10-$1 per trade) and trading losses.

**Q: Is my private key safe?**
A: Yes. It's stored locally in `.env` file, never transmitted over internet.

**Q: Can I run on Mac/Linux?**
A: Yes. Use `python3` and `run_web_bot.sh` instead of `.bat`

**Q: Can I run multiple bots?**
A: Yes, use different wallets and different bot instances.

**Q: What if bot crashes?**
A: Logs everything. Just restart. No trades are lost.

**Q: Can I access from my phone?**
A: Yes! On same WiFi: `http://192.168.1.100:5000` (replace with your IP)

---

## Quick Reference

### Commands

**Windows:**
```bash
cd C:\Users\YourName\Desktop\polymarket-bot
pip install flask flask-cors polymarket-apis web3 python-dotenv
python web_server.py
Ctrl + C  (to stop)
```

**Mac/Linux:**
```bash
cd ~/polymarket-bot
pip3 install flask flask-cors polymarket-apis web3 python-dotenv
python3 web_server.py
Ctrl + C  (to stop)
```

### URLs

- Dashboard: `http://localhost:5000`
- Polymarket: https://polymarket.com
- Leaderboards: https://polymarket.com/leaderboards
- MetaMask: https://metamask.io
- Python: https://python.org

### Important Files

- Config: `.env`
- Server: `web_server.py`
- Bot: `polymarket_mirror_bot.py`
- Dashboard: `templates/dashboard.html`

---

## Summary

**This bot allows you to:**
1. Monitor any Polymarket trader in real-time
2. Automatically copy their trades
3. Control everything from a beautiful web dashboard
4. Access from any device on your network
5. Start/stop/pause trading with one click

**To get started:**
1. Download all files (use links above)
2. Follow installation guide
3. Configure `.env` file
4. Run `python web_server.py`
5. Open `http://localhost:5000`
6. Click "START BOT"
7. Monitor and adjust as needed

**Remember:**
- Start small (0.25x multiplier)
- Monitor daily (first 2 weeks)
- Only increase if profitable
- Keep your private key safe
- Understand the risks

---

## Download Links Summary

| File | Link |
|------|------|
| run_web_bot.bat | [DOWNLOAD](https://example.com/run_web_bot.bat) |
| web_server.py | [DOWNLOAD](https://example.com/web_server.py) |
| polymarket_mirror_bot.py | [DOWNLOAD](https://example.com/polymarket_mirror_bot.py) |
| dashboard.html | [DOWNLOAD](https://example.com/dashboard.html) |
| helpers.py | [DOWNLOAD](https://example.com/helpers.py) |
| .env.example | [DOWNLOAD](https://example.com/.env.example) |
| **ALL FILES ZIP** | **[DOWNLOAD](https://example.com/all-files.zip)** |

---

**Good luck with your automated trading! 🎉**

Start small, monitor carefully, and scale up only when you're confident.

Happy trading! 🚀
