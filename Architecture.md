**Overview of the app architecture (EN)**

## Overview
**AbsoluteCinema** follows a modular and scalable architecture based on Clean Architecture principles combined with the MVVM (Model-View-ViewModel) pattern. This ensures clear separation of concerns, maintainability, and testability.

## Architecture diagram
![Architecture diagram](https://github.com/user-attachments/assets/dfe13103-55cb-4471-b52f-1f0743225b77)

## Architecture Layers
1. **Presentation Layer**
   - Built using **Jetpack Compose**.
   - Uses **ViewModel** to handle UI state and interactions.
   - Communicates with the **Domain Layer** to fetch and process data.

2. **Domain Layer**
   - Contains the business logic of the application.
   - Implements **Use Cases** to handle operations between the Presentation and Data layers.
   - Ensures that business rules are independent of UI and data sources.

3. **Data Layer**
   - Manages data sources from local storage and remote APIs.
   - Uses **Room** for local database storage.
   - Uses **Retrofit** for network communication with the **Kinopoisk API**.
   - Includes repositories that serve as an interface between data sources and the domain layer.

## Dependency Injection
- The project utilizes **Koin** for dependency injection, ensuring modular and scalable dependency management.

## Caching Strategy
- Data is loaded from the network using Retrofit and stored in the **local Room database**.  
- Then, the local data is displayed to the user.
- If the user currently has no internet connection, they will see the last cached data.

---

**Обзор архитектуры приложения (RU)**

## Обзор
**AbsoluteCinema** использует модульную и масштабируемую архитектуру, основанную на принципах **Clean Architecture** в сочетании с паттерном **MVVM (Model-View-ViewModel)**. Это обеспечивает четкое разделение ответственности, удобство сопровождения и тестируемость.

## Архитектурная диаграмма
![Architecture diagram](https://github.com/user-attachments/assets/dfe13103-55cb-4471-b52f-1f0743225b77)

## Уровни архитектуры
1. **Слой представления (Presentation Layer)**
   - Построен на **Jetpack Compose**.
   - Использует **ViewModel** для управления состоянием UI и взаимодействий.
   - Связывается с **доменным слоем (Domain Layer)** для получения и обработки данных.

2. **Доменный слой (Domain Layer)**
   - Содержит бизнес-логику приложения.
   - Включает **Use Cases**, которые обрабатывают операции между слоями **Presentation** и **Data**.
   - Обеспечивает независимость бизнес-правил от UI и источников данных.

3. **Слой данных (Data Layer)**
   - Управляет источниками данных (локальное хранилище и удаленные API).
   - Использует **Room** для локального хранения данных.
   - Использует **Retrofit** для работы с **Kinopoisk API**.
   - Включает **репозитории**, которые служат интерфейсом между источниками данных и доменным слоем.

## Внедрение зависимостей
- В проекте используется **Koin** для внедрения зависимостей, что обеспечивает модульность и удобное управление зависимостями.

## Стратегия кэширования
- Данные загружаются из сети с помощью **Retrofit** и записываются в **локальную базу данных Room**.
- Затем локальные данные показываются пользователю.
- Если в текущий момент у пользователя отсутствует интернет соединение, он увидит последние кэшированные данные.


