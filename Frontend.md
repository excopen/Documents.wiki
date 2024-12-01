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

| Название      | Описание                                           |
|------------------------|-----------------------------------------------------|
| OnboardingPage         | Страница для выбора тегов |
| HomePage               | Главная страница приложения |
| LocationsPage          | Страница со списком локаций |
| ToursPage              | Страница со списком экскурсий |
| TourPage               | Страница экскурсии |
| CreateTourPage         | Страница для добавления экскурсии контрибьютером |
| ProfilePage            | Страница с данными пользователя |
| ContributorInfoPage    | Страница контрибьютера экскурсии |
| FavouritesPage         | Страница с выбранными экскурсиями |

### Widgets

Слой виджетов отображает независимые блоки, часто отображающие целый сценарий действия пользователя, на данном слое используется только сегмент UI, поскольку вся логика по работе с данными вынесена в другие слои (entities, features, app, shared) и нам важна только визуализация данных. Виджет состоит из слайсов слоя features (при необходимости), entities (при необходимости) и UI-компонентов из UI-kit, вынесенном в shared слой.

В таблице в столбцах Widgets, Features, Entities показано какие компоненты будут содержаться в указанном виджете. 

| Название          | Описание                                                      |
|-------------------|--------------------------------------------------------------|
| Header            | Header приложения                                            |
| BreadCrombs       | "Хлебные крошки" для навигации по приложению                 |
| Form              | Виджет осуществляющий сценарий выбора критериев для экскурсии|
| Footer            | Footer приложения                                            |
| Locations         | Виджет для отображения списка направлений экскурсий          |
| LocationCard      | Карточка одного направления экскурсии                        |
| Tours             | Виджет для отображения списка экскурсий                      |
| TourCard          | Карточка экскурсии                                           |
| TourHeader        | Header страницы экскурсии                                    |
| TourDescription   | Полное описание экскурсии                                    |
| Sidebar           | Sidebar страницы экскурсии                                   |
| Onboarding        | Виджет отображающий первый экран при входе в приложение      |

### Features

Слой Features предназначен для реализации действий пользователя, несущие бизнес-ценность. Данный слой представлен сегментами UI (при необходимости), Model (при необходимости), API (при необходимости). Вспомогательные функции и UI-kit вынесены в Shared.

| Название    | Описание                                  | Сегменты                       |
|-------------------|-------------------------------------------|--------------------------------|
| SearchTours | Поиск экскурсии по выбранным данным | **Model** |
| SortTours | Сортировка списка экскурсий | **UI**, **Model** |
| AddToFavourite | Добавить экскурсию в избранное | **UI**, **Model** |
| BreadCrombs | Навигационные данные из "Хлебных крошек" | **Model** |

### Entities

Слой Entities предназначен для отображения бизнес-сущностей. Данный слой представлен сегментами UI (при необходимости), Model (при необходимости), API (при необходимости). Вспомогательные функции и UI-kit вынесены в Shared.

| Название    | Описание                                  | Сегменты                       |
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

```javascript
/** @type {import('tailwindcss').Config} */
export default {
    content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
  	extend: {
		fontFamily: {
			sans: ['Tinkoff Sans', 'sans-serif']
		},
		backgroundImage: {
			'red-gr': 'linear-gradient(135deg, #FF837E 0%, #FFA9A6 100%)',
			'green-gr': 'linear-gradient(135deg, #76B279 0%, #A7CDA9 100%)',
			'grayscale-gr': 'linear-gradient(0deg, rgba(0, 0, 0, 0.75) 0%, rgba(255, 255, 255, 0) 75%)'
		},
  		colors: {
			primary: {
				0: "#FFDD2D",
				100: "#FFCD32",
			},
			grayscale: {
				0: "#FFFFFF",
				100: "#F6F7F8",
				200: "#F0F1F4",
				250: "#EBEFF3",
				300: "#EAECEE",
				350: "#949495",
				400: "#707071",
				500: "#313132",
				600: "#000000"
			},
			secondary: {
				0: "#9299A2",
				green: "#01A227",
				red: "#F1514A"
			},
			special: {
				0: "#F6F7F8"
			}
  		},
		screens: {
			  wide: "1440px"
		}
  	}
  },
  plugins: [require("tailwindcss-animate")],
}
```

### UI-компоненты

UI-компоненты приложения находятся в директории _shared_ и реализованы с помощью shadcn UI.

### Адаптация приложения под разные устройства

В рамках проекта будет использоваться методология Mobile First.

# State management

В качестве работы с глобальным состоянием будет использоваться React Context. Для работы с локальным состоянием - объект State.

## Глобальный state

## Локальный state

# API и работа с сетевыми запросами

Для составления сетевых запросов будет использоваться библиотека Axios, а для их обработки библиотека React Query.

## Axios

Настройка API клиента для обработки запросов:

```typescript
export const apiClient = axios.create({
    baseURL: "http://excopent.ru/api",
    timeout: 5000,
    headers: {
        'Content-Type': 'application/json',
        Accept: 'application/json'
    }
})
```

Функция для получения данных с сервера:

```typescript
export const fetchData = async <T>(entity: string): Promise<T[]> => {
    try {
        const response = await apiClient.get<T[]>(`${entity}`);
        return response.data;
    } catch (e) {
        if (axios.isAxiosError(e)) {
            throw new ApiException<T>(
                e.message,
                e.response?.status,
                e.response?.data
            );
        }
        throw e
    }
}
```

## React Query

## Типы запросов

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
