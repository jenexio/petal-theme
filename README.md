<h1 align="center">Petal</h1>

<p align="center"><em>Powder rose with soft blobs: a slider that blooms out of a blur, products standing on pastel circles and curved bands. For beauty, skincare, perfume and gifts.</em></p>

<p align="center">
  <a href="https://github.com/jenexio/petal-theme/releases/latest/download/petal-theme-1.4.1.zip"><img alt="Download" src="https://img.shields.io/badge/download-petal--theme--1.4.1.zip-b9506f?style=flat-square"></a>
  <img alt="Version" src="https://img.shields.io/badge/version-1.4.1-3a2730?style=flat-square">
  <img alt="Languages" src="https://img.shields.io/badge/languages-FR%20%C2%B7%20EN%20%C2%B7%20AR-3a2730?style=flat-square">
  <img alt="Licence" src="https://img.shields.io/badge/licence-MIT-3a2730?style=flat-square">
</p>

![Petal: home page on a computer](.github/screens/desktop.png)

| Phone | Arabic | Product page |
|:---:|:---:|:---:|
| <img src=".github/screens/phone.png" width="250" alt="Petal on a phone"> | <img src=".github/screens/arabic.png" width="250" alt="Petal in Arabic on a phone"> | <img src=".github/screens/product.png" width="380" alt="Petal: product page"> |

A theme for [Jenexio](https://jenexio.com) stores, written in Liquid. It works without theme JavaScript:
sliders, menus, gallery, zoom and cart run on the platform's built-in behaviour.

## At a glance

| | |
|---|---|
| **Made for** | Beauty, skincare, perfume, jewellery and gifts. |
| **Colours** | <img alt="background #fcf6f3" title="background #fcf6f3" src="https://img.shields.io/badge/background-%23fcf6f3-fcf6f3?style=flat-square"> <img alt="surface #f6e6e1" title="surface #f6e6e1" src="https://img.shields.io/badge/surface-%23f6e6e1-f6e6e1?style=flat-square"> <img alt="text #3a2730" title="text #3a2730" src="https://img.shields.io/badge/text-%233a2730-3a2730?style=flat-square"> <img alt="accent #b9506f" title="accent #b9506f" src="https://img.shields.io/badge/accent-%23b9506f-b9506f?style=flat-square"> |
| **Fonts** | DM Serif Display and Figtree · Arabic: El Messiri and Almarai |
| **Corners** | 8 px |
| **Product page** | One big picture: one large picture on top and the words centred below |

## Home page

In this order; each one can be moved, hidden or removed in « Personnaliser »:

| Section | What it does |
|---|---|
| **Bloom slider** | Each slide blooms out of a blur, word by word, over a soft moving shape, with a price sticker. |
| **Pastel shelf** | Products standing whole on pastel circles. |
| **Reviews** | Customer reviews (Marketing → Testimonials); hidden while there are none. |
| **Promises** | Delivery, payment, returns: short promises with icons. |
| **Newsletter** | E-mail sign-up, checked in the browser and on the server. |

The slider takes the store's slides (Marketing → Slides). When there are fewer slides than its setting
« Fill up to this many slides with the newest products », it adds the newest products, so it is never empty. Product pictures are always shown whole, never cut by a shape.

## Every other page

- **Product:** one large picture on top and the words centred below; gallery with zoom, option swatches, price and stock left per option, quantity, « Buy now » and « Order on WhatsApp ».
- **Category and search:** product grid, result count, « Sort by » and a price range; the new list comes in place, without a new page.
- **Cart:** a panel at the side of the page and a full page, quantities and totals worked out by the server.
- **About, contact and « page not found ».**
- **Forms:** contact and newsletter are checked in the browser before sending and again on the server; each field shows its own message.
- **Languages:** French, English and Arabic, the whole layout mirrored for Arabic.

## Install

1. Download [`petal-theme-1.4.1.zip`](https://github.com/jenexio/petal-theme/releases/latest/download/petal-theme-1.4.1.zip).
2. In Jenexio: **Online store → Themes → Add a theme → Import a zip**.
3. Open **Personnaliser** to set the colours, fonts and sections, then **Publish**.

## Change the code

The files at the root of this repository are the theme:

```
assets/      base.css (shared by the Jenexio themes) and theme.css (Petal's own look)
config/      settings and their default values
layout/      the page frame
locales/     words in French, English and Arabic
sections/    one file per section; Petal's own ones start with « petal- »
snippets/    small parts used by the sections
templates/   which sections each page shows
```

Edit them in Jenexio's code editor, or here, then zip these folders and import the zip again.

## Changes

**1.4.1**

- The messages to the customer (« The cart has been updated »…) and the cookie banner wear the theme’s style: a light capsule like the price sticker, and a powder rose card. Six models of each, every detail can be changed in « Customize » → Theme settings.
- « Cookie settings » at the foot of every page: a visitor can change the choice at any time, as the privacy policy says.
- A product with a single photo shows it at its full size when the small pictures are set at the side.
- A long store name or a wide logo fits the top bar of every phone.

**1.4.0**

- The shop, category and search pages have « Sort by » and a price range. The new list comes in place, without a new page; each of the two can be hidden in « Customize ».
- « Only 3 left » is said of the options chosen (size, colour…), and the quantity stops at what is left of them.
- « You may also like » shows the other products of the category again: it stayed empty for a product that has a category.
- On a dark background the store’s logo stays readable: in white when it is see-through, on a light plate when the picture has a background of its own.

**1.3.0**

- The cart icon opens a panel at the side of the page: photo, chosen options (size, colour…), quantity, total, checkout. Four designs, seven ways to open, every detail can be shown or hidden in « Customize » → Header → Cart.
- Any block can be added to the header.

**1.2.0**

- Small corners on buttons, fields and the promises bar.
- Slide pictures come in with a short, light blur; titles keep their spaces.
- Pictures in this README come from a demo store with products of the theme's own trade.
- Arabic: sale badges read « -20% », words are never pulled apart by letter spacing, and English titles keep their word order.
- The « In stock » green stays readable on dark and light colours.

**1.1.0**

- Its own product page layout.
- Product pictures shown whole everywhere (cards, product page, cart).
- Arabic on phones: the page no longer gets wider than the screen.
- Clearer README with every section explained.

**1.0.0**

- First version.

## Licence

MIT — see [LICENSE](LICENSE).
