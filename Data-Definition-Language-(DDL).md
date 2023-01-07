Data Definition Language (DDL) &mdash; это группа операторов определения данных. С помощью этих операторов определяется структура базы данных и происходит работа с объектами базы данных.

В эту группу входят следующие операторы:

### CREATE

`CREATE` &mdash; используется для создания объектов базы данных

Создание базы данных:
```
CREATE DATABASE temp;
```

Создание таблицы:
```
CREATE TABLE customer(
    id SERIAL PRIMARY KEY,
    last_name CHAR(50) UNIQUE,
    dob DATE);
```

Создание представления:
```
CREATE VIEW underage AS
    SELECT last_name
    FROM customer
    WHERE DATE_PART('MONTH', AGE(NOW(), dob)) >= 18;
```

Создание индекса:
```
CREATE UNIQUE INDEX dob_idx ON customer(dob);
```

### ALTER

`ALTER` &mdash; используется для изменения объектов базы данных

Изменить имя базы данных:
```
ALTER DATABASE old_name RENAME TO new_name;
```

Изменение имени таблицы:
```
ALTER TABLE customer RENAME TO persons;
```

Добавление столбца в таблицу:
```
ALTER TABLE persons ADD password CHAR(20) NOT NULL;
```

Изменение типа данных атрибута:
```
ALTER TABLE persons MODIFY last_name VARCHAR(100);
```

### DROP

`DROP` &mdash; используется для удаления объектов базы данных

Удалить базу данных:
```
DROP DATABASE postgres;
```

Удалить таблицу:
```
DROP TABLE product;
```

Удалить индекс:
```
DROP INDEX dob_idx ON product;
```

Удалить представление:
```
DROP VIEW some_view;
```
