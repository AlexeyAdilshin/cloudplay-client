# Start game flow

Кратко:
- Проверить/освежить токены, при необходимости залогиниться.
- Получить профиль и показать данные пользователя + кнопку «Подключиться».
- Встать в очередь (`/api/user/queue/`), показывать ожидание.
- Пуллить статус (`/api/user/active/status/`) до `approved`.
- При `approved` подключиться к хосту по `ip_address`, получить одноразовый PIN из pairing Moonlight → отправить PIN на `/api/pin/user/device/`.
- Затем стартовать стрим на выданном `ip_address`.

## 0) Проверка токенов и логин
- При старте: если есть `access`/`refresh`, пробуем рабочий `access`, иначе refresh; если оба протухли — открыть форму логина (логин/пароль).
- Логин: POST `/api/login/user/` → сохранить `access`/`refresh`.
- После успешной авторизации: GET `/api/user/active/status/` чтобы показать данные пользователя.
- Любой запрос, вернувший 403 → попытка refresh, далее повтор запроса; если снова 403 → вернуть на экран логина.

## 1) Встать в очередь
POST `https://ctrl.cloudplay.uz/api/user/queue/`

Пример запроса:
```bash
curl 'https://ctrl.cloudplay.uz/api/user/queue/' \
  -H 'authorization: Bearer <access_token>' \
  -H 'content-type: application/json' \
  --data-raw '{"username":"example_user","user_id":1234,"email":"user@example.com"}'
```

Ответ:
```json
{
  "success": true,
  "status": "queue",
  "data": {
    "username": "example_user",
    "email": "user@example.com",
    "user_id": 1234,
    "status": "pending",
    "balance": 1000.0
  }
}
```

## 2) Пуллить статус
GET `https://ctrl.cloudplay.uz/api/user/active/status/`

Пример запроса:
```bash
curl 'https://ctrl.cloudplay.uz/api/user/active/status/' \
  -H 'authorization: Bearer <access_token>'
```

Вариант ответа `pending`:
```json
{"success": true, "status": "pending", "ip_address": null}
```

Вариант ответа `approved`:
```json
{"success": true, "status": "approved", "ip_address": "game.example.com:47989"}
```

## 3) Подключение, получение PIN, отправка на API
1. На `approved` создаём/обновляем хост в Moonlight по `ip_address` и инициируем pairing к GameStream/Sunshine.
2. GameStream отдаёт одноразовый PIN (обычно 4 цифры); Moonlight получает его в своём pairing-коллбэке.
3. Этот PIN отправляем в API:

POST `https://ctrl.cloudplay.uz/api/pin/user/device/`

Пример запроса:
```bash
curl 'https://ctrl.cloudplay.uz/api/pin/user/device/' \
  -H 'authorization: Bearer <access_token>' \
  -H 'content-type: application/json' \
  --data-raw '{"username":"example_user","user_id":1234,"pin":"0000"}'
```

Неудача (400):
```json
{
  "success": false,
  "status": "reverse",
  "message": "Pin o'rnatib bo'lmadi, boshqa pin yuborib ko'ring",
  "error": null
}
```

Успех:
```json
{
  "success": true,
  "status": "done",
  "message": "Pin muvaffaqiyatli o'rnatildi",
  "data": {
    "status": true
  }
}
```

## 4) Стартуем удалённую сессию
После успешной установки PIN запускаем стрим/сессию на `ip_address`, полученный на шаге 2. Любые 403 на API → обновить токен через refresh и повторить запрос.
