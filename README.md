# Git Training Playground

Учебный репозиторий для тренировки Git: коммиты, ветки, слияния, ребейз, конфликты, stash, теги, пуши.

## Структура

- `exercises/` — задания по темам (`.md` файлы)
- `playground/` — файлы-песочница для упражнений
- `solutions/SOLUTIONS.md` — шпаргалка с командами

## Порядок прохождения

1. [01 — Основы: commit](exercises/01-basics.md)
2. [02 — Ветки](exercises/02-branches.md)
3. [03 — Слияние (merge)](exercises/03-merge.md)
4. [04 — Конфликты](exercises/04-conflicts.md)
5. [05 — Rebase](exercises/05-rebase.md)
6. [06 — Stash](exercises/06-stash.md)
7. [07 — Reset / Revert](exercises/07-undo.md)
8. [08 — Теги (tags)](exercises/08-tags.md)
9. [09 — Удалённые репозитории и push](exercises/09-remote-push.md)

## Сброс прогресса

Чтобы начать заново: `git checkout main && git branch | grep -v main | xargs git branch -D`

## Подсказки

Все команды-ответы — в [solutions/SOLUTIONS.md](solutions/SOLUTIONS.md). Сначала пробуй сам.
