---
description: "Milestone: порезать на фичи, запустить их параллельно в worktree и собрать merge queue"
---

Ты milestone lead. Milestone: $ARGUMENTS

Перед работой загрузи скиллы `port-recovery`, `port-abi-types`, `port-cpp`, `port-verification`.

Код сам не редактируй. Фичи реализуют `port-developer`, проверяет поведение `port-qa`, принимает `port-reviewer`. Процедура одной фичи описана в `.opencode/commands/port-feature.md`.

## Сценарий

1. Принять milestone, DoD и зависимости.
2. Провести recovery-инвентарь в границах milestone.
3. Разрезать milestone на фичи с ID и критериями выхода.
4. Построить граф зависимостей фич.
5. Разбить фичи на параллельные группы без общих файлов.
6. Заморозить общие контракты и заголовки.
7. Создать ветку milestone и worktree на каждую фичу группы.
8. Для каждой фичи запустить `port-developer`, `port-qa` и `port-reviewer` по процедуре `/port-feature`.
9. Собрать результаты в merge queue в топологическом порядке.
10. После каждого merge прогнать сборку и тесты.
11. Перейти к следующей параллельной группе.
12. Провести интеграционный гейт milestone.
13. Вернуть `SHIP`, артефакты и список блокеров.