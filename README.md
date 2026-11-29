# Professional IT Portfolio

Personal portfolio website for the **Parallel and Distributed Computing** additional class task,
Department of Software Engineering, University of Sindh, Jamshoro.

**Live site:** [https://YOUR-SITE.vercel.app](https://portfolio-five-rho-5j8elqj159.vercel.app/)
**Author:** Muhammad Hassan Shaikh

## About

A responsive, accessible portfolio built with plain HTML, CSS and JavaScript (no build step, no
dependencies). It presents my profile, education, skills, projects, a case study, experience,
certifications, CV and contact details.

## Features

- Responsive layout for desktop, tablet and mobile
- Mobile navigation menu, smooth scrolling and active-section highlighting
- Keyboard-friendly navigation, skip link, alt text and readable contrast
- Contact form that opens the visitor's email app (no backend, no secrets)

## Project structure

```
portfolio/
├── index.html
├── style.css
├── script.js
├── assets/      # profile photo and project screenshots
└── cv/          # CV PDF
```

## Run locally

1. Clone the repository:
   ```bash
   git clone https://github.com/hassan-shaikh-dev/portfolio.git
   cd portfolio
   ```
2. Open `index.html` in your browser, or start a local server:
   ```bash
   python -m http.server 8000
   ```
   then visit http://localhost:8000

## Deployment

Deployed on Vercel through GitHub integration (Import from Git). Framework preset: **Other**,
no build command, output directory: root (`./`). Every push to `main` redeploys automatically.

## Credits

- Fonts: Inter and JetBrains Mono via Google Fonts
- Layout and code written by me for this course activity

## License

For academic use.
