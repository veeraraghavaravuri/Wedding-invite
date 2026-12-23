# MAHENDRA MANI & DURGA MANISH — Wedding Invitation

A static, mobile-friendly royal South Indian wedding invitation website for **MAHENDRA MANI RAVURI** & **DURGA MANISH KOLLI** (February 14, 2027 • Doddanapudi Village, Kalla Mandal, Bhimavaram, West Godavari, Andhra Pradesh).

Deployed via **GitHub Pages**:  
**https://veeraraghavaravuri.github.io/Wedding-invite/**

## Features

- Royal slate-blue, sky-blue, antique gold, and cream aesthetic with **all-caps** couple & family names
- Scroll-triggered & ambient falling botanical leaves plus subtle floating petals
- Live countdown timer (IST / `+05:30`) to **February 14, 2027 at 9:00 AM**
- Interactive gold-foil **Scratch to Reveal** save-the-date card with confetti burst
- **Our Story** 3-chapter zig-zag timeline
- **The Celebrations** 4-event schedule with Google Maps directions & Google Calendar links
- **Captured Moments** 3×2 portrait gallery preserving `3:4` orientation
- **Our Family** & **The Destination** travel information sections
- Ambient **Raag Kalyani** background music (`./assets/music/kalyani-ambient.mp3`) with Web Audio API fallback
- Clean invitation experience with no RSVP or WhatsApp sections

## Repository Structure

```text
.
├── .github/workflows/pages.yml   # Automated GitHub Pages deployment
├── .nojekyll                     # Serve static files directly
├── index.html                    # Main wedding invitation site
├── README.md
└── assets/
    ├── images/
    │   ├── hero-backdrop.jpg     # Hero background (1600×900)
    │   ├── story-meet.jpg        # Chapter I artwork (1200×900)
    │   ├── story-date.jpg        # Chapter II artwork (1200×900)
    │   ├── story-proposal.jpg    # Chapter III artwork (1200×900)
    │   ├── event-ring.jpg        # Engagement / Ring Ceremony (1000×750)
    │   ├── event-haldi.jpg       # Haldi & Pellikuthuru (1000×750)
    │   ├── event-mehndi.jpg      # Sangeet & Mehndi (1000×750)
    │   ├── event-wedding.jpg     # Muhurtham Wedding (1000×750)
    │   ├── 1O3A0470.jpg          # Couple portrait (3:4 portrait, placeholder card)
    │   ├── 1O3A7926.jpg          # Bride portrait (3:4 portrait, placeholder card)
    │   ├── 1O3A0585.jpg          # Groom portrait (3:4 portrait, placeholder card)
    │   ├── family-bride-1.jpg    # RAVURI family portrait (3:4 portrait, placeholder card)
    │   ├── family-groom-1.jpg    # KOLLI family portrait (3:4 portrait, placeholder card)
    │   └── family-together.jpg   # Combined family portrait (3:4 portrait, placeholder card)
    └── music/
        ├── kalyani-ambient.mp3   # Synthesized Raag Kalyani ambient loop
        └── README.md
```

## Replacing Placeholder Portraits & Audio

To replace the six royal portrait placeholder cards (`1O3A0470.jpg`, `1O3A7926.jpg`, `1O3A0585.jpg`, `family-bride-1.jpg`, `family-groom-1.jpg`, `family-together.jpg`) with your real photographs:

1. Keep the **exact filenames** (case-sensitive — note uppercase `O` and `A` in `1O3A0470.jpg`, `1O3A7926.jpg`, `1O3A0585.jpg`).
2. Keep portrait (`3:4` or vertical) orientation so faces frame cleanly with `object-top`.
3. Overwrite the files inside `assets/images/`, commit, and push to `main` — GitHub Actions will redeploy automatically.

To use your own background music track, overwrite `assets/music/kalyani-ambient.mp3` and push to `main`.

## Local Preview

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080` in your browser.