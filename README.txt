NEXT STEP EDUCATION — UPDATED ORIGINAL WEBSITE
================================================
This version keeps the earlier website layout you liked and makes focused changes.

WHAT CHANGED
- Fixed brand wordmark sizing using your supplied NEXT STEP logo.
- Added your N/E monogram as the browser favicon.
- Kept the original blue/white look and page structure.
- Replaced the full promotional posters with custom website sections inspired by your references.
- Used a clean campus photograph cropped from your supplied SRM campaign artwork, not the full poster.
- Added a fee-directory access form (name + mobile + short contact permission).
- Fees remain hidden until the visitor submits the form.
- If Supabase is configured, the form saves the lead to the database.
- Until Supabase is configured, the form opens WhatsApp with the enquiry details. It does NOT yet save to an online database.
- Added SQL schema file: supabase-leads-schema.sql

KEEP ALL FILES TOGETHER
Open index.html in Chrome to preview locally.

CONTACT DETAILS
WhatsApp: +91 9444577707
Email: nextstepeducation2027@gmail.com
Domain: nextstepeducation.in

DATABASE SETUP STILL REQUIRED
1. Create a Supabase project.
2. Open SQL Editor and run supabase-leads-schema.sql.
3. Copy the Project URL and anon/public key.
4. Paste them into SUPABASE_URL and SUPABASE_ANON_KEY near the bottom of index.html.
5. Deploy the whole folder to Vercel.

SECURITY
- The public website only inserts leads; it has no public read access.
- Do not place the Supabase service_role key in website code.
- Create an authenticated admin dashboard separately for viewing leads.
- The form asks for a short contact permission. It does not collect a visitor's details silently.
- Anonymous website analytics can measure visits without collecting names or phone numbers.

FEES
The programme catalogue and original supplied fee PDF remain included. Fees/intake are references from the supplied KTR schedule, not confirmation of current fees or quota availability.
