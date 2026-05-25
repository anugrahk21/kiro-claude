# 👻 Use Claude Code with Amazon Kiro AI (Claude Opus/Sonnet/Haiku for Free)

This repository is a pre-configured and patched fork of the original [jwadow/kiro-gateway](https://github.com/jwadow/kiro-gateway) project. It contains the configured setup to route **Anthropic's Claude Code** through the **Amazon Kiro AI Gateway**. This allows you to use Kiro AI's premium models (like **Claude 3.7/4.7 Opus**, **Sonnet**, and **Haiku**) directly inside Claude Code completely free during your trial period—without needing a paid Anthropic API key.

> [!WARNING]
> **Security Notice for GitHub Users:** Do NOT commit your `.env` file or your `kiro-auth-token.json` to any public repository. Your `.gitignore` is already set up to ignore `.env`, but be careful not to accidentally commit your authentication tokens.

---

## 🚀 How it Works

```mermaid
graph LR
    A[Claude Code CLI] -->|Local Request| B[Kiro Gateway Server]
    B -->|Uses Kiro Token| C[Amazon Kiro API]
    C -->|Returns Stream| B
    B -->|Proxy Response| A
```

- **Claude Code** is configured to point its base URL (`ANTHROPIC_BASE_URL`) to a local Python server.
- The **Kiro Gateway Server** acts as a local proxy. It intercepts requests, authenticates them using your active Kiro Desktop IDE session token, translates the requests to Kiro API format, and streams the responses back to Claude Code.

---

## 📋 Prerequisites

Before setting up, ensure you have installed:
1. **Python 3.8+** (with `pip`)
2. **Node.js** (with `npm`)
3. **Kiro AI IDE**: Download from [kiro.dev](https://kiro.dev/), install it, sign in, and activate your Pro trial.

---

## 🛠️ Step-by-Step Installation & Setup

### Step 1: Clone this Repository
Clone this repository to your local machine:
```bash
git clone https://github.com/YOUR_USERNAME/kiro-claude.git C:\KIRO_CLAUDE
cd C:\KIRO_CLAUDE
```

### Step 2: Install Python Dependencies
Install the required packages for the proxy gateway server:
```bash
pip install -r requirements.txt
```

### Step 3: Configure the Environment (`.env`)
Create a `.env` file in the root folder of the repository. You can copy the template:
```bash
cp .env.example .env
```
Open `.env` and set the following configurations:
1. **Set your Proxy API Key**:
   ```env
   PROXY_API_KEY="kiro"
   ```
2. **Point to your Kiro Authentication Token**:
   Uncomment the Kiro credentials file line:
   ```env
   # On Windows
   KIRO_CREDS_FILE="~/.aws/sso/cache/kiro-auth-token.json"
   
   # On macOS/Linux
   # KIRO_CREDS_FILE="~/.aws/sso/cache/kiro-auth-token.json"
   ```
   *(The gateway automatically reads the active token generated when you sign in to the Kiro Desktop IDE).*

### Step 4: Install Claude Code Globally
Install the official Claude Code CLI tool globally using npm:
```bash
npm install -g @anthropic-ai/claude-code
```

### Step 5: Configure Claude Code Settings
You must configure Claude Code to communicate with your local gateway instead of Anthropic's public servers.

1. Navigate to your home directory's `.claude` config folder:
   - **Windows**: `C:\Users\<Your-Username>\.claude\`
   - **macOS/Linux**: `~/.claude/`
2. Create or edit `settings.json` and paste the following configuration:
   ```json
   {
     "env": {
       "ANTHROPIC_BASE_URL": "http://localhost:8000",
       "ANTHROPIC_API_KEY": "kiro"
     }
   }
   ```

---

## 🏃 How to Run the Setup

To start using the setup, you must run the local proxy gateway server in the background:

### 1. Launch the Kiro Proxy Server
Open a terminal, navigate to your cloned gateway folder, and run:

**On Windows (PowerShell):**
```powershell
$env:PYTHONIOENCODING="utf-8"
python main.py
```

**On macOS/Linux:**
```bash
export PYTHONIOENCODING="utf-8"
python main.py
```
> [!IMPORTANT]
> **Keep this terminal window open** (or minimized) while you are using Claude Code.

### 2. Start Claude Code
Open **another terminal window** in any project directory you want to work on and run:
```bash
claude
```
Once inside Claude Code:
1. Type `/model` to select your preferred model.
2. Select `Claude Opus 4.7` (or similar) to use the premium reasoning model.

---

## 💡 Troubleshooting & Tips

### ⚠️ HTTP 429 (Too Many Requests) / Rate Limiting
If you see `Received 429` in the proxy server log, your account has been temporarily rate-limited by Amazon's backend.
- **Why?** Rapid-fire tool execution or multiple concurrent requests trigger security limits on Kiro trial accounts.
- **Solution**: 
  1. Press `Ctrl + C` in the Claude Code terminal to stop requests.
  2. Wait **10 minutes** for the cooldown to reset on Amazon's servers.
  3. Run `claude -c` (continue last session) to resume your chat without losing history.

### 🔄 Resuming Chats
To resume your last active session, run:
```bash
claude -c
```
To view all saved conversations and pick one to resume:
```bash
claude --resume
```

### 🔠 Windows Unicode Console Crashes
If the Python script fails to print emojis and exits with a `UnicodeEncodeError`, ensure you start the server with the `PYTHONIOENCODING=utf-8` environment variable enabled (as shown in the launch instructions).

---

## 🛠️ Alternative: The Long Way (Setting up from the Original Repo)

If you prefer to configure this setup manually using the original, un-configured repository instead of cloning this pre-configured one, follow these steps:

1. **Clone the Original Repository:**
   ```bash
   git clone https://github.com/jwadow/kiro-gateway.git
   cd kiro-gateway
   ```

2. **Install Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Resolve the Windows Unicode Crash (For Windows users):**
   Open `main.py`, navigate to line `715` (within the `print_startup_banner` function), and locate the print statement displaying a ghost emoji `👻`. If you run this on Windows Command Prompt or PowerShell, it may throw a `UnicodeEncodeError` and crash. Remove the emoji or replace it with plain text, like this:
   ```python
   # Original: print(f"  {WHITE}{BOLD}👻 [Kiro Gateway] v{APP_VERSION}{RESET}")
   # Patched:
   print(f"  {WHITE}{BOLD}[Kiro Gateway] v{APP_VERSION}{RESET}")
   ```

4. **Create a `.env` file:**
   Create a `.env` file in the root folder with:
   ```env
   PROXY_API_KEY="kiro"
   KIRO_CREDS_FILE="~/.aws/sso/cache/kiro-auth-token.json"
   ```

5. **Install Claude Code:**
   ```bash
   npm install -g @anthropic-ai/claude-code
   ```

6. **Configure Claude Code Settings:**
   Create or edit your global settings file (`~/.claude/settings.json` on macOS/Linux or `%USERPROFILE%\.claude\settings.json` on Windows) and paste:
   ```json
   {
     "env": {
       "ANTHROPIC_BASE_URL": "http://localhost:8000",
       "ANTHROPIC_API_KEY": "kiro"
     }
   }
   ```

7. **(Optional) Install the `frontend-design` Skill:**
   If you want the custom design capabilities included in this repository:
   - Create a directory at `~/.claude/skills/frontend-design/` (or `%USERPROFILE%\.claude\skills\frontend-design/`).
   - Create `SKILL.md` inside it and copy/paste the content from [frontend-design skill specs](https://github.com/anthropics/skills/tree/main/frontend-design).

---

## 🙏 Acknowledgements

This setup utilizes the [kiro-gateway](https://github.com/jwadow/kiro-gateway) created by **@jwadow**. Full credit to the original author for creating the proxy that makes this integration possible.
