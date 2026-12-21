# GameTrade — Gaming Marketplace

GameTrade is a college project that demonstrates a gaming marketplace website. It is built with **HTML, CSS, and vanilla JavaScript** and uses browser `localStorage` to save demo data.

> **Project status:** Front-end demonstration only. It is not a production marketplace and is not affiliated with Eldorado.gg.

## Features

### Public website
- Responsive homepage with gaming categories and featured listings
- Marketplace with search, game/category filters, and price sorting
- Individual listing detail pages
- Shopping cart with quantity and removal controls
- Demo registration and sign-in forms

### Admin dashboard
- View counts for listings, demo orders, and registered demo users
- Create, edit, and delete marketplace listings
- Review demo orders and change their status
- View and remove demo users
- Export marketplace data as a JSON backup
- Restore the original sample listings
- Clear demo orders and registered users

## Project files

| File | Purpose |
|---|---|
| `index.html` | Homepage |
| `marketplace.html` | Marketplace, search, and filters |
| `product.html` | Listing details |
| `cart.html` | Shopping cart and demo checkout |
| `login.html` | Demo sign-in page |
| `register.html` | Demo registration page |
| `admin.html` | Admin dashboard |
| `styles.css` | Shared styling and responsive layout |
| `app.js` | Public website functionality and demo data |
| `admin.js` | Admin dashboard functionality |
| `README.md` | Project documentation |

## Requirements

- A modern web browser (Chrome, Firefox, Edge, or similar)
- Visual Studio Code (recommended)
- Live Server extension for Visual Studio Code (recommended)

No package installation or build step is required.

## How to run

1. Download and extract the GameTrade project ZIP.
2. Open the extracted `GameTrade` folder in Visual Studio Code.
3. Install the **Live Server** extension if it is not already installed.
4. Right-click `index.html` and select **Open with Live Server**.
5. Open the admin dashboard at `http://127.0.0.1:5500/admin.html` (the port may differ if Live Server chooses another one).

You can also open `index.html` directly in a browser, but using Live Server is recommended.

## How to use the admin dashboard

1. Start the website using Live Server.
2. Open `admin.html`.
3. Select the **Listings** tab to add, edit, or delete sample listings.
4. Select **Orders** to review demo checkouts and change order statuses.
5. Select **Users** to view or remove demo registrations.
6. Select **Settings** to export a JSON backup, restore sample listings, or clear demo orders and users.

## Demo data and storage

The project uses browser `localStorage`:
- `gt_products` stores marketplace listings.
- `gt_cart` stores the shopping cart.
- `gt_users` stores demo registrations.
- `gt_orders` stores demo checkout records.
- `gt_demo_user` stores a demo user session/profile value.

Data is saved in the browser and browser profile where the project is being used. It is not shared between different devices or browsers. Clearing browser site data may remove it.

## Important limitations

- There is no real backend or database.
- Login and registration are demonstrations, not secure authentication.
- Admin access is **not protected by a secure admin login or role system**. Anyone who can open the admin page in the same browser context may be able to use its controls.
- Checkout does not collect payment or create a real transaction.
- Listings, sellers, ratings, and prices are fictional sample data.
- Do not enter real passwords, payment details, or personal information.

For a production version, add a server-side backend, a database such as MySQL, secure password hashing, session-based authentication, server-side admin authorization, input validation, and a trusted payment provider.

## Technologies used

- HTML5
- CSS3
- JavaScript (vanilla)
- Browser `localStorage`

## Academic project note

GameTrade is an independently branded educational prototype inspired by common gaming marketplace layouts and features. It does not use Eldorado.gg branding, claim affiliation with Eldorado.gg, or offer real gaming goods or services.
