# 🚀 Quick Start Guide

**Estimated Time:** 30 minutes  
**Difficulty:** Beginner friendly

---

## ✅ Prerequisites

Before starting, make sure you have:

1. **Windows PC** (your current setup)
2. **Unity Hub** installed
3. **Unity 6.4** installed via Hub
4. **VS Code** (recommended IDE)
5. **Google Drive** account

---

## 📦 Step 1: Install Unity 6.4

### A. Download Unity Hub
1. Go to: https://unity.com/download
2. Download **Unity Hub**
3. Install and open Unity Hub

### B. Install Unity 6.4
1. Open Unity Hub
2. Click **Installs** tab (left sidebar)
3. Click **Install Editor** button
4. Select **Unity 6.4** (latest)
5. Check these modules:
   - ✅ **iOS Build Support** (required for mobile)
   - ✅ **Android Build Support** (optional)
   - ✅ **Visual Studio** or **VS Code Editor** package
6. Click **Install**
7. Wait ~30 minutes (large download)

---

## 🎮 Step 2: Create Unity Project

### A. New Project
1. Open Unity Hub
2. Click **Projects** tab
3. Click **New Project** button
4. Settings:
   - **Template:** 3D Core
   - **Project Name:** `RhythmGame`
   - **Location:** Choose a folder (e.g., `Documents/Unity/RhythmGame`)
5. Click **Create Project**
6. Wait for Unity Editor to open (~2-5 minutes first time)

### B. Verify Editor Opened
You should see:
- Scene view (main viewport)
- Hierarchy panel (left)
- Inspector panel (right)
- Project panel (bottom)

---

## 📁 Step 3: Copy Project Files

### A. From This Package
1. You downloaded: `RhythmGame_Unity.zip` (or folder)
2. Extract it to Desktop (temporary)

### B. To Unity Project
Copy these folders:

**From:**
```
RhythmGame_Unity/01_Unity_Scripts/
```

**To Unity Project:**
```
RhythmGame/Assets/Scripts/
```

**Steps:**
1. Open Unity Project folder in File Explorer
2. Navigate to `Assets/` folder
3. Create new folder: `Scripts`
4. Copy ALL subfolders from `01_Unity_Scripts/`:
   - Core
   - Stage1_Grid
   - Stage2_Scroll
   - UI
   - Data

**Final structure should be:**
```
RhythmGame/
└── Assets/
    └── Scripts/
        ├── Core/
        ├── Stage1_Grid/
        ├── Stage2_Scroll/
        ├── UI/
        └── Data/
```

---

## 🔧 Step 4: Install Required Packages

Unity needs two packages for this project:

### A. Open Package Manager
1. In Unity Editor: **Window** → **Package Manager**
2. Wait for window to open

### B. Install Input System
1. In Package Manager search box: type **"Input System"**
2. Find: **Input System** by Unity Technologies
3. Click **Install** button
4. Wait for installation (~1 minute)
5. **Important:** When prompt appears "Do you want to enable the new Input System?"
   - Click **Yes**
   - Unity will restart

### C. Install TextMesh Pro
1. After restart, open Package Manager again
2. Search: **"TextMesh Pro"**
3. Click **Install**
4. When "Import TMP Essentials" popup appears:
   - Click **Import TMP Essentials**
   - Wait for import to complete

---

## ✅ Step 5: Verify Setup

### Check Scripts Compiled
1. Look at bottom of Unity Editor
2. If you see errors, click on them
3. Most common: "namespace not found" → Restart Unity
4. **Goal:** Zero errors in Console

### Check Packages Installed
1. **Window** → **Package Manager**
2. Change dropdown to: **In Project**
3. You should see:
   - ✅ Input System
   - ✅ TextMesh Pro

---

## 🎯 Step 6: First Run Test

### Create Test Scene
1. In Project panel: **Right-click** in Assets folder
2. **Create** → **Scene**
3. Name it: `TestScene`
4. Double-click to open it

### Add GameManager
1. In Hierarchy: **Right-click** → **Create Empty**
2. Name it: `GameManager`
3. In Inspector: **Add Component**
4. Search: **Game Manager** (your script)
5. Click to add it

### Verify Script Attached
- In Inspector, you should see: `GameManager (Script)` component
- If you see "Script missing", the files weren't copied correctly

---

## 📱 Step 7: Setup for iPhone Testing (Optional Now)

You can do this later, but here's the overview:

### Requirements
1. **macOS computer** (to build for iOS)
2. **Xcode** installed
3. **Apple Developer Account** ($99/year)
4. **iPhone** with USB cable

### Quick Settings (Unity)
1. **File** → **Build Settings**
2. Click **iOS** platform
3. Click **Switch Platform**
4. Wait ~5 minutes for module installation

**Note:** For now, develop on PC. iOS build comes later!

---

## 🔗 Step 8: Setup Google Drive Sync

This enables Claude to work with your code in real-time.

### A. Move Project to Google Drive
1. **Close Unity Editor**
2. Open File Explorer
3. Find your project folder (e.g., `Documents/Unity/RhythmGame`)
4. **Cut** the entire folder (Ctrl+X)
5. Open **Google Drive** folder on your PC
6. **Paste** the project there (Ctrl+V)
7. Wait for Drive to sync (~5 minutes)

### B. Verify Sync
1. Check Google Drive web (drive.google.com)
2. Navigate to your project folder
3. You should see: `RhythmGame/Assets/Scripts/...`

### C. Open Project from Drive
1. Open Unity Hub
2. Click **Open** button
3. Navigate to: `Google Drive/RhythmGame`
4. Click **Open**
5. Unity will reopen project (now from Drive)

**⚠️ Important:** Always work from the Drive location now!

---

## 🎨 Step 9: Setup VS Code (Recommended)

### A. Install VS Code
1. Download from: https://code.visualstudio.com
2. Install on Windows

### B. Install Extensions
Open VS Code and install:
1. **C# Dev Kit** (by Microsoft)
2. **Unity Code Snippets** (by Kleber Silva)
3. **C#** (by Microsoft)

### C. Set as Unity Editor
1. In Unity: **Edit** → **Preferences**
2. **External Tools** section
3. **External Script Editor**: Select **Visual Studio Code**
4. Click **Regenerate project files**

### D. Test Integration
1. In Unity Project panel: **Double-click any .cs file**
2. VS Code should open with that file
3. You should see syntax highlighting and autocomplete

---

## ✅ Setup Complete! 🎉

You now have:
- ✅ Unity 6.4 installed
- ✅ Project created with all scripts
- ✅ Packages installed (Input System, TMP)
- ✅ Google Drive sync enabled
- ✅ VS Code configured

---

## 🎯 Next Steps

### 1. Explore the Code
Read files in this order:
- `Core/GameManager.cs` - Main game controller
- `Data/ChartData.cs` - How charts are structured
- `Stage1_Grid/GridManager.cs` - Grid gameplay

### 2. Create First Chart
- Go to: `02_Chart_Templates/chart_template.json`
- Copy and customize for your first song

### 3. Test Basic Gameplay
- Follow: `00_Setup_Guides/02_Project_Setup.md`
- Build your first playable scene

### 4. Work with Claude
- Upload project to Google Drive ✅ (already done!)
- Ask Claude to:
  - Add features
  - Fix bugs
  - Optimize code
  - Create new charts

---

## 🆘 Troubleshooting

### "Input System errors after install"
**Solution:** Restart Unity Editor

### "Scripts show red in Project panel"
**Solution:** 
1. Check all files copied correctly
2. Restart Unity
3. Verify packages installed

### "Google Drive sync slow"
**Solution:**
1. Pause other Drive uploads
2. Use wired internet if possible
3. Only sync `Assets/Scripts` folder initially

### "VS Code not opening scripts"
**Solution:**
1. Verify VS Code installed
2. Check Unity Preferences → External Tools
3. Regenerate project files

### "Can't find package in Package Manager"
**Solution:**
1. Check internet connection
2. Try: **Window** → **Package Manager** → **Refresh**
3. Manually add package from Unity Registry

---

## 📞 Need Help?

**Ask Claude:**
- "Why is [X] not working?"
- "How do I [Y]?"
- "Can you add feature [Z]?"

**Common Requests:**
- "Add more note types"
- "Fix audio sync issues"
- "Optimize for better FPS"
- "Create chart for my song"

---

**Ready to build? Let's go! 🚀**

Continue to: `02_Project_Setup.md` for scene setup and testing.
