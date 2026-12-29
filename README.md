# Работа с гитом (без ИИ(клянусь))
## Что было сделано:
1. Создал папку `mkdir ~/git_lab`
2. Создал `touch .gitignore`
3. Добавил туда `*.tmp` и `secret.txt` через `nano`
4. Создал файлы `touch secret.txt` и `touch main.py` с текстом `print("v1")`
5. Убедился что через `git status`, что `secret.txt` игнорируется
6. Сделал первый коммит **[first](https://github.com/ctrl-c-enjoyer/homework/commit/0ad164b5c7536a4063c648ee7d3262b779c3970b)**
7. Создал ветку `git checkout -b exp`
8. Изменили `main.py` на `print("from exp")` и сделали коммит
```
git add .
git commit -m message
```
9. Вернулся на главную ветку
10. Изменил ту же первую строку в `main.py` на `print("from main")` и сделал коммит
11. Выполнил `git merge exp` — поймал конфликт слияния
12. Убрал строки с маркерами в `main.py`
13. Выполнил `git log --oneline --graph --all` и убедился, что ветки сошлись в merge-коммит с двумя родителями
14. Загрузил локальный репозиторий на GitHub
