# Start game flow

Кратко:
- Встать в очередь (`/api/user/queue/`).
- Периодически проверять статус (`/api/user/active/status/`).
- После `approved` подключаемся к игровому хосту (GameStream/Sunshine) по `ip_address`, Moonlight получает/показывает одноразовый PIN от хоста; отправляем этот PIN в `/api/pin/user/device/`.
- Затем запускать удалённую сессию на выданном `ip_address`.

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

## 3) Отправить PIN на устройство
Когда статус `approved`, подключаемся к хосту по `ip_address`: Moonlight инициирует pairing с GameStream/Sunshine и получает одноразовый PIN от хоста (обычно 4 цифры). Этот PIN не приходит из `ctrl.cloudplay.uz`, его выдаёт хост. Далее отправляем PIN в API:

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
После успешной установки PIN запускаем стрим/сессию на `ip_address`, полученный на шаге 2. Напоминание: используй актуальный `access_token` или обнови через refresh при 403.
