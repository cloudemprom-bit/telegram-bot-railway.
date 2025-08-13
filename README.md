# Minimal Telegram Bot for Railway

Простий бот, який відповідає **"Привіт"** на команду `/start`. Готовий до деплою на Railway.

## Локальний запуск
1. Встанови Python 3.10+.
2. Створи файл `.env`, скопіювавши `.env.example`, і встав свій токен:
   ```
   TELEGRAM_BOT_TOKEN=123456:ABC...
   ```
3. Встанови залежності:
   ```
   pip install -r requirements.txt
   ```
4. Запусти:
   ```
   python bot.py
   ```

## Деплой на Railway (24/7)
1. Запуш цей репозиторій на GitHub (або завантаж файли через **Upload files**).
2. На Railway: **New Project → Deploy from GitHub Repo** і вибери свій репозиторій.
3. Після створення сервісу відкрий **Variables** і додай:
   - `TELEGRAM_BOT_TOKEN` = твій токен від @BotFather
4. Перейдіть у **Deployments** → натисни **Redeploy** (якщо не стартував автоматично).
5. Тип процесу визначається файлом `Procfile`: запускається **worker** `python bot.py`.

Готово: бот має відповідати на `/start`.

### Поширені питання
- **Чому потрібен Procfile?** Railway читає його й запускає воркер-процес без веб-сервера.
- **Чи потрібен webhook?** Ні, ми використовуємо **long polling**, який добре працює на Railway як worker.
