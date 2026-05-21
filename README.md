# Magento 2 Extension Sublogin

This Magento 2 Extension lets B2B customers manage sub-accounts under one main customer account. It is built for companies where several employees, branches, departments, or locations order through the same Magento account but should not all have the same access.

Instead of sharing one login across a company, each user gets their own credentials and a controlled role in the buying process.

## What it is used for

- Create employee accounts under a main B2B customer account
- Let customers manage sub-accounts from the account area
- Control which addresses, payment methods, and shipping methods a user can use
- Let the main account or admin switch into a sub-account for support and testing
- Limit order visibility so users only see the orders they are allowed to see
- Add role-based permissions, spending limits, and order approval flows when needed
- Support reporting, import/export, and compatibility workflows around larger B2B account setups

## Typical Magento 2 use cases

- Companies with several buyers under one customer account
- Purchasing departments where employees need different checkout permissions
- Franchise or branch structures with central account ownership
- Field teams that need restricted access to addresses, shipping methods, or payment methods
- B2B stores where managers approve orders before they are submitted
- Accounts where spending limits are assigned by employee, branch, or department

## Feature overview

Sublogin creates a structured account model for Magento 2 B2B stores. A main customer account can create and manage users, assign addresses, control login access, and decide how much each user can see or do.

For more advanced account structures, the same setup can cover permission roles, group hierarchies, budget checks, order approval, reports, and catalog restrictions. The goal is to keep B2B account management inside Magento instead of spreading it across emails, manual notes, or ERP-side workarounds.

## Screenshots

### Sublogin settings

![Magento 2 Sublogin settings](screenshots/sublogin-config-general-settings.png)

Configure frontend behavior, account permissions, address handling, order visibility, and email behavior from the Magento admin panel.

### Admin sub-account grid

![Magento 2 admin sublogin grid](screenshots/sublogin-admin-grid.png)

Admins can view and manage sub-accounts for a customer, including status, account data, and quick access to edit actions.

### Admin sub-account edit form

![Magento 2 admin sublogin edit form](screenshots/sublogin-admin-edit-form.png)

Each sub-account can have its own profile, status, addresses, login settings, and account-specific options.

### Customer account overview

![Magento 2 customer account sublogin overview](screenshots/customer-account-sublogin-overview.png)

The main customer can manage sub-accounts from the storefront account area without contacting support for every user change.

### Frontend sub-account management

![Magento 2 frontend sublogin management grid](screenshots/sublogin-frontend-management-grid.png)

Customers can review users, edit account data, and switch into a sub-account when they need to check permissions or help with an order.

### Login context

![Magento 2 Sublogin login context](screenshots/sublogin-login-context.png)

The login context keeps track of whether a user is acting as the main account, a sub-account, or through an assisted login flow.

### Order flow

![Magento 2 Sublogin order flow](screenshots/sublogin-order-flow.png)

Orders can retain the sub-account context, so order history and internal checks stay tied to the user who placed the order.

### Role permissions

![Magento 2 Sublogin role permissions](screenshots/sublogin-role-permissions.png)

Role permissions help define what a user can see or do, from product access to checkout and order visibility.

### Budget control

![Magento 2 Sublogin budget control](screenshots/sublogin-budget-control.png)

Spending limits can be managed for users or account structures, helping larger customers keep purchasing under control.

### Order approval

![Magento 2 Sublogin order approval](screenshots/sublogin-order-approval.png)

Approval flows can route orders through a manager before they continue, especially when order value or user role requires an extra check.

## Installation

This is a commercial Magento 2 Extension. The source code is not published in this repository.

Customers receive access through SoftwareSilo after purchase. Installation and update instructions are available in the customer account and in the documentation.

## Documentation

- Product page: https://softwaresilo.io/en/magento2-extension-subaccounts
- Documentation: https://kb.softwaresilo.io/sublogin
- Support: https://softwaresilo.io/en/contact

## License

Commercial license. This repository is an information page only and does not grant usage rights for the extension.
