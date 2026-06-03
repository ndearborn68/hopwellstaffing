# Hopwell Staffing — Website

Static multi-page marketing site for **hopwellstaffing.com**. Plain HTML/CSS/JS — no build step, no dependencies. Hosts on any static host.

## Pages
| File | Page |
|------|------|
| `index.html` | Home |
| `services.html` | Services (6 service sections, anchor-linked) |
| `employers.html` | For Employers (+ request-talent form) |
| `job-seekers.html` | For Job Seekers (+ apply form) |
| `about.html` | About / values / team |
| `contact.html` | Contact (form, info, FAQ) |
| `404.html` | Not-found page |

Supporting: `css/styles.css`, `js/main.js`, `assets/favicon.svg`, `robots.txt`, `sitemap.xml`.

## Run locally
```bash
cd hopwellstaffing
python3 -m http.server 8080
# open http://localhost:8080
```

## ⚠️ Placeholder content — replace before going live
All copy is generated placeholder text. Update:
- **Contact info** — phone `(555) 123-4567`, `hello@hopwellstaffing.com`, and the office address (appears in the footer of every page + `contact.html`).
- **Stats** — `15k+ placements`, `500+ clients`, `92%`, `4.8/5`, etc. are illustrative.
- **Testimonials & team** — names/quotes are fictional.
- **Logo** — currently a text mark ("H" + Hopwell Staffing). Drop a real logo into `assets/` and swap the `.logo` markup.
- **Industries/services** — adjust to what Hopwell actually offers.

## ⚠️ Forms are front-end only
The three forms (employer request, job application, contact) validate and show a success message but **do not send anything**. Wire them to a backend to receive submissions. Easiest options:
- **Netlify Forms** — add `netlify` to each `<form>` tag (and a hidden `form-name` field). Zero backend code.
- **Formspree** — set `action="https://formspree.io/f/XXXX"` and `method="POST"` on each form, remove the `data-mock` attribute (or keep JS and POST via fetch).
- **Your own endpoint / CRM** — point the form `action` at it.

The job-seeker form has a résumé file input; most form backends need their file-upload feature enabled to capture it.

## Deploy
This site can be dropped on Netlify, Vercel, Cloudflare Pages, GitHub Pages, or any S3/static host. A `CNAME` file is included for the custom domain `hopwellstaffing.com` (used by GitHub Pages; harmless elsewhere).

Point the domain's DNS at your chosen host and you're live.
