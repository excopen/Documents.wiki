# Введение

В данной странице описаны технические аспекты frontend части приложения, документация будет обновляться по мере поступления новой информации. 

_Курсивным шрифтов я пишу то, что собираюсь отразить в документации в будущем. Данные комментарии требуют проверки_

## Краткое описание приложения

Приложение представляет собой сервис для покупки билетов на авторские экскурсии с возможностью создания собственных авторских экскурсий. Полное описание типов пользователей и их возможностей описано в странице Analytics.

# Stack технологий

| Название | Название |
|------------------|-------------------------------------------|
| React | Основная библиотека |
| TypeScript | Язык программирования |
| React-router-dom | Маршрутизация |
| Tailwind CSS | Фреймворк для стилизации |
| Shadcn UI | Фреймворк для разработки UI-компонентов |
| Axios | Работа с сетевыми запросами |
| TanStack Query | Работа с сетевыми запросами |
| Jest | Тестирование |
| Testing-library | Тестирование |
| Vite | Сборка проекта |
| ESlint | Линтер проекта |

# Установка и настройка проекта

## Установленные пакеты и их версии

```json
{
  "name": "client",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "lint": "eslint .",
    "preview": "vite preview"
  },
  "dependencies": {
    "@radix-ui/react-dropdown-menu": "^2.1.2",
    "@radix-ui/react-icons": "^1.3.0",
    "@radix-ui/react-select": "^2.1.2",
    "@radix-ui/react-slot": "^1.1.0",
    "@radix-ui/react-switch": "^1.1.1",
    "@react-buddy/ide-toolbox": "^2.4.0",
    "@tanstack/react-query": "^5.59.16",
    "@types/react-router-dom": "^5.3.3",
    "axios": "^1.7.7",
    "class-variance-authority": "^0.7.0",
    "clsx": "^2.1.1",
    "date-fns": "^3.6.0",
    "lucide-react": "^0.454.0",
    "react": "^18.3.1",
    "react-day-picker": "^8.10.1",
    "react-dom": "^18.3.1",
    "react-router-dom": "^6.27.0",
    "tailwind-merge": "^2.5.4",
    "tailwindcss-animate": "^1.0.7",
    "usehooks-ts": "^3.1.0"
  },
  "devDependencies": {
    "@eslint/js": "^9.13.0",
    "@types/node": "^22.8.4",
    "@types/react": "^18.3.11",
    "@types/react-dom": "^18.3.1",
    "@vitejs/plugin-react": "^4.3.3",
    "autoprefixer": "^10.4.20",
    "eslint": "^9.13.0",
    "eslint-import-resolver-typescript": "^3.6.3",
    "eslint-plugin-import": "^2.31.0",
    "eslint-plugin-react-hooks": "^5.0.0",
    "eslint-plugin-react-refresh": "^0.4.13",
    "globals": "^15.11.0",
    "postcss": "^8.4.47",
    "tailwindcss": "^3.4.14",
    "typescript": "~5.6.2",
    "typescript-eslint": "^8.10.0",
    "vite": "^5.4.9",
    "vite-plugin-svgr": "^4.3.0"
  }
}
```

# Архитектура

В рамках проекта будет использоваться архитектурный подход FSD, на основе которого и будет разработана архитектура приложения. 

## FSD

Каждая таблица описывает один из слоев (app, pages, widgets, features, entities, shared). Таблицы имеют разную структуру, чтобы лучше отобразить данные содержащиеся в них.

Все дизайны страниц представлены в файле дизайна проекта в странице [Workflow](https://www.figma.com/design/fbTLzb9dEtq5znp1ZJ7Yi9/Design?node-id=2-5&t=rFa2ZZODsuWIulgb-1) .

Структура страниц в виде блок-схем: [Структура страниц](https://miro.com/welcomeonboard/djdrUkdPQ0tKWHlRWEhpVVNmNFBSQzNIRnlRUFYxcFhoWU1hZzZTRUZPbEFXSzc1N2h5c2V2NU44ZTdHZ3pocHwzNDU4NzY0NjAzOTc1Njg0NDYxfDI=?share_link_id=250246301666)

### App

В слое App настраивается маршрутизация, провайдеры, настраиваются MobX и ReactQuery. В слое App хранится корневой компонент app.tsx, в который будут монтироваться все компоненты приложения. 

### Pages

Слой страниц отображает основные страницы в приложении, на данном слое используется только сегмент UI, поскольку вся логика по работе с данными вынесена в другие слои (entities, features, app, shared) и нам важна только визуализация данных. Страница состоит из слайсов слоя widgets и UI-компонентов из UI-kit, вынесенном в shared слой.

| Название слайса | Назначение                                | Сегменты                       | Описание проблемы                                             |
|------------------|-------------------------------------------|--------------------------------|------------------------------------------------------|
| OnboardingPage   | Начальная страница, выбор тегов для составления рекомендаций   | **UI**  | |
| HomePage | Главная страница приложения   | **UI**  |              |
| LocationsPage | Страница со списком всех направлений экскурсий   | **UI**  |   Страница не готова           |
| ToursPage | Страница где представлены список экскурсий и панели для их фильтрации   | **UI**  |           |
| TourPage | Страница карточки экскурсии   | **UI**  |          |
| CreateTourPage | Страница для создания карточки экскурсии   | **UI**  |    Страница не готова      |
| ProfilePage | Страница для просмотра данных профиля   | **UI**  |    Страница не готова      |
| ContributorInfoPage | Страница с информацией контрибьютера отдельной карточки экскурсии   | **UI**  |    Страница не готова      |
| FavouritesPage | Страница с избранным   | **UI**  |    Страница не готова      |

### Widgets

Слой виджетов отображает независимые блоки, часто отображающие целый сценарий действия пользователя, на данном слое используется только сегмент UI, поскольку вся логика по работе с данными вынесена в другие слои (entities, features, app, shared) и нам важна только визуализация данных. Виджет состоит из слайсов слоя features (при необходимости), entities (при необходимости) и UI-компонентов из UI-kit, вынесенном в shared слой.

В таблице в столбцах Widgets, Features, Entities показано какие компоненты будут содержаться в указанном виджете. 

| Название слайса     | Описание                                | Widgets                      | Features                      | Entities                    | Сегменты                       |
|-------------------|-------------------------------------------|------------------------------|-------------------------------|-----------------------------|--------------------------------|
| Header    | Header приложения   |  -   | **SearchTour**   | -         | UI |
| BreadCrombs    | "Хлебные крошки" для навигации по приложению   |  -    | -             | **BreadCrombs**  | UI   |
| SerachTourBar    | Виджет осуществляющий сценарий выбора критериев для экскурсии   |  -   |  **SearchTour**   | - | UI  |
| Footer    | Footer приложения   |  -    | -    | -         | UI |
| LocationList    | Виджет для отображения списка направлений экскурсий   |  **LocationCard**    | -    | - | UI |
| LocationCard    | Карточка одного направления экскурсии   |  -    | - | **Location** | UI |
| OpenFavPageButton | Кнопка для перехода в избранное  |  -    | -    | - | UI  |
| TourList | Виджет для отображения списка экскурсий   |  **TourCard**  | **SortTourList**    | **Location**  | UI  |
| TourCard | Карточка экскурсии   |  -    | **AddToFavourite**, **OpenTourCard**   | **Tour**    | UI  |
| TourPageHeader | Header страницы экскурсии |  -    | **AddToFavourite**  | **Tour**, **Contributor** | UI  |
| TourDescription | Полное описание экскурсии |  -    | - | **Tour**, **Contributor**    | UI |
| TourPageSidebar | Sidebar страницы экскурсии |  -    | **BookingTourButton** | **Tour**  | UI  |
| ContributorInfoWidget | Виджет отображающий контрибьютера экскурсии с более полной информацией |  - | - | **Contributor** | UI   |
| FeedbackTourWidget | Виджет отображающий  оценки экскурсии |  -    | - | **Tour**    | UI                            |
| OnboardingScreen | Виджет отображающий первый экран при входе в приложение |  -    | - | -   | UI                            |
| OnboardingRecsWidgets | Виджет отображающий список тегов для составления рекомендаций |  - | - | **Tags** | UI  |

### Features

Слой Features предназначен для реализации действий пользователя, несущие бизнес-ценность. Данный слой представлен сегментами UI (при необходимости), Model (при необходимости), API (при необходимости). Вспомогательные функции и UI-kit вынесены в Shared.

| Название слайса     | Описание                                  | Сегменты                       |
|-------------------|-------------------------------------------|--------------------------------|
| SearchTour | Поиск экскурсии по выбранным данным | **Model**, **API** |
| SortTourList | Сортировка списка экскурсий | **UI**, **Model**, **API** |
| AddToFavourite | Добавить экскурсию в избранное | **UI**, **Model**, **API** |
| OpenTourCard | Перейти на страницу экскурсии | **UI**, **Model**, **API** |
| BookingTourButton | Забронировать экскурсию | **UI**, **Model** |
| BreadCrombs | Навигационные данные из "Хлебных крошек" | **Model** |

### Entities

Слой Entities предназначен для отображения бизнес-сущностей. Данный слой представлен сегментами UI (при необходимости), Model (при необходимости), API (при необходимости). Вспомогательные функции и UI-kit вынесены в Shared.

| Название слайса     | Описание                                  | Сегменты                       |
|-------------------|-------------------------------------------|--------------------------------|
| Location | Сущность направления (локации) экскурсии | **Model**, **API** |
| Tour | Сущность экскурсии | **Model**, **API** |
| Contributor | Сущность контрибьютера | **Model**, **API** |
| Tags | Тег экскурсии | **Model**, **API** |

### Shared

В слое Shared хранятся только сегменты и пере используемые участки кода.

# Маршрутизация

В приложение будут разработаны маршруты пользователей Client и Contributor.

## Схемы маршрутов

### Client

![client-route](https://github.com/user-attachments/assets/1865004c-f4bf-4ca4-b234-5781b6190105)

### Contributor

![contributor-route](https://github.com/user-attachments/assets/53046985-eab0-4085-a09c-dd7b081c802c)

## Структура маршрутов в коде

Все маршруты в приложении описаны в файле _AppRoutes.tsx_. Публичные маршруты описаны через Route, а приватные с помощью компонента RequireAuth.

### AppRoutes.tsx

```typescript
export const AppRoutes: FC = () => {
    return (
        <Routes>
            <Route
                path={`/${RouteNames.ON_BOARDING}`}
                element={
                    <RequireAuth role={UserRole.client}>
                        <OnBoardingPage/>
                    </RequireAuth>
                }
            />
            <Route path={"/"} element={<Layout/>}>
                <Route path={RouteNames.MAIN} element={<HomePage/>}/>
                <Route path={RouteNames.LOCATIONS} element={<LocationsPage/>}/>
                <Route path={RouteNames.TOURS} element={<ToursPage/>}/>
                <Route path={`${RouteNames.TOUR}/:id`} element={<TourPage/>}/>
                <Route path={`${RouteNames.CONTRIBUTOR}/:id`} element={<ContributorInfoPage/>}/>
                <Route path={RouteNames.PROFILE} element={<ProfilePage/>}/>
                <Route path={RouteNames.FAVOURITES} element={<FavouritesPage/>}/>
                <Route
                    path={RouteNames.CREATE}
                    element={
                        <RequireAuth role={UserRole.contributor}>
                            <CreateTourPage/>
                        </RequireAuth>
                    }
                />
            </Route>
        </Routes>
    );
};
```

### RequireAuth.tsx

```typescript
type RequireAuthProps = {
    children: React.ReactNode;
    role?: UserRole
}

export const RequireAuth: FC<RequireAuthProps> = (props) => {

    const {isAuth, role} = useAuthContext();

    if (!isAuth || (props.role !== null && props.role !== role)) {
        return <Navigate to={"/main"}/>
    }

    return props.children;

};
```

# Стилизация

Для общей стилизации внутри приложении (настройка темы, переменных и значений) будет использоваться фреймворк Tailwind CSS, а для создания UI-компонентов воспользуемся фреймворком Shadcn UI, который работает поверх Tailwind CSS. 

### Правила

_Описание правил написания нового кода и поддержки старого_  

### Настройка темы

_Код конфига Tailwind_

### UI-компоненты

_Код структуры UI-компонента c описанием того, что происходит_

### Адаптация приложения под разные устройства

В рамках проекта будет использоваться методология Mobile First.

_Описание подхода адаптации приложения под разные типы устройств на примере_

# State management

В качестве работы с глобальным состоянием будет использоваться React Context. Для работы с локальным состоянием - объект State.

## Глобальный state

## Локальный state

# API и работа с сетевыми запросами

Для составления сетевых запросов будет использоваться библиотека Axios, а для их обработки библиотека React Query.

## Axios

### Правила

_Описание правил написания нового кода и поддержки старого_

_Описание всех http запросов, которые будут использоваться в рамках проекта_

## React Query

### Правила

_Описание правил написания нового кода и поддержки старого_

_Структура обработки query запросов и mutation в коде_

# Тестирование

## Jest

### Правила

_Описание правил написания нового кода и поддержки старого_

### Описание тестов

_Описание всех тестов и их назначение_

## Testing library

### Правила

_Описание правил написания нового кода и поддержки старого_

### Описание тестов

_Описание всех тестов и их назначение_

# Сборка проекта

В качестве сборки проекта на начальном этапе, будем использовать create react app. В дальнейшем, по мере необходимости, будут добавляться скрипты Webpack.

# Справочная информация

[FSD архитектурный подход](https://feature-sliced.design/ru/docs)

[TanStack Query](https://tanstack.com/query/latest/docs/framework/react/overview)

[Маршрутизация React Router Dom](https://reactrouter.com/en/main/router-components/browser-router)

[Tailwind CSS](https://tailwindcss.ru/docs/installation/)

[Shadcn UI](https://ui.shadcn.com/)
