# Amazon-Style Shopping Site (Learning Project)

A multi-page e-commerce web app that models the online shopping process end to end: browsing products, managing a cart, checking out, viewing orders, and tracking deliveries.

## Live demo
https://watij.github.io/javascript-amazon-project/amazon.html

## Screenshots
![Home page](screenshots/home.png)
![Checkout](screenshots/checkout.png)
![Checkout](screenshots/orders.png)
![Checkout](screenshots/tracking.png)

## Built with
HTML, CSS, JavaScript, JSON (product data), Jasmine (unit testing)

## Features
- Product listing loaded from a JSON data file
- Shopping cart with add, update, and remove
- Checkout page with an order summary
- Orders page and delivery tracking page
- Unit tests for core logic using Jasmine

## System design
The user journey is split across four pages, with data shared between them:

Browse products (`amazon.html`) → Cart and checkout (`checkout.html`) → Orders (`orders.html`) → Tracking (`tracking.html`)

Product data lives in `products.json`, separate from the interface code, so the catalogue can change without touching the page logic.

## What I learned
- Modelling a business process (browse, buy, track) as connected pages and data
- Keeping data (JSON) separate from presentation (HTML/CSS) and logic (JavaScript)
- Managing application state, such as keeping the cart consistent across pages
- Writing unit tests with Jasmine to check that core logic works
- Deploying a static site with GitHub Pages

## How to run locally
1. Clone the repository
2. Open it in VS Code and install the **Live Server** extension
3. Right-click `amazon.html` and choose **Open with Live Server**