<p align="center">
  <img src=".github/assets/banner.png" alt="Greenly — голосовые звонки друзьям" width="100%">
</p>

<p align="center">
  <a href="https://github.com/EXTERNALLY/Greenly/releases/latest"><img alt="Последний релиз" src="https://img.shields.io/github/v/release/EXTERNALLY/Greenly?include_prereleases&label=%D1%80%D0%B5%D0%BB%D0%B8%D0%B7&color=2f6fe8&style=flat-square"></a>
  <img alt="Android 8.0+" src="https://img.shields.io/badge/Android-8.0%2B-2f6fe8?style=flat-square&logo=android&logoColor=white">
  <a href="https://github.com/EXTERNALLY/Greenly/releases"><img alt="Загрузки" src="https://img.shields.io/github/downloads/EXTERNALLY/Greenly/total?label=%D0%B7%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%B8&color=2f6fe8&style=flat-square"></a>
  <img alt="Статус: бета" src="https://img.shields.io/badge/%D1%81%D1%82%D0%B0%D1%82%D1%83%D1%81-%D0%B1%D0%B5%D1%82%D0%B0-f0a020?style=flat-square">
</p>

<p align="center">
  <b>Русский</b> · <a href="README.en.md">English</a>
</p>

Greenly — приложение для голосовых звонков друзьям. Голос шифруется прямо на телефонах и идёт напрямую от собеседника к собеседнику, поэтому сервер его не слышит. Работает по Wi-Fi и через мобильный интернет. Рекламы, трекеров и платных функций нет.

<p align="center">
  <a href="https://github.com/EXTERNALLY/Greenly/releases/latest/download/Greenly.apk"><img alt="Скачать APK" src=".github/assets/download-ru.png" height="64"></a>
</p>

<table>
  <tr>
    <td width="25%"><img src=".github/assets/screenshots/friends.png" alt="Друзья"></td>
    <td width="25%"><img src=".github/assets/screenshots/profile.png" alt="Профиль"></td>
    <td width="25%"><img src=".github/assets/screenshots/call.png" alt="Звонок"></td>
    <td width="25%"><img src=".github/assets/screenshots/glass.png" alt="Тема «Жидкое стекло»"></td>
  </tr>
  <tr>
    <td align="center"><sub>Друзья и статусы</sub></td>
    <td align="center"><sub>Профиль с баннером и музыкой</sub></td>
    <td align="center"><sub>Звонок со сквозным шифрованием</sub></td>
    <td align="center"><sub>Тема «Жидкое стекло»</sub></td>
  </tr>
</table>

## Возможности

**Звонки**
- Звонки один на один и групповые, до 8 человек.
- Голос идёт напрямую между телефонами и шифруется сквозным шифрованием. Код безопасности на экране звонка позволяет убедиться, что посередине никого нет.
- Работает по Wi-Fi и через мобильный интернет. Если прямой путь закрыт, зашифрованные пакеты пересылаются через сервер, но сервер их не расшифровывает.
- Входящий звонок приходит, даже когда приложение свёрнуто. Можно выбрать мелодию и включить вибрацию.

**Профиль**
- Имя, уникальный ник, фото с рамкой, баннер (фото, GIF или видео), «О себе» и шрифт ника.
- Музыка в профиле: отрывок трека и обложка.
- Найти человека можно по полному нику. Заявки в друзья, блокировка и жалобы.

**Безопасность**
- Вход по коду из письма, без телефонного номера.
- Пароль, двухэтапная проверка (TOTP) и резервные коды — по желанию.
- Проверка устройства с помощью Android Key Attestation: боты и эмуляторы получают ограниченный режим.
- Фото с откровенным содержимым распознаются прямо на телефоне, ещё до загрузки на сервер.
- Список устройств, на которых выполнен вход: любое можно отключить удалённо.

**Оформление**
- Светлая и тёмная темы, восемь акцентных цветов и тема «Жидкое стекло».
- Десять языков интерфейса: русский, английский, украинский, белорусский, казахский, немецкий, испанский, французский, турецкий и португальский.
- Тот же вид на телефонах любых марок: шрифты и эмодзи встроены в приложение.

## Установка

1. Скачайте [`Greenly.apk`](https://github.com/EXTERNALLY/Greenly/releases/latest/download/Greenly.apk) со страницы [последнего релиза](https://github.com/EXTERNALLY/Greenly/releases/latest).
2. Откройте файл на телефоне. Если Android попросит, разрешите установку из этого источника.
3. Войдите по коду из письма и придумайте ник.

Новые версии встают поверх старой, ничего не теряется. Когда выходит обновление, приложение само предложит его установить.

**Требования:** Android 8.0 или новее, около 150 МБ свободного места, доступ к Wi-Fi или мобильному интернету.

## Проверка подлинности

Все сборки Greenly подписаны одним ключом. Перед установкой можно убедиться, что файл не подменён.

**Контрольная сумма.** Хеш SHA-256 каждого файла опубликован в `SHA256SUMS.txt` рядом с APK на странице релиза.

```bash
sha256sum -c SHA256SUMS.txt
```

**Сертификат подписи.** Команда из Android SDK показывает SHA-256 сертификата:

```bash
apksigner verify --print-certs Greenly.apk
```

Значение должно совпадать с этим:

```
d29640817f1f31439faf1ce09259a58aa76e0c6ddd4cb1240579671159575c6c
```

Android тоже сверяет подпись: обновление, подписанное другим ключом, поверх установленного приложения не встанет.

## Конфиденциальность

На сервере хранятся только данные аккаунта: профиль, друзья и уведомления. Содержимое разговоров не записывается, история звонков не ведётся. Подробнее — в [Политике конфиденциальности](https://externally.github.io/Greenly/legal/privacy.html).

## Поддержка

- **Ошибки и предложения** — через [Issues](https://github.com/EXTERNALLY/Greenly/issues/new/choose), по готовому шаблону.
- **Вопросы по аккаунту и восстановление доступа** — на [GreenlySupport@gmail.com](mailto:GreenlySupport@gmail.com) с почты, к которой привязан аккаунт.
- **Уязвимости** — только по почте, не в открытых Issues. Порядок описан в [SECURITY.md](SECURITY.md).

## Правовая информация

[Пользовательское соглашение](https://externally.github.io/Greenly/legal/terms.html) · [Политика конфиденциальности](https://externally.github.io/Greenly/legal/privacy.html) · [Лицензия](LICENSE) · [История изменений](CHANGELOG.md)

Greenly — закрытое программное обеспечение. В этом репозитории опубликованы релизы, документация и трекер обращений; исходный код не публикуется.

<sub>© 2026 Greenly. Все права защищены. Android — товарный знак Google LLC.</sub>
