# VEXALORA-CLUB

VEXALORA — cyberpunk virtual gaming arcade.

## Current build
- `index.html`: responsive cyberpunk sign-up, login, password recovery, and player dashboard.
- Supabase Auth: email/password.
- Player data: `public.profiles` and `public.wallets` are created by the database trigger after signup.
- Client uses the Supabase publishable key. Never place a service-role or secret key in browser code.

## Supabase setup
Project: `decbczoybtthdicclvvh`

In Supabase Dashboard → Authentication → URL Configuration:
1. Set Site URL to the deployed app URL.
2. Add the deployed app URL to Redirect URLs.
3. During local development, add `http://localhost:5500/**` if using that local server.
4. Keep email confirmation enabled if you want users to verify their email before signing in.

The app passes its current page URL as the email confirmation and password recovery redirect. If you deploy under a subpath, add that exact URL or a matching wildcard to Redirect URLs.

## Important
- Initial wallet balance is 0 virtual chips.
- No real-money deposit or withdrawal functionality.
- Do not grant clients direct write access to wallets, chip transactions, redeem codes, or roles. Implement privileged changes through trusted server-side functions with authorization checks.
