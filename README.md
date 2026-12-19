# Personal Profile Card

A minimalist, responsive profile card for **Nagaraju Tadangi**, Software Engineer. Built with vanilla HTML, CSS, and JavaScript in a single file.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

## Features

- **Responsive layout** — a side-by-side profile header on desktop and a stacked layout on mobile, with automatic viewport fitting.
- **Light and dark themes** — a circular reveal from the theme toggle powered by the View Transitions API, with an instant fallback.
- **Custom accent colors** — choose between purple, blue, teal, and rose using a single palette button.
- **One-click email copying** — copy the contact email with a green checkmark confirmation toast.
- **Skill badges** — JavaScript, React, Python, FastAPI, and PostgreSQL.
- **Social links** — LinkedIn, GitHub, and portfolio, each opening in a new tab.
- **Accessible controls** — keyboard shortcuts, tooltips, focus indicators, and reduced-motion support.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| T | Toggle light and dark mode |
| V | Cycle through accent colors |
| Tab | Navigate between interactive controls |
| Enter / Space | Activate a focused button |

The theme shortcut also supports Cmd + T or Ctrl + T when the browser passes that key combination to the page.

## Getting started

Open [index.html](index.html) directly in a modern browser. No dependencies, installation, build step, or server is required.

You can also host the file on any static hosting service, including GitHub Pages, Vercel, or Netlify.

## Project structure

```text
.
├── index.html   # Profile markup, styles, icons, and interactions
└── README.md    # Project documentation
```

## Customization

Everything is contained in [index.html](index.html).

| To change | Edit |
| --- | --- |
| Name, role, and bio | The profile header and description markup |
| Profile image | The NT avatar placeholder |
| Skills and social links | The skill list and footer |
| Contact email | The Email button's data-tip attribute |
| Theme colors | The CSS custom properties in the :root and :root.dark selectors |
| Accent colors | The colors array in the JavaScript |

## Connect

- [LinkedIn](https://www.linkedin.com/in/tadingi/)
- [GitHub](https://github.com/nagraj05)
- [Portfolio](https://tadingi.vercel.app/)
- [Email](mailto:ntadingi5@gmail.com)
