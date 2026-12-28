# Motyv — плагін для Claude

Плагін підключає [Motyv](https://motyv.ai) до Claude: судова практика України
(правові позиції Верховного Суду й апеляції з цитатами, рішення всіх судів із реєстру,
судді й суди), законодавство (акти Ради, редакції, практика за статтею), листи органів,
практика ЄСПЛ проти України і перевірка контрагентів (ЄДР, суди, боржники, санкції).

Шукайте закони, кодекси й постанови, судові рішення та судову практику звичайними словами:
відповідь адвокату чи юристу спирається на справу з номером, датою й дослівною цитатою.

**In English.** Motyv is legal research for Ukraine (UA): case law of the Supreme Court and appellate
courts with verbatim quotes, court decisions of all Ukrainian courts from the state register, judges and
court statistics, laws and codes with their editions, ECHR judgments against Ukraine, and company checks
(state register, court cases, debtors, sanctions). Ask in Ukrainian or English; the sources are in Ukrainian.

## Підключення

Плагін ставиться з каталогу плагінів Claude. Під час першого звернення до Motyv
відкриється браузер для входу у ваш акаунт Motyv (OAuth); паролів плагін не зберігає.
Потрібен акаунт Motyv — пробний період безкоштовний. Як підключити Motyv до інших
застосунків (claude.ai, ChatGPT, Gemini, Codex, Cursor та інших) — на [motyv.ai](https://motyv.ai).

## Що всередині

- MCP-сервер Motyv: пошук позицій ВС, дослівний пошук у текстах, реєстр рішень, судді,
  закони, контрагенти, «Обране».
- Скіл `motyv`: як шукати і як відповідати юристу (посилання на справу й дату, чесне
  «у базі не знайдено» замість «практики немає»).

## Що інструменти можуть змінити

Більшість інструментів лише шукає й читає. Змінювати дані вони можуть тільки у вашому акаунті Motyv:

- «Обране»: додати, перекласти або видалити збережені документи й нотатки; створити, перейменувати або видалити папку;
- стеження: поставити або видалити стеження за справою, суддею, компанією, статтею закону чи пошуком; поки воно діє, Motyv надсилає сповіщення вам на сайті, у Telegram чи на пошту;
- судді: замовити догрузку додаткових рішень судді.

Іншим людям інструменти не пишуть, нічого не публікують, не оплачують і доступів не змінюють.

**What the tools can change.** Most tools only search and read. In your own Motyv account they can add, move or delete saved documents, notes and folders; add or delete watches (while a watch is on, Motyv sends notifications to you on the site, by Telegram or email); and order more of a judge's decisions to be loaded. They do not message other people, publish, pay or change access.

## Приклади питань

- «Яка практика ВС щодо стягнення 3 % річних за ст. 625 ЦК при простроченні держави?»
- «Покажи рішення судді Іваненко І. І. Печерського районного суду у трудових спорах»
- «Перевір ТОВ з кодом 12345678: суди, боржники, санкції»
- «Прочитай ст. 10 Закону № 2493 і дай практику до неї»

Питання й відгуки — [бот підтримки в Telegram](https://t.me/motyv_supportbot).
