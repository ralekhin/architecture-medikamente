# Задание 2. Проектирование решения

Целевая архитектура «Медикаменте» строится на принципах **Privacy by Design** (PbD), которые закладываются на всех
уровнях системы до начала разработки.  
Новые блоки реализуют:

- **Проактивное предотвращение рисков** — аудит и мониторинг операций с защищаемыми данными.
- **Конфиденциальность по умолчанию** — данные автоматически классифицируются и защищаются без участия пользователя.
- **Встроенная защита** — шифрование, маскирование и управление доступом являются частью инфраструктуры.
- **Минимизация данных** — сбор только необходимых сведений; обезличивание в аналитических средах.

## 1. Диаграмма контекста системы (System Context) — целевое состояние

```plantuml
@startuml
!include <C4/C4_Context>

Person(Patient, "Пациент", "Физ. лицо, записывающееся на приём")
Person(Doctor, "Врач", "Медицинский специалист")
Person(Receptionist, "Ресепшен", "Сотрудник регистратуры")
Person(Cashier, "Кассир", "Приём платежей")
Person(Accountant, "Бухгалтер", "Работа с 1С и отчётами")
Person(Storekeeper, "Склад", "Учёт ТМЦ")
Person(Admin, "Администратор", "IT-персонал")

System(Medikamente, "Медикаменте Цифровая Платформа", "Единая система управления клиникой")

System_Ext(Lab, "Лаборатория", "Внешняя система анализов")
System_Ext(PaymentGW, "Платёжный шлюз", "Эквайринг и процессинг")
System_Ext(Accounting1C, "1С:Бухгалтерия", "Финансовый и кадровый учёт")
System_Ext(Trade1C, "1С:Торговля и склад", "Учёт ТМЦ")
System_Ext(Notification, "Сервис уведомлений", "SMS, e‑mail, голосовой робот")

Rel(Patient, Medikamente, "Запись, просмотр данных, оплата", "HTTPS")
Rel(Doctor, Medikamente, "Просмотр расписания, мед.карты", "HTTPS")
Rel(Receptionist, Medikamente, "Управление записями и договорами", "HTTPS")
Rel(Cashier, Medikamente, "Проведение платежей", "HTTPS")
Rel(Accountant, Medikamente, "Выгрузка данных для 1С", "HTTPS")
Rel(Storekeeper, Medikamente, "Учёт ТМЦ", "HTTPS")
Rel(Admin, Medikamente, "Мониторинг и администрирование", "HTTPS")

Rel(Medikamente, Lab, "Заказ анализов, получение результатов", "HL7/FHIR + mTLS")
Rel(Medikamente, PaymentGW, "Инициирование платежа, подтверждение", "PCI DSS compliant")
Rel(Medikamente, Accounting1C, "Обмен данными (проводки)", "Защищённый API")
Rel(Medikamente, Trade1C, "Остатки и приход/расход", "Защищённый API")
Rel(Medikamente, Notification, "Отправка напоминаний", "SMTP/API")
@enduml
```

*Комментарий:* На данном уровне система показана как «чёрный ящик». Все механизмы защиты реализованы внутри платформы.

## 2. Диаграмма контейнеров (Container diagram) — новые блоки Privacy by Design

```plantuml
@startuml
!include <C4/C4_Container>

Person(Patient, "Пациент")
Person(Doctor, "Врач")
Person(Receptionist, "Ресепшен")
Person(Cashier, "Кассир")
Person(Accountant, "Бухгалтер")
Person(Storekeeper, "Склад")

System_Boundary(Platform, "Медикаменте Цифровая Платформа") {
    Container(WebAppPatient, "Портал пациента", "React", "Личный кабинет, запись, оплата")
    Container(MobileApp, "Мобильное приложение", "Flutter", "Доступ к своим данным, push‑уведомления")
    Container(WebAppStaff, "Портал сотрудников", "React", "Ресепшен, врачи, кассиры")

    Container(APIGateway, "API Gateway", "Kong / APISIX", "Маршрутизация, аутентификация, rate limiting, проверка прав")

    Container(IdP, "Identity Provider", "Keycloak", "RBAC/ABAC, SSO, выдача JWT с claims (роль, отделение)")

    Container(RecordService, "Сервис записи", "Java Spring", "Управление слотами, подтверждение/отмена записи")
    Container(RegistryService, "Сервис регистрации", "Java Spring", "Создание карты пациента, анкетирование")
    Container(PaymentService, "Платёжный сервис", "Java Spring", "Инициализация платежа, логирование")
    Container(LabIntegration, "Интеграция с лабораторией", "Java Spring", "Обмен заказами и результатами, HL7/FHIR")
    Container(CRMSync, "Синхронизация с CRM", "Java Spring", "Сбор маркетинговых согласий")

    Container(ClassificationService, "Сервис классификации данных", "Java + Regex/ML", "Автоматическое тегирование PII/Health/Financial")
    Container(AuditService, "Сервис аудита", "Java + Elasticsearch", "Сбор событий доступа и изменений, алертинг")

    ContainerDb(PatientDB, "Основная БД (пациенты)", "PostgreSQL", "Зашифрованные данные (pgcrypto), TDE")
    ContainerDb(DocStorage, "Документохранилище", "S3‑совместимое (MinIO)", "Шифрование на стороне сервера, контроль версий")
    ContainerDb(AuditStore, "Хранилище аудита", "Elasticsearch", "Индексированные логи, дашборды в Kibana")
    ContainerDb(DataLake, "Озеро данных (аналитика)", "ClickHouse + MinIO", "Обезличенные данные для BI и ML")
    ContainerDb(TagsCatalog, "Каталог тегов", "Apache Atlas", "Метаданные классификации, lineage")
}

System_Ext(Lab, "Лаборатория")
System_Ext(PaymentGW, "Платёжный шлюз")
System_Ext(Accounting1C, "1С:Бухгалтерия")
System_Ext(Trade1C, "1С:Торговля и склад")
System_Ext(Notification, "Сервис уведомлений")

Rel(Patient, WebAppPatient, "Использует", "HTTPS")
Rel(Patient, MobileApp, "Использует", "HTTPS")
Rel(Doctor, WebAppStaff, "Использует", "HTTPS")
Rel(Receptionist, WebAppStaff, "Использует", "HTTPS")
Rel(Cashier, WebAppStaff, "Использует", "HTTPS")
Rel(Accountant, WebAppStaff, "Использует", "HTTPS")
Rel(Storekeeper, WebAppStaff, "Использует", "HTTPS")

Rel(WebAppPatient, APIGateway, "Запросы", "JSON/HTTPS")
Rel(MobileApp, APIGateway, "Запросы", "JSON/HTTPS")
Rel(WebAppStaff, APIGateway, "Запросы", "JSON/HTTPS")

Rel(APIGateway, IdP, "Проверка токенов", "OIDC")
Rel(APIGateway, RecordService, "Проксирование", "gRPC")
Rel(APIGateway, RegistryService, "Проксирование", "gRPC")
Rel(APIGateway, PaymentService, "Проксирование", "gRPC")
Rel(APIGateway, LabIntegration, "Проксирование", "gRPC")
Rel(APIGateway, CRMSync, "Проксирование", "gRPC")

Rel(RecordService, PatientDB, "Чтение/запись слотов", "SQL/TLS")
Rel(RegistryService, PatientDB, "Создание/обновление пациентов", "SQL/TLS")
Rel(RegistryService, DocStorage, "Сохранение сканов/согласий", "S3 API")
Rel(PaymentService, PaymentGW, "Проведение оплаты", "REST/PKI")
Rel(LabIntegration, Lab, "Обмен результатами", "FHIR/mTLS")
Rel(CRMSync, PatientDB, "Чтение согласий", "SQL/TLS")

Rel(ClassificationService, PatientDB, "Сканирование новых/изменённых данных", "CDC / опрос")
Rel(ClassificationService, TagsCatalog, "Запись тегов", "Kafka → Atlas")
Rel(AuditService, APIGateway, "Получение логов доступа", "syslog")
Rel(AuditService, AuditStore, "Индексация", "Elasticsearch API")
Rel(AuditService, Notification, "Алерты при нарушениях", "SMTP")

Rel(RecordService, Notification, "Отправка напоминаний", "gRPC")
Rel(RecordService, AuditService, "События изменения записи", "Kafka")
Rel(RegistryService, AuditService, "События создания/редактирования", "Kafka")
Rel(LabIntegration, AuditService, "Доступ к результатам", "Kafka")

Rel(PatientDB, DataLake, "Экспорт обезличенных данных (ETL)", "Batch, ночью")
Rel(DocStorage, DataLake, "Ссылки на обезличенные документы", "Batch")
@enduml
```

## 3. Как новые блоки реализуют Privacy by Design

| Принцип PbD                             | Реализация в архитектуре                                                                                                                                                                                                                    |
|-----------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Проактивность, а не реакция**         | `AuditService` + `Notification` непрерывно отслеживают аномалии и рассылают алерты до того, как утечка станет критичной.                                                                                                                    |
| **Конфиденциальность по умолчанию**     | `ClassificationService` автоматически тегирует все поступающие данные. Доступ к данным с тегами `PII` или `HEALTH` по умолчанию запрещён, пока владелец (пациент) не даст согласие.                                                         |
| **Встроенная защита**                   | Все внутренние коммуникации (`gRPC`, Kafka, SQL) шифруются (TLS). `PatientDB` использует TDE и полевое шифрование. `DocStorage` – серверное шифрование.                                                                                     |
| **Позитивная сумма, а не нулевая**      | Data Lake (`ClickHouse`) содержит только **обезличенные** данные, что позволяет строить BI и ML‑модели без риска раскрытия персоны.                                                                                                         |
| **Сквозная безопасность**               | `APIGateway` обеспечивает единую точку входа с проверкой JWT, где в токен вшиты роли (`RBAC`) и атрибуты (`ABAC`, например, доступ только к пациентам своего отделения).                                                                    |
| **Видимость и прозрачность**            | `AuditService` регистрирует каждое чтение/изменение защищённых данных; пациент через портал может видеть историю доступов к своей карте.                                                                                                    |
| **Уважение к приватности пользователя** | `RegistryService` собирает только минимально необходимые поля. При запросе на удаление данные сначала изолируются (soft delete), затем безвозвратно стираются из всех хранилищ (включая `AuditStore`) с документированием в `AuditService`. |

## 4. Аналитический слой и защита данных

Озеро данных (`DataLake`) наполняется через ETL‑процесс, который выполняет **де‑идентификацию**:

- Удаляются прямые идентификаторы (ФИО, телефон, e‑mail).
- Заменяются псевдонимами (токенами), обратимыми только при наличии особого ключа, хранящегося вне аналитического
  контура.
- Медицинские данные агрегируются или обобщаются, если это позволяет задача анализа.
- Все этапы трансформации протоколируются для гарантии невозможности восстановления исходной личности.

Доступ к аналитической среде имеют только уполномоченные аналитики через строго контролируемые учётные записи, без
возможности соединения с оперативной БД.

```plantuml
@startuml
!include <C4/C4_Container>

System_Boundary(Analytics, "Аналитическая платформа") {
    Container(ETL, "ETL‑процесс (Apache Spark)", "Scala/Java", "Извлечение, обезличивание, загрузка")
    Container(DataLake, "Озеро данных", "ClickHouse + MinIO", "Обезличенные медицинские и транзакционные данные")
    Container(BI, "BI‑инструмент", "Superset / Grafana", "Визуализация отчётов")
    Container(ML, "ML‑среда", "Jupyter / Kubeflow", "Обучение моделей на обезличенных выборках")
    Container(Catalog, "Каталог данных", "Apache Atlas", "Схемы, теги, lineage")
}

Container(PatientDB, "Основная БД", "PostgreSQL")
Container(DocStorage, "Документохранилище", "S3")

Rel(PatientDB, ETL, "Чтение сырых данных", "Read‑only реплика")
Rel(DocStorage, ETL, "Скачивание документов", "Read‑only")
Rel(ETL, DataLake, "Загрузка обезличенных данных", "Batch")
Rel(DataLake, BI, "Аналитические запросы", "SQL/HTTP")
Rel(DataLake, ML, "Выгрузка датасетов", "S3/Parquet")
Rel(ETL, Catalog, "Обновление lineage", "API")
@enduml
```

*Комментарий:* ETL‑процесс работает под строгой учётной записью, изолированной от остальных сервисов. Все действия
логируются, а попытки доступа к персональным данным из аналитического контура невозможны физически (сетевые политики).