# CLAUDE.md

Этот файл — инструкции для Claude Code при работе в этом репозитории.

## О проекте

Многоязычный сайт салона красоты. Технический стек и архитектура описаны в [`docs/TECHNICAL_SPEC.md`](docs/TECHNICAL_SPEC.md):

- **Astro 5** — статический сайт, zero-JS by default
- **Tailwind CSS** — стили
- **Content Collections** — типизированные коллекции в Markdown/MDX
- **TypeScript** — строгая типизация
- **i18n** — RU дефолт, EN дополнительный
- **Cloudflare Pages** — хостинг

## Структура документации

- `docs/TECHNICAL_SPEC.md` — техническое описание проекта (стек, архитектура, план)
- `.github/ISSUE_TEMPLATE/` — шаблоны issues (feature, bug, task, tech-debt)
- `.github/pull_request_template.md` — шаблон PR

## Workflow: GitHub Issues-Driven Development (IDD)

Вся разработка идёт через GitHub Issues. **Ни одна строка кода не пишется без привязки к issue. Ни одна ветка не создаётся без номера задачи.**

### Цикл

```
Issue → Branch → Commits (Refs #N) → Draft PR (Closes #N) → CI → Review → Merge → Auto-close → CHANGELOG
```

### Создание issues

1. **Перед созданием** — проверь дубликаты:
   ```bash
   gh issue list --state all --search "ключевые слова"
   ```
2. **Используй шаблоны** из `.github/ISSUE_TEMPLATE/`:
   - `feature.yml` — новая функциональность
   - `bug.yml` — баг
   - `task.yml` — рефакторинг, инфра, тесты, документация
   - `tech-debt.yml` — технический долг
3. **Каждый issue содержит**:
   - Чёткий заголовок (`[type] Краткое описание`)
   - **Контекст** — зачем, какую проблему решает
   - **Acceptance Criteria** — измеримый чеклист
   - **Технические заметки** — модули, API, зависимости
   - **Edge cases** и **вне скоупа** — что НЕ делаем
   - Labels: тип + приоритет + размер
4. **Размер XL обязан** быть декомпозирован на sub-issues S–L. Каждый sub-issue = один PR.

### Issue как промпт для AI-агента

Хороший issue = хороший промпт. Минимум: User Story + Acceptance Criteria + технические заметки + ссылки на затрагиваемые файлы. Чем точнее acceptance criteria — тем меньше итераций ревью.

### Спринты (Milestones)

```bash
# Создать спринт
gh api repos/{owner}/{repo}/milestones \
  -f title="Sprint N" \
  -f due_on="YYYY-MM-DDT00:00:00Z" \
  -f description="Цели спринта"

# Привязать issue
gh issue edit {номер} --milestone "Sprint N"
```

### Naming convention для веток

Формат: `<тип>/<номер>-<краткое-описание-через-дефис>`

| Префикс     | Когда                                   |
|-------------|-----------------------------------------|
| `feat/`     | Новая функциональность                  |
| `fix/`      | Баг                                     |
| `refactor/` | Рефакторинг без изменения поведения     |
| `chore/`    | Зависимости, конфиги, рутина            |
| `docs/`     | Документация                            |
| `test/`     | Только тесты                            |
| `ci/`       | GitHub Actions, pipelines               |

Примеры: `feat/12-services-catalog`, `fix/34-iframe-mobile`, `refactor/56-extract-seo-component`.

### Conventional commits

```
<тип>(scope): краткое описание (#номер)

Опциональное тело — что и почему изменилось.

Closes #123
```

Ключевые слова автозакрытия: `Closes`, `Fixes`, `Resolves` (только в PR-описании или merge-коммите).
Ссылка без закрытия: `Refs #123`, `See #123`.

Примеры:
```
feat(services): add catalog page with category filters (#12)
fix(i18n): correct hreflang for default locale (#34)
refactor(seo): extract JSON-LD into reusable component (#56)
```

Commitlint workflow (`.github/workflows/commitlint.yml`) проверяет формат сообщений в PR и push на `main`.

### Pull Requests

- **Один PR = один issue**
- **Draft PR создаётся сразу** после первого коммита — облегчает раннюю обратную связь
- **`Closes #N`** в описании PR (не в названии)
- **PR < 400 строк** — больше дробить (workflow `pr-size.yml` предупредит автоматически)
- **≥1 approval** перед merge
- **Squash merge** по умолчанию — чистая история на main
- **Линейная история** на main (rebase, не merge-commit)

### GitHub Project board

| Колонка     | Содержимое                            | Триггер                |
|-------------|---------------------------------------|------------------------|
| Backlog     | Новые, не приоритизированные          | Issue создан           |
| Ready       | Приоритизированы, готовы к работе     | Получили label + size  |
| In Progress | Assignee назначен                     | Assignee added         |
| In Review   | PR создан                             | PR opened              |
| Done        | Merged                                | PR merged              |

### Labels

Три фиксированные группы (расширять, но не дублировать):
- **Тип**: `feature`, `enhancement`, `bug`, `tech-debt`, `refactor`, `docs`, `test`, `infra`, `ci/cd`, `chore`, `design`, `security`
- **Приоритет**: `priority: critical`, `priority: high`, `priority: medium`, `priority: low`
- **Размер**: `size: XS`, `size: S`, `size: M`, `size: L`, `size: XL`
- **Статусы**: `blocked`, `needs-discussion`, `needs-triage`, `good first issue`, `help wanted`, `duplicate`, `wontfix`

### CHANGELOG

`CHANGELOG.md` генерируется автоматически workflow `changelog.yml` через `git-cliff` на каждый push в `main`. Конфиг — `cliff.toml`.

### Что НЕ делать

- Писать код без issue
- Объединять несколько issues в один PR
- Коммитить без conventional-format и без `(#N)`
- Использовать `--no-verify` для обхода hooks
- Обсуждать задачи в чатах — вся информация остаётся в issue
- Создавать дубликаты — сначала `gh issue list --search`
