# Idea → Spec Trio

**Три скилла Claude Code, которые превращают идею в техническое задание за 20–30 минут.**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-blue)](https://code.claude.com)

---

## Проблема

Ты садишься делать фичу. Говоришь Claude: «Добавь дашборд». Он пишет код. Через час выясняется, что дашборд не тот, стек не тот, требования поняты неправильно. Час потерян.

**Решение:** сначала 20 минут диалога — потом Claude пишет именно то, что нужно.

Это и делают три скилла ниже.

---

## Три скилла

| Скилл | Кто ты сейчас | За что отвечает | Выход |
|-------|--------------|-----------------|-------|
| [/project-manager](docs/03-project-manager.md) | У тебя идея, ты не знаешь как её сформулировать | WHAT + WHY. Никогда HOW. | Requirements doc с User Stories, MVP, Acceptance Criteria |
| [/interview-me](docs/04-interview-me.md) | Есть проект, добавляешь крупную фичу | HOW. Читает код. Блокирует на security-проблемах. | Production spec + Decisions Log |
| [superpowers:brainstorming](docs/02-brainstorming.md) | Задача понятна, нужна архитектура | Компоненты, data flow, trade-offs | Design-doc → writing-plans |

---

## Быстрый старт

### Установить все три

```bash
# 1. /interview-me (MIT)
git clone --depth 1 https://github.com/Sorbh/interview-me ~/.claude/skills/interview-me
mv ~/.claude/skills/interview-me/interview-me/SKILL.md ~/.claude/skills/interview-me/
mv ~/.claude/skills/interview-me/interview-me/STYLE_PRESETS.md ~/.claude/skills/interview-me/
rmdir ~/.claude/skills/interview-me/interview-me

# 2. /project-manager (TiuTalk)
mkdir -p ~/.claude/skills/project-manager
curl -sL "https://gist.githubusercontent.com/TiuTalk/51bcb67545469bb7deaf1655b86ef2ef/raw" \
  -o ~/.claude/skills/project-manager/SKILL.md

# 3. superpowers:brainstorming — устанавливается через superpowers plugin
# Инструкции: https://code.claude.com/docs/en/skills
```

Подробнее → [Установка шаг за шагом](docs/07-installation.md)

### Использовать

```
# Расплывчатая идея → бизнес-ТЗ
/project-manager Хочу дашборд для YouTube-канала: видеть статус роликов, конспекты, метрики.

# Фича в существующий код → production spec
/interview-me Хочу добавить авто-закупку у нового поставщика в систему.

# Понятная задача → design-doc
[в Plan Mode: Shift+Tab]
Разберём архитектуру новой системы уведомлений. Запусти brainstorming.
```

---

## Как они работают вместе

```
Идея в голове
    │
    ▼
┌──────────────────────────────────────────┐
│ /project-manager                         │
│ Задаёт вопросы: WHAT? WHY? WHO? WHEN?   │
│ Выход: requirements.md                   │
└────────────────┬─────────────────────────┘
                 │ для крупных задач
                 ▼
┌──────────────────────────────────────────┐
│ /interview-me requirements.md            │
│ Читает код → интервью → HOW + Security  │
│ Выход: spec.md + Decisions Log           │
└────────────────┬─────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────┐
│ superpowers:brainstorming                │
│ Архитектура, компоненты, data flow       │
│ Выход: design-doc → writing-plans        │
└──────────────────────────────────────────┘
```

[Полный гайд по совместному использованию →](docs/06-combined-flow.md)

---

## Когда что брать

| Ситуация | Скилл |
|---------|-------|
| «Не знаю как сформулировать» / клиентский бриф | **/project-manager** |
| Фича в существующий проект с кодом | **/interview-me** |
| Задача понятна, нужен дизайн-документ | **brainstorming** |
| Микрозадача, 1-2 файла | Сразу к коду / brainstorming |

---

## Примеры реальных прогонов

- [Пример 1: /project-manager — дашборд для YouTube-канала](examples/example-01-pm-dashboard.md)
- [Пример 2: /interview-me — новый поставщик в систему закупок](examples/example-02-im-supplier.md)
- [Пример 3: brainstorming — система уведомлений](examples/example-03-bs-notifications.md)
- [Пример 4: полная цепочка PM → IM → brainstorming](examples/example-04-combined.md)

---

## Документация

- [Зачем это нужно](docs/01-zachem.md)
- [superpowers:brainstorming — полное описание](docs/02-brainstorming.md)
- [/project-manager — полное описание](docs/03-project-manager.md)
- [/interview-me — полное описание](docs/04-interview-me.md)
- [Сравнение по 15 осям](docs/05-comparison.md)
- [Совместное использование (Combined Flow)](docs/06-combined-flow.md)
- [Установка шаг за шагом](docs/07-installation.md)
- [FAQ](docs/08-faq.md)

---

## Откуда это взялось

Подборка появилась после разбора видео [«Создатель Claude Code раскрыл систему, которая экономит часы работы»](https://youtu.be/fEGwyt39ayg) (Дмитрий Ледовских, 2026-04-23). Дмитрий показал «Discovery Interview skill» — скилл для превращения идеи в ТЗ через структурированный диалог. Мы нашли его публичные аналоги, сравнили, установили и упаковали для удобства.

---

## Атрибуция

- `/interview-me` — [Sorbh](https://github.com/Sorbh/interview-me), MIT License
- `/project-manager` — [TiuTalk](https://gist.github.com/TiuTalk/51bcb67545469bb7deaf1655b86ef2ef)
- `superpowers:brainstorming` — superpowers-dev (Anthropic ecosystem)

Подробнее → [attributions/LICENSES.md](attributions/LICENSES.md)

---

<sub>Собрано в рамках изучения Claude Code skills. Если нашёл баг или хочешь добавить скилл — открывай Issue.</sub>
