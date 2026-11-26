# Техническое описание сайта салона красоты

> Документ описывает архитектуру, технологический стек и план реализации многоязычного сайта салона красоты с упором на SEO, производительность и удобное наполнение через Claude Code.

---

## 1. Цели и требования

### Функциональные цели

- Презентационный сайт салона (услуги, портфолио, отзывы, блог, контакты)
- Онлайн-запись через iframe внешнего сервиса
- Многоязычность (стартуем с RU, готовим инфраструктуру для EN и других языков)
- Удобное наполнение силами Claude Code (правка `.md`-файлов и компонентов)

### Нефункциональные цели

- Максимальный SEO-задел: чистый HTML на этапе сборки, структурированные данные, hreflang, sitemap
- Высокие показатели Core Web Vitals (LCP < 2.5s, CLS < 0.1, INP < 200ms)
- Ноль JavaScript на клиенте по умолчанию
- Быстрый CI/CD: push в `main` → автодеплой за 30–60 секунд
- Минимальная стоимость хостинга (бесплатные тарифы Cloudflare Pages / Vercel)

---

## 2. Технологический стек

| Слой              | Решение                          | Зачем                                                                 |
| ----------------- | -------------------------------- | --------------------------------------------------------------------- |
| Фреймворк         | **Astro 5**                      | Статический HTML, zero-JS by default, лучший фит для контентных сайтов |
| Стили             | **Tailwind CSS**                 | Утилитарные классы, удобство для Claude Code, нет «висящих» CSS-файлов |
| Контент           | **Astro Content Collections**    | Типизированные коллекции в Markdown/MDX, валидация схем через Zod      |
| Язык              | **TypeScript**                   | Типобезопасность схем и компонентов                                    |
| Sitemap           | **@astrojs/sitemap**             | Авто-генерация `sitemap.xml` с i18n alternate-ссылками                 |
| Изображения       | **astro:assets** / `<Image />`   | Оптимизация, lazy-loading, современные форматы (AVIF/WebP)             |
| Шрифты            | **@fontsource** или self-host    | Без обращения к Google Fonts, лучше для приватности и LCP              |
| Иконки            | **astro-icon**                   | Локальные SVG, без сторонних запросов                                  |
| Хостинг           | **Vercel** (Cloudflare Pages — fallback) | Авто-деплой из GitHub, preview-URL на каждый PR, нативная поддержка Astro, быстрый Edge-CDN |
| Репозиторий       | **GitHub**                       | Источник правды, Claude Code работает напрямую                         |
| Аналитика         | **Plausible / Umami**            | Privacy-friendly, без cookies-баннеров                                 |

### Почему именно Astro, а не Next.js

Next.js хорош для приложений с авторизацией, API и сложным состоянием. У нас классический контентный сайт с iframe-виджетом записи — это территория Astro:

- Astro по умолчанию шлёт **0 KB JS** на страницу
- Контентные сайты на Astro обычно в 2–3 раза быстрее по Core Web Vitals
- Поисковые краулеры получают полностью отрендеренный HTML без зависимости от JS
- Content Collections нативно подходят под каталоги услуг и портфолио

### Почему Vercel, а не Cloudflare Pages / Railway

Railway — это PaaS для приложений с серверной частью и БД. Для статического сайта это переплата по сложности и цене.

Vercel выбран как основной хостинг по следующим причинам:
- **Нативная поддержка Astro** — Astro документация и шаблоны изначально оптимизированы под Vercel-адаптер.
- **Preview deployments на каждый PR** — каждый pull request получает уникальный URL, что критично для проверки верстки перед merge.
- **Простота настройки кастомного домена и TLS** — DNS+сертификат через UI без танцев с Cloudflare DNS.
- **Image Optimization API** (опционально для динамической оптимизации).
- **Серверные функции** (Edge Functions) — задел на случай если в будущем потребуется form-handler или API-роут.

Cloudflare Pages остаётся резервным вариантом — если потребуется бесплатный безлимитный трафик или специфика Cloudflare Workers.

---

## 3. Структура проекта

```
.
├── astro.config.mjs              # конфиг Astro, i18n, интеграции
├── tailwind.config.mjs           # тема, шрифты, кастомные токены
├── tsconfig.json
├── package.json
├── public/
│   ├── favicon.svg
│   ├── robots.txt
│   └── og-default.jpg            # дефолтное изображение для OG
├── src/
│   ├── assets/                   # оптимизируемые изображения
│   │   ├── portfolio/
│   │   ├── services/
│   │   └── team/
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Header.astro
│   │   │   ├── Footer.astro
│   │   │   └── LanguageSwitcher.astro
│   │   ├── seo/
│   │   │   ├── SEO.astro          # meta, OG, Twitter, canonical
│   │   │   ├── JsonLd.astro       # NailSalon / BeautyShop schema
│   │   │   └── Hreflang.astro
│   │   ├── ui/
│   │   │   ├── Button.astro
│   │   │   ├── Card.astro
│   │   │   └── Section.astro
│   │   └── sections/
│   │       ├── Hero.astro
│   │       ├── ServicesGrid.astro
│   │       ├── PortfolioGallery.astro
│   │       ├── ReviewsCarousel.astro
│   │       └── BookingIframe.astro
│   ├── content/
│   │   ├── config.ts              # схемы Content Collections (Zod)
│   │   ├── services/
│   │   │   ├── ru/
│   │   │   │   └── manikyur-classic.md
│   │   │   └── en/
│   │   │       └── classic-manicure.md
│   │   ├── portfolio/
│   │   ├── reviews/
│   │   └── blog/
│   ├── i18n/
│   │   ├── ui.ts                  # словари UI-строк по локалям
│   │   └── utils.ts               # хелперы getLocale, t(), getLocalizedPath
│   ├── layouts/
│   │   ├── BaseLayout.astro       # html, head, шапка, футер
│   │   └── ArticleLayout.astro    # для постов блога и услуг
│   ├── pages/
│   │   ├── index.astro            # редирект на /ru/ или авто-детект
│   │   ├── ru/
│   │   │   ├── index.astro
│   │   │   ├── uslugi/
│   │   │   │   ├── index.astro
│   │   │   │   └── [slug].astro
│   │   │   ├── portfolio/
│   │   │   │   ├── index.astro
│   │   │   │   └── [slug].astro
│   │   │   ├── otzyvy/index.astro
│   │   │   ├── blog/
│   │   │   │   ├── index.astro
│   │   │   │   └── [slug].astro
│   │   │   ├── zapis/index.astro
│   │   │   └── kontakty/index.astro
│   │   ├── en/
│   │   │   └── ... (зеркальная структура)
│   │   └── sitemap-index.xml.ts   # авто через @astrojs/sitemap
│   └── styles/
│       └── global.css             # @tailwind base/components/utilities
└── docs/
    ├── TECHNICAL_SPEC.md          # этот файл
    ├── CONTENT_GUIDE.md           # как добавлять услуги/работы/посты
    └── SEO_CHECKLIST.md           # чек-лист перед запуском
```

---

## 4. Многоязычность (i18n)

### Конфигурация Astro

В `astro.config.mjs`:

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  site: 'https://salon.example.com',
  i18n: {
    defaultLocale: 'ru',
    locales: ['ru', 'en'],
    routing: {
      prefixDefaultLocale: true, // /ru/... всегда с префиксом для чистоты hreflang
      redirectToDefaultLocale: true,
    },
    fallback: { en: 'ru' },
  },
});
```

### Локализованные слаги URL

Для лучшего локального SEO используем переводы слагов:

- RU: `/ru/uslugi/manikyur-klassicheskiy`
- EN: `/en/services/classic-manicure`

Сопоставление ведётся через поле `translationKey` во фронтматтере — оно одинаковое у RU и EN версии одной сущности и используется для построения `hreflang` и переключателя языка.

### Словари UI

`src/i18n/ui.ts` хранит переводы статичных строк интерфейса:

```ts
export const ui = {
  ru: {
    'nav.services': 'Услуги',
    'nav.portfolio': 'Портфолио',
    'nav.booking': 'Записаться',
    'cta.book': 'Записаться онлайн',
  },
  en: {
    'nav.services': 'Services',
    'nav.portfolio': 'Portfolio',
    'nav.booking': 'Book',
    'cta.book': 'Book online',
  },
} as const;
```

---

## 5. Content Collections

### Схема услуги (`src/content/config.ts`)

```ts
import { defineCollection, z } from 'astro:content';

const services = defineCollection({
  type: 'content',
  schema: ({ image }) => z.object({
    translationKey: z.string(),       // связь между языковыми версиями
    title: z.string(),
    description: z.string(),
    price: z.object({
      from: z.number(),
      currency: z.enum(['RUB', 'EUR', 'USD']),
    }),
    duration: z.number(),              // минуты
    category: z.enum(['manicure', 'pedicure', 'lashes', 'brows', 'hair', 'face']),
    cover: image(),
    gallery: z.array(image()).optional(),
    featured: z.boolean().default(false),
    seo: z.object({
      metaTitle: z.string().optional(),
      metaDescription: z.string().optional(),
    }).optional(),
  }),
});

const portfolio = defineCollection({
  type: 'content',
  schema: ({ image }) => z.object({
    translationKey: z.string(),
    title: z.string(),
    description: z.string().optional(),
    image: image(),
    serviceRef: z.string().optional(), // ссылка на услугу
    date: z.date(),
    tags: z.array(z.string()).optional(),
  }),
});

const reviews = defineCollection({
  type: 'data',
  schema: z.object({
    author: z.string(),
    rating: z.number().min(1).max(5),
    text: z.string(),
    source: z.enum(['yandex', 'google', '2gis', 'site']).optional(),
    date: z.date(),
  }),
});

const blog = defineCollection({
  type: 'content',
  schema: ({ image }) => z.object({
    translationKey: z.string(),
    title: z.string(),
    description: z.string(),
    cover: image(),
    author: z.string(),
    publishedAt: z.date(),
    updatedAt: z.date().optional(),
    tags: z.array(z.string()),
    draft: z.boolean().default(false),
  }),
});

export const collections = { services, portfolio, reviews, blog };
```

### Пример карточки услуги

`src/content/services/ru/manikyur-klassicheskiy.md`:

```markdown
---
translationKey: classic-manicure
title: Классический маникюр
description: Аппаратная обработка кутикулы, выравнивание формы, питательное масло.
price:
  from: 2500
  currency: RUB
duration: 60
category: manicure
cover: ../../../assets/services/manicure-classic.jpg
featured: true
seo:
  metaTitle: Классический маникюр в Москве — салон «Имя»
  metaDescription: Аккуратная обработка кутикулы, форма, уход. Запись онлайн.
---

Полное описание процедуры, что входит, как проходит, противопоказания.
```

---

## 6. SEO-задел

### Базовый чек-лист (реализуется на старте)

1. **JSON-LD структурированные данные** — схема `BeautyShop` / `NailSalon` с полями: адрес, гео-координаты, телефон, часы работы (`openingHoursSpecification`), ценовой диапазон, фото, ссылки на соцсети
2. **Hreflang** — для каждой страницы генерируются `<link rel="alternate" hreflang="...">` на все языковые версии + `x-default`
3. **Sitemap.xml** с alternate-ссылками (через `@astrojs/sitemap` с опцией `i18n`)
4. **Open Graph + Twitter Cards** на каждой странице с уникальным изображением (можно использовать `og:image` динамически генерируемое)
5. **Canonical URLs** — указывать canonical для текущей локали
6. **Локализованные мета-теги** — `title`/`description` через поле `seo` во фронтматтере, fallback на `title`/`description`
7. **Семантическая структура заголовков** — один `H1` на страницу, последовательные `H2`/`H3`
8. **Чистые URL** с переводом слагов (см. раздел i18n)
9. **`robots.txt`** с директивой `Sitemap:`
10. **Подключение Google Search Console и Яндекс.Вебмастера** сразу после деплоя
11. **Микроразметка отзывов** (`Review` / `AggregateRating`) для богатых сниппетов
12. **Микроразметка услуг** (`Service`, `Offer`) с ценой и валютой
13. **`BreadcrumbList`** для всех внутренних страниц

### Пример JSON-LD для главной

```json
{
  "@context": "https://schema.org",
  "@type": "BeautySalon",
  "name": "Название салона",
  "image": "https://salon.example.com/og-default.jpg",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "...",
    "addressLocality": "Москва",
    "postalCode": "...",
    "addressCountry": "RU"
  },
  "geo": { "@type": "GeoCoordinates", "latitude": 55.75, "longitude": 37.62 },
  "telephone": "+7-...",
  "url": "https://salon.example.com",
  "priceRange": "₽₽",
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday"],
      "opens": "10:00",
      "closes": "21:00"
    }
  ],
  "sameAs": [
    "https://www.instagram.com/...",
    "https://vk.com/..."
  ]
}
```

---

## 7. Карта страниц

| Путь                      | Назначение                                       |
| ------------------------- | ------------------------------------------------ |
| `/`                       | Редирект на `/ru/` (или авто-детект `Accept-Language`) |
| `/ru/`                    | Главная: hero, услуги-избранное, портфолио, отзывы, CTA |
| `/ru/uslugi/`             | Каталог услуг по категориям                      |
| `/ru/uslugi/[slug]`       | Карточка услуги: цена, длительность, фото, CTA   |
| `/ru/portfolio/`          | Сетка работ с фильтрами по категориям            |
| `/ru/portfolio/[slug]`    | Карточка работы: до/после, описание, мастер      |
| `/ru/otzyvy/`             | Отзывы с возможностью оставить новый             |
| `/ru/blog/`               | Список постов                                    |
| `/ru/blog/[slug]`         | Пост блога                                       |
| `/ru/zapis/`              | Iframe онлайн-записи + альтернативный телефон    |
| `/ru/kontakty/`           | Адрес, карта, часы, телефон, мессенджеры         |
| `/en/...`                 | Зеркальная структура с переводами                |
| `/sitemap-index.xml`      | Авто-генерация                                   |
| `/robots.txt`             | Из `public/`                                     |

---

## 8. Iframe онлайн-записи

- Размещаем **только на странице `/ru/zapis/`** и `/en/booking/`, не на главной
- Атрибут `loading="lazy"` для отложенной загрузки
- Указываем `title` и `aria-label` для доступности
- Под iframe — fallback с телефоном и мессенджерами на случай блокировок
- Если виджет поддерживает `postMessage`-события — отслеживаем успешную запись и шлём событие в аналитику

---

## 9. Производительность

- Изображения через `astro:assets`: автоматический AVIF/WebP, `srcset`, lazy
- Шрифты self-hosted с `font-display: swap` и `preload` для основного начертания
- Минимум JS — только островки (Astro Islands) там, где нужна интерактивность (галерея, переключатель языка)
- Preconnect / dns-prefetch для домена iframe-записи
- Кэширование статики через заголовки Vercel (`Cache-Control: public, max-age=31536000, immutable` для хешированных ассетов; настраивается в `vercel.json`)
- Цели по Core Web Vitals: LCP < 2.5s, CLS < 0.1, INP < 200ms

---

## 10. CI/CD и хостинг

### Поток разработки

1. Локально: `npm run dev` (Vite dev-server)
2. Линт/типы: `npm run lint`, `npm run typecheck` (через `astro check`)
3. Сборка: `npm run build` → `dist/`
4. Превью: `npm run preview`

### Деплой

- Репозиторий на GitHub
- Vercel-проект подключён к репо через GitHub App
- Push в `main` → автосборка → продакшен деплой за 30–60 секунд
- Каждый Pull Request получает уникальный preview-URL автоматически
- Кастомный домен подключается в `Project → Domains`, TLS-сертификат выпускается Vercel автоматически (Let's Encrypt)
- Конфигурация в `vercel.json` (опционально) — заголовки кэша, редиректы, rewrites

### Переменные окружения

`.env` для локалки (в `.gitignore`):

```
PUBLIC_SITE_URL=https://salon.example.com
PUBLIC_BOOKING_IFRAME_URL=https://widget.example.com/...
PUBLIC_PLAUSIBLE_DOMAIN=salon.example.com
```

В Vercel эти же переменные задаются в `Project → Settings → Environment Variables` с разделением по окружениям (Production / Preview / Development).

---

## 11. Работа с Claude Code

Архитектура спроектирована под работу в паре с Claude Code в `Сайт салона/`.

### Типовые задачи и как они решаются

| Задача                          | Что делает Claude Code                                          |
| ------------------------------- | --------------------------------------------------------------- |
| Добавить услугу                 | Создаёт `src/content/services/ru/<slug>.md` + `en/<slug>.md`, кладёт фото в `src/assets/services/` |
| Обновить цены                   | Правит поле `price.from` во фронтматтере нужных файлов          |
| Добавить работу в портфолио     | Кладёт фото в `src/assets/portfolio/`, создаёт `.md` с описанием |
| Добавить пост в блог            | Пишет markdown в `src/content/blog/ru/`                          |
| Изменить дизайн секции          | Правит соответствующий компонент в `src/components/sections/`    |
| Поменять цветовую схему         | Меняет токены в `tailwind.config.mjs`                             |
| Добавить новый язык             | Добавляет локаль в `astro.config.mjs`, создаёт словарь в `src/i18n/ui.ts`, дублирует контент |

Каждое изменение — отдельный коммит. Vercel пересобирает сайт автоматически (продакшен из `main`, preview из PR).

---

## 12. План внедрения по шагам

1. **Инициализация репозитория** — `git init`, создание репо на GitHub
2. **Создание Astro-проекта** — `npm create astro@latest` (минимальный шаблон, TypeScript strict)
3. **Подключение интеграций** — `@astrojs/tailwind`, `@astrojs/sitemap`, `@astrojs/mdx`, `astro-icon`
4. **Настройка i18n** в `astro.config.mjs` (RU дефолт, EN добавочный)
5. **Описание Content Collections** в `src/content/config.ts` (services, portfolio, reviews, blog)
6. **Базовый layout** — `BaseLayout.astro` с `<head>`, шапкой, футером, переключателем языка
7. **SEO-компоненты** — `SEO.astro`, `JsonLd.astro`, `Hreflang.astro`
8. **Главная страница** — hero, избранные услуги, превью портфолио, отзывы, CTA
9. **Каталог услуг** и страница услуги (`[slug].astro` с `getStaticPaths`)
10. **Портфолио** — сетка и карточка работы
11. **Страница онлайн-записи** с iframe
12. **Контакты** — карта, часы, телефоны
13. **Блог** (опционально на старте)
14. **JSON-LD `BeautySalon`** на главной и `Service` на страницах услуг
15. **Sitemap + robots.txt** — финальная сверка
16. **Деплой на Cloudflare Pages** + подключение домена
17. **Google Search Console + Яндекс.Вебмастер** — добавление сайта, отправка sitemap
18. **Аналитика** (Plausible/Umami) — подключение скрипта
19. **Контентное наполнение** — 10+ услуг, 20+ работ в портфолио, 5+ отзывов

---

## 13. Что осознанно отложено

- **Личный кабинет клиента** — реализуется через внешний сервис записи, на сайте не нужен
- **Корзина / оплата** — салон работает офлайн, оплата на месте
- **CMS-админка** — наполнение через Claude Code и git, админка не нужна
- **SSR / API routes** — статика покрывает все задачи; если в будущем понадобится форма с серверной обработкой, можно добавить Cloudflare Workers без смены фреймворка
- **PWA** — для контентного сайта избыточно
