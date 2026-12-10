# Arcade Portfolio · Aalia Badishan

I'm Aalia Badishan, a BSc (Hons) Software Engineering student at the University of Stirling, based in Sharjah, UAE. This is my personal portfolio, designed as an 8-bit arcade game rather than a traditional portfolio page.

The idea is that visitors explore my work the way they would play a game: they press start, choose a level and open each project like a game cartridge.

## Features

- **Start screen:** a short "Press Start" intro, shown once per visit.
- **Arcade cabinet portrait:** my photo sharpens from pixels into full resolution. Clicking the screen switches it to 8-bit mode.
- **Interactive character:** a pixel version of me walks across the page and jumps when clicked.
- **Level-select navigation:** the sections are About, Quests (projects), Inventory (skills), Save Point (education) and Continue? (contact).
- **Score and achievements:** visitors earn points and unlock achievements as they explore. The hi-score is saved.
- **Music and sound:** an original chiptune soundtrack and sound effects play by default and can be turned off with the ♪ button.
- **Hidden extra:** a cheat code, ↑ ↑ ↓ ↓ ← → ← → B A.

The site is fully responsive and respects the reduced-motion accessibility setting.

## Projects

Each project opens in a game-style window with a summary, my approach, the tools used and a diagram of how it works.

| Project | Description |
|---|---|
| A World Away | Exoplanet classification with AI, built with a team of five for NASA Space Apps 2025 |
| GENIX: Fighter Bot · MakeX 2023 | Our team robot for the MakeX Challenge, built to launch objects at an opposing robot (June 2023) |
| Lost and Unreleased | A website for exploring cancelled video games, designed and tested with users |
| Urban Infrastructure Failure Prediction | A machine learning model that helps prioritise city inspections |
| Sentiment Analysis Pipeline | A Python pipeline that tracks sentiment in a stream of text over time |
| University Management System | A Java project covering inheritance, trees, graphs, sorting and testing |
| Library Analytics Dashboard | A Java Swing desktop app for exploring a library catalogue and loans |
| Traffic Light Systems | Traffic light controllers modelled as Clojure statecharts |
| Kumie Store | A pastel e-commerce prototype for stationery and gift sets |
| Arduino Rover | A four-wheel robot with a servo-mounted ultrasonic sensor |

Where a result comes from an original report rather than being re-run for this site, the project page says so.

## Technology

The site is built with HTML, CSS and vanilla JavaScript in a single file, with no frameworks or build step. The pixel art, thumbnails and project diagrams are hand-made SVGs, and the music is generated in the browser with the Web Audio API.

```
index.html     the complete site
profile.png    portrait used in the arcade cabinet
assets/        thumbnails, diagrams, screenshots and photos
```

## Running locally

Open `index.html` in any modern browser. No installation is required.

To run it on a local server instead:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Deployment

The site is static and can be hosted on any static hosting service, such as [Netlify Drop](https://app.netlify.com/drop), GitHub Pages or Vercel.

## Notes

- Browsers only allow audio after the first click or key press, so the music begins once the visitor presses start.
- The score, hi-score and sound preference are stored only in the visitor's own browser. No data is collected.

## Contact

I am currently looking for a paid internship where I can contribute to real projects and develop my skills alongside experienced engineers. I'd be glad to hear from you.

- Email: aaliabadishan2@gmail.com
- LinkedIn: [linkedin.com/in/aalia-badishan-3b016a337](https://www.linkedin.com/in/aalia-badishan-3b016a337)

© 2026 Aalia Badishan
