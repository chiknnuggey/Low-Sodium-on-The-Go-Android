# How to Install the Nutrition Calculator on Your Android Phone

## Method 1: Quick Installation from Chrome (Easiest)

### Step 1: Get the Files to Your Phone
**Option A - Email:**
1. Zip the `nutrition-app-android` folder
2. Email it to yourself
3. Download and extract on your Android phone

**Option B - Google Drive:**
1. Upload the `nutrition-app-android` folder to Google Drive
2. Open Google Drive on your Android
3. Download the files

**Option C - USB Transfer:**
1. Connect your Android to computer via USB
2. Copy the `nutrition-app-android` folder to your phone's Downloads folder

### Step 2: Open in Chrome
1. Open Chrome browser on Android
2. Type in address bar: `file:///sdcard/Download/nutrition-app-android/index.html`
3. The app will open

### Step 3: Install as App
1. Tap the three dots menu (⋮) in Chrome
2. Select "Add to Home screen"
3. Name it "Nutrition Calculator"
4. Tap "Add"
5. Chrome will prompt "Add to Home screen" - tap "Add"

The app icon will appear on your home screen!

## Method 2: Host Online (Professional)

### Free Hosting Options:

#### GitHub Pages (Best for Long-term)
1. Create account at github.com
2. Create new repository named "nutrition-app"
3. Upload all files from `nutrition-app-android`
4. Go to Settings → Pages
5. Select source: Deploy from branch (main)
6. Your app URL: `https://[username].github.io/nutrition-app`

#### Netlify Drop (Instant)
1. Visit app.netlify.com/drop
2. Drag the `nutrition-app-android` folder onto the page
3. Get instant URL
4. Open URL on Android Chrome

#### Vercel (Fast)
1. Visit vercel.com
2. Sign up free
3. Import project → upload folder
4. Get instant URL

### Install from Web:
1. Open the URL in Chrome on Android
2. Wait for page to load completely
3. Chrome will show "Add Nutrition Calculator to Home screen" banner at bottom
4. Tap "Add"
5. OR tap ⋮ menu → "Install app" or "Add to Home screen"

## Method 3: Local Web Server (Testing)

### On Windows Computer:
```cmd
cd C:\Users\jfama\nutrition-app-android
python -m http.server 8000
```

### On Mac/Linux:
```bash
cd ~/nutrition-app-android
python3 -m http.server 8000
```

### On Android:
1. Make sure phone and computer are on same WiFi
2. Find computer's IP address:
   - Windows: Run `ipconfig` (look for IPv4 Address)
   - Mac/Linux: Run `ifconfig` (look for inet)
3. On Android Chrome: `http://[computer-ip]:8000`
4. Install as app using steps above

## Method 4: Using Android App "Simple HTTP Server"

1. Install "Simple HTTP Server" from Play Store
2. Copy `nutrition-app-android` folder to phone
3. Open Simple HTTP Server app
4. Select the folder
5. Start server
6. Open provided URL in Chrome
7. Add to Home screen

## Features After Installation:

✅ **Full-Screen Mode** - No browser bars
✅ **Offline Support** - Works without internet
✅ **Material Design** - Native Android look and feel
✅ **Fast Loading** - Cached for instant access
✅ **Home Screen Icon** - Launches like native app
✅ **Haptic Feedback** - Vibration on actions
✅ **Smooth Animations** - 60fps performance

## Differences from iPhone Version:

- **Material Design UI** - Google's design language
- **Floating Action Button** - Android-style cart button
- **Ripple Effects** - Touch feedback animations
- **Material Icons** - Native Android icons
- **Purple Theme** - Material Design colors
- **Bottom Navigation** - Android navigation pattern

## Troubleshooting:

**App won't install:**
- Must use Chrome browser (not Samsung Internet, Firefox, etc.)
- Clear Chrome cache and try again
- Make sure JavaScript is enabled

**Icons not showing:**
- Internet needed first time for Material Icons font
- After first load, works offline

**App feels slow:**
- Close and reopen from home screen
- Clear app cache in Android settings

**Can't find installed app:**
- Check app drawer
- Long press home screen → Widgets → Chrome shortcuts

## Updating the App:

1. Host new version online
2. Open app
3. Pull down to refresh
4. OR: Clear cache and reinstall

## Creating Custom Icons (Optional):

Create these PNG images:
- `icon-192.png` (192×192 pixels)
- `icon-512.png` (512×512 pixels)

Use Android Asset Studio: romannurik.github.io/AndroidAssetStudio/

Place in same folder as index.html.