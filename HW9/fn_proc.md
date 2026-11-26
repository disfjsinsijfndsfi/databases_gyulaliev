# HW9 — Процедуры и функции PostgreSQL

В работе используются таблицы `accounts` и `transactions_log` из HW8. Запросы выполнены в PostgreSQL через DBeaver.

## 1. Процедуры

Процедуру вызываем через `CALL`. После каждого `CALL` проверяем результат через `SELECT`. Пополнение и списание проверяем в одной транзакции, затем выполняем `ROLLBACK`. Смену имени проверяем отдельно.

Сначала создаём процедуры пополнения и списания.

```sql
CREATE OR REPLACE PROCEDURE hw9_withdraw(p_id integer, p_amount numeric)
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE accounts
    SET balance = balance - p_amount
    WHERE id = p_id AND p_amount > 0 AND balance >= p_amount;
END;
$$;
```

### 1.1. Пополнить счёт

```sql
CREATE OR REPLACE PROCEDURE hw9_deposit(p_id integer, p_amount numeric)
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE accounts
    SET balance = balance + p_amount
    WHERE id = p_id AND p_amount > 0;
END;
$$;

BEGIN;
CALL hw9_deposit(1, 500.00);
SELECT * FROM accounts WHERE id = 1;
```

После пополнения на 500 ₽ баланс счёта № 1 составил 3 400 ₽.

![Результат выполнения](screenshots/deposit.png)

### 1.2. Списать деньги со счёта

Сумма должна быть положительной, а на счёте должно хватать денег. Если условие не выполняется, строка остаётся без изменений.

```sql
CALL hw9_withdraw(1, 100.00);
SELECT id, owner_name, balance FROM accounts WHERE id = 1;
ROLLBACK;
```

После списания 100 ₽ баланс уменьшился с 3 400 до 3 300 ₽.

![Результат выполнения](screenshots/withdraw.png)

### 1.3. Изменить имя владельца счёта

```sql
CREATE OR REPLACE PROCEDURE hw9_rename_owner(p_id integer, p_name varchar)
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE accounts
    SET owner_name = p_name
    WHERE id = p_id;
END;
$$;

BEGIN;
CALL hw9_rename_owner(1, 'Иван Петров');
SELECT id, owner_name, balance FROM accounts WHERE id = 1;
ROLLBACK;
```

Новое имя владельца счёта № 1 — Иван Петров. Баланс составил 2 900 ₽.

![Результат выполнения](screenshots/rename_owner.png)

### Просмотр всех процедур

Запрос выводит процедуры из системного каталога текущей базы. Значение `prokind = 'p'` означает процедуру.

```sql
SELECT n.nspname AS schema_name,
       p.proname AS procedure_name,
       pg_get_function_identity_arguments(p.oid) AS arguments
FROM pg_proc AS p
JOIN pg_namespace AS n ON n.oid = p.pronamespace
WHERE p.prokind = 'p'
ORDER BY (LEFT(p.proname, 4) = 'hw9_') DESC,
         schema_name, procedure_name, arguments;
```

В схеме `public` отображаются все три процедуры.

![Результат выполнения](screenshots/procedures.png)

## 2. Функции

Функции в этих примерах возвращают значения. Чтобы увидеть результат, вызываем их через `SELECT`.

### 2.1. Получить баланс счёта

Если счёта с таким номером нет, функция возвращает `NULL`.

```sql
CREATE OR REPLACE FUNCTION hw9_get_balance(p_id integer)
RETURNS numeric
LANGUAGE sql
AS $$
    SELECT balance FROM accounts WHERE id = p_id;
$$;

SELECT hw9_get_balance(1) AS balance;
```

Баланс счёта № 1 составил 2 900 ₽.

![Результат выполнения](screenshots/get_balance.png)

### 2.2. Посчитать все счета

```sql
CREATE OR REPLACE FUNCTION hw9_count_accounts()
RETURNS bigint
LANGUAGE sql
AS $$
    SELECT COUNT(*) FROM accounts;
$$;

SELECT hw9_count_accounts() AS account_count;
```

В таблице четыре счёта.

![Результат выполнения](screenshots/count_accounts.png)

### 2.3. Найти общий баланс всех счетов

Если таблица пуста, функция возвращает 0.

```sql
CREATE OR REPLACE FUNCTION hw9_total_balance()
RETURNS numeric
LANGUAGE sql
AS $$
    SELECT COALESCE(SUM(balance), 0) FROM accounts;
$$;

SELECT hw9_total_balance() AS total_balance;
```

Сумма балансов четырёх счетов составила 8 600 ₽.

![Результат выполнения](screenshots/total_balance.png)

### 2.4. Функция с переменной для среднего баланса

В `DECLARE` объявляем переменную. Запрос `SELECT ... INTO` записывает в неё результат.

```sql
CREATE OR REPLACE FUNCTION hw9_average_balance()
RETURNS numeric
LANGUAGE plpgsql
AS $$
DECLARE
    v_average numeric;
BEGIN
    SELECT ROUND(AVG(balance), 2) INTO v_average
    FROM accounts;

    RETURN v_average;
END;
$$;

SELECT hw9_average_balance() AS average_balance;
```

Средний баланс составил 2 150 ₽ (8 600 ÷ 4).

![Результат выполнения](screenshots/average_balance.png)

### 2.5. Функция с переменной для количества операций по счёту

```sql
CREATE OR REPLACE FUNCTION hw9_count_operations(p_id integer)
RETURNS bigint
LANGUAGE plpgsql
AS $$
DECLARE
    v_count bigint;
BEGIN
    SELECT COUNT(*) INTO v_count
    FROM transactions_log
    WHERE account_id = p_id;

    RETURN v_count;
END;
$$;

SELECT hw9_count_operations(1) AS operation_count;
```

В журнале была одна операция по счёту № 1.

![Результат выполнения](screenshots/count_operations.png)

### 2.6. Функция с переменными для расчёта баланса после начисления процентов

Функция рассчитывает баланс с учётом процентов.

```sql
CREATE OR REPLACE FUNCTION hw9_balance_with_interest(p_id integer, p_percent numeric)
RETURNS numeric
LANGUAGE plpgsql
AS $$
DECLARE
    v_balance numeric;
    v_interest numeric;
BEGIN
    SELECT balance INTO v_balance
    FROM accounts
    WHERE id = p_id;

    v_interest := v_balance * p_percent / 100;
    RETURN ROUND(v_balance + v_interest, 2);
END;
$$;

SELECT hw9_balance_with_interest(1, 5) AS balance_with_interest;
```

При балансе 2 900 ₽ и ставке 5% функция вернула 3 045 ₽.

![Результат выполнения](screenshots/balance_with_interest.png)

### Просмотр всех функций

Значение `prokind = 'f'` означает обычную функцию. Первый запрос показывает все обычные функции, включая встроенные, и выводит функции HW9 в начало списка. Второй оставляет только функции HW9, как на скриншоте.

```sql
SELECT n.nspname AS schema_name,
       p.proname AS function_name,
       pg_get_function_identity_arguments(p.oid) AS arguments
FROM pg_proc AS p
JOIN pg_namespace AS n ON n.oid = p.pronamespace
WHERE p.prokind = 'f'
ORDER BY (LEFT(p.proname, 4) = 'hw9_') DESC,
         schema_name, function_name, arguments;
```

```sql
SELECT n.nspname AS schema_name,
       p.proname AS function_name,
       pg_get_function_identity_arguments(p.oid) AS arguments
FROM pg_proc AS p
JOIN pg_namespace AS n ON n.oid = p.pronamespace
WHERE p.prokind = 'f'
  AND LEFT(p.proname, 4) = 'hw9_'
ORDER BY function_name;
```

На скриншоте видны все шесть функций HW9.

![Результат выполнения](screenshots/functions.png)

## 3. Блок DO

Одноразовый блок считает количество счетов и выводит результат в сообщения клиента PostgreSQL. В разделах 4–8 каждый блок `DO` запускается отдельно.

```sql
DO $$
DECLARE
    v_count bigint;
BEGIN
    SELECT COUNT(*) INTO v_count FROM accounts;
    RAISE NOTICE 'Количество счетов: %', v_count;
END;
$$;
```

В выводе появилось сообщение «Количество счетов: 4».

![Результат выполнения](screenshots/do.png)

## 4. IF

Проверяем, хватит ли 1200 рублей на покупку за 1500 рублей. Сработает ветка `ELSE`.

```sql
DO $$
DECLARE
    v_balance numeric := 1200;
    v_price numeric := 1500;
BEGIN
    IF v_balance >= v_price THEN
        RAISE NOTICE 'Денег достаточно';
    ELSE
        RAISE NOTICE 'Денег недостаточно';
    END IF;
END;
$$;
```

Сработала ветка `ELSE` и появилось сообщение «Денег недостаточно».

![Результат выполнения](screenshots/if.png)

## 5. CASE

Определяем вид операции по знаку суммы. Для значения −300 выведется «Списание».

```sql
DO $$
DECLARE
    v_amount numeric := -300;
BEGIN
    CASE
        WHEN v_amount > 0 THEN
            RAISE NOTICE 'Пополнение';
        WHEN v_amount < 0 THEN
            RAISE NOTICE 'Списание';
        ELSE
            RAISE NOTICE 'Нулевая сумма';
    END CASE;
END;
$$;
```

Для отрицательной суммы появилась строка «Списание».

![Результат выполнения](screenshots/case.png)

## 6. WHILE

Каждый месяц добавляем 200 рублей, пока сумма не достигнет 1000 рублей. Цикл выполнится 5 раз.

```sql
DO $$
DECLARE
    v_balance numeric := 0;
    v_months integer := 0;
BEGIN
    WHILE v_balance < 1000 LOOP
        v_balance := v_balance + 200;
        v_months := v_months + 1;
    END LOOP;

    RAISE NOTICE 'Месяцев: %, накоплено: % руб.', v_months, v_balance;
END;
$$;
```

Цикл выполнился пять раз. Накопленная сумма составила 1 000 ₽.

![Результат выполнения](screenshots/while.png)

## 7. EXCEPTION

Пытаемся разделить 1000 рублей между 0 участниками. Обработчик `WHEN division_by_zero` перехватывает ошибку деления на ноль и выводит сообщение.

```sql
DO $$
DECLARE
    v_participants integer := 0;
    v_share numeric;
BEGIN
    v_share := 1000.0 / v_participants;
    RAISE NOTICE 'На одного участника: % руб.', v_share;
EXCEPTION
    WHEN division_by_zero THEN
        RAISE NOTICE 'Число участников должно быть больше нуля';
END;
$$;
```

Обработчик перехватил деление на ноль и вывел сообщение «Число участников должно быть больше нуля».

![Результат выполнения](screenshots/exception.png)

## 8. RAISE

`RAISE EXCEPTION` создаёт ошибку с заданным текстом. Этот блок запускается отдельно и должен завершиться ошибкой.

```sql
DO $$
DECLARE
    v_amount numeric := -100;
BEGIN
    IF v_amount <= 0 THEN
        RAISE EXCEPTION 'Сумма пополнения должна быть положительной: %', v_amount;
    END IF;
END;
$$;
```

PostgreSQL выдал ожидаемую ошибку `P0001` с сообщением «Сумма пополнения должна быть положительной: -100».

![Результат выполнения](screenshots/raise.png)
