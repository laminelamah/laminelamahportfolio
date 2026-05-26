# 🚀 Deployment Guide — Lamine Lamah Portfolio

## Files Included
- `index.html` — The complete portfolio (single file, no dependencies)

---

## ✅ Option 1: GitHub Pages (FREE — Recommended)

1. Create a free account at https://github.com
2. Create a new repository named: `lamine-lamah` (or your username)
3. Upload `index.html` to the repository root
4. Go to **Settings → Pages**
5. Source: **Deploy from branch → main → / (root)**
6. Click **Save**
7. Your site is live at: `https://yourusername.github.io/lamine-lamah`

**Custom domain:** Buy a domain (e.g. laminelaweb.com) and add a CNAME file.

---

## ✅ Option 2: Netlify Drop (FREE — Instant, 30 seconds)

1. Go to https://netlify.com/drop
2. Drag & drop your `index.html` file
3. Done — live URL instantly provided
4. Upgrade free account for a custom domain

---

## ✅ Option 3: Vercel (FREE)

1. Create account at https://vercel.com
2. Click "Add New → Project"
3. Import from GitHub (recommended) or drag and drop
4. Deploy — live in under 60 seconds

---

## ✅ Option 4: Cloudflare Pages (FREE — Fastest CDN)

1. Go to https://pages.cloudflare.com
2. Connect GitHub or upload directly
3. Deploy — served on Cloudflare's global CDN

---

## 🔧 Customization Checklist

Before publishing, update these in `index.html`:

| Item | Location | Action |
|------|----------|--------|
| Email | Contact section | Replace `lamine.lamah@email.com` |
| LinkedIn URL | Contact social links | Replace `href="#"` |
| GitHub URL | Contact social links | Replace `href="#"` |
| Instagram URL | Contact social links | Replace `href="#"` |
| CV file | Hero button | Add `cv.pdf` to same folder or update link |
| Photo | About section | Replace monogram with `<img>` tag |

---

## 📸 Adding a Real Photo

In the `about-frame` div, replace:
```html
<div class="about-monogram">LL</div>
```
With:
```html
<img src="photo.jpg" alt="Lamine Lamah" style="width:100%;height:100%;object-fit:cover;position:absolute;inset:0;" />
```

---

## 📄 Adding a Real CV

1. Export your CV as `cv.pdf`
2. Place it in the same folder as `index.html`
3. The download button already points to `cv.pdf` ✓

---

## 🔌 Making the Contact Form Work

The form currently simulates submission. To receive real emails, integrate one of:

**Option A: Formspree (Free)**
1. Sign up at https://formspree.io
2. Create a form, get your form ID (e.g. `xpzgvklw`)
3. In `index.html`, find the `<form>` tag and add: `action="https://formspree.io/f/YOUR_ID" method="POST"`
4. Remove the JS form simulation (the `form.addEventListener('submit', ...)` block)

**Option B: EmailJS (Free)**
Follow docs at https://emailjs.com — works entirely client-side, no backend needed.

---

## ⚡ Performance Tips

- The site loads with zero external JS dependencies
- Only Google Fonts is loaded externally
- For even faster load, download fonts and host locally
- All animations use CSS transitions (GPU-accelerated)

---

## 🌐 SEO Checklist

- [x] Meta description
- [x] OpenGraph tags
- [x] Semantic HTML5 structure
- [x] Proper heading hierarchy (h1 → h2 → h3)
- [x] Alt text ready for images
- [ ] Add Google Analytics (optional): paste GA4 script before `</head>`
- [ ] Submit sitemap to Google Search Console after deployment

---

Good luck, Lamine! 🌟
