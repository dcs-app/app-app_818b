# SEO Report for **Haveli Restaurant 3** (Restaurant / Café)

## 1. Meta Tags – What to Add to `<head>`

| Tag | Recommended Content | Length / Notes |
|-----|---------------------|----------------|
| **title** | `Haveli Restaurant – Authentic Indian Cuisine in Karnal` | 55‑60 characters |
| **meta description** | `Experience the rich flavors of Haveli Restaurant in Karnal. Enjoy veg & non‑veg dishes, a vibrant ambience, and easy online table reservations.` | 150‑160 characters |
| **charset** | `<meta charset="UTF-8">` | – |
| **viewport** | `<meta name="viewport" content="width=device-width, initial-scale=1">` | – |
| **robots** | `<meta name="robots" content="index, follow">` | – |
| **canonical** | `<link rel="canonical" href="https://www.havelirestaurant.com/index.html">` (adjust per page) | – |

### Open Graph (OG) Tags
```html
<meta property="og:title" content="Haveli Restaurant – Authentic Indian Cuisine in Karnal">
<meta property="og:description" content="Experience the rich flavors of Haveli Restaurant in Karnal. Enjoy veg & non‑veg dishes, a vibrant ambience, and easy online table reservations.">
<meta property="og:type" content="restaurant">
<meta property="og:url" content="https://www.havelirestaurant.com/[PAGE].html">
<meta property="og:image" content="https://placehold.co/1200x630/131921/FF9900?text=Haveli+Restaurant">
<meta property="og:site_name" content="Haveli Restaurant">
```
*Replace `[PAGE]` with the actual page filename (e.g., `menu.html`).*

### Twitter Card Tags
```html
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Haveli Restaurant – Authentic Indian Cuisine in Karnal">
<meta name="twitter:description" content="Experience the rich flavors of Haveli Restaurant in Karnal. Enjoy veg & non‑veg dishes, a vibrant ambience, and easy online table reservations.">
<meta name="twitter:image" content="https://placehold.co/1200x630/131921/FF9900?text=Haveli+Restaurant">
<meta name="twitter:site" content="@HaveliRestaurant">   <!-- placeholder -->
<meta name="twitter:creator" content="@HaveliRestaurant"> <!-- placeholder -->
```

## 2. Structured Data (JSON‑LD)

Add a `<script type="application/ld+json">` block on **every page** (adjust `url` and `image` per page).

### a) Organization / LocalBusiness (Restaurant)
```json
{
  "@context": "https://schema.org",
  "@type": "Restaurant",
  "name": "Haveli Restaurant",
  "url": "https://www.havelirestaurant.com",
  "logo": "https://placehold.co/400x300/FF9900/white?text=Haveli+Restaurant+Logo",
  "image": "https://placehold.co/1200x630/131921/FF9900?text=Haveli+Restaurant",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "[Street Address]",
    "addressLocality": "Karnal",
    "addressRegion": "Haryana",
    "postalCode": "132001",
    "addressCountry": "IN"
  },
  "telephone": "+91-XXXXXXXXXX",
  "servesCuisine": ["Indian", "North Indian"],
  "priceRange": "₹120–₹220",
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": [
        "Monday",
        "Tuesday",
        "Wednesday",
        "Thursday",
        "Friday",
        "Saturday"
      ],
      "opens": "11:00",
      "closes": "23:00"
    },
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": "Sunday",
      "opens": "12:00",
      "closes": "22:00"
    }
  ],
  "sameAs": [
    "https://www.facebook.com/HaveliRestaurant",
    "https://www.instagram.com/HaveliRestaurant",
    "https://twitter.com/HaveliRestaurant"
  ]
}
```

### b) WebSite with SearchAction (for the homepage)
```json
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "Haveli Restaurant",
  "url": "https://www.havelirestaurant.com",
  "potentialAction": {
    "@type": "SearchAction",
    "target": "https://www.havelirestaurant.com/search.html?q={search_term_string}",
    "query-input": "required name=search_term_string"
  }
}
```

### c) BreadcrumbList (add to each page)
```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "https://www.havelirestaurant.com/index.html"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "[Page Title]",
      "item": "https://www.havelirestaurant.com/[PAGE].html"
    }
  ]
}
```

### d) Menu (on `menu.html`)
```json
{
  "@context": "https://schema.org",
  "@type": "Menu",
  "name": "Haveli Restaurant Menu",
  "hasMenuSection": [
    {
      "@type": "MenuSection",
      "name": "Vegetarian",
      "hasMenuItem": [
        {
          "@type": "MenuItem",
          "name": "Paneer Butter Masala",
          "description": "Cottage cheese in a creamy tomato sauce",
          "offers": {
            "@type": "Offer",
            "priceCurrency": "INR",
            "price": "180"
          }
        }
        /* repeat for each veg item */
      ]
    },
    {
      "@type": "MenuSection",
      "name": "Non‑Vegetarian",
      "hasMenuItem": [
        {
          "@type": "MenuItem",
          "name": "Chicken Tikka Masala",
          "description": "Grilled chicken in spiced tomato gravy",
          "offers": {
            "@type": "Offer",
            "priceCurrency": "INR",
            "price": "210"
          }
        }
        /* repeat for each non‑veg item */
      ]
    }
  ]
}
```

## 3. Semantic HTML & Accessibility Recommendations

| Area | Recommendation |
|------|----------------|
| **Header** | Keep a single `<header>` element containing the sticky navigation bar. Ensure the “Reserve a Table” CTA is a `<a>` with `href="/reservation.html"` and a clear `aria-label`. |
| **Navigation** | Use a `<nav>` with an unordered list (`<ul><li><a>`) for the main menu. Add `role="menu"` and `aria-haspopup="true"` for dropdown parents. |
| **Main Content** | Wrap primary page content in `<main>`. Use proper heading hierarchy (`<h1>` for page title, `<h2>` for sections, etc.). |
| **Menu Page** | Use `<section>` for Veg and Non‑Veg groups, each with a `<h2>`. Each dish should be a `<article>` with `<h3>` (dish name), `<p>` (description), and `<span class="price">`. |
| **Gallery** | Use `<figure>` with `<img>` and `<figcaption>` for each photo. Provide descriptive `alt` text. |
| **Reservation Form** | Use `<form>` with semantic `<label>` elements linked via `for`/`id`. Add `required` attributes, proper input types (`email`, `tel`, `date`, `time`, `number`). Include `aria-live="polite"` region for success toast. |
| **Footer** | Use a single `<footer>` element. Include opening hours in a definition list (`<dl>`), contact info in `<address>`, and a simple navigation list for quick links. |
| **ARIA** | Add `role="navigation"` to `<nav>`, `role="contentinfo"` to `<footer`, and appropriate `aria-label`s for interactive elements. |
| **Keyboard** | Ensure all dropdowns and the reservation modal are reachable via `Tab` and can be closed with `Esc`. |

## 4. Image Optimization

1. **Hero / Banner** – Use a placeholder image with appropriate dimensions (e.g., `1200x500`) and compress to WebP. Example URL: `https://placehold.co/1200x500/131921/FF9900?text=Haveli+Restaurant+Banner`.
2. **Menu Item Images** – Use `placehold.co` with product‑specific text, e.g., `https://placehold.co/400x300/FF9900/white?text=Paneer+Butter+Masala`.
3. **Gallery** – Use `placehold.co/800x600/131921/FF9900?text=Gallery+Image+1` etc. Ensure `alt` attributes describe the scene (e.g., “Spiced chicken biryani served on a copper plate”).
4. **Lazy‑load** all images with `loading="lazy"` to improve LCP.

## 5. Performance & Core Web Vitals

| Metric | Target | Action |
|--------|--------|--------|
| **Largest Contentful Paint (LCP)** | < 2.5 s | - Serve hero image in optimized WebP.<br>- Preload critical CSS (`<link rel="preload" as="style">`). |
| **Cumulative Layout Shift (CLS)** | < 0.1 | - Reserve image dimensions (`width`/`height` attributes).<br>- Avoid layout‑shifting UI changes. |
| **First Input Delay (FID)** | < 100 ms | - Keep JavaScript minimal (reservation form validation only).<br>- Defer non‑critical scripts. |

## 6. URL Structure & Linking

- Use clean, descriptive URLs as listed in the sitemap (`/menu.html`, `/reservation.html`, etc.).
- Ensure every internal link uses a trailing `.html` extension to match the static site setup.
- Add `rel="noopener noreferrer"` to any external links.

## 7. Social Sharing Preview

- Verify OG and Twitter tags with Facebook Sharing Debugger and Twitter Card Validator.
- Use the same placeholder image (`1200x630`) for both platforms to ensure a consistent preview.

## 8. Sitemap & Robots.txt

- The generated `sitemap.xml` (see above) includes all primary pages and is referenced in `robots.txt`.
- Keep `robots.txt` simple (`Allow: /`) unless you need to block admin or test pages later.

## 9. Next Steps for Front‑End Team

1. **Insert meta tags** into each HTML `<head>` according to the table in Section 1.
2. **Add JSON‑LD scripts** just before the closing `</head>` tag.
3. **Apply semantic HTML** changes (header, nav, main, sections, footer) as per Section 3.
4. **Replace placeholder images** with real photos later, but keep the `placehold.co` URLs now to satisfy SEO and performance checks.
5. **Test** with Google’s Rich Results Test, PageSpeed Insights, and mobile‑friendly tools.
6. **Iterate**: after real images and content are added, update OG/Twitter image URLs and schema `image` fields.

--- End of Report ---