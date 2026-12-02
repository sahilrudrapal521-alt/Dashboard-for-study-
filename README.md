# Admin Analytics Dashboard

A responsive, single-file admin dashboard template built with **HTML, Tailwind CSS and Chart.js**. No build step, no dependencies to install: open `index.html` in a browser and it works.

## Features

- **Responsive layout**: fixed sidebar on desktop, slide-in drawer with overlay on mobile
- **Stat cards**: Total Users, Total Revenue, Active Sessions, Bounce Rate, with month-over-month trend indicators
- **Revenue Overview**: smooth line chart with gradient fill and currency-formatted tooltips
- **Traffic Sources**: doughnut chart (Direct, Social, Referral, Organic) with a bottom legend
- **Recent Transactions**: table with avatars and colour-coded status badges (Completed, Pending, Cancelled)
- **Header tools**: search bar, notification bell, export button
- **Custom styling**: Inter font, custom brand colour palette, slim custom scrollbars

## Tech Stack

| Purpose | Library | Loaded from |
|---|---|---|
| Styling | [Tailwind CSS](https://tailwindcss.com) (Play CDN) | `cdn.tailwindcss.com` |
| Charts | [Chart.js](https://www.chartjs.org) | `cdn.jsdelivr.net` |
| Icons | [Phosphor Icons](https://phosphoricons.com) | `unpkg.com` |
| Font | [Inter](https://fonts.google.com/specimen/Inter) | Google Fonts |
| Placeholder images | [placehold.co](https://placehold.co) | `placehold.co` |

## Getting Started

1. Download or clone the project.
2. Open `index.html` in any modern browser.

An internet connection is required, since all libraries, fonts and placeholder avatars load from CDNs.

To serve it locally instead:

```bash
# Python
python -m http.server 8000

# or Node
npx serve .
```

Then visit `http://localhost:8000`.

## Project Structure

```
.
├── index.html   # Markup, styles, Tailwind config and chart scripts (all in one)
└── README.md
```

## Customization

### Brand colours
Edit the `tailwind.config` block in the `<head>`:

```js
colors: {
    brand: {
        50: '#eff6ff',
        500: '#3b82f6',
        600: '#2563eb',
        // ...
    }
}
```

### Stat cards and table
The numbers, percentages and transaction rows are hard-coded HTML. Edit them directly, or replace them with data from your backend or API.

### Charts
Both charts are configured at the bottom of `index.html`:

- **Revenue chart**: change `labels` and `data` in the `revenueChart` dataset.
- **Traffic chart**: change `labels`, `data` and `backgroundColor` in the `trafficChart` dataset.

### Sidebar navigation
Add or remove `<a>` items inside the `<aside id="sidebar">` block. The active item uses the `bg-brand-600 text-white` classes.

## Notes

- All data shown is **sample data** for demonstration purposes.
- Navigation links, the search box, the date range picker and the Export button are **UI placeholders** with no functionality wired up yet.
- The Tailwind Play CDN is intended for prototyping. For production, install Tailwind via its CLI or PostCSS and pin library versions (Chart.js and Phosphor Icons are currently loaded unpinned).

## Ideas for Next Steps

- Connect the charts and tables to a real API
- Make the date range selector functional
- Add real pages for Analytics, Audience, Transactions and Settings
- Implement CSV export
- Add dark mode

## License

Add your preferred license here (e.g. MIT).
