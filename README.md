# Creative Frontend Portfolio

Creative portfolio built to showcase my projects—including **Moon E-Commerce** and **Weather Dashboard**—and front-end development skills through React, Tailwind CSS v4, interactive UI motion, custom Blender 3D visuals, and HUD hero interface.

## Project Links

* **YouTube Channel:** [@OwaisKhanFrontEnd-dev](https://www.youtube.com/@OwaisKhanFrontEnd-dev)
* **LinkedIn:** [Owais Khan](https://www.linkedin.com/in/owais-khan-ab3ab2436/)
* **Moon E-Commerce:** [Live Demo](https://owaiskhan-moon-e-commerce.netlify.app/)
* **Weather App:** [Live Demo](https://owaiskhan-weather-dashboard.netlify.app/)

## Tech

React, Tailwind CSS v4, Framer Motion, JavaScript (ES6+), Blender 3D, Figma-to-Code

## Features

* HUD hero interface with custom 3D and isometric visual layers
* Smooth section navigation (`Home`, `About`, `Skill`, `Projects`, `Lessons`, `Contact`)
* Responsive layouts across desktop, tablet, and mobile viewports
* Interactive skills showcase covering React, Tailwind CSS v4, Blender 3D pipelines, Framer Motion, and Figma-to-Code
* Sticky project cards highlighting Moon E-Commerce and Weather Dashboard
* Lessons Learned overview documenting real frontend and workflow takeaways
* Optimized WebP/PNG assets compressed to ~1.55 MB across 27 files

## Project Structure

```text
src/
├── assets/
│   ├── about assets/
│   ├── contact assets/
│   ├── Home assets/
│   ├── Projects assets/
│   └── skill assets/
│
├── Components/
│   ├── About/
│   │   └── About.jsx
│   │
│   ├── Contact/
│   │   └── Contact.jsx
│   │
│   ├── Home/
│   │   ├── Hero.jsx
│   │   └── Home.jsx
│   │
│   ├── Lesson/
│   │   ├── Lessons.jsx
│   │   └── LessonsOverview.jsx
│   │
│   ├── Projects/
│   │   ├── Projects.jsx
│   │   └── StickyProjectCard.jsx
│   │
│   ├── Share/
│   │   ├── Footer.jsx
│   │   └── Navbar.jsx
│   │
│   └── Skill/
│       └── Skill.jsx
│
├── App.jsx
├── index.css
└── main.jsx
```

## Folder Overview

**assets/**

Contains all optimized visual assets organized by section across the portfolio (~1.55 MB total across 27 files).

about assets/ — About section icons

contact assets/ — Contact section visuals

Home assets/ — Hero background, HUD, and isometric layers

Projects assets/ — Project showcase visuals

skill assets/ — Skill icons and 3D assets

**Home/**
Contains the homepage composition and hero section featuring the HUD and visual layers.

**About/**
Contains the About Me section about my background and frontend progression.

**Skill/**
Contains the Skills section showcasing my core tools and workflows.

**Projects/**
Contains the Projects section and sticky cards for the projects I built.

**Lesson/**
Contains the Lessons Learned section and overview of what I learned.

**Contact/**
Contains the Contact section for reaching me and connecting across links.

**Share/**
Contains shared layout components across the site, including Navbar.jsx and Footer.jsx.
