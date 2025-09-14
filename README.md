# Discord Bot for Replit
# This bot manages authentication keys with Discord integration

## Setup Instructions:

1. **Create Replit App:**
   - Go to replit.com
   - Click "Create App"
   - Choose "Python" template
   - Name it "discord-bot"

2. **Upload Files:**
   - Upload main.py (your bot code)
   - Upload requirements.txt (dependencies)

3. **Set Environment Variables:**
   - Go to Secrets tab in Replit
   - Add: BOT_TOKEN = your_discord_bot_token

4. **Install Dependencies:**
   - Run: pip install -r requirements.txt

5. **Run Bot:**
   - Click "Run" button
   - Bot should connect to Discord

## Keep-Alive Setup:

**Option 1: UptimeRobot (Recommended)**
- Go to uptimerobot.com
- Create free account
- Add monitor: HTTP(s) -> Your Repl URL
- Set interval to 5 minutes

**Option 2: Built-in Keep-Alive**
- Bot includes Flask server for keep-alive
- Runs on port 8080
- Automatically starts with bot

## Bot Commands:

- `!genkey @user <duration>` - Generate key for user
- `!mykeys` - View your keys
- `!customerreset <key>` - Reset HWID (once per day)
- `!setupcustomer` - Setup customer channel
- `!listkeys` - Update keys list
- `!deletekey <key>` - Delete a key
- `!customerpanel` - Create customer interface

## Features:

- Key generation with expiration
- HWID reset with 24h cooldown
- Customer support interface
- Discord button interactions
- Automatic channel creation
- Key validation and management

## Notes:

- Bot sleeps after 1 hour without activity (free tier)
- Use UptimeRobot to keep it awake
- Free tier has CPU/memory limits
- Bot may restart randomly
