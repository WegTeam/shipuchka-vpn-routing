# Shipuchka VPN Routing

Актуальная копия профилей маршрутизации RoscomVPN для Happ и INCY.

Из исходников изменено только поле `Name`:

- `RoscomVPN` -> `Shipuchka VPN`
- `RoscomVPN Whitelist` -> `Shipuchka VPN Whitelist`
- `RoscomVPN JSON` -> `Shipuchka VPN JSON`

Правила маршрутизации, DNS, URL geoip/geosite, порядок правил, списки DIRECT/PROXY/BLOCK и `LastUpdated` не изменялись.

## Happ

- `HAPP/DEFAULT.DEEPLINK` — автоматическое добавление и активация полного профиля (`happ://routing/onadd/...`). Этот же файл используется Remnawave.
- `HAPP/DEFAULT.MANUAL.DEEPLINK` — ручное добавление полного профиля (`happ://routing/add/...`).
- `HAPP/DEFAULT.JSON` — полный профиль в JSON.
- `WHITELIST` — вариант с прямым доступом только для сервисов/IP из белых списков РФ.
- `JSONSUB` — минимальный вариант с DNS и кастомными geoip/geosite без встроенных правил.

## Remnawave

Для `GITHUB_RAW_URL` используйте:

`https://raw.githubusercontent.com/WegTeam/shipuchka-vpn-routing/main/HAPP/DEFAULT.DEEPLINK`

Микросервис автообновления: https://github.com/lifeindarkside/Remnawave-Routing-update

## Источник

- https://github.com/hydraponique/roscomvpn-routing
- commit: `77c1c5f3caa4d95399c8c99938123edc34e01b3f`
