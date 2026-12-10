<div align="center">

# Twitch Drops

**Приложение для просмотра Twitch Drops на Windows**

Собирайте награды Twitch, ставьте игры в очередь и следите за прогрессом из одного окна.

[![Скачать Twitch Drops для Windows](https://img.shields.io/badge/%D0%A1%D0%BA%D0%B0%D1%87%D0%B0%D1%82%D1%8C%20%D0%B4%D0%BB%D1%8F%20Windows-9146FF?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Glory-star/TwitchDrops-Farmer/releases/latest/download/TwitchDrops-portable.zip)

[![Последняя версия](https://img.shields.io/github/v/release/Glory-star/TwitchDrops-Farmer?label=%D0%92%D0%B5%D1%80%D1%81%D0%B8%D1%8F&color=9146ff)](https://github.com/Glory-star/TwitchDrops-Farmer/releases/latest)
![Платформа](https://img.shields.io/badge/%D0%9F%D0%BB%D0%B0%D1%82%D1%84%D0%BE%D1%80%D0%BC%D0%B0-Windows_x64-303449)
[![Скачивания ZIP](https://img.shields.io/endpoint?url=https%3A%2F%2Fshieldcn.dev%2Fgithub%2Fdownloads-asset%2FGlory-star%2FTwitchDrops-Farmer%2FTwitchDrops-portable.zip%2Fshields.json&label=%D0%A1%D0%BA%D0%B0%D1%87%D0%B8%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F%20ZIP&color=9146ff)](https://github.com/Glory-star/TwitchDrops-Farmer/releases)
[![Скачивания EXE](https://img.shields.io/endpoint?url=https%3A%2F%2Fshieldcn.dev%2Fgithub%2Fdownloads-asset%2FGlory-star%2FTwitchDrops-Farmer%2FTwitchDrops.exe%2Fshields.json&label=%D0%A1%D0%BA%D0%B0%D1%87%D0%B8%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F%20EXE&color=9146ff)](https://github.com/Glory-star/TwitchDrops-Farmer/releases)

[Страница загрузки / Download page](https://glory-star.github.io/TwitchDrops-Farmer/) · [История версий](https://github.com/Glory-star/TwitchDrops-Farmer/releases) · [Українська](#українська) · [English](#english)

</div>

## Для чего нужен Twitch Drops

Twitch Drops — портативное Windows-приложение для просмотра трансляций, за которые Twitch выдаёт награды. Оно полезно, когда вы участвуете в нескольких кампаниях и хотите настроить порядок игр, видеть оставшееся время и свернуть просмотр в трей.

1. Вы указываете приоритетные игры и решаете, можно ли просматривать другие кампании после них.
2. Приложение подбирает подходящий канал и открывает трансляцию в плеере Twitch.
3. Twitch засчитывает просмотр по правилам кампании. Приложение показывает подтверждённые Twitch минуты и при включённом автополучении запрашивает выдачу доступных наград.

Для некоторых наград Twitch требует привязать игровой аккаунт. Наличие кампании в списке само по себе не означает, что подходящий канал сейчас в эфире или что награда уже доступна.

## Возможности

- **Очередь игр.** Выбирайте приоритеты и разрешайте переход к другим кампаниям после них.
- **Просмотр в трее.** Окно можно скрыть, пока Twitch продолжает начислять минуты.
- **Подтверждённый прогресс.** Приложение показывает минуты по данным Twitch и может автоматически забирать доступные награды.
- **Отдельные профили.** Для разных аккаунтов можно использовать отдельные папки с настройками и статистикой.

## Первый запуск

1. Скачайте **TwitchDrops-portable.zip** из [официального раздела Releases](https://github.com/Glory-star/TwitchDrops-Farmer/releases/latest).
2. В Проводнике нажмите на архив правой кнопкой → **Извлечь всё**. Выберите отдельную папку, например `%USERPROFILE%\TwitchDrops`. Если скачали `TwitchDrops.exe` отдельно, сначала переместите его в эту папку. Запускайте файл из распакованной папки.
3. Перед запуском проверьте `TwitchDrops.exe` антивирусом. В Проводнике нажмите на файл правой кнопкой → **Проверить с помощью Microsoft Defender**. В Windows 11 пункт может быть в меню **Показать дополнительные параметры**. [Инструкция Microsoft](https://support.microsoft.com/en-us/windows/experience/scan-an-item-with-windows-security).
4. Если антивирус **сообщил об угрозе**, не запускайте файл. Если файл помещён в карантин, оставьте его там. Сообщите автору версию приложения и название обнаружения.
5. Запустите `TwitchDrops.exe`, нажмите **«Войти в Twitch»** и следуйте инструкции в браузере. Затем выберите игры и нажмите **«Начать просмотр»**.

Храните приложение в одной папке. При стандартном запуске рядом с ним создаётся папка `data` для настроек и профиля. Для запуска достаточно обычных прав пользователя.

## Вход, данные и обновления

### Как подключить аккаунт Twitch

**Скриншоты входа**

| Шаг 1. Нажмите «Войти в Twitch» в главном окне | Шаги 2–4. Перетащите кнопку на панель закладок, откройте Twitch и подтвердите подключение |
| --- | --- |
| <a href="./01-open-sign-in.jpg"><img src="./01-open-sign-in.jpg" width="360" alt="Шаг 1. Нажмите «Войти в Twitch» в главном окне"></a> | <a href="./02-bookmark-and-twitch.jpg"><img src="./02-bookmark-and-twitch.jpg" width="360" alt="Шаги 2–4. Перетащите кнопку на панель закладок, откройте Twitch и подтвердите подключение"></a> |


**Что передаётся при входе.** Закладка передаёт локальному приложению токен действующей сессии Twitch и, если он есть, идентификатор устройства Twitch. Пароль, коды двухфакторной аутентификации, история браузера, закладки и данные других сайтов в этом шаге не передаются. Токен позволяет приложению действовать от имени аккаунта в рамках сессии Twitch, поэтому храните папку `data` у себя.

1. В приложении нажмите **«Войти в Twitch»**. В браузере по умолчанию откроется локальная страница подключения на этом компьютере.
2. Перетащите кнопку подключения с этой страницы на панель закладок браузера. Если панель скрыта, воспользуйтесь подсказкой на странице.
3. Откройте Twitch по кнопке на странице подключения. Если вход уже выполнен, переходите дальше. Если Twitch запросит пароль, вводите его только на сайте Twitch.
4. На вкладке Twitch нажмите добавленную закладку и подтвердите передачу сессии локальному приложению. Сессия даёт приложению доступ к аккаунту для проверки прогресса и получения наград. Подтверждайте передачу только при подключении, которое вы начали сами.
5. Когда приложение подтвердит вход, закройте страницу подключения и удалите временную закладку. При следующих запусках приложение использует сохранённую сессию, пока она действительна. Храните папку профиля у себя.

- **Вход через Twitch.** Пароль вводится на сайте Twitch в обычном браузере. По инструкции на локальной странице вы подтверждаете передачу сохранённой сессии Twitch приложению на этом компьютере. Сессия нужна, чтобы Twitch мог показать ваш прогресс и обработать получение наград. Подключайте только свой аккаунт и держите папку профиля у себя.
- **Данные профиля.** При стандартном запуске папка `data` рядом с `TwitchDrops.exe` хранит настройки, статистику и данные браузерного профиля. Для разных аккаунтов используйте отдельные профили. Если делитесь программой, отправляйте архив из Releases, без своей папки `data`.
- **Первая загрузка.** Официальные сборки публикуются в этом репозитории в разделе Releases. Перед первым запуском используйте проверку антивирусом из инструкции выше. Папка для приложения нужна для порядка и хранения данных профиля.
- **Встроенные обновления.** Приложение скачивает релиз с GitHub, проверяет подпись файла с версией и сверяет контрольную сумму скачанного EXE перед заменой. Проверка подтверждает происхождение и целостность обновления. У Windows своя проверка издателя, описанная [ниже](#предупреждение-windows-smartscreen).

## Предупреждение Windows SmartScreen

Если у скачанного `TwitchDrops.exe` нет подписи издателя Windows, SmartScreen при запуске может показать «Система Windows защитила ваш компьютер» или указать «Неизвестный издатель». Это предупреждение о репутации файла или издателя. Если антивирус обнаружит угрозу, он сообщит об этом отдельно. [Документация Microsoft](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation).

## Проверка обновлений

Встроенное обновление проверяет цифровую подпись файла с версией и контрольную сумму скачанного `TwitchDrops.exe` перед установкой. Так приложение проверяет подлинность и целостность пакета. Проверка файла антивирусом при первом скачивании выполняется отдельно.

## Обновления

Откройте **Настройки → Дополнительно → Проверить обновления**. Там же можно включить автообновление. При включённой настройке приложение установит подписанную сборку после остановки просмотра и перезапустится с тем же профилем.

## Українська

### Для чого потрібен Twitch Drops

Twitch Drops — портативна програма для Windows x64, яка допомагає переглядати трансляції з нагородами Twitch. Вона підбирає канали за пріоритетами ігор, показує підтверджені Twitch хвилини та може забирати доступні нагороди, якщо ввімкнено автоматичне отримання нагород. Вікно можна згорнути в системний трей. Для різних акаунтів можна створювати окремі профілі.

Нагороди залежать від правил кампанії та наявності відповідного каналу в ефірі. Для деяких нагород Twitch вимагає прив’язати ігровий акаунт.

### Перший запуск

1. Завантажте [TwitchDrops-portable.zip](https://github.com/Glory-star/TwitchDrops-Farmer/releases/latest/download/TwitchDrops-portable.zip) з офіційного випуску.
2. У Провіднику натисніть архів правою кнопкою миші й виберіть **Видобути все**. Видобудьте файли в окрему папку, наприклад `%USERPROFILE%\TwitchDrops`. Якщо завантажили EXE окремо, спочатку перемістіть його в цю папку. Запускайте EXE звідти, поза архівом.
3. Перед запуском перевірте файл антивірусом. У Провіднику натисніть EXE правою кнопкою миші та виберіть **Перевірити за допомогою Microsoft Defender**. У Windows 11 ця команда може бути в меню **Показати додаткові параметри**. [Інструкція Microsoft](https://support.microsoft.com/en-us/windows/experience/scan-an-item-with-windows-security).
4. Якщо антивірус виявив загрозу, не запускайте файл. Якщо файл у карантині, залиште його там. Повідомте автору версію програми й назву виявленої загрози.
5. Запустіть `TwitchDrops.exe` зі звичайними правами користувача. Натисніть кнопку входу в Twitch і виконайте інструкції в браузері. Потім виберіть ігри та почніть перегляд.

### Вхід і дані профілю

#### Як підключити акаунт Twitch

**Знімки екрана для входу**

| Крок 1. Натисніть кнопку входу в Twitch у головному вікні | Кроки 2–4. Перетягніть кнопку на панель закладок, відкрийте Twitch і підтвердьте підключення |
| --- | --- |
| <a href="./01-open-sign-in.jpg"><img src="./01-open-sign-in.jpg" width="360" alt="Крок 1. Натисніть кнопку входу в Twitch у головному вікні"></a> | <a href="./02-bookmark-and-twitch.jpg"><img src="./02-bookmark-and-twitch.jpg" width="360" alt="Кроки 2–4. Перетягніть кнопку на панель закладок, відкрийте Twitch і підтвердьте підключення"></a> |


**Що передається під час входу.** Закладка передає локальній програмі токен чинної сесії Twitch і, якщо він є, ідентифікатор пристрою Twitch. Пароль, коди двофакторної автентифікації, історія браузера, закладки та дані інших сайтів на цьому кроці не передаються. Токен дозволяє програмі діяти від імені акаунта в межах сесії Twitch, тому зберігайте папку `data` в себе.

1. У програмі натисніть кнопку входу в Twitch. У браузері за замовчуванням відкриється локальна сторінка підключення на цьому комп’ютері.
2. Перетягніть кнопку підключення зі сторінки на панель закладок. Якщо панель прихована, скористайтеся підказкою на сторінці.
3. Відкрийте Twitch кнопкою на сторінці підключення. Якщо ви вже ввійшли, переходьте далі. Якщо Twitch запитає пароль, вводьте його лише на сайті Twitch.
4. На вкладці Twitch натисніть додану закладку й підтвердьте передавання сесії локальній програмі. Сесія дає програмі доступ до акаунта для перевірки прогресу й отримання нагород. Підтверджуйте передавання лише для підключення, яке ви розпочали самі.
5. Після підтвердження входу закрийте сторінку підключення й видаліть тимчасову закладку. Під час наступних запусків програма використовує збережену сесію, доки вона дійсна. Зберігайте папку профілю в себе.

Вводьте пароль на сайті Twitch у звичайному браузері. На локальній сторінці ви підтверджуєте передавання сесії Twitch програмі на цьому комп’ютері. Сесія потрібна для перевірки прогресу й отримання нагород. За стандартного запуску налаштування, статистика та дані браузерного профілю зберігаються в папці `data` поруч із EXE. Якщо ділитеся програмою, надсилайте посилання на офіційний випуск, без папки `data`.

### SmartScreen і оновлення

Якщо завантажений EXE не має підпису видавця Windows, SmartScreen може попередити про невідому програму або видавця. Це перевірка репутації. Про виявлення загрози антивірус повідомляє окремо. [Документація Microsoft](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation).

Виберіть **Налаштування → Додатково → Перевірити оновлення**. Там само можна ввімкнути автоматичні оновлення. Перед встановленням програма перевіряє підпис файла з версією та контрольну суму EXE. Автоматичне встановлення відбувається після зупинки перегляду, після чого програма відкривається з тим самим профілем.

## English

### What Twitch Drops does

Twitch Drops is a portable Windows x64 app for watching streams that offer Twitch rewards. It selects channels based on your game priorities, shows watch time confirmed by Twitch, and can claim available rewards if auto-claim is enabled. You can minimize the window to the system tray and use separate profiles for different accounts.

Rewards depend on campaign rules and whether an eligible channel is live. Some rewards require linking a game account to Twitch.

### First run

1. Download [TwitchDrops-portable.zip](https://github.com/Glory-star/TwitchDrops-Farmer/releases/latest/download/TwitchDrops-portable.zip) from the official release.
2. In File Explorer, right-click the ZIP and choose **Extract All**. Extract it into a dedicated folder such as `%USERPROFILE%\TwitchDrops`. If you download the EXE separately, move it into that folder first. Run the EXE from the extracted folder, outside the ZIP.
3. Scan the file with your antivirus before running it. In File Explorer, right-click the EXE and choose **Scan with Microsoft Defender**. On Windows 11, this option may be under **Show more options**. [Microsoft instructions](https://support.microsoft.com/en-us/windows/experience/scan-an-item-with-windows-security).
4. If your antivirus reports a threat, leave the file unopened. If the file is quarantined, leave it there. Send the author the app version and the detection name.
5. Run `TwitchDrops.exe` as a standard user. Select the Twitch sign-in button and follow the instructions in your browser. Then choose your games and start watching.

### Sign-in and profile data

#### How to connect your Twitch account

**Sign-in screenshots**

| Step 1. Select the Twitch sign-in button in the main window | Steps 2–4. Drag the button to the bookmarks bar, open Twitch, and confirm the connection |
| --- | --- |
| <a href="./01-open-sign-in.jpg"><img src="./01-open-sign-in.jpg" width="360" alt="Step 1. Select the Twitch sign-in button in the main window"></a> | <a href="./02-bookmark-and-twitch.jpg"><img src="./02-bookmark-and-twitch.jpg" width="360" alt="Steps 2–4. Drag the button to the bookmarks bar, open Twitch, and confirm the connection"></a> |


**What is shared during sign-in.** The bookmark sends the current Twitch session token and, if available, the Twitch device identifier to the local app. This step does not send your password, two-factor authentication codes, browsing history, bookmarks, or data from other websites. The token lets the app act as your account within that Twitch session, so keep your `data` folder private.

1. Select the Twitch sign-in button in the app. A local setup page on this computer opens in your default browser.
2. Drag the connect button from the setup page to your browser’s bookmarks bar. If the bar is hidden, follow the tip on the setup page.
3. Open Twitch using the button on the setup page. If you are already signed in, continue. If Twitch asks for your password, enter it only on the Twitch website.
4. On the Twitch tab, click the bookmark and confirm sharing your Twitch session with the local app. This session gives the app account access to check progress and claim rewards. Confirm only when you initiated the connection yourself.
5. Once the app confirms sign-in, close the setup page and remove the temporary bookmark. The app reuses the saved session on later launches while it remains valid. Keep your profile folder private.

Enter your password on the Twitch website in your regular browser. The local setup page asks you to confirm sharing your Twitch session with the app on this computer. The session lets the app check your progress and claim rewards. By default, settings, statistics, and browser profile data are stored in the `data` folder next to the EXE. Share the official release link and keep your `data` folder private.

### SmartScreen and updates

If the downloaded EXE has no Windows publisher signature, SmartScreen may warn about an unrecognized app or publisher based on reputation. Your antivirus reports a threat detection separately. [Microsoft documentation](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation).

Open **Settings → Advanced → Check for updates**. You can also enable automatic updates there. Before installing an update, the app verifies the signature on the release information and checks the downloaded EXE against its checksum. Automatic installation waits for viewing to stop, then the app restarts with the same profile.


---

**GloryStar** · Портативные сборки для Windows x64
