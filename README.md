# Property books demo

A working web demo of a property management bookkeeping app. Paste bank payments and the app matches each one to a unit, then calculates management fees, GST, manager and brokerage splits, owner payouts, and owner and tenant statements.

All names, units and amounts are fictional.

## What it does

- **Bank import**: paste bank lines; each e-Transfer is matched to a unit by the tenant's or payer's name, and deposits are recognised by date and amount. Payments from the 25th count as next month's rent.
- **Oldest debt first**: payments clear the oldest month first (rent, then owner charges, then company charges); anything left is held as prepaid credit.
- **Fees and splits**: management fee on rent actually received, each unit at its own rate, GST on fees, setup fees, owner fees, manager and brokerage shares.
- **Owner payouts**: after invoices, repair reserves and non-resident tax, with balances carried month to month and a payout log.
- **Reports**: overview with a rent roll, owner statements, tenant statements and a yearly fee split.
- **Rules**: every business rule is a switch (fee basis, proration, prepaid rent, deposit holder, vacancy fee and more), and everything recalculates instantly.
- Add, edit and delete records, with undo and reset. Changes are kept in the viewer's own browser.

## How it was built

The app started as an Excel (Microsoft 365) system for a small property management company. This web version ports the same calculation rules to JavaScript. Its results were checked against an independent model of the spreadsheet in six rule combinations, with no differences.

Single HTML file, plain JavaScript and CSS, no build step and no server.

## Run it

Open `index.html` in a browser, or visit the GitHub Pages site for this repository.
