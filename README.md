# NEKNOOR FOOTWEAR

Mobile-first Next.js + TypeScript storefront using Supabase (Auth/Postgres/Storage) and Razorpay. Deploy entirely from Android browser using GitHub, Supabase, and Vercel.

## What is included
- Responsive storefront, category filtering, product details, cart, account login, order placement (COD), admin product/order APIs, Supabase schema and RLS.
- Razorpay order creation and signature verification on the server.
- Demo catalogue is clearly marked as starter data; replace with your actual inventory before launch.

## Android-only setup (no terminal)
1. Open **supabase.com** in Chrome → create a project → save the database password.
2. In Supabase → SQL Editor → New query → paste all of `supabase/schema.sql` → Run.
3. In Supabase → Project Settings → API, copy Project URL and anon key. Keep `service_role` secret.
4. Create a GitHub account. On github.com, create a repository named `neknoor-footwear`. Use **Add file → Upload files** and upload the contents of this project ZIP (extract on phone using Files app first). Commit.
5. Open **vercel.com** → Continue with GitHub → Add New → Project → import `neknoor-footwear`.
6. In Vercel → Project Settings → Environment Variables, add values from `.env.example`. Never put service role or Razorpay secret in a `NEXT_PUBLIC_` variable.
7. Deploy. After deployment, copy the Vercel URL into `NEXT_PUBLIC_SITE_URL` and redeploy.
8. In Supabase SQL Editor, create your admin user by first registering through `/account`, then run:
   `update public.profiles set role='admin' where email='YOUR_LOGIN_EMAIL';`
9. Add product images via Supabase Storage bucket `product-images` (create it as public) or use HTTPS image URLs in the admin product form.
10. Razorpay: create an account at razorpay.com, activate/test your account, copy Test Key ID and Secret into Vercel variables. Switch to live keys only after Razorpay approval and end-to-end test. COD works without Razorpay.

## Important launch checklist
- Set Supabase Auth → URL Configuration → Site URL to your Vercel domain; add it to Redirect URLs.
- Configure SMTP in Supabase Auth before relying on production password reset emails.
- Test with Razorpay test mode and a low-risk COD order. Do not accept live payments until business KYC, policies, taxes, shipping, refunds and webhook/reconciliation are configured.
- Add your legal business details, contact number, privacy policy, terms, shipping, returns/refund policy and GST details as applicable.
- This repository is a production-oriented foundation, not a claim that your cloud accounts or payment gateway are already configured or independently audited. You must complete the checklist and test on your own deployed project.

## Routes
- `/` storefront
- `/products/[slug]` product detail
- `/cart` cart
- `/account` authentication
- `/admin` protected admin dashboard
- `/api/orders` order creation
- `/api/razorpay/create-order` Razorpay order creation
- `/api/razorpay/verify` signature verification

## Admin
Sign up normally at `/account`, then promote the profile using the SQL above. Admin APIs verify the authenticated user's database role server-side.
