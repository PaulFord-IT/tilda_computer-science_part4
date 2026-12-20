# Анализ набора данных с помощью SQL

**Вариант:** 1

## 1. Описание набора данных
В SQLime была загружена SQLite-база, была выполнена проверка количества записей во всех таблицах.

**Команда:**
```sql
SELECT 'groups' AS table_name, COUNT(*) AS rows_count FROM groups UNION ALL SELECT 'students', COUNT(*) FROM students UNION ALL SELECT 'teachers', COUNT(*) FROM teachers UNION ALL SELECT 'courses', COUNT(*) FROM courses UNION ALL SELECT 'enrollments', COUNT(*) FROM enrollments UNION ALL SELECT 'results', COUNT(*) FROM results
```

[Здесь должен быть файл]

**Вывод:** Все таблицы доступны, всего 2147 записей.

Набор данных представляет собой базу образовательной платформы и состоит из шести связанных таблиц:
|   Таблица   |           Назначение          |                  Основные поля                 | Кол-во записей |
|:-----------:|:-----------------------------:|:----------------------------------------------:|:--------------:|
| groups      | Учебные группы                | id, group_name, study_year                     | 12             |
| students    | Студенты                      | id, full_name, group_id, admission_year        | 240            |
| teachers    | Преподаватели                 | id, full_name, department                      | 15             |
| courses     | Курсы                         | id, course_name, hours, teacher_id             | 30             |
| enrollments | Записи                        | id, student_id, course_id, enrolled_at, status | 1000           |
| results     | Результаты завершённых курсов | id, enrollment_id, score, completed_at         | 850            |

**Связи между таблицами:**  
1. ```students.group_id -> groups.id``` - каждый студент входит в состав какой-то группы.
2. ```courses.teacher_id -> teachers.id``` - к каждому курсу привязан какой-то преподаватель.
3. ```enrollments.student_id -> students.id``` - каждая запись относится к какому-то студенту.
4. ```enrollments.course_id -> courses.id``` - каждая запись относится к какому-то курсу.
5. ```results.enrollment_id -> enrollments.id``` - каждый результат относится к какой-то записи.
В каждой таблице id является первичным ключом, позволяющим идентифицировать запись, а  название одной таблицы в другом - внешний ключ, связывающий таблицы между собой.

Рассмотрим первые строки таблицы enrollments для изучения внешнего вида данных:
```sql
SELECT * FROM enrollments LIMIT 5
```
[Здесь должна быть фотка firstlines]

Теперь изучим поля таблицы enrollments для понимания структуры таблицы:
```sql
PRAGMA table_info(enrollments);
```
[Здесь должна быть фотка structure]

В таблице enrollments используются id студента (student_id) и выбранного им курса (course_id), а в таблице results id записи (enrollment_id) соотносится с результатом выполнения определённым студентом выбранного курса (score).

## 2. Аналитические вопросы
## 3. Фильтрация и сортировка
## 4. Агрегирование и группировка
## 5. Анализ связанных таблиц
## 6. Проверка корректности 
## 7. Индивидуальное исследование и аналитические выводы
