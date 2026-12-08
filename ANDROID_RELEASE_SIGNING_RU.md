# Подготовка подписанной Android-версии для Google Play

## Важно

Для публикации нужен Android App Bundle (AAB), подписанный постоянным upload-ключом владельца. Не используйте временный CI-ключ и debug APK. Не отправляйте keystore или пароли в чат и не добавляйте их в GitHub-код.

Сохраните исходный файл keystore в двух защищённых местах. Потеря upload-ключа может осложнить выпуск обновлений.

## 1. Создание ключа на компьютере владельца

Нужен установленный JDK с программой `keytool`. В командной строке Windows выполните:

```bat
keytool -genkeypair -v -keystore "%USERPROFILE%\jak-upload-key.jks" -storetype JKS -keyalg RSA -keysize 2048 -validity 10000 -alias jak-upload
```

Придумайте надёжный пароль хранилища и пароль ключа. Запишите их в менеджер паролей. На вопросы о владельце сертификата отвечайте своими данными. Не публикуйте созданный файл `jak-upload-key.jks`.

Если Windows сообщает, что `keytool` не является командой, значит JDK не установлен или его папка `bin` не добавлена в PATH. Не скачивайте ключи с неизвестных сайтов.

## 2. Подготовка значения для GitHub

Откройте Windows PowerShell и выполните команду, заменив путь только если сохранили файл в другом месте:

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("$env:USERPROFILE\jak-upload-key.jks")) | Out-File -Encoding ASCII "$env:USERPROFILE\jak-upload-key-base64.txt"
```

Откройте созданный текстовый файл и скопируйте его содержимое. Это кодированная копия приватного ключа — обращайтесь с ней как с самим ключом. Не отправляйте её в чат и не публикуйте.

## 3. Добавление четырёх GitHub Actions secrets

Откройте репозиторий Sasha8KG/JOLAMANKENCHI → Settings → Secrets and variables → Actions → New repository secret. Создайте четыре секрета:

| Имя секрета | Значение |
|---|---|
| `JAK_KEYSTORE_BASE64` | Всё содержимое файла `jak-upload-key-base64.txt` |
| `JAK_KEYSTORE_PASSWORD` | Пароль хранилища из шага 1 |
| `JAK_KEY_ALIAS` | `jak-upload` |
| `JAK_KEY_PASSWORD` | Пароль ключа из шага 1 |

Не вводите эти значения в файлы репозитория, комментарии, Issues или чат.

## 4. Сборка

Workflow `.github/workflows/flutter-android.yml` умеет:
- проверять наличие и соответствие alias/пароля ключа;
- временно восстанавливать keystore только на GitHub Actions runner;
- собирать release AAB с вашим upload-ключом;
- публиковать AAB как артефакт `jol-aman-kenchi-play-aab`, только если все четыре секрета настроены.

Пока секреты не настроены, workflow создаёт только временный ключ для проверки сборки. Такой AAB не предназначен для Google Play. Debug APK также не предназначен для загрузки в Play Console.

## Текущий статус

Постоянный ключ ещё не создан и не добавлен в GitHub Secrets. Не загружайте сборки в Google Play до появления артефакта `jol-aman-kenchi-play-aab` и проверки его подписи.
