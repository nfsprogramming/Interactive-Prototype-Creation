# QuickBite — Interactive Canteen Prototype

A mobile-first clickable web prototype for **QuickBite**, a campus canteen ordering app designed to let students browse the menu, customize quantities, pick a pickup slot, simulate payment, and track order readiness without waiting in line.

## Features

- **Demo Login (`login`)**: Email and password fields with instant demo sign-in (no credentials required).
- **Menu & Filtering (`menu`)**:
  - Live text search across menu items.
  - Category filter chips (`All`, `Meals`, `Snacks`, `Drinks`).
  - Quick-add buttons with toast notifications (`aria-live="polite"`).
  - Preloaded items: *Veg Thali* (₹80), *Masala Dosa* (₹50), *Samosa (2 pc)* (₹30), and *Cold Coffee* (₹40).
- **Item Detail (`item`)**: Full-width item card with description, estimated preparation time, quantity stepper (`−` / `+`), and dynamic subtotal button.
- **Cart & Pickup Slot (`cart`)**: Item list with per-item removal, pickup time selector (`ASAP`, `12:30`, `1:00`, `1:30`), live total calculation, and empty-cart state.
- **Payment Simulation (`payment`)**: Payment method selection (`UPI`, `Debit / Credit card`, `Pay at counter`) with simulated processing feedback.
- **Live Order Tracker (`status`)**: Displays token `A-42`, selected pickup time, and a 4-stage progress tracker (`Order placed` → `Preparing` → `Ready for pickup` → `Collected`) that auto-advances every 2.5 seconds until ready, followed by manual collection confirmation.
- **Responsive & Accessible UI**: Constrained `375×760` mobile viewport frame, directional slide transitions, keyboard-accessible item cards, and `prefers-reduced-motion` support.

## Tech Stack

- **HTML5** — Single-file document structure (`prototype.html`)
- **CSS3** — Flexbox/Grid layout, keyframe animations, reduced-motion media query
- **JavaScript (ES6)** — Client-side view router, in-memory cart/order state, and timer-driven order progression
- **Dependencies** — None (zero-dependency vanilla web prototype)

## Prerequisites

- Any modern web browser (Google Chrome, Microsoft Edge, Firefox, or Safari).
- *(Optional)* Python 3 or Node.js if you prefer serving over `localhost` instead of opening the file directly.

## Installation & Usage

### Option 1: Open Directly
1. Clone or download the repository:
   ```bash
   git clone https://github.com/nfsprogramming/Interactive-Prototype-Creation.git
   cd Interactive-Prototype-Creation
   ```
2. Open [`prototype.html`](prototype.html) directly in your browser.

### Option 2: Serve Locally
```bash
python -m http.server 8000
```
Then open `http://localhost:8000/prototype.html`.

### Navigation Flow
`Log in` → `Menu` → `Item Detail` → `Cart` → `Payment` → `Order Status` → `Menu`  
Use the bottom navigation bar to switch between **Menu**, **Cart**, and **Orders** at any time.

## Screenshots

| Login | Menu | Item Detail |
| :---: | :---: | :---: |
| ![Login](screenshots/01_login.png) | ![Menu](screenshots/02_menu.png) | ![Item Detail](screenshots/03_item.png) |

| Cart | Payment | Order Status |
| :---: | :---: | :---: |
| ![Cart](screenshots/04_cart.png) | ![Payment](screenshots/05_payment.png) | ![Order Status](screenshots/06_status.png) |

## Project Structure

```text
.
├── prototype.html           # Self-contained interactive prototype (HTML/CSS/JS)
├── Prototype_Document.docx  # Prototype specification and navigation documentation
├── User_Testing_Kit.docx    # 5-participant moderated usability testing script & sheet
├── screenshots/             # Screen captures of all 6 prototype views
│   ├── 01_login.png
│   ├── 02_menu.png
│   ├── 03_item.png
│   ├── 04_cart.png
│   ├── 05_payment.png
│   └── 06_status.png
├── LICENSE                  # MIT License
├── .gitignore               # Git ignore rules
└── README.md                # Project documentation
```

## Testing & Documentation

- **Usability Testing**: See [`User_Testing_Kit.docx`](User_Testing_Kit.docx) for the 4-task think-aloud testing protocol and participant scoring sheet.
- **Prototype Specification**: See [`Prototype_Document.docx`](Prototype_Document.docx) for the wireframe-to-prototype mapping and screen flow notes.

## Releases

Pre-packaged release archives and SHA-256 checksums are published on the [GitHub Releases](https://github.com/nfsprogramming/Interactive-Prototype-Creation/releases) page.

## Limitations

- **Demo-only**: No real backend, authentication, database persistence, or payment gateway integration; refreshing the page resets cart and order state.
- **Static catalog**: Menu items and token number (`A-42`) are hardcoded in `prototype.html`.

## Contributing

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-change`).
3. Commit your changes and open a Pull Request.

## License

This project is licensed under the [MIT License](LICENSE).
