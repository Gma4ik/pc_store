# Requirements Document

## Introduction

Додаток PC Store потребує трьох покращень:
1. Контроль залишків на складі — блокування додавання товару в кошик якщо він відсутній або перевищено ліміт запасу
2. Форма оплати карткою з валідацією на фронтенді (кількість цифр, термін дії, алгоритм Луна)
3. Вибір способу оплати: картка або при отриманні

---

## Requirements

### Requirement 1 — Контроль наявності товару на складі

**User Story:** As a customer, I want the cart to respect stock quantity limits, so that I cannot order more items than are available.

#### Acceptance Criteria

1. WHEN a product has `stock_quantity = 0` or `in_stock = false` THEN the system SHALL disable the "Додати в кошик" button and display "Немає в наявності".
2. WHEN a customer tries to add a product to the cart and the requested quantity exceeds `stock_quantity` THEN the system SHALL NOT add the item and SHALL display an error message "В наявності є {N} шт. товару".
3. WHEN a product is already in the cart and the customer tries to increase its quantity beyond `stock_quantity` THEN the system SHALL cap the quantity at `stock_quantity` and display a warning message.
4. WHEN the cart page displays a quantity selector for an item THEN the maximum selectable value SHALL be limited to that product's `stock_quantity`.
5. WHEN `stock_quantity` is greater than 0 but `in_stock` is false THEN the system SHALL treat the product as out of stock and disable add-to-cart.
6. WHEN the ProductDetailsPage loads a product THEN the quantity selector maximum SHALL be set to `product.stock_quantity` (not a hardcoded 10).

### Requirement 2 — Вибір способу оплати

**User Story:** As a customer, I want to choose between paying by card or on delivery, so that I can select the most convenient payment method.

#### Acceptance Criteria

1. WHEN the customer reaches step 3 (Підтвердження) in the checkout flow THEN the system SHALL display a payment method selection with two options: "Оплата карткою" та "Оплата при отриманні".
2. WHEN "Оплата при отриманні" is selected THEN the system SHALL NOT require card details and SHALL allow the customer to confirm the order directly.
3. WHEN "Оплата карткою" is selected THEN the system SHALL display a card details form.
4. WHEN the customer submits the order THEN the selected `payment_method` ("card" або "cash_on_delivery") AND `payment_status` ("paid" або "pending") SHALL be included in the order payload sent to the backend.
5. WHEN `payment_method` is "card" THEN `payment_status` SHALL be set to "paid".
6. WHEN `payment_method` is "cash_on_delivery" THEN `payment_status` SHALL be set to "pending".
7. WHEN the confirmation summary is displayed THEN the selected payment method SHALL be shown in the order summary block.

### Requirement 4 — Збереження та відображення статусу оплати в БД та адмін-панелі

**User Story:** As an admin, I want to see the payment method and payment status for each order, so that I can track which orders have been paid and which are pending.

#### Acceptance Criteria

1. WHEN the `orders` table is created or migrated THEN it SHALL contain columns `payment_method` (ENUM: 'card', 'cash_on_delivery', default 'cash_on_delivery') and `payment_status` (ENUM: 'paid', 'pending', default 'pending').
2. WHEN an order is created via the API THEN `payment_method` and `payment_status` SHALL be saved to the `orders` table.
3. WHEN the admin views the orders list THEN each row SHALL display the payment method icon/label and payment status badge.
4. WHEN the admin opens order details modal THEN it SHALL show the payment method and payment status (not hardcoded "Оплачено").
5. WHEN admin views an order with `payment_method = 'cash_on_delivery'` and `payment_status = 'pending'` THEN the badge SHALL display "Очікує оплати" in a yellow/warning color.
6. WHEN admin views an order with `payment_status = 'paid'` THEN the badge SHALL display "Оплачено" in a green color.
7. WHEN the admin updates an order's payment status THEN the API SHALL accept a `payment_status` patch and update the DB accordingly.
8. WHEN existing orders have no `payment_method` THEN the column DEFAULT value ('cash_on_delivery') SHALL be applied automatically via ALTER TABLE migration.

### Requirement 3 — Форма оплати карткою з валідацією

**User Story:** As a customer, I want to enter my card details with real-time validation, so that I can catch errors before submitting my order.

#### Acceptance Criteria

1. WHEN the card form is displayed THEN it SHALL contain fields for: номер картки (16 цифр), ім'я власника, місяць та рік (MM/YY) та CVV (3 цифри).
2. WHEN the card number is entered THEN the system SHALL validate that it contains exactly 16 digits and passes the Luhn algorithm check; if invalid — display "Невірний номер картки".
3. WHEN the expiry date is entered THEN the system SHALL compare it against the current real date; if the card is expired — display "Термін дії картки минув".
4. WHEN the month is > 12 or < 01 THEN the system SHALL display "Невірний місяць".
5. WHEN the CVV is entered THEN the system SHALL validate it contains exactly 3 digits.
6. WHEN any card field is invalid THEN the system SHALL prevent order submission and display relevant error messages.
7. WHEN the card number field is typed into THEN the system SHALL auto-format the number with spaces every 4 digits (e.g. "4111 1111 1111 1111") for readability, but submit only digits.
8. All card validation (Luhn, expiry, CVV, field lengths) MUST be performed exclusively on the frontend — no card data is sent to the backend.
9. WHEN the order is submitted with card payment THEN the backend SHALL receive only `payment_method: "card"` without any card details.
