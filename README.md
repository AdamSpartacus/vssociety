# The Grand Hall

Static site that serves a single page: the Grand Hall (3D meeting chamber).

```
index.html            the Grand Hall (served at /)
grandhall.html        tiny redirect to / so old links keep working
404.html              not-found page
robots.txt            disallows all crawlers
CNAME                 custom domain (GitHub Pages)
googlee2d101f643facfd1.html   Google Search Console ownership file (optional, safe to delete)
```

The member portal, access terminal, confidential page, points/moderator tools and the
Supabase client code have been removed. Nothing in this repo talks to Supabase.

## How it works

Visitors enter a meeting code (`MT…`) at the gate. The page sends it to the hall backend
(`https://grandhall.vssadam.workers.dev`), receives a short-lived signed ticket and opens a
WebSocket. All authorisation is decided by that backend; the page only displays state.

## Digital card

On joining, each member gets a digital card (name, role, seat, join time, Council/General access, masked ID) in the **Floor** tab. It opens automatically on entry and moves to the top of the Floor panel once seated. It is built only from the signed ticket the hall backend issues; nothing is stored on the page beyond the tab session.

## Security notes

- Strict Content-Security-Policy (meta tag): `default-src 'none'`; scripts only by SHA-256 hash of the
  three inline scripts plus `cdnjs.cloudflare.com` (three.js); network only to the hall worker.
  No inline event handlers, no `eval`, `object-src 'none'`, `base-uri 'none'`, `form-action 'none'`,
  `upgrade-insecure-requests`.
- `no-referrer`, `noindex`, and `robots.txt` disallow all.
- Server-supplied text is rendered with `textContent`, never as HTML.
- **If you edit any inline `<script>` in `index.html`, its hash changes and the page will stop running
  until the CSP hashes are regenerated.** The browser console reports the new hash in the CSP error.
- GitHub Pages cannot set HTTP headers, so `frame-ancestors` (anti-clickjacking) and
  `Permissions-Policy` are not enforced. Host behind Cloudflare Pages/Netlify, or put Cloudflare in
  front, to add them.

## Run locally

```
python3 -m http.server 8000
```
