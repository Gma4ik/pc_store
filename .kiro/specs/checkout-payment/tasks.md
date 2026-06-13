# Implementation Plan

- [x] 1. Додати stock-контроль до CartStore
  - Оновити `addToCart` — перевіряти `product.stock_quantity` перед додаванням, повертати `{ error }` якщо перевищено ліміт
  - Оновити `updateQuantity` — клемпити до `item.stock_quantity` при ручному введенні
  - _Requirements: 1.2, 1.3, 1.4_

- [x] 2. Оновити ProductDetailsPage для підтримки stock_quantity
  - [x] 2.1 Прив'язати `max` селектора кількості до `product.stock_quantity` замість хардкоду 10
    - Замінити `:disabled="quantity >= 10"` та `max="10"` на динамічні значення з `product.stock_quantity`
    - _Requirements: 1.1, 1.6_
  - [x] 2.2 Обробити `{ error }` що повертає `addToCart`, показати toast-повідомлення
    - Додати `stockError` ref і показувати його у шаблоні
    - _Requirements: 1.2_

- [x] 3. Оновити CartItem для обмеження кількості складом
  - `increaseQuantity` перевіряє `item.stock_quantity` перед інкрементом
  - `updateQuantity` клемпить введене значення, `:max` на input = `item.stock_quantity`
  - Показати inline-попередження якщо досягнуто ліміт
  - _Requirements: 1.3, 1.4_

- [x] 4. Оновити ProductCard для обробки помилки додавання
  - `addToCart` обробляє `{ error }` зі store та показує alert з текстом помилки
  - _Requirements: 1.2_

- [x] 5. Реалізувати валідаційні функції картки (чистий JS)
  - Написати `luhnCheck(cardNumber)` — перевірка алгоритмом Луна
  - Написати `validateExpiry(mmyy)` — порівняння з поточною датою, перевірка місяця 01-12
  - Написати `validateCVV(cvv)` — рівно 3 цифри
  - Написати `formatCardNumber(value)` — автоформатування з пробілами кожні 4 цифри
  - Всі функції вбудовані у CheckoutPage (не окремий файл, якщо не потрібно)
  - _Requirements: 3.2, 3.3, 3.4, 3.5, 3.7, 3.8_

- [x] 6. Розширити CheckoutPage — додати вибір способу оплати і форму картки
  - [x] 6.1 Додати payment method selector на кроці 3
    - Два radio-варіанти: "Оплата карткою" (card) та "Оплата при отриманні" (cash_on_delivery)
    - Показати у блоці підтвердження обраний спосіб оплати
    - _Requirements: 2.1, 2.2, 2.5_
  - [x] 6.2 Додати форму картки що розкривається при виборі "card"
    - Поля: номер (з автоформатуванням), ім'я, термін дії MM/YY, CVV
    - Інлайн-валідація при blur і при сабміті
    - Заборонити submit якщо є помилки картки
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7_
  - [x] 6.3 Включити `payment_method` у payload замовлення, без даних картки
    - Переконатись що `cardData` не потрапляє до `order` об'єкту
    - _Requirements: 2.4, 3.8, 3.9_

- [x] 7. Міграція БД — додати поля payment_method і payment_status до таблиці orders
  - Додати `ALTER TABLE` міграцію в `backend/migrations/add_payment_fields.sql`
  - Оновити `CREATE TABLE orders` в `backend/setup.sql` щоб нові поля були в ньому одразу
  - _Requirements: 4.1, 4.8_

- [x] 8. Оновити backend/api/orders.php — зберігати та повертати дані оплати
  - `createOrder` приймає `payment_method` і `payment_status` з body і зберігає в БД
  - `formatOrder` повертає `payment_method` і `payment_status` в усіх відповідях
  - Оновити також `payment_status` у payload checkout: `'paid'` якщо картка, `'pending'` якщо при отриманні
  - _Requirements: 2.4, 2.5, 2.6, 4.2_

- [x] 9. Оновити backend/api/admin/orders.php — підтримка payment_status патчу
  - `updateOrderStatus` приймає також `payment_status` у body і оновлює відповідне поле
  - `formatAdminOrder` повертає `payment_method` і `payment_status`
  - _Requirements: 4.7_

- [x] 10. Оновити AdminOrders.vue — відображення способу та статусу оплати
  - [x] 10.1 Додати колонку "Оплата" до таблиці замовлень
    - Відображати іконку + мітку: 💳 Картка / 🚚 При отриманні
    - _Requirements: 4.3_
  - [x] 10.2 Додати бейдж статусу оплати поряд із колонкою
    - "Оплачено" (зелений) або "Очікує оплати" (жовтий)
    - _Requirements: 4.5, 4.6_
  - [x] 10.3 Оновити модальне вікно деталей замовлення
    - Замінити хардкоджений "Оплачено" на динамічні `payment_method` + `payment_status`
    - Додати select для зміни `payment_status` адміном напряму з модального вікна
    - _Requirements: 4.4, 4.7_

- [x] 11. Оновити CheckoutPage — відправляти payment_status у payload
  - `payment_status = 'paid'` якщо `paymentMethod === 'card'`, інакше `'pending'`
  - _Requirements: 2.5, 2.6_
