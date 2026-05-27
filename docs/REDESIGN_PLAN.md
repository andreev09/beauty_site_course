# REDESIGN_PLAN.md — Air Nails · Главная страница

> Аудит текущего состояния + конкретный план редизайна.
> Входные данные: DESIGN.md (brand DNA), Hero.astro, ServicesGrid.astro, BookingIframe.astro.
> Не менять токены и шрифты — только работа в рамках существующего brand DNA.

---

## Часть 1. Аудит текущего состояния

### Hero.astro — что сломано

**Проблема 1: нет визуального якоря.**
Фон — CSS-градиент `from-surface-warm via-background to-surface-warm`. Это тёплый и технически корректный fallback, но он анонимный: любой сайт с `#EDE7DC` выглядит так же. DESIGN.md требует full-bleed фотографию (≥80vh desktop) с overlay-градиентом снизу вверх. Без фото теряется вся секция про «образ жизни рук» — ради которой и выбрана Starbucks-философия.

**Проблема 2: текст висит в пустоте, нет пространственного контекста.**
Блок `max-w-[720px]` выровнен по левому краю в нижней части, но вокруг нет ни единого визуального элемента — ни декоративного, ни информационного. Контраст текста к градиенту хороший (AA), но без фона пространство между шапкой страницы и CTA воспринимается как «ошибка загрузки».

**Проблема 3: прайс-чип изолирован и слаб.**
Чип `от 1 800 ₽` — единственный доверительный элемент после заголовка. По DESIGN.md он уместен, но одинок. Рядом нет ни одного второго сигнала доверия (рейтинг, количество записей, УТП-плашка). Чип выглядит как случайный тег, а не как anchor-точка «здесь дёшево и прозрачно».

**Проблема 4: secondary CTA теряет контраст при отсутствии фото.**
`border-border-strong bg-transparent` с текстом `text-text-primary` на кремовом градиенте — кнопка сливается с фоном. Она предназначена для работы поверх тёмного фото с overlay, а не на светлом канвасе.

**Проблема 5: нет асимметрии и движения взгляда.**
Весь текстовый блок прямоугольный, центрированный по левому краю. DESIGN.md говорит о «нижней-левой четверти» расположения текста, но это имеет смысл только при наличии фотографии справа, создающей контрвес.

**Что хорошо:** pill-кнопки реализованы правильно (rounded-full, scale-[0.97], 200ms ease-out), семантика h1 корректна, sticky mobile CTA логика верна (IntersectionObserver), spacing system соблюдён.

---

### ServicesGrid.astro — что сломано

**Проблема 1: пустые карточки — главный визуальный провал.**
Фото-зона `aspect-[4/3]` заполнена градиентом `from-surface-warm via-accent-rose-soft/40 to-surface-elevated` — абстрактным пятном без смысла. Когда три такие карточки стоят рядом, каждая с одинаковым розовым облаком, они сливаются в неразличимую полосу.

**Проблема 2: карточки не дифференцированы.**
Классический, аппаратный, японский маникюр — три карточки с одинаковой формой градиента, одинаковым padding, одинаковой структурой. Нет визуального веса для «featured»-позиций. Нет сигнала «вот самая популярная услуга».

**Проблема 3: секция на фоне `bg-background` после тоже `bg-background` Hero.**
Переход Hero → ServicesGrid — оба на `#F7F4EE`. Нулевой контраст между секциями. Страница выглядит как один длинный кремовый прямоугольник.

**Проблема 4: описания слишком технические для warm-minimalism тона.**
«Обрезной маникюр с покрытием гель-лак Luxio» — технический прайс-лист, не copy о «тёплой заботе». Brand voice в DESIGN.md требует «голос подруги-эксперта», не номенклатуры.

**Что хорошо:** tablist с клавиатурной навигацией реализован эталонно (ArrowRight/Left, Home/End, aria-selected, tabindex), семантика ul/li корректна, pill-табы соответствуют геометрии brand DNA.

---

### BookingIframe.astro — что сломано

**Проблема 1: iframe без контента показывает заглушку как ошибку.**
Fallback «Виджет скоро появится» + код переменной окружения — это developer message, случайно просочившийся в продакшен-вид. Пользователь не должен видеть `PUBLIC_BOOKING_IFRAME_URL`. Нужен маркетинговый fallback.

**Проблема 2: секция изолирована от страницы.**
`bg-surface-deep` (espresso) — правильный «bookend» по DESIGN.md. Но если перед ней нет ни одной переходной секции (ReviewsCarousel на `surface-warm`, PortfolioGallery, TrustBar) — тёмная полоса появляется внезапно прямо после ServicesGrid, без нарастания.

**Что хорошо:** цветовая схема секции (surface-deep + text-on-deep + accent-terracotta eyebrow) — точное соответствие DESIGN.md. Обёртка iframe с rounded-3xl, bg-surface, shadow-2xl — правильная инверсия «белый контейнер на тёмном фоне».

---

### Ритм страницы — что сломано

Текущая последовательность: **Hero → ServicesGrid → BookingIframe**

Нет crescendo. Пользователь видит:
1. Пустой кремовый экран с текстом (Hero).
2. Ещё кремовый экран с пустыми карточками (ServicesGrid).
3. Тёмный экран с призывом записаться.

Это три экрана без единого «доказательства» между ними. Пользователь приходит к записи без эмоционального контакта с брендом.

DESIGN.md описывает color-block rhythm как cream → surface → deep espresso bookend → cream, но также описывает компоненты PortfolioGallery (bg-background), ReviewsCarousel (bg-surface-warm), TrustBar (подразумевается). Ни один из них не существует.

---

## Часть 2. План редизайна

### 2.1 Hero — полный редизайн

#### Структура: двухколоночный асимметричный split (desktop)

**Layout (desktop, ≥1024px):**
```
[left 55%]  [right 45%]
текст       фотография full-height
```

Левая колонка: контент, выровнен по центру вертикали, padding `pl-16 pr-12`.
Правая колонка: фотография уходит до правого края экрана без отступа (full-bleed right), `rounded-3xl` только на left-side углах (`rounded-l-3xl`).

**Layout (mobile):** фото сверху 50vh, текст снизу на `bg-background`, overlay-градиент снизу фото.

**Минимальная высота:** `min-h-[90vh] md:min-h-screen` — hero должен занимать весь первый экран.

#### Фотография

Плейсхолдер до фотосессии: `bg-gradient-to-b from-surface-warm/80 via-accent-rose-soft/30 to-surface-deep/20` — тёплый вертикальный градиент, имитирующий освещённую стену салона.

Когда будет реальное фото (issue с фотосетом):
- Группа 1 «Lifestyle hands» или Группа 2 «Process/atmosphere» из DESIGN.md.
- WebP/AVIF, `loading="eager"`, `fetchpriority="high"`.
- Overlay gradient только при наличии реального фото: `linear-gradient(to right, rgba(247,244,238,0.95) 0%, rgba(247,244,238,0.6) 45%, transparent 70%)` — фейдит фото слева на canvas, сохраняя текст читаемым.

#### Левый текстовый блок — добавляемые элементы

**Eyebrow:** уже есть. Добавить перед ним декоративный акцент.

**Декоративный type-element (новый):**
Большая сдержанная буква или цифра как watermark-фон за заголовком.
Конкретно: символ `&` или `✦` в Cormorant Garamond, `text-[180px]` (desktop), `text-accent-rose/8` (8% opacity accent-rose), `absolute` позиционирование, `top-0 left-0 -z-10 pointer-events-none select-none`, `leading-none`. На mobile скрыть `hidden md:block`.

Токены: `text-accent-rose` (#B57670) с opacity 0.08.

**Заголовок:** существующий, расширить до `font-serif text-[clamp(2.75rem,4.5vw+1rem,4.5rem)]`.

**Trust-bar под subtitle (новый элемент, заменяет одиночный чип):**
Горизонтальная строка из трёх micro-chips через разделитель `·`:
- `«5.0 Яндекс` (иконка звезды accent-terracotta)` 240 отзывов»`
- `«Работаем с 2019»`
- `«Luxio & E.Mi материалы»`

Стили каждого чипа:
```
inline-flex items-center gap-1.5
font-sans text-[13px] leading-none font-medium
text-text-secondary
```

Разделитель `·` в `text-text-muted`. Весь блок `mt-6 flex flex-wrap items-center gap-x-4 gap-y-2`.

**Прайс-чип:** сохранить существующий, переместить его в trust-bar как четвёртый элемент, убрать border, добавить `bg-accent-rose-soft/60 text-text-primary rounded-full px-3 py-1`.

**CTA-группа:** сохранить. На desktop — `mt-10`. Primary (`bg-accent-rose`) + secondary (`border-border-strong`). При наличии фото secondary кнопка автоматически читается нормально — overlay решает проблему контраста.

#### Правая колонка — дополнительный overlay-chip

Поверх фото, в `absolute bottom-6 left-6 md:hidden` — mobile-only chip с адресом:
```
rounded-full bg-surface/90 backdrop-blur-sm px-4 py-2
font-sans text-[13px] font-medium text-text-primary border border-border
```
Текст: «Покровка, Москва · Metro Kitay-Gorod».

На desktop адрес уже виден в eyebrow, chip скрыт.

---

### 2.2 Ритм страницы — структура между Hero и BookingIframe

#### Целевая последовательность (6 секций)

```
1. Hero                — bg-background (cream canvas)
2. TrustBar            — bg-surface-warm (ceramic divider)    ← НОВАЯ
3. ServicesGrid        — bg-background                        ← существующая
4. PortfolioGallery    — bg-background                        ← НОВАЯ
5. ReviewsCarousel     — bg-surface-warm                      ← НОВАЯ
6. BookingIframe       — bg-surface-deep (espresso bookend)   ← существующая
```

Паттерн: cream → warm → cream → cream → warm → espresso.
Тёплые разделители (2, 5) создают «дыхание» без тёмных барьеров, и espresso в финале воспринимается как торжественная кода, а не внезапное обрывание.

---

### 2.3 TrustBar — новая секция (между Hero и ServicesGrid)

**Назначение:** первое «доказательство» сразу после Hero. 4–5 фактов в одну строку. Не превращать в полноценную секцию — только узкая полоса, ~80px высотой на desktop.

**Фон:** `bg-surface-warm` (#EDE7DC). Это создаёт визуальный разрыв между двумя cream-секциями.

**Структура:**
```html
<section class="bg-surface-warm py-6 border-y border-border-soft">
  <div class="max-w-[1280px] mx-auto px-6 md:px-10 lg:px-16">
    <ul class="flex flex-wrap items-center justify-center gap-x-10 gap-y-4 md:justify-between" role="list">
      <!-- 5 фактов -->
    </ul>
  </div>
</section>
```

**5 фактов (конкретные тексты):**

| Иконка | Текст | Класс иконки |
|---|---|---|
| ★ | 5.0 на Яндекс · 240 отзывов | `text-accent-terracotta` |
| ✦ | Работаем с 2019 года | `text-accent-sage` |
| ◈ | Стерилизация в сухожаровом шкафу | `text-accent-sage` |
| ◇ | Материалы Luxio и E.Mi | `text-text-secondary` |
| → | Онлайн-запись за 30 секунд | `text-accent-rose` |

Каждый элемент:
```
font-sans text-[13px] leading-none font-medium text-text-primary
flex items-center gap-2
```

На mobile: `flex-col text-center`, показывать только 3 факта (скрыть 4-й и 5-й `hidden md:flex`).

**Tailwind-классы секции:**
```
bg-surface-warm py-5 border-y border-border-soft
```

---

### 2.4 PortfolioGallery — новая секция (после ServicesGrid)

**Назначение:** доказательство качества работ через изображения. Самый сильный конверсионный элемент beauty-бизнеса.

**Фон:** `bg-background` — продолжение canvas, «не прерываем поток».

**Layout desktop:** 4 колонки квадратов (1:1), `gap-3`.
**Layout tablet:** 3 колонки.
**Layout mobile:** 2 колонки.

**Плейсхолдеры до фотосессии:**
12 плиток с нумерованными warm-градиентами (разные angle и цвета в рамках palette), чтобы Grid выглядел заполненным.

Каждый плейсхолдер — уникальный gradient direction из palette:
```
Tile 1: bg-gradient-to-br from-surface-warm to-accent-rose-soft/60
Tile 2: bg-gradient-to-tr from-accent-rose-soft/40 to-surface-elevated
Tile 3: bg-gradient-to-bl from-surface-elevated to-surface-warm/80
...и т.д.
```

**Структура компонента:**

Eyebrow `caption` «РАБОТЫ» → h2 «Каждая работа — отдельная история».

Кнопка «Смотреть всё портфолио» внизу — `border-border-strong rounded-full px-6 h-11`.

**Важно:** placeholder-tiles должны иметь `aria-hidden="true"` и `role="presentation"`. Реальные фото — с alt по шаблону из DESIGN.md.

**Tailwind-классы grid:**
```
grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3
```

**Tailwind-классы tile:**
```
aspect-square rounded-lg overflow-hidden
transition-transform duration-300 ease-out hover:scale-[1.03]
```

---

### 2.5 ReviewsCarousel — новая секция (после PortfolioGallery)

**Назначение:** социальное доказательство с emotional copy. Устанавливает доверие перед финальным CTA.

**Фон:** `bg-surface-warm` (#EDE7DC) — «paper feel», второй ceramic-разделитель в ритме страницы.

**Структура:**
```
Eyebrow "ОТЗЫВЫ" (caption)
h2 "Нас рекомендуют подруги" (serif 36px)
```

Eyebrow и h2 выровнены по центру `text-center`.

**Карточка отзыва (3 штуки в ряду на desktop, 1 на mobile):**

```
bg-surface rounded-2xl p-8 relative
border-0 (без рамки — карточки «плавают» на warm-фоне через shadow)
shadow-[0_1px_2px_rgba(43,34,26,0.04),0_4px_12px_rgba(43,34,26,0.06)]
```

Декоративная кавычка:
```
absolute top-4 left-6
font-serif text-[96px] leading-none text-accent-rose-soft
select-none pointer-events-none aria-hidden
```
Символ: `«`

Текст отзыва:
```
font-serif text-[20px] leading-[1.5] tracking-[-0.005em] text-text-primary
italic
mt-8 (отступ от кавычки)
```

Имя + дата внизу:
```
mt-6 flex items-center justify-between
font-sans text-[14px] font-medium text-text-primary   (имя)
font-sans text-[14px] text-text-secondary              (дата)
```

Рейтинг (5 звёзд):
```
mt-1 flex gap-0.5 text-accent-terracotta text-[12px]
```

**Три placeholder-отзыва (тексты в духе brand voice):**
1. «Наконец-то нашла мастера, которому можно доверять. Приходить сюда — как зайти к подруге, которая знает, что тебе нужно.» — Анна К., март 2025
2. «Маникюр держится три недели без сколов. Уже не могу к другим.» — Мария Г., февраль 2025
3. «Пришла с поломанными ногтями — вышла с руками как из журнала. Очень рекомендую японский маникюр.» — Екатерина С., апрель 2025

**Навигация:**
Две стрелки `◂ ▸` — `border border-border rounded-full w-12 h-12 items-center justify-center` — позиционированы `absolute top-1/2 -left-6 / -right-6` (выходят за границы карточечного ряда).

На mobile: карточки в scroll-контейнере `overflow-x-auto scroll-snap-x mandatory`, одна карточка занимает полную ширину `min-w-full`.

**Tailwind-классы секции:**
```
bg-surface-warm py-20 md:py-28 relative overflow-hidden
```

---

### 2.6 ServicesGrid — оживление пустых карточек без фото

#### Вариант A: типографический фон (рекомендуется как первый шаг)

Вместо пустого цветного прямоугольника в зоне фото — декоративный серифный текст-фон.

В `div.aspect-[4/3]` добавить абсолютно позиционированный элемент:
```html
<div class="aspect-[4/3] w-full overflow-hidden bg-surface-warm relative" aria-hidden="true">
  <span class="absolute inset-0 flex items-center justify-center
               font-serif text-[clamp(4rem,8vw,7rem)] font-medium leading-none
               text-text-primary/[0.04] select-none pointer-events-none tracking-[-0.02em] text-center px-4">
    {svc.title}
  </span>
  <!-- gradient overlay -->
  <div class="absolute inset-0 bg-gradient-to-b from-transparent via-transparent to-surface-warm/20"></div>
</div>
```

Результат: в зоне фото появляется призрачный watermark с названием услуги. Это:
- Визуально заполняет пустоту.
- Усиливает айдентику (Cormorant Garamond как decorative display).
- Работает только как временное решение до реальных фото.

Токены: `text-text-primary` с opacity `0.04` = `rgba(43,34,26,0.04)`.
Фон зоны: `bg-surface-warm` (#EDE7DC) — чуть теплее чем background, создаёт depth.

#### Вариант B: категорийные цветовые accent-блоки

Каждая категория получает свой accent-тон для зоны фото:

| Категория | Фон зоны фото | Декор-элемент |
|---|---|---|
| Маникюр | `bg-accent-rose-soft/30` | Символ `✦` в `text-accent-rose/20` |
| Педикюр | `bg-accent-sage-soft/40` | Символ `◇` в `text-accent-sage/20` |
| Ресницы | `bg-surface-warm` | Символ `~` в `text-text-muted/30` |
| Брови | `bg-accent-rose-soft/20` | Символ `⌒` в `text-accent-terracotta/15` |

Декор-элемент — абсолютный, `font-serif text-[80px] text-center`, `select-none`, `aria-hidden`.

**Рекомендация:** реализовать Вариант A как временный (trivial изменение), Вариант B — параллельно с реальными фото.

#### Улучшение описаний копи (не CSS, но критично для brand voice)

Текущие описания — технический прайс. Предлагаемая замена в духе «голос подруги-эксперта»:

| Услуга | Сейчас | Предлагается |
|---|---|---|
| Классический маникюр | «Обрезной маникюр с покрытием гель-лак Luxio» | «Любимый базовый маникюр — аккуратно, быстро, без срывов» |
| Аппаратный маникюр | «Бережная обработка кутикулы, без воды и обрезки» | «Без воды и обрезки — мягко даже для чувствительной кожи» |
| Японский маникюр | «Уход для ослабленных ногтей, с пастой P-Shine» | «Лечебный уход, если ногти слоятся или ломаются» |

---

### 2.7 BookingIframe — улучшение fallback

Заменить developer-facing заглушку на маркетинговую:

```html
<div class="flex min-h-[400px] flex-col items-center justify-center rounded-2xl bg-surface px-8 py-16 text-center">
  <p class="font-serif text-[32px] leading-[1.2] tracking-[-0.005em] text-text-primary">
    Записаться просто
  </p>
  <p class="mt-4 max-w-[380px] font-sans text-[16px] leading-[1.6] text-text-secondary">
    Напишите нам в Telegram или WhatsApp — ответим за 5 минут и подберём удобное время.
  </p>
  <div class="mt-8 flex flex-wrap gap-3 justify-center">
    <a href="https://t.me/airnails" class="inline-flex h-12 items-center justify-center rounded-full bg-accent-rose px-7 text-[15px] font-semibold text-text-on-accent transition-all duration-200 ease-out hover:bg-accent-rose-deep active:scale-[0.97]">
      Написать в Telegram
    </a>
    <a href="https://wa.me/7XXXXXXXXXX" class="inline-flex h-12 items-center justify-center rounded-full border border-border-strong px-7 text-[15px] font-semibold text-text-primary transition-all duration-200 ease-out hover:bg-surface-elevated active:scale-[0.97]">
      WhatsApp
    </a>
  </div>
</div>
```

Токены: `bg-surface`, `text-text-primary`, `text-text-secondary`, `bg-accent-rose`, `border-border-strong`.

---

## Часть 3. Сводная таблица токенов по секциям

| Секция | bg | eyebrow color | h2 font | text color | border |
|---|---|---|---|---|---|
| Hero | `background` → image | — | `font-serif` | `text-primary` | — |
| TrustBar | `surface-warm` | — | — | `text-primary` / `text-secondary` | `border-soft` |
| ServicesGrid | `background` | `text-secondary` | `font-serif` | `text-primary` | `border` |
| PortfolioGallery | `background` | `text-secondary` | `font-serif` | `text-primary` | — |
| ReviewsCarousel | `surface-warm` | `text-secondary` | `font-serif` | `text-primary` | — |
| BookingIframe | `surface-deep` | `accent-terracotta` | `font-serif text-on-deep` | `text-on-deep` | — |

---

## Часть 4. Приоритет реализации

### P0 — Сейчас, без фото, минимальные изменения

1. **Hero: добавить декоративный watermark-символ** (абсолютный `&` в `text-accent-rose/8`) — 15 строк кода.
2. **Hero: trust-bar micro-chips** под subtitle — 20 строк.
3. **ServicesGrid: типографический фон карточек** (Вариант A) — замена пустого div.
4. **BookingIframe: маркетинговый fallback** вместо developer-заглушки.
5. **Создать TrustBar секцию** как отдельный компонент — 40 строк.

### P1 — После получения фотографий

6. **Hero: реальное фото** с overlay-градиентом, асимметричный split-layout.
7. **PortfolioGallery**: создать компонент — зависит от фото.
8. **ServicesGrid: реальные фото** в карточках.

### P2 — Следующий спринт

9. **ReviewsCarousel** — создать компонент с реальными отзывами из Яндекс/2ГИС.
10. **Scroll-revealed animations** (IntersectionObserver 15% threshold, opacity 0→1 + translateY 16→0, 320ms) на все новые секции.

---

## Часть 5. Компоненты для создания (новые файлы)

| Файл | Приоритет | Зависимости |
|---|---|---|
| `src/components/sections/TrustBar.astro` | P0 | Нет |
| `src/components/sections/PortfolioGallery.astro` | P1 | Фотосет |
| `src/components/sections/ReviewsCarousel.astro` | P2 | Отзывы из CMS |

Порядок подключения в `src/pages/index.astro`:
```astro
<Hero />
<TrustBar />
<ServicesGrid />
<PortfolioGallery />
<ReviewsCarousel />
<BookingIframe />
```

---

## Часть 6. Проверочный чеклист перед реализацией

Сверить каждый новый компонент перед коммитом:

- [ ] Цвет фона секции создаёт визуальный ритм с соседними (чередование `background` / `surface-warm` / `surface-deep`)
- [ ] Eyebrow использует `caption` класс (12px/500/uppercase/tracking-[0.02em])
- [ ] H2 секции — `font-serif` Cormorant Garamond, не Manrope
- [ ] Кнопки — `rounded-full` (pill), никаких `rounded-lg` на кнопках
- [ ] Все декоративные элементы имеют `aria-hidden="true"` и `select-none`
- [ ] Placeholder-контент помечен комментарием `<!-- TODO: заменить на реальное фото -->`
- [ ] Spacing кратен 8px
- [ ] Shadow на карточках — `shadow-[0_1px_2px_rgba(43,34,26,0.04),0_4px_12px_rgba(43,34,26,0.06)]`
- [ ] Hover-transitions — `duration-200 ease-out`
- [ ] Новые интерактивные элементы — `focus:outline-2 focus:outline-accent-rose-deep focus:outline-offset-2`
