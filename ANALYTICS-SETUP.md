# Private Website Analytics

## Included
- `analytics/index.html`: private dashboard UI with Supabase email magic-link authentication.
- `analytics.js`: page-view tracker installed separately in each website repository.
- Supabase project: `hesqptegtvrsinrwfmem`.
- Admin allowlist in database RLS: `gamepao1994@gmail.com`.

## Required Supabase Auth configuration before login can work
In Supabase Dashboard → Authentication → URL Configuration:
1. Set Site URL to `https://todsapol-art.github.io`.
2. Add the exact redirect URL `https://todsapol-art.github.io/analytics/` to Redirect URLs.
3. Ensure email sign-in is enabled and email confirmation is enabled.
4. Ensure the project has working SMTP/email delivery. Supabase default email delivery has rate limits; configure custom SMTP if needed.

The dashboard passes its own URL as `emailRedirectTo`. The redirect must be allowlisted. Do not add a wildcard redirect if the exact URL is sufficient.

## Security
- Browser contains only the Supabase publishable key, never a service-role or secret key.
- RLS SELECT policies on `analytics_sites` and `page_events` permit only the authenticated JWT email `gamepao1994@gmail.com`.
- Anonymous users cannot query event rows.
- Tracker writes only through the `track` Edge Function.
- Dashboard route is marked `noindex,nofollow`; this is not an access-control mechanism. Supabase Auth and RLS provide the access control.

## Rollout
Changes are staged on `backup/pre-analytics-20261130` and proposed in draft pull requests. They are not live until merged to `main` and GitHub Pages finishes deployment.

## Data interpretation
Visitor and session counts are estimates based on browser storage IDs. Clearing browser storage, private browsing, or using another device can create new IDs. Ad blockers may prevent events from being sent. Referrer host may be blank for direct visits or privacy-restricted referrals.
