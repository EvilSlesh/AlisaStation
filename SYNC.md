# Синк с апстримом newfpv/YaJarvis — шпаргалка

## Структура репозитория
- `main` — чистое зеркало апстрима. Своих коммитов здесь НЕ бывает.
- `station` — твои патчи ядра поверх `main`. Все правки living здесь.
- `base-<short>` — тег, помечающий точку апстрима, на которой сидят патчи
  (создан: `base-6e88ee9`). При каждом синке создаётся новый тег.
- `rerere.enabled=true` + `rerere.autoupdate=true` (глобально) — git запоминает
  разрешения конфликтов и применяет их сам при повторных синках.
- Апстрим тегирует релизы (`v0.9.x … v0.11.8`) — можно ориентироваться по ним.

## Процедура синка (когда апстрим выкатил обновление)
```bash
# 0. запомнить старую базу
OLD=$(git rev-parse --short main)

# 1. поднять зеркало
git fetch upstream
git checkout main
git reset --hard upstream/main
git push origin main          # обновить зеркало в своём форке

# 2. перенести патчи на новый base
git checkout station
git rebase --onto upstream/main "base-$OLD" station
#   конфликты: правил → git add → git rebase --continue
#   rerere сам предложит знакомые разрешения

# 3. пометить новую базу
NEW=$(git rev-parse --short upstream/main)
git tag "base-$NEW"

# 4. проверить, что серия патчей цела
git log --oneline upstream/main..station

# 5. отправить в свой форк (история переписана → force-with-lease)
git push origin station --force-with-lease
git push origin "base-$NEW"
```

## Альтернатива: patch-series (ядровый стиль, если rebase достало)
```bash
git format-patch "base-$OLD"..station -o ../series/
git checkout station
git reset --hard upstream/main
git am -3 ../series/*.patch      # 3-way apply; конфликты: am --resolve / --continue
```

## Правила игры
-_patчи только в `station`; в `main` — только merge/ff апстрима.
- перед синком: `git status` чист, все правки закоммичены в `station`.
- после синка: `git range-diff "base-$OLD"..station@{1} HEAD` если хочется
  парanoi по переносу каждого патча (station@{1} = состояние до rebase).
- случайный коммит в `main`? унести: `git rebase --onto station main~1 main`…
  проще: cherry-pick в station и reset --hard origin/main.