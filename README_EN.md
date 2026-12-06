# 🎄 Aurora Wish Tree · 2026 (Interactive 3D WebGL Christmas Tree)

<p align="left">
  <a href="./README.md"><b>简体中文</b></a> | <a href="./README_EN.md"><b>English</b></a>
</p>

A **zero-backend, single-file-driven** interactive WebGL 3D Aurora Particle Christmas Tree and rotating memory album project.  
No build tools or developer environments needed—simply open the HTML file in any modern browser to enjoy dynamic aurora skies, breathing 3D particle trees, touch-free hand gestures, wishing meteors, a stereo music box, and one-click exports for HD QR greeting posters and 8-second animated video clips.

> ✨ **Core Program File**: [`index.html`](./index.html) (Directly serves as the landing page when hosted on GitHub Pages)  
> 🌐 **Native Bilingual Interface**: Seamlessly toggles between English and Simplified Chinese, with automatic browser language detection.  
> 🔒 **Privacy First**: All uploaded photos, videos, custom audio, and webcam gesture feeds are **processed and stored strictly on-device in your local browser (IndexedDB / localStorage)**. Nothing is ever sent to a remote server.

---

## ✨ Key Features

### 1. Cinematic WebGL 3D Aurora Particle Scene
- **Christmas Tree ↔ 3D Starburst Album Morphing**: Tap the **"Galaxy / Tree"** dock button (or open your palm) to smoothly transition the tree into 18 volumetric starlight rays and orbiting Polaroid photo frames via critically-damped spring physics.
- **4 Harmonic Aurora Themes** (One-tap switch with smooth color interpolation):
  - **Aurora Frost**: Emerald aurora ribbons, velvet rose stardust clusters, and moonlight silver star
  - **Sakura Dusk**: Twilight violet auroras with warm golden rays
  - **Glacier Blue**: Deep polar ice auroras and crystalline stardust
  - **Gilded Night**: Champagne gold auroras and forest pine shadows
- **Real-Time "Glow" Tuning Sheet**: Fine-tune **Particle Brightness (60%–160%)** and **Particle Density (35%–100%)** on the fly without occluding the 3D scene. Anti-aliasing and subpixel stabilization are fine-tuned for high-resolution displays and desktop screens.
- **Clean View & Meteor Shower**: Summon wishing shooting stars on demand or toggle off all UI overlays for unobstructed viewing and screenshots.

### 2. Personalized Memory Album & Greeting Customizer
- **Photos & Video Clips**: Tap **"More → Add Photos or Videos"** to attach up to **12** images or looping video clips onto the garland. Tap any photo in 3D to trigger an Apple-style FLIP zoom into a high-res Polaroid view with pull-down dismissal and swipe navigation.
- **In-Place Greeting Editing**: Tap the bottom-left holiday greeting to edit the title and subtitle. Choose whether to encode your greeting and chosen theme into shareable URL links for friends.

### 3. AI Touchless Hand Gestures (MediaPipe 21-Point Tracking)
Tap **"Hands"** to activate front-camera gesture tracking (the experience remains 100% accessible via touch and mouse controls without a camera):
- 🖐️ **Open Palm**: Unfold the tree into a radiant 3D starburst and rotating album
- ✊ **Closed Fist**: Gather stardust and light beams back into the Christmas tree
- 👋 **Move Palm Left / Right**: Smoothly orbit 360° around the starlit scene
- 🤏 **Pinch Fingers**: Zoom into the nearest foreground photo; release to dismiss
- ✌️ **Peace Sign (V)**: Trigger a wishing meteor shower across the aurora night sky

> 💡 This repository includes on-device gesture models and WASM runtimes in [`mediapipe/`](./mediapipe/) for instant loading worldwide, complemented by automated jsDelivr / unpkg fallback endpoints.

### 4. Music Box, Wishing Star & Media Export
- **Music Box Audio Engine**: Features an integrated Web Audio synthesizer playing *We Wish You a Merry Christmas* in 3/4 waltz time. Also supports importing custom `.mp3 / .m4a / .wav / .ogg / .aac / .flac` tracks via **"More → Change Music"**.
- **Wishing Star & Christmas Eve Surprise**: Tap the treetop star or choose **"More → Wishing Star"** to launch a shooting star and record your wish. Includes an accurate Christmas countdown and a midnight surprise preview.
- **One-Click HD Posters & 8-Second Video Clips**:
  - **Tree & Album Posters**: Generates offline `1080×1560` high-contrast holiday greeting cards with scannable QR codes.
  - **8-Second Video Recording**: Automatically choreographs a complete sequence ("Tree → Starburst Orbit + Meteors → Regather") with synchronized audio, exported directly as HD MP4 / WebM.

---

## 📁 Repository Structure

```text
Christmas-Tree/
├── index.html                     # ⭐ Main application (Complete single-file code)
├── og-cover.png                   # Open Graph social preview banner (1200×630)
├── mediapipe/                     # Local AI gesture recognition assets (Loaded on demand)
│   ├── hand_landmarker.task
│   ├── vision_bundle.mjs
│   └── wasm/
├── README.md                      # Documentation in Simplified Chinese
└── README_EN.md                   # Documentation in English
```

---

## 🚀 Beginner's Guide: Customizing Your Tree with Any AI Assistant

Even if you have never written a line of code, you can use any modern **AI assistant or code generator** (such as Claude, ChatGPT, Gemini, or other LLMs) to personalize this project in minutes.

### Step 1: Download the File

Choose one of the following methods (computer browser recommended):

- **Method A: Quick Customization (Text, theme, greetings - Single file)**
  1. Open the repository page and click on **`index.html`**.
  2. Click the **`Download raw file`** button in the upper-right corner (or right-click `Raw` and choose **"Save Link As..."**).
  3. Ensure the downloaded file keeps the **`.html`** extension (e.g., `index.html`).

- **Method B: Full Deployment with Offline Gestures (Complete package)**
  1. On the main repository page, click the green **`<> Code`** button.
  2. Select **`Download ZIP`** and extract it onto your computer.
  3. The extracted **`index.html`** is the file you will provide to your AI assistant.

> ⚠️ **Important Reminder**:
> - **Only upload `index.html` to the AI assistant.**
> - Do **not** upload files inside `mediapipe/` (`.task`, `.wasm`). These are compiled binary model files that cannot be edited as text. If you plan to host the website yourself, simply commit the `mediapipe/` directory directly to your repository as-is.

---

### Step 2: Upload to Your AI and Send a Prompt

1. Open your preferred AI assistant interface.
2. Click the **paperclip / attachment icon** to upload your downloaded **`index.html`**.
3. Copy one of the prompt templates below, customize the bracketed `[ ]` portions, and send it together with the file:

#### 📝 Prompt Template 1: Personalized Holiday Gift (Most Common)
```text
Please help me modify the uploaded index.html file to create a personalized holiday gift for someone special.

Requirements to follow strictly:
1. Retain all original WebGL 3D rendering logic, aurora background, starburst album, hand tracking, particle sliders, wishing star, music box, poster generator, and 8-second video recorder. Do not shorten, compress, or strip existing functions;
2. Change the page title (<title>) to: [e.g., Emily's Aurora Christmas Tree 2026];
3. Update the default bottom-left greeting title to: [e.g., Merry Christmas, Emily] and the subtitle to: [e.g., May this galaxy of starlight keep you warm all winter];
4. Change the wishing star placeholder prompt to: [e.g., Make a wish for the year ahead];
5. Provide the modified result as a complete, runnable single-file HTML code block or an attached .html file for direct download.
```

#### 🎨 Prompt Template 2: Custom Color Scheme & Atmosphere
```text
Please make lightweight visual adjustments to the attached index.html while keeping all interactions, bilingual support, photo uploads, and recording features fully functional:

1. Customize the first default theme (THEMES[0]) to match my preferred palette: [e.g., Soft champagne gold lights, creamy stardust, and twilight rose auroras], and label it: [e.g., Champagne Starlight];
2. Adjust the default idle tree rotation speed to be [about 30% slower and more graceful];
3. Increase the 3D falling snow density (SNOW_COUNT) by roughly 25% for a richer winter feel, without occluding the tree;
4. Please output the entire modified single-file HTML code or offer it as a downloadable .html file.
```

#### 🔗 Prompt Template 3: Prepare for GitHub Pages (Clean Personal Version)
```text
I am preparing to deploy this project to my personal GitHub Pages site. Please update the uploaded index.html:

1. Maintain all feature implementations without removing gesture models, video recording, or poster generators;
2. Replace DEFAULT_SHARE_URL and the URLs in <head> (og:url, og:image, twitter:image, apple-touch-icon) with my personal site URL: [e.g., https://<your-username>.github.io/<your-repo-name>/];
3. Remove any third-party analytics scripts (such as Baidu analytics) to make it a completely clean standalone build;
4. Deliver the modified file as a complete, ready-to-use .html document.
```

---

### Step 3: Saving and Testing Your New File

1. **Saving the Output**:
   - If the AI provides a downloadable file, download and verify that the file ends in **`.html`**.
   - If the AI outputs code in a code block, click **Copy** in the upper-right corner of the block:
     - Create a new text document (`.txt`) on your computer;
     - Paste the full code and save;
     - Rename the file to **`index.html`** (ensure file extensions are visible in your file manager).
2. **If the AI Code Output Stops Mid-Way**:
   - Web application source code can be lengthy. If output stops before reaching the closing `</html>`, reply to the AI: **`You stopped before the end. Please continue generating the code from the exact line where it stopped without omitting any functions.`** Then combine both halves into one file.
3. **If You See a Blank Screen or Unresponsive Buttons**:
   - Open the file in your desktop browser and press **`F12`** (or right-click and select **Inspect**) to open the **Console** tab.
   - Copy any red error messages and send them back to the AI: **`When I opened the modified HTML file, I encountered this console error. Please check for syntax issues, unclosed tags, or missing variables, and provide the corrected full HTML file.`**

---

## 💻 Local Preview vs. 🌐 Web Deployment

### 1. Direct Local Preview
Double-click your updated `.html` file to open it directly in Chrome, Edge, or Safari:
- ✅ **Fully Functional**: 3D rendering, color themes, zooming, glow sliders, language switching, local photo/video uploads, wishing star meteors, stereo music, and HD posters/videos **work immediately out of the box**!
- ⚠️ **Single Local Limitation**: Due to browser security models (`file://`), webcams cannot be accessed directly for **hand gestures** when launched locally as a raw file. Touch, mouse, and keyboard controls remain 100% operational.

### 2. Free Hosting on GitHub Pages (Enables Camera Gestures & Sharing)
To share a live link with friends or use webcam gestures on mobile:
1. Log in to [GitHub](https://github.com/) and create a new **Public** repository (e.g., `aurora-christmas-tree`).
2. Make sure your local entry file is named **`index.html`**.
3. On your new repository page, click **`Upload files`**:
   - Upload your **`index.html`**;
   - Drag and upload the **`mediapipe` folder** and **`og-cover.png`** from the original repository;
   - Click **`Commit changes`**.
4. Go to **`Settings` → `Pages`**:
   - Under `Build and deployment`, set `Branch` to **`main`** (`/root`), then click **`Save`**.
5. Wait about 60 seconds and refresh the page. Your live website URL will appear at the top (e.g., `https://<your-username>.github.io/aurora-christmas-tree/`).

---

## 💡 Practical Tips

- **In-App Browsers (WeChat, Instagram, etc.)**: Built-in web views inside messaging apps often restrict MediaRecorder and canvas video capture APIs. To record an 8-second starlight clip smoothly, open the link in your device's native browser (Safari, Chrome, or Edge).
- **Local Storage Limits**: Uploaded photos and videos are stored in your browser's private `IndexedDB` storage. Up to 12 media items can be mounted at once. To ensure smooth performance, keep individual video clips under 18MB.
- **Lighting Adjustments on Exports**: Brightness and density adjustments made in the "Glow" sheet are reflected directly in exported greeting posters and video recordings. When sharing via URL links, only greetings and theme choices are transmitted so your friends enjoy instant load speeds.