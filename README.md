# VEST — Locker Rental Website Prototype (Front-End)

VEST is a multi-page front-end prototype for renting storage lockers in different city locations. The project demonstrates a complete user flow from browsing locker options to selecting duration, calculating cost, validating payment/login forms, and viewing locations on embedded maps.

## Highlights
- Responsive multi-page website with a consistent navbar and layout
- Pricing flow: **Rent Locker → duration selection (modal) → total cost calculation → redirect to payment**
- Payment form with **dynamic total amount** + client-side validation (card number, expiry date, CVV)
- Login & sign-up page with basic input validation + demo session state using `localStorage`
- Locations page with **Google Maps embeds** for multiple locker points
- Contact page includes a **FAQ accordion** and contact section UI

## Pages
- `index.html` — Landing page (hero + rotating slogans + feature cards)
- `katalog.html` — Price list / catalog (locker cards + rental modal + total price)
- `payment.html` — Payment form (amount calculation + validation)
- `login.html` — Log in & sign up (validation + localStorage flags)
- `location.html` — Locations (embedded Google Maps)
- `contact.html` — FAQ + contact UI

## Tech Stack
- HTML5
- CSS3
- Bootstrap 5
- JavaScript (DOM manipulation, modal flow, validation, localStorage)
- Google Maps Embed
- Font Awesome (icons)

## Project Structure
VEST/
├─ index.html
├─ katalog.html
├─ payment.html
├─ login.html
├─ location.html
├─ contact.html
└─ img/


## Run Locally
1. Download or clone the repository.
2. Open `VEST/index.html` in your browser.

**Recommended:** use a local server (e.g., VS Code Live Server) for a smoother experience.

## Deployment (GitHub Pages)
GitHub Pages serves from the repository root (or `/docs`).  
Your site files are currently inside the `VEST/` folder, so choose one option:

### Option A — Move to root (simplest)
Move everything inside `VEST/` to the repository root:
- `index.html`, `katalog.html`, `payment.html`, `login.html`, `location.html`, `contact.html`, `img/`

Then enable:
- Settings → Pages → Deploy from Branch → `/ (root)`

### Option B — Use `/docs` (clean)
Rename `VEST/` to `docs/` and enable:
- Settings → Pages → Deploy from Branch → `/docs`

## Notes
- This is a **front-end prototype**. There is no real authentication or payment gateway integration.
- Payment/login data is validated client-side and some values are saved in `localStorage` for demo purposes.

## License
For educational/portfolio use.
