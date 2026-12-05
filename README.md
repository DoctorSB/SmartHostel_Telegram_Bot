# SmartHostel — бот для прачечной общежития

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![aiogram](https://img.shields.io/badge/aiogram_3-26A5E4?logo=telegram&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

Telegram-бот, который решает вечную проблему общежития: свободна ли стиральная машина и когда заберут бельё с сушилки.

## Возможности

- выбор этажа (1–3) и машинки на этаже;
- 17 режимов стирки, у каждого своя длительность (от 3 до 230 минут);
- бот занимает машинку, ведёт обратный отсчёт и присылает уведомление, когда стирка закончится;
- сушилка: бронь на 6, 12, 24, 36, 48 или 72 часа с таким же уведомлением;
- журнал занятости в `active.json`: кто, когда и до какого времени занял машинку;
- кнопка «Перезапустить», чтобы отменить бронь.

## Стек

Python, aiogram 3 (FSM, inline-клавиатуры, asyncio-таймеры), Docker / docker-compose, PostgreSQL в конфиге.

## Запуск

```sh
git clone https://github.com/DoctorSB/SmartHostel_Telegram_Bot
cd SmartHostel_Telegram_Bot
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp exemple.env .env   # и заполните значения
python3 bot.py
```

Переменные `.env`:

```env
BOT_TOKEN=<токен от @BotFather>
ADMINS=<id администраторов через запятую>
USE_REDIS=False
DB_USER=...
DB_PASS=...
DB_NAME=...
DB_HOST=127.0.0.1
```

Через Docker: `docker compose up -d --build`.

## Лицензия

[MIT](LICENSE.md)
