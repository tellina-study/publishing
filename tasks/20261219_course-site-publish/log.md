# Лог

## 2026-12-19
- Подтверждён домен https://lessons.tellian.io/; live-сайт содержит лекции 1–9 и семинары 1–10.
- Найдена ветка `kb-course-site-launch`; в worktree `/home/levko/publishing-wt` создана `kb-course-site-use-46` от локальной `main`, влиты `kb-course-site-launch` и более свежая `kb-course-site-sem05`.
- GitHub app отказал в создании issue (403); issue #46 создан через локальный `gh`.
- В `/home/levko/AI-usage-lessons` актуальная `origin/main` не содержит ожидаемых финальных файлов лекции 15 (верхнеуровневых `speech.md`, `deck.yaml`, `rendered/lec-15.pdf`) и семинара 14 (`deck.yaml`, `rendered/sem-14.pdf`). У семинара 11 есть PPTX, но нет PDF, требуемого генератором.
- SSH к `root@88.218.62.36:22` из этой сессии тайм-аутится; `course-site/deploy/deploy.sh` требует этот доступ для публикации.
- Публичные файлы сайта не изменялись.
- Ветка `origin/issue-143-lec-15` содержит лекцию 15 с `deck.yaml`, `speech.md`, PDF и PPTX, но не влита в `origin/main`; текущий опубликованный источник основной ветки этим не заменялся.
- В доступной ветке `origin/seminar14-voice-redesign` также нет финального `sem-14/deck.yaml` и PDF.
