# SauceDemo – Test Scenarios

## Objective
Validate the core shopping workflows of the SauceDemo
web application through manual testing.

## Test Scenarios

| Scenario ID | Module | Test Scenario | Priority |
|---|---|---|---|
| TS_001 | Login | Verify login with valid credentials | High |
| TS_002 | Login | Verify login with invalid credentials | High |
| TS_003 | Login | Verify login with empty username or password | High |
| TS_004 | Login | Verify the error message for a locked-out user | High |
| TS_005 | Inventory | Verify that product names, images and prices are displayed | High |
| TS_006 | Sorting | Verify product sorting by name in both directions | Medium |
| TS_007 | Sorting | Verify product sorting by price in both directions | Medium |
| TS_008 | Product Details | Verify product details match the inventory listing | Medium |
| TS_009 | Cart | Verify adding a product to the cart | High |
| TS_010 | Cart | Verify adding multiple products to the cart | High |
| TS_011 | Cart | Verify the cart badge reflects the item count | High |
| TS_012 | Cart | Verify removing a product from the cart | High |
| TS_013 | Checkout | Verify checkout with valid customer details | High |
| TS_014 | Checkout | Verify validation for missing required fields | High |
| TS_015 | Order Overview | Verify the item subtotal, tax and total | High |
| TS_016 | Checkout | Verify cancelling checkout | Medium |
| TS_017 | Order Confirmation | Verify the confirmation message after finishing an order | High |
| TS_018 | Navigation | Verify returning to the inventory page | Medium |
| TS_019 | Logout | Verify that the user can log out | High |

## Execution Status
Planned – not yet executed.

## Out of Scope
- User registration
- Product search
- Real payment processing
