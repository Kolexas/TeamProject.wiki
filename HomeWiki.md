**Recommendation Engine**

**Описание проекта**

**Recommendation Engine** — это система, которая предоставляет пользователям персонализированные банковские рекомендации на основе набора статических и динамических правил. Рекомендации доступны через REST API и Telegram-бота. Менеджеры могут управлять правилами и отслеживать статистику их срабатывания. Система поддерживает работу с внешними сервисами для мониторинга и управления кэшем.

**Стек технологий**

- Java 17
- Spring Boot
- PostgreSQL
- Caffeine Cache
- Telegram Bot API
- Swagger / OpenAPI
- Maven
- Docker (опционально)

**Роли и акторы**

- **Пользователь** — получает рекомендации через API и Telegram-бот.
- **Менеджер** — управляет динамическими правилами и анализирует статистику.
- **Внешняя система** — отправляет команды для сброса кэша и получения метрик.

**Структура документации**

| **Раздел** | **Описание** |
| --- | --- |
| [Требования: User Stories + НФТ](file:///C:\Users\andre\Desktop\Java\teamproject\project_wiki_docs\%D0%A2%D1%80%D0%B5%D0%B1%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F.md) | Описание пользовательских историй и нефункциональных требований |
| [Диаграмма вариантов использования](file:///C:\Users\andre\Desktop\Java\teamproject\project_wiki_docs\%D0%94%D0%B8%D0%B0%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B0_%D0%B2%D0%B0%D1%80%D0%B8%D0%B0%D0%BD%D1%82%D0%BE%D0%B2_%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F.md) | Диаграмма акторов и их взаимодействий с системой |
| [Архитектура и компоненты](file:///C:\Users\andre\Desktop\Java\teamproject\project_wiki_docs\%D0%90%D1%80%D1%85%D0%B8%D1%82%D0%B5%D0%BA%D1%82%D1%83%D1%80%D0%B0.md) | Описание архитектуры приложения |
| [REST API документация](file:///C:\Users\andre\Desktop\Java\teamproject\project_wiki_docs\openapi-spec.yaml) | Список всех доступных API-эндпоинтов |
| [Установка и запуск](file:///C:\Users\andre\Desktop\Java\teamproject\project_wiki_docs\%D0%A2%D1%80%D0%B5%D0%B1%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F_%D0%B4%D0%BB%D1%8F_%D1%80%D0%B0%D0%B7%D0%B2%D0%B5%D1%80%D1%82%D1%8B%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F.md) | Инструкции по сборке и запуску проекта |
