# InsideAds API Documentation

Добро пожаловать в документацию API платформы **[Inside Ads](https://insideads.net)**. Здесь вы найдёте информацию о том, как работать с API, описание доступных методов, параметры запросов, примеры использования и схемы обработки ошибок.

## Содержание

- [Введение](#введение)
- [Аутентификация](#аутентификация)
- [Методы API](#методы-api)
- [Контакты и поддержка](#контакты-и-поддержка)

## Введение

API **InsideAds** позволяет:
- Управлять объявлениями (создавать, обновлять, удалять).
- Получать статистику и отчёты.
- Интегрировать функционал рекламы в сторонние приложения.

Подробное описание методов можно посмотреть в [Swagger документации](https://api-partners.insideads.net/swdocs).

## Аутентификация

Для работы с API необходимо указывать действительный токен авторизации в заголовке запроса. Формат заголовка:

```http
authorization: token <YOUR_API_TOKEN>
```
Пример запроса:
```curl
curl -X GET "https://insideads_api.hmlabs.mzon.ru/ads/getAds?userId=269654" \
  -H "authorization: token 5c3805ffea58b6a1edbd6e23b3c57e1fac4bfaf7ab1de4126026b721e4cb2e23"
```

## Методы API

Получение списка объявлений

**Endpoint:** /ads/getAds

**Метод:** GET

**Описание:** Возвращает список рекламных объявлений пользователя. А также словари.

Параметры запроса:
* userId — ваш userId (владельца токена).
* languageCode — код языка, например, ru. (опционально)

Пример запроса:
```curl
curl -X GET "https://insideads_api.hmlabs.mzon.ru/ads/getAds?userId=269654" \
  -H "authorization: token 5c3805ffea58b6a1edbd6e23b3c57e1fac4bfaf7ab1de4126026b721e4cb2e23"
```

Остальные методы вы можете посмотреть в [Swagger документации](https://api-partners.insideads.net/swdocs).

## Контакты и поддержка

@mike_inside_ads