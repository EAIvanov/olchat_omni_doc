---
description: Как сохранить ClientID Яндекс Метрики или код другого сервиса аналитики в карточку CRM, когда посетитель сайта пишет в мессенджер
hidden: true
---

# Передача параметров аналитики в CRM

Посетитель переходит с вашего сайта в мессенджер и пишет вам, а в поле лида, сделки, контакта или компании сохраняется код его визита: ClientID Яндекс Метрики, номер визита Roistat или код другого сервиса. По этому коду обращение можно связать с рекламой в сервисе аналитики.

{% hint style="warning" %}
Для настройки нужно добавить скрипт на сайт. Если вы не работаете с кодом сайта, передайте эту статью разработчику или интегратору.
{% endhint %}

### Как это работает

1. Скрипт на сайте узнаёт код визита у сервиса аналитики и добавляет его в ссылки на мессенджеры.
2. Посетитель переходит по ссылке и отправляет сообщение или запускает бота.
3. Олчат ОМНИ находит код и записывает его в выбранное поле CRM. В чате появляется системное сообщение «Значение … сохранено в лид …», клиент его не видит.

Бот-помощник для этого не нужен.

| Мессенджер | Как передаётся код | Что видит оператор |
| --- | --- | --- |
| WhatsApp, Telegram | В тексте, который подставляется в поле ввода | Сообщение вместе с кодом |
| МАКС Бот | В параметре запуска бота | `/start` |

{% hint style="info" %}
В ссылку на личный профиль МАКС код добавить нельзя, поэтому у коннектора МАКС раздела «Аналитика» нет. Для МАКС используйте [МАКС Бота](../akkaunty-i-avtorizaciya/avtorizaciya-maks-bota.md).
{% endhint %}

### Шаг 1. Подготовьте поле CRM

Создайте в Битрикс24 пользовательское поле типа **Строка** в карточке лида, сделки, контакта или компании.

Выбирайте ту карточку, которую Открытая линия создаёт или находит для нового клиента. Если к чату привязана только сделка, а поле выбрано у лида, код не сохранится.

### Шаг 2. Настройте коннектор

Откройте **Олчат ОМНИ** → выберите коннектор → **Настройки** → **Аналитика**.

В поле **Привязать параметр аналитики к полю CRM** выберите поле из шага 1 и нажмите **Сохранить**.

#### WhatsApp и Telegram

1. Перейдите в раздел **Виджет на сайт**.
2. В поле **Текст приветствия** добавьте метку **{visit\_id}**, как в примере ниже.
3. Нажмите **Сохранить**.
4. Вернитесь в раздел **Аналитика** и нажмите **Скопировать приветствие**. Этот текст понадобится на шаге 3.

```
Здравствуйте! Мой код запроса: {visit_id}
```

Перед меткой обязательно должен быть текст. После метки поставьте пробел или закончите на ней приветствие: текст, написанный вплотную, помешает распознать код.

#### МАКС Бот

После сохранения поля в разделе **Аналитика** появится ссылка такого вида:

```
https://max.ru/имя_бота?start={visit_id}
```

Нажмите **Скопировать ссылку** и поставьте её на сайт вместо прежней ссылки на бота. Текст приветствия для бота не нужен.

### Шаг 3. Добавьте скрипт на сайт

1. Скопируйте код скрипта ниже.
2. Вставьте его в шаблон сайта перед закрывающим тегом `</body>`.
3. В начале скрипта измените настройки:
   * `messageTemplate` — приветствие, скопированное на шаге 2, без изменений. Если в приветствии несколько строк, запишите их в скрипте в одну через пробел. Прямые кавычки `"` замените на «ёлочки» и в настройках коннектора, и в скрипте;
   * `idSource` — сервис аналитики из [таблицы ниже](peredacha-parametrov-analitiki.md#servisy-analitiki).

Если на сайте уже стоит прежняя версия Олчат Link Modifier, замените её целиком. Прежние настройки подойдут.

{% hint style="info" %}
Вставляйте скрипт в шаблон сайта, а не через Google Tag Manager: он может не принять современный синтаксис JavaScript.
{% endhint %}

<details>

<summary>Код скрипта Олчат Link Modifier 2.0.0</summary>

```html
<script>
/* Олчат Link Modifier 2.0.0 — подставляет код визита в ссылки на мессенджеры. */
window.olchatLinkModifier = {
  config: {
    // Текст для WhatsApp и личного Telegram; должен совпадать с приветствием в настройках Олчат.
    messageTemplate: "Здравствуйте! Мой код запроса: {visit_id}",
    // Откуда брать код: ym, ga, roistat, calltouch_session_id, calltouch_site_id, comagic, callibri, mango,
    // carrotquest, mindbox, yclid, gclid, rb_clickid, custom.
    idSource: "ym",
    // Только для idSource: "custom" — "cookie:<имя>", "url:<параметр>" или функция, возвращающая строку.
    customId: "",
    modifyWhatsApp: true,
    modifyTelegram: true,
    // Имена ботов МАКС, например ["shop_bot"] для ссылки max.ru/shop_bot.
    modifyMax: [],
    // Кнопки виджета Битрикс24: код подставляется на место {visit_id} в адресе кнопки.
    modifyB24Widget: true
  },
  visitorId: null,
  updateConfig: function(newConfig) {
    Object.assign(this.config, newConfig);
  }
};
/* Ниже менять ничего не нужно. */
(function () {
  "use strict";
  const PREFIX = "[Олчат Link Modifier]";
  const WIDGET_ATTR = "data-b24-crm-button-widget";
  // Кнопки Омни (loc_ — тестовая среда) и кнопка WhatsApp прежнего приложения.
  const WIDGET = /^openline_(?:(?:loc_)?olchat_(whatsapp|telegram|max_bot|telegram_bot)|olchat_wa_connector_\d+)$/;
  const LINKS = `a[href],area[href],[${WIDGET_ATTR}][href]`;
  const MARK = /(?:\{|%7[Bb])visit_id(?:\}|%7[Dd])/g;
  // Допустимый код: в start бота Telegram; в start бота МАКС и в тексте (без точки в конце).
  const TELEGRAM_CODE = /^[A-Za-z0-9_-]{1,64}$/;
  const TEXT_CODE = /^[A-Za-z0-9._-]{0,127}[A-Za-z0-9_-]$/;
  // Ссылка ведёт не в диалог: служебное слово вместо имени либо один из параметров.
  const TELEGRAM_SERVICE = /^(share|proxy|socks|login|boost|joinchat|addlist|addstickers|confirmphone)$/i;
  const OTHER_ACTIONS = ["startapp", "startgroup", "startchannel", "startattach"];
  const TG_RESOLVE_ACTIONS = [...OTHER_ACTIONS, "appname", "post", "story"];

  const warned = new Set();
  function warn(message, error) {
    if (warned.has(message)) return;
    warned.add(message);
    console.warn(`${PREFIX} ${message}`, ...(error ? [error] : []));
  }

  // Ошибка скрипта не должна останавливать страницу и переход по ссылке.
  function safely(action) {
    return function (argument) {
      try {
        action(argument);
      } catch (error) {
        warn("внутренняя ошибка, ссылки могли остаться без кода визита", error);
      }
    };
  }

  /* ---------- Код визита ---------- */

  function cookie(name) {
    const pair = document.cookie.split("; ").find((item) => item.startsWith(name + "="));
    return pair ? pair.slice(name.length + 1) : "";
  }

  // Значение из адреса страницы действует до конца сессии посетителя, в том числе в новых вкладках.
  // Записывается один раз: нажатие в старой вкладке не должно вернуть код прежней рекламы.
  const recorded = new Map();
  function fromAddress(param) {
    const name = "olchat_lm_" + encodeURIComponent(param);
    const value = new URLSearchParams(location.search).get(param);
    if (!value) return decodeURIComponent(cookie(name));
    if (recorded.get(param) !== value) {
      recorded.set(param, value);
      document.cookie = `${name}=${encodeURIComponent(value)}; path=/; SameSite=Lax`;
    }
    return value;
  }

  function calltouch(field, ...args) {
    const params = typeof window.ct === "function" && window.ct("calltracking_params", ...args);
    return params && params[0] && params[0][field];
  }

  const SOURCES = {
    ym: () => cookie("_ym_uid"),
    ga: () => (/^GA\d+\.[\d-]+\.(\d+\.\d+)$/.exec(cookie("_ga")) || [])[1],
    roistat: () => cookie("roistat_visit"),
    calltouch_session_id: () => calltouch("sessionId", "mod_id"),
    calltouch_site_id: () => calltouch("siteId"),
    yclid: () => fromAddress("yclid"),
    gclid: () => fromAddress("gclid"),
    rb_clickid: () => fromAddress("rb_clickid"),
    mango: () => cookie("mgo_uid"),
    carrotquest: () => window.carrotquest && window.carrotquest.getUserId && window.carrotquest.getUserId(),
    mindbox: () => cookie("mindboxDeviceUUID"),
    comagic: () => window.Comagic && window.Comagic.getCredentials && (window.Comagic.getCredentials() || {}).session_id,
    callibri: () => window._callibri && window._callibri.clbvid,
    custom(config) {
      if (typeof config.customId === "function") return config.customId();
      const [, kind, name] = /^(cookie|url):(.+)$/.exec(config.customId) || [];
      return name && (kind === "url" ? fromAddress(name) : cookie(name));
    },
  };

  function readCode(config) {
    let code = "";
    try {
      const read = SOURCES[config.idSource];
      code = String((read && read(config)) || "");
      if (!code) warn(`код визита не получен, источник «${config.idSource}»; он будет запрошен снова при нажатии на ссылку`);
    } catch (error) {
      warn(`источник «${config.idSource}» завершился ошибкой, код визита не получен`, error);
    }
    window.olchatLinkModifier.visitorId = code || null;
    return code;
  }

  /* ---------- Адреса: правим строку, чтобы остальные параметры остались дословно ---------- */

  function decode(value) {
    try {
      return decodeURIComponent(value);
    } catch (error) {
      return value;
    }
  }

  function split(href) {
    const [, base, query, hash] = /^([^?#]*)(?:\?([^#]*))?(#.*)?$/s.exec(href);
    return { base, params: query ? query.split("&") : [], hash: hash || "" };
  }

  const isParam = (name) => (item) => decode(item.split("=")[0]) === name;

  // null — параметра нет.
  function getParam(href, name) {
    const item = split(href).params.find(isParam(name));
    return item === undefined ? null : decode(item.split("=").slice(1).join("="));
  }

  // value === null убирает параметр.
  function setParam(href, name, value) {
    const { base, params, hash } = split(href);
    const index = params.findIndex(isParam(name));
    const item = value === null ? [] : [`${name}=${encodeURIComponent(value)}`];
    params.splice(index < 0 ? params.length : index, 1, ...item);
    return base + (params.length ? "?" + params.join("&") : "") + hash;
  }

  /* ---------- Вид ссылки ---------- */

  const isPhone = (value) => /^\d+$/.test((value || "").replace(/[\s()+-]/g, ""));

  const hasAny = (href, names) => names.some((name) => getParam(href, name) !== null);

  function telegram(href, name, actions, config) {
    if (!/^[A-Za-z]\w*$/.test(name) || TELEGRAM_SERVICE.test(name) || hasAny(href, actions)) return null;
    return { bot: /bot$/i.test(name), rule: TELEGRAM_CODE, enabled: config.modifyTelegram };
  }

  // null — ссылка не из тех, что меняет скрипт.
  function classify(href, config) {
    const whatsapp = { enabled: config.modifyWhatsApp };
    const person = { enabled: config.modifyTelegram };
    if (/^whatsapp:\/\/send\/?\?/i.test(href)) return isPhone(getParam(href, "phone")) ? whatsapp : null;
    if (/^tg:\/\/resolve\/?\?/i.test(href)) {
      if (isPhone(getParam(href, "phone"))) return person;
      return telegram(href, getParam(href, "domain") || "", TG_RESOLVE_ACTIONS, config);
    }
    let url;
    try {
      url = new URL(href, document.baseURI);
    } catch (error) {
      return null;
    }
    if (!/^https?:$/.test(url.protocol)) return null;
    const path = decode(url.pathname).replace(/^\/|\/$/g, "");
    switch (url.hostname) {
      case "wa.me":
        return isPhone(path) ? whatsapp : null;
      case "api.whatsapp.com":
      case "web.whatsapp.com":
        return path === "send" && isPhone(getParam(href, "phone")) ? whatsapp : null;
      case "t.me":
        return /^\+\d+$/.test(path) ? person : telegram(href, path, OTHER_ACTIONS, config);
      case "max.ru": {
        if (!/^[\w.-]+$/.test(path) || hasAny(href, OTHER_ACTIONS)) return null;
        const names = [].concat(config.modifyMax || []).map((name) => String(name).toLowerCase());
        return { bot: true, rule: TEXT_CODE, enabled: names.includes(path.toLowerCase()) };
      }
    }
    return null;
  }

  /* ---------- Новый адрес ---------- */

  const hasMark = (value) => value !== null && value.search(MARK) >= 0;
  const fill = (value, code) => value.replace(MARK, () => code);

  function usable(code, rule, href) {
    if (!code || rule.test(code)) return Boolean(code);
    warn(`код визита не подходит для ссылки по длине или символам, ссылка останется без кода: ${href}`);
    return false;
  }

  // Метка в start: допустимый код вместо неё, иначе start убирается, чтобы бот не получил саму метку.
  function fillStart(href, code, rule) {
    const value = usable(code, rule, href) ? fill(getParam(href, "start"), code) : "";
    return setParam(href, "start", rule.test(value) ? value : null);
  }

  function widgetHref(href, code, kind) {
    const bot = kind.endsWith("_bot");
    const rule = kind === "telegram_bot" ? TELEGRAM_CODE : TEXT_CODE;
    if (bot && hasMark(getParam(href, "start"))) return fillStart(href, code, rule);
    return hasMark(href) && usable(code, rule, href) ? fill(href, code) : href;
  }

  function linkHref(href, code, config) {
    const link = classify(href, config);
    if (!link) return href;
    if (!link.bot) {
      const template = config.messageTemplate;
      if (!link.enabled || !template || !usable(code, TEXT_CODE, href)) return href;
      return setParam(href, "text", fill(template, code));
    }
    const start = getParam(href, "start");
    if (hasMark(start)) return fillStart(href, code, link.rule);
    if (!link.enabled) return href;
    if (start === null) return usable(code, link.rule, href) ? setParam(href, "start", code) : href;
    if (code && start !== code) warn(`в ссылке уже есть свой параметр start, код визита не подставлен: ${href}`);
    return href;
  }

  function newHref(element, href, code, config) {
    const widget = element.getAttribute(WIDGET_ATTR);
    if (widget !== null) {
      const match = WIDGET.exec(widget);
      return match && config.modifyB24Widget ? widgetHref(href, code, match[1] || "whatsapp") : href;
    }
    return linkHref(href, code, config);
  }

  /* ---------- Обработка страницы ---------- */

  // Исходный адрес каждой ссылки; если href изменил кто-то ещё, исходным становится новый.
  const known = new WeakMap();

  function update(elements) {
    if (!elements.length) return;
    const config = window.olchatLinkModifier.config;
    const code = readCode(config);
    elements.forEach(safely((element) => {
      const current = element.getAttribute("href");
      const previous = known.get(element);
      const original = previous && previous.result === current ? previous.original : current;
      const result = newHref(element, original.trim(), code, config);
      if (result === original.trim()) {
        if (current !== original) element.setAttribute("href", original);
        known.delete(element);
        return;
      }
      if (result !== current) element.setAttribute("href", result);
      known.set(element, { original, result });
    }));
  }

  const updateAll = safely(() => update([...document.querySelectorAll(LINKS)]));

  const beforeNavigation = safely((event) => {
    update(event.composedPath().filter((node) => node.matches && node.matches(LINKS)));
  });

  const onAdded = safely((records) => {
    const found = new Set();
    for (const { addedNodes } of records) {
      for (const node of addedNodes) {
        if (node.nodeType !== Node.ELEMENT_NODE) continue;
        if (node.matches(LINKS)) found.add(node);
        node.querySelectorAll(LINKS).forEach((element) => found.add(element));
      }
    }
    update([...found]);
  });

  const start = safely(() => {
    updateAll();
    new MutationObserver(onAdded).observe(document, { childList: true, subtree: true });
  });

  safely(() => {
    window.olchatLinkModifier.version = "2.0.0";
    // Код из адреса сохраняется и на странице, где ссылок нет.
    readCode(window.olchatLinkModifier.config);
    window.addEventListener("pointerdown", beforeNavigation, true);
    window.addEventListener("click", beforeNavigation, true);
    window.addEventListener("load", updateAll);
    if (document.readyState === "loading") document.addEventListener("DOMContentLoaded", start);
    else start();
  })();
})();
</script>
```

</details>

### Сервисы аналитики

Укажите значение из второй колонки в настройке `idSource`.

| Сервис | idSource | Что сохранится в CRM |
| --- | --- | --- |
| Яндекс Метрика | `ym` | ClientID |
| Google Analytics | `ga` | Client ID |
| Roistat | `roistat` | Номер визита |
| Calltouch, сессия | `calltouch_session_id` | Номер сессии |
| Calltouch, сайт | `calltouch_site_id` | Номер сайта, одинаковый для всех посетителей |
| UIS, CoMagic | `comagic` | Номер сессии |
| Callibri | `callibri` | Идентификатор посетителя `clbvid` |
| Mango Office | `mango` | Идентификатор посетителя `mgo_uid` |
| Carrot quest | `carrotquest` | Идентификатор пользователя |
| Mindbox | `mindbox` | Идентификатор устройства `deviceUUID` |
| Яндекс Директ | `yclid` | Код клика |
| Google Ads | `gclid` | Код клика |
| VK Реклама | `rb_clickid` | Код клика |

Код клика берётся из адреса страницы, на которую посетитель попал с рекламы, и действует, пока он не закроет браузер.

#### Другой сервис

Если сервиса нет в таблице, укажите `idSource: "custom"`, а в `customId` — откуда взять код:

* из cookie сайта: `customId: "cookie:имя"`;
* из адреса страницы: `customId: "url:параметр"`;
* из функции на странице: `customId: () => window.myVisitId`.

| Сервис | customId |
| --- | --- |
| Alloka | `"cookie:allokaid"` |
| PrimeGate | `"cookie:primegate_visitor"` |
| K50 | `"cookie:k50uuid"` |
| Utmstat | `"cookie:utmstat_client_id"` |
| CallTracking.ru | `() => window.ct_session_id` |

Перед настройкой уточните в поддержке этих сервисов, находят ли они визит по такому коду.

Код может содержать только латинские буквы, цифры, точку, дефис и подчёркивание, не больше 128 символов.

### Какие ссылки меняет скрипт

| Настройка | Что меняется |
| --- | --- |
| `modifyWhatsApp: true` | Ссылки `wa.me`, `api.whatsapp.com/send`, `web.whatsapp.com/send`, `whatsapp://send` с номером телефона |
| `modifyTelegram: true` | Ссылки `t.me` и `tg://resolve` |
| `modifyMax: ["имя_бота"]` | Ссылки `max.ru` на указанных ботов |
| `modifyB24Widget: true` | Кнопки коннекторов Олчат в виджете Битрикс24 |

* В ссылках на WhatsApp и Telegram прежний текст заменяется на `messageTemplate`.
* В ссылку с меткой **{visit\_id}**, скопированную из раздела **Аналитика**, код подставится без дополнительных настроек. Заполнять `modifyMax` нужно только для ссылок без метки.
* Если на сайте есть ссылки на ботов Telegram, код добавится и в них, в параметр `start`.
* Если в ссылке на бота уже есть свой параметр `start`, скрипт её не меняет.
* В кнопках виджета Битрикс24 код подставляется вместо метки **{visit\_id}**, которую вы добавили на шаге 2.
* Если код получить не удалось, ссылка всё равно откроет чат, но код визита в CRM не попадёт.

### Как проверить

1. Откройте сайт и нажмите F12, затем перейдите на вкладку **Console** («Консоль»).
2. Введите `olchatLinkModifier.visitorId`. Должен появиться код визита. Если появилось `null`, проверьте `idSource` и то, что сервис аналитики установлен на этой странице.
3. Перейдите по ссылке на мессенджер с другого аккаунта, не подключённого к Олчат ОМНИ. Отправьте подставленное сообщение без изменений или запустите бота.
4. Откройте чат в Битрикс24. В течение минуты появится системное сообщение «Значение … сохранено в лид …», а в поле карточки — тот же код.

### Если код не сохранился

* **Текст приветствия отличается.** Текст перед меткой в `messageTemplate` и в поле **Текст приветствия** должен совпадать.
* **Клиент изменил сообщение.** Если он удалил код или текст перед ним, код не распознаётся. Дописывать своё после кода через пробел можно.
* **К чату не привязана нужная карточка.** Проверьте, что Открытая линия создаёт карточку того типа, у которой выбрано поле.
* **Код уже сохранён.** Повторный переход с тем же кодом в течение суток не создаёт нового системного сообщения.
* **Сообщение пришло из группы.** Код сохраняется только из личных чатов.

Когда клиент возвращается с новым кодом, значение в поле заменяется на новое.

### Как найти визит в Яндекс Метрике

Если в `idSource` указано `ym`, в CRM сохраняется ClientID. По нему можно узнать, откуда пришёл клиент и что он делал на сайте.

1. Скопируйте ClientID из поля карточки CRM.
2. Откройте в Яндекс Метрике счётчик вашего сайта и перейдите в меню слева на вкладку **Посетители**.
3. В группе условий **для людей, у которых** нажмите **+**, выберите **Характеристики** → **ClientID** и вставьте код целиком.
4. Нажмите на строку посетителя. Откроется история его визитов: время, источник и просмотренные страницы, а также UTM-метки, если они были в адресе страницы.
5. Найдите визит, который был незадолго до первого сообщения в чате. Его источник показывает, откуда клиент пришёл на сайт перед обращением.

Что учесть:

* ClientID привязан к браузеру. Если клиент сначала открыл сайт на компьютере, а написал с телефона, визита с компьютера в этой истории не будет.
* Вкладка **Посетители** недоступна, если у счётчика включён публичный доступ к статистике.

Подробнее об этом отчёте — в [справке Яндекс Метрики](https://yandex.ru/support/metrica/ru/general/people).

### Можно ли передать UTM-метки

В CRM сохраняется только код визита, сами UTM-метки не передаются. В Яндекс Метрике они видны в истории визита: как её открыть, описано в разделе выше. Как найти визит в другом сервисе аналитики, смотрите в справке этого сервиса.
