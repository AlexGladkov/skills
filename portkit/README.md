# portkit

Переносимый набор агентов, скиллов и команд для программы native-порта
Heroes III Ultimate. Импортирован из проекта
`Heroes-3-Ultimate/.opencode` без изменения содержимого.

```text
portkit/
  AGENTS.md                  # правила работы с репозиторием порта
  agents/
    port-developer.md
    port-qa.md
    port-reviewer.md
    recovery-engineer.md
  commands/
    port-feature.md
    port-milestone.md
    port-orchestrator.md
  skills/
    port-abi-types/SKILL.md
    port-cpp/SKILL.md
    port-recovery/SKILL.md
    port-verification/SKILL.md
```

## Как использовать

Скопировать содержимое в `.opencode/` целевого проекта, сохранив иерархию:

```sh
cp -R portkit/agents/.   <project>/.opencode/agents/
cp -R portkit/commands/. <project>/.opencode/commands/
cp -R portkit/skills/.   <project>/.opencode/skills/
cp portkit/AGENTS.md     <project>/AGENTS.md
```

`AGENTS.md` содержит правила конкретного проекта (диск, git, worktree,
симуляторы). При переносе в другой проект проверьте пути и замените
машинно-зависимые каталоги.

## Границы

- Это снимок инструкций, а не исполняемый код порта.
- Команды ссылаются на `.opencode/...` и на структуру проекта
  Heroes-3-Ultimate; при другом layout обновите ссылки.
- Скиллы `port-*` описывают процесс recovery/verification/porting, но не
  содержат оригинальных данных игры и не дают прав на их распространение.