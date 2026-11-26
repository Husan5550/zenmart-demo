# Zenmart learning demo

A static HTML, CSS and JavaScript shopping demo inspired by the Zenmart Pixso design. It has no backend and does not collect payment.

## Run locally

From this folder, start a local static server:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000> in your browser. Serving over localhost enables the browser's Web Crypto API for the demo sign-in and registration flow.

## Demo features

- Home, catalog, product details, cart, checkout and order confirmation pages
- About, contact, sign-in, registration and account pages
- Search, category and brand links, sorting and working pagination
- Cart, demo account and sample order saved in browser `localStorage`
- Contact and newsletter forms show local confirmation only
- Checkout accepts a sample order; it does not charge or transmit payment details

The electronics catalog uses local product and hero images so the reference layout remains visible offline. Other demo sections may load optional photography from Unsplash. If an image is unavailable, product cards use a built-in visual fallback.

This is a learning project. Local browser storage is not a secure account or order system. Do not use a real password or personal data.
