# OJ Ventures Real Estate Website

A responsive website starter for OJ Ventures, Ibadan, Nigeria.

## Included
- Responsive public-facing website (`index.html`)
- Property search/filter interface
- WhatsApp enquiry links and contact form handoff
- Property listing dashboard (`admin.html`)
- Add, edit, delete and change listing status
- SEO basics and mobile navigation

## Run locally
You can open `index.html` directly in a browser, or serve the folder with a local static server.

## Important launch notes
This package is a front-end starter. The admin dashboard currently uses browser `localStorage` for demonstration. That means:
- Listings are saved only in the browser/device where they are entered.
- There is no secure admin authentication.
- There is no shared database or cloud image storage.
- Clearing browser data can remove locally saved listings.

Before using this as a live business system, connect a backend such as Supabase:
1. Create a `properties` table and storage bucket for property images.
2. Enable authentication for approved administrators only.
3. Add row-level security policies so public visitors can read only available listings and only authenticated admins can create/update/delete.
4. Replace the localStorage functions in `app.js` and `admin.js` with database calls.
5. Configure production domain, analytics, backups and privacy/terms pages.

## Business details used
OJ VENTURES  
Shop 2, Bus Stop, Kuola Aba Panu, Akala Express, Ibadan, Oyo State, Nigeria  
Phone / WhatsApp: +234 907 994 8983

The supplied business description did not include verified property inventory, prices, testimonials, operating hours or registration details. The site therefore starts with an honest empty property state. Add only genuine listings and approved business claims.

## Images
The design uses remote Unsplash image URLs as illustrative architectural photography. They are not represented as OJ Ventures listings. For launch, replace them with properly licensed or client-approved imagery.
