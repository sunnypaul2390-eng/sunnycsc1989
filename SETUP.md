# Setup — Sunny Computer CSC Centre

## Supabase (free tier)
1. Create a project at https://supabase.com/.
2. Copy Project URL and anon/public key from Project Settings > API into config.js. Never put service_role key in client code.
3. Run supabase-schema.sql in SQL Editor.
4. Disable public signups in Authentication settings.
5. Add one Auth user with email cscsunny.admin@sunnycsc.in and initial password CSC1234. Confirm it if required. Change the password after first login.

The admin page accepts ID CSCSUNNY and authenticates the password using Supabase Auth. The password is not stored in website code. Keep signups disabled so only the admin account can read/update records. Public visitors can insert enquiries but cannot read them.

## GitHub Pages
Create a public repository named sunny-csc-website, upload all files in this folder to the repository root. In Settings > Pages choose Deploy from a branch, main, /(root), Save. Website URL: https://YOUR-GITHUB-USERNAME.github.io/sunny-csc-website/ .

Customers submit name, phone, service and message; records sync across devices. Admin can search/filter and approve/reject/mark pending. Do not request Aadhaar/PAN numbers or sensitive documents in the enquiry form.

This is an independent CSC assistance website, not a government website. Free-tier limits apply. Nirman Sakhi link goes to Assam Sewa Setu; confirm availability there. Insurance link is IRDAI policyholder information, not an insurer quote portal.
