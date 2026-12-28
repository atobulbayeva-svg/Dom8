# Dom8: бот кофейни «Fade In»

ДЗ 8, system prompt. Telegram-бот вымышленной кинокофейни: отвечает на вопросы про меню, афишу и правила брони, принимает бронь столика. Ответы даёт модель через OpenRouter, бронь проверяет код.

## Файлы

| Файл | Зачем |
|---|---|
| `system_prompt.md` | роль, тон, правила и сценарий брони |
| `menu.md` | единственный источник фактов: меню, цены, афиша, правила брони |
| `booking_prompt.md` | достаёт из сообщения гостя поля брони в JSON |
| `booking_rules.py` | проверки даты, времени, числа гостей и телефона |
| `bot.py` | сам бот: Telegram, вызов модели, диалог брони |

## Что умеет

- `/start`, `/menu`, `/afisha`: приветствие, меню и афиша выходного дня.
- `/book`: бронь по шагам, `/cancel` её отменяет. Заявку можно написать и одним сообщением.
- На посторонние темы бот вежливо отказывает, а если ответа нет в меню, ставит `[уточнить]`. Это правила из system prompt.
- Подтверждённые брони сохраняются в `bookings.csv`, в репозиторий этот файл не попадает.

## Запуск

```powershell
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
copy .env.example .env   # впишите TELEGRAM_BOT_TOKEN и OPENROUTER_API_KEY
.venv\Scripts\python bot.py
```

Следующие версии бота: [Dom9](https://github.com/atobulbayeva-svg/Dom9), [Dom10](https://github.com/atobulbayeva-svg/Dom10), [11urok](https://github.com/atobulbayeva-svg/11urok).
