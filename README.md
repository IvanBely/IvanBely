# Иван Беляков · Java и Python

**Разрабатываю Telegram-ботов, интеграции и сервисы автоматизации.** Помогаю принимать заявки, синхронизировать расписания и собирать данные из нескольких источников. С 2023 года работаю в коммерческой разработке. Занимался банковскими платежами через СБП и аналитикой продаж в ритейле.

[**Обсудить проект в Telegram**](https://t.me/Ivan_punchman) · [Демо Calendar Sync](https://ivanbely.github.io/calendar-sync/?demo) · [Демо Job Hunter](https://ivanbely.github.io/job-hunter/)

## Проекты для клиентов

| [Calendar Sync](https://github.com/IvanBely/calendar-sync) | [Job Hunter](https://github.com/IvanBely/job-hunter) |
| :--- | :--- |
| <a href="https://ivanbely.github.io/calendar-sync/?demo"><img src="https://raw.githubusercontent.com/IvanBely/calendar-sync/main/docs/week.png" width="420" alt="Открыть недельное расписание Calendar Sync"></a> | <a href="https://ivanbely.github.io/job-hunter/"><img src="https://raw.githubusercontent.com/IvanBely/job-hunter/main/docs/dashboard-preview.webp" width="420" alt="Открыть подборку Job Hunter"></a> |
| **На заказ для психолога.** Личная встреча в Google Calendar закрывает время для записи в Doctolib. В Google видна занятость без имён клиентов. Синхронизацию проверил в пилоте на рабочем аккаунте. | **Разработка по бартеру.** Объявления из Telegram и с сайтов попадают в единую ленту. Повторы объединяются, статус отклика сохраняется. Сам использую сервис для поиска заказов. |
| [Открыть календарь →](https://ivanbely.github.io/calendar-sync/?demo) · [Архитектура](https://github.com/IvanBely/calendar-sync#как-устроено) | [Попробовать поиск →](https://ivanbely.github.io/job-hunter/) · [Исходники](https://github.com/IvanBely/job-hunter) |

Обе демонстрации открываются в браузере на вымышленных данных. Код клиентской интеграции Calendar Sync закрыт.

## Как проверяю надёжность

Что произойдёт, если платёж прошёл, ответ потерялся и приложение повторило запрос? В демонстрационном [Wallet](https://github.com/IvanBely/wallet-service) я отправил **100 запросов на одно пополнение** через два экземпляра сервиса. На локальном стенде баланс изменился **один раз**. [Посмотреть сценарий проверки](https://github.com/IvanBely/wallet-service/blob/main/scripts/two-instances.py)

## Как работаю

Пришлите пример того, что сейчас делаете вручную, и желаемый результат. Согласуем первую версию, срок, цену и способ проверки. Покажу рабочий сценарий, помогу запустить его на вашем сервере и передам исходники с инструкцией. Дальнейшие доработки можно согласовать отдельно.

<details>
<summary><strong>Опыт в команде и технологии</strong></summary>

- Проектирую API и бизнес-логику, участвую в ревью кода и сопровождаю модули после релиза.
- Ускоряю отчёты на таблицах с сотнями миллионов строк. Разбираю планы запросов, оптимизирую SQL и Hibernate, проектирую витрины данных.
- Настраиваю обмен между системами через REST и Kafka. Разбираю инциденты по логам, метрикам и дампам памяти JVM.

**Основной стек** — Java, Spring Boot, Spring Security, PostgreSQL, ClickHouse, Kafka, Docker, Kubernetes, JUnit 5 и Testcontainers.

Открыт к удалённой работе в команде и отдельным проектам. [@Ivan_punchman](https://t.me/Ivan_punchman)

</details>
