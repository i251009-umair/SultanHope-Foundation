# SultanHope Foundation
Next.js starter with original logo, public pages, bank transfer submission, Supabase persistence and single administrator dashboard.

## Setup
1. Install Node 22 and run `npm install`.
2. Create a Supabase project and execute `supabase/schema.sql` in SQL editor.
3. Copy `.env.example` to `.env.local`; set Supabase URL and server-only service role key, ADMIN_EMAIL, and a random SESSION_SECRET of at least 32 characters.
4. Generate password hash locally: `node -e 'const c=require("crypto"),s=c.randomBytes(16).toString("hex");console.log(s+":"+c.scryptSync(process.argv[1],s,64).toString("hex"))' 'YOUR_PASSWORD'` (avoid storing actual password in shell history). Set ADMIN_PASSWORD_HASH to output.
5. Run `npm run dev`, open http://localhost:3000 and /admin. Set BANK_DETAILS only after verifying foundation bank information. Donations remain disabled without it.
6. Run `npm run build` before deployment. Configure the same environment variables in Vercel. Never commit secrets.

## Limitations / launch blockers
This is an MVP, not a production-ready implementation of every feature in the earlier specification. Manual bank transfer only; no JazzCash, Easypaisa, card gateway, donor accounts, receipts, email, recurring payments, Urdu, granular roles, MFA, uploads, or full CMS. Admin can publish news/campaigns and review submissions and transfers, but cannot edit/delete published content. Add rate limiting, abuse protection, robust error handling, legal policies, backups and security review before public deployment. Database queries currently return empty lists on connection errors; check configuration separately. Verify actual transfers in bank records before approval. No live database or payment credentials provided. Dependencies and integration tests must be run locally.

## Visual upgrade
Run supabase/upgrade.sql on an existing database. Configure BANK_DETAILS, JAZZCASH_DETAILS and EASYPAISA_DETAILS with verified foundation-owned receiving account instructions. These are manual transfers, not merchant API integrations. Missing methods are disabled for submission. Card payments and automatic payment verification are not implemented. Local SVG illustrations are conceptual, not photographs of foundation activities. The browser favicon uses the original logo symbol. Restart the dev server after environment changes.

## Official contact and email notifications (V3)
Official inbox: sultanhopefoundation999@gmail.com. Instagram: @sultanhopefoundation999. The official WhatsApp channel is https://whatsapp.com/channel/0029VbBz3bu60eBibyAaBk22. WHATSAPP_CHANNEL_URL can override this default.

Create a Resend account, verify a sending domain, generate an API key and set RESEND_API_KEY and EMAIL_FROM (for example, SultanHope <notifications@your-verified-domain>) in .env.local. The recipient is the official Gmail, not the sender. For initial Resend test mode, its onboarding sender may only send to the account owner's verified email. Restart the server after editing environment variables. No new npm dependency is required. Existing Supabase setup is required: submissions are saved before sending email. Contact, volunteer, partnership, newsletter, assistance and donation submissions trigger notifications. Sensitive assistance and donation details remain in the admin dashboard. Failed email delivery does not erase submissions; failures are logged, with no automatic retry queue. Test each form and check the Gmail inbox/spam and Resend logs before launch. Add production anti-spam/rate limiting before enabling public email notifications.

## V5 visual update
The public pages now reference Unsplash stock photography via HTTPS rather than SVG illustrations. These are illustrative, not photographs of SultanHope activities. Internet access is required to load them. Photo URLs and subject suitability could not be verified in the build environment; review each image before publishing, and replace with consented foundation photographs where available. The footer is responsive and retains official contact links. Existing database and payment configuration is unchanged. No new dependencies or migrations are required.

## V6 visual update
Compact header and footer, branded social icons, original Mr. Sultan Ahmed portrait on home and about pages. No database migration required. Stock photo URLs and payment/email configuration remain unchanged.

## V7 update
Homepage hero uses the humanitarian stock photo reference instead of the classroom supplies photo. Caption: Hope Help Humanity. External photo requires internet; not verified locally.
