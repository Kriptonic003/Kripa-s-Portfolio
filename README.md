# Kripa E Mathew — Portfolio

Personal portfolio site for **Kripa E Mathew**, an AI-focused engineer based in Kerala, India. The site showcases projects, skills, experience, and achievements across LLMs, RAG, LangChain, and intelligent web experiences.

## Features

- **Single-page layout** with smooth scrolling navigation
- **Dark / light theme** toggle with system-preference detection
- **Animated sections** using Intersection Observer reveal effects
- **Filterable skills panel** grouped by frontend, backend, AI, and tools
- **Project showcase** highlighting Mediscan, Foresight, Parkinson’s detection, and Minutely
- **Experience timeline** and certificates / achievements grid
- **Contact form** powered by [EmailJS](https://www.emailjs.com/) (frontend-only, no backend required)
- **Responsive design** with mobile navigation menu
- **Accessible** skip link, ARIA labels, and keyboard-friendly controls

## Tech Stack

| Layer | Technologies |
|-------|--------------|
| Markup & styling | HTML5, CSS3 (custom properties, Grid, Flexbox) |
| Interactivity | Vanilla JavaScript |
| Fonts | [Syne](https://fonts.google.com/specimen/Syne), [Inter](https://fonts.google.com/specimen/Inter) via Google Fonts |
| Contact | EmailJS Browser SDK |

No build step, framework, or package manager is required.

## Project Structure

```
.
├── index.html                    # Full site (HTML, CSS, and JS)
├── my_pic.png                    # Profile photo
├── Kripa E Mathew (resume).pdf   # Downloadable resume
└── README.md
```

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, or Edge)
- Optional: a local static file server for the best development experience

### Run locally

**Option 1 — Open directly**

Double-click `index.html` or open it in your browser.

**Option 2 — Local server (recommended)**

Using Python:

```bash
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

Using Node.js (npx):

```bash
npx serve .
```

### Contact form setup

The contact form uses EmailJS. To use your own account:

1. Create a service, template, and public key at [emailjs.com](https://www.emailjs.com/).
2. Update the `emailjs.init()` public key and `emailjs.sendForm()` service/template IDs near the bottom of `index.html`.

## Deployment

This is a static site and can be deployed to:

- [GitHub Pages](https://pages.github.com/)
- [Netlify](https://www.netlify.com/)
- [Vercel](https://vercel.com/)
- Any static hosting provider

For GitHub Pages, push the repository and enable Pages from the default branch with `/ (root)` as the source.

## Sections

| Section | Description |
|---------|-------------|
| Home | Hero intro, profile photo, and quick links |
| About | Background, stats, and profile highlights |
| Skills | Filterable technical stack with progress meters |
| Projects | Featured AI and full-stack work |
| Experience | Internships and professional timeline |
| Achievements | Hackathons, competitions, and certifications |
| Contact | Social links and message form |

## Links

- **GitHub:** [github.com/Kriptonic003](https://github.com/Kriptonic003)
- **LinkedIn:** [linkedin.com/in/kripa-e-mathew-a24905255](https://www.linkedin.com/in/kripa-e-mathew-a24905255)
- **LeetCode:** [leetcode.com/u/kripa_2020](https://leetcode.com/u/kripa_2020/)

## License

This project is personal portfolio work. Feel free to use it as inspiration, but please do not copy the content verbatim without permission.

---

© 2026 Kripa E Mathew · Crafted with AI, code, and care.
