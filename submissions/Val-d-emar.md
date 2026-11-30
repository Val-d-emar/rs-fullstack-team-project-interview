# Сдача проекта и интервью — Val-d-emar

## Команда

- **Кандидат:** Владимир ([`Val-d-emar`](https://github.com/Val-d-emar))
- **Напарник:** Анастасия ([`gor-anastasii`](https://github.com/gor-anastasii))

## О проекте

**BatumiLeads** — витрина проверенных контактов собственников недвижимости в Батуми для риелторов (демо-приложение на TypeScript, Vite, Sass и Vitest без бэкенда).

Приложение открывается со стартовой страницы «О нас» (описание сервиса и вклад команды), позволяет искать и фильтровать объекты недвижимости из разных источников (`ss.ge`, `korter.ge`, `Facebook`, ручной ввод) по району и диапазону цены доступа, просматривать детальную карточку с фотогалереей, сохранять выбранные контакты в корзину с `localStorage` и применять промокоды (`AGENT10`, `SALE10`).

## Личный вклад (`Val-d-emar`)

- Предложил продуктовую идею проекта и спроектировал слоистую архитектуру (`types` → `data` → `domain` → `state` → `ui`).
- Настроил инфраструктуру и контроль качества: Vite + TypeScript + Sass + Vitest, ESLint (Flat Config в `eslint.config.ts`) + Prettier + Husky (`pre-commit` с `lint-staged`, `pre-push` с `npm run check`), единый `LF` (`.editorconfig`, `.gitattributes`), GitHub Actions CI и Telegram-уведомления о событиях (`PR`, `Issues`, `CI`, `Discussions`).
- Реализовал общие контракты типов и статический каталог объектов Батуми с промокодами (`src/types/store.ts`, `src/data/` + тесты целостности).
- Реализовал адаптер `localStorage` и реактивное хранилище состояния `Store` (`src/state/storage.ts`, `src/state/store.ts` + unit-тесты).
- Собрал базовый каркас приложения (навигация в шапке, футер с адаптированным векторным логотипом RS School, `escapeHtml`), стартовую страницу «О нас» (`src/ui/pages/aboutPage.ts`) и модуль каталога с фильтрами, сортировкой, кастомным селектом и модальным окном (`src/domain/filterListings.ts`, `src/ui/pages/catalogPage.ts`, `listingCard.ts`, `listingModal.ts`, `customSelect.ts`, `galleryControls.ts`).
- Организовывал работу на доске GitHub Projects и проводил code review PR напарницы.

## Ссылки

- **Задеплоенное приложение:** [https://rs-fullstack-team-project-interview.vercel.app](https://rs-fullstack-team-project-interview.vercel.app)
- **Общий репозиторий:** [https://github.com/Val-d-emar/rs-fullstack-team-project-interview](https://github.com/Val-d-emar/rs-fullstack-team-project-interview)
- **Доска задач в GitHub Projects:** [https://github.com/users/Val-d-emar/projects/7/views/1](https://github.com/users/Val-d-emar/projects/7/views/1)
- **Запись интервью в роли кандидата:** [https://drive.google.com/file/d/1wjfRKSCAEeTg5KyxSQvmcDdbFHBnh5nV/view?usp=drive_link](https://drive.google.com/file/d/1wjfRKSCAEeTg5KyxSQvmcDdbFHBnh5nV/view?usp=drive_link)
