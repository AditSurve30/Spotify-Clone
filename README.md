# 🎧 Spotify Clone (HTML, CSS, JavaScript)

A fully responsive **Spotify Clone** built using **HTML, CSS, and Vanilla JavaScript**. It features an interactive music player, dynamic song list, and smooth, Spotify-inspired UI.

---

## ✨ Features

* 🎵 **Dynamic Music Player** — Supports play, pause, next, previous, and seek.
* 💿 **Rotating Album Art** — Animated album art for currently playing song.
* 📜 **Dynamic Song List** — Automatically generated from JavaScript array.
* 🔊 **Progress Bar** — Interactive seekbar that tracks and controls playback.
* 🖤 **Spotify-like Design** — Inspired by Spotify’s dark theme and neon accents.
* 📱 **Responsive Layout** — Fully functional on desktop, tablet, and mobile.
* 🌈 **Hover & Transition Effects** — Smooth visual feedback on user actions.

---

## 🧩 Tech Stack

* **HTML5** — Structure and layout
* **CSS3** — Styling and animations (Flexbox + Grid)
* **JavaScript (ES6)** — Music control logic, dynamic content, and interactivity

---

## 🚀 Getting Started

### 1. Clone or Download

```bash
git clone https://github.com/yourusername/spotify-clone.git
cd spotify-clone
```

Or just copy all project files into your local directory.

### 2. Run Locally

You can open `index.html` directly in your browser, but for best performance (especially for audio):

```bash
python -m http.server 8080
```

Then go to [http://localhost:8080](http://localhost:8080)

---

## 🎶 Add Songs

All songs are defined in the `songs` array inside the JavaScript file:

```js
const songs = [
  {
    title: "SoundHelix Song 1",
    artist: "SoundHelix",
    src: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3",
    cover: "https://picsum.photos/id/1015/100/100"
  },
  {
    title: "Kalimba",
    artist: "LearningContainer",
    src: "https://www.learningcontainer.com/wp-content/uploads/2020/02/Kalimba.mp3",
    cover: "https://picsum.photos/id/1016/100/100"
  }
];
```

Replace the URLs with your own MP3 links or local file paths (e.g., `audio/song1.mp3`).

---

## 🎨 Customize Theme

To change the accent color or background theme, open `style.css` and update the root variables:

```css
:root {
  --accent-color: #1db954; /* Spotify green */
  --bg-dark: #121212;
  --text-light: #ffffff;
}
```

---

## 🧠 Future Enhancements

* 🔍 Add search and filter functionality
* 🌗 Add light/dark mode toggle
* 📻 Integrate external APIs (e.g., Spotify Web API)
* 📱 Add playlist and album view pages
* 🎧 Add volume and repeat/shuffle controls

---

## 📦 Deployment

Host the site on any static hosting service like:

* GitHub Pages
* Netlify
* Vercel
* Cloudflare Pages

---

## 📝 License

This project is open-source and available under the **MIT License**.

---

**Author:** You (replace with your name)

Enjoy your music with your own Spotify-style web player! 🎶
