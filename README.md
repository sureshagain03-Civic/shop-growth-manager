# ShopGrowth Manager

A mobile-friendly shop dashboard for sales, purchases, expenses, products, inventory and profit reports. People create an account with their email and password, verify their email, then sign in. Shop records stay on that person's phone; Firebase is used only for account sign-in, not business data.

## Features

- **Overview:** revenue, gross profit, expenses, net profit, recent sales and stock alerts.
- **Sales and purchases:** record transactions and update stock automatically.
- **Expenses:** categorize and track operating costs.
- **Products and inventory:** manage product names, stock levels, unit costs, prices and low-stock alerts.
- **Reports:** daily, weekly and monthly revenue, costs, expenses and net profit, with the highest gross-margin and best-selling products.
- **Charts:** compare revenue and profit over time.
- **Currency:** choose USD, EUR, GBP, JPY, CNY, NPR, INR, CAD, AUD or CHF. Changing the currency changes formatting only; it does not convert amounts.
- **Email accounts:** create an account, verify its email, sign in later, and request a password reset if needed.
- **Phone-only data:** records save automatically on the current phone and are separated by signed-in account.
- **Backups:** download a copy of shop records and restore it on the same or another phone.

The app starts with no products or transactions and all totals at zero. Use **Reset all data** in the backup menu to remove all products and records for the signed-in account on this phone; the selected currency remains.

## Set up email sign-in

Firebase Authentication verifies accounts and passwords. It does **not** receive shop records; those stay in the phone's browser storage.

1. In the [Firebase Console](https://console.firebase.google.com/), create a project and add a **Web app**.
2. Open **Build → Authentication → Get started → Sign-in method** and enable **Email/Password**.
3. In **Authentication → Settings → Authorized domains**, add the GitHub Pages domain for this site (for example, `sureshagain03-civic.github.io`). Add `localhost` if you will test locally.
4. In **Project settings → General → Your apps**, copy the web app's `apiKey`, `authDomain`, `projectId` and `appId` into the matching fields in `firebase-config.js`, replacing the `YOUR_...` placeholders.

No Firestore database or Firestore rules are needed. Firebase web configuration is public client configuration, not a service-account credential. Do not put a service-account JSON file or private key in this repository, and never share your password.

## Saving on your phone

After sign-in, records save automatically in that browser on that phone. Each account gets a separate local data space. Data is not uploaded or synchronized to other phones. If you sign in on another phone, its records will be separate until you restore a backup there.

Use the **backup** button in the top bar and choose **Download backup** regularly. Save the downloaded JSON file somewhere safe. To move records to another phone, sign in to the intended account there, choose **Restore from backup**, and select the file. Restoring replaces the records for that account in that browser. Browser settings, private browsing, or clearing site data can remove locally saved records, so keep a backup.

If a phone has records from the earlier no-login version, the first verified account signed in on that phone will receive those existing records. After that, records are kept separately for each account.

- **Revenue** = quantity sold × selling price per unit.
- **Gross profit** = revenue − cost of goods sold.
- **Net profit** = revenue − cost of goods sold − recorded business expenses.
- **Purchases** add to inventory and are tracked separately; their costs are counted in profit when goods are sold.
- **Highest gross margin** is ranked by each product's total gross profit divided by its revenue. **Best-selling product** is ranked by total recorded sales revenue; units sold are also shown.

This is a simple record-keeping tool, not accounting or tax advice. For official books and tax reporting, consult an accounting professional.

## Deploy with GitHub Pages

No build tools or packages are required. First complete the Firebase setup above and replace the placeholders in `firebase-config.js`. Then push or merge the app files to `main`.

1. In the repository, open **Settings → Pages** and choose **GitHub Actions** as the source.
2. Open the **Actions** tab and wait for **Deploy to GitHub Pages** to finish successfully.
3. Open the site URL shown in **Settings → Pages** on each phone.

The first deployment may take a few minutes. Subsequent pushes to `main` publish updates automatically. If the workflow fails, open its run in the **Actions** tab to see the error.

## Run locally

After configuring Firebase and adding `localhost` to its authorized domains, serve the repository with any local static web server and open its local HTTP address. Opening `index.html` directly as a `file://` URL may prevent email sign-in from working.
