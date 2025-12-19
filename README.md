# dsa-membership-status-verification

A lightweight, browser-only checker for Savannah DSA membership lists. Upload a CSV roster and verify whether an email belongs to a member in good standing—all hashing happens locally.

## Getting started
1. Open `index.html` directly in your browser (no build step required). If you prefer a quick server, run `python3 -m http.server 8000` and visit `http://localhost:8000`.
2. Click **Load sample roster** to try the flow immediately, or upload a CSV file that includes an `email` column (aliases supported: `email`, `e-mail`, `email address`).
3. Enter an email address and select **Check email** to see whether it appears in the roster.

## Notes
- Emails are trimmed, lowercased, and hashed with SHA-256 in the browser; no data is sent to a server.
- Duplicate rows are deduplicated automatically when hashing.
- Use the **Reset** button to clear the current roster and any results.
