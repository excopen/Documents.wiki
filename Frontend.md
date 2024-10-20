# Введение

В данной странице описаны технические аспекты fronted части приложения, документация будет обновляться по мере поступления новой информации. 

_Курсивным шрифтов я пишу то, что собираюсь отразить в документации в будущем. Данные комментарии требуют проверки_

## Краткое описание приложения

Приложение представляет собой сервис для покупки билетов на авторские экскурсии с возможностью создания собственных авторских экскурсий. Полное описание типов пользователей и их возможностей описано в странице Analytics.

# Stack технологий

* React
* Typescript

**Маршрутизация**

* React-router-dom

**Стилизация**

* Tailwind CSS
* Shadcn UI

**Работа с сетевыми запросами**

* Axios
* React query

**State manager**

* MobX

**Тестирование**

* jest 
* testing-library

**Сборщик проекта**

* Webpack

# Установка и настройка проекта

* _системные требования_
* _код с package.json_
* _npm команды для установки всех зависимостей_
* _команда для клонирования репозитория_

# Архитектура

В рамках проекта будет рассмотрено 2 варианта архитектурного подхода. Упрощенный вариант и FSD.

_Данные варианты файловых структур примерные и требуют доработки._

_Примерное представление файловой структуры обоих подхода:_

## Упрощенный вариант

> * main.tsx
> * App
>   * App.tsx
>   * Routes
>   * Providers
> * Pages
>   * Page-name
>     * UI
> * Components
>   * Component-name
>     * UI
>     * Model
>     * API
> * Shared
>   * UI
>   * Utiis
>   * API
>   * Hooks

## FSD

> * main.tsx
> * App
>   * App.tsx
>   * Providers
>     * Store
>     * Context
>   * Routes
>   * API
> * Pages
>   * OnBoarding
>     * UI
>   * HomePage
>     * UI
>   * Agrigator
>     * UI
>   * TourPage
>     * UI
>   * ContributorPage
>     * UI
>   * PlacesPage
>     * UI
>   * ProfilePage
>     * UI
>   * EditTourPage
>     * UI
> * Widget
>   * Header
>     * UI
>   * Profile
>     * UI
>   * BreadCroumbs
>     * UI
>   * SearchPlaceInput
>     * UI
>   * Search-bar
>     * UI
>   * PlacesList
>     * UI
>   * PlaceCard
>     * UI
>   * Bottom
>     * UI
>   * TourList
>     * UI
>   * TourCard
>     * UI
>   * AgregatorHeader
>     * UI
>   * SideBar
>     * UI
>   * Header
>     * UI
>   * FilterDropdown
>     * UI
>   * FavouriteButton
>     * UI
> * Entities
>   * BreadcroumbRoute
>     * Model
>   * Tour
>     * Model
>     * API
>   * Place
>     * Model
>     * API
>   * Contributor
>     * UI
>     * Model
>     * API
> * Features
>   * Feature-name
>     * UI
>     * Model
>     * API
> * Shared
>   * UI
>   * Utils
>   * Hooks
>   * API

# Маршрутизация

_Описание основных страниц в виде списка и их назначение_

_Код с описанием маршрутов и их вызовом в App.tsx_

# Стилизация

Для общей стилизации внутри приложении (настройка темы, переменных и значений) будет использоваться фреймворк Tailwind CSS, а для создания UI-компонентов воспользуемся фреймворком Shadcn UI, который работает поверх Tailwind CSS.   

_Код конфига Tailwind_

_Описание UI-компонентов и их реализация_

_Описание подхода адаптации приложения под разные типы устройств_

# State management

В качестве работы с глобальным состоянием будет использоваться React Context и MobX. Для работы с локальным состоянием - объект State.

## Глобальный state

_Описание структуры (представление компонентов использующих глобальный стейт)_

_Код с описанием контекста_

_Код с описанием классов MobX_

## Локальный state

_Примеры использования локального стейта?_ 

# API и работа с сетевыми запросами

Для составления сетевых запросов будет использоваться библиотека Axios, а для их обработки библиотека React Query.

_Описание всех сетевых запросов и их назначение_

# Тестирование

_Описание всех тестов и их назначение_

# Сборка проекта

_Описание структуры сборки_

_Основные команды сборки_

# CI / CD

_Описание процесса непрерывной интеграции и развертывания_

# Справочная информация

[FSD](https://feature-sliced.design/ru/docs)

[MobX](https://mobx.js.org/README.html)

[Tailwind CSS](https://tailwindcss.ru/docs/installation/)

[Shadcn UI](https://ui.shadcn.com/)
