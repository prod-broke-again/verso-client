<p align="center">
  <a href="https://versocode.tech">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.png">
      <img alt="Verso Code" src="assets/logo-light.png" height="50">
    </picture>
  </a>
</p>

<p align="center">
  <strong>Local-first агентский харнесс на вашем железе — десктоп, терминальный TUI, браузерный мост и биометрический пульт на Android.</strong>
</p>

<p align="center">
  <a href="https://github.com/prod-broke-again/verso-client/releases/latest"><img alt="Последний релиз" src="https://img.shields.io/github/v/release/prod-broke-again/verso-client?style=flat-square&label=release&color=6FE3B4&labelColor=121418"></a>
  <img alt="Платформы" src="https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Android-1E232A?style=flat-square&labelColor=121418">
  <img alt="Архитектура" src="https://img.shields.io/badge/architecture-Local--First%20%C2%B7%20BYOK%20%C2%B7%20Rust-1E232A?style=flat-square&labelColor=121418">
  <a href="https://versocode.tech"><img alt="Сайт" src="https://img.shields.io/badge/live%20preview-versocode.tech-6FE3B4?style=flat-square&labelColor=121418"></a>
</p>

<p align="center">
  <strong>Русский</strong> &nbsp;·&nbsp;
  <a href="README.en.md">English</a> &nbsp;·&nbsp;
  <a href="https://github.com/prod-broke-again/verso-client/releases/latest">Скачать</a> &nbsp;·&nbsp;
  <a href="#инструкции">Инструкции</a> &nbsp;·&nbsp;
  <a href="https://versocode.tech">Интерактивное превью</a>
</p>

---

**Verso** объединяет десктопную среду разработки, терминальный клиент (`verso` TUI / CLI), браузерный мост и мобильное приложение для Android вокруг одного Rust-ядра. Вы подключаете свои ключи AI-провайдеров (BYOK): запросы уходят напрямую с вашего устройства без посредников, агент работает с локальным проектом под защитой точек отката и правил доступа, а следить за сессией и подтверждать опасные команды отпечатком пальца можно прямо с телефона.

> [!NOTE]
> В этом репозитории публикуются готовые сборки, инструкции и заметки к релизам (исходный код закрыт). Интерактивный макет интерфейса можно посмотреть на **[versocode.tech](https://versocode.tech)**.

---

## Скачать

Актуальные установщики — на странице **[Releases](https://github.com/prod-broke-again/verso-client/releases/latest)**:

| Платформа | Пакет | Примечание |
| :--- | :--- | :--- |
| **Windows x64** | `Verso_<версия>_x64-setup.exe` | Десктоп + автообновление. Без сертификата Microsoft (SmartScreen: *Подробнее → Выполнить*). |
| **macOS Apple Silicon** | `Verso_<версия>_aarch64.dmg` | Для чипов M1–M4 (`arm64`), ad-hoc подпись без нотариализации (Intel Mac не поддерживается). |
| **Android ARM64** | `Verso_<версия>_aarch64.apk` | Мобильный пульт и клиент чатов (Android 7.0+, вне Google Play). |
| **Verso CLI / TUI** | `verso-cli-<версия>-windows-x64.zip` | Терминальный TUI и headless-режим для Windows x64. |
| **Linux / iOS** | — | Публичные сборки для Linux и iOS пока не выпускаются. |

---

## Что внутри харнесса

- **Десктоп (Windows и macOS):** режимы `Chat`, `Work` и строгий `Plan Mode` (блокирует любые правки до одобрения плана), многопапочные проекты, перевод долгих команд и тестов **в фон** на ходу без блокировки чата, а также **теневые чекпоинты** — мгновенный откат файлов (`/undo`) без мусорных коммитов в вашем `.git`.
- **Параллельные сабагенты:** быстрые read-only разведчики `explore`, контекстный `fork` и кодеры `coder` в изолированных `git worktree` — харнесс сам сверяет текстовый отчёт кодера с фактическим `git diff` и никогда не сливает ветку вслепую.
- **Android-пульт с криптоподписью (P-256 Keystore):** живой стрим шагов и диффов с домашнего ПК без VPN, очередь промптов, управление фоновыми сабагентами и биометрическое подтверждение опасных команд аппаратным ключом телефона (подпись проверяет сам ПК).
- **Встроенный браузер и расширение Chrome:** компактные AX-снимки страницы вместо тяжёлого сырого HTML, перехват консоли и сети, список доверенных доменов и авто-пауза, если вы перехватили вкладку мышкой.
- **Терминальный TUI и CLI (`verso`):** общая локальная база сессий с десктопом, боковые вопросы без засорения контекста (`/btw`), ревью диффа (`/review`), аудит промпта (`/doctor prompt-audit`) и неинтерактивный запуск `verso -p` (`stream-json`).
- **Свои ключи и кастомизация:** нативная поддержка **OpenAI**, **Anthropic**, **Google Gemini**, **DeepSeek**, **OpenRouter** и локальной **Ollama**; выбор глубины мышления модели; потоковая голосовая диктовка с автоочисткой; поддержка **MCP**, **Hooks**, **Skills** и правил проекта (`AGENTS.md` / `CLAUDE.md`).

---

## Приватность коротко

- **Local-first:** для локальной работы аккаунт не нужен; база SQLite и ключи хранятся на вашем устройстве. Запросы к моделям идут напрямую провайдеру — сервер Verso не вызывает LLM.
- **Key Vault:** без синхронизации ключи не покидают устройство; при включённом Vault sync сервер хранит только шифротекст (`Argon2id` + `XChaCha20-Poly1305`), расшифровать который можно только вашей фразой восстановления или с доверенного устройства.
- **Облачная синхронизация:** при её включении тексты чатов, diff, команды и вывод терминала передаются и хранятся на сервере Verso под защитой TLS и шифрования дисков (это **не** E2EE — на клиенте шифруются только ключи провайдеров).
- **Безопасность команд:** команды исполняются с правами пользователя ОС без системной песочницы; режимы `Ask` / `AutoRead` / `AllowAll`, allowlist и список защищённых путей (`.git/`, `.env*`, `.vscode/`, `AGENTS.md`, `.verso/`) работают как защитные барьеры.

---

## Инструкции

1. **[Быстрый старт и настройка ключей](docs/ru/getting-started.md)** — установка, обход SmartScreen/Gatekeeper, подключение провайдеров и диктовки.
2. **[Десктоп, чекпоинты и сабагенты](docs/ru/harness-and-agents.md)** — режимы Work и Plan, фоновые процессы, откат изменений, MCP, Hooks и Skills.
3. **[Android-пульт и браузерный мост](docs/ru/android-and-browser.md)** — QR-сопряжение с ПК, биометрические подписи P-256 и расширение Chrome.
4. **[Терминальный TUI и CLI](docs/ru/cli-and-tui.md)** — слэш-команды терминала и автоматизация через `verso -p`.
5. **[Приватность и модель безопасности](docs/ru/privacy-and-security.md)** — хранение данных, криптография Key Vault и защищённые пути.

Баг-репорты и идеи — в **[GitHub Issues](https://github.com/prod-broke-again/verso-client/issues)**. Управление устройствами — на **[versocode.tech/account](https://versocode.tech/account)**.
