# 📦 StockEase — Inventory Management App

A clean, professional, and fully client-side **Inventory Management Web App** built with pure HTML, CSS, and JavaScript. No backend, no database, no dependencies — just open the file and start managing your inventory!

> 🔗 **Live Demo:** Simply open `index.html` in any modern browser.

---

## ✨ Features

| Feature | Details |
|---|---|
| ➕ **Add Products** | Add products with Name, Category, Quantity & Price |
| ✏️ **Edit Products** | Update any product's details via a smooth modal |
| 🗑️ **Delete Products** | Remove products with a confirmation dialog |
| 🔍 **Search** | Instantly search products by name |
| ↕️ **Sort** | Sort by Name (A–Z / Z–A) or Price (Low–High / High–Low) |
| ☰ **Table View** | Classic row-based inventory table |
| ⊞ **Card View** | Visual card grid — toggle between views |
| 📂 **Categories** | Predefined categories + custom "Other" option |
| ₹ **Indian Rupee** | Prices formatted with ₹ and Indian numbering |
| 💾 **LocalStorage** | All data persists in the browser — no server needed |
| 🔔 **Toast Alerts** | Live notifications for Add, Edit & Delete actions |
| ✅ **Form Validation** | Real-time error highlighting on all fields |

---

## 🚀 Getting Started

### Option 1 — Open Directly
1. Clone or download this repository.
2. Double-click `index.html`.
3. It opens in your default browser — you're done!

### Option 2 — Clone via Git
```bash
git clone https://github.com/ksachin95/stokease.git
cd stokease
# Open index.html in your browser
start index.html      # Windows
open index.html       # macOS
xdg-open index.html   # Linux
```

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| **HTML5** | Semantic structure & accessibility (ARIA) |
| **CSS3** | Vanilla CSS — design tokens, animations, responsive layout |
| **JavaScript (ES6+)** | App logic, DOM manipulation, localStorage |
| **Google Fonts** | Inter typeface for clean professional typography |

> ⚡ Zero frameworks. Zero dependencies. Zero build steps.

---

## 📁 Project Structure

```
stokease/
│
└── index.html      ← Complete app (HTML + CSS + JS in one file)
└── README.md       ← This file
```

---

## 🖼️ Screenshots

### Table View
The default view shows all products in a sortable, searchable table.

### Card View
Toggle to a visual card grid — great for browsing products at a glance.

### Add / Edit Modal
A smooth popup modal with form validation for adding and editing products.

---

## 📦 Product Fields

Each product stores the following data:

- **Name** — Product name (required)
- **Category** — Predefined list or custom entry
- **Quantity** — Stock count (whole number ≥ 0)
- **Price** — Unit price in ₹ (decimal supported)

---

## 🗂️ Predefined Categories

- Electronics
- Clothing & Apparel
- Food & Beverages
- Furniture & Home
- Stationery & Office
- Toys & Games
- Cosmetics & Beauty
- Sports & Fitness
- Books & Media
- Hardware & Tools
- Other (custom)

---

## 💡 How Data is Stored

All product data is stored in **`localStorage`** under the key `stockease_products_v1` as a JSON array. Data persists across browser sessions but is **local to the device and browser** — no cloud sync.

---

## 🌐 Browser Support

Works in all modern browsers:

| Browser | Support |
|---|---|
| Chrome / Edge | ✅ Full |
| Firefox | ✅ Full |
| Safari | ✅ Full |
| Opera | ✅ Full |

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🙌 Author

Built with ❤️ using pure HTML, CSS & JavaScript.

> **StockEase** — Simple. Fast. No-nonsense inventory management.
