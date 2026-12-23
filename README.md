# Admin Dashboard

The front end of an online shop's admin dashboard: sales, products, users and orders, shown
as animated charts and searchable tables. I built it by following a tutorial, based on
[burakorkmez/react-admin-dashboard](https://github.com/burakorkmez/react-admin-dashboard), to
practise charts and layout in React.

**Live:** <https://03-admin-dashboard.vercel.app>

![The Overview page: four summary cards, a sales line chart and a pie chart of product categories, with a sidebar of seven pages](docs/images/overview.jpg)

All the data is made up and written into the components. There's no backend, so nothing you
change is saved.

## What's in it

Seven pages: Overview, Products, Users, Sales, Orders, Analytics and Settings. The product
table filters as you type, by name or category.

## Tech stack

- React 19 and React Router 7, built with Vite
- Recharts for the charts
- Framer Motion for the animation
- Tailwind CSS 3

## Run it

You need Node.js 20.19 or newer in the 20 series, or 22.12 or newer.

```bash
npm install
npm run dev
```

Then open the address Vite prints, usually http://localhost:5173.
