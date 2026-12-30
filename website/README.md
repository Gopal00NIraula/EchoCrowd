# EchoCrowd website (`echocrowd.app`)

Static site for **EchoCrowd** — landing page, public Android APK download, store-required
legal pages and `app-ads.txt`. Plain HTML, CSS and a small vanilla JS file. No build step,
no framework, no trackers, no analytics, no cookies.

Hosting target: **Cloudflare Pages** for the site + **Cloudflare R2** for the APK, both on
the free tier.

> **Repo status:** GitHub repository `Gopal00NIraula/EchoCrowd` currently contains **only
> this website** (`website/` + the root `.gitignore`). The Flutter app is not published to
> GitHub yet, so paths mentioned below like `../PRIVACY-POLICY.md`, `../pubspec.yaml` and
> `build/app/outputs/...` refer to the local project until the app code is added.

## Files

| Path | Served at | Purpose |
| --- | --- | --- |
| `index.html` | `/` | Landing page: hero, Android APK download, how it works, real app screens, features, pricing, FAQ |
| `privacy.html` | `/privacy` | Privacy Policy — **exact text** from `../PRIVACY-POLICY.md` |
| `terms.html` | `/terms` | Terms of Use — **draft**, clearly marked for review |
| `delete-account.html` | `/delete-account` | Account deletion page required by Google Play / the App Store |
| `404.html` | any missing URL | Friendly not-found page (used automatically by Cloudflare Pages) |
| `app-ads.txt` | `/app-ads.txt` | AdMob `app-ads.txt` — **placeholder publisher ID, replace it** |
| `assets/css/site.css` | — | One shared stylesheet for every page. HTML links it as `site.css?v=YYYYMMDD`; bump the query string in all HTML files whenever CSS changes so cached copies refresh. |
| `assets/js/site.js` | — | Mobile nav, scroll reveal, FAQ accordion, copy-checksum button |
| `assets/fonts/` | — | Self-hosted Inter (400/500/600/700), subset Latin, woff2 |
| `assets/img/` | — | Brand art derived from `../logo.webp` / `../BrandMark.webp`, app screenshots, OG image, icons |
| `favicon.ico`, `apple-touch-icon.png` | root | Root icon files |
| `robots.txt`, `sitemap.xml`, `site.webmanifest` | root | SEO / PWA basics |
| `_headers` | — | Security + cache headers (Cloudflare Pages and Netlify both read it) |
| `.nojekyll` | — | Keeps the folder static if ever pushed to GitHub Pages |

Clean URLs (`/privacy`, `/terms`, `/delete-account`) work automatically on Cloudflare Pages,
Netlify and GitHub Pages: the host serves `privacy.html` for `/privacy`, and so on.

## Preview locally

Any static server works. To check the clean URLs exactly as production serves them:

```powershell
cd website
npx serve .
# open http://localhost:3000
```

or, without clean URLs:

```powershell
cd website
python -m http.server 8000
# open http://localhost:8000/index.html, /privacy.html, /terms.html, /delete-account.html
```

The **Download for Android (APK)** button points at
`https://download.echocrowd.app/latest.apk`, so it will not resolve until the R2 step below
is done. That is expected.

---

## 1. Deploy the site to Cloudflare Pages

You need a free Cloudflare account with `echocrowd.app` added as a zone (see step 2).

### Option A — Direct Upload (simplest, no Git needed)

1. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Upload assets**.
2. Project name: `echocrowd` (the temporary URL becomes `echocrowd.pages.dev`).
3. Drag the **contents of the `website/` folder** (not the folder itself, so `index.html`
   sits at the upload root) into the upload area. Or with Wrangler:

   ```powershell
   cd website
   npx wrangler pages deploy . --project-name=echocrowd
   ```

4. Deploy. Later updates: run the same upload / `wrangler pages deploy .` again.

### Option B — Git integration (auto-deploy on push)

1. The repository is already on GitHub at `Gopal00NIraula/EchoCrowd` (add or push
   updates with `git push` from the local project folder).
2. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Pick the repository and set:
   - **Framework preset:** `None`
   - **Build command:** leave empty
   - **Build output directory:** `website`
4. Save and deploy. Every push to the production branch re-deploys automatically.
   Remember to still upload the APK to R2 separately (it is not part of the Pages deploy).

No environment variables, build plugins or redirects file are needed. `_headers` is picked
up automatically.

## 2. Connect `echocrowd.app` and enable HTTPS

Easiest path: use **Cloudflare DNS** for the domain (free).

1. Buy / keep the domain at your registrar. In Cloudflare: **Add a domain** → enter
   `echocrowd.app` → choose the **Free** plan.
2. Cloudflare shows two nameservers (for example `ana.ns.cloudflare.com` and
   `bob.ns.cloudflare.com`). In your **registrar's** dashboard, replace the domain's
   nameservers with those two. Wait for Cloudflare to show the zone as **Active**
   (usually minutes, can take a few hours).
3. In **Workers & Pages → echocrowd → Custom domains → Set up a custom domain**, add:
   - `echocrowd.app` (apex — this is the URL the stores and AdMob check)
   - `www.echocrowd.app` (optional — also attach it, then add a redirect rule below)
   Cloudflare Pages `_redirects` cannot do domain-level redirects, and attaching both hostnames
   does **not** redirect `www` automatically (it serves a 200 copy of the site), so add a
   Cloudflare **Redirect Rule** once:
   - Dashboard → the `echocrowd.app` zone → **Rules → Redirect Rules → Create rule**.
   - Rule name: `www to apex`.
   - When incoming requests match: custom filter expression
     `http.host eq "www.echocrowd.app"`.
   - Then: **Dynamic redirect**, expression
     `concat("https://echocrowd.app", http.request.uri.path)`, status **301**, preserve query
     string enabled.
   - All pages have a `<link rel="canonical" href="https://echocrowd.app/...">` tag as a
     second line of defence, but the rule is what makes `www` redirect properly for SEO.
4. Cloudflare creates the DNS records automatically when the zone is on Cloudflare.
   For reference, the records look like:

   | Type | Name | Target | Proxy |
   | --- | --- | --- | --- |
   | CNAME | `@` (apex flattening) | `echocrowd.pages.dev` | Proxied |
   | CNAME | `www` | `echocrowd.pages.dev` | Proxied |

   If you keep DNS at another provider instead, create `CNAME www → echocrowd.pages.dev`
   and an apex `ALIAS`/`ANAME` (or Cloudflare CNAME flattening) to the same target; some
   registrars cannot flatten an apex CNAME — in that case moving DNS to Cloudflare is the
   simplest fix.
5. **HTTPS:** Cloudflare issues the certificate automatically for Pages custom domains.
   Check **SSL/TLS → Overview** is **Full (strict)**, and turn on
   **SSL/TLS → Edge Certificates → Always Use HTTPS** (and optionally HSTS after you have
   tested the site). Wait until the certificate status for both hostnames is **Active**.
6. Verify in a browser:
   - `https://echocrowd.app/`
   - `https://echocrowd.app/privacy`
   - `https://echocrowd.app/terms`
   - `https://echocrowd.app/delete-account`
   - `https://echocrowd.app/app-ads.txt`
   - `http://echocrowd.app/` should redirect to `https://`.
   - `https://www.echocrowd.app/` and `https://www.echocrowd.app/privacy` should return a
     `301` to the same path on `https://echocrowd.app/...`, once the Redirect Rule above is
     saved. Check with:
     ```powershell
     curl.exe -sS -o NUL -w "%{http_code} %{redirect_url}`n" https://www.echocrowd.app/
     ```

Store review also expects the pages to return `200` at the exact clean URLs, so keep the
filenames as they are (`privacy.html` → `/privacy`, etc.).

## 3. Host the APK on Cloudflare R2 (`download.echocrowd.app`)

The arm64 APK is about **40 MB**, which is over the **25 MB per-file limit** of Cloudflare
Pages. R2's free tier (10 GB storage, no egress fees) hosts it on a separate subdomain.
Old versions are kept forever under versioned names; the website button always uses one
stable **`latest.apk`** link.

### Create the bucket and public subdomain

1. Cloudflare dashboard → **R2 Object Storage** → **Create bucket**.
   Bucket name: `echocrowd-downloads` (any name works, remember it for Wrangler).
2. Open the bucket → **Settings** → **Custom Domains** → **Connect domain** →
   `download.echocrowd.app`. Cloudflare creates the DNS record and TLS certificate
   automatically because the zone is already on Cloudflare. Wait until the domain shows
   **Active**.
3. No CORS or Worker is required — the site uses a plain download link (`<a href>`).
   Keep the bucket **private** otherwise (no `r2.dev` public bucket URL is needed).

### Upload the current APK (v1.1.0)

Current file (39.56 MB, 41,482,792 bytes, built 29 Dec 2026):

```
build/app/outputs/flutter-apk/app-arm64-v8a-release.apk
```

(Identical SHA-256 to `EchoCrowd-PARTY-TEST-Dec29.apk` in the repo root:
`17c469cb3f43fa3fc93b02da059ddc87e87a60df6d40b5ff8fcd2fbd9b163a19`.)

> This is the party-test build (ads and billing are still disabled stubs). Re-upload the
> real-services release below when it is ready, using the same steps with the new version
> number and checksum.

**With Wrangler (recommended):**

```powershell
cd C:\Users\gopal\Desktop\Development\EchoCrowd
npx wrangler login   # first time only

# 1) Versioned archive copy — never overwrite an old version
npx wrangler r2 object put echocrowd-downloads/EchoCrowd-v1.1.0.apk `
  --file "build/app/outputs/flutter-apk/app-arm64-v8a-release.apk" `
  --content-type "application/vnd.android.package-archive" `
  --cache-control "public, max-age=31536000, immutable" `
  --remote

# 2) Stable "latest" copy that the website button points to — overwrite on each release
npx wrangler r2 object put echocrowd-downloads/latest.apk `
  --file "build/app/outputs/flutter-apk/app-arm64-v8a-release.apk" `
  --content-type "application/vnd.android.package-archive" `
  --cache-control "public, max-age=60" `
  --remote
```

**Or in the dashboard:** R2 → `echocrowd-downloads` → **Upload**, once with the name
`EchoCrowd-v1.1.0.apk` and once as `latest.apk` (re-upload replaces `latest.apk`). Set the
content type to `application/vnd.android.package-archive` if the dashboard asks.

Check:

- `https://download.echocrowd.app/EchoCrowd-v1.1.0.apk` → downloads the 39.56 MB APK.
- `https://download.echocrowd.app/latest.apk` → same file.
- `(Get-FileHash -Algorithm SHA256 <downloaded file>).Hash` matches the checksum shown on
  the home page.

### Publish a future APK version (checklist)

1. Bump `version:` in `../pubspec.yaml` (e.g. `1.2.0+3`) and build the signed arm64 APK
   (see the root `README.md` / `tool/build_release.ps1`).
2. `Get-FileHash -Algorithm SHA256 <apk>` and note the size.
3. Upload `EchoCrowd-v1.2.0.apk` to R2 (new name, never overwrite old versions).
4. Upload the same file as `latest.apk` (overwrite).
5. Edit `index.html` (search for `v1.1.0`):
   - `.download-meta`: update version, size, date (keep `arm64`).
   - `.checksum code` and the button's `data-copy="..."`: replace the SHA-256 with the
     lowercase hash.
   - The button `href` stays `https://download.echocrowd.app/latest.apk`.
   - Optional: update `downloadUrl` in the JSON-LD block near the top.
6. Update `sitemap.xml` `<lastmod>` if the page changed meaningfully.
7. Re-deploy the Pages site (Direct Upload: run `wrangler pages deploy .` again; Git:
   push).
8. Hard-refresh `https://echocrowd.app/` and confirm the new version, size and checksum.

### Fallback: GitHub Releases (if R2 setup stalls)

1. Create a GitHub release tagged e.g. `v1.1.0` in your repository and attach
   `EchoCrowd-v1.1.0.apk` (keep every old release attached — never replace old assets).
2. Copy the release asset URL (for example
   `https://github.com/<user>/<repo>/releases/download/v1.1.0/EchoCrowd-v1.1.0.apk`).
3. In `index.html`, point the download button `href` at that URL and update the JSON-LD
   `downloadUrl`. If you want a stable `latest` link without R2, either create a GitHub
   release tagged `latest` and re-upload the newest APK under that tag, or update the URL
   in `index.html` on every release.

## 4. Paste your AdMob publisher ID into `app-ads.txt`

`website/app-ads.txt` currently contains one placeholder line:

```
google.com, pub-XXXXXXXXXXXXXXXX, DIRECT, f08c47fec0942fa0
```

1. Find your **publisher ID** in AdMob (it looks like `pub-1234567890123456`, 16 digits).
2. Replace only `pub-XXXXXXXXXXXXXXXX` in `website/app-ads.txt`. Keep
   `google.com`, `DIRECT` and the Google TAG ID `f08c47fec0942fa0` exactly as they are.
   One line per ad network; a trailing newline is fine.
3. Deploy the site again. (No Pages rebuild is needed if using Direct Upload — run
   `wrangler pages deploy .`; Git integration deploys on push.)
4. Verify `https://echocrowd.app/app-ads.txt` returns the line as plain text — not
   HTML, not the home page. If you see the home page, the file was uploaded in the wrong
   folder. The `app-ads.txt` developer website host must also match the website URL on
   the Play Store / App Store listing (`echocrowd.app`).

## 5. Editing the legal pages

- **Privacy (`privacy.html`):** the body is copied word-for-word from
  `../PRIVACY-POLICY.md`. If the policy changes, edit `PRIVACY-POLICY.md` first, then
  mirror the change in `privacy.html` (update the effective date in the header too) — do
  not paraphrase. Anchor links on the page use the section names.
- **Terms (`terms.html`):** currently a **draft**. It shows a visible "Draft" banner and
  title chip, a `DRAFT for Gopal's review` HTML comment, and `<meta name="robots"
  content="noindex">`. After you (and ideally a lawyer) review it:
  1. edit the wording as needed,
  2. remove the `.draft-banner` block, the two `<span class="draft-chip">Draft</span>`
     chips, the `DRAFT for Gopal's review` comment and the `noindex` meta tag,
  3. change "Draft updated:" to "Last updated:" and update the `<title>` / social titles
     if you want "Draft" removed from them too,
  4. re-deploy.
- **Delete account (`delete-account.html`):** covers deleting in the app
  (Settings → Account & plans → Delete account), emailing `support@echocrowd.app`, what
  is deleted, what purchase records are kept, and the 30-day timeline. Keep this in sync
  with the app's account screen if the menu wording changes.

## 6. Notes for the store / AdMob review

- The store-required URLs are live at:
  - Privacy policy: `https://echocrowd.app/privacy`
  - Account deletion: `https://echocrowd.app/delete-account`
  - Terms: `https://echocrowd.app/terms`
  - `https://echocrowd.app/app-ads.txt`
- No fake store badges are shown anywhere; the site says "Coming soon to Google Play and
  the App Store" until the apps are actually listed.
- The site sets **no cookies, no analytics and no third-party requests** — Inter is
  self-hosted, the only outbound links are mailto/YouTube terms and the APK download.
- When the apps are listed, replace the "Coming soon" pills (hero, pricing section and
  closing CTA) with real store links and add official store badges then. The page
  currently has no fake store badges anywhere.
- The current APK link is arm64-only (most Android phones from the last several years).
  If you need 32-bit ARM devices, upload the `app-armeabi-v7a-release.apk` too and mention
  which file suits which phone.
