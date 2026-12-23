# Lions Marathon Mannarkkad 2K27 - Flipbook Brochure

Static site. No build step.

- `index.html` - flipbook (all 6 pages embedded, Register Now buttons link to the official ticketprix page)
- `downloads/Lions-Marathon-Brochure.pdf` - digital PDF
- `vercel.json` - Vercel settings

## Deploy on Vercel
1. Import this GitHub repo in Vercel.
2. Framework Preset: **Other**. Build Command: empty. Output Directory: `.` (root).
3. Deploy. Add the client's custom domain under Settings > Domains.

## Update
Replace `index.html`, commit and push. Vercel redeploys automatically.
