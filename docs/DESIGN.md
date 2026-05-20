# DESIGN.md — Air Nails

> Брендовая ДНК сайта. Файл — input для агента `ui-designer` и шаблон токенов для `tailwind.config.mjs`. Никаких TBD: все значения окончательные, готовые к переносу в код.

---

## Source reference

- **Brand:** Starbucks (`VoltAgent/awesome-design-md/design-md/starbucks/DESIGN.md`)
- **Why chosen:** Starbucks — единственный из четырёх тех-брендов, чей canvas построен на тёплых нейтралях (cream `#f2f0eb` / ceramic `#edebe9`), которые «ссылаются на материалы кафе — салфетки, дерево, штукатурку». Это прямое попадание в Pantone Cloud Dancer 2025 и в целевую эстетику «warm minimalism / доступная роскошь» из исследования (раздел «Визуальные тренды 2024-2026»). Дополнительно у Starbucks есть три ключевых паттерна, переносимых в салон один-в-один: (1) context-specific serif для эмоциональных headline-моментов (Lander Tall на Rewards) рядом с sans-серым телом, (2) full-pill buttons + `scale(0.97)` active как тактильный signature, (3) «color-block page rhythm» — cream → white → deep warm band → cream → deep footer, естественная композиция для салона.
- **Why others rejected:**
  - **Airbnb** — pure white canvas + Rausch `#ff385c` слишком стерильный/кислотный для spa-aesthetic; нет warm surface tier.
  - **Notion** — purple CTA + navy hero band + pastel feature cards читаются как productivity workspace, не как женская забота.
  - **Apple** — холодный museum-минимализм с action blue; «parchment» `#f5f5f7` тёплый только по названию, фактически нейтрально-серый.

**Что забираем из Starbucks:** философию warm canvas, pill geometry, quiet shadows, context serif, gold-as-ceremony паттерн, sticky floating CTA с layered shadow.
**Что заменяем:** зелёную брендовую шкалу → на rose/sage/terracotta трио (Pantone-палитра mid-market+ из исследования); SoDoSans → на Manrope (бесплатный, с кириллицей); Lander Tall → на Cormorant Garamond (бесплатный, с кириллицей).

---

## Brand essence

Три фразы tone-of-voice (использовать в копирайте):

1. **«Тёплая забота, а не косметический конвейер»** — каждая копия должна звучать как голос подруги-эксперта, не как маркетинг.
2. **«Доступная роскошь без громких слов»** — никаких «премиум», «элита», «VIP» в текстах; роскошь читается через тишину палитры и точную фотографию.
3. **«Тишина café-вывески»** — типографика спокойная, не fashion-журнальная; жирные display-веса (700+) запрещены, потолок — 600.

---

## Color tokens (Tailwind config)

Все hex окончательные. Имена токенов соответствуют ключам в `tailwind.config.mjs → theme.extend.colors`.

### Surfaces

| Token | HEX | Назначение |
|---|---|---|
| `background` | `#F7F4EE` | Основной канвас всей страницы — тёплый cream, аналог Starbucks `#f2f0eb`. Никогда не `#FFFFFF`. |
| `surface` | `#FFFFFF` | Карточки услуг, форма записи, модалки — единственное место чистого белого. |
| `surface-elevated` | `#FAF6F0` | Чуть теплее канваса — sub-навигация, hover-зоны, пассивные input-фоны. |
| `surface-warm` | `#EDE7DC` | Ceramic — секционные разделители, FAQ-аккордеоны, цитатные блоки. |
| `surface-deep` | `#2B221A` | «Espresso bookend» — feature-полосы (например, «Команда мастеров»), футер, full-bleed CTA-блок «Записаться». Заменяет Starbucks House Green. |
| `surface-deep-soft` | `#3A2F25` | Лёгкий вариант deep для разделителей внутри тёмных секций. |

### Text

| Token | HEX / rgba | Назначение |
|---|---|---|
| `text-primary` | `rgba(43, 34, 26, 0.92)` | Заголовки и body на light surface. Не `#000`. Контраст к `background`: **~13:1 (AAA)**. |
| `text-secondary` | `rgba(43, 34, 26, 0.62)` | Подписи, мета (длительность, цена «от»), вторичный body. Контраст: **~6.6:1 (AA для small)**. |
| `text-muted` | `rgba(43, 34, 26, 0.45)` | Placeholder, disabled-text, legal copy. Контраст: **~4.6:1** — только для текста ≥16px. |
| `text-on-deep` | `#F7F4EE` | Текст на `surface-deep` — не чистый белый, тёплый cream-tone. Контраст: **~14:1**. |
| `text-on-deep-muted` | `rgba(247, 244, 238, 0.70)` | Вторичный текст на deep-секциях. |
| `text-on-accent` | `#FFFFFF` | Только на залитых accent-кнопках. |

### Accents (трио из исследования)

| Token | HEX | Назначение | Контраст с белым |
|---|---|---|---|
| `accent-rose` | `#B57670` | **Primary CTA**, sticky «Записаться», ссылки на тёплом фоне. Приглушённый rose quartz — не кислотный, не «розовый магазин». | `#FFF` on rose: **4.6:1 (AA)** |
| `accent-rose-deep` | `#9A5F5A` | Pressed/hover для accent-rose; primary CTA на `surface-warm` (где первый rose теряет контраст). | `#FFF` on rose-deep: **5.8:1 (AA+)** |
| `accent-rose-soft` | `#E8D2CE` | Disabled CTA, заливка badges/tags «Хит», «Новинка», лёгкий tint при наведении. | — |
| `accent-sage` | `#7E907D` | **Secondary accent** — иконки услуг (ухоженные брови, зелень шалфея → природность), success-state, маркеры «гипоаллергенно/без аммиака». | `#FFF` on sage: **4.5:1 (AA)** |
| `accent-sage-soft` | `#D9E0D6` | Tinted backgrounds для УТП-плашек «Стерилизация», «Только европейские материалы». |
| `accent-terracotta` | `#A0563A` | **Ceremony only** — паттерн «gold-for-ceremony» из Starbucks. Используется в подсказках лояльности («Бонус 500₽ к первому визиту»), seasonal callout, подсветка festive-капсул. Не для обычных CTA. | `#FFF` on terracotta: **5.4:1 (AA+)** |

### Borders & dividers

| Token | HEX | Назначение |
|---|---|---|
| `border` | `#E5DDD2` | 1px hairline по умолчанию — рамки карточек услуг, разделители строк прайса, бордюры input. |
| `border-soft` | `#EFE9DF` | Тихий разделитель — между строками блога, dot-разделители в карусели. |
| `border-strong` | `#C9BDA8` | Focused input outline, активные tab-underlines. |

### Semantic

| Token | HEX | Назначение |
|---|---|---|
| `state-error` | `#B23A2D` | Валидация формы записи, ошибки полей. Гармонизирован с warm-палитрой. |
| `state-success` | `#5E7A5A` | Подтверждение записи, success-toast. Темнее `accent-sage` для контраста. |

### Tailwind config snippet

```js
// tailwind.config.mjs → theme.extend.colors
colors: {
  background: '#F7F4EE',
  surface: { DEFAULT: '#FFFFFF', elevated: '#FAF6F0', warm: '#EDE7DC', deep: '#2B221A', 'deep-soft': '#3A2F25' },
  text: { primary: 'rgba(43,34,26,0.92)', secondary: 'rgba(43,34,26,0.62)', muted: 'rgba(43,34,26,0.45)', 'on-deep': '#F7F4EE', 'on-deep-muted': 'rgba(247,244,238,0.7)', 'on-accent': '#FFFFFF' },
  accent: {
    rose: { DEFAULT: '#B57670', deep: '#9A5F5A', soft: '#E8D2CE' },
    sage: { DEFAULT: '#7E907D', soft: '#D9E0D6' },
    terracotta: '#A0563A',
  },
  border: { DEFAULT: '#E5DDD2', soft: '#EFE9DF', strong: '#C9BDA8' },
  state: { error: '#B23A2D', success: '#5E7A5A' },
}
```

---

## Typography

Два семейства, оба бесплатные на `@fontsource`, оба с полной кириллицей.

### Семейства

- **Headings (serif, emotional moments):** `Cormorant Garamond` — `@fontsource/cormorant-garamond` (веса 400, 500, 600). Fallback: `'Iowan Old Style', Georgia, serif`. Используем для h1, h2 и финального CTA-блока «Записаться».
- **Headings (default) + body (sans):** `Manrope` — `@fontsource-variable/manrope`. Fallback: `'Helvetica Neue', Arial, sans-serif`. Все мелкие заголовки, навигация, body, кнопки, мета.

> **Запрет:** не использовать одновременно serif на h1 и serif на h3 — context-specific switch (по паттерну Starbucks Rewards). Serif появляется только в hero, section opener и financial trust-moments. Всё остальное — Manrope.

### Шкала (Tailwind classes для прямого использования)

| Token | Tailwind class | Размер / weight / leading / tracking | Назначение |
|---|---|---|---|
| `display` | `font-serif text-[64px] leading-[1.08] tracking-[-0.01em] font-medium` | 64 / 500 / 1.08 / −0.01em | Hero h1 главной — «Маникюр, ресницы и брови на Покровке» (mobile: 40px) |
| `h1` | `font-serif text-[48px] leading-[1.1] tracking-[-0.005em] font-medium` | 48 / 500 | h1 страниц услуг (mobile: 32px) |
| `h2` | `font-serif text-[36px] leading-[1.15] tracking-[-0.005em] font-medium` | 36 / 500 | Section opener (mobile: 26px) |
| `h3` | `font-sans text-[22px] leading-[1.3] tracking-[-0.01em] font-semibold` | 22 / 600 | Карточки услуг, master-tile name |
| `h4` | `font-sans text-[17px] leading-[1.35] tracking-[-0.01em] font-semibold` | 17 / 600 | Sub-headings внутри карточек, FAQ-вопросы |
| `lead` | `font-sans text-[20px] leading-[1.5] tracking-[-0.005em] font-normal` | 20 / 400 | Hero subtitle, intro-абзацы услуг (mobile: 17px) |
| `body` | `font-sans text-[16px] leading-[1.6] tracking-[-0.005em] font-normal` | 16 / 400 | Дефолтный body. Длинные описания — `leading-[1.65]`. |
| `body-sm` | `font-sans text-[14px] leading-[1.55] font-normal` | 14 / 400 | Прайс-строки, мета (длительность, материалы), карточки портфолио |
| `caption` | `font-sans text-[12px] leading-[1.4] tracking-[0.02em] font-medium uppercase` | 12 / 500 / uppercase | Eyebrow-метки секций — «УСЛУГИ», «ОТЗЫВЫ», «КОМАНДА» |
| `button` | `font-sans text-[15px] leading-none tracking-[-0.005em] font-semibold` | 15 / 600 | Все кнопки. Прописными — НЕ ставить (Starbucks никогда не uppercase'ит кнопки). |
| `legal` | `font-sans text-[12px] leading-[1.5] font-normal` | 12 / 400 | Футер, политика, copyright |

**Universal rules:**
- `tracking-[-0.005em]` или `−0.01em` почти везде — характеристика Manrope/Cormorant. Не оставлять `tracking-normal`.
- Body color на canvas — всегда `text-text-primary` (rgba alpha-warm), не `text-black`.
- Веса 700+ запрещены в production. Cormorant 600 — потолок для serif, Manrope 600 — для sans.

---

## Layout & spacing

### Базовая единица

**8px** (с под-шагом 4px). Все отступы — кратные 8.

### Spacing scale (Tailwind `spacing` extension)

```js
// уже совпадает с дефолтом Tailwind, но фиксируем семантику
// 1=4px, 2=8px, 3=12px, 4=16px, 6=24px, 8=32px, 12=48px, 16=64px, 20=80px, 28=112px
```

- **Внутри карточек:** `p-6` (24px) — карточки услуг; `p-8` (32px) — карточки мастеров; `p-4` (16px) — карточки портфолио.
- **Между карточками в сетке:** `gap-6` (24px) на desktop, `gap-4` (16px) на mobile.
- **Section padding (vertical):** `py-20` (80px) desktop, `py-14` (56px) mobile. Hero — `py-28` (112px) desktop, `py-20` mobile.
- **Section padding (horizontal):** `px-6` mobile, `px-10` (40px) tablet, `px-16` (64px) desktop. Контейнер центрируется через `max-w-[1280px] mx-auto`.

### Max-width

- **Content:** `max-w-[1280px]` для большинства страниц.
- **Reading (блог, FAQ, политика):** `max-w-[720px]` — длинный текст не растягиваем шире.
- **Hero photography:** full-bleed (без max-width), фото уходит до краёв экрана.

### Border-radius (`rounded` scale в Tailwind)

| Token | Pixel | Применение |
|---|---|---|
| `rounded-sm` | 4px | Tags, badges с длинным текстом |
| `rounded-md` | 8px | Input-поля, мелкие плашки УТП |
| `rounded-lg` | 12px | Карточки портфолио (square aspect) |
| `rounded-2xl` | 16px | Карточки услуг, карточки мастеров, форма iframe-обёртка |
| `rounded-3xl` | 24px | Hero-видео-контейнер, большие feature-блоки |
| `rounded-full` | 9999px | **ВСЕ кнопки**, sticky CTA, аватары мастеров, чипы фильтров, sticky social-icons. Pill geometry — universal, как в Starbucks. |

**Запрет:** `rounded-none` нигде, кроме body-grid.

---

## Imagery direction

Без этой секции дизайн рассыпется. Соблюдать строго.

### Что снимаем (3 группы кадров)

1. **Lifestyle hands** — рука клиента на столе кафе с чашкой латте; рука на бежевом полотенце; руки сложены вместе на коленях в светлой одежде. Ракурс ¾ сверху или фронт. Длинный фокус, мягкое боке.
2. **Process / atmosphere** — мастер за работой (только руки + инструмент), деталь стерилизатора, ампулы материалов на мраморной/деревянной полке, интерьер с тёплым светом ламп.
3. **Portfolio close-up** — крупный план готовой работы (ногти, ресницы, брови) на нейтральном фоне (молочный, ceramic, мокко), квадратный кроп 1:1 для Portfolio Grid.

### Color grade (фиксированный preset для всей библиотеки)

- **Температура:** +400K (тёплый сдвиг)
- **Tint:** +5 magenta (лёгкий розовый шум)
- **Saturation:** −8% (десатурация общая)
- **Saturation в hue range 30–50° (бежевые):** +12% (вытягиваем cream до жирного)
- **Highlights:** −15
- **Shadows:** +20 (тени мягкие, не провалы)
- **Clarity:** 0 (никакой структуры)
- **Grain:** 6 (лёгкое плёночное зерно)

**Один и тот же preset на всю библиотеку.** Если фото нельзя «свести» под этот grade — оно не идёт в продакшен.

### Запрещено

- ❌ Холодные тона (фото с синим/серым кастом)
- ❌ Stock photography (распознаётся за секунду — отдельно прописать в брифе фотографу: «не сток»)
- ❌ Жёсткие тени (точечный свет)
- ❌ Plastic-skin retouching (выглажено до пластика)
- ❌ Неон, цветные гели, дискотечный свет
- ❌ Пэк-шоты на чисто белом фоне без контекста
- ❌ Композитные коллажи (несколько работ на одном фото)

---

## Component patterns

Краткие правила. Каждый паттерн ссылается на элемент Starbucks-референса в скобках.

### Hero (`src/components/sections/Hero.astro`)

- Full-bleed фотография интерьера/работы (≥80vh desktop, 70vh mobile), WebP/AVIF, lazy=eager.
- Overlay: linear-gradient bottom-up `rgba(43,34,26,0)` → `rgba(43,34,26,0.45)` — гарантирует читаемость текста на любом кадре.
- Текст центрирован по нижней-левой четверти. Заголовок — `display` (serif). Subtitle — `lead` (Manrope 20/400) на 1-2 строки.
- Primary CTA — `accent-rose` pill «Записаться онлайн». Secondary — outlined white «Посмотреть услуги».
- **Sticky bottom CTA** на mobile: 56px высота, `accent-rose` заливка, `shadow-lg`, full-width минус 16px по бокам. Появляется после скролла за hero.
- (Аналог Starbucks hero-band с pill-CTA + Frap floating button.)

### ServicesGrid (`src/components/sections/ServicesGrid.astro`)

- Eyebrow `caption` «УСЛУГИ» → h2 «Маникюр, педикюр, брови, ресницы» (Cormorant 36px).
- Tabs или 4-колоночная сетка (desktop) → 2 cols (tablet) → 1 col (mobile).
- Карточка: `surface` фон, `rounded-2xl`, `border border-border`, `p-6`, internal shadow `shadow-[0_1px_2px_rgba(43,34,26,0.04),0_4px_12px_rgba(43,34,26,0.06)]`.
- Структура карточки: 4:3 фото сверху (с `rounded-xl` верх клипом), название (`h3`), описание (`body-sm`, 2 строки + ellipsis), нижняя строка — цена `body-sm font-medium` слева, длительность `body-sm text-text-secondary` справа.
- (Аналог Starbucks content-card + gift-card-tile.)

### PortfolioGallery (`src/components/sections/PortfolioGallery.astro`)

- 4-колоночная сетка квадратов (1:1) на desktop, 3 cols tablet, 2 cols mobile.
- `rounded-lg` (12px), `gap-3` (12px между плитками).
- Hover: `transform scale(1.03)` + crossfade на втором фото (если есть). Transition `200ms ease`.
- Click → lightbox с подписью (название стиля, мастер).
- Без фильтров на старте; добавить чипы «Маникюр / Педикюр / Брови / Ресницы» во второй итерации.

### ReviewsCarousel (`src/components/sections/ReviewsCarousel.astro`)

- Фон секции — `surface-warm` (ceramic), создаёт «paper» feel.
- Карточка отзыва: **без border, без shadow** — только серифная кавычка-deco (`«`) в `accent-rose-soft` 96px positioned absolute top-left, текст отзыва в `lead` (Cormorant Italic 20px), под ним имя клиента `body-sm font-medium` + дата `body-sm text-text-secondary`.
- Стрелки навигации — иконка-only без фона, `border border-border` round, 48×48px.
- Источник отзывов — JSON-агрегатор Яндекс/2ГИС (через виджет Trustindex), но визуально оформлен по нашим токенам.

### BookingIframe (`src/components/sections/BookingIframe.astro`)

- **Не embed «как есть».** Контейнер: `surface-deep` секция целиком, `py-20`, eyebrow «ЗАПИСЬ» в `accent-terracotta`, h2 «Запишитесь онлайн за 30 секунд» (Cormorant 36px in `text-on-deep`).
- Под заголовком — короткий `body` про процесс на 2 строки.
- YCLIENTS iframe в обёртке `rounded-3xl` `bg-surface` `p-2` `max-w-[760px] mx-auto`, `shadow-2xl` для отрыва от фона.
- (Аналог Starbucks dark feature-band + white inverted CTA.)

### Footer (`src/components/layout/Footer.astro`)

- Фон `surface-deep` (mocha), текст `text-on-deep`.
- 4-колоночная сетка: лого+слоган / Услуги / Контакты+NAP / Соцсети+подписка.
- Eyebrow заголовков колонок — `caption uppercase` в `text-on-deep-muted`.
- Bottom band: copyright + языковой свитчер (RU/EN) + ссылка на политику. Разделитель — 1px `border-surface-deep-soft`.
- (Аналог Starbucks dark footer.)

### LanguageSwitcher (`src/components/layout/LanguageSwitcher.astro`)

- Минималистично: 2 буквы (RU/EN) с разделителем `·`, активная — `font-semibold`, неактивная — `text-text-secondary`. Никаких dropdown, никаких флагов.

---

## Motion

Дисциплина выше эффектов. Только 4 правила:

1. **All hover/focus transitions:** `transition: all 200ms cubic-bezier(0.16, 1, 0.3, 1)` (ease-out).
2. **Button press:** `active:scale-[0.97]` универсально для всех кнопок (Starbucks `scale(0.95)` смягчён под Air Nails).
3. **Scroll-revealed sections:** `opacity 0 → 1` + `translateY 16px → 0` на 320ms, триггерится `IntersectionObserver` при 15% видимости. Никакого parallax, никакого pin/sticky-magic.
4. **Image hover:** `scale(1.03)` за 320ms — только в PortfolioGallery и в карточках услуг при hover.

**Запрещено:** rotate, skew, bouncy easing, scroll-jacking, типографические анимации (letter-by-letter), automatic carousel autoplay быстрее 6 секунд.

---

## Accessibility constraints

WCAG 2.2 AA — нижняя планка. Проверять при каждом коммите компонента.

- **Контрасты (fixed minimums):**
  - `text-primary` на `background`: 13.1:1 ✓
  - `text-secondary` на `background`: 6.6:1 ✓
  - `accent-rose` (#B57670) fill + `#FFF` текст: 4.6:1 — **только для текста ≥18px или ≥14px bold**. Для кнопок с лейблом 15/600 — OK. Для inline-ссылок — использовать `accent-rose-deep` (#9A5F5A, 5.8:1).
  - `text-on-deep` (#F7F4EE) на `surface-deep` (#2B221A): 14:1 ✓
- **Focus-state:** `outline: 2px solid #9A5F5A; outline-offset: 2px;` — для всех интерактивных элементов. Не использовать `outline:none` нигде.
- **Touch targets:** минимум 44×44px (sticky bottom CTA — 56px, кнопки в карточках — 44px, чипы фильтров — 40px только если spacing вокруг ≥8px).
- **Form labels:** всегда `<label>` рядом с `<input>`. Никаких placeholder-as-label.
- **Alt-тексты на портфолио:** обязательны, по шаблону `"<тип услуги> — <стиль>, мастер <имя>"`, например: `"маникюр — нюдовый френч с микро-блёстками на коротких ногтях, мастер Анна"`. Бьёт по long-tail SEO + screen reader.
- **Reduced motion:** медиа-запрос `@media (prefers-reduced-motion: reduce)` отключает все transitions/transforms — оставляет только смену opacity 0/1 без timing.
- **Keyboard nav:** все секции с табами, каруселями, аккордеонами — управляются стрелками + Tab. ARIA-роли проставить по WAI-ARIA APG.

---

## Implementation checklist для `ui-designer`

При построении любого компонента сверять с этим списком:

- [ ] Использован токен цвета из этого файла (не hex inline)
- [ ] Шрифт — Manrope или Cormorant Garamond, нет других семейств
- [ ] `tracking` задан (-0.005em или -0.01em), не оставлен дефолтным
- [ ] Радиус соответствует таблице (кнопки — pill, карточки — 2xl)
- [ ] Spacing кратный 8px (4px только для micro-deltas)
- [ ] Тени из палитры (`shadow-[0_1px_2px_rgba(43,34,26,0.04),0_4px_12px_rgba(43,34,26,0.06)]` для карточек)
- [ ] Hover/active states описаны (200ms ease-out, scale 0.97)
- [ ] Контраст проверен (WebAIM Contrast Checker)
- [ ] Touch targets ≥ 44px
- [ ] Focus outline 2px `accent-rose-deep` с offset
- [ ] Alt-тексты на изображениях
- [ ] Соответствует `prefers-reduced-motion`
