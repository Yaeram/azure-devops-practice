# azure-devops-practice
# Практика 4: Azure DevOps (Темы 4.1–4.2)

- **Организация / проект:** `Ajairam` / `PartsUnlimited`
- **Агент:** `MARIAPC` (пул `Default`, self-hosted)

## Выполненная работа
- **Тема 4.1 (CI):** настроен и запущен конвейер сборки, опубликован артефакт `drop`. Шаг `VSTest` отключён из-за жёсткой привязки шаблона к отсутствующей Visual Studio 2015, версия NuGet адаптирована под актуальное окружение.
- **Тема 4.2 (YAML CI/CD):** настроен многостадийный `azure-pipelines.yml` с передачей артефакта `drop`. Облачное развёртывание (`AzureResourceGroupDeployment`, `AzureRmWebAppDeployment` / `Web App + SQL`) и Задача 5 в портале Azure пропущены из-за отсутствия активной подписки Azure; выкладка выполнена локально на агенте `MARIAPC` (в том числе в `C:\deploy\PartsUnlimited`).

## Файлы и скриншоты
- `azure-pipelines.yml` — итоговая конфигурация конвейера
- Скриншоты прогонов и окружения приложены в корне репозитория
