# Shop Manager

Stock, tills, customers, cash and **label printing** for a small clothing shop:
a Windows desktop app, a phone web app for the shop floor, and a label designer
that prints straight to a thermal label printer, all working on one database.

A side project of mine, built for a real shop, where it runs the business day to day.
**This repository is a showcase only: screenshots and demo animations, no source code.**
Everything you see uses made-up demo data ("Demo Shop", invented products, customers
and takings).

> © 2026 Haider-Ontor. All rights reserved. The software, its design and these images
> are my intellectual property. See [LICENSE](LICENSE).

## Demo

<p align="center">
  <img src="docs/demo-desktop.gif" width="70%" alt="Desktop app tour">
  &nbsp;
  <img src="docs/demo-phone.gif" width="24%" alt="Phone web app tour">
</p>

---

## What it does

**Stock and the catalogue**
- Products are added by **type and sub-type** (Jeans → Cargo) and numbered from them:
  `JNCG001B` = Jeans, Cargo, the first, brand B.
- Every **size × colour** has its own stock count and its own barcode (`JNCG001B-32R`).
  A barcode too wide for a 50 mm label switches to a short numeric code by itself.
- Four prices per product: RRP, an **offer price** (printed as "Now: £xx"), the lowest it
  may sell for, and the procurement cost, which only the owner sees.
- Restocks, photos, brands that autocomplete as you type, and an **Explore** view that opens
  the catalogue out like folders: Mens › Jeans › product › colour › sizes.

**Where everything is**
- A **shelf map** of the shop: every shelf shows what is on it and how many pieces, and a
  search lights up the shelf a product is on.
- `G6`, `g-6` and `G 6` are the same shelf. A product can be on two shelves (`G6, H2`),
  and one colour can have a shelf of its own.

**Labels**
- A browser-based **label designer** (text, barcodes, boxes, lines, images, bold arrows,
  templates, snapping grid) that renders at the printer's 203 dpi and prints to a
  **50 × 30 mm thermal printer**.
- **Quick print**: the shop's tag layout fills itself in from a product, with its name, code,
  size, colour, price, offer price, shelf and barcode.
- Print or reprint any size, or every size, at any time. Printing never changes the stock count.

**The shop floor, on a phone**
- A mobile web app the desktop app serves over HTTPS on the shop Wi-Fi.
- **Scan** a tag with the camera: price, shelf, the count in that size, and the other sizes and
  colours. Add stock, take it out or set the count, all from that one card.
- A **till**, product cards with photos, the shelf map and staff tasks.
- Staff have their own sign-ins: the shop floor sees stock and tasks, but not costs,
  takings or customers.

**Customers, money and staff**
- Customers and **tickets** (back-in-stock requests, orders, complaints) on one board with
  **staff tasks**. Every change to a ticket is logged with who made it and when.
- WhatsApp messages to one customer or a list of them, opened ready to send.
- Daily takings (cash / card), a **cash book** with several pots, transfers and loans, and a
  printable receipts-and-payments statement that reconciles.
- **Sales analysis**, an A4 **invoice maker** with automatic numbering and PDF export, staff
  attendance, and an owner-only **Admin** area for profit and stock value.

## Screenshots

| Desktop | |
|---|---|
| ![All products](docs/screenshots/desktop-products.png) All products | ![Shelf map](docs/screenshots/desktop-shelf-map.png) Shelf map: what is on every shelf |
| ![Add product](docs/screenshots/desktop-add-product.png) Adding a product | ![Tickets](docs/screenshots/desktop-tickets.png) Customer tickets and staff tasks |
| ![Cash book](docs/screenshots/desktop-cash-book.png) Cash book | ![Sales analysis](docs/screenshots/desktop-sales-analysis.png) Sales analysis |

![Label designer](docs/screenshots/labels.png)
*The label designer, with the shop's tag layout on a 30 × 50 mm label.*

![Invoice maker](docs/screenshots/invoice.png)
*The invoice maker.*

| Phone web app | | | | |
|---|---|---|---|---|
| ![Stock](docs/screenshots/web-stock.png) | ![Product](docs/screenshots/web-product.png) | ![Scan](docs/screenshots/web-scan.png) | ![Shelves](docs/screenshots/web-shelf-map.png) | ![Sales](docs/screenshots/web-sales.png) |
| Stock | A product | A scanned tag | Shelves | Sales |

## How it is built

- **Python.** The desktop app is tkinter and SQLite. The phone app runs on Flask, with a
  plain-JavaScript front end and no build step.
- **Layered.** The screens never touch the database directly. Every rule lives in one service
  layer that the desktop app and the web API both use, so the two apps always agree.
- **One database, two apps.** SQLite on the shop PC, or Postgres in the cloud, chosen by
  configuration.
- **Safe stock counts.** Every stock change is a single atomic update, and the till locks a row
  before reading it. A 12-user load test caught lost updates in an earlier version, and this is
  the fix.
- **Printing.** The designer draws each label as SVG, turns it into a 1-bit bitmap at 203 dpi,
  and a small local print helper sends it to the label printer.
- **Tested.** 139 automated tests, including one that builds every desktop screen.

## Source code

The source code is private. Get in touch through GitHub if you would like a walkthrough.
