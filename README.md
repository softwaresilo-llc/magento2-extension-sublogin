# Magento 2 Extension Sublogin (Company Accounts & Subaccounts)

> Commercial Magento 2 Open Source & Adobe Commerce extension by **[SoftwareSilo](https://softwaresilo.io/en/magento-extensions)** (formerly **MageB2B**).
> **[Product Page & Live Demo](https://softwaresilo.io/en/magento2-extension-subaccounts)** · **[Documentation](https://kb.softwaresilo.io/sublogin)** · **[B2B Commerce Suite](https://softwaresilo.io/en/b2b-commerce-suite)**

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

## Compatibility, Pricing & Add-ons

| Attribute | Details |
| --- | --- |
| **Vendor** | SoftwareSilo LLC (formerly MageB2B) |
| **Platform Compatibility** | Magento 2 Open Source & Adobe Commerce |
| **Composer Package(s)** | `mageb2b/sublogin` (private Composer repository) |
| **Base License** | **$599 USD** one-time fee per Magento domain (includes 3 months of support & updates; optional 6- and 12-month support extensions) |
| **Optional Installation Service** | $69 USD |
| **Hyvä Theme Compatibility** | Supported via optional **Hyvä Theme Compatibility** add-on ($399 USD) |
| **API & Headless Integration** | SOAP / REST API Interface ($399 USD) · GraphQL API ($399 USD) |

### Available Add-ons

| Add-on | Code | Price |
| --- | --- | ---: |
| Permissions & Roles | `role` | $299 USD |
| CSV Import / Export | `importexport` | $199 USD |
| Custom Catalog | `customcatalog` | $199 USD |
| Manage Budgets | `budget` | $199 USD |
| Order Approval | `orderapproval` | $199 USD |
| SOAP / REST API Interface | `api` | $399 USD |
| GraphQL API | `graph-ql` | $399 USD |
| Hyvä Theme Compatibility | `hyva` | $399 USD |
| Budget One-Time | `budget-one-time` | Included ($0) |
| Budget API | `budget-api` | Included ($0) |
| Costcenter | `costcenter` | Included ($0) |
| Mageplaza OSC | `mageplaza-osc` | Included ($0) |
| Role API | `role-api` | Included ($0) |
| Transform | `transform` | Included ($0) |
| Signup | `signup` | Included ($0) |
| Sample Data (optional development fixtures) | `sample-data` | Included ($0) |

> Prices reflect the current SoftwareSilo catalog and are subject to change. Check live pricing, bundles, and agency/reseller discounts on the [product page](https://softwaresilo.io/en/magento2-extension-subaccounts).

## Part of the SoftwareSilo Magento 2 B2B Suite

SoftwareSilo (formerly MageB2B) develops a modular ecosystem of 25+ commercial Magento 2 Open Source and Adobe Commerce extensions designed to work standalone or together as a complete B2B storefront:

- **Accounts & Sales Operations**: [Sublogin / Company Accounts](https://softwaresilo.io/en/magento2-extension-subaccounts) · [Sales Staff](https://softwaresilo.io/en/magento2-extension-salesstaff) · [Customer ID](https://softwaresilo.io/en/magento2-extension-customerid) · [Customer Documents](https://softwaresilo.io/en/magento2-extension-customerdocuments) · [Customer 2FA](https://softwaresilo.io/en/magento2-extension-customer-two-factor-authentication)
- **Quoting, Procurement & Ordering**: [B2B Quote](https://softwaresilo.io/en/magento2-extension-b2b-quote) · [OCI & cXML PunchOut](https://softwaresilo.io/en/magento2-extension-punchout) · [Quick Order](https://softwaresilo.io/en/magento2-extension-quick-order) · [Ordered Products](https://softwaresilo.io/en/magento2-extension-ordered-products) · [One Step Checkout](https://softwaresilo.io/en/magento2-extension-one-step-checkout)
- **B2B Pricing & Catalog Control**: [Price System (Full Suite)](https://softwaresilo.io/en/magento2-extension-pricesystem) · [Customer-Specific Prices](https://softwaresilo.io/en/magento2-extension-customerspecific-prices) · [Category-Specific Prices](https://softwaresilo.io/en/magento2-extension-categoryspecific-prices) · [Price Lists](https://softwaresilo.io/en/magento2-extension-pricelists) · [Product-Customer Matrix](https://softwaresilo.io/en/magento2-extension-productcustomermatrix-prices) · [Custom Catalog](https://softwaresilo.io/en/magento2-extension-custom-catalog) · [Product Fees](https://softwaresilo.io/en/magento2-extension-product-fees)
- **Checkout, Shipping & Order Management**: [Payment Profiles](https://softwaresilo.io/en/magento2-extension-paymentprofiles) · [Shipping Conditions](https://softwaresilo.io/en/magento2-extension-shipping-conditions) · [Flex Shipping](https://softwaresilo.io/en/magento2-extension-flex-shipping) · [Order Split](https://softwaresilo.io/en/magento2-extension-order-split) · [Flexible Order Cancellation](https://softwaresilo.io/en/magento2-extension-flexible-order-cancellation) · [Workflow Automation](https://softwaresilo.io/en/magento2-extension-workflow-automation)
- **EU / DACH Compliance & Accounting**: [E-Invoice (XRechnung / ZUGFeRD)](https://softwaresilo.io/en/magento2-extension-e-invoice) · [DATEV Export Pro](https://softwaresilo.io/en/magento2-extension-datev-export) · [Digital Product Passport (DPP)](https://softwaresilo.io/en/magento2-extension-digital-product-passport)

Explore the complete catalog at [softwaresilo.io/en/b2b-commerce-suite](https://softwaresilo.io/en/b2b-commerce-suite).

## Installation

This is a commercial Magento 2 / Adobe Commerce extension. **The source code is not published in this repository** — this repository serves as an official information and documentation overview page.

Licensed customers install and update the module (`mageb2b/sublogin`) via Composer from SoftwareSilo's private package repository using the credentials provided in their SoftwareSilo account. Full setup instructions are available in the [documentation](https://kb.softwaresilo.io/sublogin).

## Documentation & Resources

- **Product page & demo**: https://softwaresilo.io/en/magento2-extension-subaccounts
- **Knowledge Base documentation**: https://kb.softwaresilo.io/sublogin
- **All Magento 2 extensions**: https://softwaresilo.io/en/magento-extensions
- **B2B Commerce Suite overview**: https://softwaresilo.io/en/b2b-commerce-suite
- **Agency & Reseller Program (25% partner discount)**: https://softwaresilo.io/en/reseller
- **Support & sales contact**: https://softwaresilo.io/en/contact
- **Machine-readable catalog (`llms.txt`)**: https://softwaresilo.io/llms.txt
- **AI / Agent Commerce MCP server**: https://softwaresilo.io/mcp

## License

Commercial license by SoftwareSilo LLC. This repository is an information page only and does not contain source code or grant usage rights for the extension.
