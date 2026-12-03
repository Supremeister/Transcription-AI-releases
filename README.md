<div align="center">

# Транскрибатор

**Расшифровка аудио и видео на твоём компьютере. Всё локально, ничего не уходит в облако.**

[![version](https://img.shields.io/github/v/release/Supremeister/Transcription-AI-releases?style=flat-square&color=0C3B26&label=%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F)](https://github.com/Supremeister/Transcription-AI-releases/releases)
[![platform](https://img.shields.io/badge/Windows-10%20%7C%2011-0C3B26?style=flat-square&logo=windows&logoColor=white)](#)
[![local](https://img.shields.io/badge/%D0%BB%D0%BE%D0%BA%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE-%D0%B1%D0%B5%D0%B7%20%D0%BE%D0%B1%D0%BB%D0%B0%D0%BA%D0%B0-8A6D3B?style=flat-square)](#)

<br>

[![Download GPU](https://img.shields.io/badge/Download_GPU_%C2%B7_1.9_GB-0C3B26?style=for-the-badge&logo=nvidia&logoColor=white)](https://github.com/Supremeister/Transcription-AI-releases/releases/latest/download/Transcriptor-GPU-Setup.exe)
[![Download CPU](https://img.shields.io/badge/Download_CPU_%C2%B7_390_MB-0C3B26?style=for-the-badge&logo=intel&logoColor=white)](https://github.com/Supremeister/Transcription-AI-releases/releases/latest/download/Transcriptor-CPU-Setup.exe)

<sub>GPU — для компьютеров с NVIDIA, быстрее в 5–10 раз. CPU — без видеокарты, легче и медленнее.</sub>

</div>

---

## Что это

Оболочка на Electron для транскрибации. Принимает любой файл со звуком — аудио или видео. На выходе — текст. Модели работают на твоём железе, ничего не уходит в облако.

Внутри — пул моделей: нужную или рекомендованную можно скачать из приложения, ассортимент пополняется. Сборки две — CPU и GPU; если не знаешь, что потянет компьютер, запусти тестер.

## Возможности

| | |
|---|---|
| **Текст из любого файла** | m4a, mp3, wav, mp4, mov, mkv, avi — до 500 МБ на запись. |
| **Спикеры и пунктуация** | Видно, кто говорит и где: разделение по голосам, знаки препинания и регистр. |
| **Obsidian** | Расшифровка автоматически попадает в рабочую базу проекта. |
| **AI-разбор** | Из текста достаются задачи, цели, сроки и ключевые выводы. |
| **Типы диалогов** | Готовые схемы разбора: «Своё», «Клиент», «Ментор». |
| **Профиль пользователя** | Контекст и настройки сохраняются между сессиями. |

## Как это работает

1. Закинул файл — приложение распознало речь и разобрало по спикерам.
2. Если включён AI-анализ, получил текст и разбор по выбранной схеме.
3. Дальше работаешь с расшифровкой и заметкой в Obsidian, а не слушаешь запись второй раз.

## ТЕСТЕР СИСТЕМЫ

[![Download Tester](https://img.shields.io/badge/Download_Tester-8A6D3B?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/Supremeister/Transcription-AI-releases/releases/latest/download/Transcriptor-Tester.exe)

Для тех, кто не знает, есть ли у него видеокарта: запусти тестер — он проверит систему и подскажет, какой вариант выбрать, GPU или CPU.

## Что учесть

- Модели распознавания скачиваются при первом запуске — один раз, с докачкой.
- AI-разбор необязателен и по умолчанию выключен: подключи Pi (вход через ChatGPT) или свой OpenAI-совместимый API — модель и ключ указываешь сам.
- Код в релизном репозитории закрыт; здесь только готовые сборки.

<div align="center">

[Все версии и изменения](https://github.com/Supremeister/Transcription-AI-releases/releases)

</div>