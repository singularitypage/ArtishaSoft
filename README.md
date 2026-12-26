# ArtishaSoft — всё ПО Artisha в одном месте

Каталог приложений Artisha для **Android, Windows и Linux**. Код каждого проекта хранится в собственном репозитории и подключён сюда как git submodule: структура по платформам не дублирует историю и релизы.

## Android

| Приложение | Исходники | Описание |
|---|---|---|
| **ArtishaVPN** (Artisha Connect) | [ArtishaVPN-Android](https://github.com/singularitypage/ArtishaVPN-Android) | VPN-клиент: Kotlin/Jetpack Compose, ArtishaCore 1.0.0, sing-box. |
| **ArtishaVPN Engineer** | [ArtishaVPN-Engineer](https://github.com/singularitypage/ArtishaVPN-Engineer) | Админ-центр и управление подписками. |
| **ArtishaGlow** | [ArtishaGlow](https://github.com/singularitypage/ArtishaGlow) | Управление BLE-лентами и гирляндами. |
| **ArtishaVPN Updates** | [ArtishaVPN-updates](https://github.com/singularitypage/ArtishaVPN-updates) | Публичный канал обновлений Android-клиента. |

## Windows

| Приложение | Исходники | Описание |
|---|---|---|
| **ArtishaConnect** | [ArtishaConnect-Desktop](https://github.com/singularitypage/ArtishaConnect-Desktop) | Настольный клиент Windows; общий исходник с Linux-версией. |
| **ArtishaGlow** | [ArtishaGlow](https://github.com/singularitypage/ArtishaGlow) | Windows-приложение управления BLE-светом. |
| **JK BMS Monitor** | [jkbms-monitor](https://github.com/singularitypage/jkbms-monitor) | Монитор батареи JK BMS. |

## Linux

| Приложение | Исходники | Описание |
|---|---|---|
| **ArtishaConnect** | [ArtishaConnect-Desktop](https://github.com/singularitypage/ArtishaConnect-Desktop) | Linux x86_64: AppImage, .deb, .rpm, tar.gz; сборка в `tools/build-linux.sh`. |

## Как получить всё сразу

```bash
git clone --recurse-submodules https://github.com/singularitypage/ArtishaSoft.git
```

> ArtishaConnect и ArtishaGlow кроссплатформенные: они намеренно подключены в папках обеих поддерживаемых платформ.

## Сайты — отдельно от ПО

- [Singularity](https://github.com/singularitypage/Singularity) — официальный сайт романа «Сингулярность».
- [FinalHoursOfSingularity](https://github.com/singularitypage/FinalHoursOfSingularity) — сайт-компаньон книги.
- [ArtishaVPN-Site](https://github.com/singularitypage/ArtishaVPN-Site) — сайт и личный кабинет ArtishaVPN; отдельный проект и отдельный репозиторий.
- [ArtishaVPN-Updates](https://github.com/singularitypage/ArtishaVPN-updates) — релизы Android.
- [ArtishaConnect-Desktop Releases](https://github.com/singularitypage/ArtishaConnect-Desktop/releases) — релизы Windows и Linux.
