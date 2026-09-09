# Как установить скилл в Cursor

Скилл **KUtext** учит агента писать тексты сайта, интерфейса, писем и уведомлений в тоне Kukuruku.

Нужен Cursor **2.4** или новее.

## 1. Скачай скилл

**Свежая версия** — с главной репозитория: [github.com/emak-bit/KUtext](https://github.com/emak-bit/KUtext) → **Code → Download ZIP**.

**Конкретная версия** (чтобы откатиться) — на странице [Releases](https://github.com/emak-bit/KUtext/releases): скачай `KUtext-vX.Y.Z.zip`. В архиве сразу папка скилла.

Если клонируешь через терминал:

```bash
git clone https://github.com/emak-bit/KUtext.git
```

Скилл лежит в `.cursor/skills/KUtext/`.

## 2. Положи папку в Cursor

Выбери один вариант.

**Для всех проектов** — скопируй папку сюда:

- Mac: `~/.cursor/skills/KUtext/`
- Windows: `%USERPROFILE%\.cursor\skills\KUtext\`

**Только для текущего проекта** — скопируй папку сюда:

```text
.cursor/skills/KUtext/
```

Проверь структуру. `SKILL.md` должен лежать сразу внутри папки скилла, без лишней вложенности:

```text
KUtext/
├── SKILL.md
├── voice.md
├── glossary.md
├── brand-naming.md
├── numbers.md
├── locales.md
├── channel-email.md
├── channel-notifications.md
└── examples.md
```

Перезапусти Cursor или открой новый чат.

## 3. Проверь, что скилл виден

1. Открой **Customize** в боковой панели
2. Перейди в **Skills**
3. Найди `KUtext`

Если скилла нет — чаще всего папка лежит на уровень глубже, чем нужно. Перенеси её так, чтобы `SKILL.md` был прямо внутри `KUtext`.

## 4. Как пользоваться

1. Открой **Agent** (не Ask)
2. Вызови скилл явно: в чате набери `/` и выбери `KUtext`
3. Напиши задачу: канал, экран, что должно произойти, ограничения по длине

Агент может подхватить скилл и сам, если в запросе речь про тексты сайта, кнопки, ошибки, онбординг, депозиты, выводы, бонусы, пуши или письма.

**Примеры запросов**

```text
/KUtext
Кнопка на экране вывода. Сейчас: «Осуществить вывод денежных средств». Сократи.
```

```text
/KUtext
Пуш: вывод 12 500 RUB прошёл. Нужна пара: пуш + инбокс.
```

```text
/KUtext
Тема и прехедер письма: первый депозит зачислен, 5 000 RUB.
```

## Версии

Каждая публикация — git-тег и [GitHub Release](https://github.com/emak-bit/KUtext/releases). Так можно откатиться, не копаясь в истории коммитов.

- Текущая: **v1.1.0**
- Предыдущая: [v1.0.0](https://github.com/emak-bit/KUtext/releases/tag/v1.0.0) — снимок от 21 августа 2026

**Откатиться.** На странице нужного релиза скачай `KUtext-vX.Y.Z.zip`, распакуй и замени папку `~/.cursor/skills/KUtext/`. Перезапусти Cursor.

Если репозиторий уже склонирован:

```bash
git fetch --tags
git checkout v1.0.0
```

Потом скопируй `.cursor/skills/KUtext/` в `~/.cursor/skills/KUtext/`. Чтобы снова быть на свежей версии: `git checkout main`.
