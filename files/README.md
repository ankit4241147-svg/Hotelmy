# Himalayan Highway Restaurant — Website

A single-file website (`index.html`) with **Home, About, Members, Order,** and a **password-protected Admin panel**. No build step needed — just open `index.html` in a browser, or upload it to any static web host.

## How it works right now (demo mode)
- All data (menu, orders, admin session, notification log) is stored in the visitor's/admin's own browser using `localStorage`/`sessionStorage`.
- This means it works immediately with **zero setup**, but orders placed by a customer are only visible in **that same browser**. For a real restaurant taking orders from many customers' phones, you need a small backend (see below).
- Food photos use placeholder images (`placehold.co`) — replace the `img` URLs in the `MENU` array (near the top of the `<script>` block) with real photos of your dishes.
- The eSewa QR code shown at checkout is a **placeholder graphic**, not a real QR code. Replace the `.esewa-qr` block in the checkout form with an `<img>` of your real eSewa merchant QR image before going live.

## 1. Change the admin password
Find this line near the top of the `<script>` section:
```js
const ADMIN_PASSWORD = "Highway@2026"; // TODO: change before going live
```
Change it to your own password. Note: because this is a plain front-end file, a determined user could view the password in the page source. For real security, move the password check to a backend/login API.

## 2. Add your real eSewa QR code
In `index.html`, find:
```html
<div class="esewa-qr"><div class="qr-inner">Replace with...</div></div>
```
Replace it with:
```html
<div class="esewa-qr"><img src="esewa-qr.png" alt="eSewa QR" style="width:100%;height:100%;object-fit:contain;"></div>
```
and add your `esewa-qr.png` file (exported from your eSewa merchant app) next to `index.html`.

## 3. Connect real email notifications (Accept/Decline auto-email)
The site now collects a **required email address** at checkout, and when admin clicks **Accept** or **Decline**, it sends the customer an email — using **EmailJS** (https://www.emailjs.com), which can send real emails straight from the browser with no backend server required (it has a free tier, good enough for a small restaurant).

Until you connect an account, the app runs in **demo mode**: every accept/decline is logged in the on-screen "Notification Log" so you can see the exact email that *would* be sent.

### Steps to go live with real email:
1. Create a free account at https://www.emailjs.com and connect your email inbox (Gmail, Outlook, Yahoo, etc.) as an **Email Service**.
2. Create an **Email Template** in EmailJS with these variable placeholders in the subject/body: `{{to_email}}`, `{{to_name}}`, `{{subject}}`, `{{message}}`.
3. From your EmailJS dashboard, copy your **Public Key**, **Service ID**, and **Template ID**.
4. In `index.html`, find these lines near the top of the `<script>` block and fill them in:
   ```js
   const EMAILJS_PUBLIC_KEY  = "YOUR_EMAILJS_PUBLIC_KEY";
   const EMAILJS_SERVICE_ID  = "YOUR_EMAILJS_SERVICE_ID";
   const EMAILJS_TEMPLATE_ID = "YOUR_EMAILJS_TEMPLATE_ID";
   ```
5. Save and reload — the app automatically switches from demo mode to live mode once all three values are filled in. Accept/Decline will now send a real email, and the Notification Log will show ✅ sent or ❌ failed for each one.

**Why not real SMS instead?** True SMS sending needs a paid SMS gateway (e.g. Sparrow SMS in Nepal, or Twilio) called from a real backend server, because gateway API keys can't safely live in a plain HTML file. Email via EmailJS was used instead because it can be sent securely straight from the browser with no server at all. If you'd like SMS later, the same `sendEmailViaService()` function can be swapped for an SMS API call once you set up a small backend (ask and I can add that).

## 4. Admin panel auto-refresh
The Order Dashboard now automatically refreshes **every 1 second** while it's open — new orders and status changes appear without needing to reload the page. It only runs while you're logged in and on the Admin tab, and stops automatically when you navigate away or log out, so it won't run in the background unnecessarily.

## 5. How much data can this admin panel actually hold?
Right now all orders (including base64-encoded payment-screenshot images) are stored in the browser's **`localStorage`**, which every browser limits to roughly **5–10 MB per website** (5 MB is the safe number to plan around; Chrome/Firefox/Edge/Safari all differ slightly).

The Admin Dashboard now shows a live line under "Order Dashboard" — e.g. *"18 orders on file · using ~640 KB of your ~5,120 KB browser storage limit"* — so you can watch this in real time.

Rough capacity, assuming a 5 MB limit:
| Order type | Approx. size per order | Roughly how many fit |
|---|---|---|
| Cash on Delivery (no photo) | ~1–2 KB | **~2,500–5,000 orders** |
| Pay Online (with payment screenshot) | ~150–400 KB (a photo, base64-encoded, is ~33% larger than the original file) | **~15–35 orders** |

**In short:** COD orders barely take any space, but each online-payment screenshot is the real limiting factor. Once you're regularly taking online payments, you'll want to move to a real database before you hit a few dozen paid orders (see section 6 below) — the browser storage approach is meant for demoing/testing, not for a live, high-volume restaurant.

You can always add a note reminding admin to periodically export/clear old orders, or move straight to a backend, which removes this limit entirely.

## 6. Move orders to a real database (recommended for production)
Because this demo stores orders in `localStorage`, orders only exist in the browser that created them, and admin must use the same browser/device to see them. For a real multi-customer restaurant:
1. Stand up a small backend (Node/Express, PHP, Firebase, Supabase, etc.) with an `orders` table/collection matching the fields already used in the code: `id, timestamp, name, phone, email, payMethod, addressNote, location {lat,lng}, items[], total, paymentProof, status`.
2. Replace the `DB.getOrders()` / `DB.saveOrders()` functions with `fetch()` calls to your backend's API (`GET /api/orders`, `POST /api/orders`, `PATCH /api/orders/:id`).
3. Also move payment-proof images to real file storage (e.g. S3, Cloudinary) instead of storing them as base64 text, since `localStorage` has a small size limit (~5–10MB total).
4. Move the admin password check to a real login endpoint instead of a hard-coded JS constant.

## 5. Customize content
- **Menu items, prices, categories** — edit the `MENU` and `CATEGORIES` arrays.
- **Team/Members page** — edit the `CREW` array.
- **About page** — edit the text and the OpenStreetMap embed coordinates (search "About section" in `index.html`).
- **Colors/fonts** — all defined as CSS variables at the top of the `<style>` block (`:root { ... }`), easy to retheme.

## Features included
- Home, About, Members, Order, and Admin pages in one responsive site (mobile-friendly).
- Order page: food photos, prices, quantity selector, spice-level & extras customization, special instructions, live cart ("ticket") with running total.
- Checkout: customer name, phone & email, choice of **Pay Online (eSewa)** or **Cash on Delivery**, eSewa QR display + payment-screenshot upload for online payments, interactive map (Leaflet/OpenStreetMap, no API key needed) to pick exact delivery location, plus a "use my current location" button.
- Admin panel: password-protected login, **auto-refreshes every 1 second**, dashboard of all orders (customer info, items with customizations, payment proof image, delivery location link, total), a live storage-usage readout, status filter tabs, and **Accept/Decline** buttons that update order status and email the customer automatically (demo-logged by default, real email after a 5-minute EmailJS setup).

## Deploying
Because it's a static file, you can host it for free on:
- Netlify / Vercel (drag-and-drop `index.html`)
- GitHub Pages
- Any regular web hosting (cPanel, etc.) — just upload the file

For real orders at scale, pair it with the database backend described in section 6 above (email notifications via EmailJS already work without any backend).
