# HarrowedSpectre.github.io

Статический лендинг + OAuth-калбэк для интеграции **Long Story Short → AtlasVTT** (Obsidian-плагин).

- Лендинг: `https://HarrowedSpectre.github.io/`
- Страница возврата (redirect_uri): `https://HarrowedSpectre.github.io/atlas-lss-bridge/callback/`

После авторизации в LSS пользователь попадает на страницу возврата, которая открывает
`obsidian://lss-atlas-bridge/callback?code=...&state=...`, а плагин в Obsidian обменивает
код на токены комнаты (OAuth Authorization Code + PKCE).

Хостится на GitHub Pages.