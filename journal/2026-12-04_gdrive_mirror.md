# 2026-12-04 — Зеркало релиза v2.0.0 на Google Drive

## Зачем
Просьба LinDrawn9 (комментарий от 25.10.2026) и пользователя: положить релиз на Google Drive
как альтернативное зеркало (Nexus режет часть скачиваний, GitHub посещают единицы).

## Что сделано
1. Локальные temp-архивы после уборки Temp отсутствовали, поэтому файлы скачаны заново
   из GitHub release v2.0.0 (asset browser_download_url, проверены размеры):
   - `FagotM2_v2.0.0_GOG19_AUTO.zip` — 156 571 B;
   - `FagotM2_2.0.0_NEXUS_CLEAN.zip` — 144 012 B.
2. Загружены на Google Drive аккаунта пользователя (Chrome, browse MCP, ручной UI-сценарий:
   «Создать» → «Загрузить файл», затем «Открыть доступ» → «Все, у кого есть ссылка» → «Читатель»).
3. Проверено анонимным скачиванием через `drive.usercontent.google.com/download?...`:
   оба файла отдают HTTP 200, размер совпадает, первые байты `50 4b 03 04` (ZIP).

## Ссылки (публичные, «читатель по ссылке»)
- AUTO:  https://drive.google.com/file/d/16RtssYXtXITlrb1VPg9G6QrXTwTJ0z8H/view?usp=sharing
- CLEAN: https://drive.google.com/file/d/1Wwkk5QTRkycCZ_v7QhFwjxB-nXq0CMXl/view?usp=sharing

## Примечания
- Wi-Fi/Chrome периодически «засыпает» и browse-расширение перестаёт отвечать
  (`browser isn't answering`), лечится фокусом на окне Chrome и повторным `tabs new`.
- Скрипты проверки доступа лежат вне репо:
  `support_30264904/gh_download.py`, `gdrive_check.py`, `gdrive_check2.py`, `gdrive_check3.py`.
- Пароль PAK и API-ключ в зеркала/журнал не попадали.
