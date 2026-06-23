# BarberCRM

A lightweight, offline-first Customer Relationship Management system built for barbershops. Runs entirely in the browser — no server, no database, no installation required.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![HTML](https://img.shields.io/badge/built%20with-HTML%20%2F%20CSS%20%2F%20JS-gold)

---

## Features

- **Dashboard** — daily stats (appointments, revenue, next client), 7-day bar chart, and most popular services
- **Appointments** — create, edit, delete, and filter appointments by date, barber, and status
- **Pricing** — manage a full service menu with name, price, duration, and description
- **Customers** — auto-built customer profiles aggregated from appointment history (visits, total spend, last visit)
- **Settings** — configure shop name, phone number, barber roster (up to 6), and working hours
- **Offline storage** — all data persists in `localStorage`; nothing leaves the browser
- **RTL support** — fully right-to-left layout for Hebrew

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Markup | HTML5 |
| Styling | CSS3 (custom properties, grid, flexbox) |
| Logic | Vanilla JavaScript (ES6+) |
| Storage | `localStorage` |
| Icons | Font Awesome 6 |
| Font | Heebo (Google Fonts) |

## Getting Started

No build step. Just open the file.

```bash
git clone https://github.com/YOUR_USERNAME/barber-crm.git
cd barber-crm
# Open index.html in any modern browser
```

Or download the ZIP and open `index.html` directly.

## Usage

1. **First launch** — sample data (services, barbers, and today's appointments) is loaded automatically so you can explore right away.
2. **Add an appointment** — click **"תור חדש"** (New Appointment) from any page.
3. **Manage services** — navigate to **מחירון** (Pricing) and add or edit services.
4. **Configure barbers** — go to **הגדרות** (Settings) → Barbers section.
5. **Reset all data** — Settings → Danger Zone → Delete all data.

## Project Structure

```
barber-crm/
└── index.html   # Complete self-contained application
```

## Browser Support

Any modern browser with `localStorage` support:

- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+

## License

MIT © 2024 — see [LICENSE](LICENSE) for details.
