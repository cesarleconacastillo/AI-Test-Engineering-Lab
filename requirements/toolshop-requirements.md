# ToolShop E-Commerce Application

## Product Requirements Document (PRD)

**Application:** Practice Software Testing (ToolShop) https://practicesoftwaretesting.com/
**Version:** 1.0
**Author:** Cesar Lecona
**Date:** June 2026

---

# 1. Overview

ToolShop is an e-commerce web application that allows customers to browse tools, search products, manage a shopping cart, and complete purchases online.

This document defines the functional requirements that will be used to create manual and automated test cases.

---

# 2. User Roles

## Customer

A registered or guest user who can:

* Browse products
* Search products
* View product details
* Manage a shopping cart
* Complete purchases
* Manage account information

---

# 3. Functional Requirements

---

## RQ-001 User Authentication

### User Story

As a customer,

I want to log in to the application,

So that I can access my account and manage my orders.

### Acceptance Criteria

#### AC-001

Given a valid username and password

When the customer submits the login form

Then the customer shall be successfully authenticated.

#### AC-002

Given an invalid username or password

When the customer submits the login form

Then an authentication error message shall be displayed.

#### AC-003

Given an authenticated customer

When the customer selects Logout

Then the session shall be terminated.

#### AC-004

Given an authenticated customer

When the customer navigates between pages

Then the session shall remain active.

#### AC-005

Given an unauthenticated customer

When the customer attempts to access a protected page

Then the customer shall be redirected to the login page.

---

## RQ-002 Product Search

### User Story

As a customer,

I want to search for products,

So that I can quickly find tools of interest.

### Acceptance Criteria

#### AC-001

Given a valid product name

When a customer performs a search

Then matching products shall be displayed.

#### AC-002

Given a partial product name

When a customer performs a search

Then relevant matching products shall be displayed.

#### AC-003

Given a non-existing product name

When a customer performs a search

Then no results shall be displayed.

#### AC-004

Given an empty search term

When a customer initiates a search

Then the application shall display all products.

#### AC-005

Search results shall update correctly after multiple consecutive searches.

---

## RQ-003 Product Details

### User Story

As a customer,

I want to view product details,

So that I can evaluate a product before purchasing.

### Acceptance Criteria

#### AC-001

The product name shall be displayed.

#### AC-002

The product price shall be displayed.

#### AC-003

The product description shall be displayed.

#### AC-004

The product image shall be displayed.

#### AC-005

Product information shall correspond to the selected product.

---

## RQ-004 Shopping Cart Management

### User Story

As a customer,

I want to manage products in my shopping cart,

So that I can purchase multiple items.

### Acceptance Criteria

#### AC-001

Customers shall be able to add products to the cart.

#### AC-002

Customers shall be able to remove products from the cart.

#### AC-003

Customers shall be able to update product quantities.

#### AC-004

The cart subtotal shall update automatically after modifications.

#### AC-005

The cart shall persist during the user session.

#### AC-006

The cart icon shall display the correct item count.

---

## RQ-005 Checkout Process

### User Story

As a customer,

I want to complete a checkout process,

So that I can place an order successfully.

### Acceptance Criteria

#### AC-001

Customers shall be able to enter shipping information.

#### AC-002

Customers shall be able to enter billing information.

#### AC-003

Customers shall be able to select a payment method.

#### AC-004

Customers shall be able to review the order before submission.

#### AC-005

A confirmation message shall be displayed after successful checkout.

#### AC-006

An order number shall be generated after successful checkout.

---

## RQ-006 Product Filtering

### User Story

As a customer,

I want to filter products,

So that I can narrow down search results.

### Acceptance Criteria

#### AC-001

Products shall be filterable by category.

#### AC-002

Products shall be filterable by brand.

#### AC-003

Products shall be filterable by price range.

#### AC-004

Multiple filters may be applied simultaneously.

#### AC-005

Filter results shall update correctly.

---

## RQ-007 Product Sorting

### User Story

As a customer,

I want to sort products,

So that I can view products in my preferred order.

### Acceptance Criteria

#### AC-001

Products shall be sortable by name.

#### AC-002

Products shall be sortable by price ascending.

#### AC-003

Products shall be sortable by price descending.

#### AC-004

Sorting shall persist until changed by the customer.

---

## RQ-008 Contact Form

### User Story

As a customer,

I want to submit questions using the contact form,

So that I can request support.

### Acceptance Criteria

#### AC-001

Customers shall be able to enter required contact information.

#### AC-002

Customers shall be able to enter a message.

#### AC-003

Validation messages shall appear for missing required fields.

#### AC-004

A success confirmation shall be displayed after submission.

---

# 4. Business Requirements

---

## SR-001 Customer Authentication Service

### User Story

As a client application,

I want to authenticate customers through an API,

So that authorized users can securely access protected resources.

### Acceptance Criteria

#### AC-001

Given valid customer credentials

When an authentication request is submitted

Then the API shall return a successful response.

#### AC-002

Given valid customer credentials

When authentication succeeds

Then an access token shall be returned.

#### AC-003

Given invalid customer credentials

When an authentication request is submitted

Then the API shall return an authentication error.

#### AC-004

Given a missing username or password

When an authentication request is submitted

Then the API shall return a validation error.

#### AC-005

Given an authenticated customer

When protected resources are requested using a valid token

Then access shall be granted.

#### AC-006

Given an invalid or expired token

When protected resources are requested

Then access shall be denied.

### Related UI Components

* LoginPage

### Automation Scope

API Tests:

* Successful authentication
* Invalid password
* Invalid username
* Missing required fields
* Token validation
* Authorization validation

---

## SR-002 Product Catalog Service

### User Story

As a client application,

I want to retrieve product information through an API,

So that product data can be displayed to customers.

### Acceptance Criteria

#### AC-001

The API shall provide a list of available products.

#### AC-002

The API shall support retrieval of a product by identifier.

#### AC-003

The API shall support product search criteria.

#### AC-004

The API shall support product filtering criteria.

#### AC-005

The API shall return product details including:

* Product identifier
* Product name
* Product description
* Product price
* Product image information

#### AC-006

Given an invalid product identifier

When product details are requested

Then the API shall return an appropriate error response.

### Related UI Components

* ProductPage
* Search Results
* Product Listing

### Automation Scope

API Tests:

* Retrieve product list
* Retrieve product details
* Search products
* Filter products
* Invalid product identifier
* Response schema validation

---

## SR-003 Shopping Cart Service

### User Story

As a client application,

I want to manage a shopping cart through an API,

So that customers can create and modify orders.

### Acceptance Criteria

#### AC-001

Products shall be added to a shopping cart using an API request.

#### AC-002

Products shall be removed from a shopping cart using an API request.

#### AC-003

Product quantities shall be updated using an API request.

#### AC-004

The API shall return the current cart contents.

#### AC-005

The API shall return updated cart totals after modifications.

#### AC-006

Given an invalid product identifier

When a product is added to the cart

Then an error response shall be returned.

#### AC-007

Given an invalid quantity

When a cart update is submitted

Then a validation error shall be returned.

### Related UI Components

* CartPage
* Checkout

### Automation Scope

API Tests:

* Add product to cart
* Remove product from cart
* Update quantity
* Retrieve cart
* Validate totals
* Invalid product
* Invalid quantity
* Empty cart validation


---

# 4. Non-Functional Requirements

## Performance

* Search results shall be returned within 3 seconds.
* Product pages shall load within 3 seconds.

## Usability

* Forms shall display clear validation messages.
* Navigation shall be intuitive and consistent.

## Compatibility

* Application shall support Chrome.
* Application shall support Edge.
* Application shall support Firefox.

## Accessibility

* Interactive elements shall be keyboard accessible.
* Form controls shall include accessible labels.

---

# 5. Testing Scope

The following areas are in scope for automation:

* Authentication
* Search
* Product Details
* Product Filtering
* Product Sorting
* Shopping Cart
* Checkout
* Contact Form
* API Testing

The following areas are in scope for manual exploratory testing:

* Usability
* Accessibility
* Responsive Design
* Error Handling
* Edge Cases
