# ShopGrowth Manager

A mobile-friendly shop dashboard for sales, purchases, expenses, products, inventory and profit reports. Create a local account with a user name and password. Accounts and shop records stay in the current phone's browser; there is no email verification, online account service, or cloud sync.

## Features

- **Overview:** revenue, gross profit, expenses, net profit, recent sales and stock alerts.
- **Sales and purchases:** record transactions and update stock automatically.
- **Expenses:** categorize and track operating costs.
- **Products and inventory:** manage product names, stock levels, unit costs, prices and low-stock alerts.
- **Reports:** daily, weekly and monthly revenue, costs, expenses and net profit, with the highest gross-margin and best-selling products.
- **Charts:** compare revenue and profit over time.
- **Currency:** choose USD, EUR, GBP, JPY, CNY, NPR, INR, CAD, AUD or CHF. Changing the currency changes formatting only; it does not convert amounts.
- **Local accounts:** create and sign in with a user name and password, without an email address or verification.
- **Phone-only data:** account details and encrypted shop records save in the current phone's browser, separated by local account.
- **Backups:** download a copy of shop records and restore it on the same or another phone.

The app starts with no products or transactions and all totals at zero. Use **Reset all data** in the backup menu to remove all products and records for the signed-in local account on this phone; the selected currency remains.

## Saving on your phone

After sign-in, records save automatically in that browser on that phone. Each local account gets a separate data space, and shop records are encrypted in browser storage using a key derived from the account password. User names and password-verification data are also stored on the phone. This is a local convenience feature, not a server-verified identity or a substitute for a secure device login.

There is no password reset or account recovery. The account exists only in that browser on that phone; making the same user name on another phone creates a separate account. Clearing browser data can remove accounts and records.

Use the **backup** button in the top bar and choose **Download backup** regularly. Backup JSON files contain **unencrypted shop records**, so keep them private and store them somewhere safe. To move records to another phone, create/sign in to a local account there, choose **Restore from backup**, and select the file. Restoring replaces the records for the active account in that browser. If a phone has records from the earlier no-login version, the first local account created on that phone will receive those records.

- **Revenue** = quantity sold × selling price per unit.
- **Gross profit** = revenue − cost of goods sold.
- **Net profit** = revenue − cost of goods sold − recorded business expenses.
- **Purchases** add to inventory and are tracked separately; their costs are counted in profit when goods are sold.
- **Highest gross margin** is ranked by each product's total gross profit divided by its revenue. **Best-selling product** is ranked by total recorded sales revenue; units sold are also shown.

This is a simple record-keeping tool, not accounting or tax advice. For official books and tax reporting, consult an accounting professional.

## Deploy with GitHub Pages

No build tools, packages, or authentication service are required. Push or merge the app files to the repository's `main` branch.

1. In the repository, open **Settings → Pages** and choose **GitHub Actions** as the source.
2. Open the **Actions** tab and wait for **Deploy to GitHub Pages** to finish successfully.
3. Open the site URL shown in **Settings → Pages** on each phone.

The first deployment may take a few minutes. Subsequent pushes to `main` publish updates automatically. If the workflow fails, open its run in the **Actions** tab to see the error.

## Run locally

Serve the repository with any local static web server and open its local HTTP address. Web Crypto requires a secure context; GitHub Pages uses HTTPS and is supported. Opening `index.html` directly as a `file://` URL may prevent account sign-in from working.
