# HW10 — Триггеры и кроны PostgreSQL

Работа использует таблицы `public.accounts` и `public.transactions_log` из предыдущего задания.

## 1. Триггеры

| № | Событие | Уровень | Действие |
|---|---|---|---|
| 1 | BEFORE INSERT | ROW | Убирает пробелы по краям имени через NEW |
| 2 | BEFORE INSERT | ROW | Заполняет пустое описание через NEW |
| 3 | AFTER UPDATE | ROW | Записывает разницу между NEW.balance и OLD.balance |
| 4 | AFTER DELETE | ROW | Выводит номер и сумму удалённой операции через OLD |
| 5 | BEFORE UPDATE | STATEMENT | Сообщает о начале команды |
| 6 | AFTER UPDATE | STATEMENT | Сообщает о завершении команды |

### 1.1. Удаление пробелов из имени

```sql
CREATE OR REPLACE FUNCTION public.hw10_trim_owner()
RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    NEW.owner_name := trim(NEW.owner_name);
    RETURN NEW;
END;
$$;

CREATE OR REPLACE TRIGGER hw10_trim_owner
BEFORE INSERT ON public.accounts
FOR EACH ROW
EXECUTE FUNCTION public.hw10_trim_owner();
```

### 1.2. Заполнение описания операции

```sql
CREATE OR REPLACE FUNCTION public.hw10_fill_description()
RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    IF NEW.description IS NULL OR trim(NEW.description) = '' THEN
        NEW.description := 'Операция по счету';
    END IF;
    RETURN NEW;
END;
$$;

CREATE OR REPLACE TRIGGER hw10_fill_description
BEFORE INSERT ON public.transactions_log
FOR EACH ROW
EXECUTE FUNCTION public.hw10_fill_description();
```

### 1.3. Запись изменения баланса

```sql
CREATE OR REPLACE FUNCTION public.hw10_log_balance_change()
RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    INSERT INTO public.transactions_log (account_id, amount, description)
    VALUES (NEW.id, NEW.balance - OLD.balance, 'Изменение баланса');
    RETURN NULL;
END;
$$;

CREATE OR REPLACE TRIGGER hw10_log_balance_change
AFTER UPDATE OF balance ON public.accounts
FOR EACH ROW
WHEN (OLD.balance IS DISTINCT FROM NEW.balance)
EXECUTE FUNCTION public.hw10_log_balance_change();
```

### 1.4. Сообщение об удалении операции

```sql
CREATE OR REPLACE FUNCTION public.hw10_show_deleted_operation()
RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    RAISE NOTICE 'Удалена операция № %, сумма %', OLD.id, OLD.amount;
    RETURN NULL;
END;
$$;

CREATE OR REPLACE TRIGGER hw10_show_deleted_operation
AFTER DELETE ON public.transactions_log
FOR EACH ROW
EXECUTE FUNCTION public.hw10_show_deleted_operation();
```

### 1.5. Сообщение перед UPDATE

```sql
CREATE OR REPLACE FUNCTION public.hw10_before_accounts_update()
RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    RAISE NOTICE 'Начинается команда UPDATE для таблицы accounts';
    RETURN NULL;
END;
$$;

CREATE OR REPLACE TRIGGER hw10_before_accounts_update
BEFORE UPDATE ON public.accounts
FOR EACH STATEMENT
EXECUTE FUNCTION public.hw10_before_accounts_update();
```

### 1.6. Сообщение после UPDATE

```sql
CREATE OR REPLACE FUNCTION public.hw10_after_accounts_update()
RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    RAISE NOTICE 'Завершилась команда UPDATE для таблицы accounts';
    RETURN NULL;
END;
$$;

CREATE OR REPLACE TRIGGER hw10_after_accounts_update
AFTER UPDATE ON public.accounts
FOR EACH STATEMENT
EXECUTE FUNCTION public.hw10_after_accounts_update();
```

### Проверка триггеров

```sql
BEGIN;

INSERT INTO public.accounts (owner_name, balance)
VALUES ('   Тест HW10 Иван   ', 1000.00),
       ('   Тест HW10 Мария   ', 2000.00)
RETURNING id, owner_name, balance;

CREATE TEMP TABLE hw10_test_operation ON COMMIT DROP AS
WITH new_operation AS (
    INSERT INTO public.transactions_log (account_id, amount, description)
    VALUES (NULL, 50.00, '')
    RETURNING id, description
)
SELECT id, description FROM new_operation;

SELECT * FROM hw10_test_operation;

UPDATE public.accounts
SET balance = balance + 100.00
WHERE owner_name IN ('Тест HW10 Иван', 'Тест HW10 Мария')
RETURNING id, owner_name, balance;

SELECT a.owner_name, t.amount, t.description
FROM public.transactions_log AS t
JOIN public.accounts AS a ON a.id = t.account_id
WHERE a.owner_name IN ('Тест HW10 Иван', 'Тест HW10 Мария')
ORDER BY t.id;

DELETE FROM public.transactions_log
WHERE id = (SELECT id FROM hw10_test_operation);

ROLLBACK;
```

![Подстановка описания операции](screenshots/01-description.png)

![Балансы после UPDATE](screenshots/02-balances.png)

![Две записи об изменении баланса на 100](screenshots/03-balance-log.png)

![Сообщения до и после UPDATE и об удалении операции](screenshots/04-notices.png)

## 2. Список триггеров

```sql
SELECT n.nspname AS schema_name,
       c.relname AS table_name,
       t.tgname AS trigger_name,
       pg_get_triggerdef(t.oid) AS trigger_definition
FROM pg_trigger AS t
JOIN pg_class AS c ON c.oid = t.tgrelid
JOIN pg_namespace AS n ON n.oid = c.relnamespace
WHERE NOT t.tgisinternal
  AND n.nspname = 'public'
  AND c.relname IN ('accounts', 'transactions_log')
ORDER BY table_name, trigger_name;
```

![Список шести триггеров](screenshots/05-triggers.png)

## 3. Задания pg_cron

В учебной базе `gu_mur` должно быть настроено и подключено расширение `pg_cron`.

```sql
CREATE EXTENSION IF NOT EXISTS pg_cron;
```

### 3.1. Количество счетов каждую минуту

```sql
SELECT cron.schedule(
    'hw10_count_accounts',
    '* * * * *',
    $$SELECT count(*) FROM public.accounts;$$
);
```

### 3.2. Общий баланс каждые две минуты

```sql
SELECT cron.schedule(
    'hw10_total_balance',
    '*/2 * * * *',
    $$SELECT coalesce(sum(balance), 0) FROM public.accounts;$$
);
```

### 3.3. Количество операций каждые три минуты

```sql
SELECT cron.schedule(
    'hw10_count_operations',
    '*/3 * * * *',
    $$SELECT count(*) FROM public.transactions_log;$$
);
```

### Список кронов

```sql
SELECT jobid, jobname, schedule, active, command
FROM cron.job
WHERE jobname IN (
    'hw10_count_accounts',
    'hw10_total_balance',
    'hw10_count_operations'
)
ORDER BY jobid;
```

![Список трёх активных заданий](screenshots/06-cron-list.png)

### История выполнения кронов

```sql
SELECT j.jobname, r.jobid, r.status, r.start_time,
       r.command, r.return_message
FROM cron.job_run_details AS r
JOIN cron.job AS j ON j.jobid = r.jobid
WHERE j.jobname IN (
    'hw10_count_accounts',
    'hw10_total_balance',
    'hw10_count_operations'
)
ORDER BY r.runid DESC
LIMIT 20;
```

На скриншотах показаны успешные запуски каждого задания по отдельности. `SELECT 1` в журнале означает, что запрос вернул одну строку результата.

![Успешное выполнение первого задания с командой COUNT](screenshots/07-cron-accounts.png)

![Успешное выполнение второго задания](screenshots/08-cron-balance.png)

![Успешное выполнение третьего задания с ID 11](screenshots/09-cron-operations.png)
