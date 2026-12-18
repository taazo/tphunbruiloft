# Thomas & Puck wedding website

A Next.js starter for `tphunbruiloft.nl`, styled as a refined fairytale wedding site.

## Included now
- Responsive Dutch homepage
- Countdown to 10 February 2027
- Ceremony location link to Google Maps for Oude Stadhuis, Zierikzee
- Fairytale palette and dress-code section
- Placeholder routes for personal RSVP links (`/rsvp/[token]`) and admin (`/admin`)
- Supabase SQL schema for guest permissions and RSVP data

## Important status
This is the first visual and technical foundation, not a live production RSVP system yet. The RSVP and admin pages are deliberately placeholders until the Supabase project, authentication, server-side token validation, and guest list have been configured. Do not send guest links or collect real personal data through this starter as-is.

## Run locally
1. Install Node.js 20 or newer.
2. Copy `.env.example` to `.env.local`.
3. Install dependencies: `npm install`
4. Start: `npm run dev`
5. Open `http://localhost:3000`

The homepage can be previewed without Supabase credentials.

## Supabase setup
1. Create a Supabase project.
2. Run `supabase/schema.sql` in the SQL Editor.
3. Copy the project URL, anon key, and service-role key into `.env.local`.
4. Keep `SUPABASE_SERVICE_ROLE_KEY` server-only. Never prefix it with `NEXT_PUBLIC_`.
5. Implement the server routes for invitation lookup and RSVP submission before using real invitations.
6. Configure Supabase Auth for the admin account and protect `/admin`.

## Deployment and domain
Deploy the Next.js project to Vercel, then add `tphunbruiloft.nl` in Vercel's domain settings. At your domain registrar, copy the exact DNS records Vercel provides. DNS values can differ, so do not guess them. HTTPS is provisioned after DNS verification.

## Guest invitation model
Each guest record has independent ceremony, dinner, and party permissions and a `plus_ones_allowed` limit. The final RSVP flow should only show permitted events, enforce the allowed party size, validate allergy/diet fields, and store the response server-side after validating a hashed invitation token.

## Details to fill in
- Final ceremony time and full address
- Dinner and party venues/times (if applicable)
- Final dress-code wording and any prohibited colours
- RSVP deadline
- Contact details for questions
- Guest list and each guest's event permissions
