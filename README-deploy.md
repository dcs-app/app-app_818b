# Deploy to Vercel

1. Fork or clone the repository and push it to GitHub.  
2. In Vercel, click **New Project** → **Import Git Repository** and select the repo.  
3. Vercel will auto‑detect a static‑HTML project; keep the default **Build & Output Settings** (no build command, output directory is `/`).  
4. The existing `vercel.json` contains URL rewrites so that `/menu`, `/reservation`, and `/contact` resolve to their respective `.html` files. No further configuration is required.  
5. Click **Deploy**. Vercel will build and publish the site automatically.

# Environment Variables

| Variable | Description | Required? |
|----------|-------------|-----------|
| *(none)* | The site is fully static and does not use any server‑side services. | No |

# First‑time Setup

- No database or backend services are needed.  
- Verify that the placeholder contact information (phone, email, address) in `reservation.html` and `contact.html` is replaced with the client’s real details.  
- If you wish to customize images, replace the placeholder URLs in the HTML files with your own image URLs.  

Your static restaurant site is now live on Vercel. Enjoy!