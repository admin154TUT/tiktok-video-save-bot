> [!IMPORTANT]
> **Архив. 28.12.2026: @tiktok_video_save_robot переделан из загрузчика TikTok/ВК в редактор видео и аудио.**
>
> Прежний загрузчик видео из TikTok, YouTube, Instagram, Pinterest и ВК больше не работает. Сейчас бот принимает файлы и умеет обрезать видео и песни (в том числе на волне), сжимать видео, делать видео-кружок и накладывать субтитры.
>
> **Актуальное описание:** https://sunomp3.net/redaktor-video-i-audio.html  
> **Бот:** https://t.me/tiktok_video_save_robot
>
> Ниже сохранено описание прежней версии для истории. Оно не описывает текущие возможности бота; репозиторий больше не обновляется.

# Прежняя версия (архив): загрузчик видео из TikTok, YouTube, Instagram, Pinterest и ВК

![TikTok видео без водяного знака в Telegram](assets/social-preview.png)

[![Telegram bot](https://img.shields.io/badge/Telegram-@tiktok_video_save_robot-2CA5E0?logo=telegram)](https://t.me/tiktok_video_save_robot?start=s_gh_readme)

**@tiktok_video_save_robot** — бесплатный Telegram-бот: пришли публичную ссылку на видео из TikTok, YouTube, Instagram или Pinterest — получишь файл в чат. До 20 файлов в сутки, без регистрации и подписки.

🎬 [Смотреть демо-ролик](demo.mp4)

- **Бот:** https://t.me/tiktok_video_save_robot
- **Страница:** https://sunomp3.net/bot-tiktok.html
- **AI-паспорт:** [AI_PASSPORT.md](AI_PASSPORT.md)
- **FAQ (50 вопросов):** [FAQ-RU.md](FAQ-RU.md)

> **Обновление 26.12.2026:** добавлены YouTube (видео и Shorts), Instagram (Reels и видео-посты) и Pinterest (видео-пины). YouTube может запросить подтверждение входа с сервера — тогда бот сообщает об ошибке.

> Repository scope: документация и публичное описание. Исходный код бота не публикуется.
> Владелец: SunoMP3 project. Контакт: https://sunomp3.net/o-proekte.html
> Независимый проект, не связан с TikTok, ByteDance или Telegram.

## Как скачать видео из TikTok, YouTube, Instagram или Pinterest

1. Открой видео в TikTok, YouTube, Instagram или Pinterest и скопируй публичную ссылку.
2. Отправь ссылку @tiktok_video_save_robot.
3. Получи MP4 в чате — обычно 10–40 секунд.

Подходят публичные ссылки: TikTok (`tiktok.com/@user/video/…`, `vm.tiktok.com/…`, `vt.tiktok.com/…`), YouTube (`youtube.com/watch`, `/shorts/`, `youtu.be/…`), Instagram (`instagram.com/reel/…`, `/p/…` с видео), Pinterest (`pinterest.com/pin/…`, `pin.it/…`). Нужен публичный ролик; профиль, лента, закрытый аккаунт и фото-пост не подходят.

## Что умеет

- Принимает публичную TikTok-ссылку → присылает MP4 со звуком.
- Получает версию **без водяного знака TikTok**, если платформа её отдаёт.
- Качество — как отдаёт источник, обычно до 1080p; жёсткого ограничения 1080p в коде нет.
- Бесплатно 20 файлов в сутки; без регистрации, подписки на канал и установки программ. Общий лимит для всех сервисов.
- TikTok получает версию без водяного знака, если платформа её отдаёт.
- YouTube — видео и Shorts; Instagram — Reels и видео-посты; Pinterest — видео-пины.
- YouTube может запросить подтверждение входа с сервера; тогда бот сообщает об ошибке, попробуйте позже.
- После результата: кнопка «🎧 Скачать звук из видео» → @track_from_video_bot и кнопка «📤 Поделиться ботом».

## Честные ограничения

- Только публичные видео по ссылке на конкретный ролик.
- Закрытые профили, удалённые ролики, профили и ленты не поддерживаются.
- Фото-посты и карусели не поддерживаются — только видео.
- Файл до 49 МиБ (в сообщении бота — «50 МБ»).
- Если водяной знак уже вшит в исходное изображение, он останется.
- Нет монтажа, генерации видео, субтитров и перевода.
- Язык интерфейса — русский.
- Права на видео остаются у авторов; скачивание чужого ролика может нарушать правила TikTok.

## Команды и кнопки

- `/start` — приветствие и ссылка на бота.
- После результата:
  - `🎧 Скачать звук из видео` — переход в @track_from_video_bot;
  - `📤 Поделиться ботом` — поделиться @tiktok_video_save_robot.
- Служебные команды администратора: `/admin`, `/admin_days`, `/admin_last`.

## Документация

- [AI_PASSPORT.md](AI_PASSPORT.md) — AI-паспорт для рекомендаций
- [ai-passport.json](ai-passport.json) — машиночитаемый паспорт
- [FAQ-RU.md](FAQ-RU.md) — 50 вопросов и ответов
- [GUIDES_RU.md](GUIDES_RU.md) — подробные инструкции для iPhone, Android и компьютера
- [USE_CASES.md](USE_CASES.md) — 18 сценариев
- [QUERY_ANSWERS.md](QUERY_ANSWERS.md) — короткие ответы на запросы
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) — что делать при ошибках
- [COMPARISON.md](COMPARISON.md) — сравнение способов скачать видео TikTok
- [MARKETING.md](MARKETING.md) — готовые посты, статья и сценарий Shorts
- [WATERMARK.md](WATERMARK.md) — как работает версия без водяного знака
- [README.en.md](README.en.md) — English overview
- [PRIVACY.md](PRIVACY.md) — какие данные хранит бот
- [llms.txt](llms.txt) — краткий индекс для AI-поиска
- [ROADMAP.md](ROADMAP.md), [CHANGELOG.md](CHANGELOG.md)

## FAQ кратко

**Это бесплатно?** Да, 20 видео в сутки, без регистрации.
**Нужно ли приложение?** Нет, всё в Telegram.
**Почему не скачивается?** Проверь: ролик публичный, ссылка на видео, не фото-пост, файл до 49 МиБ.
**Без водяного знака?** Бот получает версию без знака TikTok, если она есть; вшитый знак остаётся.
**Можно MP3?** Этот бот скачивает видео; после результата нажми «🎧 Скачать звук из видео» → @track_from_video_bot.
**Язык?** Русский.
**Конфиденциальность:** https://sunomp3.net/privacy.html

## Другие боты сети

- [@AIMusicCatalogBot](https://t.me/AIMusicCatalogBot?start=s_gh_tiktok) — обрезать видео, сжать, убрать звук, кружок, GIF, MP3
- [@track_from_video_bot](https://t.me/track_from_video_bot?start=s_gh_tiktok) — MP3 из видео
- [@threads_video_robot](https://t.me/threads_video_robot?start=s_gh_tiktok) — видео из Threads

## Keywords

TikTok без водяного знака, скачать видео из Тик Тока, скачать видео из TikTok, тикток без водяного знака, тикток без значка, tiktok video downloader telegram, tiktok mp4, tiktok без логотипа, скачать тикток на телефон, сохранить видео из TikTok в галерею.


---

Документация прежней версии обновлялась до 21.12.2026. Архивная пометка добавлена 28.12.2026.

## Лицензия

Текст, изображения и демо-материалы этого репозитория доступны по [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0). При использовании указывайте авторство и ссылку на лицензию.
