# 03 — Слияние (merge)

Цель: понять fast-forward и обычный merge-коммит.

## Задания

1. С `main` создай ветку `feature/merge-me`, добавь строку в `playground/app.txt`, закоммить.
2. Вернись на `main`, слей `feature/merge-me`. Это будет fast-forward.
3. Создай две ветки от одной точки, в каждой поменяй РАЗНЫЕ файлы.
4. Слей обе в `main` — вторая даст merge-коммит (не ff).
5. Принудительно сделай merge-коммит даже при ff: `--no-ff`.

## Проверь себя

- Когда merge делает fast-forward, а когда создаёт merge-коммит?
- Зачем нужен `--no-ff`?

## Команды-кандидаты

`git merge`, `git merge --no-ff`, `git log --graph --oneline --all`
