# Project: Haveli Restaurant 3

## Tech Stack

**Framework:** static-html  
**State:** none  
**Styling:** vanilla-css  
**Data:** none  
**Auth:** none

## Database Schema
No database — static content only

## API Endpoints
No backend — static site with client-side reservation form behaviour (no server persistence by default)

## Frontend Components / Pages
- index — Landing page: hero, opening hours, reservation CTA, highlights (menu categories), gallery teaser, testimonials / trust
- menu — Full menu with Veg / Non‑Veg sections, allergen labels, placeholder price ranges
- reservation — Reservation form (date, time, party size, contact) with client-side validation and success toast
- contact — Contact details, map embed placeholder, hours, phone, email, and contact form

## Critical Requirements
1. Persistent "Reserve a Table" CTA visible in header and on every page linking to /reservation.html.  
2. Menu page must show veg/non‑veg separation, allergen/dietary labels, and placeholder price ranges (e.g., ₹120–₹220).  
3. Reservation form with client-side validation, accessible success message, and non-blocking simulated submit (no fake confirmations).  
4. Footer must include opening hours and a map embed placeholder for Karnal; contact info placeholders left for client to replace.  
5. Images loaded via Unsplash/Picsum strategy with specific keywords and fallback color.

## Complexity Rating
Simple — Static multi‑page restaurant site with a small set of interactive client-side features (reservation form, light gallery, map placeholder).