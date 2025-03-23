**Description of app modules (EN)**

## Overview
AbsoluteCinema follows a modular architecture to improve maintainability, scalability, and separation of concerns. The application consists of multiple modules, each responsible for a specific part of the system.

## Core Modules
1. **app**
   - The main entry point of the application.
   - Configures dependency injection and navigation.

2. **data**
   - Handles data management, including API requests and local database storage.
   - Uses **Retrofit** for API communication and **Room** for local storage.

3. **domain**
   - Contains business logic and use cases.
   - Defines the interfaces for repositories to ensure clean separation from data sources.

## Feature Modules
1. **feature:auth**
   - Handles user authentication and registration.
   - Manages login sessions and token storage.

2. **feature:feed**
   - Displays recommended movies on the home screen.
   - Fetches data from the domain layer and presents it to the user.

3. **feature:search**
   - Provides advanced filtering and searching for movies and TV shows.

4. **feature:users**
   - Manages user-specific lists such as "Favorites" and "Watch Later."

5. **feature:profile**
   - Handles user settings and profile management.

6. **feature:details**
   - Displays detailed movie information, including cast, ratings, and reviews.

## Shared Utility Module
1. **core**
   - Contains shared utilities, components, and extensions used across multiple modules.

--- 

**Описание модулей приложения (RU)**

## Обзор
AbsoluteCinema использует модульную архитектуру для улучшения сопровождаемости, масштабируемости и разделения ответственности. Приложение состоит из нескольких модулей, каждый из которых отвечает за определенный аспект системы.

## Основные модули
1. **app**
   - Главная точка входа в приложение.
   - Настраивает внедрение зависимостей и навигацию.

2. **data**
   - Управляет данными, включая запросы к API и локальное хранилище.
   - Использует **Retrofit** для взаимодействия с API и **Room** для локального хранения.

3. **domain**
   - Содержит бизнес-логику и use cases.
   - Определяет интерфейсы репозиториев для обеспечения чистой архитектуры.

## Фиче-модули
1. **feature:auth**
   - Управляет аутентификацией и регистрацией пользователей.
   - Обрабатывает сессии входа и хранение токенов.

2. **feature:feed**
   - Отображает рекомендуемые фильмы на главном экране.
   - Получает данные из доменного слоя и отображает пользователю.

3. **feature:search**
   - Обеспечивает расширенный поиск и фильтрацию фильмов и сериалов.

4. **feature:users**
   - Управляет пользовательскими списками, такими как "Избранное" и "Буду смотреть".

5. **feature:profile**
   - Отвечает за настройки пользователя и управление профилем.

6. **feature:details**
   - Отображает детальную информацию о фильмах, включая актерский состав, рейтинги и рецензии.

## Общий утилитарный модуль
1. **core**
   - Содержит общие утилиты, компоненты и расширения, используемые в разных модулях.

