# gitea-translate-RUS
Полная локализация интерфейса Gitea 28.4.0 на русский язык.
За основу взят оригинальный файл англоязычной локализации locale_en-US.json, количество строк совпадает.
<img width="1912" height="914" alt="image" src="https://github.com/user-attachments/assets/e52ded88-d71a-4cee-869b-fa1cc1d9b825" />

## Установка
1. Скопировать файл в директорию к данным приложения, например: `/var/lib/gitea/custom/options/locale`

`sudo cp locale_ru-RU.json /var/lib/gitea/custom/options/locale/locale_ru-RU.json`

Путь можно посмотреть в панели управления.

2. Дать права:
   
`sudo chown git:git /var/lib/gitea/custom/options/locale/locale_ru-RU.json`

`sudo chmod 644 /var/lib/gitea/custom/options/locale/locale_ru-RU.json`

4. Перезапустить Gitea:
   
`sudo systemctl restart gitea`

5. Обновить страницу в браузере с открытой Gitea

Выбрать русский язык, проверить локализацию.
