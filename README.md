# mini-store — Arabic-Localized E-Commerce Storefront

![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core_MVC-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![Bootstrap 5](https://img.shields.io/badge/Bootstrap_5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Razor](https://img.shields.io/badge/Razor_Views-0A7EA4?style=for-the-badge&logo=dotnet&logoColor=white)
![RTL](https://img.shields.io/badge/Arabic_RTL_UI-0E9594?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

> A clean, RTL-first online storefront for Arabic-speaking customers — built with ASP.NET Core MVC at Tuwaiq Academy, and evolving into a full e-commerce platform.

---

## 🎯 Project Overview & Business Value

Most e-commerce templates are English-first and retrofit Arabic support badly. **mini-store** starts from the opposite direction: a native Arabic catalog, right-to-left layout, and locally familiar shopping UX — the foundation for a localized Saudi/Gulf online store.

---

## ✨ Key Features

- **Category browsing** — Electronics (إلكترونيات), Clothing (ملابس), and Books (كتب), each with a Font Awesome icon.
- **Product listing per category** — routed via `/list?id={categoryId}` with server-side filtering.
- **Product details page** — price (SAR), description, and image per item.
- **Graceful 404 handling** — unknown product names return `NotFound()` instead of error pages.
- **Responsive Arabic UI** — Bootstrap 5 grid + Font Awesome icons, RTL-ready Razor views.

### 📸 Screenshots

> Add UI captures to a `docs/screenshots/` folder and reference them here:

```html
<p align="center">
  <img src="docs/screenshots/home.png" alt="Category home page" width="700" />
  <img src="docs/screenshots/products.png" alt="Product listing" width="700" />
  <img src="docs/screenshots/details.png" alt="Product details" width="700" />
</p>
```

---

## 🏗️ System Architecture & Tech Stack

**Pattern:** Classic ASP.NET Core MVC. The catalog is currently an **in-memory seed** (static data in `HomeController`) — intentionally simple while the UI/UX is proven; database persistence is the next milestone (see Roadmap).

**Data flow:**

```
Client ──> Routing (conventional + attribute) ──> HomeController ──> ViewBag ──> Razor View
```

| Layer | Components | Responsibility |
|---|---|---|
| Controllers | `HomeController` (`Index`, `Products`, `Details`, `Privacy`, `Error`) | Catalog queries & view shaping |
| Views | `Views/Home` (`Index`, `Products`, `Details`, `Privacy`) + shared layout | RTL storefront UI |
| Static assets | `wwwroot` (css, js, images, lib) | Bootstrap 5, Font Awesome, product images |

---

## 🗄️ Database Schema & Entity Overview

No database yet — the catalog is in-memory. **Planned schema** (EF Core + SQL Server):

```
Category   1──* Product
AppUser    1──* Order 1──* OrderItem *──1 Product
AppUser    1──1 Cart   1──* CartItem  *──1 Product
```

---

## 🚀 Getting Started

**Prerequisites:** .NET SDK 8.0+

```bash
git clone https://github.com/Khalid341/mini-store.git
cd mini-store
dotnet restore
dotnet run
```

Then browse to `https://localhost:7xxx` (see console output for the exact port).

---

## 🔒 Security & Best Practices Implemented

- **XSS-safe rendering** — Razor auto-encodes all output by default.
- **Safe routing** — attribute-routed endpoints, `NotFound()` for unknown products, global error view.
- **Planned hardening** (lands with persistence): parameterized EF Core queries, anti-forgery tokens on forms, ASP.NET Core Identity accounts, role-gated admin panel.

---

## 🗺️ Roadmap

- [ ] EF Core + SQL Server persistence (replace the in-memory catalog)
- [ ] Shopping cart & checkout flow
- [ ] Admin CRUD panel for categories and products
- [ ] Identity accounts with order history
- [ ] Product image uploads and search

## 🤝 Contributing

Fork the repo, branch from `main` (`git checkout -b feature/your-feature`), and open a pull request. Please keep controllers thin and move catalog logic into a service layer as persistence lands.

## 📄 License

Distributed under the MIT License.
