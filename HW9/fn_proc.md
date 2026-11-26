# Хранимые процедуры и функции

## 1. Процедуры

### 1.1. Процедура регистрации нового клиента
Создать процедуру, которая добавляет нового клиента в таблицу clients. Процедура принимает имя, фамилию, телефон, email и дату рождения, а затем вставляет запись в таблицу.

```sql
CREATE OR REPLACE PROCEDURE register_client(
    p_first_name VARCHAR,
    p_last_name VARCHAR,
    p_phone VARCHAR,
    p_email VARCHAR,
    p_birth_date DATE
)
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO clients (first_name, last_name, phone, email, birth_date)
    VALUES (p_first_name, p_last_name, p_phone, p_email, p_birth_date);
END;
$$;
```

```sql
-- Вызов процедуры:
CALL register_client('Олег', 'Петров', '+79991234567', 'oleg@mail.ru', '1990-05-15');

SELECT * FROM clients ORDER BY client_id DESC LIMIT 1;
```

![alt text](img/1_1_CALL.jpg)

![alt text](img/1_1_SELECT.jpg)

### 1.2. Процедура назначения специализации тренеру
Создать процедуру, которая обновляет поле spec_id у тренера по его trainer_id. Это полезно, потому что в исходных данных у тренеров spec_id пустой (NULL).

```sql
CREATE OR REPLACE PROCEDURE assign_specialization(
    p_trainer_id INT,
    p_spec_id INT
)
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE trainers
    SET spec_id = p_spec_id
    WHERE trainer_id = p_trainer_id;
END;
$$;
```

```sql
-- Вызов процедуры:
CALL assign_specialization(1, 1);
CALL assign_specialization(2, 2);
CALL assign_specialization(3, 3); 

SELECT * FROM trainers;
```

![alt text](img/1_2_CALL.jpg)

![alt text](img/1_2_SELECT.jpg)

### 1.3. Процедура регистрации посещения тренировки
Создать процедуру, которая добавляет запись о посещении в таблицу visits. Принимает ID клиента, ID тренировки, дату посещения и оценку.

```sql
CREATE OR REPLACE PROCEDURE log_visit(
    p_client_id INT,
    p_workout_id INT,
    p_visit_date DATE,
    p_rating INT
)
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO visits (client_id, workout_id, visit_date, rating)
    VALUES (p_client_id, p_workout_id, p_visit_date, p_rating);
END;
$$;
```

```sql
-- Вызов процедуры:
CALL log_visit(2, 11, '2026-11-01', 5); 

SELECT * FROM visits ORDER BY visit_id DESC LIMIT 1;
```

![alt text](img/1_3_CALL.jpg)

![alt text](img/1_3_SELECT.jpg)

### 1.4. Запрос просмотра всех процедур
Вывести список всех созданных хранимых процедур из системного каталога PostgreSQL.

```sql
SELECT 
    routine_name AS procedure_name,
    routine_type
FROM information_schema.routines
WHERE routine_schema = 'public'
  AND routine_type = 'PROCEDURE'
ORDER BY routine_name;
```

![alt text](img/1_4.jpg)

---

## 2. Функции

### 2.1. Простая функция: вычисление возраста клиента
Функция принимает дату рождения и возвращает возраст в годах. Используется для фильтрации клиентов.

```sql
CREATE OR REPLACE FUNCTION get_client_age(p_birth_date DATE)
RETURNS INT
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN EXTRACT(YEAR FROM AGE(CURRENT_DATE, p_birth_date))::INT;
END;
$$;
```

```sql
-- Использование
SELECT first_name, last_name, birth_date, get_client_age(birth_date) AS age
FROM clients;
```

![alt text](img/2_1.jpg)

### 2.2. Простая функция: полное имя клиента
Функция склеивает имя и фамилию клиента в одну строку.

```sql
CREATE OR REPLACE FUNCTION get_full_name(p_first_name VARCHAR, p_last_name VARCHAR)
RETURNS VARCHAR
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN p_first_name || ' ' || p_last_name;
END;
$$;
```

```sql
-- Использование
SELECT get_full_name(first_name, last_name) AS full_name
FROM clients
WHERE client_id = 1;
```

![alt text](img/2_2.jpg)

### 2.3. Простая функция: длительность тренировки в часах
Функция переводит длительность тренировки из минут в часы (с округлением до 2 знаков).

```sql
CREATE OR REPLACE FUNCTION get_duration_hours(p_minutes INT)
RETURNS NUMERIC
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN ROUND(p_minutes::NUMERIC / 60, 2);
END;
$$;
```

```sql
-- Использование
SELECT title, duration_min, get_duration_hours(duration_min) AS duration_hours
FROM workouttypes;
```

![alt text](img/2_3.jpg)

### 2.4. Функция с переменными: количество посещений клиента
Функция принимает ID клиента и возвращает количество его посещений. Использует переменную и оператор INTO.

```sql
CREATE OR REPLACE FUNCTION get_client_visit_count(p_client_id INT)
RETURNS INT
LANGUAGE plpgsql
AS $$
DECLARE
    visit_count INT;
BEGIN
    SELECT COUNT(*) INTO visit_count
    FROM visits
    WHERE client_id = p_client_id;

    RETURN visit_count;
END;
$$;
```

```sql
-- Использование
SELECT first_name, last_name, get_client_visit_count(client_id) AS visit_count
FROM clients;
```

![alt text](img/2_4.jpg)

### 2.5. Функция с переменными: количество тренировок тренера
Функция принимает ID тренера и возвращает количество тренировок, которые он провел. Использует переменную и INTO.

```sql
CREATE OR REPLACE FUNCTION get_trainer_workout_count(p_trainer_id INT)
RETURNS INT
LANGUAGE plpgsql
AS $$
DECLARE
    workout_count INT;
BEGIN
    SELECT COUNT(*) INTO workout_count
    FROM workouts w
    JOIN workouttypes wt ON w.workout_type_id = wt.workout_type_id
    WHERE wt.trainer_id = p_trainer_id;

    RETURN workout_count;
END;
$$;
```

```sql
-- Использование
SELECT t.first_name, t.last_name, get_trainer_workout_count(t.trainer_id) AS workout_count
FROM trainers t;
```

![alt text](img/2_5.jpg)

### 2.6. Функция с переменными: средняя оценка клиента
Функция принимает ID клиента и возвращает его среднюю оценку по всем посещениям. Если посещений нет - возвращает 0.

```sql
CREATE OR REPLACE FUNCTION get_client_avg_rating(p_client_id INT)
RETURNS NUMERIC
LANGUAGE plpgsql
AS $$
DECLARE
    avg_rating NUMERIC;
BEGIN
    SELECT AVG(rating) INTO avg_rating
    FROM visits
    WHERE client_id = p_client_id;

    IF avg_rating IS NULL THEN
        avg_rating := 0;
    END IF;

    RETURN ROUND(avg_rating, 2);
END;
$$;
```

```sql
-- Использование
SELECT first_name, last_name, get_client_avg_rating(client_id) AS avg_rating
FROM clients;
```

![alt text](img/2_6.jpg)

### 2.7. Запрос просмотра всех функций
Вывести список всех созданных хранимых функций из системного каталога.

```sql
SELECT 
    routine_name AS function_name,
    routine_type
FROM information_schema.routines
WHERE routine_schema = 'public'
  AND routine_type = 'FUNCTION'
ORDER BY routine_name;
```

![alt text](img/2_7.jpg)

---

## 3. Блок DO

### 3.1. Массовое обновление города для клиентов из Казани
Использовать анонимный блок DO для одноразовой задачи - добавить район (street) всем клиентам из Казани, у которых он не заполнен. 

```sql
DO $$
DECLARE
    updated_count INT;
BEGIN
    UPDATE clients
    SET street = 'Неизвестная'
    WHERE city = 'Казань' AND street IS NULL;
END;
$$ LANGUAGE plpgsql;
```

![alt text](img/3_1.jpg)

---

## 4. Оператор IF

### 4.1. Определение категории клиента по возрасту
Функция принимает дату рождения и возвращает категорию клиента: "Ребенок" (до 14), "Подросток" (14-17), "Взрослый" (18+).

```sql
CREATE OR REPLACE FUNCTION get_client_category(p_birth_date DATE)
RETURNS VARCHAR
LANGUAGE plpgsql
AS $$
DECLARE
    age INT;
    category VARCHAR;
BEGIN
    age := EXTRACT(YEAR FROM AGE(CURRENT_DATE, p_birth_date))::INT;

    IF age < 14 THEN
        category := 'Ребенок';
    ELSIF age < 18 THEN
        category := 'Подросток';
    ELSE
        category := 'Взрослый';
    END IF;

    RETURN category;
END;
$$;
```

```sql
-- Использование
SELECT first_name, last_name, birth_date, get_client_category(birth_date) AS category
FROM clients;
```

![alt text](img/4_1.jpg)

---

## 5. Оператор CASE

### 5.1. Определение уровня нагрузки тренировки по длительности
Функция принимает длительность тренировки в минутах и возвращает уровень нагрузки: "Лёгкая" (до 45 мин), "Средняя" (45-90 мин), "Интенсивная" (более 90 мин).

```sql
CREATE OR REPLACE FUNCTION get_workout_intensity(p_duration_min INT)
RETURNS VARCHAR
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN CASE
        WHEN p_duration_min < 45 THEN 'Лёгкая'
        WHEN p_duration_min <= 90 THEN 'Средняя'
        ELSE 'Интенсивная'
    END;
END;
$$;
```

```sql
-- Использование
SELECT title, duration_min, get_workout_intensity(duration_min) AS intensity
FROM workouttypes;
```

![alt text](img/5_1.jpg)

---

## 6. Цикл WHILE

### 6.1. Создание тестовых тренировок
Процедура, которая создает N тестовых тренировок типа "Пилатес для начинающих" (workout_type_id = 1) с интервалом в 1 день, начиная с указанной даты.

```sql
CREATE OR REPLACE PROCEDURE create_test_workouts(
    p_count INT,
    p_start_date TIMESTAMP
)
LANGUAGE plpgsql
AS $$
DECLARE
    counter INT := 1;
    v_current_date TIMESTAMP := p_start_date;
BEGIN
    WHILE counter <= p_count LOOP
        INSERT INTO workouts (workout_type_id, start_time)
        VALUES (1, v_current_date);

        v_current_date := v_current_date + INTERVAL '1 day';
        counter := counter + 1;
    END LOOP;
END;
$$;
```

```sql
-- Вызов процедуры
CALL create_test_workouts(3, '2026-12-01 10:00:00');

SELECT * FROM workouts ORDER BY workout_id DESC LIMIT 3;
```

![alt text](img/6_1_CALL.jpg)
![alt text](img/6_1_SELECT.jpg)

---

## 7. Блок EXCEPTION

### 7.1. Безопасная регистрация клиента с обработкой дубликата email
Функция пытается добавить клиента. Если email уже существует (нарушение уникальности), функция перехватывает ошибку и возвращает понятное сообщение вместо "падения".

```sql
CREATE OR REPLACE FUNCTION safe_register_client(
    p_first_name VARCHAR,
    p_last_name VARCHAR,
    p_email VARCHAR
)
RETURNS VARCHAR
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO clients (first_name, last_name, email)
    VALUES (p_first_name, p_last_name, p_email);

    RETURN 'Клиент успешно зарегистрирован';
EXCEPTION
    WHEN unique_violation THEN
        RETURN 'Ошибка: клиент с таким email уже существует';
    WHEN OTHERS THEN
        RETURN 'Произошла непредвиденная ошибка: ';
END;
$$;
```

```sql
-- Использование

-- успешный случай 
SELECT safe_register_client('Тест', 'Тестов', 'test_new@mail.ru');

-- случай с дубликатом 
SELECT safe_register_client('Тест', 'Тестов', 'sveta@mail.ru');
```

![alt text](img/7_1_1.jpg)
![alt text](img/7_1_2.jpg)

---

## 8. Оператор RAISE

### 8.1. Процедура проверки информации о тренере
Процедура принимает ID тренера и выводит информацию о нем. Если у тренера не назначена специализация - выводит NOTICE (предупреждение). Если тренер не найден - генерирует EXCEPTION и прерывает выполнение.

```sql
CREATE OR REPLACE PROCEDURE check_trainer_info(
    p_trainer_id INT
)
LANGUAGE plpgsql
AS $$
DECLARE
    v_first_name VARCHAR;
    v_last_name VARCHAR;
    v_spec_name VARCHAR;
BEGIN
    -- Получаем данные тренера
    SELECT t.first_name, t.last_name, s.name
    INTO v_first_name, v_last_name, v_spec_name
    FROM trainers t
    LEFT JOIN specializations s ON t.spec_id = s.spec_id
    WHERE t.trainer_id = p_trainer_id;

    -- Проверяем, найден ли тренер
    IF v_first_name IS NULL THEN
        RAISE EXCEPTION 'Тренер с ID=% не найден', p_trainer_id;
    END IF;

    -- Выводим информацию
    RAISE INFO 'Тренер: % %', v_first_name, v_last_name;

    -- Проверяем специализацию
    IF v_spec_name IS NULL THEN
        RAISE NOTICE 'Внимание: у тренера % % не назначена специализация!', v_first_name, v_last_name;
    ELSE
        RAISE INFO 'Специализация: %', v_spec_name;
    END IF;
END;
$$;
```

```sql
-- Использование

-- Тренер со специализацией (Елена Суркина, ID=1)
CALL check_trainer_info(1);

-- Временно убираем специализацию у одного тренера
UPDATE trainers SET spec_id = NULL WHERE trainer_id = 3;
CALL check_trainer_info(3);

-- Несуществующий тренер
CALL check_trainer_info(99);

```

![alt text](img/8_1_1.jpg)
![alt text](img/8_1_2.jpg)
![alt text](img/8_1_3.jpg)