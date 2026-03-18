# Zomato Clone 🍕

Third front-end clone in the series — this time it's Zomato. Compared to the Spotify and Amazon clones, this one had a different kind of challenge: the hero section with the hover-grow card effect, and getting the header background image to sit right with the search bar layered on top of it.

---

## What's in it

- Full navbar with "Get the App" link and login/signup options
- Hero header with a background image, Zomato logo, tagline, location selector, and search bar
- Three category cards (Order Online, Dining, Live Events) with a smooth grow animation on hover
- App promotion section with phone/email radio toggle, share link input, and Google Play / App Store badges
- Footer with logo, country & language selectors, five link columns, social icons, and copyright strip

---

## Built with

- HTML5
- CSS3 (Flexbox, background-image, CSS transitions)
- Font Awesome 6 (via CDN)

No JavaScript, no libraries — fully static.

---

## Project structure

```
zomato-clone/
├── INDEX.HTML
├── STYLE.CSS
└── images/
    ├── zomato logo.avif
    ├── zomato icon.webp
    ├── zomato footer.avif
    ├── bg img zomato.avif
    ├── img1 zomato.avif
    ├── img2 zomato.avif
    ├── img3 zomato.jpeg
    ├── zomato app.avif
    ├── googleplay img.webp
    └── app store img.webp
```

---

## How to run

```bash
git clone https://github.com/your-username/zomato-clone.git
cd zomato-clone
open INDEX.HTML
```

---

## What I found interesting

The three category cards in the hero section use a CSS `transition` on both width and height — so when you hover, they smoothly expand. It's a small detail but it makes the section feel alive without writing a single line of JS.

The header was also tricky because the background image, logo, tagline, and search bar all need to stack vertically and stay centered — managing that with flexbox and careful margin/padding took some trial and error.

---

## Disclaimer

Fan-made UI clone for learning purposes only. Zomato branding, logo, and imagery are property of Zomato Limited. This project has no affiliation with Zomato.

---

## Author

Made by **Mahish** — cloning my way through the internet, one site at a time 🍽️
