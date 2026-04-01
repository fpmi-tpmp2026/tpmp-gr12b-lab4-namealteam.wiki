# Задание 2. Менеджмент проекта в стиле Kanban

## Выбранный инструмент
**GitHub Projects** (Kanban)

## Ссылка на проект
[Открыть Kanban доску](https://github.com/fpmi-tpmp2026/tpmp-gr12b-lab4-namealteam/projects)

---

## 1. Создание проекта

### 1.1. Выбор шаблона
Был выбран шаблон Kanban в GitHub Projects.

![Выбор шаблона Kanban](https://raw.githubusercontent.com/fpmi-tpmp2026/tpmp-gr12b-lab4-namealteam/main/screenshots/kanban-template.png)

### 1.2. Колонки проекта
В новой версии GitHub Projects колонки имеют следующие названия:

| Колонка | Назначение | Соответствие требованию лабы |
|---------|------------|------------------------------|
| **Backlog** | Бэклог задач | - |
| **Ready** | Задачи, готовые к выполнению | To do |
| **In progress** | Задачи в работе | In progress |
| **In review** | Задачи на проверке | To check |
| **Done** | Завершенные задачи | Done |

![Колонки проекта](https://raw.githubusercontent.com/fpmi-tpmp2026/tpmp-gr12b-lab4-namealteam/main/screenshots/kanban-columns.png)

---

## 2. Метки (Labels)

Для классификации задач были созданы следующие метки:

| Метка | Цвет | Назначение |
|-------|------|------------|
| `documentation` | синий | Документация, диаграммы, wiki |
| `backend` | зеленый | Код, бизнес-логика, CRUD |
| `database` | голубой | База данных, SQL, Vertabelo |
| `ci-cd` | оранжевый | GitHub Actions, сборка |
| `testing` | желтый | Unit-тесты |
| `bug` | красный | Ошибки, исправления |

![Список меток](https://raw.githubusercontent.com/fpmi-tpmp2026/tpmp-gr12b-lab4-namealteam/main/screenshots/labels-list.png)

---

## 3. Список созданных задач (Issues)

Всего создано **16 задач**:

| № | Название задачи | Ответственный | Метка |
|---|-----------------|---------------|-------|
| 1 | Разработать UML диаграммы (Иванов Иван — вариант 23 "Область") | @namealx | documentation |
| 2 | Разработать UML диаграммы (Петров Петр — вариант 17 "Здание") | @напарник | documentation |
| 3 | Спроектировать базу данных в Vertabelo (Туристическое бюро) | @namealx | database |
| 4 | Создать SQL-скрипт для SQLite | @namealx | database |
| 5 | Спроектировать UML диаграммы командного проекта | @namealx | documentation |
| 6 | Настроить GitHub Actions (CI/CD) | @namealx | ci-cd |
| 7 | Реализовать аутентификацию в приложении | @напарник | backend |
| 8 | Реализовать CRUD для таблицы "Автобусы" | @namealx | backend |
| 9 | Реализовать CRUD для таблицы "Экипаж" | @напарник | backend |
| 10 | Реализовать CRUD для таблицы "Маршруты" | @namealx | backend |
| 11 | Реализовать CRUD для таблицы "Рейсы" | @напарник | backend |
| 12 | Реализовать запросы SELECT (пункт 2 из варианта) | @namealx | backend |
| 13 | Реализовать функцию начисления денег (пункт 5) | @напарник | backend |
| 14 | Написать Unit-тесты для модулей | @напарник | testing |
| 15 | Оформить wiki (главная страница, глоссарий, требования) | @напарник | documentation |
| 16 | Настроить GitHub Pages для сайта проекта | @namealx | documentation |

![Список всех Issues](https://raw.githubusercontent.com/fpmi-tpmp2026/tpmp-gr12b-lab4-namealteam/main/screenshots/all-issues-list.png)

---

## 4. Процесс работы с задачами

### 4.1. Начальное состояние
Все задачи были добавлены в колонку **Ready** (готовы к выполнению).

![Начальное состояние доски](https://raw.githubusercontent.com/fpmi-tpmp2026/tpmp-gr12b-lab4-namealteam/main/screenshots/kanban-initial.png)

### 4.2. Пример перемещения задачи
Продемонстрирован процесс работы с задачей №1 "Разработать UML диаграммы":

1. **Начало работы:** задача перемещена из `Ready` в `In progress`
2. **Завершение:** задача перемещена из `In progress` в `In review`
3. **Принятие:** после проверки задача перемещена в `Done`

![Перемещение задачи между колонками](https://raw.githubusercontent.com/fpmi-tpmp2026/tpmp-gr12b-lab4-namealteam/main/screenshots/task-move.png)

### 4.3. Завершенная задача
Задача №1 успешно завершена и находится в колонке **Done**.

![Задача в Done](https://raw.githubusercontent.com/fpmi-tpmp2026/tpmp-gr12b-lab4-namealteam/main/screenshots/task-in-done.png)

---

## 5. Участники проекта

В проект добавлен напарник с правами **Write**.

![Collaborators в проекте](https://raw.githubusercontent.com/fpmi-tpmp2026/tpmp-gr12b-lab4-namealteam/main/screenshots/project-collaborators.png)

---

## 6. Выводы

Задание 2 выполнено в полном объеме:
- ✅ Создан проект типа Kanban
- ✅ Добавлены колонки, соответствующие требованиям
- ✅ Созданы и распределены 16 задач
- ✅ Назначены ответственные и метки
- ✅ Продемонстрирован процесс работы с задачами
- ✅ Проект используется для управления командой

---

## Приложение: Скриншоты

| № | Описание | Ссылка |
|---|----------|--------|
| 1 | Выбор шаблона Kanban | ![Выбор шаблона Kanban](https://raw.githubusercontent.com/fpmi-tpmp2026/tpmp-gr12b-lab4-namealteam/main/screenshots/kanban-template.png) |
| 2 | Колонки проекта | ![Колонки проекта](https://raw.githubusercontent.com/fpmi-tpmp2026/tpmp-gr12b-lab4-namealteam/main/screenshots/kanban-columns.png) |
| 3 | Список меток | ![Список меток](https://raw.githubusercontent.com/fpmi-tpmp2026/tpmp-gr12b-lab4-namealteam/main/screenshots/labels-list.png) |
| 4 | Список всех Issues | ![Список всех Issues](https://raw.githubusercontent.com/fpmi-tpmp2026/tpmp-gr12b-lab4-namealteam/main/screenshots/all-issues-list.png) |
| 5 | Начальное состояние доски | ![Начальное состояние доски](https://raw.githubusercontent.com/fpmi-tpmp2026/tpmp-gr12b-lab4-namealteam/main/screenshots/kanban-initial.png) |
| 6 | Перемещение задачи | ![Перемещение задачи](https://raw.githubusercontent.com/fpmi-tpmp2026/tpmp-gr12b-lab4-namealteam/main/screenshots/task-move.png) |
| 7 | Задача в Done | ![Задача в Done](https://raw.githubusercontent.com/fpmi-tpmp2026/tpmp-gr12b-lab4-namealteam/main/screenshots/task-in-done.png) |
| 8 | Collaborators в проекте | ![Collaborators в проекте](https://raw.githubusercontent.com/fpmi-tpmp2026/tpmp-gr12b-lab4-namealteam/main/screenshots/project-collaborators.png) |