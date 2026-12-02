# VYNORA starter app

This is a starter project for a short-video platform. It includes a responsive Next.js interface, Supabase email authentication, video upload to Supabase Storage, a moderation-pending workflow, public approved-video feed, basic likes and share links.

## Important limitations
- This is a starter, not a production-ready social network.
- Creator payouts, advertising revenue, view validation, comments UI, follows UI, admin review dashboard, reporting/blocking, and advanced recommendation systems are not implemented yet.
- The browser's `controlsList="nodownload"` only hides a standard download control in supported browsers; it cannot guarantee that a video cannot be copied or screen-recorded.
- Real monetization requires a lawful ad provider, clear eligibility rules, fraud checks, payment-provider onboarding, tax/compliance review, and admin operations. No earnings are promised.
- Keep uploads moderated. Publish only content the uploader owns or has permission to share.

## Run locally
1. Install Node.js (LTS).
2. Extract this ZIP and open the `vynora` folder in a code editor.
3. Run `npm install`.
4. Create a Supabase project at https://supabase.com.
5. In Supabase SQL Editor, run `supabase/schema.sql`.
6. In Supabase Storage, create a bucket named `videos` and configure authenticated upload + public read policies. Restrict uploads to each user's own folder (`auth.uid()`).
7. Copy `.env.example` to `.env.local` and fill in your Supabase Project URL and anon/public key.
8. Run `npm run dev` and open http://localhost:3000.

## Publish videos
New uploads are stored with status `pending`. An administrator must review and change a video's status to `published` in the Supabase dashboard before it appears in the public feed. Do not let ordinary users change their own status.

## Production checklist
Before public launch, add a proper admin role and server-side moderation tools, upload size/duration validation on the server, transcoding/HLS streaming, rate limits, content reporting, privacy policy, terms, age-appropriate protections, backups, analytics, and secure payment integrations. Test storage policies carefully.
