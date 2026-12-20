# THE-VELVORA

### Fashion E-Commerce Website

THE-VELVORA is a responsive fashion e-commerce website focused on women's clothing, accessories, and jewelry. Built entirely with HTML5, CSS3, and Vanilla JavaScript, the project provides a complete front-end shopping experience without requiring a backend server.

The store features **96 products across 4 collections**, with interactive shopping functionality, product pages, filtering, and a personalized wishlist.

## Features

- **Product Catalog** — 96 products organized into four collections.
- **Product Details** — Individual product pages with image galleries, color selection, size selection, and quantity controls.
- **Shopping Cart** — Add, remove, update quantities, and undo item removal.
- **Wishlist** — Save favorite products for later.
- **Search & Filtering** — Search by product name, color, or type; filter by category, price, and discounts.
- **Sorting** — Organize products according to available sorting options.
- **Persistent Storage** — Cart and wishlist data are saved using browser Local Storage.
- **Responsive Design** — Optimized for desktop, tablet, and mobile devices.
- **Contact Form** — Validates user input and prepares an email message.
- **Order by Message** — Transfer cart contents directly into the contact form.

## Collections

| Collection | Products |
|---|---:|
| Winter Collection | 24 |
| Summer Collection | 24 |
| Accessories | 24 |
| Jewelry | 24 |
| **Total** | **96** |

## Pages

- `index.html` — Homepage with featured collections, new arrivals, best sellers, and promotional sections.
- `wint.html` — Winter Collection.
- `sum.html` — Summer Collection.
- `acs.html` — Accessories.
- `jew.html` — Jewelry.
- `search.html` — Searchable product catalog.
- `cart.html` — Shopping cart.
- `wishlist.html` — Saved products.
- `cont.html` — Contact form.
- Individual product pages — Detailed product information and selection options.

## Technologies Used

- HTML5
- CSS3
- JavaScript (Vanilla JS)
- Local Storage API
- Font Awesome

## Project Structure

```text
THE-VELVORA/
│
├── index.html
├── search.html
├── cart.html
├── wishlist.html
├── cont.html
├── wint.html
├── sum.html
├── acs.html
├── jew.html
│
├── js/
│   ├── config.js
│   ├── products.js
│   ├── store.js
│   ├── ui.js
│   ├── home.js
│   ├── catalog.js
│   ├── product.js
│   ├── cart.js
│   ├── wishlist.js
│   ├── contact.js
│   └── added.js
│
├── img/
│
├── style.css
├── catalog.css
├── b1.css
├── shop.css
├── contact.css
├── message.css
│
└── font.ttf
```

## Getting Started

No installation or backend setup is required.

1. Clone the repository:

```bash
git clone https://github.com/mariam-pipia/THE-VELVORA.git
```

2. Open the project folder.
3. Open `index.html` in your browser.

## Data Storage

The website uses browser Local Storage to preserve shopping data:

- `velvora_cart` — Shopping cart items.
- `velvora_wishlist` — Wishlist items.

This means saved data remains available after refreshing the page in the same browser.

## Current Limitations

THE-VELVORA is currently a front-end project. The following features require additional backend integration:

- Online payment processing.
- Server-side contact form submission.
- User registration and authentication.
- Inventory management.
- Real sales analytics and order processing.

## Future Improvements

- Backend and database integration.
- Secure user authentication.
- Payment gateway integration.
- Order management system.
- Administrative dashboard.

## Author

**Mariam Pipia**

Aspiring Full-Stack Developer

[GitHub Profile](https://github.com/mariam-pipia)

---

*THE-VELVORA — Fashion meets elegance.*
