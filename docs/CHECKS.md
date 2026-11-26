# Проверки Environment Doctor 0.1

Документ описывает каждую проверку: что читает, правила статусов, рекомендацию и что
попадает в evidence. Профилей и привязки к продуктам нет: проверяется только машина и
её утилиты.

Общие правила:

- Проверка никогда не меняет систему. Единственная запись — проба `env.temp`
  (создать файл, записать байт, удалить); при ошибке это FAIL, не падение.
- Отсутствие ключа, файла или утилиты — WARN/SKIP, не исключение. Неожиданное
  исключение ловится в `CheckBase` и превращается в WARN с текстом.
- Evidence — только пути, версии, имена ключей. Без токенов, паролей и имён пользователей:
  пути профиля маскируются (`%USERPROFILE%`, `%LOCALAPPDATA%`, `%APPDATA%`) одной точкой
  в `CheckRunner`, поэтому маска действует в консоли, JSON и GUI.

## Система и рантаймы

### `os.version` — «OS»

| | |
|---|---|
| Читает | `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion`: `ProductName`, `CurrentBuildNumber`, `CurrentMajorVersionNumber`, `CurrentMinorVersionNumber`, `EditionID`, `DisplayVersion`, `UBR`; `Environment.Is64BitOperatingSystem`, `PROCESSOR_ARCHITECTURE` |
| FAIL | build < 18362 (ниже Windows 10 1903); 32-битная ОС |
| WARN | серверная редакция; версия Windows не определена |
| OK | Windows 10 1903+ / Windows 11, x64 |
| Evidence | `productName`, `build`, `edition`, `displayVersion`, `ubr`, `arch` |

На Windows 11 в реестре по-прежнему `ProductName = "Windows 10 Pro"`; имя исправляется по
build (`≥ 22000` → «Windows 11 …»).

### `os.arch` — «Архитектура»

| | |
|---|---|
| Читает | `PROCESSOR_ARCHITECTURE`, `Environment.Is64BitOperatingSystem/Is64BitProcess` |
| FAIL | x86 (32-битная ОС) или ARM64 |
| WARN | неизвестная архитектура; x64-ОС, но 32-битный процесс |
| OK | x64 |

### `runtime.dotnet-framework` — «.NET Framework»

| | |
|---|---|
| Читает | `HKLM\SOFTWARE\Microsoft\NET Framework Setup\NDP\v4\Full` → `Release` |
| WARN | ключа нет; Release < 528040 (ниже 4.8) |
| OK | 4.8 / 4.8.1 |
| Evidence | `release`, `version`, `key` |

### `runtime.dotnet-desktop` — «.NET Desktop»

| | |
|---|---|
| Читает | каталоги `%ProgramFiles%\dotnet\shared\Microsoft.WindowsDesktop.App\<version>` |
| WARN | runtime не найден; максимальная версия ниже 10.x |
| OK | Desktop Runtime 10.x+ |
| Evidence | `path`, `version`, `found` |

### `runtime.webview2` — «WebView2»

| | |
|---|---|
| Читает | `HKLM\SOFTWARE\WOW6432Node\Microsoft\EdgeUpdate\Clients\*` и `HKLM`/`HKCU` `\SOFTWARE\Microsoft\EdgeUpdate\Clients\*`: `name`, `pv` |
| WARN | не найден (PDF/HTML-часть приложений не заработает); версия старше 100 |
| OK | найден, версия ≥ 100 |
| Fix | ссылка на Evergreen-установщик WebView2 |
| Evidence | `version`, `registry` |

## Среда

### `env.temp` — «Temp»

| | |
|---|---|
| Читает | `TEMP`, затем `TMP`; пробная запись `EnvironmentDoctor-<guid>.tmp` |
| FAIL | переменная не задана; каталога нет; нет доступа на запись |
| OK | запись доступна (файл создан и удалён) |
| Evidence | `path`, `probe` |

### `env.powershell` — «PowerShell»

| | |
|---|---|
| Читает | `<Windows>\System32\WindowsPowerShell\v1.0\powershell.exe`, затем `-NoProfile -Command "$PSVersionTable.PSVersion.ToString()"` (таймаут 5 с) |
| WARN | powershell.exe не найден; версия < 5.1 |
| OK | Windows PowerShell 5.1+ (если команда недоступна — «версия не определена») |
| Evidence | `path`, `version`, `pwsh7` |

### `env.tools` — «Утилиты»

| | |
|---|---|
| Читает | запускает `cmd.exe /c "<команда> 2>&1"` для встроенного списка: `node --version`, `npm --version`, `python --version`, `pip --version`, `curl --version`, `tar --version`, `ssh -V`, `winget --version`, `java -version`, `pwsh --version`, `7z` и `rar` (таймаут 5 с на команду) |
| WARN | чего-то нет — в detail имена, например «нет: python, pip, java, PowerShell 7 (из 11)» |
| OK | все утилиты из списка отвечают |
| Evidence | `найдено`, `нет`, `версии` (`node=26.13.1; …`), `cmd` |
| Fix | «поставьте недостающие (winget install …) или проигнорируйте, если не нужны задаче» |

Особенности, которые важно не путать:

- `powershell` и `pwsh` — разные программы. Windows PowerShell 5.1 проверяется отдельной
  проверкой `env.powershell`; в списке утилит `pwsh` подписан как **«PowerShell 7»** —
  это отдельная установка, которой в Windows по умолчанию нет.
- Архиватор проверяется как «7-Zip **или** WinRAR»: сначала команды `7z`/`rar`, а если их нет
  в PATH — известные пути установки (`%ProgramFiles%\WinRAR\Rar.exe`,
  `%ProgramFiles%\7-Zip\7z.exe` и x86-варианты). Поэтому установленный WinRAR виден, даже
  если его нет в PATH.

FAIL не бывает сознательно: набор утилит зависит от задачи. Список встроен в
`ToolCatalog` (один массив в коде), файлов рядом с exe не требуется. Если утилита — заглушка
Microsoft Store (как `python` на этой машине), команда возвращает ошибку и она честно
попадает в «нет».

### `env.long-paths` — «Длинные пути»

| | |
|---|---|
| Читает | `HKLM\SYSTEM\CurrentControlSet\Control\FileSystem` → `LongPathsEnabled` |
| OK | `1` |
| WARN | `0` (пути > 260 символов могут ломать сборку и git); параметра нет |
| Fix | `Set-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem' LongPathsEnabled 1` |
| Evidence | `LongPathsEnabled`, `key` |

## Права и место

### `install.elevation` — «Права»

| | |
|---|---|
| Читает | `WindowsPrincipal.IsInRole(Administrator)` |
| OK | всегда: с правами — «запущен с правами администратора», без них — «обычные права — проверке администратор не нужен» |
| Пояснение | администратор нужен только для отдельных правок: включить длинные пути, ставить утилиты «для всех пользователей»; самой проверке он не нужен |
| Evidence | `elevated` |

Это пояснение, а не проблема: Doctor только читает, повышение прав ему не требуется.

### `install.disk` — «Диск»

| | |
|---|---|
| Читает | `DriveInfo` для системного диска (папка Windows) |
| FAIL | < 500 МБ |
| WARN | < 1 ГБ; свободное место не определилось |
| OK | ≥ 1 ГБ |
| Evidence | `root`, `freeBytes`, `totalBytes` |

## Инструменты разработчика

### `build.dotnet-sdk` — «.NET SDK»

| | |
|---|---|
| Читает | каталоги `%ProgramFiles%\dotnet\sdk\<version>` |
| FAIL | SDK нет |
| WARN | максимальная версия < 10 |
| OK | SDK 10/11 |
| Evidence | `path`, `version`, `found` |

### `build.msbuild` — «MSBuild»

| | |
|---|---|
| Читает | `vswhere.exe -latest -property installationPath`, затем `<VS>\MSBuild\Current\Bin\MSBuild.exe`; версия — `-version -nologo` |
| FAIL | MSBuild не найден |
| WARN | версия < 18; версия не определилась |
| OK | MSBuild 18+ |
| Evidence | `path`, `version`, `commandVersion` |

### `build.git` — «git»

| | |
|---|---|
| Читает | `git --version` (таймаут 5 с) |
| WARN | git не найден или не отвечает; версия < 2.30 |
| OK | git 2.30+ |
| Evidence | `version`, `output` |

### `build.git-auth` — «Вход git»

| | |
|---|---|
| Читает | `git config --get credential.helper` |
| WARN | helper не настроен (push не будет); git не найден |
| OK | helper настроен |
| Evidence | `helper`, `exitCode` |

Содержимое Credential Manager не читается никогда.

## Онлайн (только `--online`)

### `github.reach` — «GitHub»

| | |
|---|---|
| Читает | HTTPS GET `https://github.com` с таймаутом 5 с |
| FAIL | нет связи (DNS/сеть/сертификат) |
| WARN | таймаут; HTTP ≥ 400 |
| OK | HTTP 2xx/3xx |
| Evidence | `url`, `status`, `message` |

### `github.auth` — «Вход GitHub»

| | |
|---|---|
| Читает | факт настройки credential helper (не сами креды) |
| WARN | helper не настроен — pull/public работает, push нет |
| OK | helper настроен; содержимое Credential Manager намеренно не читается |
| Evidence | `credentialHelperConfigured`, `note` |

## Коды и итог

`summary` в JSON и итоговая строка считаются по фактическим статусам:
`exitCode = 1` при FAIL, `2` при WARN (или `1` при `--strict`), `0` при OK/SKIP.
