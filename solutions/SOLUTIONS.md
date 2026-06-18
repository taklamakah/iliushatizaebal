# Шпаргалка (ответы)

Сначала пробуй сам. Подсматривай только при заминке.

## 01 — Основы
```sh
git status
echo "my notes" > playground/notes.txt
git add playground/notes.txt
git commit -m "add notes"
git diff                  # рабочая дир vs индекс
git diff --staged         # индекс vs последний коммит
git log --oneline
```

## 02 — Ветки
```sh
git branch
git switch -c feature/hello
git add playground/hello.txt && git commit -m "add hello"
git switch main
git branch feature/temp && git branch -d feature/temp
git branch -m old-name new-name
```

## 03 — Merge
```sh
git switch -c feature/merge-me
# ...изменения, коммит...
git switch main && git merge feature/merge-me      # fast-forward
git merge --no-ff feature/merge-me                 # принудительный merge-коммит
```

## 04 — Конфликты
```sh
git switch conflict/a
git merge conflict/b          # CONFLICT
git status                    # покажет config.txt
# вручную правишь файл, убираешь маркеры
git add playground/config.txt
git commit                    # завершить merge
# или отменить:
git merge --abort
```

## 05 — Rebase
```sh
git switch feature/rebase-me
git rebase main
git rebase -i HEAD~3          # squash / reword
git rebase --continue
git rebase --abort
```

## 06 — Stash
```sh
git stash push -m "wip"
git stash list
git stash pop
git stash apply stash@{1}
git stash -u                 # включая untracked
git stash drop
```

## 07 — Undo
```sh
git revert <hash>
git reset --soft HEAD~1      # коммит откат, изменения в индексе
git reset --mixed HEAD~1     # + индекс очищен (по умолчанию)
git reset --hard HEAD~1      # ОПАСНО: стирает изменения
git reflog                   # найти потерянный коммит
git reset --hard <hash-из-reflog>
```

## 08 — Tags
```sh
git tag v0.1
git tag -a v1.0 -m "release 1.0"
git tag
git show v1.0
git tag v0.0 <старый-хеш>
git tag -d v0.1
```

## 09 — Remote / push
```sh
git init --bare $env:TEMP\remote-practice.git
git remote add origin $env:TEMP\remote-practice.git
git push -u origin main
git push origin feature/hello
git fetch                    # тянет, НЕ сливает
git pull                     # fetch + merge
git push origin --delete feature/hello
git push --tags
git push --force-with-lease  # безопаснее --force
```
