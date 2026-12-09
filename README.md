# Beauty Management System

A static beauty-salon website and admin panel built with only HTML, CSS and JavaScript. No build step and no backend. Data is stored in the browser's `localStorage`.

## Pages
| File | Purpose |
|---|---|
| `index.html` | Home: hero, popular prices, service categories |
| `services.html` | Full service list with descriptions, durations, prices and category filter |
| `about.html` | Studio story, values and team |
| `contact.html` | Address, phone, email, hours and message form |
| `appointment.html` | Online booking form (saves to the admin panel) |
| `admin.html` | Staff panel: dashboard, appointments, customers, services, staff, inventory |

## Customise
Edit the business name, phone, email, address, opening hours and time slots at the top of `js/data.js`. Service descriptions are in the same file.

## Run locally
Open `index.html` in a browser.

## Deploy on GitHub Pages
```bash
git init
git add .
git commit -m "Beauty Management System"
git branch -M main
git remote add origin https://github.com/<your-username>/beauty-management-system.git
git push -u origin main
```
Then go to **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.

## Note on data
Bookings are saved in the visitor's own browser, so the admin panel only shows bookings made in the same browser. For real shared bookings, connect a backend such as Firebase or Supabase.
