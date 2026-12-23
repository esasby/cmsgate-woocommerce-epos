# Модуль оплаты EPOS (ЕРИП) для WooCommerce

Модуль обеспечивает взаимодействие интернет-магазина на базе WordPress + WooCommerce с платёжным
сервисом [EPOS](https://e-pos.by): выставление счетов в ЕРИП, оплата картой (WebPay), QR-код, автоматическое обновление
статусов заказов после оплаты.

## Скачать

- [epos-gateway-for-woocommerce.zip](https://bitbucket.org/esasby/cmsgate-woocommerce-epos/src/master/epos-gateway-for-woocommerce.zip)

## Требования

- WordPress 6.0 и выше, [WooCommerce](https://woocommerce.com/) 6.6.0 и выше (разработано и протестировано с WordPress
  7.2 и WooCommerce 11, совместимость с предыдущими версиями)
- PHP 5.6 и выше, расширение [cURL](https://www.php.net/manual/ru/book.curl.php) рекомендовано 8.4

## Установка

### Вручную (из zip-архива)

1. Создайте резервную копию Вашего магазина и базы данных.
1. Скачайте архив модуля (см. раздел "Скачать").
1. В админке WordPress: **Плагины > Добавить новый > Загрузить плагин**, выберите архив и нажмите "Установить".
1. Активируйте плагин в меню **Плагины > Установленные**.
1. Перейдите к настройке: **WooCommerce > Настройки > Платежи**, включите способ оплаты.

### Автоматически (через каталог плагинов WordPress.org)

1. В админке WordPress: **Плагины > Добавить новый**.
1. Введите в поиске "EPOS".
1. Установите плагин.
1. Активируйте плагин в меню **Плагины > Установленные**.
1. Перейдите к настройке: **WooCommerce > Настройки > Платежи**, включите способ оплаты.

---

## Настройка

Перейдите к настройке модуля: **WooCommerce > Настройки > Платежи**.

### Шаг 1. Подключите магазин

**Параметры подключения:**

* **EPOS процессинг**: выбор организации, выполняющей интеграцию с EPOS. Рекомендуется "Электронные системы и сервисы".
* **Идентификатор клиента**: Ваш персональный логин для работы с сервисом EPOS.
* **Секрет**: Ваш секретный ключ для работы с сервисом EPOS.
* **Код ПУ**: код поставщика услуги в системе EPOS.
* **Код услуги EPOS**: код услуги у поставщика услуг в системе EPOS (один ПУ может предоставлять несколько разных
  услуг).
* **Код торговой точки**: код торговой точки ПУ (у одного ПУ может быть несколько торговых точек).

### Шаг 2. Остальные параметры

**Основное:**

* **Срок действия счета**: как долго счёт будет доступен в ЕРИП для оплаты.
* **Sandbox**: тестовый режим работы, счета выставляются в тестовую систему EPOS.
* **Debug mode**: запись и отображение дополнительных сообщений при работе модуля.

**Экран успешного заказа:**

* **Секция "Инструкция"**: если включена, на итоговом экране клиенту доступна пошаговая инструкция по оплате счёта в
  ЕРИП.
* **Секция QR-code**: если включена, на итоговом экране клиенту доступна оплата счёта по QR-коду.
* **Секция Webpay**: если включена, на итоговом экране клиенту отображается кнопка для оплаты счёта картой (переход на
  PayRaschet.by).
* **Текст успешного выставления счета**: текст, отображаемый клиенту после успешного выставления счёта. Может содержать
  HTML, допустимы переменные `@order_id`, `@order_number`, `@order_total`, `@order_currency`, `@order_fullname`,
  `@order_phone`, `@order_address`.

**Статусы заказов** (выбор из существующих статусов WooCommerce, в скобках рекомендуемое значение):

* **Статус при выставлении счета**: какой статус установить заказу после выставления счёта в ЕРИП. Рекомендуется "На
  удержании" (`wc-on-hold`), заказ ожидает оплаты.
* **Статус при успешной оплате счета**: рекомендуется "Обработка" (`wc-processing`), оплата получена, заказ готов к
  выполнению.
* **Статус при отмене оплаты счета**: рекомендуется "Отменён" (`wc-cancelled`).
* **Статус при ошибке оплаты счета**: рекомендуется "Неудавшийся" (`wc-failed`).

**Способы оплаты для клиента:**

* **Название способа оплаты**: название, отображаемое клиенту при оформлении заказа на этапе выбора способа оплаты.
* **Описание способа оплаты**: описание, отображаемое клиенту при оформлении заказа на этапе выбора способа оплаты.

Сохраните изменения.

### Обязательно: адрес обработчика уведомлений

Для автоматического обновления статуса заказа (после оплаты клиентом выставленного в ЕРИП счёта) необходимо сообщить в
службу технической поддержки сервиса EPOS адрес обработчика, указав Ваш домен (если WordPress установлен в подкаталоге,
укажите путь к нему):

```
https://ваш-домен/?wc-api=gateway_epos (POST запросы)
```

### Тестовый режим (Sandbox)

1. Включите в настройках модуля режим Sandbox.
1. Счета будут выставляться в тестовую систему EPOS.

---

## Логи

Логи модуля доступны по пути:

`<wordpress home>/wp-content/plugins/woo-epos-gateway/vendor/esas/cmsgate-core/logs/cmsgate.log`

## История версий

- **1.1.1**
  * Bug fix: enable/disable checkbox in module settings
- **1.10.0**
  * Bug fix: callbacks
- **1.10.1**
  * Wordpress Plugin Directory initial release
- **1.10.2**
  * Epos URL (ESAS/UPS) fix
- **1.10.3**
  * Bug fix: callback not working
- **1.11.0**
  * New feature: RRB Bank EPOS processing
- **1.12.0**
  * Bug fix: iii auth problems
- **1.13.0**
  * Bug fix: total amount calculation for more then 1 quantity
- **1.13.1**
  * Critical fix: missed files
- **1.13.2**
  * Bug fix: fullName and fullAddress correction
- **1.13.3**
  * Bug fix: fullName split
- **1.13.4**
  * Wordpress 5.8 compatibility
- **1.14.0**
  * QR-code with white background. Latest core update
- **2.0.0**
  * Update to latest core version
  * Wordpress 6.2 compatibility
  * HRO support
- **2.0.2**
  * Package import fix
- **2.0.3**
  * warnings fix
- **2.0.4**
  * warnings fix
- **2.0.5**
  * Wordpress 6.5.2 compatibility
  * Woocommerce 8.8.2 compatibility
- **2.1.1**
  * WebPay to PayRaschetBy conversion
  * Use Blocks
  * Woocommerce 10 compatibility
- **2.1.2**
  * Bug fix: callback status was applied to the latest order instead of the paid one; order is now searched by invoice
    extId, then by order number
  * HPOS-safe order lookup (wc_get_orders), no silent fallback to the customer's last order; manually created EPOS
    invoices change no order status (error logged)
- **2.1.3**
  * Wordpress 7.2 compatibility
  * Woocommerce 11.2 compatibility
  * PHP 8.4 compatibility