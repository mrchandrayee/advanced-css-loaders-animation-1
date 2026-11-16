# Advanced CSS Loaders Animation

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/advanced-css-loaders-animation-1/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

A runnable recreation of the uploaded 18.53-second screen recording (720 × 1280, 30 fps).

## Video sequence

The recording is titled **Advanced CSS Loaders Animation**. It shows four animated loader examples, each with a blue preview card above a dark code panel. The overall page uses a navy background, blue glowing heading, and thin orange borders around each example.

1. **Liquid Blob** — green-to-coral gradient blob morphs its border radius and rotates.
2. **3D Flip Box** — purple square rotates around the Y axis, changing to a lighter purple at the halfway point.
3. **Equalizer Wave** — five small turquoise bars animate their heights in a staggered wave.
4. **Radar Pulse** — coral circular center with a translucent expanding pulse ring.

## Visible CSS/source transcribed from the recording

### Liquid Blob

```css
.liquid-blob {
  width: 100px;
  height: 100px;
  background: linear-gradient(135deg, #6ee7b7, #f87171);
  border-radius: 50% 50% 40% 60% / 60% 40% 60% 40%;
  animation: blob 4s ease-in-out infinite;
}

@keyframes blob {
  0%, 100% {
    border-radius: 50% 50% 40% 60% / 60% 40% 60% 40%;
    transform: rotate(0deg);
  }
  50% {
    border-radius: 40% 60% 60% 40% / 50% 50% 50% 50%;
    transform: rotate(360deg);
  }
}
```

### 3D Flip Box

```css
.flip-box {
  width: 100px;
  height: 100px;
  background: #6c5ce7;
  transform-style: preserve-3d;
  animation: flip 3s infinite;
}

@keyframes flip {
  0% {
    transform: perspective(1200px) rotateY(0deg);
  }
  50% {
    transform: perspective(1200px) rotateY(180deg);
    background: #a29bfe;
  }
  100% {
    transform: perspective(1200px) rotateY(360deg);
  }
}
```

### Equalizer Wave

```css
.equalizer span {
  width: 5px;
  background: #00f5d4;
  margin: 0 2px;
  animation: equalize 1s infinite ease-in-out;
}

@keyframes equalize {
  0%, 100% { height: 10px; }
  50% { height: 40px; }
}
```

### Radar Pulse

```css
.radar {
  width: 80px;
  height: 80px;
  background: #ff6b6b;
  border-radius: 50%;
  position: relative;
}

.radar::before {
  content: "";
  position: absolute;
  inset: -20px;
  border-radius: 50%;
  background: rgba(255,107,107,.3);
  animation: radar 2s infinite;
}

@keyframes radar {
  0% { transform: scale(1); opacity: 1; }
  100% { transform: scale(2); opacity: 0; }
}
```

The video shows the four loader concepts and readable code snippets in the scrolling code panels. The full surrounding page markup and some small implementation details are reconstructed so the project runs as a standalone page.

## Run locally

1. Extract the ZIP.
2. Open `index.html` in a modern browser.
3. The four CSS animations start automatically.

No npm install, build step, JavaScript, external assets, or server is required.

## Files

- `index.html` — four loader previews and code panels
- `style.css` — responsive layout and all loader animations
- `README.md` — source transcription and run guide

## Fidelity note

The loader names, visible declarations, colors, and animation concepts are transcribed from the video. The complete page layout and minor markup/staggering details are reconstructed where the full source was not displayed legibly.

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)
