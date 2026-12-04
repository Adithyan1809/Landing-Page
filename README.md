<div align="center">

# ✈️ JourneyJet — Luxury Aviation & Dining Landing Page

### *Responsive Static Web Landing Page with Vanilla HTML5, CSS3 & JavaScript*

[![HTML5](https://img.shields.io/badge/HTML5-Semantic-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-Responsive%20Grid-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

*A multi-section responsive landing page for **JourneyJet / LuxJet Ventures / BlueRibbon Jets**, featuring private aviation services, in-flight gourmet menu cards, and a mobile navigation drawer.*

</div>

---

## ✨ Features

- **Hero Banner (`#home`):** Full-width split layout introducing *LuxJet Ventures — Flying Beyond First Class With Us* with CTA styling.
- **Brand Story (`#about`):** Dedicated *About Us* section highlighting BlueRibbon Jets' aviation vision and tailored flight experience.
- **Curated Menu Grid (`#menu`):** Showcase cards with imagery, descriptions, pricing in INR (`₹`), and cart icons (Chicken Biryani, Paneer Tikka, Dal Makhani).
- **Services Showcase (`#services`):** Three-column responsive service grid (*Travelling*, *Visitors*, *Bookings*).
- **Responsive Mobile Navigation:** Collapsible hamburger drawer (`#menu-icon`) powered by vanilla JavaScript (`index.js`) with scroll-to-close behavior and Boxicons iconography.
- **Custom Design Tokens:** Uses Google Fonts (`Raleway`) and CSS custom properties (`--main-color: #074a64`) across breakpoints at `1560px`, `1140px`, `720px`, and `575px`.

---

## 📦 Repository Contents

The project is packaged inside [`Landing Page project.zip`](./Landing%20Page%20project.zip):

```text
Landing Page/
├── index.html          # Main landing page markup
├── style.css           # Responsive grid, typography, and theme variables
├── index.js            # Mobile navigation drawer toggle & scroll handler
└── images/
    ├── logo.jpg
    ├── hero-image.jpg
    ├── travelers.jpg
    ├── treval.jpg
    ├── about-1.jpg
    ├── about-2.jpg
    ├── about-3.jpg
    ├── service-1.jpg
    ├── service-2.jpg
    └── service-3.jpg
```

---

## 🚀 Quick Start

### 1. Clone & Extract

```bash
git clone https://github.com/Adithyan1809/Landing-Page.git
cd Landing-Page
```

Unzip `Landing Page project.zip` (PowerShell / Bash):

```bash
# Linux / macOS
unzip "Landing Page project.zip"

# Windows PowerShell
Expand-Archive -Path ".\Landing Page project.zip" -DestinationPath .
```

### 2. Preview Locally

Open `Landing Page/index.html` directly in your browser, or run a lightweight local server:

```bash
cd "Landing Page"
python -m http.server 5500
```

Then open `http://localhost:5500`.

---

<div align="center">

Made by **[Adithyan P.](https://github.com/Adithyan1809)**

</div>
