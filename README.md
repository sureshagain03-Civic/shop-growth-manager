# ShopGrowth Manager

A lightweight shop dashboard for recording sales, supplier purchases, running expenses and products in one place. It runs in a web browser and does not need an account, a server, or a software installation.

## What it does

- **Overview:** revenue, gross profit, expenses, net profit, recent sales and stock alerts.
- **Sales:** record and edit customer sales; stock on hand decreases automatically.
- **Purchases:** record supplier orders; received quantities are added to stock.
- **Expenses:** categorize and track operating costs.
- **Products:** keep all your shop’s product names in one list. Add a name by itself, then fill in stock and prices when you’re ready. Products are available in the sale and purchase forms.
- **Inventory:** track quantities, unit costs, selling prices and low-stock levels alongside your product list.
- **Reports:** review daily, weekly and monthly sales, cost of goods sold, expenses and net profit.
- **Charts:** compare revenue and profit across selectable time ranges. Hover over the chart for point details.
- **Currency:** choose from USD, EUR, GBP, JPY (Japanese yen), CNY (Chinese yuan), NPR (Nepalese rupee), INR, CAD, AUD or CHF. Your choice is saved in this browser.
- **Search and mobile layout:** search the current list and use the app on a phone or desktop.

The app starts with an empty product list and zero totals. Add your own products and records as you use it. Use the reset button in the top bar to remove all products and transactions and return every total to zero; your currency preference is kept.

## Your data and profit calculations

Records are saved in your browser's local storage on the device you are using. The app does not upload business data to GitHub or another service. Data is not shared across browsers or devices, and clearing the browser's site data will remove it. Keep your browser profile available and do not enter sensitive customer payment details.

The currency selector changes how amounts are displayed; it does not convert values using exchange rates. If you change currency, existing and future amounts use the newly selected currency format.

- **Revenue** = quantity sold × selling price per unit.
- **Gross profit** = revenue − cost of goods sold.
- **Net profit** = revenue − cost of goods sold − recorded business expenses.
- **Purchases** update inventory and are tracked separately; purchase costs are not deducted from profit until the purchased goods are sold.

This is a simple record-keeping tool, not accounting or tax advice. Enter dates, costs and expenses accurately, and consult an accounting professional for official books and tax reporting.

## Deploy with GitHub Pages

No build tools or packages are required. The included GitHub Actions workflow publishes this static site whenever changes are pushed to the repository's `main` branch.

1. Open the repository on GitHub and push or merge these files to `main`.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **GitHub Actions** as the source.
4. Open the **Actions** tab and wait for the **Deploy to GitHub Pages** workflow to finish successfully.
5. Visit the site URL shown in **Settings → Pages**. For a typical GitHub account repository, the address is `https://YOUR-USERNAME.github.io/shop-growth-manager/`.

The first deployment may take a few minutes. Subsequent pushes to `main` publish updates automatically. If the workflow fails, open its run in the **Actions** tab to see the error.

## Run locally

Open `index.html` in a modern browser. Browsers save local storage separately for a `file://` page and a deployed website, so locally entered data does not automatically move to the published site.
