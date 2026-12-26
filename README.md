<a href="https://github.com/maksim-katafalk/ghostgram-build/releases/tag/v13.5.8"><img src=".github/ghostgram-header.png" width="100%" alt="Ghostgram для iOS — неофициальная сборка"></a>

<p align="center">
  <strong>Ghostgram 13.5</strong> &nbsp;·&nbsp; Сборка 8 &nbsp;·&nbsp; iOS 15+ &nbsp;·&nbsp; arm64
</p>
<p align="center">
  <a href="https://github.com/maksim-katafalk/ghostgram-build/releases/download/v13.5.8/Ghostgram-Local-8.ipa"><strong>↓ Скачать IPA (84,5 МиБ)</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/maksim-katafalk/ghostgram-build/releases/tag/v13.5.8">Релиз</a> &nbsp;·&nbsp;
  <a href="https://github.com/maksim-katafalk/ghostgram-build/actions/runs/51993160783">GitHub Actions</a>
</p>

[Ghostgram](https://github.com/ichmagmaus111/ghostgram) — неофициальный клиент Telegram с расширенными настройками приватности, историей правок сообщений и темами оформления. Все эти функции собраны в разделе **Настройки → Ghostgram**.

Эту версию можно подписать своим сертификатом и запустить без доступа к исходной App Group и iCloud. Репозиторий содержит сценарий сборки и готовый IPA.

<details>
<summary><strong>English · Download and installation</strong></summary>

[Download Ghostgram 13.5 for iOS](https://github.com/maksim-katafalk/ghostgram-build/releases/download/v13.5.8/Ghostgram-Local-8.ipa) and re-sign the IPA with your own certificate and provisioning profile before installing. The included signature is for CI only. For a second copy, choose a distinct bundle ID supported by your profile. Keep that ID when updating.

Build 8 fixes a CloudKit crash at launch and stores sign-in tokens locally. Without an authorized App Group the app uses a private directory and Keychain. Widgets and other extensions may still need a shared container. This is an independent build of [Ghostgram](https://github.com/ichmagmaus111/ghostgram/tree/3d21282cdfde03d8f0abf18cb98a35954b87b256).

</details>

## Установка на iPhone

1. [Скачайте Ghostgram-Local-8.ipa](https://github.com/maksim-katafalk/ghostgram-build/releases/download/v13.5.8/Ghostgram-Local-8.ipa) и откройте файл в приложении для подписи, например Feather.
2. Выберите сертификат и профиль подписи. **Для второй копии** укажите отдельный Bundle ID, который разрешён профилем. При обновлении сохраните идентификатор установленной копии.
3. Подпишите IPA и установите приложение. Встроенная тестовая подпись для установки на iPhone не подходит.

## Как работает сборка 8

| Компонент | Как работает |
| --- | --- |
| Запуск и вход | CloudKit отключён. Это устраняет вылет при обращении к `CKContainer.default()` после переподписи. Токены входа хранятся локально. |
| Хранилище | Если App Group доступна, приложение использует общий контейнер. Иначе оно сохраняет данные в отдельном каталоге и использует приватную связку ключей. |
| Фоновые задачи | После смены Bundle ID приложение планирует только те задачи, которые iOS разрешила зарегистрировать. |

> [!NOTE]
> Без общей App Group виджеты и другие расширения могут не получить доступ к данным приложения.

<details>
<summary><strong>Как проверить SHA-256 до переподписи</strong></summary>

Сохраните [SHA256SUMS.txt](https://github.com/maksim-katafalk/ghostgram-build/releases/download/v13.5.8/SHA256SUMS.txt) рядом с IPA. На macOS выполните в этой папке команду `shasum -a 256 -c SHA256SUMS.txt`. Ожидаемый результат — `Ghostgram-Local-8.ipa: OK`.

```text
b7aa840a87d29defe969b15196fca233cf08485ed55a8843d4c2877696e05b5a
```

После переподписи контрольная сумма изменится.

</details>

## Исходный код и сборка

[Сценарий сборки](https://github.com/maksim-katafalk/ghostgram-build/blob/335865a4cdf612937b2882565961420e3e949a86/.github/workflows/ghostgram.yml) загружает [Ghostgram на коммите `3d21282`](https://github.com/ichmagmaus111/ghostgram/tree/3d21282cdfde03d8f0abf18cb98a35954b87b256), применяет изменения и собирает IPA через Bazel. [Запуск №8](https://github.com/maksim-katafalk/ghostgram-build/actions/runs/51993160783) выполнен на Apple Silicon с macOS 26. Для повторной сборки в своём форке откройте **Actions → Ghostgram IPA → Run workflow** и выберите `macos-26`.

Приложение основано на [Telegram для iOS](https://github.com/TelegramMessenger/Telegram-iOS) и распространяется под [GNU GPL v2](https://github.com/ichmagmaus111/ghostgram/blob/3d21282cdfde03d8f0abf18cb98a35954b87b256/LICENSE). Сторонние компоненты сохраняют свои лицензии. Иконка на обложке взята из [исходников Ghostgram](https://github.com/ichmagmaus111/ghostgram/blob/3d21282cdfde03d8f0abf18cb98a35954b87b256/Telegram/Telegram-iOS/GhostgramAppIcon.xcassets/AppIconLLC.appiconset/Ghostgram.png).
