# ElMo7TreF TechNologY — Complete Platform V1

## Included pages
- `index.html` — public home and platform entry
- `services.html` — service catalog
- `about.html` — about the business/platform
- `process.html` — service journey
- `booking.html` — maintenance/service request form
- `contact.html` — contact and community
- `customer.html` — customer portal (Executive Cinematic V3)
- `Elqyada.html` — manager/admin dashboard (V11 organized header build)
- `platform-elite.css` — unified visual layer for public pages
- `elmo7tref__colors.gif` — existing brand asset referenced by the pages

## Important deployment notes
1. This is a complete coordinated page package, not a database migration. No Supabase schema, RLS policy, Edge Function, secret, or production record was changed.
2. Keep your existing GitHub repository assets and configuration. Upload these files together into the repository root; do not delete other existing assets.
3. Save a copy of the current live files before replacing them. The package includes `Elqyada.html`; it does not delete or rename your existing admin page automatically.
4. The current Supabase URLs/keys and existing authentication/booking scripts are retained from the supplied source files. Still test customer Google login, manager email login, customer linking, booking + Turnstile, and portal data on a preview deployment before making it live.
5. Audio playback is subject to browser interaction/autoplay policy. The customer portal includes the cinematic sound cues; the public pages retain their existing sound control.
6. This build was statically checked for HTML IDs, local page links, and JavaScript syntax. It has not been live-tested against your Supabase project or GitHub Pages.

## Suggested release order
Upload all public pages and `platform-elite.css` together; upload `customer.html`, `Elqyada.html`, and the GIF asset in the same commit. Verify the preview first, then publish.
