---
title: WordPress + WooCommerce + Elementor Admin Guide
description: Practical, step-by-step handbook for site admins and shop managers
updated: 2025-09-12
---

## Overview

This guide covers daily-to-advanced administration of a WordPress site running WooCommerce and Elementor. It is written for site admins and shop managers.

Site: https://urbanedgebeaute.com/

Use the Quick Reference at the end for common tasks and links.

## Table of Contents

1. Access and Login
2. WordPress Dashboard Basics
3. WooCommerce Products
   - Product types, categories, attributes, variations
   - Creating and editing products
   - Images, inventory, pricing, shipping
   - Bulk edit, duplicate, import/export
4. WooCommerce Orders
   - Order statuses, processing, refunds, notes, emails
   - Creating a manual order
5. WooCommerce Coupons and Discounts
6. WooCommerce Settings
   - Payments, shipping, taxes, emails, accounts, analytics
7. Pages, Posts, and Menus
8. Editing with Elementor
   - Page editing, sections/columns/widgets
   - Responsive design, Theme Builder (headers/footers/shop/product)
   - Templates, global styles, revisions, safe mode
9. Media Library and File Management
10. Users and Roles
11. Maintenance, Updates, and Backups
12. Performance and Caching
13. Security Essentials
14. SEO Basics
15. Troubleshooting
16. Quick Reference Cheat Sheet

---

## 1) Access and Login

- Admin URL: `https://urbanedgebeaute.com/wp-admin`
- Required role: **Administrator** or **Shop Manager** (for commerce tasks)

Steps:
1. Visit the admin URL and enter your username/email and password.
2. If enabled, complete two-factor authentication (2FA).
3. If you forgot your password, click “Lost your password?” to reset via email.

Tips:
- Bookmark the login page.
- Use a password manager and enable 2FA via a security plugin if available.

---

## 2) WordPress Dashboard Basics

- The left sidebar is the main navigation (Posts, Media, Pages, Comments, Appearance, Plugins, Users, Tools, Settings, WooCommerce, Products, Elementor, etc.).
- The top admin bar shows contextual actions and quick links.
- The screen options tab (top-right) shows/hides columns and widgets on many screens.

Key Areas:
- WooCommerce > Orders: All customer orders
- Products > All Products: Catalog management
- Pages > All Pages: Static content pages
- Appearance > Menus: Site navigation
- Elementor > Templates / Theme Builder: Reusable and layout templates

---

## 3) WooCommerce Products

### 3.1 Product Types

- Simple product: One SKU without variations
- Variable product: Variations from attributes (e.g., size, color)
- Grouped product: Group of simple products
- External/Affiliate: Links to external product page

### 3.2 Product Categories and Attributes

- Products > Categories: Create hierarchical categories. Keep names short, SEO-friendly slugs, and add descriptions if needed.
- Products > Attributes: Define attribute taxonomies such as Size or Color. Use these to build variations and layered navigation filters.

### 3.3 Create a New Product

1. Go to Products > Add New.
2. Enter Product name and long description.
3. Set Product data type (Simple or Variable).
4. Pricing:
   - Regular price
   - Sale price (optional); use “Schedule” for date range.
5. Inventory:
   - SKU (unique), Manage stock (enable if tracking), Stock quantity, Backorders policy, Low stock threshold
6. Shipping:
   - Weight, Dimensions, Shipping class (for class-based rates)
7. Linked Products:
   - Upsells, Cross-sells
8. Attributes:
   - Add attributes (e.g., Size, Color). Check “Visible on the product page”. For variable products, check “Used for variations”.
9. Variations (for variable products):
   - Generate variations from attributes or add manually
   - Set price, SKU, stock, image per variation
10. Short description (appears near price on product page)
11. Product categories and tags (right sidebar)
12. Images:
   - Product image (main), Product gallery (additional images)
13. Publish:
   - Status: Draft/Pending/Published; Visibility: Public/Password-protected/Private; Catalog visibility if needed
   - Click “Publish” or “Update”

### 3.4 Edit an Existing Product

1. Products > All Products.
2. Hover the product and click “Edit”.
3. Make changes and click “Update”.

### 3.5 Duplicate and Bulk Edit

- Duplicate: Hover product > “Duplicate” to create a copy to modify.
- Bulk Edit: Select multiple products > Bulk actions > Edit; adjust common fields like price, categories, visibility.

### 3.6 Import/Export Catalog

- Products > All Products > Import/Export (top).
- Use CSV files with headers matching WooCommerce fields.
- For images, ensure the CSV contains full URLs or media filenames that already exist in Media Library.

### 3.7 Image Guidelines

- Use consistent aspect ratios.
- Optimize images (e.g., 1200px longest side; ≤300 KB) before upload.
- Set the main product image and add 2–6 gallery images.

---

## 4) WooCommerce Orders

### 4.1 Order Statuses (Common)

- Pending payment: Order received, no payment
- Processing: Payment received, stock reduced; fulfill physical goods
- On hold: Awaiting payment/confirmation
- Completed: Order fulfilled; for virtual/downloadable products
- Cancelled: Cancelled by admin or customer
- Refunded: Payment returned (full or partial)

### 4.2 Manage Orders

1. WooCommerce > Orders.
2. Click an order to view details: items, totals, customer, shipping, billing, notes, status.
3. Order notes (right side): Add private notes (for staff) or customer notes (emailed to customer).
4. Actions:
   - Change status via the Status dropdown
   - Resend order emails (use the “Order actions” dropdown)
   - Edit line items (quantities, totals) if needed

### 4.3 Refunds

- Manual refund: Adjust order items/totals, then click “Refund” and record refund amount. Issue refund via your payment gateway dashboard if automatic refunds are not configured.
- Automatic refund (if supported and configured): Click “Refund via [Gateway]”. Ensure the gateway API keys and webhooks are set up.

### 4.4 Create a Manual Order

1. WooCommerce > Orders > Add order.
2. Set customer or create a guest; add billing/shipping details.
3. Add items, set totals, taxes, shipping.
4. Set status (e.g., Pending payment if sending invoice link, or Processing if paid manually).
5. Save.

### 4.5 Invoices and Packing Slips

- If you need printable invoices/packing slips, install a dedicated plugin and use its actions from the order screen.

---

## 5) WooCommerce Coupons and Discounts

1. Marketing > Coupons (or WooCommerce > Coupons depending on version).
2. Add coupon: Enter code or auto-generate.
3. General settings:
   - Discount type: Percentage, Fixed cart, Fixed product
   - Coupon amount; Allow free shipping; Expiry date
4. Usage restriction:
   - Minimum/maximum spend, Individual use only, Product/category include/exclude, Allowed emails
5. Usage limits:
   - Per coupon, per user limits
6. Publish and test in the cart/checkout.

---

## 6) WooCommerce Settings

Go to WooCommerce > Settings.

### 6.1 General

- Store address, selling locations, currency, decimal separators.

### 6.2 Products

- Shop page, measurements, reviews.
- Inventory: Enable stock management, thresholds, hold stock for unpaid orders.

### 6.3 Tax

- Enable taxes; choose prices entered with/without tax.
- Standard, Reduced rate, Zero rate tables.
- Consider automated tax solutions if available for your locale.

### 6.4 Shipping

- Shipping zones (e.g., Domestic, International).
- Methods per zone: Flat rate, Free shipping, Local pickup.
- Shipping classes for product-specific pricing.

### 6.5 Payments

- Enable and configure gateways (e.g., Stripe, PayPal, direct bank transfer).
- For Stripe/PayPal: Enter API keys, enable webhooks, configure capture vs authorize, test mode for testing.

### 6.6 Accounts & Privacy

- Guest checkout, account creation, privacy policy, retention settings.

### 6.7 Emails

- Customize sender name/address and email templates (colors, logo).
- Enable/disable specific notifications.
- Use “Manage” on each template to tweak subject lines and recipients.

### 6.8 Advanced

- Page mappings (Cart, Checkout, My account).
- REST API keys, webhooks, legacy API.

### 6.9 Analytics/Reports

- WooCommerce > Analytics for modern reports; ensure data sync has completed.

---

## 7) Pages, Posts, and Menus

- Pages: Static content (Home, About, Contact, Shop).
- Posts: Blog articles.
- Menus: Appearance > Menus; assign to theme locations (Header, Footer). Drag to reorder and nest.
- Widgets: Appearance > Widgets for sidebars/footers if your theme uses them.

---

## 8) Editing with Elementor

### 8.1 Edit a Page

1. Pages > All Pages.
2. Hover a page and click “Edit with Elementor”.
3. Structure: Sections > Columns > Widgets.
4. Use the Navigator (left toolbar or right-click) to quickly select elements.
5. Click Update to save. Use the eye icon for preview.

### 8.2 Responsive Controls

- Switch device preview (desktop/tablet/mobile) and set responsive values per device.
- Toggle element visibility per device in the Advanced > Responsive tab.

### 8.3 Global Styles and Design System

- Site Settings (hamburger menu top-left) > Global Colors, Global Fonts, Theme Style.
- Use global tokens for consistent branding.

### 8.4 Templates and Theme Builder

- Elementor > Templates to manage saved sections/pages.
- Theme Builder for site parts:
  - Header and Footer
  - Single Post / Archive
  - WooCommerce Single Product and Shop Archive templates
- Assign display conditions (e.g., Entire Site, Specific category, Specific product).

### 8.5 WooCommerce Widgets in Elementor

- Use “Product Title”, “Product Price”, “Add to Cart”, “Product Images”, “Product Rating”, etc., when designing Single Product templates.
- Use “Products” or “Archive Products” for shop grids; adjust query and layout.

### 8.6 Revisions, History, and Rollback

- History panel for Actions and Revisions; restore prior versions.
- Elementor > Tools: Regenerate CSS, Sync library, Safe Mode, Rollback plugin version if needed.

### 8.7 Common Tips

- Keep sections to a manageable depth; avoid too many nested columns.
- Prefer flexbox/container widgets if your Elementor version supports them.
- Avoid inline custom CSS unless necessary; prefer widget controls or site CSS file.

---

## 9) Media Library and File Management

- Media > Library to upload images/documents.
- Use descriptive filenames and alt text for accessibility and SEO.
- Compress images before upload; consider an image optimization plugin.

---

## 10) Users and Roles

- Users > All Users to manage accounts.
- Roles:
  - Administrator: Full access
  - Shop Manager: Manage WooCommerce and products
  - Editor/Author/Contributor/Subscriber: Content-focused roles
- Add new users with strong passwords and least-privilege roles.

---

## 11) Maintenance, Updates, and Backups

- Updates: Dashboard > Updates for WordPress core, themes, and plugins.
- Always take a backup before major updates; use a backup plugin or hosting backups.
- Prefer updating on a staging site first for safety.
- After updates, test checkout, product pages, and key templates.

---

## 12) Performance and Caching

- Use a caching plugin or host-provided caching.
- Minify/concatenate CSS/JS cautiously; exclude checkout/cart if issues occur.
- Use a CDN for static assets if available.
- Clean database revisions occasionally with a reputable plugin.

---

## 13) Security Essentials

- Enforce strong passwords and 2FA for admins and shop managers.
- Limit login attempts and use a security plugin.
- Keep core, themes, and plugins updated.
- Remove unused plugins/themes.

---

## 14) SEO Basics

- Settings > Permalinks: Use Post name.
- Install an SEO plugin (e.g., Yoast SEO or Rank Math).
- Set titles and meta descriptions on key pages and products.
- Create XML sitemaps and submit to search consoles.

---

## 15) Troubleshooting

- Cache/CSS issues: Elementor > Tools > Regenerate CSS; clear caches (plugin/host/CDN).
- Broken layouts after updates: Temporarily switch to a default theme to isolate issues.
- Plugin conflicts: Deactivate recent plugins one by one to identify conflicts.
- 404s for products: Settings > Permalinks > Save (flush rewrites).
- Image size issues: Regenerate thumbnails with a plugin.
- Memory limit/white screen: Increase PHP memory via hosting or `wp-config.php`; check error logs.
- Gateway problems: Re-check API keys, webhooks, webhook endpoints status; test mode off for live.

Helpful official docs:
- WordPress Documentation: [wordpress.org/documentation](https://wordpress.org/documentation/)
- WooCommerce Docs: [woocommerce.com/document/](https://woocommerce.com/document/)
- Elementor Help Center: [elementor.com/help](https://elementor.com/help/)

---

## 16) Quick Reference Cheat Sheet

### Daily

- Review new orders: WooCommerce > Orders
- Process and fulfill Processing orders; add notes as needed
- Reply to customer inquiries; monitor failed/held payments

### Weekly

- Add/update products, images, prices
- Review low/out-of-stock reports; reorder inventory
- Check abandoned carts (if plugin installed)

### Monthly

- Review Analytics for revenue, top products, conversion
- Test checkout flow and contact forms
- Apply updates in staging, then production

### Common Paths

- Add product: Products > Add New
- Edit product: Products > All Products > Edit
- Bulk edit: Products > All Products > Bulk actions > Edit
- Import/Export: Products > All Products > Import/Export
- View orders: WooCommerce > Orders
- Refund order: WooCommerce > Orders > Open order > Refund
- Coupons: Marketing > Coupons > Add coupon
- Shipping: WooCommerce > Settings > Shipping
- Payments: WooCommerce > Settings > Payments
- Taxes: WooCommerce > Settings > Tax
- Emails: WooCommerce > Settings > Emails
- Edit a page with Elementor: Pages > All Pages > Hover > Edit with Elementor
- Theme parts: Elementor > Theme Builder

### Gotchas

- Don’t purge checkout/cart pages from cache.
- Always set SKU and manage stock for trackable items.
- For variable products, set a price on each variation.
- If product visibility is wrong, check Catalog visibility and stock status.
- After major design changes, Regenerate CSS in Elementor Tools.

### Support Checklist (before escalating)

1. Reproduce the issue and capture the exact steps and URLs.
2. Confirm if it happens logged-in and logged-out, and across devices.
3. Clear caches and regenerate CSS; retest.
4. Temporarily deactivate the last changed plugin; retest.
5. Check WooCommerce status report (WooCommerce > Status) for red flags.

---

End of guide.

