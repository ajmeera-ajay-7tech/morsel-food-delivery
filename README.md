# Morsel — Local Food Delivery App

A self-contained, responsive food delivery web application featuring neighborhood restaurant discovery, customizable menus, a slide-over cart & checkout flow, saved favorites, past orders with one-click reorder, and live animated order tracking.

## Features

- **Explore & Discovery**: Browse 6 neighborhood kitchens (*Spice Route Kitchen*, *Sora Ramen & Bao*, *Crust & Ember*, *Hearth Smash*, *Malabar Table*, and *Verde Bowls*) with embedded studio food photography, category chips, dish-level search, dietary (`Veg Options`), rating (`4.7+`), and delivery-time filters, plus sorting.
- **Address Switcher**: Choose between saved delivery addresses or add new ones directly from the header.
- **Customizable Menus**: Filter by section or vegetarian-only, inspect Veg/Non-Veg markers and bestseller tags, customize portion/spice variants, add-ons, and kitchen notes.
- **Cart & Checkout**: Free-delivery progress bar (over ₹599), promo codes (`MORSEL50`, `FIRST100`, `FREEDEL`), courier tip selector, contactless delivery & cutlery options, itemized bill summary (including platform fee & 5% GST), delivery speed picker, and payment method selection (`UPI`, `Card`, `Cash on Delivery`).
- **Live Order Tracking**: Animated SVG neighborhood map showing your courier moving from the kitchen to your door across 5 stages, with **Auto-sim: On/Off** and **Next status →** controls plus a post-delivery star rating widget.
- **Orders & Saved**: Reorder past meals in one click and save favorite kitchens locally (`localStorage`).
- **Automatic Light & Dark Mode**: Adapts automatically to your system color scheme.

## Run Locally

Just open `index.html` in any modern web browser (Chrome, Safari, Firefox, Edge). All food photography is embedded directly inside `index.html`.
*(An internet connection is needed once to load the Tailwind styling script.)*

## Deploy with GitHub Pages

1. Go to **Settings → Pages** in this repository.
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Select branch `main` and folder `/ (root)`, then click **Save**.
