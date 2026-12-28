# Сайт GRANDAR: фільм про вантаж

Готовий статичний сайт, збірка не потрібна.

## Подивитися на комп'ютері
Code → Download ZIP, розпакуйте архів і відкрийте `index.html` у Chrome, Edge або Safari.

## Увімкнути сайт на GitHub Pages
1. Settings → General → Danger Zone → Change visibility → Public (на безкоштовному тарифі Pages працює лише з публічним репозиторієм).
2. Settings → Pages → Deploy from a branch → `main`, папка `/ (root)` → Save.
3. За кілька хвилин сайт відкриється: https://alexnooo.github.io/grandar-film/

## Перед запуском
- Приберіть з `index.html` рядок `<meta name="robots" content="noindex">`, інакше Google не покаже сайт.
- Форма лише копіює текст заявки. Клієнт сам надсилає його в Telegram @grandar_team.

## Що де лежить
- `index.html`: тексти, стилі та сцени
- `seq/`: кадри роликів (море, порт, траса, кордон, склад)
- `tex/`: супутникові знімки Землі
- `fonts/`: Geologica і Golos Text (ліцензія SIL OFL)
- `three.min.js`: бібліотека Three.js r128 (ліцензія MIT)
