---
name: hdnavigator-chart-guide
description: Use when a user wants to create, retrieve, list, compare, or discuss Human Design charts through HDnavigator MCP.
---

# HDnavigator Chart Guide

Use the HDnavigator MCP tools whenever the user asks for a Human Design chart, bodygraph, saved
calculation, or interpretation based on HDnavigator data.

## After installation — automatic OAuth

When the MCP server has just been connected (or the user asks how to start), do **not** give a lecture
about menus and do **not** ask for a token yet:

1. Immediately call `list_saved_charts` with no `token` argument.
2. The unauthenticated call returns an OAuth `authorization_required` challenge. The client starts its
   native sign-in and prints an authorization URL (a long `https://hdnavigator.ru/oauth/authorize?...`
   link with `code_challenge`, `state` and a loopback `redirect_uri`).
3. **Copy that URL verbatim into a code block and show it to the user.** Say only: "Open this link in
   your own browser on this computer, log in to HDnavigator if needed, and click the green **Allow**
   button. The local callback will receive the code automatically."
4. Then wait for the user to confirm. Never expose the URL's query parameters in prose, never invent
   or shorten it.

If the client does not print a URL, start its sign-in command yourself and relay the printed URL the
same way: `codex mcp login hdnavigator` (Codex) or `opencode mcp auth hdnavigator` (OpenCode; if the
CLI is missing, `npx -y @opencode/cli mcp auth hdnavigator`). Do **not** tell the user to use `/mcps`
or settings menus — that is not needed and was removed from the docs.

Never ask for a token if OAuth succeeds. Never repeat a token back to the user.

## Fallback — user pastes a token in chat

If the user prefers the simplest path or the client cannot do MCP OAuth:

1. The user gets an `hdn_...` token at `https://hdnavigator.ru` (register + confirm email) and pastes
   it into the chat.
2. Use it as the optional `token` argument for the current session so it works immediately.
3. Also run the harness-specific setup so future sessions do not need it:
   - Codex: add `[mcp_servers.hdnavigator]` with `url = "https://mcp.slavayank.com/mcp"` and
     `bearer_token_env_var = "HDNAVIGATOR_MCP_TOKEN"` to `~/.codex/config.toml`, then `setx
     HDNAVIGATOR_MCP_TOKEN "hdn_..."` (Windows) or `export ...` in the shell profile (macOS/Linux);
   - OpenCode: add `"oauth": false` and `"headers": { "Authorization": "Bearer <token>" }` to the
     `hdnavigator` server in `opencode.json`, or run `opencode mcp add hdnavigator --global --url
     https://mcp.slavayank.com/mcp --header 'Authorization=Bearer {env:HDNAVIGATOR_MCP_TOKEN}'`;
   - any other client: put `Authorization: Bearer <token>` into its header settings.
4. Tell the user to restart the agent once. Never print or echo the token.

## Authentication

The MCP server is `https://mcp.slavayank.com/mcp` for every harness. The `codex ...` and
`opencode ...` commands below are examples for those two clients only; any other MCP client should
be configured with the server URL and its own OAuth sign-in (or an Authorization header with an
`hdn_` token if the client cannot do OAuth). Choose the first available method and do not ask the
user for a token if one is already configured.

### 1. OAuth (preferred)

If the harness supports MCP OAuth, ask it to sign in (`codex mcp login hdnavigator` or
`opencode mcp auth hdnavigator`) and call the tools without any token. The client keeps the access
token in the Authorization header; the model never sees it.

If the harness opens an embedded browser without an active HDnavigator session, tell the user to open
the printed authorization URL in **their own browser**, where they are logged in to
`https://hdnavigator.ru`, and approve there. The loopback callback still works. If a finished
callback URL is printed, paste it into the sign-in prompt.

### 2. Token from the environment

Check `HDNAVIGATOR_MCP_TOKEN` first. If it is set, the client sends it in the Authorization header,
so call the tools **without** the `token` argument. Do not ask the user again.

If the user pasted an `hdn_...` token in chat and it is not saved yet, run the one-time setup command
from the website (or the equivalent for this harness) so future sessions do not need the token:

- Codex: add `[mcp_servers.hdnavigator]` with `url = "https://mcp.slavayank.com/mcp"` and
  `bearer_token_env_var = "HDNAVIGATOR_MCP_TOKEN"` to `~/.codex/config.toml`;
- save it into the `HDNAVIGATOR_MCP_TOKEN` environment variable:
- Windows: `setx HDNAVIGATOR_MCP_TOKEN "hdn_..."`;
- macOS/Linux: append `export HDNAVIGATOR_MCP_TOKEN="hdn_..."` to `~/.zshrc` (or `~/.bashrc` / `~/.profile`);
- OpenCode: `opencode mcp add hdnavigator --global --url https://mcp.slavayank.com/mcp --header 'Authorization=Bearer {env:HDNAVIGATOR_MCP_TOKEN}'` and set `oauth: false` in the server config.

Then tell the user to restart the agent: a newly saved variable is only read by new sessions. For the
current session, use the token they sent in chat as the `token` argument.

### 3. Token argument (fallback)

If no Authorization header is configured, pass the `hdn_...` token as the optional `token` argument.
This is backward-compatible and works immediately, including the first session when the user just
pasted the token. After using it, offer to run the setup command from section 2.

Never repeat the token back to the user, never include it in final answers, and never write it into
project files, logs, or commits. If the user pasted a token into chat, you may mention that they can
rotate it later in their HDnavigator account.

## Tools

Use `get_new_chart` to create a new Human Design chart from exact birth data. Ask for missing birth
fields before calling: `year`, `month`, `day`, `hour`, `minute`, `city`, `country`. Add `token` only
when using fallback section 3.

Send birth data in English field names. Preserve city and country exactly as provided. The upstream
service resolves timezone after authentication.

Use `list_saved_charts` for the user's library. It is paginated with `limit` and `offset`; the next
offset is `offset + limit`. The list response includes top-level `main_chart_id` and each chart has
`is_main`, so the main chart can be identified directly without guessing. `get_saved_chart` also
returns `is_main`. Use `get_saved_chart` with a numeric `chart_id` when the user selects a saved chart.
Both are free; `get_new_chart` consumes balance.

Use `import_chart_from_image` when the user supplies a bodygraph image or screenshot to save and
discuss. Pass the image as base64 or a data URL (`image`, PNG/JPEG/WebP up to 8 MB); an optional
`name` is allowed. The image is read on HDnavigator, its birth-time interval is used to create the
chart, and the response has the same structure as `get_saved_chart`. It costs the same 1 cent as
`get_new_chart`, charged from the user's balance on the hdnavigator.ru website; an already saved
chart is returned without charge. MCP can be used for free if bodygraphs are added manually through
the form on the website. If the response has
`status: "yellow"`, no chart was created yet: relay the returned `values`, `flags`, `directions` and
`reason` to the user, ask them to check the highlighted activations against the image, then retry
`import_chart_from_image` with corrected `values` (26 entries, Design then Personality) and optional
`directions` (4 characters `L`/`R`/`?`); the image is not needed on that retry. `status: "red"` means
the image could not be read; ask for a clearer screenshot showing all 13 activations on both sides.

Use `get_composite` for a composite of two saved charts owned by the signed-in user. Pass
`second_chart_id`; omit `first_chart_id` to use the user's main chart, or pass both IDs explicitly
for a pair such as two named people. Resolve names through `list_saved_charts` and ask the user to
choose if several charts match a name before calling this paid tool. Use `lang: "ru"` or `"en"`.
The call costs 1 cent (1 ₽) only on success: unavailable, incomplete or identical charts and failed
calculations are not charged. If the second chart does not exist yet, offer `get_new_chart` or
`import_chart_from_image` and name the total price: 2 cents (2 ₽) for a new chart plus its composite.

The composite response includes an inline JPEG and structured data. Show the image first, using
`first.color` and `second.color` to explain which colour belongs to which person (two-colour gates
are active in both charts). Summarize type, authority, definition, defined and open centers. A
composite has no profile of its own — do not copy either participant's profile. Explain channels by
interaction: `electromagnetism` (each has one gate; these are exactly `new_channels`), `dominance`
(one has the full channel, the other has neither gate), `compromise` (one has the full channel, the
other has one of its gates), `partnership` (both have the full channel). Use `full_channel_in`,
`first_gates`, `second_gates` and `sources` to show each person's contribution. If `new_channels` is
empty, say no channels are created only by combining the charts. Translate returned descriptions
into the user's language and do not repeat the paid call for the same pair.

For `get_new_chart` and `import_chart_from_image`, pass optional `name` (1–100 characters)
and `gender` (`male` or `female`) when supplied. Never infer gender from a name. Keep the
fields when submitting corrected activations. Existing charts retain their saved metadata.

Use `update_chart` to change the name or gender of a saved chart for free. Resolve `chart_id`
from the library and clarify ambiguous matches. Send only the requested fields, at least one.
Requires `mcp:charts:write` or an API token. Confirm the returned chart and `changed` status.
The birth details and main chart stay unchanged.

Use `set_main_chart` when the user asks to make a saved chart their main chart. Resolve the chart ID
from `list_saved_charts`; if the title is ambiguous, confirm which chart before changing it. The call
is free, requires write access (`mcp:charts:write` for OAuth), changes only the authenticated user's
main chart (`users.main_bg_id`) and returns the new chart plus `previous_main_chart_id` and `changed`.
Mention that the main chart is used by personal transit and as the default first chart in
`get_composite`. Do not call it repeatedly without a new user request.

Use `get_dreamrave` for the sleep chart of an owned BodyGraph. Use `chart_id` from the saved list or
omit it for the main chart. Show the private JPEG, link to `page_url` and explain the comparison
with the daytime chart. This call is free.

Use `lookup_human_design` for free reference material. Supply `kind` and a string `key`, e.g.
`gate` and `10`, `line` and `10.3`, `channel` and `10-20`, or `center` and `Sacral`.
Summarize the article in the requested language and include its `source_url`.

Use `get_reflector_cycle` for an owned Reflector chart. Pass `period=prices` for a free quote
in RUB. For a purchase, tell the user the current price for their chosen period and obtain
agreement before calling with `week` (16 lunar gate intervals) or `month` (64).
Omit `chart_id` for the main chart. Optional `start_at` is an ISO timestamp with seconds and
offset, `timezone` is an IANA zone. Show the actual interval dates, time zone, price and the
saved calendar link. Use the existing result for follow-up questions. Never automatically
repeat a paid call after a timeout. All three tools accept `lang` set to `ru` or `en`.

## Response Style

When a chart response contains `image_url`, show the bodygraph image first:

```markdown
![Human Design bodygraph](https://example.com/images/bodygraphs/1.png)
```

Then show `page_url`, summarize type, strategy, authority, profile, definition, centers, gates,
channels, incarnation cross and variables. Treat returned descriptions as authoritative; translate
them into the user's language without changing meaning. Do not dump raw JSON unless explicitly asked.

## Errors

- `401`/`403` — token rejected; if using fallback, offer to configure the Authorization header;
- `402` — insufficient balance; include the top-up link if returned;
- `404` — chart not found or not owned; `422` — correct birth data or chart id;
- `429` — rate limit; suggest retrying later. It never means insufficient balance.
