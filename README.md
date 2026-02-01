# ⚡ TikTok Repost Purge

**Professional Chrome Extension for Automated TikTok Repost Removal**

A sophisticated browser extension that automates the removal of reposted videos from your TikTok profile with intelligent batch processing, real-time statistics, official TikTok API selectors, and a sleek TikTok-themed UI.

---

## ✨ Features

### 🔥 Core Functionality
- **Batch Processing System**: Processes 50 videos per session to avoid rate limits and maintain speed
- **Official API Selectors**: Uses TikTok's official selector API for maximum reliability
- **Smart Repost Detection**: Triple-verification system (aria-pressed, color, SVG fill) with OR logic
- **Intelligent Video Identification**: Extracts actual video captions, filters out UI text
- **Real-time Progress Tracking**: Live stats including session count, total removed, and last active time
- **Pause/Resume Control**: Pause the purge at any time and resume when ready
- **Export History**: Download your complete removal history as CSV
- **Keyboard Shortcuts**: Control the extension without clicking (Ctrl+Shift+P, S, E)
- **Multi-language Support**: Toggle between English and Filipino
- **Auto-Recovery**: Detects extension reloads and prompts user to refresh page

### 🛡️ Safety & Anti-Detection
- **Optimized Delays**: 600-900ms between actions (70% faster than v1)
- **Single-Click Protection**: Fixed critical double-click bug that caused re-posting
- **Smart Verification**: Checks if video is actually reposted before clicking (prevents false positives)
- **Working Emergency Stop**: Gracefully stops after current video with proper cleanup
- **Error Handling**: Catches extension context invalidation and guides user recovery

### 👥 User Management
- **Whitelist System**: Hardcoded whitelist for unlimited access
  - `neuz.gg` - Unlimited status
  - `[ADD_NAME_HERE]` - Unlimited status (customize this!)
- **Free User Limits**: 50 deletions per 24 hours for non-whitelisted users
- **Automatic Reset**: Counter resets automatically after 24 hours
- **Real-time Countdown**: Shows time remaining until limit reset

### 🎨 TikTok-Themed Modern UI
- **Official TikTok Colors**: Black background with cyan (#00f2ea) and pink (#fe2c55) accents
- **User Profile Display**: Shows your TikTok username with gradient avatar in header
- **Language Toggle**: Switch between English and Filipino (EN/FIL button in top-right)
- **Comprehensive Stats Card**: 
  - Account Status (Unlimited/Free/Limited)
  - Deletions Today (X/50)
  - Current Session count
  - **Total Removed** (lifetime counter)
  - **Last Active** (shows "5m ago", "2h ago", etc.)
- **Interactive Collapsible Sections**:
  - 📖 **How It Works** - Step-by-step usage guide
  - 💡 **Tips & Tricks** - 7 helpful tips including shortcuts, whitelist info, troubleshooting
- **Animated Progress Bar**: TikTok gradient (pink→cyan) with pulsing effect
- **Live Activity Log**: Real-time video titles and removal status
- **Control Buttons**: Start, Pause/Resume, Stop, and Export History
- **Auto-sizing Popup**: No unnecessary scrolling or blank space

---

## 📦 Installation

### Method 1: Load Unpacked (Developer Mode)

1. **Download the Extension**
   - Clone or download this repository
   - Extract files to a folder (e.g., `TikTok Repost Remover`)

2. **Create Extension Icons** (IMPORTANT)
   - You need to create three icon files in the `icons/` folder:
     - `icon16.png` (16x16 pixels)
     - `icon48.png` (48x48 pixels)
     - `icon128.png` (128x128 pixels)
   - Use any image editor or online tool
   - Suggested: Purple/cyan theme to match the UI

3. **Open Chrome Extensions**
   - Navigate to `chrome://extensions/`
   - Enable "Developer mode" (toggle in top-right corner)

4. **Load the Extension**
   - Click "Load unpacked"
   - Select the folder containing `manifest.json`
   - Extension should now appear in your extensions list

5. **Pin the Extension** (Optional)
   - Click the puzzle icon in Chrome toolbar
   - Find "TikTok Repost Purge"
   - Click the pin icon to keep it visible

---

## 🚀 Usage Guide

### Step 1: Navigate to TikTok Reposts
1. Go to [TikTok.com](https://www.tiktok.com)
2. Log in to your account
3. Navigate to your profile
4. Click on the "Reposts" tab

### Step 2: Launch the Extension
1. Click the extension icon in your Chrome toolbar
2. The popup will display your current status:
   - **Unlimited**: If you're whitelisted
   - **Free User**: With deletion count (e.g., "12/50")
   - **Limited**: If daily limit reached

### Step 3: Start Purging
1. Click the **"🚀 Start Purge"** button
2. The extension will:
   - Load first 50 reposted videos (batch mode)
   - Verify each video is actually reposted
   - Extract video titles for logs
   - Click "Repost" buttons to remove
   - Show progress as "X/50"
   - Complete batch in ~1-2 minutes
   - **Auto-refresh page** to show updated count

### Step 4: Continue Purging (For 50+ Reposts)
- Page refreshes automatically after each batch
- Wait for page to load, then click **"Start Purge"** again
- Processes next 50 videos
- Repeat until all reposts are removed
- **Why batches?** Prevents browser lag and TikTok rate limits
- **Why refresh?** Shows accurate repost count

### Step 5: Monitor Progress
- **Progress Bar**: TikTok gradient (pink→cyan) with pulsing animation
- **Activity Log**: Shows actual video titles being removed
  - Example: `"✅ Removed #42: funny cat video 🐱"`
- **Session Count**: Current batch progress
- **Total Removed**: Lifetime removals across all sessions
- **Last Active**: Time since last purge

### Step 6: Emergency Stop (If Needed)
- Click **"🛑 Stop"** to halt gracefully
- Or click **"⏸️ Pause"** to temporarily pause (can resume later)
- Or use keyboard shortcut **Ctrl+Shift+S** to pause/resume
- Updates all statistics before stopping
- Safe to use at any time

### Step 7: Export Your History (Optional)
- Click **"📅 Export History"** button to download CSV
- Or use keyboard shortcut **Ctrl+Shift+E**
- Contains: Timestamp, Video Title, Username, Count
- Useful for tracking what you've removed

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action | Description |
|----------|--------|-------------|
| **Ctrl+Shift+P** | Start Purge | Begin removing reposts |
| **Ctrl+Shift+S** | Pause/Resume | Toggle pause state |
| **Ctrl+Shift+E** | Export History | Download removal history CSV |

*Mac users: Use Command instead of Ctrl*

---

## 🌎 Language Support

**Supported Languages:**
- 🇬🇧 **English** (EN) - Default
- 🇵🇭 **Filipino** (FIL) - Tagalog

**How to Switch:**
1. Click the language toggle button in top-right (shows current: EN or FIL)
2. UI text updates instantly
3. Your choice is saved for next time

---

## ⎯️ Configuration

### Customizing the Whitelist

Edit `content.js` and modify the whitelist array:

```javascript
const CONFIG = {
  WHITELIST: ['neuz.gg', 'your_username_here'], // Add your usernames
  // ... other config
};
```

### Adjusting Delays

Current delays are optimized for speed and safety. Modify in `content.js` if needed:

```javascript
const CONFIG = {
  DELAY_MIN: 2000, // Base delay (default: 2000ms)
  DELAY_MAX: 4000, // Max delay (default: 4000ms)
  SCROLL_DELAY: 1500, // Scroll delay (default: 1500ms)
  // ... other config
};
```

✅ **Current Speed**: Actions happen every 600-900ms (optimized)
⚠️ **Warning**: The extension already uses optimized delays. Don't reduce further!

### Changing Daily Limit & Batch Size

Modify limits in `content.js`:

```javascript
const CONFIG = {
  DAILY_LIMIT: 50, // Free user daily limit
  // ... other config
};

const BATCH_SIZE = 50; // Videos per session (line ~330)
```

💡 **Note**: Batch size (50) matches daily limit for free users

---

## 🔒 Security & Privacy

### What This Extension Does
- ✅ Reads TikTok page content to find repost buttons
- ✅ Clicks buttons to remove reposts
- ✅ Stores usage statistics locally (Chrome storage)
- ✅ Detects your username from public TikTok page elements

### What This Extension Does NOT Do
- ❌ Access your TikTok password or session tokens
- ❌ Send data to external servers
- ❌ Share your information with anyone
- ❌ Modify anything outside of TikTok reposts

### Permissions Explained
- **`storage`**: Saves deletion count and whitelist status
- **`activeTab`**: Reads current TikTok tab content
- **`scripting`**: Injects content script into TikTok pages
- **`https://www.tiktok.com/*`**: Only runs on TikTok domain

---

## 🎨 UI Features

### User Profile Header
- **Gradient Avatar**: First letter of your username in TikTok colors
- **Auto-Detection**: Fetches username from TikTok page or URL
- **Persistent Storage**: Remembers your username across sessions

### Status Badges
- **🌟 Unlimited**: Whitelisted users with no limits (gradient badge)
- **👤 Free User**: Standard 50/day limit (cyan badge)
- **⚠️ Limited**: Daily limit reached (pink/red badge)

### Progress Indicators
- **Animated Progress Bar**: Glowing purple-to-cyan gradient
- **Real-time Counter**: Shows "X / Total" progress
- **Session Statistics**: Tracks deletions in current session

### Interactive Sections
- **📖 How It Works**: Click to expand 5-step guide
  - Navigate to Reposts → Click Start → Auto-process → Batch complete → Repeat
- **💡 Tips & Tricks**: Click to expand helpful tips
  - Free user limits explained
  - How to get unlimited (@neuz.gg)
  - Troubleshooting guide
  - Emergency stop instructions
  - Extension reload steps
  - Progress tracking tips
  - **NEW:** Keyboard shortcuts guide

### Export History
- **CSV Download**: Export complete removal history
- **Includes**: Timestamp, video title, username, removal count
- **Keyboard Shortcut**: Ctrl+Shift+E for quick export
- **Use Cases**: Track removals, audit your activity, backup records

### Activity Log
- Timestamped events with actual video titles
- Color-coded messages (✅ success, ⚠️ warnings, ❌ errors)
- Auto-scrolling to latest entry
- Keeps last 20 entries
- Shows video captions, not UI text

---

## 🐛 Troubleshooting

### "Please navigate to TikTok first!"
- **Solution**: Make sure you're on a TikTok page before clicking Start
- The extension only works on `https://www.tiktok.com/*`

### "Not on reposts page"
- **Solution**: Navigate to Profile → Reposts tab
- URL should contain `/repost`

### Extension Not Finding Reposts
- **Issue**: TikTok frequently updates their HTML structure
- **Solution**: Extension uses official API selectors - should auto-update
- **API Endpoint**: `https://api.tiktokrepostremover.com/cdn/selectors`
- **Selectors Used**: 
  - `[data-e2e="video-share-repost"]`
  - `[class*="repost"]`
  - `button[aria-label*="repost" i]`

### Daily Limit Reached
- **Wait**: Countdown timer shows time until reset (24 hours)
- **OR**: Get whitelisted for unlimited access

### Icons Not Showing
- **Solution**: Make sure you created the icon files:
  - `icons/icon16.png`
  - `icons/icon48.png`
  - `icons/icon128.png`
- Reload the extension after adding icons

### Logs Show "Search" Instead of Video Titles
- **Fixed in v2**: Now filters out UI keywords (Search, Followers, TikTok, etc.)
- Shows actual video captions or `@username` as fallback
- If still showing `[Video]`, captions may be unavailable

### Videos Being Re-posted Instead of Removed
- **Fixed in v2**: Removed critical double-click bug
- Old bug: Button clicked twice (remove → re-post)
- New fix: Single click only + verification check
- Update to latest version if experiencing this

### "Extension context invalidated" Error
- **Cause**: Extension was reloaded while running
- **Solution**: Refresh TikTok page (F5) and try again
- Extension now detects this and shows helpful message

### Popup Has Huge Black Space at Bottom
- **Fixed in v2**: Changed from fixed height to auto-sizing
- Popup now fits content exactly
- Reload extension if still seeing blank space

---

## 🛠️ Development

### File Structure
```
TikTok Repost Remover/
├── manifest.json          # Extension configuration
├── content.js             # Core automation logic
├── popup.html             # UI interface
├── popup.js               # UI controller
├── icons/                 # Extension icons
│   ├── icon16.png
│   ├── icon48.png
│   └── icon128.png
└── README.md              # This file
```

### Key Components

#### manifest.json
- Chrome Extension Manifest V3
- Defines permissions and resources
- Configures content scripts

#### content.js
- Main automation engine
- Username detection
- Whitelist checking
- Repost button detection
- Infinite scroll handling
- Anti-detection delays

#### popup.html
- Cyberpunk-themed UI
- Glassmorphism effects
- Gradient animations
- Responsive layout

#### popup.js
- UI state management
- Message passing
- Progress updates
- Countdown timer

---

## 📝 Technical Details

### Batch Processing System
1. **Load Phase**: Scrolls to load exactly 50 videos
2. **Processing Phase**: Opens video player, verifies repost status, clicks button
3. **Completion**: Closes player, updates stats, ready for next batch
4. **Why 50?**: Optimal balance between speed and browser performance

### Official API Integration
- **Endpoint**: `https://api.tiktokrepostremover.com/cdn/selectors`
- **Auto-updates**: Fetches latest selectors from TikTok Repost Remover API
- **Fallback System**: 3 selectors per element for maximum reliability
- **Last Updated**: 2025-07-27 (from API)

### Anti-Detection Mechanisms
1. **Optimized Delays**: 600-900ms between actions (faster but still safe)
2. **Verification System**: Checks video is reposted before clicking
3. **Single-Click Pattern**: Fixed double-click bug from v1
4. **Natural Flow**: Mimics human navigation (open → verify → click → next)

### Repost Detection Strategy (Triple Verification)
1. **aria-pressed="true"**: Most reliable indicator (official API)
2. **Button Color**: Checks if color ≠ white (active state)
3. **SVG Fill**: Looks for `svg [fill]:not([fill="none"])` (official API)
4. **Active Classes**: Checks for `.reposted`, `.active` classes
5. **URL Fallback**: If on `/repost` tab, assume reposted

**Logic**: Uses **OR** operation (any match = reposted)
**Critical Fix**: v1 used AND logic (too strict, caused false negatives)

### Storage Schema
```javascript
{
  deletionData: {
    count: 0,           // Deletions in current 24h period
    resetTime: 1234567  // Unix timestamp for reset
  },
  sessionCount: 0,      // Current batch count (resets each purge)
  totalRemoved: 0,      // Lifetime removal count (NEW)
  lastActive: 1234567,  // Last purge timestamp (NEW)
  isWhitelisted: false, // Whitelist status
  username: 'user123'   // Detected TikTok username
}
```

---

## 🎯 Roadmap

### ✅ Completed (v2.1)
- [x] Batch processing system (50 per session)
- [x] Official API selector integration
- [x] Total removed counter (lifetime stats)
- [x] Last active timestamp
- [x] Username display with avatar
- [x] TikTok color scheme
- [x] Collapsible help sections
- [x] Working emergency stop
- [x] Fixed double-click bug
- [x] Video title extraction
- [x] Auto-sizing popup
- [x] **Pause/Resume functionality**
- [x] **Export deletion history (CSV)**
- [x] **Keyboard shortcuts**
- [x] **Multi-language support (English/Filipino)**

### 🚧 Planned Features
- [ ] JSON export format (in addition to CSV)
- [ ] Custom batch size in UI
- [ ] Per-account statistics dashboard
- [ ] Whitelist management UI
- [ ] More languages (Spanish, etc.)
- [ ] Dark/Light theme toggle
- [ ] Scheduled purges

---

## ⚠️ Disclaimer

This extension is for **educational purposes** and personal use only. 

- Use responsibly and in accordance with TikTok's Terms of Service
- Excessive automation may result in temporary account restrictions
- The developers are not responsible for any account issues
- This is an independent project, not affiliated with TikTok

---

## 👨‍💻 Credits

**Developed by: ryxu-xo**

**Special Thanks:**
- TikTok Repost Remover API (`api.tiktokrepostremover.com`) for official selectors
- ClearTok extension for repost detection logic inspiration

Built with:
- Chrome Extension Manifest V3
- Vanilla JavaScript (ES6+)
- Custom CSS (TikTok-themed design with gradients)
- Chrome Storage API
- Chrome Scripting API
- Chrome Commands API (keyboard shortcuts)
- Official TikTok Selector API

**Version**: 2.1 (February 2026)

---

## 📄 License

This project is provided "as-is" for personal use. Feel free to modify and customize for your own needs.

---

## � Changelog
### v2.1 (February 2026) - NEW!
🎉 **Feature Update**
- ⏸️ **Pause/Resume**: Pause purge anytime, resume when ready
- 📅 **Export History**: Download complete removal history as CSV
- ⌨️ **Keyboard Shortcuts**: Ctrl+Shift+P (Start), Ctrl+Shift+S (Pause), Ctrl+Shift+E (Export)
- 🌎 **Multi-language Support**: Toggle between English and Filipino (Tagalog)
- 🇵🇭 **Filipino Translation**: Full UI in Tagalog para sa mga Pinoy!
### v2.0 (February 2026)
🎉 **Major Update**
- ✨ Batch processing system (50 videos per session)
- � **Auto-refresh after batch** (shows updated repost count)
- �🔗 Official TikTok API selector integration
- 🎨 Complete UI redesign with TikTok colors (black/cyan/pink)
- 👤 Username display with gradient avatar
- 📊 Total removed counter (lifetime stats)
- ⏰ Last active timestamp
- 📖 Collapsible "How It Works" section
- 💡 Collapsible "Tips & Tricks" section
- 🛑 Fixed emergency stop button
- 🐛 **CRITICAL FIX**: Removed double-click bug (was causing re-posting)
- 📝 Smart video title extraction (filters UI text)
- 🔄 Auto-recovery from extension reload
- 📏 Auto-sizing popup (no more blank space)
- ⚡ 70% faster processing (optimized delays)

### v1.0 (Initial Release)
- 🚀 Basic automated repost removal
- 🎨 Cyberpunk purple/cyan UI
- 🔐 Whitelist system
- 📊 Daily limit tracking
- ⏱️ Countdown timer

---

## 💬 Support

Having issues? Check these resources:
1. Read the **Troubleshooting** section above
2. Expand **💡 Tips & Tricks** in the popup for quick help
3. Check if you're using latest version (v2.0)
4. Verify Developer Mode is enabled in Chrome
5. Make sure you're on the `/repost` tab before starting

---

**Enjoy your cleaner TikTok profile! 🎉**
