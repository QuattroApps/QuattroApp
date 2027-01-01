# Quattro VPN

Официальные установочные файлы клиента **Quattro VPN** (версия **0.37.0**).

## Скачать приложение

| Платформа | Прямая ссылка на скачивание | Примечание |
| --- | --- | --- |
| **Android / Android TV** | [**Скачать Quattro VPN для Android (.apk)**](https://github.com/QuattroApps/QuattroApp/releases/download/v0.37.0/Quattro-0.37.0-universal.apk) | 78.4 МБ — Android 7.0+ и Android TV, универсальный установщик |
| **Windows** | [**Скачать Quattro VPN для Windows (.exe)**](https://github.com/QuattroApps/QuattroApp/releases/download/v0.37.0/Quattro-0.37.0-Setup.exe) | 28.7 МБ — Windows 10 / 11 (64-bit), установка без перезагрузки |
| **Linux (Ubuntu / Debian)** | [**Скачать .deb**](https://github.com/QuattroApps/QuattroApp/releases/download/v0.37.0/quattro-vpn_0.37.0_amd64.deb) | 24.4 МБ — Debian, Ubuntu, Mint, Pop!_OS |
| **Linux (Fedora / RHEL / openSUSE)** | [**Скачать .rpm**](https://github.com/QuattroApps/QuattroApp/releases/download/v0.37.0/quattro-vpn-0.37.0-1.x86_64.rpm) | 32.0 МБ — Fedora, RHEL, Rocky, openSUSE |
| **Linux (Arch / Manjaro)** | [**Скачать .pkg.tar.zst**](https://github.com/QuattroApps/QuattroApp/releases/download/v0.37.0/quattro-vpn-0.37.0-1-x86_64.pkg.tar.zst) | 26.3 МБ — Arch, Manjaro, CachyOS, SteamOS |
| **Linux (Универсальный)** | [**Скачать AppImage**](https://github.com/QuattroApps/QuattroApp/releases/download/v0.37.0/Quattro-0.37.0-x86_64.AppImage) | 29.8 МБ — запускается без установки на любом дистрибутиве |
| **macOS (Apple Silicon / Intel)** | [**Скачать Quattro VPN для macOS (.pkg)**](https://github.com/QuattroApps/QuattroApp/releases/download/v0.37.0/Quattro-0.37.0-macOS.pkg) | 79.8 МБ — macOS 13+, Apple Silicon (M1–M4) и Intel (тестовая сборка без подписи Apple) |
| **iOS** | *Скоро* | На стадии подготовки и оформления подписи Apple |

### Краткая инструкция по установке
- **Android / Android TV:** скачайте `.apk`, откройте файл и разрешите установку из выбранного источника. При обновлении поверх старой версии удалять приложение не нужно — подписка и избранное сохранятся.
- **Windows:** скачайте и запустите `Quattro-0.37.0-Setup.exe`. Если появится окно Windows Defender SmartScreen, нажмите **«Подробнее» -> «Выполнить в любом случае»**.
- **macOS:** скачайте `Quattro-0.37.0-macOS.pkg` и откройте двойным кликом. Поскольку сборка пока без подписи Apple Developer, macOS покажет предупреждение: нажмите **«Готово»** → откройте **Системные настройки → Конфиденциальность и безопасность** → внизу нажмите **«Всё равно открыть»** и пройдите установщик (либо выполните в Терминале: `xattr -d com.apple.quarantine ~/Downloads/Quattro-0.37.0-macOS.pkg && open ~/Downloads/Quattro-0.37.0-macOS.pkg`). После установки приложение открывается без предупреждений.
- **Linux:** установите пакет для вашего дистрибутива (`sudo apt install ./quattro-vpn_0.37.0_amd64.deb`, `sudo dnf install ./quattro-vpn-0.37.0-1.x86_64.rpm`, `sudo pacman -U ./quattro-vpn-0.37.0-1-x86_64.pkg.tar.zst`) или запустите `Quattro-0.37.0-x86_64.AppImage` (`chmod +x`).

<details>
<summary>Облегчённые сборки Android по архитектуре, образ macOS (.dmg), архив Linux и контрольные суммы (SHA-256)</summary>

- **Android ARM64 (`arm64-v8a`, 31.9 МБ — современные смартфоны):** [Quattro-0.37.0-arm64-v8a.apk](https://github.com/QuattroApps/QuattroApp/releases/download/v0.37.0/Quattro-0.37.0-arm64-v8a.apk)
- **Android ARMv7 (`armeabi-v7a`, 32.5 МБ — старые 32-битные смартфоны и приставки):** [Quattro-0.37.0-armeabi-v7a.apk](https://github.com/QuattroApps/QuattroApp/releases/download/v0.37.0/Quattro-0.37.0-armeabi-v7a.apk)
- **Android x86_64 (`x86_64`, 33.1 МБ — эмуляторы и планшеты):** [Quattro-0.37.0-x86_64.apk](https://github.com/QuattroApps/QuattroApp/releases/download/v0.37.0/Quattro-0.37.0-x86_64.apk)
- **macOS образ диска (`.dmg`, 89.2 МБ — альтернатива `.pkg`):** [Quattro-0.37.0-macOS.dmg](https://github.com/QuattroApps/QuattroApp/releases/download/v0.37.0/Quattro-0.37.0-macOS.dmg)
- **Linux универсальный архив (`.tar.gz`, 32.3 МБ):** [quattro-vpn-0.37.0-linux-x86_64.tar.gz](https://github.com/QuattroApps/QuattroApp/releases/download/v0.37.0/quattro-vpn-0.37.0-linux-x86_64.tar.gz)
- **Arch Linux `PKGBUILD`:** [PKGBUILD](https://github.com/QuattroApps/QuattroApp/releases/download/v0.37.0/PKGBUILD)
- **SHA-256 контрольные суммы:** [SHA256SUMS.txt](https://github.com/QuattroApps/QuattroApp/releases/download/v0.37.0/SHA256SUMS.txt)

</details>

---

[Все релизы и полный список изменений](https://github.com/QuattroApps/QuattroApp/releases/latest)
