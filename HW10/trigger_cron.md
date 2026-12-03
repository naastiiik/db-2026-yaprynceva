# Триггеры

## Группа 1: NEW и OLD

### Триггер 1 - NEW (автоматическая нормализация имени при вставке)
Триггер BEFORE INSERT на уровне строки: при добавлении нового клиента
имя и фамилия приводятся к виду «С Заглавной Буквы», а лишние пробелы
по краям удаляются. Мы меняем новую строку через NEW до записи в таблицу.

```sql
CREATE OR REPLACE FUNCTION fix_client_names()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN    
    NEW.first_name := INITCAP(TRIM(NEW.first_name));    
    NEW.last_name  := INITCAP(TRIM(NEW.last_name));    
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_clients_names
BEFORE INSERT ON clients
FOR EACH ROW
EXECUTE FUNCTION fix_client_names();
```

```sql
-- Проверка вставляем клиента с "грязными" именем и фамилией.
INSERT INTO clients (first_name, last_name, phone, email)
VALUES ('   сЕргЕй  ', 'морОзов', '+79130001122', 'sergey.morozov@mail.ru');

SELECT client_id, first_name, last_name FROM clients
WHERE email = 'sergey.morozov@mail.ru';

```
Вывод: хотя мы вставили имя с маленькой буквы и лишними пробелами, в таблицу попало аккуратное «Сергей Морозов» - триггер изменил NEW до сохранения строки.

![alt text](img/1.jpg)

### Триггер 2 - OLD (история изменения телефона клиента)
Клиент когда-нибудь спросит, кто сменил его данные. Для этого ведём таблицу-историю: триггер AFTER UPDATE на уровне строки перехватывает OLD - старую строку до изменения - и
записывает её в отдельную таблицу аудита.

```sql
-- Сначала создаём таблицу для истории:
CREATE TABLE clients_history (
    history_id SERIAL PRIMARY KEY,
    client_id INT,
    old_phone VARCHAR(30),
    new_phone VARCHAR(30),
    changed_at TIMESTAMP DEFAULT now()
);
```

```sql
-- Триггерная функция и триггер:

CREATE OR REPLACE FUNCTION log_client_phone_change()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN     
    IF NEW.phone IS DISTINCT FROM OLD.phone 
    THEN  
    INSERT INTO clients_history (client_id, old_phone, new_phone)        
    VALUES (OLD.client_id, OLD.phone, NEW.phone);    
    END IF;    
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_clients_phone_history
AFTER UPDATE ON clients
FOR EACH ROW
EXECUTE FUNCTION log_client_phone_change();
```

```sql
-- Проверка: меняем телефон клиенту и смотрим историю.
UPDATE clients
SET phone = '+75550001122'
WHERE client_id = 1;

SELECT * FROM clients_history;

```
Вывод: в таблицу clients_history автоматически записалась строка со старым телефоном (OLD.phone) и новым (NEW.phone) - триггер сработал после обновления и сохранил, каким был номер до изменения.

![alt text](img/2_1.jpg)
![alt text](img/2_2.jpg)

## Группа 2: BEFORE и AFTER

### Триггер 3 - BEFORE (валидация: запрет клиента с датой рождения из будущего)
BEFORE-триггер проверяет данные до сохранения и предотвращает выполнение операции: если при добавлении клиента указана дата рождения позже сегодняшнего дня, INSERT отменяется с ошибкой.

```sql
CREATE OR REPLACE FUNCTION check_birth_date()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN    
    IF NEW.birth_date > CURRENT_DATE 
    THEN        
    RAISE EXCEPTION 
        'Дата рождения не может быть в будущем: %',                        
        NEW.birth_date;    
    END IF;    
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_clients_birth_check
BEFORE INSERT ON clients
FOR EACH ROW
EXECUTE FUNCTION check_birth_date();
```

```sql
-- Проверка

-- 1) Некорректная вставка: должно быть исключение
INSERT INTO clients (first_name, last_name, email, birth_date)
VALUES ('Будущий', 'Клиент', 'future@mail.ru', '2030-01-01');

-- 2) Корректная вставка: должно пройти успешно
INSERT INTO clients (first_name, last_name, email, birth_date)
VALUES ('Прошлый', 'Клиент', 'past@mail.ru', '1995-05-05');

SELECT client_id, first_name, last_name, birth_date
FROM clients
WHERE email IN ('future@mail.ru', 'past@mail.ru');

```

Вывод: первая вставка упала с ошибкой «Дата рождения не может быть в будущем», строка в таблицу не попала. Вторая прошла - BEFORE-триггер пропустил валидные данные и заблокировал невалидные.

![alt text](img/3_1.jpg)
![alt text](img/3_2.jpg)

### Триггер 4 - AFTER (логирование удаления клиентов)
AFTER-триггер выполняется после операции и используется для логирования. При удалении клиента мы не можем уже ничего изменить - но можем сохранить информацию об удалённом в отдельную таблицу, чтобы знать, кто и когда был удалён из клуба.

```sql
-- Сначала создаём таблицу для записей:
CREATE TABLE deleted_clients_log (
    log_id SERIAL PRIMARY KEY,
    client_id INT,
    full_name VARCHAR(101),
    deleted_at TIMESTAMP DEFAULT now()
);
```

```sql
-- Триггерная функция и триггер:

CREATE OR REPLACE FUNCTION log_client_delete()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN    
    INSERT INTO deleted_clients_log (client_id, full_name)    
    VALUES (OLD.client_id, OLD.first_name || ' ' || OLD.last_name);    
    RETURN OLD;
END;
$$;

CREATE TRIGGER trg_clients_delete_log
AFTER DELETE ON clients
FOR EACH ROW
EXECUTE FUNCTION log_client_delete();
```

```sql
-- Проверка: добавляем тестового клиента и удаляем его - строка из clients исчезнет, но в логе останется запись об удалении.

INSERT INTO clients (first_name, last_name, phone, email)
VALUES ('Одноразовый', 'Клиент', '+79130009999', 'onetime@mail.ru');

DELETE FROM clients WHERE email = 'onetime@mail.ru';

SELECT * FROM deleted_clients_log;
```

Вывод: клиента в таблице clients больше нет, но в deleted_clients_log появилась запись с его данными и временем удаления - AFTER-триггер сработал после операции.

![alt text](img/4_1.jpg)
![alt text](img/4_2.jpg)

## Группа 3: Row-level и Statement-level

### Триггер 5 - Row-level (срабатывает на каждую строку)
Row-level триггер выполняется для каждой строки, затронутой запросом,
и имеет доступ к NEW/OLD. Для наглядности ведём счётчик срабатываний:
заводим таблицу-счётчик, и триггер FOR EACH ROW увеличивает её на 1
за каждую вставленную строку.


```sql
CREATE TABLE trigger_stats (
    stat_id VARCHAR(50) PRIMARY KEY,
    fired_count INT DEFAULT 0
);

INSERT INTO trigger_stats (stat_id) 
VALUES ('row_level'), ('statement_level');
```

```sql
-- Триггерная функция и триггер:
CREATE OR REPLACE FUNCTION count_row_trigger()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN    
    UPDATE trigger_stats    
    SET fired_count = fired_count + 1    
    WHERE stat_id = 'row_level';    
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_row_level_counter
AFTER INSERT ON clients
FOR EACH ROW
EXECUTE FUNCTION count_row_trigger();
```

```sql
-- Проверка: вставляем трёх клиентов одним запросом.
INSERT INTO clients (first_name, last_name, phone, email)
VALUES ('Обычный', 'Первый', '+79130000101', 'row1@mail.ru'),
       ('Обычный', 'Второй', '+79130000102', 'row2@mail.ru'),
       ('Обычный', 'Третий', '+79130000103', 'row3@mail.ru');

SELECT stat_id, fired_count FROM trigger_stats;

```

Вывод: один INSERT из трёх строк увеличил счётчик row_level на 3 — триггер FOR EACH ROW сработал по одному разу на каждую строку.

![alt text](img/5_1.jpg)
![alt text](img/5_2.jpg)

### Триггер 6 - Statement-level (срабатывает один раз на запрос)
Statement-level триггер выполняется один раз на весь запрос, независимо от количества затронутых строк, и не имеет доступа к NEW и OLD.

```sql
CREATE OR REPLACE FUNCTION count_statement_trigger()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN    
    UPDATE trigger_stats    
    SET fired_count = fired_count + 1    
    WHERE stat_id = 'statement_level';    
    RETURN NULL;
END;
$$;

CREATE TRIGGER trg_statement_level_counter
AFTER INSERT ON clients
FOR EACH STATEMENT
EXECUTE FUNCTION count_statement_trigger();

```

```sql
-- Проверка: снова вставляем трёх клиентов одним запросом.
INSERT INTO clients (first_name, last_name, phone, email)
VALUES ('Необычный', 'Первый', '+79130000201', 'stmt1@mail.ru'),
       ('Необычный', 'Второй', '+79130000202', 'stmt2@mail.ru'),
       ('Необычный', 'Третий', '+79130000203', 'stmt3@mail.ru');

SELECT stat_id, fired_count FROM trigger_stats;

```

Вывод: тот же INSERT из трёх строк увеличил счётчик statement_level только на 1 - триггер FOR EACH STATEMENT сработал один раз на весь запрос, хотя строк было три. Разница с row-level наглядна: 3 против 1.

![alt text](img/6_1.jpg)
![alt text](img/6_2.jpg)

# Список триггеров

Выводим список всех созданных триггеров из системного каталога PostgreSQL
(pg_trigger). Условие NOT tgisinternal исключает служебные внутренние
триггеры, которые PostgreSQL создаёт сам.

```sql
SELECT tgname AS trigger_name
FROM pg_trigger
WHERE NOT tgisinternal
ORDER BY trigger_name;
```

![alt text](img/7.jpg)

# Кроны

## Подготовка: включаем pg_cron
```sql
CREATE EXTENSION IF NOT EXISTS pg_cron;
```

## Крон 1 - запись статистики по клиентам
Крон каждую минуту считает количество клиентов клуба и записывает результат в таблицу лога со временем замера.

```sql
-- Создаём таблицу для лога статистики:
CREATE TABLE client_count_log (
    log_id SERIAL PRIMARY KEY,
    clients_count INT,
    measured_at TIMESTAMP DEFAULT now()
);
```

```sql
-- Регистрация задания:
SELECT cron.schedule(
    'client_count_log',
    '* * * * *',
    
    $$
    INSERT INTO client_count_log (clients_count)    
    SELECT COUNT(*) FROM clients;
    $$
);

```

```sql
-- Проверка результата: через несколько минут в логе появляются строки, добавленные планировщиком автоматически - без INSERT вручную.
SELECT * FROM client_count_log ORDER BY log_id;

```

Вывод: крон-задание client_count_log зарегистрировано в планировщике и выполняется автоматически каждую минуту. По журналу cron.job_run_details видны запуски со статусом succeeded; строки в client_count_log добавлены планировщиком.

![alt text](img/8.jpg)

## Крон 2 - сводка посещений за день
Крон сохраняет итог дня: сколько было посещений и средняя оценка
клиентов. Данные складываются в отдельную таблицу-сводку.

```sql
-- Создаём таблицу для сводки:
CREATE TABLE daily_visits_summary (
    summary_id SERIAL PRIMARY KEY,
    day DATE,
    visits_count INT,
    avg_rating NUMERIC,
    measured_at TIMESTAMP DEFAULT now()
);
```

```sql
-- Регистрация задания:
SELECT cron.schedule(
    'daily_visits_summary',
    '* * * * *',
    
    $$
    INSERT INTO daily_visits_summary (day, visits_count, avg_rating)    
    SELECT CURRENT_DATE,           
            COUNT(*),           
            COALESCE(ROUND(AVG(rating), 2), 0)    
    FROM visits    
    WHERE visit_date = CURRENT_DATE;
    $$

);

```

```sql
-- Проверка результата: строки в сводке появляются автоматически, по одной на каждый запуск планировщика.
SELECT * FROM daily_visits_summary ORDER BY summary_id;

```

Вывод: крон-задание daily_visits_summary зарегистрировано в планировщике и выполняется автоматически каждую минуту. Каждая строка сводки содержит дату, количество посещений за день, среднюю оценку и время замера; строки добавлены планировщиком.

![alt text](img/9.jpg)

## Крон 3 - ротация лога статистики
Лог статистики из крона 1 (client_count_log) пополняется каждую минуту,
и без чистки он рос бы бесконечно. Крон удаляет старые замеры,
оставляя только последние 10 записей.

```sql
-- Регистрация задания:
SELECT cron.schedule(
    'cleanup_old_client_count_log',
    '* * * * *',
    
    $$
    DELETE FROM client_count_log    
    WHERE log_id < (SELECT MAX(log_id) - 9 FROM client_count_log);
    $$
);
```

```sql
-- Проверка результата: в логе всегда остаётся ровно 10 последних записей - старые удаляются планировщиком автоматически по мере появления новых.
SELECT * FROM client_count_log ORDER BY log_id;

```

![alt text](img/10.jpg)

Вывод: крон-задание cleanup_old_client_count_log зарегистрировано в планировщике и выполняется автоматически каждую минуту. Лог статистики не разрастается: всегда хранятся только 10 последних замеров.

## Просмотр кронов
Список всех зарегистрированных крон-заданий: видно имя, расписание
и SQL-команду каждого задания.

```sql
SELECT jobid, jobname, schedule, command
FROM cron.job
ORDER BY jobid;
```

![alt text](img/11.jpg)

## Просмотр выполнения кронов
Журнал запусков крон-заданий: по одной строке на каждый запуск, со статусом и временем начала и окончания.

```sql
SELECT runid, jobid, status, start_time, end_time
FROM cron.job_run_details
WHERE jobid IN (3, 4, 5)
ORDER BY start_time DESC;

```

![alt text](img/12.jpg)

Вывод: все три крон-задания зарегистрированы и выполняются по расписанию каждую минуту. В журнале cron.job_run_details видны запуски со статусом succeeded; эффект каждого задания подтверждён содержимым таблиц (client_count_log, daily_visits_summary, workouts).