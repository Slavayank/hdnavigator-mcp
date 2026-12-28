# HDnavigator MCP — for any AI harness

[![mcptry](https://mcptry.com/badge/io.github.Slavayank/hdnavigator-mcp)](https://mcptry.com/servers/io.github.Slavayank/hdnavigator-mcp)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-Listed-2563eb)](https://registry.modelcontextprotocol.io/v0.1/servers?search=hdnavigator)
[![Glama](https://img.shields.io/badge/Glama-Verified-16a34a)](https://glama.ai/mcp/connectors/io.github.Slavayank/hdnavigator-mcp)
[![HDnavigator](https://img.shields.io/badge/HDnavigator-Website-7a1f3d)](https://hdnavigator.ru/en/mcp)
[![OAuth](https://img.shields.io/badge/OAuth-2.1-0f766e)](https://hdnavigator.ru/en/mcp)
[![License](https://img.shields.io/github/license/Slavayank/hdnavigator-mcp)](LICENSE)

<p align="center">
  <a href="#english"><img alt="In English" src="https://img.shields.io/badge/In%20English-111827?style=for-the-badge"></a>
  <a href="#russian"><img alt="На русском" src="https://img.shields.io/badge/%D0%9D%D0%B0%20%D1%80%D1%83%D1%81%D1%81%D0%BA%D0%BE%D0%BC-2563eb?style=for-the-badge"></a>
</p>

<a id="english"></a>

**HDnavigator MCP 1.3.0** gives your AI assistant **11 Human Design tools**. Ask it to explain the chart image, type, authority, profile, centers, gates and channels in your language.

- **Free** — look up articles, compare sleep and daytime charts, list saved charts, open a chart, edit its name or gender, and set your main chart.
- **Reflector lunar calendar** — ask for current weekly and monthly prices in RUB before buying. The calendar is saved on HDnavigator.
- **1 cent per successful calculation** — create a BodyGraph from birth data, import one from an image, explore general or personal transits, or build a composite of two saved charts.

- Hosted MCP endpoint: `https://mcp.slavayank.com/mcp`
- Website (token, balance, usage): `https://hdnavigator.ru`
- Source: `https://github.com/Slavayank/hdnavigator-mcp`

## Quick start — choose your harness

Repository (works for every harness): **https://github.com/Slavayank/hdnavigator-mcp**
Hosted MCP server: **`https://mcp.slavayank.com/mcp`**

**Commands starting with `codex` or `npx codex-marketplace` only affect Codex.** They do not install
anything into OpenCode, Claude Code, Cursor or any other harness.

| Harness | Universal command |
| --- | --- |
| **Codex** | `npx codex-marketplace add Slavayank/hdnavigator-mcp --plugins --global` (or `--plugins --project`) |
| **OpenCode** | `opencode mcp add hdnavigator --url https://mcp.slavayank.com/mcp` — if the CLI is not installed: `npx -y @opencode/cli mcp add hdnavigator --url https://mcp.slavayank.com/mcp` |
| **Any other MCP client** | Add a remote / Streamable HTTP server with URL `https://mcp.slavayank.com/mcp` |

For a client configured by hand:

```json
{
  "mcpServers": {
    "hdnavigator": { "url": "https://mcp.slavayank.com/mcp" }
  }
}
```

## What happens after installation

The agent immediately makes a harmless tool call (`list_saved_charts`). The server answers with an
OAuth challenge (`401` + `WWW-Authenticate`), and the client starts sign-in **by itself** and prints an
authorization URL. The agent must copy that URL verbatim and give it to you. Open it in **your own
browser** on the same computer (an embedded browser may not have your HDnavigator session), log in if
asked, and click the green **Allow / Разрешить** button. The local callback receives the code and the
connection is ready — no menus and no token pasting.

If the client does not print a URL, run its sign-in command and pass the printed URL the same way:
`codex mcp login hdnavigator` (Codex) or `opencode mcp auth hdnavigator` (OpenCode).

## Fallback — no OAuth, no browser

For users who prefer the simplest path: get an `hdn_...` token at `https://hdnavigator.ru`
(register + confirm email), paste it into the chat once, and the agent saves it into the client
config automatically (Codex: `bearer_token_env_var`; OpenCode: `Authorization` header) and restarts
the connection. The token is never repeated back. See `skills/hdnavigator-chart-guide/SKILL.md`.

## Authentication: three supported flows

The server uses **dual-mode authentication**. All three flows call the same tools.

### 1. OAuth — recommended, no token in chat

The agent signs in through OAuth 2.1 (PKCE). The access token is kept by the client and sent in the
`Authorization` header; the model never sees it.

```bash
# Codex
codex mcp login hdnavigator
# OpenCode
opencode mcp auth hdnavigator
```

The sign-in page opens in a browser. **Important:** if the harness opens its own embedded browser
with no active HDnavigator session, copy the authorization URL it prints and open it in **your own browser**,
where you are already logged in to `https://hdnavigator.ru`. Approve access there; the local
callback listener (`http://127.0.0.1/...`) receives the code even when the page is opened elsewhere.
If the harness shows a finished callback URL (`http://127.0.0.1:PORT/callback?code=...`), paste it
into the sign-in prompt.

### 2. Static token in `Authorization` — simple, no browser

Get a token at `https://hdnavigator.ru`: register, confirm your email and create a token starting with
`hdn_`. Save it once in the environment variable `HDNAVIGATOR_MCP_TOKEN` and point the MCP client at
that variable. The agent does not need to know the token value.

**Codex** — add to `~/.codex/config.toml`:

```toml
[mcp_servers.hdnavigator]
url = "https://mcp.slavayank.com/mcp"
bearer_token_env_var = "HDNAVIGATOR_MCP_TOKEN"
```

Save the variable (Windows):

```powershell
setx HDNAVIGATOR_MCP_TOKEN "hdn_your_token_here"
```

or macOS / Linux (add to `~/.zshrc`, `~/.bashrc` or `~/.profile`):

```bash
export HDNAVIGATOR_MCP_TOKEN="hdn_your_token_here"
```

Restart the agent: a variable set with `setx` or in a shell profile is read by **new** sessions.

**OpenCode** — add to `opencode.json` (project or global) or use the CLI:

```bash
opencode mcp add hdnavigator --global --url https://mcp.slavayank.com/mcp --header 'Authorization=Bearer {env:HDNAVIGATOR_MCP_TOKEN}'
```

```jsonc
{
  "mcp": {
    "servers": {
      "hdnavigator": {
        "type": "remote",
        "url": "https://mcp.slavayank.com/mcp",
        "oauth": false,
        "headers": { "Authorization": "Bearer {env:HDNAVIGATOR_MCP_TOKEN}" }
      }
    }
  }
}
```

### 3. Token in the chat / tool argument — backward-compatible fallback

Nothing has to be installed: send the `hdn_...` token to the agent in chat, and the agent passes it as
the optional `token` argument. This is the legacy path and is kept for old clients. The agent should
offer to run the one-time setup command from variant 2 so that the next session no longer needs the
token in chat. Never repeat the token back, and never write it into project files.

## Ready-made setup command from the website

`https://hdnavigator.ru` → **API / MCP** generates the exact command for your account and harness
(Codex, OpenCode or a universal prompt) with your token already inserted. Copy it into the agent once;
the agent runs it, saves `HDNAVIGATOR_MCP_TOKEN` and configures the client. Restart the agent.

## Birth data format

```json
{ "year": 1990, "month": 5, "day": 21, "hour": 14, "minute": 35, "city": "Omsk", "country": "Russia" }
```

Timezone is resolved by HDnavigator after authentication, using city and country.

## Tools (8)

| Tool | Arguments | Notes |
| --- | --- | --- |
| `get_new_chart` | `year`, `month`, `day`, `hour`, `minute`, `city`, `country`, optional `name`, `gender`, `token` | Creates and saves a chart; charged |
| `import_chart_from_image` | `image` (base64 or data URL), optional `name`, `gender`, `values`, `directions`, `token` | Reads a bodygraph image, saves the chart; same 1 cent price as `get_new_chart`; returns the same structure as `get_saved_chart` |
| `list_saved_charts` | optional `limit`, `offset`, `token` | Free; returns `main_chart_id` and per-chart `is_main`; next offset = `offset + len(charts)` |
| `get_saved_chart` | `chart_id`, optional `token` | Free; ownership checked by HDnavigator; includes `is_main` |
| `get_transit` | `mode` (`general`/`personal`), optional `lang`, `timezone`, `at`, `token` | Paid; returns transit image and descriptions; personal mode also requires `mcp:read` |
| `get_composite` | `second_chart_id`, optional `first_chart_id`, `lang`, `token` | Paid; composite of two saved charts, first defaults to the main chart; returns inline JPEG and interaction channels |
| `get_dreamrave` | Optional `chart_id`, `lang`, `token` | Free sleep chart with inline JPEG and daytime comparison. Defaults to the main chart. |
| `lookup_human_design` | `kind` (gate, line, channel, center), `key` (e.g. `10.3`), optional `lang`, `token` | Free article text and direct source link |
| `get_reflector_cycle` | `period`, optional `chart_id`, `start_at`, `timezone`, `lang`, `token` | `prices` is a free quote. `week` or `month` purchases 16 or 64 lunar gate intervals at the website rate for an owned Reflector chart. Returns a saved calendar link. |
| `update_chart` | `chart_id`, `name` (1–100 characters) and/or `gender` (`male` or `female`), optional `token` | Free, requires write access. Omitted fields stay unchanged. |
| `set_main_chart` | `chart_id`, optional `token` | Free; changes the main chart (`main_bg_id`) to a saved chart owned by the user |

New charts, including bodygraph imports, cost **1 cent**, charged from your balance on the
`hdnavigator.ru` website. Successful transits and composites also cost 1 cent; unavailable,
incomplete or identical charts and failed calculations are not charged. You can create charts manually on the website for free and use the free MCP tools. Creating a missing chart plus its
composite costs 2 cents (2 ₽).

`token` is optional now: it is only a fallback for clients that cannot send an `Authorization` header.
Tool calls without either credential return an explicit authentication error.

## Errors

- `401` — token invalid/expired; `403` — access denied; `402` — insufficient balance (top-up link is returned);
- `404` — chart not found/not owned; `422` — invalid input; `429` — rate limit, not a balance problem.

---

<a id="russian"></a>

# HDnavigator MCP для Codex / OpenCode

**HDnavigator MCP 1.3.0** даёт ИИ-ассистенту **11 инструментов для Дизайна Человека**. Ассистент покажет бодиграф и объяснит тип, авторитет, профиль, центры, ворота и каналы на вашем языке.

- **Бесплатно** — найти статью в справочнике, сравнить ночную карту с дневной, посмотреть список карт, открыть бодиграф, изменить имя или пол, выбрать основную карту.
- **Лунный цикл Рефлектора** — узнать стоимость недели и месяца можно бесплатно. Оплаченный календарь сохраняется в профиле.
- **По 1 ₽ за успешный расчёт** — построить бодиграф по данным рождения, импортировать карту по изображению, рассчитать общий или персональный транзит, составить композит двух сохранённых карт.

- MCP-сервер: `https://mcp.slavayank.com/mcp`
- Сайт (токен, баланс, статистика): `https://hdnavigator.ru`
- Репозиторий: `https://github.com/Slavayank/hdnavigator-mcp`

## Быстрый старт — выберите харнес

Репозиторий (подходит для любого харнеса): **https://github.com/Slavayank/hdnavigator-mcp**
MCP-сервер: **`https://mcp.slavayank.com/mcp`**

**Команды, начинающиеся с `codex` или `npx codex-marketplace`, действуют только на Codex.** В OpenCode, Claude Code, Cursor и другие харнесы они ничего не устанавливают.

| Харнес | Универсальная команда |
| --- | --- |
| **Codex** | `npx codex-marketplace add Slavayank/hdnavigator-mcp --plugins --global` (или `--plugins --project`) |
| **OpenCode** | `opencode mcp add hdnavigator --url https://mcp.slavayank.com/mcp` — если CLI не установлен: `npx -y @opencode/cli mcp add hdnavigator --url https://mcp.slavayank.com/mcp` |
| **Любой другой MCP-клиент** | Добавьте удалённый сервер Streamable HTTP с URL `https://mcp.slavayank.com/mcp` |

Если клиент настраивается вручную:

```json
{
  "mcpServers": {
    "hdnavigator": { "url": "https://mcp.slavayank.com/mcp" }
  }
}
```

## Что происходит после установки

Агент сразу делает безобидный вызов (`list_saved_charts`). Сервер отвечает OAuth-челленджем (`401` + `WWW-Authenticate`), клиент **сам** начинает вход и печатает URL авторизации. Агент обязан скопировать этот URL дословно и дать его вам. Откройте его **в своём браузере на этом же компьютере** (внутренний браузер может быть без вашей сессии), при необходимости войдите и нажмите зелёную кнопку **«Разрешить»**. Локальный callback получит код — подключение готово, без меню и без вставки токена.

Если клиент не показал URL, выполните его команду входа и передайте показанный URL так же: `codex mcp login hdnavigator` (Codex) или `opencode mcp auth hdnavigator` (OpenCode).

## Запасной вариант — без OAuth и без браузера

Самый простой путь: получите токен `hdn_...` на `https://hdnavigator.ru` (регистрация + подтверждение email), пришлите его один раз в чат — агент сам сохранит его в конфиг клиента (Codex: `bearer_token_env_var`; OpenCode: заголовок `Authorization`) и переподключит сервер. Токен никогда не повторяется вслух. См. `skills/hdnavigator-chart-guide/SKILL.md`.

## Аутентификация: три варианта

Сервер работает в **dual-mode**: все три варианта вызывают одни и те же инструменты.

### 1. OAuth — рекомендуется, токен не попадает в чат

Агент входит через OAuth 2.1 (PKCE). Access-токен хранит клиент и отправляет его в заголовке
`Authorization`; модель его не видит.

```bash
# Codex
codex mcp login hdnavigator
# OpenCode
opencode mcp auth hdnavigator
```

**Важно:** если харнес открывает свой внутренний браузер без активной сессии HDnavigator, скопируйте
выведенный URL авторизации и откройте его в том браузере, где вы уже вошли на `https://hdnavigator.ru`.
Подтвердите доступ там — локальный слушатель (`http://127.0.0.1/...`) получит код, даже если страницу
открыли в другом браузере. Если харнес показывает готовый callback-URL, вставьте его в приглашение входа.

### 2. Статический токен в `Authorization` — без браузера

Получите токен на `https://hdnavigator.ru`: зарегистрируйтесь, подтвердите email, создайте токен `hdn_`.
Один раз сохраните его в переменную `HDNAVIGATOR_MCP_TOKEN` и укажите её клиенту. Агенту значение токена
не нужно.

**Codex** — в `~/.codex/config.toml`:

```toml
[mcp_servers.hdnavigator]
url = "https://mcp.slavayank.com/mcp"
bearer_token_env_var = "HDNAVIGATOR_MCP_TOKEN"
```

Windows: `setx HDNAVIGATOR_MCP_TOKEN "hdn_your_token_here"`;
macOS/Linux: `export HDNAVIGATOR_MCP_TOKEN="hdn_your_token_here"` в `~/.zshrc` / `~/.bashrc` / `~/.profile`.
Перезапустите агента: переменная читается только новыми сессиями.

**OpenCode**:

```bash
opencode mcp add hdnavigator --global --url https://mcp.slavayank.com/mcp --header 'Authorization=Bearer {env:HDNAVIGATOR_MCP_TOKEN}'
```

или в `opencode.json`: `{"mcp":{"servers":{"hdnavigator":{"type":"remote","url":"https://mcp.slavayank.com/mcp","oauth":false,"headers":{"Authorization":"Bearer {env:HDNAVIGATOR_MCP_TOKEN}"}}}}}`.

### 3. Токен в чате / аргументе — обратная совместимость

Ничего устанавливать не нужно: пришлите `hdn_...` агенту в чат, он передаст его необязательным
аргументом `token`. Это старый путь, он сохранён для прежних клиентов. Агент должен предложить выполнить
команду настройки из варианта 2, чтобы в следующей сессии токен больше не нужен был в чате. Никогда не
повторяйте токен и не записывайте его в файлы проекта.

## Готовая команда на сайте

На `https://hdnavigator.ru` → **API / MCP** для вашего аккаунта генерируется точная команда под ваш
харнес (Codex, OpenCode или универсальный промпт) с уже вставленным токеном. Скопируйте её агенту один
раз; агент сохранит `HDNAVIGATOR_MCP_TOKEN`, настроит клиент и перезапустится.

## Формат данных рождения

```json
{ "year": 1990, "month": 5, "day": 21, "hour": 14, "minute": 35, "city": "Omsk", "country": "Russia" }
```

Часовой пояс определяет HDnavigator после аутентификации по городу и стране.

## Инструменты (8)

| Инструмент | Аргументы | Особенность |
| --- | --- | --- |
| `get_new_chart` | `year`, `month`, `day`, `hour`, `minute`, `city`, `country`, опционально `name`, `gender`, `token` | Создаёт и сохраняет карту, платно |
| `import_chart_from_image` | `image` (base64 или data URL), опционально `name`, `gender`, `values`, `directions`, `token` | Распознаёт бодиграф по изображению и сохраняет карту; 1 ₽, как `get_new_chart`; ответ как у `get_saved_chart` |
| `list_saved_charts` | опционально `limit`, `offset`, `token` | Бесплатно; возвращает `main_chart_id` и `is_main` у карт; следующий offset = `offset + len(charts)` |
| `get_saved_chart` | `chart_id`, опционально `token` | Бесплатно; владельца проверяет HDnavigator; содержит `is_main` |
| `get_transit` | `mode` (`general`/`personal`), опционально `lang`, `timezone`, `at`, `token` | Платно; картинка транзита и описания; режиму personal нужен также `mcp:read` |
| `get_composite` | `second_chart_id`, опционально `first_chart_id`, `lang`, `token` | Платно; композит двух сохранённых карт, первая по умолчанию основная; inline JPEG и каналы взаимодействия |
| `get_dreamrave` | Опционально `chart_id`, `lang`, `token` | Бесплатная ночная карта с изображением и сравнением с дневной. По умолчанию используется основная карта. |
| `lookup_human_design` | `kind` (gate, line, channel, center), `key` (например, `10.3`), опционально `lang`, `token` | Бесплатный текст статьи и прямая ссылка на источник |
| `get_reflector_cycle` | `period`, опционально `chart_id`, `start_at`, `timezone`, `lang`, `token` | `prices` бесплатно покажет тарифы сайта. `week` или `month` оплачивает и сохраняет календарь на 16 или 64 лунных интервала. Доступно для карт Рефлекторов. |
| `update_chart` | `chart_id`, `name` (1–100 символов) и/или `gender` (`male` или `female`), опционально `token` | Бесплатно, требуется право записи. Пропущенные поля сохраняются. |
| `set_main_chart` | `chart_id`, опционально `token` | Бесплатно; меняет основную карту (`main_bg_id`) на сохранённую карту пользователя |

Новые карты, включая импорт по изображению, стоят **1 ₽**; плата списывается с баланса на сайте
`hdnavigator.ru`. Успешный транзит и композит тоже стоят 1 ₽; недоступные, неполные или одинаковые
карты и ошибки расчёта не оплачиваются. Вручную на сайте можно бесплатно создавать карты и работать с ними через бесплатные инструменты MCP. Новая карта вместе с её композитом стоит 2 ₽.

`token` теперь необязателен — это только fallback для клиентов, которые не умеют слать `Authorization`.
Вызов без токена и без заголовка возвращает явную ошибку аутентификации.

## Ошибки

- `401` — токен неверен/истёк; `403` — нет доступа; `402` — недостаточно баланса (возвращается ссылка);
- `404` — карта не найдена или не принадлежит аккаунту; `422` — неверные данные; `429` — лимит запросов, не баланс.
