Data Manipulation Language (DML) &mdash; это группа операторов для манипуляции данными. С помощью этих операторов можно добавлять, изменять, удалять и получать данные из базы данных.

В эту группу входят самые распространённые операторы:

### SELECT

`SELECT` &mdash; осуществляет выборку данных

Вывести все записи таблицы:
```
SELECT * FROM persons;
```

Вывести количество записей в таблице:
```
SELECT COUNT(*) FROM persons;
```

Вывести определённые столбцы из таблицы:
```
SELECT last_name, dob FROM persons;
```

Вывести данные по условию:
```
SELECT last_name, dob FROM persons WHERE id > 25;
```

### INSERT

`INSERT` &mdash; добавляет новые данные

Вставить данные в таблицу:
```
INSERT INTO persons VALUES (6, 'Иванов', '1985-07-12');
```

Вставить данные в таблицу с указанием столбца:
```
INSERT INTO persons (last_name) VALUES ('Петров');
```

Вставить данные в таблицу из другой таблицы:
```
INSERT INTO persons (last_name) SELECT last_name FROM customers;
```

### UPDATE

`UPDATE` &mdash; изменяет существующие данные

Изменить значение в конкретной строке:
```
UPDATE persons SET last_name = 'Сергеевич' WHERE id = 1;
```

Изменить значения по всему атрибуту:
```
UPDATE persons SET last_name = `Сергеевич`;
```

Важно! Если не указывать конкретную строку через оператор `WHERE`, изменения произойдут во всех строках таблицы!

### DELETE

`DELETE` &mdash; удаляет данные
