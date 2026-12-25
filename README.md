# Mahmoud Mohamed: Portfolio

My personal portfolio website: projects, experience, skills and a contact form.

**Live:** https://portfolio-rust-kappa-76.vercel.app/

## Stack

- React 19 and React Router
- Vite 8
- Tailwind CSS 4
- Framer Motion
- EmailJS for the contact form
- Hosted on Vercel; every push to `main` is deployed

## Run it locally

You need Node.js 24 (see `.nvmrc`).

```bash
npm install
cp .env.example .env   # add your EmailJS keys to use the contact form
npm run dev
```

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the development server |
| `npm run build` | Builds the site into `dist/` |
| `npm run preview` | Serves the production build |
| `npm run lint` | Runs Oxlint |

## Where things are

- `src/data/portfolio.js`: all the site content, such as projects, experience and skills
- `src/components/`: layout, page sections and shared UI
- `src/pages/`: routed pages
- `cv/cv.html`: source of the PDF in `public/`
