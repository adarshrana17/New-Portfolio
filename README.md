# Adarsh Rana — Full Stack Developer Portfolio

A modern, responsive personal portfolio built with **React 19**, **Vite**, **Tailwind CSS v4**, **Framer Motion**, **GSAP**, and **EmailJS**. Showcases full-stack engineering work, Generative AI / RAG projects, professional experience, technical skills, education, and direct contact capabilities.

---

## Tech Stack

- **Framework**: React 19 + Vite 8
- **Styling**: Tailwind CSS v4 (`@tailwindcss/vite`) with dark & light theme support
- **Animations**: GSAP (interactive desktop project slide deck) & Framer Motion (navigation transitions)
- **Icons & Typography**: Lucide React, *Plus Jakarta Sans*, and *JetBrains Mono*
- **Contact Form**: EmailJS (`@emailjs/browser`)

---

## Features

- **Responsive Navigation & Scroll Spy**: Collapsible desktop sidebar (`Sidebar.jsx`) and mobile drawer (`MobileNavigation.jsx`) with active section tracking in `MainLayout.jsx`.
- **Dark / Light Theme Toggle**: Persisted via `localStorage` (`portfolio-theme`) with system color-scheme fallback.
- **Home & About Sections**: Animated stat counters (`HomeSection.jsx`), resume download/preview (`/resume.pdf`), and engineering focus areas (`AboutSection.jsx`).
- **Work Experience Timeline**: Structured career timeline (`ExperienceSection.jsx`, `ExperienceCard.jsx`).
- **Interactive Project Showcase**: GSAP-powered project slide deck on desktop (`>= 1024px`) with wheel/button/swipe navigation (`ProjectsSection.jsx`).
- **Categorized Skills Matrix**: Organized across *Frontend Architecture*, *Backend & APIs*, *Generative AI & RAG*, *Databases & Storage*, *Tools & Workflows*, and *Currently Learning & Exploring* (`SkillsSection.jsx`, `SkillCard.jsx`).
- **Education & Contact**: Academic background (`EducationSection.jsx`) and an EmailJS-backed contact form with one-click email copy (`ContactSection.jsx`).

---

## Quick Start

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build production bundle
npm run build

# Preview production build
npm run preview

# Run ESLint
npm run lint
```

---

## Environment Variables (Contact Form)

The contact form in `src/components/ContactSection.jsx` uses EmailJS. Create a `.env` file in the project root with:

```env
VITE_EMAILJS_SERVICE_ID=your_service_id
VITE_EMAILJS_TEMPLATE_ID=your_template_id
VITE_EMAILJS_PUBLIC_KEY=your_public_key
```

---

## Assets & Media

Static assets are served from `public/`:

- `public/resume.pdf` — Resume PDF linked in the sidebar, mobile drawer, and hero section.
- `public/images/` — Profile and logo images (`Profile4.png`, `logo.png`, etc.) referenced in `src/data/portfolioData.js` and `index.html`.
- `public/og-banner.png` & `public/favicon.svg` — Open Graph banner and icon metadata.

---

## Project Structure

```text
New-Portfolio/
├── public/
│   ├── images/                     # Profile photos and brand logos
│   ├── favicon.svg
│   ├── icons.svg
│   ├── og-banner.png
│   └── resume.pdf
├── src/
│   ├── assets/                     # Bundled static assets
│   ├── components/
│   │   ├── ARLogo.jsx              # Brand monogram/logo component
│   │   ├── AboutSection.jsx        # Bio, engineering highlights, and profile image
│   │   ├── CertificationsSection.jsx
│   │   ├── ContactSection.jsx      # EmailJS form, copy-to-clipboard, and social links
│   │   ├── EducationSection.jsx    # MCA & BCA academic timeline
│   │   ├── ExperienceCard.jsx      # Individual experience timeline item
│   │   ├── ExperienceSection.jsx   # Work experience section
│   │   ├── Footer.jsx              # Footer section
│   │   ├── HomeSection.jsx         # Hero section with animated counters & CTAs
│   │   ├── Icons.jsx               # Custom SVG social icons
│   │   ├── MainLayout.jsx          # Scroll spy, theme state, and back-to-top button
│   │   ├── MobileNavigation.jsx    # Mobile top bar and navigation drawer
│   │   ├── ProjectCard.jsx         # Project card presentation
│   │   ├── ProjectsSection.jsx     # Interactive GSAP project showcase
│   │   ├── SectionHeading.jsx      # Shared section header component
│   │   ├── Sidebar.jsx             # Collapsible desktop navigation sidebar
│   │   ├── SkillCard.jsx           # Skill badge with icon and proficiency tag
│   │   ├── SkillsSection.jsx       # Categorized skills matrix
│   │   └── SocialLinks.jsx         # Social profile link buttons
│   ├── data/
│   │   └── portfolioData.js        # Centralized personal, experience, project, skills & education data
│   ├── App.css
│   ├── App.jsx                     # Root composition of all portfolio sections
│   ├── index.css                   # Tailwind CSS v4 import, patterns, and theme styles
│   └── main.jsx                    # React entry point
├── eslint.config.js
├── index.html                      # Meta tags, Open Graph config, and Google Fonts
├── package.json
└── vite.config.js                  # Vite configuration with React & Tailwind CSS plugins
```

---

## Customizing Content

All portfolio content—including `personalInfo`, `experienceData`, `projectsData`, `skillsData`, `educationData`, and `navItems`—is centralized in [`src/data/portfolioData.js`](src/data/portfolioData.js).
