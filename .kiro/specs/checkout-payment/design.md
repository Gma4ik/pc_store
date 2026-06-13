# Design Document — Checkout Payment & Stock Control

## Overview

Три незалежних покращення інтегруються в існуючий Vue 3 + Pinia + PHP стек:

1. **Контроль складу** — `stock_quantity` з БД вже повертається API. Потрібно прокинути його через store і компоненти.
2. **Вибір способу оплати** — новий крок у checkout-wizard (або панель на кроці 3).
3. **Валідація картки на фронтенді** — чиста JS-логіка, жодні дані картки не йдуть на сервер.

---

## Architecture

```
ProductCard / ProductDetailsPage
        │  stock_quantity (з API)
        ▼
  CartStore.addToCart(product, qty)
        │  перевірка ліміту
        ▼
  CartItem  ──── max=stock_quantity
        │
        ▼
  CheckoutPage  (step 3 розширено)
        │
        ├── PaymentMethodSelector  (картка / при отриманні)
        │        │
        │        └── CardForm (якщо картка)
        │               │ validateLuhn()
        │               │ validateExpiry()
        │               │ validateCVV()
        │
        └── placeOrder({ payment_method: 'card'|'cash_on_delivery' })
                        (без даних картки!)
```

**Ключові принципи:**
- Дані картки існують тільки у локальному `ref()`, нікуди не відправляються
- `stock_quantity` зберігається разом з товаром у cart store (вже є через `...product`)
- Вся валідація картки — синхронна, без зовнішніх бібліотек

---

## Components and Interfaces

### 1. Зміни в `src/store/index.js` — `useCartStore`

```js
// Оновлений addToCart з перевіркою складу
addToCart(product, quantity = 1) {
  const stockQty = product.stock_quantity ?? Infinity
  const existing = this.items.find(i => i.id === product.id)
  const currentQty = existing ? existing.quantity : 0
  const available = stockQty - currentQty

  if (available <= 0) {
    return { error: `В наявності є ${stockQty} шт. товару` }
  }
  const toAdd = Math.min(quantity, available)
  // ... додаємо toAdd
  return { added: toAdd, capped: toAdd < quantity }
}

// Оновлений updateQuantity з перевіркою складу
updateQuantity(productId, quantity) {
  const item = this.items.find(i => i.id === productId)
  if (!item) return
  const max = item.stock_quantity ?? Infinity
  item.quantity = Math.min(quantity, max)
  if (quantity <= 0) this.removeFromCart(productId)
  this.saveCart()
}
```

### 2. `src/components/CartItem.vue` — обмеження max

- `increaseQuantity` перевіряє `item.stock_quantity`
- `updateQuantity` клемпить значення до `item.stock_quantity`
- Показує попередження якщо кількість обмежена складом

### 3. `src/pages/ProductDetailsPage.vue` — ліміт селектора

- `max` у quantity selector = `product.stock_quantity` (замість хардкодованого 10)
- `increaseQuantity` перевіряє `product.stock_quantity`
- `addToCart` обробляє `{ error }` з store та показує toast-повідомлення

### 4. `src/components/ProductCard.vue` — stock check при додаванні

- `addToCart` обробляє `{ error }` та показує короткий toast або `alert`

### 5. `src/pages/CheckoutPage.vue` — крок 3 розширено

Крок 3 "Підтвердження" отримує новий блок **вибору оплати**:

```
┌─────────────────────────────────────┐
│  Спосіб оплати                       │
│  ○ 💳 Оплата карткою                 │
│  ○ 🚚 Оплата при отриманні           │
└─────────────────────────────────────┘
```

Якщо вибрана "картка" — розкривається форма картки.

### 6. Новий inline-компонент `CardForm` (всередині CheckoutPage)

Поля форми:
| Поле | Тип | Формат | Валідація |
|------|-----|--------|-----------|
| Номер картки | text | `XXXX XXXX XXXX XXXX` (з пробілами) | 16 цифр + Luhn |
| Ім'я власника | text | `IVAN IVANENKO` | не порожнє |
| Термін дії | text | `MM/YY` | не минулий, місяць 01-12 |
| CVV | password | `XXX` | рівно 3 цифри |

---

## Data Models

### Оновлений payload замовлення

```json
{
  "items": [...],
  "total": 1234.56,
  "customer_info": { "name": "...", "phone": "...", ... },
  "payment_method": "card",
  "payment_status": "paid"
}
```

- `payment_method` — `"card"` або `"cash_on_delivery"`
- `payment_status` — `"paid"` (якщо картка) або `"pending"` (якщо при отриманні)
- Жодних полів картки в payload.

### Міграція БД

Таблиця `orders` потребує двох нових стовпців:

```sql
ALTER TABLE orders
  ADD COLUMN payment_method ENUM('card','cash_on_delivery') NOT NULL DEFAULT 'cash_on_delivery' AFTER status,
  ADD COLUMN payment_status ENUM('paid','pending') NOT NULL DEFAULT 'pending' AFTER payment_method;
```

Або в `setup.sql` для нових інсталяцій додати ці поля одразу в `CREATE TABLE`.

### Оновлений `formatAdminOrder` / `formatOrder` (PHP)

Обидва хелпери повертають нові поля:
```php
$order['payment_method'] = $order['payment_method'] ?? 'cash_on_delivery';
$order['payment_status'] = $order['payment_status'] ?? 'pending';
```

### Оновлений `createOrder` (PHP)

```php
$paymentMethod = $body['payment_method'] ?? 'cash_on_delivery';
$paymentStatus = $body['payment_status'] ?? 'pending';
// INSERT INTO orders (..., payment_method, payment_status) VALUES (..., ?, ?)
```

### API — оновлення статусу оплати адміном

```
PATCH /api/admin/orders/{id}
Body: { "payment_status": "paid" }
```

Адмін може вручну відмітити замовлення "Оплачено" (наприклад при отриманні готівки).

### Cart item (вже існує, `stock_quantity` вже є через `...product`)

```js
{
  id, name, price, image, category,
  stock_quantity: 10,  // приходить з API
  quantity: 2
}
```

---

## Error Handling

### Контроль складу

| Ситуація | Поведінка |
|----------|-----------|
| `stock_quantity = 0` або `in_stock = false` | Кнопка задизейблена, текст "Немає в наявності" |
| Запит > залишок при додаванні | Toast/alert: "В наявності є N шт. товару" |
| Ручне введення кількості > залишок | Автоклемп до max + попередження |

### Валідація картки

| Перевірка | Повідомлення про помилку |
|-----------|--------------------------|
| Не 16 цифр | "Номер картки повинен містити 16 цифр" |
| Не пройшов Luhn | "Невірний номер картки" |
| Термін минув | "Термін дії картки минув" |
| Місяць поза 01-12 | "Невірний місяць" |
| CVV не 3 цифри | "CVV повинен містити 3 цифри" |
| Порожнє ім'я | "Введіть ім'я власника картки" |

---

## Luhn Algorithm (фронтенд)

```js
function luhnCheck(cardNumber) {
  const digits = cardNumber.replace(/\D/g, '')
  if (digits.length !== 16) return false
  let sum = 0
  for (let i = 0; i < digits.length; i++) {
    let d = parseInt(digits[i])
    if ((digits.length - 1 - i) % 2 === 1) {
      d *= 2
      if (d > 9) d -= 9
    }
    sum += d
  }
  return sum % 10 === 0
}
```

## Expiry Validation

```js
function validateExpiry(mmyy) {
  const [mm, yy] = mmyy.split('/')
  const month = parseInt(mm), year = 2000 + parseInt(yy)
  const now = new Date()
  const currentYear = now.getFullYear()
  const currentMonth = now.getMonth() + 1 // 1-12

  if (month < 1 || month > 12) return 'Невірний місяць'
  if (year < currentYear || (year === currentYear && month < currentMonth))
    return 'Термін дії картки минув'
  return null
}
```

---

## Testing Strategy

- **Unit-тести валідаційних функцій** (Luhn, expiry, CVV) — чисті функції, легко тестувати
- **Ручне тестування сценаріїв складу:**
  - Додавання товару з `stock_quantity = 0`
  - Спроба додати більше ніж є на складі
  - Зміна кількості в кошику понад ліміт
- **Ручне тестування картки:**
  - Валідний номер (4111 1111 1111 1111 — тестова картка Visa)
  - Невалідний Luhn
  - Прострочена картка
  - Майбутня дата
  - Некоректний CVV
- **Перевірка payload** — переконатись що в network запиті немає жодних даних картки
