# Базовые операции с транзакциями

## Сценарий 1: Запись клиента на тренировку и обновление его телефона
Клиент (с client_id = 1) приходит в клуб, меняет номер телефона и сразу записывается на новое занятие.

### 1.1. Успешная транзакция (BEGIN + COMMIT)

```sql
BEGIN;

-- 1) Добавляем новое посещение для клиента с id=1 (workout_id=11 — плавание 1 ноября)
INSERT INTO visits (client_id, workout_id, visit_date, rating)
VALUES (1, 11, '2026-11-20', 5);

-- 2) Обновляем телефон этого же клиента
UPDATE clients 
SET phone = '+79999999999' 
WHERE client_id = 1;

COMMIT;

-- Проверка: смотрим на новое посещение и обновленный телефон
SELECT v.visit_id, v.client_id, v.visit_date, c.phone 
FROM visits v
JOIN clients c ON v.client_id = c.client_id
WHERE v.client_id = 1 AND v.visit_date = '2026-11-20';
```

![alt text](img/1_1.jpg)

 Вывод: Транзакция успешно зафиксирована. В таблице visits появилась новая строка, а в таблице clients обновился номер телефона.

 ### 1.2. Транзакция с откатом (BEGIN + ROLLBACK)

 ```sql
BEGIN;

-- 1) Пытаемся добавить ещё одно посещение
INSERT INTO visits (client_id, workout_id, visit_date, rating)
VALUES (1, 11, '2026-11-25', 4);

-- 2) Пытаемся изменить телефон на другой
UPDATE clients 
SET phone = '+70000000000' 
WHERE client_id = 1;

-- Отменяем всю транзакцию
ROLLBACK;

-- Проверка: телефон должен остаться старым (+79999999999), а нового посещения быть не должно
SELECT phone FROM clients WHERE client_id = 1;
SELECT * FROM visits WHERE client_id = 1 AND visit_date = '2026-11-25';
 ```

![alt text](img/1_2_1.jpg) 
![alt text](img/1_2_2.jpg)

Вывод: Команда ROLLBACK откатила и INSERT, и UPDATE. База данных вернулась в состояние, которое было до начала транзакции.

### 1.3. Транзакция с ошибкой (деление на ноль)

```sql
BEGIN;

-- 1) Добавляем посещение
INSERT INTO visits (client_id, workout_id, visit_date, rating)
VALUES (1, 11, '2026-11-28', 3);

-- 2) Намеренно вызываем ошибку: деление на ноль
SELECT 1 / 0 AS "вызовет_ошибку";

-- 3) Пытаемся обновить телефон (не должно выполниться)
UPDATE clients 
SET phone = '+71111111111' 
WHERE client_id = 1;

COMMIT;  -- тоже упадёт с ошибкой

-- Проверка: телефон не должен измениться, новое посещение не должно добавиться
SELECT phone FROM clients WHERE client_id = 1;
SELECT * FROM visits WHERE client_id = 1 AND visit_date = '2026-11-28';
```

![alt text](img/1_3.jpg) 

![alt text](img/1_3_1.jpg)
![alt text](img/1_3_2.jpg) 

Вывод: Ошибка прервала выполнение транзакции. PostgreSQL автоматически заблокировал дальнейшие изменения и не дал зафиксировать INSERT. Атомарность сработала.


## Сценарий 2: Добавление нового типа тренировки и изменение вместимости зала
В зале (с hall_id = 1) делают перепланировку, из-за чего меняется его вместимость, и одновременно с этим в этом зале запускают новый тип тренировки.

### 2.1. Успешная транзакция (BEGIN + COMMIT)

```sql
BEGIN;

-- 1) Добавляем новый тип тренировки в Зал А (hall_id = 1)
INSERT INTO workouttypes (title, trainer_id, hall_id, duration_min)
VALUES ('Йога для начинающих', 1, 1, 45);

-- 2) Обновляем вместимость этого зала (сделали перепланировку)
UPDATE gyms 
SET capacity = 25 
WHERE hall_id = 1;

COMMIT;

-- Проверка
SELECT g.hall_id, g.name, g.capacity, wt.title 
FROM gyms g
JOIN workouttypes wt ON g.hall_id = wt.hall_id
WHERE g.hall_id = 1 AND wt.title = 'Йога для начинающих';
```

![alt text](img/2_1.jpg)

Вывод: Зал обновился (вместимость стала 25), и в нём успешно зарегистрировали новую тренировку.

### 2.2. Транзакция с откатом (BEGIN + ROLLBACK)

```sql
BEGIN;

-- Пытаемся добавить еще один тип тренировки
INSERT INTO workouttypes (title, trainer_id, hall_id, duration_min)
VALUES ('Кроссфит', 2, 1, 60);

-- Пытаемся изменить вместимость этого зала
UPDATE gyms 
SET capacity = 30 
WHERE hall_id = 1;

ROLLBACK;

-- Проверка: вместимость должна остаться 25, а Кроссфита быть не должно
SELECT capacity FROM gyms WHERE hall_id = 1;
SELECT * FROM workouttypes WHERE title = 'Кроссфит';
```

![alt text](img/2_2_1.jpg) 
![alt text](img/2_2_2.jpg)

Вывод: ROLLBACK успешно отменил оба действия.

### 2.3. Транзакция с ошибкой (нарушение ограничения CHECK)

```sql
BEGIN;

-- 1) Обновляем зал (успешно)
UPDATE gyms 
SET capacity = 40 
WHERE hall_id = 1;

-- 2) Пытаемся добавить тренировку с отрицательной длительностью (ошибка!)
INSERT INTO workouttypes (title, trainer_id, hall_id, duration_min)
VALUES ('Негативная йога', 1, 1, -10);

-- 3) Эта команда уже не выполнится
UPDATE gyms 
SET floor = 5 
WHERE hall_id = 1;

COMMIT;

-- Проверка: вместимость должна остаться 25, этаж не должен измениться
SELECT capacity, floor FROM gyms WHERE hall_id = 1;
SELECT * FROM workouttypes WHERE title = 'Негативная йога';
```

![alt text](img/2_3.jpg) 

![alt text](img/2_3_1.jpg)
![alt text](img/2_3_2.jpg) 

Вывод: Ошибка нарушения CHECK-ограничения привела к откату всей транзакции, включая успешно выполненный UPDATE в таблице gyms. Это прямое доказательство принципа Atomicity (атомарность) и Consistency (согласованность).

# Уровни изоляции транзакций

## Уровень 1: READ UNCOMMITTED и READ COMMITTED (Проверка на "Грязное чтение")
Суть: Проверяем, может ли T2 увидеть изменения T1, если T1 еще не сделала COMMIT. В стандартном SQL READ UNCOMMITTED должен позволять "грязное чтение", но PostgreSQL специально защищен от него даже на этом уровне.

### Сценарий 3.1: READ UNCOMMITTED

```sql
-- T1

-- Устанавливаем уровень и начинаем транзакцию
BEGIN TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;

-- Обновляем телефон, но НЕ делаем COMMIT
UPDATE clients SET phone = '+70000000001' WHERE client_id = 1;
```

```sql
-- T2

-- Пытаемся прочитать телефон клиента
SELECT phone FROM clients WHERE client_id = 1;
```

![alt text](img/3_1.jpg) 

Вывод: В PostgreSQL уровень READ UNCOMMITTED фактически работает как READ COMMITTED. "Грязное чтение" невозможно.

### Сценарий 3.2: READ COMMITTED

```sql
-- T1

BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;

UPDATE clients SET phone = '+70000000002' WHERE client_id = 1;
```

```sql
-- T2

SELECT phone FROM clients WHERE client_id = 1;
```

![alt text](img/3_2.jpg) 

Вывод: На уровне READ COMMITTED транзакция видит только те данные, которые уже зафиксированы (COMMIT) другими транзакциями.

## Уровень 2: READ COMMITTED (Проверка на "Неповторяющееся чтение")
Суть: T1 читает данные, потом T2 меняет их и делает COMMIT. T1 читает те же данные снова. На уровне READ COMMITTED T1 должна увидеть новые данные (феномен происходит).

### Сценарий 4.1: Неповторяющееся чтение (таблица clients)

```sql
-- T1

BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- 1) Первое чтение
SELECT phone AS "Первое_чтение" FROM clients WHERE client_id = 1;
```

```sql
-- T2

-- T2 меняет телефон и сразу фиксирует изменения
UPDATE clients SET phone = '+77777777777' WHERE client_id = 1;
COMMIT;
```

```sql
-- T1

-- 2) Второе чтение в той же транзакции
SELECT phone AS "Второе_чтение" FROM clients WHERE client_id = 1;

COMMIT; -- завершаем T1
```

![alt text](img/4_1_1.jpg) 
![alt text](img/4_1_2.jpg) 

Вывод: Феномен "неповторяющегося чтения" возник. T1 увидела изменения, зафиксированные T2 в середине своей работы.

### Сценарий 4.2: Неповторяющееся чтение (таблица gyms)

```sql
-- T1

BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;

SELECT capacity AS "До" FROM gyms WHERE hall_id = 1;
```

```sql
-- T2

UPDATE gyms SET capacity = 99 WHERE hall_id = 1;
COMMIT;
```

```sql
-- T1

SELECT capacity AS "После" FROM gyms WHERE hall_id = 1;
COMMIT;
```

![alt text](img/4_2_1.jpg) 
![alt text](img/4_2_2.jpg) 

Вывод: Подтверждение того, что READ COMMITTED не защищает от повторного чтения измененных строк.

## Уровень 3: REPEATABLE READ (Защита от изменений и Фантомов)
Суть: PostgreSQL делает снимок базы данных при первом запросе. T1 не видит изменений T2. Также в PG на этом уровне защищено фантомное чтение (в отличие от стандарта SQL).

### Сценарий 5.1: T1 не видит изменений от T2

```sql
-- T1

BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;

-- Первый SELECT фиксирует снимок
SELECT phone AS "Снимок_1" FROM clients WHERE client_id = 1;
```

```sql
-- T2

UPDATE clients SET phone = '+88888888888' WHERE client_id = 1;
COMMIT;
```

```sql
-- T1

-- Второй SELECT должен вернуть ТОТ ЖЕ старый номер
SELECT phone AS "Снимок_2" FROM clients WHERE client_id = 1;

COMMIT;
```
![alt text](img/5_1_1.jpg) 
![alt text](img/5_1_2.jpg) 

 Вывод: Феномен "неповторяющегося чтения" успешно заблокирован благодаря снимку данных.

 ### Сценарий 5.2: Проверка на "Фантомное чтение"

 ```sql
-- T1

BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;
-- Считаем клиентов из Казани
SELECT COUNT(*) AS "Казань_1" FROM clients WHERE city = 'Казань';
```

```sql
-- T2

-- Добавляем нового клиента из Казани (фантом)
INSERT INTO clients (first_name, last_name, phone, email, birth_date, city, street, building)
VALUES ('Фантом', 'Тест', '+71111111111', 'phantom@mail.ru', '2000-01-01', 'Казань', 'Фантомная', '1');
COMMIT;
```

```sql
-- T1

-- Снова считаем клиентов из Казани
SELECT COUNT(*) AS "Казань_2" FROM clients WHERE city = 'Казань';
COMMIT;
```

![alt text](img/5_2_1.jpg) 
![alt text](img/5_2_2.jpg) 

Вывод: В стандартном SQL REPEATABLE READ допускает фантомное чтение, но PostgreSQL защищает от него и на этом уровне, используя строгие снимки данных.

## Уровень 4: SERIALIZABLE (Аномалия сериализации)
Суть: Максимальная изоляция. Если T1 и T2 читают одни данные, а потом пытаются их изменить, вторая транзакция, которая сделает COMMIT позже, упадет с ошибкой.

### Сценарий 6.1: Конфликт сериализации (Ошибка)

```sql
-- T1

BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
-- Обе транзакции читают вместимость зала
SELECT capacity FROM gyms WHERE hall_id = 1;
```

```sql
-- T2

BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
SELECT capacity FROM gyms WHERE hall_id = 1;
```

```sql
-- T1

-- T1 меняет и фиксирует
UPDATE gyms SET capacity = 100 WHERE hall_id = 1;
COMMIT;
```

```sql
-- T2

-- T2 пытается изменить и зафиксировать
UPDATE gyms SET capacity = 200 WHERE hall_id = 1;
COMMIT; 
```

Вывод: PostgreSQL обнаружил, что T2 пыталась изменить строку, которую уже изменила и зафиксировала T1 после создания снимка T2. Чтобы сохранить целостность, T2 отклонена.

![alt text](img/6_1_1.jpg) 
![alt text](img/6_1_2.jpg) 


### Сценарий 6.2: Повтор транзакции (Retry)

```sql
-- T2

-- 1) Откатываем упавшую транзакцию
ROLLBACK;

-- 2) Начинаем новую транзакцию (повтор)
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;

-- 3) Теперь T2 видит актуальные данные (capacity = 100) и успешно меняет их
UPDATE gyms SET capacity = 200 WHERE hall_id = 1;
COMMIT;

-- Проверка
SELECT capacity FROM gyms WHERE hall_id = 1;
```

![alt text](img/6_2.jpg) 

Вывод: Стандартный паттерн работы с уровнем SERIALIZABLE в приложении: при получении ошибки 40001 приложение должно поймать её, сделать ROLLBACK и просто повторить транзакцию с начала.

# Точки сохранения (SAVEPOINT)

## Сценарий 7.1: Один SAVEPOINT (Откат части изменений)

Администратор обновляет телефон клиента и пытается записать его на новую тренировку. Запись на тренировку прошла с ошибкой (или передумали), но мы не хотим терять обновленный номер телефона. Мы откатываемся только до момента перед добавлением посещения.

```sql
-- Откат к единственной точке сохранения
BEGIN;

-- 1) Обновляем телефон клиента (Это действие мы хотим сохранить)
UPDATE clients 
SET phone = '+79990000001' 
WHERE client_id = 1;

-- 2) Ставим точку сохранения
SAVEPOINT sp_visit;

-- 3) Пытаемся добавить новое посещение
INSERT INTO visits (client_id, workout_id, visit_date, rating) 
VALUES (1, 11, '2026-12-01', 5);

-- 4) Отменяем только действия, сделанные ПОСЛЕ sp_visit
ROLLBACK TO SAVEPOINT sp_visit;

-- 5) Фиксируем транзакцию (телефон сохранится, посещение — нет)
COMMIT;

-- ПРОВЕРКА
-- Смотрим телефон (должен измениться)
SELECT phone FROM clients WHERE client_id = 1;

-- Смотрим посещения за 1 декабря (должно быть 0 строк)
SELECT * FROM visits WHERE client_id = 1 AND visit_date = '2026-12-01';
```

![alt text](img/7_1_1.jpg) 
![alt text](img/7_1_2.jpg) 

Вывод: ROLLBACK TO SAVEPOINT отменил только INSERT, но не тронул UPDATE, который был выполнен до установки точки сохранения.

## Сценарий 7.2: Два SAVEPOINT (Откат к разным точкам)
Сложное оформление заявки.
Меняем телефон. -> SAVEPOINT sp1
Добавляем посещение. -> SAVEPOINT sp2
Ставим оценку за это посещение.
Мы посмотрим, как работает откат ко второй точке (отменяем только оценку) и к первой точке (отменяем и посещение, и оценку).

### Откат ко второму SAVEPOINT (sp2)
Отменяем только последнее действие (оценку), но оставляем посещение.

```sql
BEGIN;

-- Шаг 1: Обновляем телефон
UPDATE clients SET phone = '+79990000002' WHERE client_id = 1;

-- Точка 1
SAVEPOINT sp1;

-- Шаг 2: Добавляем посещение
INSERT INTO visits (client_id, workout_id, visit_date, rating) 
VALUES (1, 11, '2026-12-05', 4);

-- Точка 2
SAVEPOINT sp2;

-- Шаг 3: Меняем оценку у только что добавленного посещения
UPDATE visits SET rating = 1 WHERE client_id = 1 AND visit_date = '2026-12-05';

-- Откатываемся ТОЛЬКО ко второй точке (отменяем Шаг 3)
ROLLBACK TO SAVEPOINT sp2;

COMMIT;

-- ПРОВЕРКА
SELECT rating FROM visits WHERE client_id = 1 AND visit_date = '2026-12-05';
```

![alt text](img/7_2_1.jpg) 

Вывод: Откат к sp2 стер только изменение оценки, но само посещение (Шаг 2) и новый телефон (Шаг 1) остались в базе.

### Откат к первому SAVEPOINT (sp1)
Отменяем всё, что было сделано после первой точки (и посещение, и оценку).

```sql
BEGIN;

-- Шаг 1: Обновляем телефон
UPDATE clients SET phone = '+79990000003' WHERE client_id = 1;

-- Точка 1
SAVEPOINT sp1;

-- Шаг 2: Добавляем посещение
INSERT INTO visits (client_id, workout_id, visit_date, rating) 
VALUES (1, 11, '2026-12-10', 3);

-- Точка 2
SAVEPOINT sp2;

-- Шаг 3: Меняем оценку
UPDATE visits SET rating = 2 WHERE client_id = 1 AND visit_date = '2026-12-10';

-- Откатываемся к ПЕРВОЙ точке (отменяем Шаги 2 и 3)
ROLLBACK TO SAVEPOINT sp1;

COMMIT;

-- ПРОВЕРКА 
-- Телефон должен измениться
SELECT phone FROM clients WHERE client_id = 1;

-- Посещений за 10 декабря быть не должно
SELECT * FROM visits WHERE client_id = 1 AND visit_date = '2026-12-10';
```

![alt text](img/7_2_2.jpg) 
![alt text](img/7_2_3.jpg) 

Вывод: При откате к sp1 PostgreSQL автоматически отменил все последующие точки сохранения (sp2 тоже исчез) и все изменения, сделанные после sp1. Это называется каскадным откатом.