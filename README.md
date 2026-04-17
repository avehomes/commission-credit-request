# Commission Credit Letter Request

An internal agent resource page for **Avenue Homes LLC** explaining what a Commission Credit Letter Request is, the broker approval process, and how to submit one.

Live page includes:

- Definition of a Commission Credit Letter Request and why broker approval is legally required
- 3-step process overview (Submit → Review → Apply at closing)
- Key points covering lender approval, required letter contents, and who benefits
- 24-hour review timeline callout with a direct link to the submission form
- Bilingual support (English / Spanish) via an EN/ES toggle
- Fully responsive, single-file HTML (no build step, no dependencies)

---

## Design system

Matches the Avenue Homes brand palette and typography used across internal agent resources:

| Token | Value |
|---|---|
| Forest (primary) | `#044236` |
| Forest deep | `#03332a` |
| Copper (accent) | `#9b6b43` |
| Copper light | `#b8835a` |
| Cream lightest | `#faf8f5` |
| Cream mid | `#e8e4dc` |
| Charcoal | `#1a1a18` |

Typography is **Lato** (300 / 400 / 700) throughout, loaded from Google Fonts.

---

## Deploying to GitHub Pages

1. Create a new GitHub repository (e.g. `commission-credit-letter`).
2. Upload `index.html` and `README.md` to the repo root.
3. In the repo, go to **Settings → Pages**.
4. Under **Source**, select **Deploy from a branch**.
5. Choose the `main` branch and `/ (root)` folder, then **Save**.
6. Within a minute or two, the page will be live at:

   ```
   https://<your-username>.github.io/commission-credit-letter/
   ```

To use a custom domain (e.g. `resources.avenuehomes.net`), add a `CNAME` file to the repo root containing just the domain, then configure the DNS CNAME record to point to `<your-username>.github.io`.

---

## Editing

Everything lives in a single `index.html` file — styles, markup, and the EN/ES toggle script are all inline. To update:

- **Copy changes**: edit the text inside `<span data-lang="en">` / `<span data-lang="es">` pairs.
- **Submission form link**: search for `leadconnectorhq.com` and replace with the new form URL.
- **Colors**: update the CSS variables in the `:root` block at the top of the `<style>` tag.

---

## File structure

```
.
├── index.html      # The page (single-file, no dependencies)
└── README.md       # This file
```

---

*Avenue Homes LLC · Tampa · Cape Coral · Miami*
