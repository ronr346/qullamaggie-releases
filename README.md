# QullamaggiBot — Downloads

## Latest Version: v2.0

| Platform | Download |
|----------|----------|
| 🪟 Windows | [QullamaggiBot-Windows.exe](https://github.com/ronr346/qullamaggie-releases/releases/latest/download/QullamaggiBot-Windows.exe) |
| 🍎 Mac | [QullamaggiBot-Mac](https://github.com/ronr346/qullamaggie-releases/releases/latest/download/QullamaggiBot-Mac) |

---

## Installation

### 🪟 Windows

1. Download `QullamaggiBot-Windows.exe`
2. Download `config.json` and place it in the same folder
3. Edit `config.json` — replace `YOUR_API_KEY_HERE` with your API key
4. Open IB TWS or IB Gateway (Paper Trading, Port 7497)
5. Double-click `QullamaggiBot-Windows.exe`
   - If Windows blocks it: click **"More info"** → **"Run anyway"**

### 🍎 Mac

1. Download `QullamaggiBot-Mac`
2. Download `config.json` and place it in the same folder
3. Edit `config.json` — replace `YOUR_API_KEY_HERE` with your API key
4. Open Terminal in that folder and run:
   ```bash
   chmod +x QullamaggiBot-Mac
   xattr -d com.apple.quarantine QullamaggiBot-Mac
   ./QullamaggiBot-Mac
   ```

---

## config.json

```json
{
  "api_key": "YOUR_API_KEY_HERE",
  "server_url": "https://agentic-trading-bot-production.up.railway.app",
  "ib_host": "127.0.0.1",
  "ib_port": 7497,
  "paper_trading": true
}
```

> 🔑 Your API key is provided by your account manager.
> Do not share it with anyone.
