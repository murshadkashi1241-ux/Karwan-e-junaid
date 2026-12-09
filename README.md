# Karwan e Junaid

**Discover More. Travel Beyond.**

A responsive, editorial-grade Umrah pilgrimage and international travel booking website built with React, TypeScript, Vite, Tailwind CSS, React Router, and Lucide React.

---

## Project Structure

- `src/data/siteConfig.ts` — Editable brand settings, contact details, social links, promotional banner copy, and company values.
- `src/data/destinations.ts` — Curated Umrah sanctuary cities (Makkah & Madinah) and international destinations with seasonal insights and travel logistics.
- `src/data/editorial.ts` — Umrah packages, international travel packages, travel experiences, seasonal offers, journal articles, and FAQs.
- `src/components/` — Reusable UI components (`Header`, `MobileNavigation`, `HeroSection`, `BookingSearch`, `TrustFeatures`, `PopularDestinations`, `UmrahShowcase`, `DestinationGrid`, `PromotionalBanner`, `TravelExperiences`, `TravelBlog`, `AboutSection`, `Newsletter`, `Footer`, `VisualAssetRenderer`).
- `src/pages/` — Complete multi-page views (`Home`, `Destinations`, `DestinationDetail`, `Experiences`, `Packages`, `SpecialOffers`, `Blog`, `BlogArticle`, `About`, `Contact`, `FAQs`, `PrivacyPolicy`, `Terms`).
- `public/.htaccess` — Apache rewrite rules for single-page application routing on Hostinger shared/cloud hosting.

---

## Local Development

### Prerequisites

- Node.js 20+
- npm 10+

### Installation & Dev Server

```bash
npm install
npm run dev
```

The development server starts on `http://localhost:3000`.

---

## Production Build

```bash
npm run build
```

Vite outputs the production bundle—including `public/.htaccess`, `robots.txt`, `sitemap.xml`, and `src/assets/`—into the `dist/` directory.

You can preview the production bundle locally with:

```bash
npm run preview
```

---

## Deploying to Hostinger

1. Run `npm run build` locally (or configure Hostinger's Git deployment / Node build step to run `npm install && npm run build`).
2. Upload the **entire contents of the `dist/` folder** into your Hostinger domain's `public_html/` directory (via File Manager, FTP/SFTP, or Git deployment).
3. Verify that the `.htaccess` file from `dist/.htaccess` is present in `public_html/.htaccess`. It ensures nested client routes such as `/destinations/santorini` or `/blog/discover-the-magic-of-the-swiss-alps` resolve cleanly without 404 errors on page refresh.
4. Update `public/sitemap.xml` with your live domain URL before publishing.

---

## Environment Variables & Future Service Integrations

- Never commit secrets or API keys in client-side code. Any public client configuration in Vite must use the `VITE_` prefix (see `.env.example`).
- **Site Configuration**: Update placeholder contact details, social URLs, and seasonal offers in `src/data/siteConfig.ts`.
- **Booking / Trip Inquiry Workflow**: Currently, the search bar filters local destinations/packages and routes into an honest trip proposal inquiry workflow (`src/pages/ContactPage.tsx`) that validates inputs, stores drafts locally, and offers a direct `mailto:` handoff. To connect a live booking provider or CRM (e.g., Sabre, Amadeus, HubSpot, or a custom backend route), replace the submit handler in `ContactPage.tsx` with a `fetch()` call to your server endpoint.
- **Newsletter Service**: `src/components/Newsletter.tsx` validates emails and privacy consent locally. Connect it to Mailchimp, Brevo, ConvertKit, or Resend via a server-side endpoint (`POST /api/newsletter`) in production.
