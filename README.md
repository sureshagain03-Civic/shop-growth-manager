# ShopGrowth Manager

A mobile-friendly shop dashboard for sales, purchases, expenses, products, inventory and profit reports. No account is needed: the app saves each person's records in that phone's browser.

## Features

- **Overview:** revenue, gross profit, expenses, net profit, recent sales and stock alerts.
- **Sales and purchases:** record transactions and update stock automatically.
- **Expenses:** categorize and track operating costs.
- **Products and inventory:** manage product names, stock levels, unit costs, prices and low-stock alerts.
- **Reports:** daily, weekly and monthly revenue, costs, expenses and net profit, with the highest gross-margin and best-selling products.
- **Charts:** compare revenue and profit over time.
- **Currency:** choose USD, EUR, GBP, JPY, CNY, NPR, INR, CAD, AUD or CHF. Changing the currency changes formatting only; it does not convert amounts.
- **Backups:** download a copy of shop records and restore it later on the same or another phone.
- **Responsive layout:** use the dashboard on a phone or desktop.

The app starts with no products or transactions and all totals at zero. Use **Reset all data** in the backup menu to remove all products and records saved in this browser; the selected currency remains.

## Saving on your phone

Records save automatically in the browser's local storage on the phone where they were entered. Each person's browser has its own separate data. The app does not upload business records or sync them between phones.

Use the **backup** button in the top bar and choose **Download backup** regularly. Save the downloaded JSON file somewhere safe. If you change phones, browsers, or clear browser data, open the app on the new browser, choose **Restore from backup**, and select that file. Restoring replaces the records in that browser. Browser settings, private browsing, or clearing site data can remove locally saved records, so keep a backup.

- **Revenue** = quantity sold × selling price per unit.
- **Gross profit** = revenue − cost of goods sold.
- **Net profit** = revenue − cost of goods sold − recorded business expenses.
- **Purchases** add to inventory and are tracked separately; their costs are counted in profit when goods are sold.
- **Highest gross margin** is ranked by each product's total gross profit divided by its revenue. **Best-selling product** is ranked by total recorded sales revenue; units sold are also shown.

This is a simple record-keeping tool, not accounting or tax advice. For official books and tax reporting, consult an accounting professional.

## Deploy with GitHub Pages

No build tools or packages are required. The included GitHub Actions workflow publishes this static site whenever changes are pushed to the repository's `main` branch.

1. Push or merge the app files to `main`.
2. In the repository, open **Settings → Pages** and choose **GitHub Actions** as the source.
3. Open the **Actions** tab and wait for **Deploy to GitHub Pages** to finish successfully.
4. Open the site URL shown in **Settings → Pages** on each phone. Each phone saves its records separately.

The first deployment may take a few minutes. Subsequent pushes to `main` publish updates automatically. If the workflow fails, open its run in the **Actions** tab to see the error.

## Run locally

Open the deployed website on the phone's normal browser, or serve `index.html` from a local web server. The browser keeps records separately for each website address and browser app.
