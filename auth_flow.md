# Auth flow

Кратко:
- Логин: получить `access`/`refresh` по логину и паролю.
- Работа с API: отправлять `Authorization: Bearer <access>`.
- При 403/expired: обновить `access` с помощью `refresh`.
- Профиль: запросить статус активного пользователя.

## Логин
POST `https://ctrl.cloudplay.uz/api/login/user/`

Request:
```json
{
  "username": "SomeUser",
  "password": "SomePassword"
}
```

Response:
```json
{
  "success": true,
  "result": {
    "access": "ACCESS_TOKEN_EXAMPLE",
    "refresh": "REFRESH_TOKEN_EXAMPLE",
    "username": "example_user",
    "user_id": 1234,
    "balance": 1000.0,
    "email": "user@example.com",
    "phone": "+10000000000"
  },
  "message": "User muvaffaqiyatli login qilindi"
}
```

## Профиль (активный пользователь)
GET `https://ctrl.cloudplay.uz/api/user/active/status/`

Response:
```json
{
  "success": true,
  "result": {
    "username": "example_user",
    "user_id": 1234,
    "balance": 1000.0,
    "email": "user@example.com",
    "firstName": "",
    "lastName": "",
    "phone": "998999010550",
    "group_id": 5
  }
}
```

Если `access` протух: HTTP 403 с телом `{"detail": "Invalid or expired token"}`.

## Обновление токена
POST `https://ctrl.cloudplay.uz/api/refresh/token/`

Request:
```json
{
  "refresh": "REFRESH_TOKEN_EXAMPLE"
}
```

Response:
```json
{
  "success": true,
  "result": {
    "access": "ACCESS_TOKEN_UPDATED",
    "refresh": "REFRESH_TOKEN_UPDATED"
  }
}
```
