# school-bus

Helps students know when their school bus will arrive and whether it's running late.

- `public/index.html`: the landing page with the waitlist form
- `supabase-setup.sql`: creates the waitlist table (run once in the Supabase SQL Editor)

## Hosting on Render

Create a Static Site from this repository, with an empty build command and `public` as the publish directory. Every push to `main` updates the site.

The Supabase key in the page is the publishable key, which is meant to be public. Never commit a secret or `service_role` key.
