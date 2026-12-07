# ZedRoof Zambia — reject mabati website

**Brand:** ZedRoof Zambia  
**Tagline:** Strong Roofs. Smart Zed Prices.  

A lightweight, mobile-first static website starter for a Zambian reject/off-grade roofing-sheet supplier.

## Included pages
- Home
- Shop / product catalogue
- Product detail (query-driven)
- How grading works
- Pricing & bulk discounts
- Delivery & group delivery
- How to order
- About
- Project gallery / testimonials
- FAQ
- Contact / WhatsApp enquiry form
- Terms of sale
- Returns & warranty
- Privacy policy

## Before going live — required replacements
Search all files for `YOUR`, `ADD`, `XXXXXXXX`, `Confirm`, `Price on request`, and `placeholder`.
1. Replace business name, logo initials, phone and WhatsApp number in the header/footer and `assets/site.js`.
2. Add the real yard address, opening hours, verified coverage and contact email.
3. Replace sample products with actual stock: profile, gauge/thickness, length, colour, grade, defects, sheet price, bundle price and stock.
4. Add real photos of actual stock and defects. Do not use generic photos as evidence of the current batch.
5. Add genuine testimonials only with customer permission.
6. Confirm the 20+ sheet free-delivery policy, coverage, route schedule and group-delivery threshold operationally.
7. Add official MTN MoMo, Airtel Money and bank payment instructions only after verifying account ownership. Never place secret credentials in frontend code.
8. Review terms, returns/warranty and privacy policy with a Zambian legal professional.
9. Test on real Android phones and slow mobile connections, check every link, and enable HTTPS.

## WhatsApp and enquiry behaviour
- WhatsApp links are wired to `CONFIG.whatsapp` in `assets/site.js`.
- The contact form validates required fields in the browser and opens WhatsApp with the enquiry prefilled. It does not send email/SMS, save data to a database, or guarantee delivery.
- The quantity checker shows the stated 20+ sheet free-delivery rule. Under 20 sheets it directs customers to enquire about group delivery. It does not show live group counts or reserve delivery.

## Payment gateway and backend
No payment gateway is connected. Activate a Zambian-supported provider (for example, Flutterwave or DPO/PesaPal) after merchant onboarding and verification of ZMW/mobile-money support, fees, settlement, refunds and chargebacks. Do not collect card details directly on this site.
For owner notifications and live stock/group-delivery counters, add a secure backend or CMS/database in Phase 2. Keep API keys and payment credentials server-side.

## Hosting
This is a static site and can be hosted on Netlify, Cloudflare Pages or standard HTTPS hosting. Upload the contents of this folder (not the parent folder) as the site root. Configure a custom domain and HTTPS.

## SEO
Each page has a title and meta description. Add Google Business Profile, Search Console, Analytics/Meta Pixel only after the business has accurate public details and a suitable privacy notice. Add LocalBusiness and Product structured data only after real business address, prices and product attributes are available.
