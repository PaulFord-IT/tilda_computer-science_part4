# Анализ набора данных с помощью SQL

**Вариант:** 1

**Предметная область:** учебная база образовательной платформы

**Сервис:** SQLime

**Файл базы:** ```dataset.sqlite```

## 1. Описание набора данных
В SQLime была загружена SQLite-база, была выполнена проверка количества записей во всех таблицах.

**Команда:**
```sql
SELECT 'groups' AS table_name, COUNT(*) AS rows_count FROM groups UNION ALL SELECT 'students', COUNT(*) FROM students UNION ALL SELECT 'teachers', COUNT(*) FROM teachers UNION ALL SELECT 'courses', COUNT(*) FROM courses UNION ALL SELECT 'enrollments', COUNT(*) FROM enrollments UNION ALL SELECT 'results', COUNT(*) FROM results
```

![Общий вид](../images/INF-Part4-step1-tableinfo.png)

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
SELECT * FROM enrollments LIMIT 10
```
![Первые строки](../images/INF-Part4-step1-firstlines.png)

Теперь изучим поля таблицы enrollments для понимания структуры таблицы:
```sql
PRAGMA table_info(enrollments);
```
![Структура](../images/INF-Part4-step1-structure.png)

В таблице enrollments используются id студента (student_id) и выбранного им курса (course_id), а в таблице results id записи (enrollment_id) соотносится с итоговой оценкой (score) и датой завершения курса (completed_at).

## 2. Аналитические вопросы
1. Сколько часов длятся самый длинный и самый короткий курс? (```courses -> hours```)
2. Сколько студентов поступило в вуз в 2023 году? (```students -> admission_year```)
3. На какой курс поступило больше всего студентов? (```enrollments -> course_id, student_id```).
4. За какой день октября 2026 года была лучшая средняя оценка за курс? (```results -> score, completed_at```)
5. Сколько нужно времени, чтобы пройти все курсы у преподавателей с отделения математики? (```teachers -> department```; ```courses -> hours, teacher_id```)
6. Какие учебные курсы имеют самую высокую и самую низкую среднюю оценку? (```results -> score, enrollment_id```; ```enrollments -> course_id```; ```courses -> course_name```)

## 3. Фильтрация и сортировка
**Вопрос:** Какие курсы длятся не менее 60 часов (сортировка по убыванию продолжительности и затем по названию)?

**SQL-запрос:** 
```sql
SELECT id, course_name, hours FROM courses ORDER BY hours DESC, course_name LIMIT 10
```

**Результат запроса:**

![Вопрос 1](../images/INF-Part4-step3-1.png)

**Вопрос:** Какие 10 студентов поступили в вуз в 2025 году? (сортировка по фамилии и имени)

**SQL-запрос:** 
```sql
SELECT id, full_name, admission_year FROM students WHERE admission_year = '2025' ORDER BY full_name LIMIT 10
```

**Результат запроса:**

![Вопрос 2](../images/INF-Part4-step3-2.png)

**Пояснение:** WHERE ищет строки по условию, ORDER BY проводит сортировку, LIMIT задаёт предел вывода.

## 4. Агрегирование и группировка
**Вопрос:** Сколько всего записей на курсы?

**SQL-запрос:** 
```sql
SELECT COUNT(*) AS total_enrollments FROM enrollments
```

**Результат запроса:**

![Вопрос 3](../images/INF-Part4-step4-1.png)

**Вопросы:** Сколько часов длятся самый короткий и самый длинный курс? Какая средняя продолжительность у курса? Сколько  часов нужно для прохождения всех курсов?

**SQL-запрос:** 
```sql
SELECT MIN(hours) AS min_duration, MAX(hours) AS max_duration, AVG(hours) AS avg_duration, SUM(hours) AS sum_duration FROM courses
```

**Результат запроса:**

![Вопрос 4](../images/INF-Part4-step4-2.png)

**Вопрос:** Сколько и каких статусов о записях на курсы больше 100?

**SQL-запрос (без HAVING):** 
```sql
SELECT status, COUNT(*) AS count FROM enrollments GROUP BY status ORDER BY count DESC
```
**Результат запроса:**

![Вопрос 5.1](../images/INF-Part4-step4-3.1.png)

**SQL-запрос (с HAVING):** 
```sql
SELECT status, COUNT(*) AS count FROM enrollments GROUP BY status HAVING count > 100 ORDER BY count DESC
```

**Результат запроса:**

![Вопрос 5.2](../images/INF-Part4-step4-3.2.png)

**Пояснение:** WHERE выполняется до агрегации  данных (для подсчёта), а HAVING - только после этой операции (после подсчёта).

## 5. Анализ связанных таблиц

**Вопрос:** В каких учебных группах состоят первые 10 студентов?

**SQL-запрос:** 
```sql
SELECT s.id, s.full_name, g.group_name FROM students AS s INNER JOIN groups AS g ON g.id = s.group_id ORDER BY s.id LIMIT 10
```

**Результат запроса:**

![Вопрос 6](../images/INF-Part4-step5-1.png)

**Вопрос:** Какие курсы ведут первые 10 преподавателей?

**SQL-запрос**
```sql
SELECT t.id, t.full_name, c.course_name FROM teachers AS t INNER JOIN courses AS c ON c.id = t.id ORDER BY t.id LIMIT 10
```

**Результат запроса:**

![Вопрос 7](../images/INF-Part4-step5-2.png)

**Вопрос:** Какие курсы ведут все преподаватели?

**SQL-запрос:**
```sql
SELECT t.id, t.full_name, c.course_name, c.teacher_id FROM teachers AS t LEFT JOIN courses AS c ON t.id = c.teacher_id
```
**Результат запроса:**

![Вопрос 8](../images/INF-Part4-step5-3.png)

**Пояснение:** INNER JOIN и LEFT JOIN являются результатами работы с двумя кругами Эйлера. INNER JOIN включает то, что есть в обоих кругах по условию, а LEFT JOIN - то, что есть в первом (левом) круге, включая общие элементы со вторым (правым) кругом.

## 6. Проверка корректности

**Что проверялось:** Корректность оценок в таблице results.

**Способ проверки:**
```sql
SELECT COUNT(*) AS invalid_scores FROM results WHERE score < 0 OR score > 100 OR score IS NULL
```

**Результат проверки:**

![Проверка 1](../images/INF-Part4-step6-1.png)

**Что проверялось:** Связь между таблицами results и enrollments.

**Способ проверки:**
```sql
SELECT COUNT(*) AS orphan_results FROM results AS r LEFT JOIN enrollments as E ON r.enrollment_id = e.id WHERE e.id IS NULL
```

**Результат проверки:**

![Проверка 2](../images/INF-Part4-step6-2.png)

## 7. Индивидуальное исследование и аналитические выводы
**Основной вопрос варианта:** какие учебные курсы имеют самую высокую и самую низкую среднюю оценку (с учётом количества оценок)? (вариант 1)

**Используемые таблицы:** (```results -> score, enrollment_id```; ```enrollments -> course_id```; ```courses -> course_name```)

**Метод исследования:** При помощи ```AVG```, ```COUNT```, ```INNER JOIN``` и ```GROUP BY``` определяем среднюю оценку и количество оценок за каждый курс.

**Запрос 1.** Сравнение курсов по средней оценке и количеству оценок.

```sql
SELECT c.id, c.course_name, ROUND(AVG(r.score),2) AS avg_score, COUNT(r.score) AS scores_count FROM courses c INNER JOIN enrollments e ON e.course_id = c.id INNER JOIN results r ON r.enrollment_id = e.id GROUP BY c.id, c.course_name ORDER BY avg_score DESC
```

![Запрос 1](../images/INF-Part4-step7-1.png)

**Запрос 2.** Проверка наличия курсов без записей с помощью ```LEFT JOIN```.

```sql
SELECT c.id, c.course_name, ROUND(AVG(r.score),2) AS avg_score, COUNT(r.score) AS scores_count FROM courses c LEFT JOIN enrollments e ON e.course_id = c.id LEFT JOIN results r ON r.enrollment_id = e.id GROUP BY c.id, c.course_name ORDER BY avg_score DESC
```

![Запрос 2](../images/INF-Part4-step7-2.png)

**Аналитические выводы:**
1. Курс «Машинное обучение­» имеет самую высокую среднюю оценку (83,96), однако для подсчёта использовалось только 28 результатов. В то же время курс «Дискретная математика» со средней оценкой 76,38 учитывает 40 результатов.
2. Курс «Разработка API» имеет самую низкую среднюю оценку (69,87), но для подсчёта использовался только 31 результат.
3. Оценки за курсы довольно равномерно распределены, при подсчёте средней оценки использовалось от 23 до 40 результатов.
4. Курсы «Проектный практикум» и «Интеграция систем» не имеют результатов на данный момент, поэтому они не учитываются при подсчёте средней оценки.

**Ограничение анализа:** Средняя оценка для каждого курса была рассчитана только для 850 результатов, следовательно, не были учтены оставшиеся 150 пунктов, которые включают как активные, так и отменённые записи на курсы.
