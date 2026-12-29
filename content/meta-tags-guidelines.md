# Принципы составления мета-тегов

Обновлено: 29.12.2026. Пункт 0 — указание руководителя SEO от 29.12.2026. Пункты 1–7 выведены из двух образцов (`/gateway` и `/gateway/avalanche`) в [документе «Мета-данные Cryptomus»](https://docs.google.com/document/d/12BADCGrczNeiSxokrNh0OhO2MwnDpwHES7ThQ9aNiDk/edit), пункты 8–10 добавлены нами. Пример применения — [40 страниц `/gateway` и `/buy`](2026-12-29-meta-tags.md).

## Правила
0. **Одинаковые лендинги — один шаблон (главное правило).** На страницах, где отличается только криптовалюта, title и description одинаковые, меняется только монета. Запрос на таких страницах один и тот же, разные тексты преимуществ не дают, а шаблон проще создавать, проверять и дополнять. Отдельный текст пишем только для страниц разделов: `/gateway`, `/buy`.
1. **Title:** главный запрос в начале, бренд в конце через `|`.
2. **Монета:** в title название и тикер, например `Avalanche (AVAX)`. Если они совпадают, пишем один раз: `BNB`.
3. **Description начинается с действия:** `Accept AVAX payments…`, `Exchange USDT to BTC…`.
4. **Структура description:** сначала что можно сделать и бренд, затем 2–3 конкретные функции.
5. **Без пустых обещаний:** не используем «best», «lowest fees», ★.
6. **Длина:** ориентир по образцам — description около 160 знаков. В наших 40 страницах title 31–47 знаков, description 148–162.
7. **Open Graph:** `og:title` и `og:description` повторяют title и description.
8. **Уникальность:** страницы отличаются только названием и тикером монеты, специально переписывать текст не нужно.
9. **`og:url`:** адрес самой страницы, а не раздела.
10. **Только факты со страницы:** обещаем то, что на ней есть.

## Шаблоны

**Приём платежей, `/gateway/{монета}`**
- Title: `{Монета} ({Тикер}) Payment Gateway | Cryptomus`
- Description: `Accept {Тикер} payments on your website with Cryptomus. Add {Монета} as a payment method, track transactions, and automatically convert incoming payments to USDT.`
- Исключений нет, USDT и USDC — по тому же шаблону.

**Обмен, `/buy/{монета}`** (покупка за фиат отключена, поэтому не пишем «Buy»; пока пишем обмен USDT на монету, как в калькуляторе на странице)
- Title: `Exchange USDT to {Монета} ({Тикер}) | Cryptomus`
- Description: `Exchange USDT to {Тикер} on Cryptomus. Enter an amount to see how much {Монета} you’ll receive at the current rate, then confirm the exchange in your wallet.`
- Для `/buy/tether-usd` вместо `USDT to` пишем `USDC to`: обменять USDT на USDT нельзя.

**Набор тегов**

```html
<title>…</title>
<meta name="description" content="…">
<meta property="og:type" content="website">
<meta property="og:site_name" content="Cryptomus">
<meta property="og:url" content="адрес этой страницы">
<meta property="og:title" content="как title">
<meta property="og:description" content="как description">
<meta property="og:image" content="https://files.s29dflt6jno.com/commercial/index.png">
```

## Проверить перед сдачей
- Страница открывается с кодом 200, а не редиректит.
- Название и тикер монеты совпадают с тем, что на странице.
- Функции из description есть на странице.
