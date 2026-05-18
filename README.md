# SoundCloud Telegram Bot

Telegram-бот для поиска музыки в SoundCloud-подобном интерфейсе: пользователь отправляет запрос, получает страницы результатов, может открыть песни, альбомы, плейлисты и при разрешенной настройке скачать аудио.

## GitHub Description

Telegram bot for SoundCloud search with inline pagination, track menus, optional audio downloads and a polished Telegram UI.

## Возможности

- Поиск треков по текстовому запросу.
- Inline-пагинация результатов.
- Меню песен, альбомов и плейлистов.
- Стартовый стикер из набора HeartBalloons.
- Настраиваемые лимиты поиска и количества результатов.
- Опциональная отправка аудио-файлов через `ALLOW_AUDIO_DOWNLOADS`.
- Тесты форматирования и package layout через `src/`.

## Установка

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
cp .env.example .env
```

Заполните `.env`:

```env
BOT_TOKEN=123456:replace_me
ALLOW_AUDIO_DOWNLOADS=false
```

## Запуск

```bash
.venv/bin/python -m sc_telegram_clone.bot
```

## Проверка

```bash
.venv/bin/python -m pytest
```

## Важно

Не публикуйте `.env`, `.venv/`, папку `downloads/`, логи и временные файлы. Включайте загрузку аудио только для контента, который вы имеете право скачивать и распространять.

