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

### UPDATE

`UPDATE` &mdash; изменяет существующие данные

### DELETE

`DELETE` &mdash; удаляет данные
