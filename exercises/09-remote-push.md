# 09 — Удалённые репозитории и push

Цель: тренировать push/pull/fetch без порчи реального удалённого репо.

## Локальный «фейковый» remote (безопасно)

Создай голый репозиторий локально и используй как remote:

```sh
git init --bare /tmp/remote-practice.git        # Linux/Mac
git init --bare $env:TEMP\remote-practice.git   # PowerShell
```

## Задания

1. Добавь remote с именем `origin`, указывающий на bare-репо.
2. Запушь `main` с установкой upstream (`-u`).
3. Создай ветку, запушь её в remote.
4. `git fetch` против `git pull` — в чём разница.
5. Удали ветку в remote: `git push origin --delete <branch>`.
6. Запушь теги: `git push --tags`.
7. (Осознанно) force-push после rebase: `git push --force-with-lease` — почему `with-lease` безопаснее `--force`.

## ВНИМАНИЕ

`git push --force` может затереть чужие коммиты в общей ветке. Используй `--force-with-lease`
и только на своих ветках. На реальный shared remote не пушь force без согласования.

## Команды-кандидаты

`git remote add`, `git remote -v`, `git push -u origin main`, `git fetch`, `git pull`, `git push origin --delete`, `git push --tags`, `git push --force-with-lease`
