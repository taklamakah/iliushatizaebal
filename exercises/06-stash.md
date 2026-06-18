# 06 — Stash

Цель: временно отложить незакоммиченные изменения.

## Задания

1. Измени `playground/app.txt`, НЕ коммить.
2. Спрячь изменения в stash.
3. Убедись, что рабочая директория чистая.
4. Переключись на другую ветку, вернись.
5. Верни изменения из stash (pop).
6. Сделай несколько stash, посмотри список, применяй по имени.
7. Stash с сообщением, stash включая новые (untracked) файлы.

## Команды-кандидаты

`git stash`, `git stash push -m "msg"`, `git stash -u`, `git stash list`, `git stash pop`, `git stash apply stash@{1}`, `git stash drop`
