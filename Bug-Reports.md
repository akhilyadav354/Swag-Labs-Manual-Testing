# Swag Labs – Bug Reports

## Project Information

- **Application:** https://www.saucedemo.com/
- **Testing Type:** Manual Testing
- **Total Bugs Identified:** 4
- **Status:** Testing Completed

---

## BUG-001: Incorrect Product Images and Cart Controls

| Field | Details |
|---|---|
| Bug ID | BUG-001 |
| Test Case ID | TC-031 |
| Bug Title | Incorrect product images displayed for problem user |
| Module | Products / Shopping Cart |
| Severity | Medium |
| Priority | P2 |
| Status | Open |
| Test User | problem_user |

**Steps to Reproduce:**
1. Open the SauceDemo application.
2. Log in using `problem_user`.
3. Navigate to the Products page.
4. Observe the product images.
5. Try using Add to Cart and Remove controls.

**Expected Result:**

Each product should display its correct image, and cart controls should work properly.

**Actual Result:**

Multiple products displayed the same or incorrect dog image. Some Add to Cart and Remove controls behaved inconsistently.

---

## BUG-002: Long Loading Time After Login

| Field | Details |
|---|---|
| Bug ID | BUG-002 |
| Test Case ID | TC-032 |
| Bug Title | Application takes too long to load after login |
| Module | Login / Performance |
| Severity | High |
| Priority | P1 |
| Status | Open |
| Test User | performance_glitch_user |

**Steps to Reproduce:**
1. Open the SauceDemo application.
2. Enter `performance_glitch_user`.
3. Enter the password `secret_sauce`.
4. Click Login.
5. Observe the page loading behavior.

**Expected Result:**

The Products page should load within an acceptable time.

**Actual Result:**

The page remained blank or loading for several minutes before the Products page appeared.

---

## BUG-003: Add to Cart and Remove Controls Not Working Properly

| Field | Details |
|---|---|
| Bug ID | BUG-003 |
| Test Case ID | TC-033 |
| Bug Title | Inconsistent cart functionality for error user |
| Module | Shopping Cart |
| Severity | High |
| Priority | P1 |
| Status | Open |
| Test User | error_user |

**Steps to Reproduce:**
1. Open the SauceDemo application.
2. Log in using `error_user`.
3. Navigate to the Products page.
4. Try adding different products to the cart.
5. Try removing products using the Remove controls on the Products page.

**Expected Result:**

All products should be added and removed successfully.

**Actual Result:**

Some products could not be added to the cart. Some Add to Cart controls failed, and Remove controls on the Products page did not work.

---

## BUG-004: Product Catalog Visual Inconsistency

| Field | Details |
|---|---|
| Bug ID | BUG-004 |
| Test Case ID | TC-034 |
| Bug Title | Unexpected product catalog display for visual user |
| Module | Products / UI |
| Severity | Low |
| Priority | P3 |
| Status | Needs Verification |
| Test User | visual_user |

**Steps to Reproduce:**
1. Open the SauceDemo application.
2. Log in using `visual_user`.
3. Navigate to the Products page.
4. Observe the product cards and size variants.

**Expected Result:**

The product catalog should follow the intended design and display products consistently.

**Actual Result:**

Product size variants appeared as separate product cards, which looked visually inconsistent.

**Note:** Confirm this behavior against the expected design before treating it as a confirmed defect.

---

## Bug Summary

| Bug ID | Bug Title | Severity | Priority | Status |
|---|---|---|---|---|
| BUG-001 | Incorrect product images and cart controls | Medium | P2 | Open |
| BUG-002 | Long loading time after login | High | P1 | Open |
| BUG-003 | Cart controls not working properly | High | P1 | Open |
| BUG-004 | Product catalog visual inconsistency | Low | P3 | Needs Verification |

## Final Observation

Four issues were recorded during manual testing. Three require investigation, while the visual catalog observation needs confirmation against the expected design.

**Testing Status:** Completed# Swag Labs – Bug Reports

## Project Information

- **Application:** https://www.saucedemo.com/
- **Testing Type:** Manual Testing
- **Total Bugs Identified:** 4
- **Status:** Testing Completed

---

## BUG-001: Incorrect Product Images and Cart Controls

| Field | Details |
|---|---|
| Bug ID | BUG-001 |
| Test Case ID | TC-031 |
| Bug Title | Incorrect product images displayed for problem user |
| Module | Products / Shopping Cart |
| Severity | Medium |
| Priority | P2 |
| Status | Open |
| Test User | problem_user |

**Steps to Reproduce:**
1. Open the SauceDemo application.
2. Log in using `problem_user`.
3. Navigate to the Products page.
4. Observe the product images.
5. Try using Add to Cart and Remove controls.

**Expected Result:**

Each product should display its correct image, and cart controls should work properly.

**Actual Result:**

Multiple products displayed the same or incorrect dog image. Some Add to Cart and Remove controls behaved inconsistently.

---

## BUG-002: Long Loading Time After Login

| Field | Details |
|---|---|
| Bug ID | BUG-002 |
| Test Case ID | TC-032 |
| Bug Title | Application takes too long to load after login |
| Module | Login / Performance |
| Severity | High |
| Priority | P1 |
| Status | Open |
| Test User | performance_glitch_user |

**Steps to Reproduce:**
1. Open the SauceDemo application.
2. Enter `performance_glitch_user`.
3. Enter the password `secret_sauce`.
4. Click Login.
5. Observe the page loading behavior.

**Expected Result:**

The Products page should load within an acceptable time.

**Actual Result:**

The page remained blank or loading for several minutes before the Products page appeared.

---

## BUG-003: Add to Cart and Remove Controls Not Working Properly

| Field | Details |
|---|---|
| Bug ID | BUG-003 |
| Test Case ID | TC-033 |
| Bug Title | Inconsistent cart functionality for error user |
| Module | Shopping Cart |
| Severity | High |
| Priority | P1 |
| Status | Open |
| Test User | error_user |

**Steps to Reproduce:**
1. Open the SauceDemo application.
2. Log in using `error_user`.
3. Navigate to the Products page.
4. Try adding different products to the cart.
5. Try removing products using the Remove controls on the Products page.

**Expected Result:**

All products should be added and removed successfully.

**Actual Result:**

Some products could not be added to the cart. Some Add to Cart controls failed, and Remove controls on the Products page did not work.

---

## BUG-004: Product Catalog Visual Inconsistency

| Field | Details |
|---|---|
| Bug ID | BUG-004 |
| Test Case ID | TC-034 |
| Bug Title | Unexpected product catalog display for visual user |
| Module | Products / UI |
| Severity | Low |
| Priority | P3 |
| Status | Needs Verification |
| Test User | visual_user |

**Steps to Reproduce:**
1. Open the SauceDemo application.
2. Log in using `visual_user`.
3. Navigate to the Products page.
4. Observe the product cards and size variants.

**Expected Result:**

The product catalog should follow the intended design and display products consistently.

**Actual Result:**

Product size variants appeared as separate product cards, which looked visually inconsistent.

**Note:** Confirm this behavior against the expected design before treating it as a confirmed defect.

---

## Bug Summary

| Bug ID | Bug Title | Severity | Priority | Status |
|---|---|---|---|---|
| BUG-001 | Incorrect product images and cart controls | Medium | P2 | Open |
| BUG-002 | Long loading time after login | High | P1 | Open |
| BUG-003 | Cart controls not working properly | High | P1 | Open |
| BUG-004 | Product catalog visual inconsistency | Low | P3 | Needs Verification |

## Final Observation

Four issues were recorded during manual testing. Three require investigation, while the visual catalog observation needs confirmation against the expected design.

**Testing Status:** Completed
