# taxbuddy-site

Публичный сайт Telegram-бота TaxBuddy. Статический сайт для GitHub Pages: без сборки, внешних шрифтов, аналитики и cookie.

## Страницы

- `index.html` — главная: возможности, как начать, тарифы, FAQ.
- `offer.html` — публичная оферта на доступ к TaxBuddy Premium.
- `privacy.html` — политика конфиденциальности.
- `assets/style.css` — общие стили.
- `assets/favicon.svg` — иконка сайта.

## Перед публикацией и отправкой на модерацию ЮKassa

В `offer.html` и `privacy.html` намеренно оставлены заметные поля-заглушки и блок «Черновик перед публикацией». Их нужно заменить реальными данными продавца и поддержки:

- `[УКАЖИТЕ ФИО]` — ФИО самозанятого;
- `[УКАЖИТЕ ИНН]` — ИНН;
- `[УКАЖИТЕ EMAIL ПОДДЕРЖКИ]` — реальная почта поддержки;
- `[УКАЖИТЕ ТЕЛЕФОН ПОДДЕРЖКИ]` — реальный телефон поддержки;
- `[УКАЖИТЕ TELEGRAM ПОДДЕРЖКИ]` — Telegram-контакт поддержки.

После замены удалите блоки `.legal-draft-note` из обоих документов и проверьте, что те же email/телефон заданы в Railway (`SUPPORT_EMAIL`, `SUPPORT_PHONE`).

## Публикация

Сайт публикуется из ветки `main` репозитория `Flai241/taxbuddy-site` через GitHub Pages:

- https://flai241.github.io/taxbuddy-site/
- https://flai241.github.io/taxbuddy-site/offer.html
- https://flai241.github.io/taxbuddy-site/privacy.html
