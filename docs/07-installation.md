# Установка шаг за шагом

## Требования

- Claude Code CLI установлен
- Git и curl доступны

---

## 1. /interview-me (MIT, рекомендую начать)

```bash
# Клонируем репо
git clone --depth 1 https://github.com/Sorbh/interview-me ~/.claude/skills/interview-me

# Исправляем вложенную структуру (gotcha этого репо)
mv ~/.claude/skills/interview-me/interview-me/SKILL.md ~/.claude/skills/interview-me/
mv ~/.claude/skills/interview-me/interview-me/STYLE_PRESETS.md ~/.claude/skills/interview-me/
rmdir ~/.claude/skills/interview-me/interview-me

# Проверяем
ls ~/.claude/skills/interview-me/
# Должно быть: SKILL.md  STYLE_PRESETS.md  README.md  assets/  ...
```

**Проверка:** в следующем сообщении Claude Code напиши `/interview-me тест` — скилл должен подхватиться.

---

## 2. /project-manager (TiuTalk gist)

```bash
mkdir -p ~/.claude/skills/project-manager
curl -sL \
  "https://gist.githubusercontent.com/TiuTalk/51bcb67545469bb7deaf1655b86ef2ef/raw" \
  -o ~/.claude/skills/project-manager/SKILL.md

# Проверяем
head -5 ~/.claude/skills/project-manager/SKILL.md
# Должно быть: ---  name: project-manager  ...
```

**Проверка:** напиши `/project-manager` — должен появиться в списке скиллов.

---

## 3. superpowers:brainstorming

Входит в **superpowers plugin**. Установить плагин через Claude Code:

```bash
# В терминале Claude Code или через UI:
/plugins install superpowers
```

Или через marketplace:
1. Открой Claude Code
2. `/plugins` → Browse
3. Найди `superpowers` → Install

**Проверка:** напиши `superpowers:brainstorming` или просто начни задачу с «разберём архитектуру» — скилл должен сработать.

---

## Проверить все три

После установки напиши в Claude Code:

```
Покажи список доступных skills
```

Должны быть:
- `project-manager`
- `interview-me`
- `superpowers:brainstorming` (и другие superpowers скиллы)

---

## Установка для проекта (не глобально)

Если хочешь скиллы только в одном проекте:

```bash
# Вместо ~/.claude/skills/ используй .claude/skills/ в корне проекта
mkdir -p .claude/skills/project-manager
curl -sL "..." -o .claude/skills/project-manager/SKILL.md

mkdir -p .claude/skills/interview-me
# ... (те же шаги)
```

Проектные скиллы перекрывают глобальные если имена совпадают.

---

## Возможные проблемы

| Проблема | Решение |
|----------|---------|
| `git clone` медленно | Добавь `--depth 1` — клонирует только последний коммит |
| Скилл не подхватывается | Проверь путь: должен быть `~/.claude/skills/<name>/SKILL.md` |
| `interview-me` не работает | Проверь что SKILL.md на верхнем уровне папки, не во вложенной |
| curl возвращает 404 | Gist мог переехать — проверь актуальный URL в оригинальном репо |
| superpowers не устанавливается | Нужен актуальный Claude Code — обнови через `claude update` |

---

[← Combined Flow](06-combined-flow.md) | [FAQ →](08-faq.md) | [← На главную](../README.md)
