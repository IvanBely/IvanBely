# Иван Беляков · Java Backend Developer

Работаю с платежами и аналитикой продаж. В коммерческой Java-разработке с 2023 года. Дорабатывал платформу СБП для банков, проектировал модули для FMCG-ритейла, оптимизировал SQL и разбирал проблемы памяти JVM.

Беру задачи по Spring Boot, PostgreSQL и интеграциям через Kafka. Могу подключиться к существующему сервису, воспроизвести сбой и довести исправление до релиза.

**Открыт к удалённой работе и проектным задачам.** [Написать в Telegram](https://t.me/Ivan_punchman)

## Четыре проекта с открытым кодом

Для первого знакомства рекомендую Wallet. Один и тот же запрос приходит в два экземпляра сервиса. В PostgreSQL должна остаться одна операция.

| Проект | Что можно проверить |
|---|---|
| [Wallet](https://github.com/IvanBely/wallet-service) | [100 запросов через две JVM](https://github.com/IvanBely/wallet-service/blob/main/scripts/two-instances.py) дают одно пополнение. В [нагрузочном эксперименте](https://github.com/IvanBely/wallet-service/blob/main/load/README.md) сравниваю платформенные и виртуальные потоки Java 25 и показываю, когда шардирование снижает пропускную способность. |
| [Retail Market](https://github.com/IvanBely/Retail-Market) | Касса исправляет чек, реплика отстаёт. [Проверяю итог месяца](https://github.com/IvanBely/Retail-Market/blob/main/scripts/demo.py) и сравниваю [PostgreSQL и ClickHouse на 10 млн синтетических строк](https://github.com/IvanBely/Retail-Market/blob/main/benchmarks/README.md). |
| [Kafka Order System](https://github.com/IvanBely/Kafka-order-system) | Склад дважды сообщает об отказе, ответ о возврате теряется. [Денежный результат проверяю по операциям Wallet](https://github.com/IvanBely/Kafka-order-system/blob/main/scripts/demo.py), а [модуль на Go](https://github.com/IvanBely/Kafka-order-system/tree/main/order-audit) восстанавливает историю из Kafka. |
| [RabbitMQ Notifications](https://github.com/IvanBely/RabbitMQ-system-broker) | Пока почта выключена, уведомление доступно в ленте. [Одновременные повторы и потерю ответа SMTP](https://github.com/IvanBely/RabbitMQ-system-broker/blob/main/scripts/demo.py) проверяю с RabbitMQ, PostgreSQL и Mailpit. |

Это мои демонстрационные проекты. Для каждого есть локальный сценарий запуска и тесты. Коммерческий код закрыт.
