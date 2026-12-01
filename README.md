# VendorHub - Wedding Vendor Marketplace
Task WD-MAT-005 (Data Alcott Systems, Free Web Development Internship). Task link: https://www.freeinternships.in/blog/

Frontend-only marketplace to discover, compare and book wedding vendors. Built with HTML5, CSS3 and vanilla JavaScript. Data lives in JS arrays; bookings, reviews, favorites and accounts persist in localStorage.

## Features
Search and filters (category, location, price, rating, availability date), vendor profiles with packages, reviews and ratings, booking with date-conflict check and simulated payment, customer and vendor dashboards, login/register with roles, favorites, dark mode, responsive layout.

## Run locally
Open `index.html` in a browser (or use the VS Code Live Server extension).

## Deploy
Push to GitHub, then Netlify > Add new site > Import from Git. Leave the build command empty and set publish directory to `.`

## Structure
`index.html` listing, `vendor.html` detail + booking, `login.html`, `dashboard.html`, `css/style.css`, `js/data.js`, `js/app.js`
