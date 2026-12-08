# 3.9. Маршрут по тайным тропам

Маршрутизация — важная часть одностраничного приложения (Single Page Application). Парадокс, но в нашем одностраничном приложении есть несколько страниц. Нужно как-то организовать связь между ними. Решить эту задачу поможет библиотека **React Router**. С её помощью мы построим маршрутизацию.

На примере проекта «Шесть городов» вы можете посмотреть, как должен выглядеть проект после выполнения этого задания.

---

## Задача

1. **Создайте отдельный компонент для страницы «404»** (если вы его не создали в прошлом задании). Дизайн остаётся на ваше усмотрение. В самом простом случае это может быть страница с текстом `«404 Not Found»` и ссылкой для перехода на главную страницу приложения. На эту страницу пользователь будет перенаправлен в случае обращения к несуществующей странице (например, через адресную строку).
2. **Импортируйте все необходимые компоненты** из пакета `react-router-dom` (`BrowserRouter`, `Route`, `Routes`).
3. **Опишите все маршруты в приложении** с помощью перечисленных компонентов. По каждому адресу должен отрисовываться соответствующий компонент страницы:
   * `Main` — `/`
   * `Login` — `/login`
   * `Favorites` — `/favorites`
   * `Room` — `/offer/:id`
4. **Предусмотрите маршрут для обработки несуществующих страниц** (например, при вводе некорректного адреса в адресную строку). В этом случае пользователь перенаправляется на страницу «404».
5. **Создайте компонент для описания приватных маршрутов.** Этот компонент должен перенаправлять пользователя на страницу `Login`, если он не авторизован.
6. **Обновите маршрут для страницы `Favorites`**, воспользовавшись новым компонентом. Доступ к этой странице открыт только для авторизованных пользователей. Пока мы не взаимодействуем с настоящим сервером, передавайте компоненту информацию, что пользователь всегда не авторизован. Полноценную реализацию сделаем позже.

> **Примечание:** Перелинковывать (связывать ссылками) страницы пока не обязательно — мы сделаем это позже. Чтобы не ругался ESLint, вы можете передать в пропс `href` ссылку-заглушку, например `/` (на главную страницу) или `#todo`.

---

## Решение

Зачастую сайты в интернете имеют несколько страниц: это помогает пользователям проще ориентироваться, а разработчикам — поддерживать сайт. Классически сервер отдаёт конкретный HTML для конкретного адреса, однако в одностраничных приложениях (SPA) за маршрутизацию отвечает клиент (например, библиотека `react-router-dom`).

При таком сценарии сервер не беспокоится о том, какую страницу посетил пользователь: ему нужно только передавать одну HTML-страницу вместе с JS-файлом, внутри которого реализована логика маршрутизации. Конечно, на более сложных проектах могут встречаться комбинированные варианты, поскольку у двух подходов есть свои плюсы и минусы.

### Плюсы SPA-подхода:
* **Быстрая загрузка страниц:** в классическом подходе вы каждый раз обращаетесь к серверу за новой страницей, стилями и JS-файлами. В SPA страница отрисовывается при помощи JS без дополнительной загрузки.
* **Более приятный клиентский опыт:** пользователю не нужно наблюдать за тем, как пропадает предыдущая страница, выполняется загрузка, а затем отрисовка следующей.
* **Простота и скорость добавления новой страницы:** доработка и доставка фронтенда проще, чем доработка бэкенда.

### Минусы SPA-подхода (которые можно решить):
* **Плохая поддержка SEO:** сервер всегда отдаёт одинаковый HTML, внутри которого происходит отрисовка на клиенте. Для поисковых роботов это просто пустая HTML-страница.
* **Зависимость от устройства пользователя:** быстродействие приложения прямо пропорционально производительности устройства, поскольку вся отрисовка ложится на плечи браузера.
* **Проблемы с безопасностью:** поскольку отрисовка страницы напрямую зависит от нашего кода, нужно быть особенно аккуратными с тем, что мы вставляем в DOM-дерево, чтобы не стать жертвой XSS-атаки.

---

### Маршрутизация одностраничного приложения

Ранее мы создавали компоненты для всех страниц нашего приложения, пришло время связать их с нужными адресами при помощи библиотеки `react-router-dom`.

В компоненте `app.tsx` импортируем `BrowserRouter`, `Routes` и `Route`. С помощью `Route` свяжем каждый компонент с соответствующим адресом:
* `/`
* `/login`
* `/favorites`
* `/offer/:id`

```tsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import Main from '../../pages/main/main';
import Login from '../../pages/login/login';
import Favorites from '../../pages/favorites/favorites';
import Property from '../../pages/property/property';

type AppProps = {
  offersCount: number;
}

const App = ({ offersCount }: AppProps): JSX.Element => (
  <BrowserRouter>
    <Routes>
      <Route index element={<Main offersCount={offersCount} />} />
      <Route path="/login" element={<Login />} />
      <Route path="/favorites" element={<Favorites />} />
      <Route path="/offer/:id" element={<Property />} />
    </Routes>
  </BrowserRouter>
);
```

> **Обратите внимание:**
> * Для главной страницы вместо `path="/"` можно задать специальный проп `index`.
> * Страница предложения об аренде должна быть динамической (доступной по адресам `/offer/1`, `/offer/2` и т. д.). Для этого используется сигнатура `/:id` — в будущем мы будем применять этот параметр для запроса нужного объявления с сервера.

---

### Страница 404

Приложение должно корректно вести себя при посещении несуществующего маршрута и сообщать пользователю, что страницы не существует. Для этого воспользуемся сигнатурой `path="*"` и добавим этот маршрут в самый конец списка (если ни один из предыдущих `Route` не совпадёт с адресом, сработает `path="*"`).

```tsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import Main from '../../pages/main/main';
import Login from '../../pages/login/login';
import Favorites from '../../pages/favorites/favorites';
import Property from '../../pages/property/property';
import NotFound from '../../pages/not-found/not-found';

type AppProps = {
  offersCount: number;
}

const App = ({ offersCount }: AppProps): JSX.Element => (
  <BrowserRouter>
    <Routes>
      <Route index element={<Main offersCount={offersCount} />} />
      <Route path="/login" element={<Login />} />
      <Route path="/favorites" element={<Favorites />} />
      <Route path="/offer/:id" element={<Property />} />
      <Route path="*" element={<NotFound />} />
    </Routes>
  </BrowserRouter>
);
```

---

### Приватные маршруты

По техническому заданию страница избранных предложений должна быть приватной (недоступной для неавторизованных пользователей), так как у каждого пользователя свой уникальный список избранного.

Для реализации этой логики создадим компонент, который перенаправит неавторизованного пользователя на страницу входа с помощью компонента `Navigate` из `react-router-dom`. Признаком для перенаправления будет статус `AuthorizationStatus`.

#### Перечисление статусов авторизации (`const.ts`):
```ts
export enum AuthorizationStatus {
  Auth = 'AUTH',
  NoAuth = 'NO_AUTH',
  Unknown = 'UNKNOWN',
}
```

#### Компонент приватного маршрута (`private-route.tsx`):
```tsx
import { Navigate } from 'react-router-dom';
import { AuthorizationStatus } from '../../const';

type PrivateRouteProps = {
  authorizationStatus: AuthorizationStatus;
  children: JSX.Element;
}

const PrivateRoute = (props: PrivateRouteProps): JSX.Element => {
  const { authorizationStatus, children } = props;

  return (
    authorizationStatus === AuthorizationStatus.Auth
      ? children
      : <Navigate to="/login" />
  );
};

export default PrivateRoute;
```

Если пользователь авторизован, `PrivateRoute` отрисует `children` (переданный дочерний компонент), иначе — выполнит редирект на страницу логина.

Теперь обернём страницу избранного в `PrivateRoute` *(на данном этапе статус авторизации всегда передаём как `NoAuth`, полноценную логику добавим позже)*:

```tsx
<Route
  path={AppRoute.Favorites}
  element={
    <PrivateRoute authorizationStatus={AuthorizationStatus.NoAuth}>
      <Favorites />
    </PrivateRoute>
  }
/>
```

---

### Перечисление маршрутов и итоговый код

В завершение создадим специальное перечисление `AppRoute`, содержащее все пути приложения — это упростит дальнейшую поддержку и масштабирование кода.

#### Константы маршрутов (`const.ts`):
```ts
export enum AppRoute {
  Root = '/',
  Login = '/login',
  Favorites = '/favorites',
  Property = '/offer',
}
```

#### Итоговый компонент `App` (`app.tsx`):
```tsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import Main from '../../pages/main/main';
import Login from '../../pages/login/login';
import Favorites from '../../pages/favorites/favorites';
import Property from '../../pages/property/property';
import NotFound from '../../pages/not-found/not-found';
import PrivateRoute from '../private-route/private-route';
import { AppRoute, AuthorizationStatus } from '../../const';

type AppProps = {
  offersCount: number;
}

const App = ({ offersCount }: AppProps): JSX.Element => (
  <BrowserRouter>
    <Routes>
      <Route index element={<Main offersCount={offersCount} />} />
      <Route path={AppRoute.Login} element={<Login />} />
      <Route path={`${AppRoute.Property}/:id`} element={<Property />} />
      <Route
        path={AppRoute.Favorites}
        element={
          <PrivateRoute authorizationStatus={AuthorizationStatus.NoAuth}>
            <Favorites />
          </PrivateRoute>
        }
      />
      <Route path="*" element={<NotFound />} />
    </Routes>
  </BrowserRouter>
);

export default App;
```

