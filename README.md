# Environment Doctor

Небольшая read-only утилита для Windows: за один прогон отвечает на вопрос
**«система готова и располагает нужными утилитами?»**.

Ничего не устанавливает, не скачивает, не правит реестр и ACL — только читает и
показывает, чего не хватает, с готовой рекомендацией.

![Окно Environment Doctor](screenshots/gui-system.png)

## Требования

| | |
|---|---|
| ОС | Windows 10 1903+ (build 18362) или Windows 11, только **x64** |
| Runtime | .NET Framework 4.8 — уже есть в Windows 10/11 |
| Права | обычный пользователь; администратор не нужен |
| Пакеты | ничего доустанавливать не надо |

## Установка

1. Скачайте `environment-doctor-0.1.0.zip` из раздела **Releases**.
2. Распакуйте в любую папку, например `D:\Programs\Environment Doctor`.
3. Запустите `EnvironmentDoctor.App.exe` (окно) или `EnvironmentDoctor.Cli.exe` (консоль).

Установщика нет — это portable-сборка. Ярлык на рабочем столе можно сделать вручную:
правый клик по `EnvironmentDoctor.App.exe` → «Отправить» → «Рабочий стол (создать ярлык)».

Проверка целостности файла:

```powershell
Get-FileHash .\environment-doctor-0.1.0.zip -Algorithm SHA256
# сравните с environment-doctor-0.1.0.zip.sha256 из релиза
```

## Что проверяет

15 проверок (17 с `--online`), без привязки к конкретным приложениям:

| Проверка | Что показывает |
|---|---|
| ОС и архитектура | Windows 10 1903+ / Windows 11, x64 (x86/ARM64 — FAIL) |
| .NET Framework | 4.8+ |
| .NET Desktop | Desktop Runtime 10.x+ (для framework-dependent WPF) |
| WebView2 | WebView2 Runtime и версия |
| TEMP | `%TEMP%` доступен на запись (пробная запись) |
| PowerShell | Windows PowerShell 5.1+ |
| Утилиты | node, npm, python, pip, curl, tar, ssh, winget, java, PowerShell 7, архиватор (7-Zip/WinRAR) — что есть, версии, откуда взято |
| Длинные пути | `LongPathsEnabled` (пути > 260 символов) |
| Права | пояснение: для проверки администратор не нужен |
| Диск | свободное место на системном диске (< 500 МБ — FAIL, < 1 ГБ — WARN) |
| .NET SDK | SDK 10/11 |
| MSBuild | MSBuild 18+ из Visual Studio |
| git | git 2.30+ |
| Вход git | настроен ли credential helper (GCM) |
| GitHub *(только `--online`)* | HTTPS до github.com; факт настройки входа |

Утилиты ищутся не только по PATH текущего процесса, но и по системному PATH из реестра —
поэтому установленное после запуска консоли тоже видно.

## Коды возврата

| Код | Значение |
|---|---|
| 0 | всё OK (SKIP допустим) |
| 2 | есть WARN, FAIL нет |
| 1 | есть FAIL (или WARN при `--strict`) |
| 3 | ошибка запуска / неверные аргументы |

## Консоль

```text
EnvironmentDoctor.Cli.exe                 проверка системы
EnvironmentDoctor.Cli.exe --json          JSON в stdout (схема environment-doctor/1)
EnvironmentDoctor.Cli.exe --output r.json записать JSON в файл
EnvironmentDoctor.Cli.exe --strict        WARN считать провалом (для CI)
EnvironmentDoctor.Cli.exe --online        добавить проверку github.com
EnvironmentDoctor.Cli.exe --verbose       показать evidence: пути, версии, источники
EnvironmentDoctor.Cli.exe --no-color      без цветов
```

Журнал: `%TEMP%\EnvironmentDoctor-YYYYMMDD-HHmmss.log` (или `--log <файл>`).

## Приватность

- Read-only: единственная запись — временная проба в `%TEMP%`, которая сразу удаляется.
- Сеть — только при явном `--online`; один GET к github.com без токена.
- Credential Manager, токены и пользовательские документы не читаются.
- Пути с именем пользователя в отчёте маскируются (`%USERPROFILE%`, `%LOCALAPPDATA%`,
  `%APPDATA%`), поэтому JSON можно прикладывать к issue.

## Ограничения

- Только Windows x64; Windows 7/8 и 32-бит не поддерживаются.
- Утилиты проверяются по фиксированному списку; «нет» означает «не найдено», а не
  «сломано» — набор нужных утилит зависит от задачи.
- Автолечение не входит в 0.1: программа печатает команду, но не выполняет её.

## Исходный код и лицензия

Исходный код не публикуется. Условия использования — в [LICENSE.md](LICENSE.md).

Нашли проблему или есть предложение — создайте issue в этом репозитории.
