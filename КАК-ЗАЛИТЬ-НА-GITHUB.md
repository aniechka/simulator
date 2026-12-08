# Как выложить игру на GitHub

В папке (или архиве) github-site лежат все файлы сайта:
index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, apple-touch-icon.png, README.md, .nojekyll

1. На github.com нажми «+» → New repository. Имя, например, anya-game. Поставь Public и нажми Create repository.
2. На странице репозитория выбери «uploading an existing file».
3. Перетащи ВСЕ файлы из папки github-site (не саму папку, а то, что внутри). Файл .nojekyll не виден на некоторых телефонах: если не получается, ничего страшного, без него тоже работает.
4. Внизу нажми Commit changes.
5. Settings → Pages → Source: «Deploy from a branch» → Branch: main, папка / (root) → Save.
6. Через 1–2 минуты ссылка будет такой: https://ТВОЙ-НИК.github.io/anya-game/
7. Открой её на телефоне: сначала появится выбор телефона и браузера с инструкцией, потом кнопка «ИГРАТЬ».

Если обновишь index.html, а на телефоне осталась старая версия: открой игру в браузере один раз заново (кэш обновится).
