# 🐻 Impossible Checkbox — Interactive Useless Machine Animation

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![GSAP](https://img.shields.io/badge/GSAP_3-88CE02?style=for-the-badge&logo=greensock&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=github&logoColor=white)

A playful, interactive **"Useless Machine" Checkbox** web experiment built with **React**, **GSAP 3**, **CSS3**, and **HTML5**[cite: 18, 19, 20, 21]. Every time you toggle the switch on, an animated SVG bear reaches out from behind the interface to flip it right back off—growing progressively more impatient with every attempt[cite: 19, 20].

🔗 **Live Demo:** [the12x.github.io/impossible-check](https://the12x.github.io/impossible-check/)[cite: 18]

---

## ✨ Features

- **Escalating Bear AI & Behavioral Stages:**
  - Tracks toggle attempts (`count`) against randomized patience thresholds (`armLimit`, `headLimit`, `angerLimit`).
  - Starts with a quick paw swipe, escalates to peeking out from behind the switch, and eventually reveals angry eyebrows, a comic speech bubble (`#@$%*!`), and an annoyed groan[cite: 19, 20].
- **Hover Peek Reactions:**
  - Hovering over the switch after initial attempts occasionally prompts the bear to peek up suspiciously before retreating on mouse-out[cite: 19].
- **Synchronized GSAP Timelines & SVG Artwork:**
  - Choreographs smooth multi-stage animations across the toggle track, sliding indicator, bear head, extending arm, and paw using **GSAP 3** timelines[cite: 19].
- **Interactive Sound Effects:**
  - Triggers tactile switch-on, switch-off, and speed-adjusted bear groan audio cues (`Audio`) synchronized with animation keyframes[cite: 19].
- **Zero-Build CDN Architecture:**
  - Powered by UMD builds of **React 16**, **ReactDOM**, **GSAP 3**, and **Normalize.css** so it runs directly in any browser without a bundler[cite: 18, 21].

---

## 📊 Languages Used

![Top Language](https://img.shields.io/github/languages/top/THE12X/impossible-check?style=for-the-badge&color=F7DF1E)
![Language Count](https://img.shields.io/github/languages/count/THE12X/impossible-check?style=for-the-badge&color=1572B6)

| Language | Icon | Share | Usage |
| :--- | :--- | :---: | :--- |
| **JavaScript** | ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) | `76.9%` | React component state, inline SVG bear artwork, GSAP timelines & audio playback |
| **CSS** | ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) | `18.0%` | Toggle pill geometry, bear layering masks, speech bubble clip-path & viewport centering |
| **HTML** | ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) | `5.1%` | Root mount container (`#app`), favicon (`icon.ico`) & React/GSAP CDN imports[cite: 18, 19, 20, 21] |

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **UI & State** | React 16 (`useState`, `useRef`, `useEffect`), ReactDOM |
| **Animation & Graphics** | GSAP 3 (`timeline`, `to`, `set`, `random`), Inline SVG Vector Character |
| **Styling & Audio** | HTML5, CSS3 (`clip-path`, Transforms), Normalize.css (CDN), HTML5 Web `Audio` |
| **Deployment** | GitHub Pages[cite: 18, 19, 20, 21] |

---

## 📂 Project Structure

```text
impossible-check/
├── index.html             # Root mount node (#app), favicon & React/GSAP CDN imports
├── style.css              # Toggle switch styling, bear layer masking & speech bubble CSS
├── script.js              # React App component, SVG bear vector & GSAP animation timelines
├── icon.ico               # Application favicon
└── README.md              # Project documentation[cite: 18, 19, 20, 21]
```

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/THE12X/impossible-check.git](https://github.com/THE12X/impossible-check.git)
   cd impossible-check
   ```
2. **Run locally:**
   Open `index.html` directly in any modern browser or serve it locally:
   ```bash
   npx serve .
   ```

---

## 👤 Author

**Mohamed Kammou (MRX)**
- GitHub: [@THE12X](https://github.com/THE12X)
- LinkedIn: [mohamedkammou](https://www.linkedin.com/in/mohamedkammou)
- Email: mrxmk700@gmail.com
