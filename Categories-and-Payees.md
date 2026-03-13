# Categories and Payees

Categories and payees are the organizational backbone of your financial data. Categories classify *what* the money was for, while payees track *who* the money went to or came from.

---

## Table of Contents

- [Categories](#categories)
  - [Category Hierarchy](#category-hierarchy)
  - [Managing Categories](#managing-categories)
  - [Income vs Expense Categories](#income-vs-expense-categories)
  - [System Categories](#system-categories)
- [Payees](#payees)
  - [Managing Payees](#managing-payees)
  - [Default Categories](#default-categories)
  - [Payee Aliases](#payee-aliases)
  - [Merging Payees](#merging-payees)
  - [Deactivating Unused Payees](#deactivating-unused-payees)
  - [Auto-Assign Default Categories](#auto-assign-default-categories)
  - [Payee Auto-Complete](#payee-auto-complete)
  - [Most Used and Recently Used](#most-used-and-recently-used)

---

## Categories

Categories are used to classify transactions by purpose (e.g., "Groceries," "Rent," "Salary"). They form a hierarchical tree structure with parent and child categories.

### Category Hierarchy

Categories support parent-child relationships for detailed tracking:

```
Food & Dining (parent)
  |- Groceries (child)
  |- Restaurants (child)
  |- Coffee Shops (child)

Housing (parent)
  |- Rent (child)
  |- Utilities (child)
  |- Maintenance (child)
```

When viewing reports, you can see totals at the parent level (all "Food & Dining") or drill down to individual children (just "Groceries").

### Managing Categories

Navigate to **Tools > Categories** to access the category management page.

![Categories Page](images/categories-page.png)
<!-- Screenshot: The categories management page showing the hierarchical list of categories with edit/delete buttons -->

#### Creating a Category

1. Click **Add Category**
2. Enter the category details:

| Field | Description |
|-------|-------------|
| **Name** | Category name (e.g., "Groceries") |
| **Parent** | Optional parent category for nesting |
| **Type** | Income or Expense |
| **Colour** | Visual colour for reports and charts |

3. Click **Save**

#### Editing a Category

Click the edit button next to any category to modify its name, parent, type, or colour.

#### Deleting a Category

Categories can only be deleted if no transactions reference them. If transactions use the category, you must reassign them first or choose to merge the category into another one.

### Income vs Expense Categories

Each category is marked as either **Income** or **Expense**:

- **Income categories** -- Salary, freelance income, investment returns, etc.
- **Expense categories** -- Groceries, rent, utilities, entertainment, etc.

This classification determines how transactions are counted in reports (income vs. expenses charts).

### System Categories

Monize includes a set of default system categories that cannot be deleted. These provide a starting point and cover common financial categories. You can rename them or add child categories to customize them for your needs.

---

## Payees

Payees represent the people, businesses, or entities you transact with. Every transaction can optionally be assigned a payee.

### Managing Payees

Navigate to **Tools > Payees** to access the payee management page.

![Payees Page](images/payees-page.png)
<!-- Screenshot: The payees management page showing a list of payees with default categories and transaction counts -->

#### Creating a Payee

1. Click **Add Payee**
2. Enter the payee details:

| Field | Description |
|-------|-------------|
| **Name** | Payee name (e.g., "Amazon", "City Hydro") |
| **Default Category** | Auto-assigned category for new transactions with this payee |
| **Aliases** | Wildcard patterns for matching imported transaction names (can be added during creation) |
| **Notes** | Optional notes about the payee |

3. Click **Save**

You can add aliases directly during payee creation -- there is no need to save the payee first and then edit it to add aliases.

Payees can also be created inline when creating a transaction -- if you type a name that does not exist, you can create it on the fly.

#### Editing a Payee

Click the edit button next to any payee to modify its name, default category, or notes.

#### Deleting a Payee

Payees can be deleted. Transactions that referenced the deleted payee will have their payee field cleared.

### Default Categories

One of the most powerful features of payees is the **default category**. When you assign a default category to a payee:

1. The next time you create a transaction for that payee, the category is automatically filled in
2. This saves time and ensures consistent categorization
3. You can always override the default for individual transactions
4. During [import](Importing-Transactions), the default category is applied automatically when the payee is matched

For example, if you set "Loblaws" with a default category of "Groceries," every new transaction to Loblaws will automatically be categorized as Groceries.

### Payee Aliases

Payee aliases let you map multiple variations of a payee name to a single canonical payee. This is especially useful for imported transactions, where banks often append location codes, reference numbers, or other suffixes to payee names.

#### How Aliases Work

When a transaction is imported (via CSV, OFX/QFX, or QIF), Monize resolves the payee name in this order:

1. **Exact name match** -- If a payee with the same name exists, use it
2. **Alias match** -- If a payee alias pattern matches the imported name, use the canonical payee
3. **Create new** -- If no match is found, create a new payee

When an alias matches, the transaction is assigned to the alias's parent payee, and that payee's default category is applied.

#### Creating Aliases

Aliases are managed from the payee edit form:

1. Navigate to **Tools > Payees**
2. Click **Edit** on a payee
3. In the **Aliases** section, type a pattern and click **Add** (or press Enter)

#### Wildcard Patterns

Aliases support the `*` wildcard character, which matches zero or more characters. Matching is case-insensitive.

| Pattern | Matches | Does Not Match |
|---------|---------|----------------|
| `STARBUCKS*` | "STARBUCKS", "STARBUCKS #1234", "STARBUCKS MAIN ST" | "MY STARBUCKS" |
| `*Amazon*` | "Amazon", "Amazon AWS", "Pay Amazon" | -- |
| `SHELL*STATION` | "Shell Fuel Station", "SHELL GAS STATION #45" | "Shell" |
| `Tim Hortons` | "Tim Hortons" (exact, case-insensitive) | "Tim Hortons #1234" |

> **Tip:** Set up aliases for your most common payees before importing transactions. For example, create a "Starbucks" payee with alias `STARBUCKS*` to catch all Starbucks locations in your bank file.

#### Managing Aliases

- Aliases are displayed alphabetically below the alias input field
- Click **Remove** next to any alias to delete it
- Each payee can have multiple aliases

### Merging Payees

If you have duplicate payees (e.g., "Amazon" and "Amazon.com"), you can merge them to consolidate all transactions under a single payee.

#### How to Merge

1. Navigate to **Tools > Payees**
2. Click the **Merge** button (purple) on the payee you want to eliminate
3. In the merge dialog:
   - The **source payee** (the one being merged away) is shown at the top with its transaction count
   - Select the **target payee** (the one to keep) from the dropdown
   - Optionally check **"Add as alias"** (checked by default) to create an alias on the target payee using the source payee's name
4. Click **Merge Payee**

#### What Happens During a Merge

| Action | Detail |
|--------|--------|
| **Transactions reassigned** | All transactions from the source payee are moved to the target payee |
| **Scheduled transactions reassigned** | All scheduled transactions from the source are moved to the target |
| **Alias created** (optional) | The source payee's name is added as an alias on the target payee |
| **Source deleted** | The source payee and all its aliases are permanently deleted |

> **Example:** You have "Tim Hortons" (50 transactions) and "TIM HORTONS #1234" (3 transactions). Merge "TIM HORTONS #1234" into "Tim Hortons" with "Add as alias" checked. Result: "Tim Hortons" now has 53 transactions and an alias `TIM HORTONS #1234` that will catch future imports with that name.

### Deactivating Unused Payees

Over time, you may accumulate payees that are no longer relevant. Rather than deleting them (which clears the payee from historical transactions), you can deactivate them. Deactivated payees are hidden from dropdowns but remain on existing transactions.

#### Bulk Deactivation

1. Click the **"Deactivate Unused"** button on the Payees page
2. Configure the criteria:
   - **Maximum transactions** -- Include payees with this many transactions or fewer (0-20)
   - **Months unused** -- Include payees not used for this long (6-120 months)
3. Click **"Preview Unused Payees"** to see candidates
4. Review the list, which shows each payee's name, transaction count, and last used date
5. Use **"Select all"** / **"Select none"** or check individual payees
6. Click **"Deactivate"** to deactivate the selected payees

#### Reactivating a Payee

To reactivate a deactivated payee:

1. Filter the payee list by **Inactive** status
2. Click the **Reactivate** button on the payee row
3. Confirm in the dialog

### Auto-Assign Default Categories

Monize can analyze your transaction history to suggest default categories for payees that do not have one set.

1. Click the **"Auto-Assign Categories"** button on the Payees page
2. Configure the criteria:
   - **Minimum transactions** -- Only consider payees with at least this many transactions (1-50)
   - **Category match percentage** -- The category must be used in at least this percentage of transactions (50-100%)
   - **Only without category** -- Optionally limit to payees that do not already have a default category
3. Click **"Preview Suggestions"** to see candidates
4. Each suggestion shows the payee name, suggested category, and match percentage (colour-coded: green for 90%+, blue for 75%+, yellow for below 75%)
5. Select the suggestions you want to apply
6. Click **"Apply"** to set the default categories

### Payee Auto-Complete

When typing a payee name in the transaction form, Monize provides auto-complete suggestions based on:

1. **Existing payees** matching your typed text
2. **Most frequently used** payees appearing first
3. **Recently used** payees given priority

This makes data entry faster and more consistent.

### Most Used and Recently Used

The payee system tracks usage statistics to improve the auto-complete experience:

- **Most Used** -- Payees with the highest transaction count appear first in suggestions
- **Recently Used** -- Payees from recent transactions are prioritized for quick access

The payee list includes a **Last Used** column showing the date of each payee's most recent transaction, making it easy to identify stale payees.

### Sort Preferences

Sort preferences on the Payees, Categories, Currencies, and Securities pages are saved to your browser's local storage. Your chosen sort column and direction persist between sessions so you do not need to re-sort each time you visit the page.

These statistics are computed efficiently using a single database query that includes the default category information.
