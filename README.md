# Deposit Tracker

A responsive, static deposit tracking dashboard.

## Features
- Create, edit, and delete deposit records
- Track full name, agent, closer, amount, date, status, lead source, and notes
- Filter by month and status; search names
- Revenue, successful deposits, lead count, and overall success rate
- Agent and closer performance rankings
- Export filtered records to CSV
- Saves records in the current browser using localStorage

## Publish with GitHub Pages
1. In **Settings → Pages**, choose **Deploy from a branch**.
2. Select `main` and `/ (root)`, then Save.
3. Wait for GitHub Pages to publish the site.

## Important data note
This starter version stores data only in the browser on the device being used. It does not provide login, shared team access, cross-device syncing, or server backups. Add authentication and a secure database before storing sensitive customer or payment information. Amounts display in USD by default; change `currency: 'USD'` in `index.html` if needed.
