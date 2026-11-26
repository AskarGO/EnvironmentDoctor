# Environment Doctor 0.1.0

Первый публичный релиз: read-only проверка готовности Windows-машины.

## Что внутри

- `environment-doctor-0.1.0.zip` — portable-сборка (CLI + окно + `EnvironmentDoctor.Core.dll`,
  README, `docs\CHECKS.md`, `START.txt`). Установщика нет: распаковал и запустил.
- `environment-doctor-0.1.0.zip.sha256` — SHA-256 архива.
- `manifest.json` — версия, размер и хеш.

## Что проверяет

15 проверок (17 с `--online`), без привязки к конкретным приложениям: ОС и архитектура,
.NET Framework, .NET Desktop, WebView2, `%TEMP%`, PowerShell, утилиты (node, npm, python,
pip, curl, tar, ssh, winget, java, PowerShell 7, архиватор 7-Zip/WinRAR), длинные пути,
права, свободное место, .NET SDK, MSBuild, git, вход GCM.

Утилиты ищутся и по PATH процесса, и по системному PATH из реестра — установленное после
запуска консоли тоже находится.

## Требования

- Windows 10 1903+ (build 18362) или Windows 11, x64.
- .NET Framework 4.8 (входит в Windows 10/11).
- Администратор не нужен.

## Установка

1. Скачать `environment-doctor-0.1.0.zip` из ассетов этого релиза.
2. Распаковать в любую папку.
3. Запустить `EnvironmentDoctor.App.exe` или `EnvironmentDoctor.Cli.exe`.

Проверка целостности:

```powershell
Get-FileHash .\environment-doctor-0.1.0.zip -Algorithm SHA256
```

## Коды возврата

0 — всё OK; 2 — только WARN; 1 — есть FAIL (или WARN при `--strict`); 3 — ошибка запуска.

## Известные ограничения

- Только Windows x64.
- Утилиты проверяются по фиксированному списку: «нет» = «не найдено», а не «сломано».
- Нет автоисправлений: программа только печатает рекомендации.
