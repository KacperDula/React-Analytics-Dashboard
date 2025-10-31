# React Dashboard

A responsive analytics dashboard built with React, Bootstrap, and modern charting libraries. It showcases a modular layout, reusable UI patterns, and live-updating visualizations that can be backed by a lightweight JSON API.

## Features
- Dashboard shell with header, sidebar navigation, sticky footer, and back-to-top control.
- KPI cards, recent sales tables, top selling products, and activity feeds powered by a mock API.
- Interactive charts implemented with ApexCharts (area trends) and Apache ECharts (doughnut traffic split).
- Built-in filters for cards and widgets to easily toggle between reporting intervals.
- Componentized styling with scoped CSS modules for each widget and layout element.

## Tech Stack
- React 18 with `react-scripts`
- Bootstrap 5, Bootstrap Icons, Boxicons, Remix Icon set
- `react-apexcharts` and `echarts` for visualizations
- `json-server` as a local data source during development

## Getting Started

### Prerequisites
- Node.js 16+ (recommended) and npm
- Access to run two local terminals or background processes

### Installation
```bash
npm install
```

### Run the local API
Use `json-server` to expose the mock data stored in `api/info.json`:
```bash
npx json-server --watch api/info.json --port 4000
```
This serves endpoints such as `http://localhost:4000/cards`, `recentactivity`, `recentsales`, and `topselling`, which the React app consumes.

### Start the React app
In a separate terminal:
```bash
npm start
```
The development server runs on `http://localhost:3000/` with hot reloading enabled.

## Available Scripts
- `npm start` – Launch the React development server.
- `npm test` – Run Jest and React Testing Library suites.
- `npm run build` – Produce an optimized production build in `build/`.
- `npm run eject` – Eject the configuration (irreversible).

## Project Structure
```
React Dashboard/
├── api/
│   └── info.json          # Mock API data (cards, sales, news, etc.)
├── public/
├── src/
│   ├── components/        # Dashboard widgets, layout, and shared UI
│   ├── data/
│   │   └── navitem.js     # Navigation metadata
│   ├── App.js
│   ├── App.css
│   └── index.js
└── package.json
```

## Customizing the Data
- Update `api/info.json` to change KPI values, sales records, or news stories.
- Modify chart series inside `src/components/ReportCharts.jsx` and `WebTrafficChart.jsx` to reflect your own metrics.
- Navigation links can be adjusted via `src/data/navitem.js`.

## Deployment
Create a production build before deploying to hosting providers or GitHub Pages:
```bash
npm run build
```
Upload the `build/` directory to your preferred static hosting service. If you plan to deploy via GitHub Pages, install and configure `gh-pages` (already listed in `devDependencies`) or integrate with GitHub Actions.

## License
No license has been declared yet. Add one (for example, MIT or Apache-2.0) before distributing or making the repository public.
