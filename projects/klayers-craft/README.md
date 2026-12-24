# Klayers Craft — E-Commerce Storefront UI/UX

[← Back to Showcase](../../README.md) · [Open Interactive Figma Prototype](https://www.figma.com/proto/OzpLCm5YxqVEDRF80aGnG0/Klayers-Craft-%E2%80%93-UI-UX-Design?node-id=1-65&t=yOmJtL3HoFj2Ii6e-1)

| Attribute | Details |
| :--- | :--- |
| **Project Type** | Real-world e-commerce website for a 3D-printed products business |
| **Status** | Deployment in progress (not yet publicly live) |
| **Role** | Interface design and frontend storefront layout structure |
| **Product Lines** | Lamps · Tabletop Temples · Lithophane · Perpetual Calendar |
| **Interactive Prototype** | [Launch Klayers Craft in Figma](https://www.figma.com/proto/OzpLCm5YxqVEDRF80aGnG0/Klayers-Craft-%E2%80%93-UI-UX-Design?node-id=1-65&t=yOmJtL3HoFj2Ii6e-1) |
| **Visual System** | Cream `#FAF7F2` · Amber `#D97706` · Dark Ink `#1C1917` · Outfit & Inter |

> **Pre-launch note:** Klayers Craft is a real business website project whose deployment is still in progress. Neutral placeholder blocks (`Product image`, `hero-artwork.png`, `Studio image`) and `₹0,000` pricing appear in these UI captures until final catalog photography and pricing are loaded.

---

## Project Objective

Design a calm, trustworthy, and easy-to-navigate online storefront for a 3D-printed products studio. The interface needs to support two clear customer intents without clutter:

1. **Standard catalog shopping** — browsing ready product collections, comparing details, managing a cart, and completing checkout.
2. **Custom commission inquiries** — guiding visitors who want one-of-a-kind pieces toward dedicated custom-order and WhatsApp inquiry paths.

## My Role

- Structuring page architecture, navigation hierarchy, and user flows across key storefront screens.
- Designing reusable visual components (navigation shell, product cards, category pills, quantity steppers, cart/checkout summaries, modals, and toasts).
- Establishing a restrained brand aesthetic, color hierarchy, and typography pairing suited for handcrafted physical objects.
- Translating interface layouts cleanly for frontend implementation.

---

## User Journey

```text
Homepage  →  Shop / Category  →  Product Details  →  Add to Cart Feedback  →  Cart  →  Checkout
                                                                                ↘
                                                                       About & Contact / WhatsApp
```

---

## Navigation & Information Hierarchy

- **Top Navigation Bar:** A single uncluttered row containing the Klayers Craft wordmark, six focused links (`Home`, `Shop`, `Custom Orders`, `Track Order`, `About Us`, `Contact Us`), and right-aligned pill utility controls (`Sign in`, `Cart (0)`).
- **Breadcrumb Orientation:** Inner discovery views display explicit hierarchy paths (`Home / Shop`, `Home / Shop / Lamps`, `Home / Shop / Lamps / Product name`) so shoppers always know their depth.
- **Persistent Footer Shell:** A dark ink four-column footer repeats across pages, grouping links under `Shop`, `Studio`, and `Help` alongside the brand summary.

---

## Screen Walkthrough

### 01 · Homepage

<p align="center">
  <a href="./assets/01-homepage.png">
    <img src="./assets/01-homepage.png" alt="Klayers Craft full homepage layout with navigation bar, hero section, Shop by category cards, Featured product grid, custom commission banner, and footer" width="460" />
  </a>
</p>

- **Hero section:** Editorial headline (*"Handcrafted objects for spaces that mean something"*), concise sub-copy, and a clear dual-action pair — solid dark `Browse Collection` (primary shopping path) and outlined `Commission Yours` (custom inquiry path) — balanced alongside a large hero artwork frame.
- **Category discovery:** Four equal rounded cards (`Lamps`, `Tabletop Temples`, `Lithophane`, `Perpetual Calendar`) give direct entry into each product line from the landing screen.
- **Featured products:** A clean four-column grid showing an amber category kicker, product title, Rupee price (`₹`), and a circular dark quick-add (`+`) button.
- **Custom commission banner:** A high-contrast dark band (*"Have something in mind?"*) introduces a single warm amber CTA (`Start a custom order`) to separate bespoke work from standard browsing.

---

### 02 · Product Discovery — Shop, Category & Product Details

<table align="center">
  <tr>
    <td align="center" width="35%" valign="top">
      <a href="./assets/02-shop.png">
        <img src="./assets/02-shop.png" alt="Klayers Craft Shop page with horizontal category pills, sort dropdown, and four-column product grid" width="300" />
      </a>
      <br /><sub><b>02 · Shop Catalog</b> — Filter pills, sort &amp; 4-column grid</sub>
    </td>
    <td align="center" width="36%" valign="top">
      <a href="./assets/03-category-lamps.png">
        <img src="./assets/03-category-lamps.png" alt="Klayers Craft Lamps category page with banner header, filter sidebar, and three-column product grid" width="310" />
      </a>
      <br /><sub><b>03 · Category View (Lamps)</b> — Sidebar filters &amp; 3-column grid</sub>
    </td>
    <td align="center" width="29%" valign="top">
      <a href="./assets/04-product-details.png">
        <img src="./assets/04-product-details.png" alt="Klayers Craft Product Details page with image gallery, thumbnails, quantity stepper, Add to cart and Buy now CTAs, policy rows, and related items" width="250" />
      </a>
      <br /><sub><b>04 · Product Details</b> — Gallery, CTAs &amp; cross-sell</sub>
    </td>
  </tr>
</table>

- **Shop (`02-shop.png`):** Horizontal category pills (`All` active in dark ink, plus four product lines) and a right-aligned `Sort: Newest` control sit cleanly above a uniform four-column catalog grid.
- **Category View (`03-category-lamps.png`):** A soft cream header banner frames the selected category while a dedicated left sidebar exposes `Category`, `Price range`, and `Availability` controls. Grid density relaxes to three columns so filters never crowd product cards.
- **Product Details (`04-product-details.png`):** Pairs a primary image frame and three thumbnails with clear pricing, tax note, description slot, quantity stepper (`− 1 +`), dual actions (`Add to cart` in dark ink, `Buy now` in amber), reassurance rows (`Made to order`, `Delivery`, `Returns`), and a `"You may also like"` cross-sell strip.

---

### 03 · Cart, Checkout & UI Interaction States

<table align="center">
  <tr>
    <td align="center" width="34%" valign="top">
      <a href="./assets/05-cart.png">
        <img src="./assets/05-cart.png" alt="Klayers Craft Cart page showing line items with quantity steppers, Remove links, coupon input, and Order summary panel" width="305" />
      </a>
      <br /><sub><b>05 · Cart</b> — Line items, coupon &amp; order summary</sub>
    </td>
    <td align="center" width="30%" valign="top">
      <a href="./assets/06-checkout.png">
        <img src="./assets/06-checkout.png" alt="Klayers Craft Checkout page with Contact, Shipping address, Razorpay and Cash on delivery options, and dark Order summary panel with amber Place order button" width="265" />
      </a>
      <br /><sub><b>06 · Checkout</b> — Grouped forms &amp; dark summary</sub>
    </td>
    <td align="center" width="36%" valign="top">
      <a href="./assets/08-ui-interactions.png">
        <img src="./assets/08-ui-interactions.png" alt="Klayers Craft UI interaction states showing sort dropdown menu, Added to your cart modal with Continue shopping and View cart buttons, and dark toast notification" width="315" />
      </a>
      <br /><sub><b>08 · UI Interaction States</b> — Sort menu, modal &amp; toast</sub>
    </td>
  </tr>
</table>

- **Cart (`05-cart.png`):** Displays product thumbnails, category kickers, inline quantity steppers, subtle `Remove` actions, and an adjacent order summary card containing subtotal, shipping/discount rows, coupon input with `Apply` button, live total, and a bold `Proceed to checkout` button.
- **Checkout (`06-checkout.png`):** Breaks input into three low-friction cream panels — `Contact`, `Shipping address`, and `Payment` (supporting both `Pay online (Razorpay)` with an amber active outline and `Cash on delivery`). A contrasting dark ink `Order summary` panel anchors the final total beside a single warm amber `Place order` CTA.
- **UI Interaction States (`08-ui-interactions.png`):** Documents the sort menu popover (`Newest`, `Price: low to high`, `Price: high to low`, `Popular`), the `"Added to your cart"` confirmation modal offering `Continue shopping` vs `View cart`, and a dark non-blocking `"Added to cart"` toast.

---

### 04 · About & Contact

<p align="center">
  <a href="./assets/07-about-contact.png">
    <img src="./assets/07-about-contact.png" alt="Klayers Craft About Us and Contact page with studio image frame, three brand pillars, message form, and WhatsApp CTA card" width="460" />
  </a>
</p>

- Connects brand storytelling (`Designed in India`, `Finished by hand`, `Made for you`) directly with practical inquiry actions — pairing a straightforward `Send Us a Message` form beside a high-contrast dark card offering immediate WhatsApp support.

---

## Visual Identity & Design System

<p align="center">
  <img src="./assets/palette.svg" alt="Klayers Craft color palette showing Cream #FAF7F2, Amber #D97706, and Dark Ink #1C1917" width="820" />
</p>

| Token | Value | Role |
| :--- | :--- | :--- |
| **Cream** | `#FAF7F2` | Primary page canvas creating a calm, tactile backdrop |
| **Amber** | `#D97706` | High-intent actions (`Buy now`, `Place order`, `Start a custom order`), kickers, and active states |
| **Dark Ink** | `#1C1917` | Primary typography, default dark CTAs, checkout summary panel, toasts, and footer |
| **Display Font** | `Outfit` | Headings, hero title, and primary display accents |
| **Body & UI Font** | `Inter` | Navigation, descriptions, form labels, filter pills, and INR pricing |

**Component consistency:**
- Pill-shaped buttons and utility controls establish a friendly, cohesive tactile language across every route.
- Dark ink governs browsing and navigation actions while amber is rationed for decisive conversion or custom-order actions.
- Rounded card containers and hairline borders replace heavy drop shadows, keeping focus on physical craft photography once live assets are added.

---

## Responsive Interface Considerations

- **Modular grid scaling:** Four-column catalog rows (`Homepage`, `Shop`, `You may also like`) and three-column filtered rows (`Category`) are structured to collapse cleanly to two-column tablet and single-column mobile stacks.
- **Filter ergonomics:** On narrow viewports, the category sidebar can fold into a top filter drawer alongside horizontally scrollable category pills.
- **Touch-friendly targets:** Pill CTAs, circular quick-add buttons, quantity steppers, and radio payment cards maintain generous padding suitable for thumb interaction.
- **Sticky summary transition:** Two-column desktop flows (`Product Details`, `Cart`, `Checkout`) naturally stack into single-column reading order on mobile so totals and primary CTAs remain effortless to reach.

---

## Prototype Link

Explore the interactive screens directly in Figma:  
**[Open Klayers Craft Interactive Prototype →](https://www.figma.com/proto/OzpLCm5YxqVEDRF80aGnG0/Klayers-Craft-%E2%80%93-UI-UX-Design?node-id=1-65&t=yOmJtL3HoFj2Ii6e-1)**

---

[← Back to Showcase](../../README.md) · [Next Project: QueueLess →](../queueless/README.md)
