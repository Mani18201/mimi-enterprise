# Mimi Enterprises Website

A fast, responsive company website for Mimi Enterprises with a simple PHP backend for the quote form.

## Tech
- Frontend: HTML5 + CSS3 + vanilla JS (white, dark blue, dodger blue palette)
- Backend: PHP (single `backend/api.php`) — saves submissions to `storage/quotes.csv` and emails a notification (uses `mail()`)

## Deploy (cPanel/Shared Hosting)
1. Upload the contents of this ZIP to your hosting root (e.g., `public_html/`).
2. Ensure `storage/` is writable by PHP (it will be created automatically on first submission).
3. Update the destination email:
   - Option A: In your hosting panel, set the environment variable `MIMI_QUOTES_EMAIL` to your inbox.
   - Option B: Edit `backend/api.php` and change `$EMAIL_TO`.
4. Test the form on `/index.html` — you should see “Thank you!” after submission, and a `storage/quotes.csv` file should appear.

## Local Test (PHP built-in server)
```bash
php -S 0.0.0.0:8080
```
Then open http://localhost:8080/index.html

## Notes
- Replace images in `/assets` and update links to your official social profiles.
- For production, restrict `$ALLOW_ORIGINS` in `backend/api.php` to your domain.
- Sitemap and robots are included for basic SEO.
