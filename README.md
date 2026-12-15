# Ника Баева · AI-native комьюнити-менеджер

Я веду Telegram-сообщества в EdTech и для разработчиков: поддержка участников, эксперты, контент, аналитика и мероприятия. Рутину этой работы я передала ИИ-ассистенту и за год собрала из живых рабочих задач набор скиллов. Каждый скилл показывает, как я думаю о сообществе и какую часть работы делает ИИ.

English summary is below.

## Скиллы

| Скилл | Какую задачу решает | На входе | На выходе |
|---|---|---|---|
| [community-analytics](skills/community-analytics/SKILL.md) | Что на самом деле происходит в сообществе и что сделано за месяц | Combot, TGStat, статистика Telegram, выгрузка чата, переписки и созвоны | метрики и итоги года, счёт обращений и черновик FAQ, отчёт «Направление / Действия», саммари встреч |
| [community-content](skills/community-content/SKILL.md) | Посты, анонсы и закрепы, которые ведут к действию | заметка эксперта, черновик | пост, вопрос эксперту, ссылки с UTM |
| [facilitation-and-consulting](skills/facilitation-and-consulting/SKILL.md) | Живые групповые форматы и консультации по сообществам | запрос группы или компании | программа мастермайнда или форсайта, пост по итогам, предложение консультации, план развития чата |
| [writing-in-my-voice](skills/writing-in-my-voice/SKILL.md) | Тексты, в которых автор узнаёт себя | голосовое или черновик | текст словами автора, пост, тред, чистка от машинного стиля |
| [job-hunt](skills/job-hunt/SKILL.md) | Поиск работы от вакансии до собеседования | резюме, условия, вакансия | таблица вакансий с рисками, сопроводительное, резюме, подготовка к собеседованию |

## Принципы

- ИИ готовит, человек решает. Ничего не публикуется и не отправляется другим людям без проверки.
- Факты только из источников. Если цифры нет, ставится плейсхолдер и вопрос.
- Слова участников и автора не переписываются в «красивые».
- Личные данные участников и внутренние данные компаний в тексты и примеры не попадают. Все примеры обезличены или придуманы.

## Как установить

Каждый скилл лежит в своей папке `skills/<название>/SKILL.md` в формате Agent Skills.

- Claude.ai: заархивируй папку скилла в zip и загрузи в Settings > Capabilities > Skills.
- Claude Code: скопируй папку в `~/.claude/skills/` или в `.claude/skills/` проекта.
- Codex и другие агенты: скопируй папку туда, где агент ищет скиллы, например `.agents/skills/`.

Инструкции и примеры написаны на русском.

## English summary

I am Nika Baeva, a community manager for Telegram communities in EdTech and developer products. This repository is my AI-native portfolio: five agent skills built from real community work. They cover community analytics and reporting (metrics, FAQ mining from chat exports, monthly task reports, meeting summaries), community content with UTM tracking, facilitation and community consulting, writing in the author's own voice, and my job search workflow. Each skill has a clear input, a step-by-step method and an anonymized example. The rule behind all of them: AI prepares, a human decides and publishes.
