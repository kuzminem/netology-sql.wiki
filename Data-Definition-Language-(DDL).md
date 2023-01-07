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

### DROP

`DROP` &mdash; используется для удаления объектов базы данных
