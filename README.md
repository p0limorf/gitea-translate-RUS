# gitea-translate-RUS
Полный перевод интерфейса Gitea.
За основу взят оригинальный файл англоязычной локализации locale_en-US.json

## Установка
1. Скопировать файл в директорию к данным приложения, например: `/var/lib/gitea/custom/options/locale`

`sudo cp locale_ru-RU.json /var/lib/gitea/custom/options/locale/locale_ru-RU.json`

Путь можно посмотреть в панели управления.

2. Дать права:
   
`sudo chown git:git /var/lib/gitea/custom/options/locale/locale_ru-RU.json`

`sudo chmod 644 /var/lib/gitea/custom/options/locale/locale_ru-RU.json`

4. Перезапустить Gitea:
   
`sudo systemctl restart gitea`

6. Обновить страницу в браузере с открытой Gitea

Выбрать русский язык, проверить локализацию.
