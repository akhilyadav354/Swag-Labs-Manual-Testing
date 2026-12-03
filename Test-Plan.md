# Swag Labs – Test Cases

**Application:** https://www.saucedemo.com/  
**Module:** Manual Testing  
**Total Test Cases:** 36

## 1. Login Module

| Test Case ID | Test Scenario | Expected Result |

| TC-001 | Login with valid standard user | User should log in successfully. |
| TC-002 | Login with locked-out user | Locked-out error should be displayed. |
| TC-003 | Login with invalid username | Authentication error should be displayed. |
| TC-004 | Login with invalid password | Authentication error should be displayed. |
| TC-005 | Login with empty username | Username required message should appear. |
| TC-006 | Login with empty password | Password required message should appear. |
| TC-007 | Login with problem user | User should be able to log in. |
| TC-008 | Login with performance glitch user | User should eventually reach the Products page. |
| TC-009 | Login with error user | User should be able to log in. |
| TC-010 | Login with visual user | User should be able to log in. |

## 2. Products Module

| Test Case ID | Test Scenario | Expected Result |

| TC-011 | Verify products are displayed | Products should appear on the Products page. |
| TC-012 | Verify product information | Product names, images and prices should be visible. |
| TC-013 | Open product details | Selected product details should be displayed. |
| TC-014 | Sort products A to Z | Products should be sorted alphabetically. |
| TC-015 | Sort products Z to A | Products should be sorted in reverse alphabetical order. |
| TC-016 | Sort price low to high | Products should be sorted by ascending price. |
| TC-017 | Sort price high to low | Products should be sorted by descending price. |

## 3. Shopping Cart Module

| Test Case ID | Test Scenario | Expected Result |

| TC-018 | Add one product to cart | Selected product should be added to the cart. |
| TC-019 | Add multiple products to cart | All selected products should be added. |
| TC-020 | Verify cart contents | Cart should display the selected products. |
| TC-021 | Remove product from cart | Selected product should be removed. |
| TC-022 | Continue shopping | User should return to the Products page. |
| TC-023 | Verify cart quantity | Cart indicator should show the correct quantity. |

## 4. Checkout Module

| Test Case ID | Test Scenario | Expected Result |

| TC-024 | Checkout with empty cart | Checkout should follow the application's defined empty-cart behavior. |
| TC-025 | Checkout with valid information | User should be able to enter information and continue checkout. |
| TC-026 | Submit checkout with empty first name | First Name required message should appear. |
| TC-027 | Submit checkout with empty last name | Last Name required message should appear. |
| TC-028 | Submit checkout with empty postal code | Postal Code required message should appear. |
| TC-029 | Enter special characters in checkout fields | Application should handle the entered characters correctly. |
| TC-030 | Complete checkout | Order confirmation should be displayed. |

## 5. User-Specific Behavior

| Test Case ID | Test Scenario | Expected Result |

| TC-031 | Verify problem user product behavior | Product images and cart controls should work correctly. |
| TC-032 | Verify performance glitch user behavior | Application should load within an acceptable time. |
| TC-033 | Verify error user cart behavior | Add to Cart and Remove controls should work correctly. |
| TC-034 | Verify visual user catalog display | Product catalog should display correctly without visual issues. |

## 6. Navigation and Logout

| Test Case ID | Test Scenario | Expected Result |

| TC-035 | Use browser Back after payment | Browser navigation should work without unexpected behavior. |
| TC-036 | Verify logout | User should be logged out and returned to the login page. |

---

