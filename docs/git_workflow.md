# Ход выполнения лабораторной работы

1. Создан локальный Git-репозиторий.
2. Добавлены основные файлы проекта.
3. Выполнен первый коммит.
4. Создана ветка для доработки функциональности.
5. Добавлены математические операции и документация.
6. Изменения объединены в ветку `main`.

## Основные команды Git
```bash
git init
git add .
git commit -m "Initial commit"
git checkout -b feature/improve-project
# внесение изменений
git add .
git commit -m "Add calculator functions and docs"
git checkout main
git merge feature/improve-project
```
