# Журнал змін Google Ads — ai-mealplan.com

Кожна зміна в акаунті Google Ads записується сюди: що змінили, навіщо і коли переглядаємо результат.
Правило: після зміни стратегії, цілей чи бюджету чекаємо мінімум 2 тижні, перш ніж робити наступну таку зміну. Мінус-слова можна додавати щотижня.

| Date | Campaign | Change | Reason | Review date |
|------|----------|--------|--------|-------------|
| 2026-10-19 | MP_Generator | Запуск кампанії: Search, €9/день, Maximize conversions | Старт платного трафіку для ai-mealplan.com | 2026-11-02 |
| 2026-11-03 (≈) | MP_Generator | Поставлено на паузу ключові слова "meal plan generator" і "weekly meal plan generator". Залишено "meal planner" | Ці слова давали лише реєстрації (sign-ups), а всі оплати прийшли з "meal planner" | 2026-11-17 |
| 2026-11 (запропоновано) | MP_Generator | Мінус-слова **запропоновано, не підтверджено, що додані**: whipp, mise, neateat, tapcook | Пошукові запити з назвами конкурентів/брендів, які не конвертують | — |
| 2026-11-25 | Акаунт (усі кампанії) | Створено конверсію Begin checkout: Manually with code через GTM (контейнер GTM-P8ZG6PMT, тег AW-18296656361), подія dataLayer `checkout_started`, планова фіксована цінність 5 EUR, Count = One, Primary. Purchase залишається Primary з реальною сумою, Sign-up — Secondary | Лише 3–4 оплати на місяць — замало для навчання Maximize conversions (треба 15–30) | 2026-12-09 |
| 2026-11-26 (≈) | Leads-Generator | Створено нову кампанію. Final URL suffix: `utm_source=google&utm_medium=cpc&utm_campaign=Leads-Generator&utm_term={keyword}&utm_content={creative}&matchtype={matchtype}&device={device}`. Зараз бюджет €16/день | Окремо протестувати ключові слова "meal plan generator" / "weekly meal plan generator" і бачити ключове слово в аналітиці | 2026-12-10 |
| 2026-11-26 | MP_Generator | Додано такий самий Final URL suffix з `utm_campaign=MP_Generator` | Передавати ключове слово (utm_term) у PostHog | — |
| 2026-12-09 | Leads-Generator (€16/день) | Змінено цілі; стратегія → Maximize conversion value | Оптимізація під цінність, а не кількість конверсій | 2026-12-23 (висновки не раніше ~2027-01-06 через свята) |
| 2026-12-09 | MP_Generator (€9/день) | Змінено цілі; стратегія залишається Maximize conversions | Порівняння двох стратегій | 2026-12-23 (висновки не раніше ~2027-01-06) |
| 2026-12-17 | MP_Generator (€9/день) і Leads-Generator (€16/день) | Стратегія → Maximize conversions (Leads-Generator знято з Maximize conversion value; MP_Generator уже був на Maximize conversions). Цілі кампаній: Purchase + Begin checkout як Primary; Sign-up прибрано з цілей. Begin checkout залишає цінність 5. Manual CPC обговорювався як альтернатива | Sign-up (цінність ~€1) рахувались як Primary і домінували в оптимізації: 183 конверсії, лише 4 оплати за 1–17 грудня | 2026-12-31 (якщо <15 Begin checkout за 2 тижні або оплати не ростуть → Maximize clicks з CPC-капом €0.75 або Manual CPC) |
