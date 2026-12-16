# Иван Беляков · Java Backend Developer

В коммерческой разработке с 2023 года. Работал с банковскими платежами, сейчас разрабатываю сервисы для ритейла. Беру отдельные проекты по автоматизации, интеграциям и Telegram-ботам на Java и Python.

Открыт к удалённой работе в команде и проектным задачам. [Написать в Telegram](https://t.me/Ivan_punchman) · [Демо Calendar Sync](https://ivanbely.github.io/calendar-sync/?demo) · [Демо Job Hunter](https://ivanbely.github.io/job-hunter/)

## Коммерческий опыт

**Retail Expert · Ритейл**  
Разработал модуль управления ассортиментом для сети с **10 000+ торговых точек** и 6 000 товарных позиций. Сократил загрузку ключевых экранов **с 1,5–2 минут примерно до 20 секунд** за счёт предварительной агрегации данных и оптимизации SQL и Hibernate.

**Райт Лайн · Система быстрых платежей (СБП)**  
Дорабатывал общую логику платёжной платформы и модули для отдельных банков. Участвовал в разработке сервера конфигураций, готовил миграции Liquibase и разбирал ошибки вместе с представителями банков.

**Стек** · Java, Spring Boot, Spring Security, Hibernate, PostgreSQL, ClickHouse, Kafka, Docker, Kubernetes, JUnit 5, Testcontainers.

## Проектная разработка

| [Calendar Sync](https://github.com/IvanBely/calendar-sync) | [Job Hunter](https://github.com/IvanBely/job-hunter) |
| :--- | :--- |
| <a href="https://ivanbely.github.io/calendar-sync/?demo"><img src="https://raw.githubusercontent.com/IvanBely/calendar-sync/main/docs/week.png" width="420" alt="Открыть недельное расписание Calendar Sync"></a> | <a href="https://ivanbely.github.io/job-hunter/"><img src="https://raw.githubusercontent.com/IvanBely/job-hunter/main/docs/dashboard-preview.webp" width="420" alt="Открыть подборку для маркетолога"></a> |
| **На заказ для психолога.** Личная встреча в Google Calendar закрывает время для записи в Doctolib. В Google видна занятость без имён клиентов. Синхронизацию проверил в пилоте на рабочем аккаунте. | **Разработка по бартеру.** Критерии поиска настраиваются под профессию. В демо маркетолог сравнивает вакансии и разовые заказы, видит расчёт рейтинга и отмечает отклики. |
| [Открыть календарь →](https://ivanbely.github.io/calendar-sync/?demo) · [Архитектура](https://github.com/IvanBely/calendar-sync#как-устроено) | [Открыть подборку →](https://ivanbely.github.io/job-hunter/) · [Исходники](https://github.com/IvanBely/job-hunter) |

Оба демо работают на вымышленных данных без регистрации. Код клиентской интеграции Calendar Sync закрыт. [Как настроить Job Hunter под другую профессию](https://github.com/IvanBely/job-hunter/blob/main/PROFILES.md).

## Инженерные проекты на Java

- [**Wallet**](https://github.com/IvanBely/wallet-service) · На локальном стенде отправил 100 запросов на одно пополнение через два экземпляра сервиса. Баланс изменился один раз. [Сценарий проверки](https://github.com/IvanBely/wallet-service/blob/main/scripts/two-instances.py)
- [**Retail Market**](https://github.com/IvanBely/Retail-Market) · Расчёт выручки с учётом повторных чеков, возвратов и исправлений за прошлые периоды.
- [**Kafka Order System**](https://github.com/IvanBely/Kafka-order-system) · Проверка возврата денег при повторных событиях от склада и потере ответа платёжного сервиса.
- [**RabbitMQ Notifications**](https://github.com/IvanBely/RabbitMQ-system-broker) · Доставка уведомлений в ленту при сбое почты и отправка писем после восстановления.

[Связаться со мной](https://t.me/Ivan_punchman) · Для оценки проекта достаточно описать текущий процесс и желаемый результат. Согласуем объём, срок и способ проверки. Передам исходники и инструкцию по запуску.
