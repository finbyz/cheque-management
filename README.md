# Cheque Management for ERPNext

Cheque Management keeps track of your company's physical cheque books inside ERPNext. Every cheque leaf becomes a
record, so you always know which cheques are unused, which were used, for which payment and party, and which were
cancelled.

Built and maintained by [FinByz Tech](https://finbyz.tech/erpnext), an ERPNext partner founded in 2016.
Full guide with screenshots: [Cheque Management for ERPNext](https://finbyz.tech/erpnext/apps/cheque-management).

## Who it is for

Finance and accounts teams that pay suppliers, employees or other parties by cheque, often from more than one bank
account. Without the app, cheque numbers are typed by hand into the Cheque/Reference No field of a Payment Entry, so
the same number can be used twice, a cancelled cheque can slip back in, and nobody can say quickly how many leaves
are left in a book.

## What the app adds

### Cheque Book Master (submittable, named `CBM0001`, `CBM0002`, ...)

One record per physical cheque book: Bank Account, Bank Account No, Company, Cheque Book Name, Cheque Book Issue
Date, Start Cheque No and End Cheque No. Total Cheques is worked out from the range as you type.

- On submit, one Cheque Book Leave is created for every number from start to end (both included), with status
  Unused. Numbers that already exist for that book are skipped.
- On cancel, all leaves of that book are deleted.

### Cheque Book Leave (named `CBL-000001`, ...)

One record per cheque: Cheque No, Status (Unused, Used, Cancelled), Bank Account and Cheque Book Master No. Once
used it also shows the Payment Entry, Date Used, Party Type, Party and Paid Amount. All fields are filled by the app
and are read only, so the list works as a cheque register you can filter by bank, status or party.

### Payment Entry changes

- Two custom fields, **Cheque Book Master Ref** and **Cheque Book Leave Ref**, placed next to Cheque/Reference No
  and Cheque/Reference Date.
- The cheque picker only offers Unused leaves of the bank account selected on the Payment Entry, and cancelled
  cheque books are hidden. Changing the cheque book clears the chosen leaf. Picking a cancelled leaf shows an error.
- On submit of a Payment Entry with Mode of Payment `Cheque`, the chosen leaf is marked Used and gets the party,
  amount, payment entry and posting date.
- For a submitted cheque payment, the Cancel button opens a dialog that asks what should happen to the cheque:
  revert it to Unused (payment details are cleared so it can be issued again) or mark it Cancelled (torn or void
  cheque). The Payment Entry is then cancelled.

## What it does not do

It does not print cheques (use ERPNext's Cheque Print Template) and does not track bank clearance (use Bank
Reconciliation). It adds no reports of its own; use the Cheque Book Leave list view, filters and group-by.

## Installation

On Frappe Cloud, install it from the [Marketplace](https://cloud.frappe.io/marketplace/apps/cheque_management).

On your own bench:

```bash
cd $PATH_TO_YOUR_BENCH
bench get-app https://github.com/finbyz/cheque-management --branch version-16
bench --site your-site install-app cheque_management
```

Installing adds the two doctypes and the two Payment Entry custom fields (shipped as fixtures). No settings page is
needed.

## First use

1. Make sure a Mode of Payment named exactly `Cheque` exists, and your company bank accounts exist as Bank Account
   records.
2. Create a Cheque Book Master: choose the bank account and company, enter the issue date and the first and last
   cheque numbers, then submit. A message confirms how many leaves were created.
3. Create a Payment Entry, set Mode of Payment to Cheque and choose the bank account. Pick the book in Cheque Book
   Master Ref and the cheque in Cheque Book Leave Ref, then submit.
4. Open the Cheque Book Leave list: the cheque is now Used, with the party, amount and payment entry. Unused leaves
   left in a book are your remaining cheques.

## Supported versions

Frappe and ERPNext version 16 (branch `version-16`, `frappe >=16.0.0,<17.0.0`).

## Contributing

This app uses `pre-commit` (ruff, eslint, prettier, pyupgrade):

```bash
cd apps/cheque_management
pre-commit install
```

## Licence

GNU General Public License v3. See [LICENSE](LICENSE).

## Documentation and support

- Guide: [finbyz.tech/erpnext/apps/cheque-management](https://finbyz.tech/erpnext/apps/cheque-management)
- More open-source apps: [ERPNext apps by FinByz](https://finbyz.tech/erpnext/apps)
- Help with setup or changes: [Contact FinByz](https://finbyz.tech/contact)
