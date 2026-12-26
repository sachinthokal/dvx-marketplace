<div align="center">

# DEVOPSVAULTX MARKETPLACE

**Software & Apps · Custom Websites · PDFs & Cheatsheets · DevOps Support**

[![Live Storefront](https://img.shields.io/badge/Live-marketplace.devopsvaultx.com-10b981?style=for-the-badge)](https://marketplace.devopsvaultx.com/)
[![Website](https://img.shields.io/badge/Website-devopsvaultx.com-06b6d4?style=for-the-badge)](https://devopsvaultx.com/)

</div>

---

## What We Offer

| Category | What You Get |
| :--- | :--- |
| **Software & Apps** | Ready-to-use desktop and business applications |
| **Custom Websites** | Fast, responsive websites tailored to your brand |
| **PDFs & Cheatsheets** | Clear engineering notes and quick-reference guides |
| **DevOps Support** | Hands-on cloud, CI/CD, and server setup help |

---

## Add a New Product (`data/products.json`)

Copy this JSON object into the `"products"` array in [`data/products.json`](data/products.json):

```json
{
  "id": "my-new-product",
  "title": "My New Product",
  "category": "Software & Tools",
  "badge": "New",
  "createdAt": "2026-12-26",
  "description": "Clear 1-2 line summary of what this product or service does.",
  "price": "₹999",
  "billing": "One-time",
  "features": [
    "Key feature one",
    "Key feature two",
    "Key feature three"
  ]
}
```

> **Supported categories:** `Business & Retail`, `Software & Tools`, `Websites`, `PDF & Notes`, `Cheatsheets`, `Digital Products`, `DevOps Support`

---

## Product Details Template (For Users / Sellers)

Share these fields with anyone submitting a product, then convert to the JSON above:

```json
{
  "id": "product-slug-lowercase",
  "title": "Product Name",
  "category": "Software & Tools",
  "badge": "New",
  "createdAt": "YYYY-MM-DD",
  "description": "Short 1-2 line description of the product.",
  "price": "₹999",
  "billing": "One-time",
  "features": [
    "Feature 1",
    "Feature 2",
    "Feature 3"
  ],
  "plans": [
    {
      "code": "STANDARD",
      "name": "1 Year",
      "price": "₹999",
      "note": "365 Days • Standard access",
      "popular": true
    }
  ]
}
```

*(Remove `"plans"` if the product has a single fixed price.)*

---

## Documentation

| Guide | Description |
| :--- | :--- |
| [Catalog & Manifests](docs/CATALOG.md) | Store config, product fields, and `releases/` manifest rules |
| [Setup & Deployment](docs/SETUP.md) | Local preview (`app.py`), `dist/` build, CI/CD, and DNS setup |
| [Security Policy](SECURITY.md) | Vulnerability reporting policy |
| [License](LICENSE) | All rights reserved — proprietary license |
