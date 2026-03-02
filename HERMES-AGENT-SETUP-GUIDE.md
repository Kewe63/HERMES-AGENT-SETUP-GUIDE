# Hermes Agent - Complete Setup Guide (macOS & Windows)

> **Comprehensive guide to installing and running [@NousResearch](https://github.com/NousResearch) Hermes Agent from scratch - 70M $ funded AI project**

This guide covers everything you need to install Hermes Agent on macOS and Windows (WSL/Ubuntu) with troubleshooting, FAQs, and advanced tips.

---

## 📋 Table of Contents

1. [What is Hermes Agent?](#-what-is-hermes-agent)
2. [System Requirements](#-system-requirements)
3. [Server Required?](#-server-required)
4. [WSL Setup (Windows)](#-wsl-setup-windows)
5. [Install Required Tools](#-install-required-tools)
6. [Hermes Agent Installation](#-hermes-agent-installation)
7. [Login & Subscription](#-login--subscription)
8. [Select a Model](#-select-a-model)
9. [Start Hermes](#-start-hermes)
10. [Verify Installation](#-verify-installation)
11. [Configuration Options](#-configuration-options)
12. [Update Hermes](#-update-hermes)
13. [Security & Permissions](#-security--permissions)
14. [Troubleshooting](#-troubleshooting)
15. [Pricing Details](#-pricing-details)
16. [Performance Tips](#-performance-tips)
17. [Alternative Installation Methods](#-alternative-installation-methods)
18. [FAQ](#-faq)
19. [Support & Community](#-support--community)

---

## 🤖 What is Hermes Agent?

Hermes Agent is an AI agent that runs on your **terminal** and can **use tools**. Unlike a classic chatbot that only generates text, Hermes can:

- ✅ Execute commands
- ✅ Read and write files
- ✅ Break tasks into steps and execute them
- ✅ Make work permanent (files, changes, automations)

**In short:** Think of Hermes not just as an AI you talk to, but as a **helper agent that does work on your computer**.

### Example Use Cases

| Use Case | Description |
|----------|-------------|
| 📁 Folder Analysis | Analyze folders and explain what they contain |
| 📝 File Operations | Create, edit files and write content |
| 📋 Planning | Create to-do lists, weekly plans, work schedules |
| 🔍 Research | Research topics and generate summaries |
| 💻 Code Review | Review code files and make explanations or edits |
| 🤖 Automation | Break repetitive tasks into automated workflows |

---

## 💻 System Requirements

### Minimum Requirements

| Component | Requirement |
|-----------|-------------|
| **RAM** | 4 GB (8 GB recommended) |
| **CPU** | Dual-core processor (2015 or newer) |
| **Disk Space** | 500 MB free space |
| **Internet** | Required for API connectivity |

### Supported Operating Systems

| OS | Version |
|----|---------|
| Windows | 10/11 (with WSL2) |
| macOS | 11.0 (Big Sur) or newer |
| Linux | Ubuntu 20.04+, Debian 10+, Fedora 33+ |

### Required Software

| Software | Version | Notes |
|----------|---------|-------|
| Python | 3.8+ | Usually bundled |
| Git | Any recent version | For installation |
| curl | Any recent version | For installation |
| WSL2 | Latest | Windows only |

---

## 1️⃣ Server Required?

**No, not required.**

You can install directly on:

| Platform | Environment |
|----------|-------------|
| macOS | Terminal |
| Windows | WSL (Ubuntu) |
| Linux | Native terminal |

No need to rent extra servers or incur additional costs.

---

## 2️⃣ WSL Setup (Windows)

Windows users need to install WSL first:

### Step-by-Step:

1. Open PowerShell as Administrator
2. Run:
   ```powershell
   wsl --install
   ```
3. Restart your computer
4. Ubuntu will launch automatically on restart
5. Create your username and password

### Alternative: Manual WSL Installation

🔗 [Microsoft WSL Installation Guide](https://learn.microsoft.com/en-us/windows/wsl/install)

### Verify WSL Installation:

```bash
wsl --list --verbose
```

---

## 3️⃣ Install Required Tools

### Ubuntu/WSL:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl
```

### macOS:

```bash
xcode-select --install
```

### Verify Installations:

```bash
git --version
curl --version
```

---

## 4️⃣ Hermes Agent Installation

### macOS + WSL (Same Command):

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
```

After installation completes, a menu will appear. Use arrow keys to select **"Exit"** and quit.

### Installation Verification:

```bash
which hermes
hermes --version
```

---

## 5️⃣ Login & Subscription

### Load Shell Configuration:

**Linux/WSL:**
```bash
source ~/.bashrc
hermes login
```

**macOS:**
```bash
source ~/.zshrc
hermes login
```

### Subscription Steps:

1. Copy the **"Open"** link shown in terminal
2. Paste it in your browser
3. Click on **Billing** tab
4. Select the **$10 subscription** plan
5. Enter promo code: **`HERMESAGENT`**
6. Click **Apply**
7. Complete the checkout (will be $0 with promo)
8. Return to terminal link and click **Approve**

> ⚠️ **Promo codes are limited - act fast!**

### Verify Login Status:

```bash
hermes auth status
```

---

## 6️⃣ Select a Model

After completing login, return to terminal. Use arrow keys to select any model and press Enter.

### Available Models (may vary):

| Model | Best For | Speed |
|-------|----------|-------|
| Hermes 3 Llama | General tasks | Fast |
| Hermes 3 Mistral | Complex reasoning | Medium |
| Claude Haiku | Quick responses | Very Fast |

---

## 7️⃣ Start Hermes

### macOS + WSL (Same Command):

```bash
hermes
```

If successful, a chat interface will open.

---

## 8️⃣ Verify Installation - Test It!

Test Hermes with this simple command:

```
Create a short to-do list in Turkish and save it as `todo.txt` on the desktop.
```

This confirms:

- ✅ Hermes is correctly installed and running
- ✅ It understands commands and generates text
- ✅ It can create files

### Verify Created File:

Open a new terminal session and run:

```bash
ls -l ~/Desktop/todo.txt
cat ~/Desktop/todo.txt
```

---

## 9️⃣ Configuration Options

### View Current Configuration:

```bash
hermes config --show
```

### Common Configuration Options:

| Setting | Command | Description |
|---------|---------|-------------|
| Default Model | `hermes config set model <name>` | Change default model |
| Working Directory | `hermes config set workdir <path>` | Set default working folder |
| API Timeout | `hermes config set timeout <seconds>` | Set request timeout |
| Verbose Mode | `hermes config set verbose true` | Enable detailed logging |

### Configuration File Location:

- **Linux/WSL:** `~/.config/hermes/config.yaml`
- **macOS:** `~/.config/hermes/config.yaml`

### Proxy Settings (if needed):

```bash
export http_proxy="http://proxy.example.com:8080"
export https_proxy="http://proxy.example.com:8080"
hermes
```

---

## 🔟 Update Hermes

### Check for Updates:

```bash
hermes update --check
```

### Update to Latest Version:

```bash
hermes update
```

### Reinstall (if needed):

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash -s -- --force
```

### Check Current Version:

```bash
hermes --version
```

---

## 🔒 Security & Permissions

### File Permissions:

Ensure Hermes has necessary permissions:

```bash
chmod 755 ~/.hermes
chmod 600 ~/.hermes/config.yaml
```

### Firewall/Antivirus:

Add exceptions for:

- `hermes` executable
- Python interpreter
- Outbound connections to `api.nousresearch.com`

### API Key Security:

- Never share your API keys
- Keys are stored in `~/.hermes/credentials`
- File permissions should be `600` (owner read/write only)

```bash
ls -la ~/.hermes/credentials
```

### Recommended Security Practices:

| Practice | Command/Action |
|----------|----------------|
| Check file permissions | `ls -la ~/.hermes/` |
| Secure credentials | `chmod 600 ~/.hermes/credentials` |
| Review logs | `cat ~/.hermes/logs/agent.log` |
| Update regularly | `hermes update` |

---

## 🐛 Troubleshooting

### Common Errors and Solutions

#### ❌ "hermes: command not found"

**Cause:** PATH not updated or installation incomplete

**Solution:**
```bash
source ~/.bashrc    # Linux/WSL
source ~/.zshrc     # macOS
# OR
export PATH="$HOME/.hermes/bin:$PATH"
```

#### ❌ Promo code not working

**Possible causes:**
- Code expired
- Code already used
- Code limit reached

**Solution:**
- Try alternative codes from Discord
- Contact support on Discord
- Check Twitter for new codes

#### ❌ Login link not opening

**Solution:**
1. Manually copy the full URL
2. Try incognito/private browser mode
3. Clear browser cache
4. Try a different browser

#### ❌ Model not loading

**Solution:**
```bash
hermes config clear-cache
hermes restart
```

#### ❌ WSL file system access issues

**Solution:**
```bash
# In WSL terminal
sudo mount -t drvfs C: /mnt/c
# Or restart WSL
wsl --shutdown
```

#### ❌ "Permission denied" errors

**Solution:**
```bash
chmod -R 755 ~/.hermes
chmod 600 ~/.hermes/credentials
```

#### ❌ Slow response times

**Solution:**
- Check internet connection
- Try a different model (smaller = faster)
- Enable verbose mode to see what's happening:
```bash
hermes config set verbose true
```

#### ❌ Installation fails mid-way

**Solution:**
```bash
# Clean previous installation
rm -rf ~/.hermes
# Reinstall
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
```

### Getting Logs for Debugging:

```bash
# View recent logs
hermes logs --tail 100

# Export logs for support
hermes logs --export ~/hermes-logs.txt
```

---

## 💰 Pricing Details

### Current Plans (may change):

| Plan | Price | Tokens | Features |
|------|-------|--------|----------|
| Starter | $10/month | ~500K | Basic agent features |
| Pro | $30/month | ~2M | Priority access, faster responses |
| Enterprise | Custom | Unlimited | Dedicated support, SLA |

### With HERMESAGENT Promo Code:

- Get $10 worth of credits **FREE**
- Valid for new users only
- Limited time offer
- One redemption per account

### Token Usage Estimates:

| Task | Approximate Tokens |
|------|-------------------|
| Simple question | 100-500 |
| File creation | 500-2000 |
| Code review | 1000-5000 |
| Research summary | 2000-10000 |

### Monitor Usage:

```bash
hermes usage --show
hermes usage --reset
```

---

## ⚡ Performance Tips

### Faster Responses:

1. **Choose smaller models** for simple tasks
2. **Clear cache** regularly:
   ```bash
   hermes cache clear
   ```
3. **Use specific prompts** - be clear and concise

### Token Savings:

1. **Be specific** in your requests
2. **Break large tasks** into smaller steps
3. **Use context efficiently** - don't paste unnecessary content

### Cache Optimization:

```bash
# Enable caching
hermes config set cache true

# Set cache size limit
hermes config set cache_size 1024
```

### Batch Operations:

Instead of multiple commands, combine when possible:

```
# Instead of:
# "Create file A"
# "Create file B"
# "Create file C"

# Use:
"Create three files: A, B, and C in the project folder with content..."
```

---

## 🔄 Alternative Installation Methods

### Docker Installation:

```bash
docker pull nousresearch/hermes-agent:latest
docker run -it nousresearch/hermes-agent
```

### Homebrew (macOS):

```bash
brew tap nousresearch/hermes
brew install hermes-agent
```

### From Source:

```bash
git clone https://github.com/NousResearch/hermes-agent.git
cd hermes-agent
pip install -e .
hermes login
```

### Verify Installation Method:

```bash
hermes --info
```

---

## ❓ FAQ

### General Questions

**Q: Where is my data stored?**

A: Your conversations are stored locally in `~/.hermes/conversations/`. API calls are processed through Nous Research servers.

**Q: Does it work offline?**

A: No, Hermes requires internet connection for API calls to the AI models.

**Q: Is there mobile support?**

A: Not directly, but you can access via SSH from mobile terminal apps.

**Q: Can I use my own API keys?**

A: Currently Hermes uses Nous Research's managed API. Custom API key support may be added in the future.

**Q: Is it open source?**

A: The client is open source. The AI models and backend are proprietary.

**Q: Can I run it on a Raspberry Pi?**

A: Yes, but performance may be limited. 4GB RAM model recommended.

**Q: Does it support multiple languages?**

A: Yes, Hermes supports many languages including Turkish, Spanish, French, German, etc.

**Q: How do I backup my data?**

A: Backup the `~/.hermes/` folder:
```bash
tar -czf hermes-backup.tar.gz ~/.hermes/
```

**Q: Can I uninstall Hermes?**

A: Yes:
```bash
rm -rf ~/.hermes
# Remove from PATH if needed
```

---

## 📞 Support & Community

### Official Channels:

| Platform | Link |
|----------|------|
| Discord | https://discord.gg/nousresearch |
| GitHub | https://github.com/NousResearch/hermes-agent |
| Twitter/X | https://twitter.com/NousResearch |
| Website | https://nousresearch.com |

### Getting Help:

1. **Check this guide** - Most issues are covered here
2. **Search GitHub Issues** - Someone may have had the same problem
3. **Ask on Discord** - Active community support
4. **Open GitHub Issue** - For bugs and feature requests

### Contributing:

- Report bugs on GitHub
- Suggest features on Discord
- Contribute to documentation
- Share your workflows and automations

---

## 📝 Version History

| Version | Date | Notes |
|---------|------|-------|
| This Guide | March 2026 | Initial release |

