# Product catalog and details

| ID | Title | Priority | Status |
| --- | --- | --- | --- |
| PROD-CAT-001 | Check product information on product cards | High | Pass |
| PROD-CAT-002 | Open the product details page from the catalog | High | Pass |
| PROD-CAT-003 | Add a product to the cart from the catalog | High | Pass |
| PROD-CAT-004 | Filter products by category | Medium | Pass |
| PROD-CAT-005 | Filter products by tag | Medium | Pass |
| PROD-CAT-006 | Filter products by manufacturer | Medium | Fail |
| PROD-SRCH-001 | Search for existing products | High | Pass |
| PROD-SRCH-002 | Search for non-existing products | Medium | Pass |
| PROD-SRCH-003 | Search with extra spaces and different letter case | Medium | Pass |
| PROD-SRCH-004 | Search with SQL injection input | Medium | Pass |
| PROD-SRCH-005 | Search with XSS injection input | Medium | Fail |
| PROD-DET-001 | Check product information on the details page | High | Pass |
| PROD-DET-002 | Add a product to the cart from the details page | High | Pass |
| PROD-DET-003 | Add a product to the cart with invalid quantities | Medium | Pass |
| PROD-DET-004 | Change product options and check the cart | Medium | Pass |
| PROD-DET-005 | Add a product to the wishlist | Medium | Pass |
| PROD-DET-006 | Write a product review | Medium | Pass |
| PROD-WISH-001 | Add a product from the wishlist to the cart | Medium | Pass |
| PROD-WISH-002 | Update product quantity in the wishlist | Medium | Pass |
| PROD-WISH-003 | Remove a product from the wishlist | Medium | Pass |

## PROD-CAT-001: Check product information on product cards

| Field | Value |
| --- | --- |
| Feature | Product catalog |
| Checklist ref | 2.1.1 |
| Priority | High |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | None |
| Test data | None |

**Steps**

1. Open the product catalog page
2. Check the displayed featured product cards

**Expected result:** Product cards are displayed; each card shows the product name, image, rating, price and "Add to cart" button of its own product

**Actual result:** As expected

**Status:** Pass

## PROD-CAT-002: Open the product details page from the catalog

| Field | Value |
| --- | --- |
| Feature | Product catalog |
| Checklist ref | 2.1.2 |
| Priority | High |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | None |
| Test data | None |

**Steps**

1. Open the product catalog page
2. Click a product name or image
3. Check the opened page

**Expected result:** User is navigated to the details page of the selected product; the page shows the information of that product

**Actual result:** As expected

**Status:** Pass

## PROD-CAT-003: Add a product to the cart from the catalog

| Field | Value |
| --- | --- |
| Feature | Product catalog |
| Checklist ref | 2.1.3 |
| Priority | High |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | None |
| Test data | None |

**Steps**

1. Open the product catalog page
2. Click "Add to cart" on a product
3. Open the shopping cart and check the result
4. Click "Add to cart" on the same product again
5. Open the shopping cart and check the result

**Expected result:** Product is added to the cart; "The product has been added to your shopping cart" message is displayed; the cart counter in the header is updated; adding the same product again increases its quantity

**Actual result:** As expected

**Status:** Pass

## PROD-CAT-004: Filter products by category

| Field | Value |
| --- | --- |
| Feature | Product catalog |
| Checklist ref | 2.1.4 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | None |
| Test data | Categories: Books; Computers &gt; Desktops, Notebooks, Accessories; Electronics &gt; Camera/Photos, Cell phones; Apparel & Shoes; Digital downloads; Jewelry; Gift Cards |

**Steps**

1. Open the product catalog page
2. In the left sidebar categories menu, click a category (and a subcategory if available)
3. Repeat for each category

**Expected result:** Catalog is filtered; only products from the selected category or subcategory are listed

**Actual result:** As expected

**Status:** Pass

## PROD-CAT-005: Filter products by tag

| Field | Value |
| --- | --- |
| Feature | Product catalog |
| Checklist ref | 2.1.5 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | None |
| Test data | Tags: apparel; awesome; book; camera; cell; compact; computer; cool; cover; digital; game; gift; jeans; jewelry; Mobile; phone; nice; shirt; shoes; TCP |

**Steps**

1. Open the product catalog page
2. In the left sidebar tags menu, click a tag
3. Repeat for each tag

**Expected result:** Catalog is filtered; only products with the selected tag are listed

**Actual result:** As expected

**Status:** Pass

## PROD-CAT-006: Filter products by manufacturer

| Field | Value |
| --- | --- |
| Feature | Product catalog |
| Checklist ref | 2.1.6 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | None |
| Test data | Manufacturer: Tricentis |

**Steps**

1. Open the product catalog page
2. In the left sidebar manufacturers menu, click a manufacturer
3. Repeat for each manufacturer

**Expected result:** Catalog is filtered; only products from the selected manufacturer are listed

**Actual result:** No products are listed

**Status:** Fail · **Defect:** [DEF-005](../defects.md#def-005)

## PROD-SRCH-001: Search for existing products

| Field | Value |
| --- | --- |
| Feature | Search |
| Checklist ref | 2.2.1 |
| Priority | High |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | None |
| Test data | Keywords: Computing; fiction; computer; laptop; training; camrecorder; smartphone; jeans; sneakers; music; earrings; gift card |

**Steps**

1. Click the search box in the header
2. Enter a keyword
3. Click "Search"
4. Repeat for each keyword

**Expected result:** Search results list products whose names contain the keyword

**Actual result:** As expected

**Status:** Pass

## PROD-SRCH-002: Search for non-existing products

| Field | Value |
| --- | --- |
| Feature | Search |
| Checklist ref | 2.2.2 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Negative |
| Preconditions | None |
| Test data | Keywords: abc; zzqqxx |

**Steps**

1. Click the search box in the header
2. Enter a keyword
3. Click "Search"
4. Repeat for each keyword

**Expected result:** No products are found; "No products were found that matched your criteria." message is displayed

**Actual result:** As expected

**Status:** Pass

## PROD-SRCH-003: Search with extra spaces and different letter case

| Field | Value |
| --- | --- |
| Feature | Search |
| Checklist ref | 2.2.3 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | None |
| Test data | Keywords: "   laptop   "; "LAPTOP"; "lapTOP" |

**Steps**

1. Click the search box in the header
2. Enter a keyword
3. Click "Search"
4. Repeat for each keyword

**Expected result:** Leading and trailing spaces are ignored and letter case does not matter; the results are the same as for "laptop"

**Actual result:** As expected

**Status:** Pass

## PROD-SRCH-004: Search with SQL injection input

| Field | Value |
| --- | --- |
| Feature | Search |
| Checklist ref | 2.2.3 |
| Priority | Medium |
| Test type | Security |
| Positive / negative | Negative |
| Preconditions | None |
| Test data | Keyword: ' OR '1'='1 |

**Steps**

1. Click the search box in the header
2. Enter the keyword
3. Click "Search"

**Expected result:** Input is treated as plain text; no SQL error or unexpected behavior occurs; "No products were found that matched your criteria." message is displayed

**Actual result:** As expected

**Status:** Pass

## PROD-SRCH-005: Search with XSS injection input

| Field | Value |
| --- | --- |
| Feature | Search |
| Checklist ref | 2.2.3 |
| Priority | Medium |
| Test type | Security |
| Positive / negative | Negative |
| Preconditions | None |
| Test data | Keyword: &lt;script&gt;alert(1)&lt;/script&gt; |

**Steps**

1. Click the search box in the header
2. Enter the keyword
3. Click "Search"

**Expected result:** Input is treated as plain text; no script is executed (no alert appears); no error page is displayed

**Actual result:** Input causes an internal error; error page is displayed

**Status:** Fail · **Defect:** [DEF-001](../defects.md#def-001)

## PROD-DET-001: Check product information on the details page

| Field | Value |
| --- | --- |
| Feature | Product details |
| Checklist ref | 2.3.1 |
| Priority | High |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | None |
| Test data | None |

**Steps**

1. Open the details page of a product
2. Check the displayed product information

**Expected result:** Page shows the full product information: name, image, rating, price and description, as well as other product-specific details

**Actual result:** As expected

**Status:** Pass

## PROD-DET-002: Add a product to the cart from the details page

| Field | Value |
| --- | --- |
| Feature | Product details |
| Checklist ref | 2.3.2 |
| Priority | High |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | Product is in stock |
| Test data | None |

**Steps**

1. Open the details page of an in-stock product
2. Click "Add to cart"
3. Open the shopping cart and check the result
4. Click "Add to cart" on the same product again
5. Open the shopping cart and check the result

**Expected result:** Product is added to the cart; "The product has been added to your shopping cart" message is displayed; adding the same product again increases its quantity

**Actual result:** As expected

**Status:** Pass

## PROD-DET-003: Add a product to the cart with invalid quantities

| Field | Value |
| --- | --- |
| Feature | Product details |
| Checklist ref | 2.3.3 |
| Priority | Medium |
| Test type | Validation |
| Positive / negative | Negative |
| Preconditions | Product is in stock |
| Test data | Quantities (one per run): -1; 0; 10001; 9999999; abc |

**Steps**

1. Open the details page of an in-stock product
2. Enter a quantity
3. Click "Add to cart"
4. Repeat for each quantity

**Expected result:** Product is not added to the cart; "Quantity should be positive" message is displayed for -1 and 0; "The maximum quantity allowed for purchase is 10000." message is displayed for 10001 and 9999999

**Actual result:** As expected

**Status:** Pass

## PROD-DET-004: Change product options and check the cart

| Field | Value |
| --- | --- |
| Feature | Product details |
| Checklist ref | 2.3.4 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | Product with options is in the cart |
| Test data | None |

**Steps**

1. Change the product options on the details page
2. Open the shopping cart and check the result

**Expected result:** Product information is updated; the selected options match the cart contents

**Actual result:** As expected

**Status:** Pass

## PROD-DET-005: Add a product to the wishlist

| Field | Value |
| --- | --- |
| Feature | Product details |
| Checklist ref | 2.3.5 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | None |
| Test data | None |

**Steps**

1. Open the details page of a product with an "Add to wishlist" button
2. Click "Add to wishlist"
3. Open the wishlist and check the result

**Expected result:** Product is added to the wishlist; "The product has been added to your wishlist" message is displayed; the wishlist counter in the header is updated; a wishlist sharing URL is generated

**Actual result:** As expected

**Status:** Pass

## PROD-DET-006: Write a product review

| Field | Value |
| --- | --- |
| Feature | Product details |
| Checklist ref | 2.3.8 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | None |
| Test data | None |

**Steps**

1. Open the details page of a product
2. Click "Add your review"
3. Enter review title and review text and select a rating
4. Click "Submit review"

**Expected result:** Review is submitted; "Product review is successfully added." message is displayed

**Actual result:** As expected

**Status:** Pass

## PROD-WISH-001: Add a product from the wishlist to the cart

| Field | Value |
| --- | --- |
| Feature | Wishlist and compare list |
| Checklist ref | 2.4.1 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | Wishlist contains at least one product |
| Test data | None |

**Steps**

1. Open the wishlist
2. Select a product to move to the cart
3. Click "Add to cart"
4. Check the result

**Expected result:** Product is moved from the wishlist to the cart; user is navigated to the shopping cart

**Actual result:** As expected

**Status:** Pass

## PROD-WISH-002: Update product quantity in the wishlist

| Field | Value |
| --- | --- |
| Feature | Wishlist and compare list |
| Checklist ref | 2.4.1 |
| Priority | Medium |
| Test type | Validation |
| Positive / negative | Negative |
| Preconditions | Wishlist contains at least one product |
| Test data | Quantities (one per run): -1; 0; 1; 10000; 10001; abc |

**Steps**

1. Open the wishlist
2. Enter a quantity for a product
3. Click "Update wishlist"
4. Repeat for each quantity

**Expected result:** Quantities from 1 to 10000 are accepted; quantities below 1 remove the product from the wishlist; non-numeric characters are rejected

**Actual result:** As expected

**Status:** Pass

## PROD-WISH-003: Remove a product from the wishlist

| Field | Value |
| --- | --- |
| Feature | Wishlist and compare list |
| Checklist ref | 2.4.1 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | Wishlist contains at least one product |
| Test data | None |

**Steps**

1. Open the wishlist
2. Select a product to remove
3. Click "Update wishlist"

**Expected result:** Product is removed from the wishlist

**Actual result:** As expected

**Status:** Pass
