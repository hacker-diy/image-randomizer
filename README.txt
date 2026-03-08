# Image Randomizer — PWA build

Готовая GitHub Pages версия.

## Что внутри
- `index.html` — основное приложение
- `manifest.webmanifest` — PWA manifest
- `sw.js` — service worker для кэша и офлайна
- `icons/` — технические иконки для установки PWA
- `.nojekyll` — чтобы GitHub Pages отдавал файлы без сюрпризов

## Как загрузить на GitHub
1. Создай новый репозиторий.
2. Загрузи в корень репозитория все файлы из этой папки.
3. В GitHub открой **Settings → Pages**.
4. В `Build and deployment` выбери `Deploy from a branch`.
5. Выбери ветку `main` и папку `/ (root)`.
6. После публикации открой ссылку GitHub Pages на телефоне.
7. Установи приложение через браузер.

## Как работает кэш
- При первом открытии онлайн приложение сохраняет shell-файлы в кэш.
- После этого основная оболочка открывается даже без сети.
- Пользовательские изображения и настройки продолжают храниться в браузере устройства.

## Важно
Если будешь обновлять приложение, меняй `CACHE_VERSION` в `sw.js`, чтобы телефон подтянул новую сборку.


FIXES v2:
- hidden settings trigger made more reliable on mobile (triple tap IMAGE)
- gear button on main screen no longer opens public library; it now shows a hint about hidden settings
- safe-area padding added for phones with notch / dynamic island
- main stage vertical padding reduced so images sit higher and more centered
- cache version bumped; if old build appears, remove old Home Screen app and reopen the site once online

FIXES v3:
- main gear button no longer opens the library; it now only shows a hint for hidden settings
- public library mode from main screen is protected from destructive actions (delete / clear all)
- service worker navigation cache hardened so failed / non-OK navigations do not overwrite cached shell
- removed dead code and stripped the unused backup source file from the production build
