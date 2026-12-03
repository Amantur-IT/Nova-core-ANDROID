NOVA CORE — ШАБЛОН ДЛЯ СБОРКИ ANDROID APK

1. Распакуй архив.
2. В папке www удали PUT_ORIGINAL_INDEX_HERE.txt.
3. Скопируй туда СВОИ оригинальные файлы из Nova Core:
   index.html, icon.svg, manifest.webmanifest и sw.js (если он есть).
   index.html должен находиться непосредственно в www/.
4. Создай GitHub-репозиторий (или отдельную ветку) и загрузи содержимое этой папки.
5. На GitHub открой Actions → Build Nova Core APK → Run workflow.
6. После успешной сборки открой завершённый запуск workflow и скачай artifact
   Nova-Core-debug-APK. Внутри будет app-debug.apk.

ВАЖНО:
- Это подготовительный шаблон, не готовый APK.
- APK появится только после загрузки проекта в GitHub и успешной сборки Actions.
- Это debug APK для тестирования. Для публичного релиза понадобится подписанный release APK/AAB.
- В исходном index.html голосовой режим использует Web Speech API
  (SpeechRecognition и speechSynthesis). Android WebView может не поддерживать
  распознавание речи так же, как Chrome. Нативное распознавание речи и корректная
  выдача разрешения RECORD_AUDIO — отдельный следующий этап, его нужно реализовать
  и проверить на реальных устройствах.
- Не публикуй API-ключи и секреты внутри index.html или репозитория.
