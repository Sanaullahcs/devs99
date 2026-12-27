# devs99

The website for Devs99, a software agency, built with Next.js 14 and the App Router.

## Pages

- Home
- About
- Services and service details
- Projects and project details
- Team and team details
- Pricing
- News and news details
- FAQ
- Contact

## Stack

- Next.js 14 (App Router), React
- Sass
- Swiper for sliders
- WOW.js, react-countup and react-scroll-trigger for motion

## Getting started

```bash
npm install
npm run dev      # dev server at http://localhost:3000
npm run build    # production build
npm start        # serve the production build
npm run lint     # lint
npm run sass     # compile Sass
```

## Structure

| Path | Purpose |
|:--|:--|
| `app` | Routes, one folder per page |
| `components/layout` | Header, footer and page shells |
| `components/sections` | Page sections |
| `components/elements`, `components/slider` | Small UI pieces and sliders |
| `public/assets` | Images, fonts and styles |
