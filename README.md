🎮 Warzone Settings Manager
Never lose your Call of Duty settings again! A powerful desktop tool for backing up, restoring, and sharing your Warzone settings across all game versions.
🌟 Features
⚡ Core Functionality

One-Click Backup - Save all your settings with a custom profile name
Instant Restore - Apply saved settings without launching the game
Multi-Version Support - Works with Black Ops 7, Black Ops 6, MW3, MW2, and Legacy Warzone
Cross-Platform Launcher Support - Battle.net, Steam, and Xbox App on PC

🔒 Safety & Reliability

Automatic Safety Backups - Creates backup before every restore
SHA-256 File Verification - Ensures settings aren't corrupted
Atomic File Operations - Prevents partial writes and file corruption
Game Process Detection - Won't modify files while game is running
Complete Settings Coverage - Backs up ALL settings including graphics, controls, audio, render resolution, and more

📦 Settings Templates System

Export Templates - Turn your settings into shareable .wztemplate files
Import Community Templates - Load settings from pro players and streamers
Pre-made Templates - Bundled optimized configurations (Competitive, Balanced, High Quality, Console-like, Low-End PC)
Profile-Based Exporting - Export from any saved backup or current game settings
Easy Sharing - Share templates via Discord, Reddit, or file sharing

🎨 User Experience

Modern Dark UI - Clean, professional interface
Version Display - Always know which version you're running
Changelog Viewer - See what's new in each update
Smart Game Detection - Automatically finds all installed Warzone versions
Organized Backups - All backups stored in Documents\WarzoneSettingsBackups\

🚀 Quick Start
Prerequisites

Python 3.7+ (or download the standalone EXE)
Windows PC
Call of Duty Warzone (any version)

Installation
Option 1: Python Script
bash# Install dependency
pip install psutil

# Run the tool
python warzone_settings_manager.py
Option 2: Standalone EXE (Coming Soon)

Download the latest release
Extract and run warzone_settings_manager.exe
No Python installation required!

📖 Usage Guide
Creating a Backup

Launch the Settings Manager
Select your game version from "Detected Games"
Click "💾 Backup Current Settings"
Enter a name (e.g., "Competitive Settings", "Tournament Config")
Done! Your settings are safely backed up

Restoring Settings

Select your game version
Choose a backup from "Saved Profiles"
Click "✅ Restore Selected"
Confirm (your current settings are auto-backed up first)
Launch the game - your settings are restored!

Using Templates

Click "📦 Settings Templates"
Browse Pre-made Templates or My Templates
Click "✅ Apply Template" on any template
Your settings are instantly configured!

Sharing Your Settings

Click "📦 Settings Templates" → "📤 Export Current Settings"
Select which profile to export (or current game settings)
Fill in template details (name, description, PC specs, tags)
Save the .wztemplate file
Share it with the community!

🎯 Supported Game Versions
GamePathStatusBlack Ops 7 / Warzone (2025)Documents\Call of Duty\players✅ Fully SupportedBlack Ops 6 / Warzone (2025)Documents\Call of Duty\players✅ Fully SupportedModern Warfare III / WarzoneDocuments\Call of Duty Modern Warfare III\players✅ Fully SupportedModern Warfare II / Warzone 2Documents\Call of Duty Modern Warfare II\players✅ Fully SupportedModern Warfare / Warzone (Legacy)Documents\Call of Duty\players✅ Fully Supported
🗂️ File Structure
Documents\
├── Call of Duty\
│   └── players\                    # BO6/BO7/Legacy settings
├── Call of Duty Modern Warfare III\
│   └── players\                    # MW3 settings
├── Call of Duty Modern Warfare II\
│   └── players\                    # MW2 settings
└── WarzoneSettingsBackups\
    ├── Black_Ops_6_Warzone_(2025)\
    │   ├── 20251011_143022_Competitive\
    │   └── 20251011_150045_Casual\
    ├── Templates\
    │   ├── My_Competitive.wztemplate
    │   └── Streamer_Quality.wztemplate
    └── (other game versions...)
🔧 How It Works
The tool works by:

Detecting settings files in your Documents folder
Backing up all configuration files (including player ID subfolders)
Storing them with metadata (timestamps, file hashes, checksums)
Restoring files atomically with integrity verification

What Gets Backed Up?

Graphics settings (resolution, render resolution, quality, FPS limits)
Controls & keybinds
Audio settings
Gameplay settings
Controller configurations
All .txt0, .txt1, .b0, .b1, .cdb, .m files and more

🤝 Community Templates
Share your settings with the community! Create optimized templates for:

🏆 Competitive - Maximum FPS, low latency
🎨 Streaming - High quality visuals for content creation
⚖️ Balanced - Best of both worlds
💻 Budget PC - Optimized for low-end hardware
🎮 Controller - Console-like experience

Template File Format
Templates are JSON files (.wztemplate) containing:

Template metadata (name, creator, specs, tags)
Base64-encoded settings files
SHA-256 checksums for verification

🐛 Troubleshooting
"No Games Detected"

Ensure the game is installed
Launch the game at least once to generate settings files
Click "🔄 Rescan for Games"

"No Configuration Files Found"

Launch the game once to create initial settings
Check that you selected the correct game version

"Game Running" Error

Close Call of Duty completely (including launcher)
Check Task Manager for cod.exe processes

Settings Not Restoring Properly

Make sure the game is completely closed
Try creating a fresh backup and restoring it
Check that you're restoring to the correct game version

📊 Version History
v1.3.0 (Current)

✨ Added Settings Templates system
📦 Export/Import community templates
🎯 Pre-made template support
🔄 Profile-based exporting (export any saved backup)
🎨 Template browser with metadata

v1.2.0

🗂️ Full player ID subfolder backup (ALL settings)
🎮 Black Ops 7 support
🔧 Fixed Windows path issues
📋 Added changelog viewer
🏷️ Version display in GUI

v1.1.0

⏰ Fixed auto-backup timestamp format
🛡️ Improved folder name sanitization
⚠️ Better error handling

v1.0.0

🎉 Initial release
💾 Backup & restore functionality
🔒 SHA-256 verification
🎮 Multi-game support

🛠️ Building from Source
Create Standalone EXE
bashpip install pyinstaller
pyinstaller --onefile --windowed --add-data "premade_templates;premade_templates" warzone_settings_manager.py
The EXE will be in dist\warzone_settings_manager.exe
📝 License
Free to use and modify. No warranty provided.
🙏 Credits
Created with ❤️ for the Call of Duty community.
Special thanks to:

All contributors and template creators
The Warzone community for feedback and support

💬 Support & Community

🐛 Found a bug? Open an issue
💡 Have an idea? Submit a feature request
📦 Created a template? Share it in Discussions
⭐ Like the tool? Give it a star!

⚠️ Disclaimer
This tool is not affiliated with or endorsed by Activision or any Call of Duty developers. Use at your own risk. Always backup your settings before making changes.

Never lose your settings to a game update again! ⚙️🎮
