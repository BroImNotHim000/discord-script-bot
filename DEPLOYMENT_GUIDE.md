# 🚀 Discord Bot 24/7 Hosting Guide

Your Discord bot is now ready for 24/7 hosting! Here are several options:

## 🌟 **Option 1: Railway (Recommended - Free)**

### Steps:
1. **Create account**: Go to [railway.app](https://railway.app) and sign up
2. **Create new project**: Click "New Project" → "Deploy from GitHub repo"
3. **Connect GitHub**: 
   - Upload your files to a GitHub repository
   - Or use Railway's GitHub integration
4. **Set environment variables**:
   - `DISCORD_TOKEN` = Your bot token
   - `GUILD_ID` = Your Discord server ID  
   - `WHITELISTED_ROLE_ID` = Your admin role ID
5. **Deploy**: Railway will automatically deploy your bot!

**Free Tier**: $5 credit monthly (usually enough for small bots)

---

## 🔥 **Option 2: Render (Free)**

### Steps:
1. **Create account**: Go to [render.com](https://render.com)
2. **New Web Service**: Connect your GitHub repo
3. **Build Command**: `pip install -r requirements.txt`
4. **Start Command**: `python e.txt`
5. **Set environment variables** in Render dashboard
6. **Deploy**: Free tier available!

**Free Tier**: 750 hours/month (enough for 24/7)

---

## ⚡ **Option 3: Heroku (Paid)**

### Steps:
1. **Install Heroku CLI**: Download from heroku.com
2. **Login**: `heroku login`
3. **Create app**: `heroku create your-bot-name`
4. **Set environment variables**:
   ```bash
   heroku config:set DISCORD_TOKEN=your_token_here
   heroku config:set GUILD_ID=your_guild_id
   heroku config:set WHITELISTED_ROLE_ID=your_role_id
   ```
5. **Deploy**: `git push heroku main`

**Cost**: ~$7/month for basic dyno

---

## 🛠️ **Option 4: VPS (Advanced)**

### Popular VPS Providers:
- **DigitalOcean**: $5/month droplet
- **Linode**: $5/month nanode
- **Vultr**: $2.50/month instance
- **AWS/Google Cloud**: Free tier available

### Setup on VPS:
```bash
# Install Python and dependencies
sudo apt update
sudo apt install python3 python3-pip git

# Clone your bot
git clone <your-repo>
cd <your-bot-folder>

# Install dependencies
pip3 install -r requirements.txt

# Set up environment variables
nano .env
# Add your tokens here

# Run with screen (keeps running after disconnect)
screen -S discordbot
python3 e.txt
# Press Ctrl+A then D to detach
```

---

## 🏠 **Option 5: Raspberry Pi (Home Server)**

### Requirements:
- Raspberry Pi 3B+ or newer
- Stable internet connection
- MicroSD card (16GB+)

### Setup:
1. **Install Raspberry Pi OS**
2. **Install Python and dependencies**:
   ```bash
   sudo apt update
   sudo apt install python3 python3-pip git
   pip3 install -r requirements.txt
   ```
3. **Set up auto-start**:
   ```bash
   # Create systemd service
   sudo nano /etc/systemd/system/discordbot.service
   ```
   
   Add this content:
   ```ini
   [Unit]
   Description=Discord Script Bot
   After=network.target
   
   [Service]
   Type=simple
   User=pi
   WorkingDirectory=/home/pi/your-bot-folder
   ExecStart=/usr/bin/python3 e.txt
   Restart=always
   RestartSec=10
   
   [Install]
   WantedBy=multi-user.target
   ```
   
   Enable service:
   ```bash
   sudo systemctl enable discordbot.service
   sudo systemctl start discordbot.service
   ```

---

## 📋 **Before Deploying:**

### 1. **Get Required IDs:**

**Bot Token:**
1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Create new application → Bot → Copy token

**Guild ID:**
1. Enable Developer Mode in Discord settings
2. Right-click your server → Copy ID

**Role ID:**
1. Right-click the admin role → Copy ID

### 2. **Update .env file:**
```env
DISCORD_TOKEN=your_actual_bot_token_here
GUILD_ID=your_server_id_here
WHITELISTED_ROLE_ID=your_admin_role_id_here
```

### 3. **Test Locally First:**
```bash
# Install dependencies
pip install -r requirements.txt

# Run bot
python e.txt
```

---

## 🔒 **Security Tips:**

1. **Never commit your .env file** to GitHub
2. **Use environment variables** for all sensitive data
3. **Enable 2FA** on hosting accounts
4. **Regular backups** of user data files
5. **Monitor bot usage** and logs

---

## 🆘 **Troubleshooting:**

### Common Issues:
- **Bot not responding**: Check if token is correct
- **Commands not showing**: Make sure GUILD_ID is correct
- **Permission errors**: Verify WHITELISTED_ROLE_ID
- **Host sleeping**: Use web server endpoint to keep alive

### Logs to Check:
- Bot startup messages
- Discord API errors
- Permission denied messages
- File read/write errors

---

## 💡 **Recommendations:**

**For Beginners**: Railway or Render (free, easy setup)
**For Advanced Users**: VPS (full control, cheaper long-term)
**For Home Setup**: Raspberry Pi (one-time cost, full control)

Your bot will now run 24/7 and automatically restart if it crashes! 🎉