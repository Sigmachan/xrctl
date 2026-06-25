# xrctl — Xiaomi Router conTroL ☕🛰️

Один CLI, чтобы рулить роутерами **Xiaomi** (на OpenWrt и на вендорных форках OpenWrt — IPQ5424/IPQ9554/AX9000/AX3000T/BE-серия) **с компа по SSH**. Связывает в одну команду:

- **роутер**: инфо, Wi-Fi, DHCP, проброс портов, бэкап, ребут;
- **скрытые фичи Xiaomi**: nvram-флаги (UART/SSH/Telnet/boot_wait), регион через `bdata`;
- **mihomo (Clash.Meta) TUN**: деплой/старт/стоп/статус/ноды/дашборд через встроенный Docker роутера;
- **VPN**: AmneziaWG WARP / WARP6 ([open-routerich](https://github.com/Sigmachan/open-routerich));
- **обход DPI**: youtubeUnblock + DoH + QUIC-блок (open-routerich);
- **панель**: [mochawrt](https://github.com/Sigmachan/mochawrt) (поставить / сделать дефолтной).

Зависимости: POSIX `sh` + системный `ssh` (+ `sshpass` для парольного входа). Linux/macOS. Совместим со старыми `ssh-rsa` хостключами Xiaomi из коробки.

---

## Установка

```sh
git clone https://github.com/Sigmachan/xrctl
install -m755 xrctl/xrctl ~/.local/bin/xrctl   # или /usr/local/bin
```

## Быстрый старт

```sh
xrctl add home --host 192.168.31.1 --user root --pass root   # добавить роутер
xrctl use home                                               # выбрать активный
xrctl info
```

```
model     : Qualcomm Technologies, Inc. IPQ5424 RDP466
firmware  : OpenWrt 18.06-SNAPSHOT (aarch64_cortex-a55_neon-vfpv4)
uptime    : 1d 8h   load 0.96 0.77 0.86
memory    : 1320 MB free / 1800 MB total
temp      : 66 C
lan ip    : 192.168.31.1
wan       : 94.230.164.10/28
```

Несколько роутеров: `xrctl ls`, переключение `xrctl use <name>`, разовая цель `xrctl -r office info`.

---

## Команды

| Группа | Команды |
|---|---|
| роутеры | `add` `ls` `use` `rm` `current` |
| устройство | `info` · `ssh [cmd]` · `reboot` · `backup [файл]` |
| сеть | `wifi [list\|set <i> k=v..]` · `clients` · `dhcp` · `fwd [list\|add ..\|del i]` |
| Xiaomi | `hidden [show\|nvram ..\|region [CC]\|ssh on\|off\|telnet on\|off]` |
| mihomo | `mihomo [status\|up\|down\|restart\|deploy <cfg>\|config push <cfg>\|nodes\|node [n]\|log\|dash\|ensure]` |
| vpn | `vpn [warp\|warp-manual\|warp6\|status]` |
| dpi | `dpi [on\|off\|status]` |
| панель | `panel [install\|default\|restore\|open]` |
| здоровье | `stack` |

### Примеры

```sh
xrctl wifi set 0 ssid=Sigmachan-RT key=новыйпароль enc=sae      # WPA3 + новый пароль
xrctl fwd add minecraft tcp 25565 192.168.31.50 25565          # проброс
xrctl hidden region RU                                          # снять CN-локап (ребут)
xrctl mihomo deploy ./config.yaml                              # развернуть mihomo TUN
xrctl mihomo node "🇳🇱 NL-1"                                    # выбрать ноду
xrctl dpi on                                                    # обход DPI
xrctl panel install && xrctl panel default                     # mochawrt на :80
xrctl stack                                                     # пульт всей домашней сети
```

---

## mihomo (Clash.Meta) TUN

`xrctl mihomo` работает через **вендорный Docker роутера** (`docker1.sock`) в TUN-режиме (интерфейс `Meta`, перехват TCP **и** UDP/QUIC без `tproxy`, которого нет на этих ядрах). `deploy` валидирует конфиг, запускает контейнер (`--network host --cap-add NET_ADMIN --device /dev/net/tun --restart always`), кладёт `FORWARD LAN→Meta ACCEPT`, конфиг — на USB. `ensure` — для cron-страховки. Дашборд yacd на `:9010/ui/`.

## Скрытые фичи

`xrctl hidden` читает/пишет `nvram` (uart_en/ssh_en/telnet_en/boot_wait) и регион (`bdata CountryCode`). Изменения nvram/региона применяются **после перезагрузки**; смена региона снимает заводской CN-локап каналов/мощности Wi-Fi. CLI спрашивает подтверждение на ребут.

---

## Безопасность

- Пароль роутера хранится в `~/.config/xrctl/routers/<name>.env` (chmod 600). Лучше — ключ: `--key ~/.ssh/id_ed25519`.
- `wifi set`, `vpn`, `dpi on/off`, `lan`, `region` меняют живую конфигурацию — CLI предупреждает там, где можно отвалиться от сети.
- Контроллеры/панели — только LAN (WAN закрыт фаерволом по умолчанию).

## Экосистема

- [mochawrt](https://github.com/Sigmachan/mochawrt) — веб-панель (Catppuccin Mocha) для роутера
- [open-routerich](https://github.com/Sigmachan/open-routerich) — обход DPI + AmneziaWG/WARP

MIT © Sigmachan
