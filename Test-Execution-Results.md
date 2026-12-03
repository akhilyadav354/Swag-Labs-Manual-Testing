
# Swag Labs – Test Execution Results

## 1. Test Execution Summary

| Metric | Result |
|---|---:|
| Total Test Cases | 36 |
| Executed | 36 |
| Passed | 32 |
| Failed | 4 |
| Not Executed | 0 |

## 2. Detailed Test Execution Results

| Test Case ID | Test Scenario | Actual Result | Status |
|---|---|---|---|
| TC-001 | Login with valid standard user | User logged in successfully and Products page was displayed. | Pass |
| TC-002 | Login with locked-out user | Application displayed the locked-out user error message. | Pass |
| TC-003 | Login with invalid username | Authentication error message was displayed. | Pass |
| TC-004 | Login with invalid password | Authentication error message was displayed. | Pass |
| TC-005 | Login with empty username | Username required message was displayed. | Pass |
| TC-006 | Login with empty password | Password required message was displayed. | Pass |
| TC-007 | Login with problem user | User logged in successfully. | Pass |
| TC-008 | Login with performance glitch user | User eventually reached the Products page after a delay. | Pass |
| TC-009 | Login with error user | User logged in successfully. | Pass |
| TC-010 | Login with visual user | User logged in successfully. | Pass |
| TC-011 | Verify products are displayed | Products were displayed on the Products page. | Pass |
| TC-012 | Verify product information | Product names, images and prices were visible. | Pass |
| TC-013 | Open product details | Selected product details were displayed. Add to Cart and Remove controls worked. | Pass |
| TC-014 | Sort products A to Z | Products were sorted alphabetically. | Pass |
| TC-015 | Sort products Z to A | Products were sorted in reverse alphabetical order. | Pass |
| TC-016 | Sort price low to high | Products were sorted by ascending price. | Pass |
| TC-017 | Sort price high to low | Products were sorted by descending price. | Pass |
| TC-018 | Add one product to cart | Selected product was added successfully. | Pass |
| TC-019 | Add multiple products to cart | Multiple products were added and removed successfully. | Pass |
| TC-020 | Verify cart contents | Selected products were displayed in the cart. | Pass |
| TC-021 | Remove product from cart | Selected product was removed successfully. | Pass |
| TC-022 | Continue shopping | User returned to the Products page. | Pass |
| TC-023 | Verify cart quantity | Cart indicator updated correctly. | Pass |
| TC-024 | Checkout with empty cart | Checkout opened the checkout information page even though the cart was empty. | Pass* |
| TC-025 | Checkout with valid information | User entered checkout details, completed the order and downloaded the bill PDF. | Pass |
| TC-026 | Empty first name | First Name required message was displayed. | Pass |
| TC-027 | Empty last name | Last Name required message was displayed. | Pass |
| TC-028 | Empty postal code | Postal Code required message was displayed. | Pass |
| TC-029 | Special characters in checkout fields | Application accepted the entered special characters. | Pass |
| TC-030 | Complete checkout | Order was submitted successfully and bill PDF was generated and downloaded. | Pass |
| TC-031 | Problem user product behavior | Multiple products displayed the same or incorrect dog image. Some Add to Cart and Remove controls behaved inconsistently. | Fail |
| TC-032 | Performance glitch user behavior | After clicking login, the page remained blank/loading for several minutes before Products appeared. | Fail |
| TC-033 | Error user cart behavior | Some products could not be added. Some Add to Cart controls failed, and Remove controls on the Products page did not work. | Fail |
| TC-034 | Visual user catalog display | Product size variants appeared as separate product cards, which looked visually inconsistent. | Fail* |
| TC-035 | Browser Back after payment | Browser Back navigated through the previous pages one by one after order completion. | Pass |
| TC-036 | Verify logout | Logout worked successfully and the user was logged out. | Pass |

## 3. Test Execution Observations

### Passed Test Cases
- Login and authentication scenarios worked as expected.
- Product listing and sorting functionality worked.
- Shopping cart operations mostly worked correctly.
- Checkout validation messages appeared for missing required fields.
- Order completion and bill PDF download worked.
- Logout functionality worked successfully.

### Failed Test Cases
- **TC-031:** Incorrect or repeated product images and inconsistent cart controls with the problem user.
- **TC-032:** Long loading delay with the performance glitch user.
- **TC-033:** Inconsistent Add to Cart and Remove functionality with the error user.
- **TC-034:** Product catalog appearance seemed inconsistent with the visual user.

## 4. Notes

- **TC-024:** Marked Pass based on the observed application behavior. Confirm the expected empty-cart checkout behavior against the project requirements.
- **TC-034:** The visual issue needs confirmation against the expected product catalog design before treating it as a confirmed defect.

## 5. Final Result

A total of 36 test cases were executed. 32 test cases passed and 4 were marked as failed based on the observed behavior.

**Overall Status:** Testing Completed – Issues Identified.# Swag Labs – Test Execution Results

## 1. Test Execution Summary

| Metric | Result |
|---|---:|
| Total Test Cases | 36 |
| Executed | 36 |
| Passed | 32 |
| Failed | 4 |
| Not Executed | 0 |

## 2. Detailed Test Execution Results

| Test Case ID | Test Scenario | Actual Result | Status |
|---|---|---|---|
| TC-001 | Login with valid standard user | User logged in successfully and Products page was displayed. | Pass |
| TC-002 | Login with locked-out user | Application displayed the locked-out user error message. | Pass |
| TC-003 | Login with invalid username | Authentication error message was displayed. | Pass |
| TC-004 | Login with invalid password | Authentication error message was displayed. | Pass |
| TC-005 | Login with empty username | Username required message was displayed. | Pass |
| TC-006 | Login with empty password | Password required message was displayed. | Pass |
| TC-007 | Login with problem user | User logged in successfully. | Pass |
| TC-008 | Login with performance glitch user | User eventually reached the Products page after a delay. | Pass |
| TC-009 | Login with error user | User logged in successfully. | Pass |
| TC-010 | Login with visual user | User logged in successfully. | Pass |
| TC-011 | Verify products are displayed | Products were displayed on the Products page. | Pass |
| TC-012 | Verify product information | Product names, images and prices were visible. | Pass |
| TC-013 | Open product details | Selected product details were displayed. Add to Cart and Remove controls worked. | Pass |
| TC-014 | Sort products A to Z | Products were sorted alphabetically. | Pass |
| TC-015 | Sort products Z to A | Products were sorted in reverse alphabetical order. | Pass |
| TC-016 | Sort price low to high | Products were sorted by ascending price. | Pass |
| TC-017 | Sort price high to low | Products were sorted by descending price. | Pass |
| TC-018 | Add one product to cart | Selected product was added successfully. | Pass |
| TC-019 | Add multiple products to cart | Multiple products were added and removed successfully. | Pass |
| TC-020 | Verify cart contents | Selected products were displayed in the cart. | Pass |
| TC-021 | Remove product from cart | Selected product was removed successfully. | Pass |
| TC-022 | Continue shopping | User returned to the Products page. | Pass |
| TC-023 | Verify cart quantity | Cart indicator updated correctly. | Pass |
| TC-024 | Checkout with empty cart | Checkout opened the checkout information page even though the cart was empty. | Pass* |
| TC-025 | Checkout with valid information | User entered checkout details, completed the order and downloaded the bill PDF. | Pass |
| TC-026 | Empty first name | First Name required message was displayed. | Pass |
| TC-027 | Empty last name | Last Name required message was displayed. | Pass |
| TC-028 | Empty postal code | Postal Code required message was displayed. | Pass |
| TC-029 | Special characters in checkout fields | Application accepted the entered special characters. | Pass |
| TC-030 | Complete checkout | Order was submitted successfully and bill PDF was generated and downloaded. | Pass |
| TC-031 | Problem user product behavior | Multiple products displayed the same or incorrect dog image. Some Add to Cart and Remove controls behaved inconsistently. | Fail |
| TC-032 | Performance glitch user behavior | After clicking login, the page remained blank/loading for several minutes before Products appeared. | Fail |
| TC-033 | Error user cart behavior | Some products could not be added. Some Add to Cart controls failed, and Remove controls on the Products page did not work. | Fail |
| TC-034 | Visual user catalog display | Product size variants appeared as separate product cards, which looked visually inconsistent. | Fail* |
| TC-035 | Browser Back after payment | Browser Back navigated through the previous pages one by one after order completion. | Pass |
| TC-036 | Verify logout | Logout worked successfully and the user was logged out. | Pass |

## 3. Test Execution Observations

### Passed Test Cases
- Login and authentication scenarios worked as expected.
- Product listing and sorting functionality worked.
- Shopping cart operations mostly worked correctly.
- Checkout validation messages appeared for missing required fields.
- Order completion and bill PDF download worked.
- Logout functionality worked successfully.

### Failed Test Cases
- **TC-031:** Incorrect or repeated product images and inconsistent cart controls with the problem user.
- **TC-032:** Long loading delay with the performance glitch user.
- **TC-033:** Inconsistent Add to Cart and Remove functionality with the error user.
- **TC-034:** Product catalog appearance seemed inconsistent with the visual user.

## 4. Notes

- **TC-024:** Marked Pass based on the observed application behavior. Confirm the expected empty-cart checkout behavior against the project requirements.
- **TC-034:** The visual issue needs confirmation against the expected product catalog design before treating it as a confirmed defect.

## 5. Final Result

A total of 36 test cases were executed. 32 test cases passed and 4 were marked as failed based on the observed behavior.

**Overall Status:** Testing Completed – Issues Identified.
