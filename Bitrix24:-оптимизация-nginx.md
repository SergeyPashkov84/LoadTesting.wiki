Если во время нагрузочного тестирования возникают ошибки:

<img width="910" height="172" alt="image" src="https://github.com/user-attachments/assets/2c72e45e-8061-44f7-bace-711d5348d858" />

и в логах nginx ошибки:
2025/09/18 17:47:27 [error] 23205#23205: *133256 upstream timed out (110: Connection timed out) while reading response header from upstream, client: 158.160.164.51, server: run.someidea.ru, request: "POST /?login=yes HTTP/1.1", upstream: "fastcgi://unix:/run/php/php8.0-fpm.sock", host: "run.someidea.ru", referrer: "https://run.someidea.ru/"

И время отклика транзакций приближается к 1 минуте:
<img width="569" height="310" alt="image" src="https://github.com/user-attachments/assets/16d7a29e-9c87-4b54-84cf-542b437d8aaf" />

то это значит что в nginx обрезает все запросы по таймауту, длительность которого по умолчанию равна 1 минуте

Это правится в конфиге /etc/nginx/nginx.conf

Нужно поправить следующие поля:

<img width="431" height="319" alt="image" src="https://github.com/user-attachments/assets/2671c218-a21d-4e51-8f4b-7c064748e3d8" />

Увеличить параметр, к примеру, до 5 минут

И мы видим результат, запросы больше не режутся:
<img width="565" height="291" alt="image" src="https://github.com/user-attachments/assets/8b610a58-f41a-475e-a1de-5caaa5dbc1ee" />

И ошибок, связанных с авторизацией, больше нет:
<img width="1135" height="109" alt="image" src="https://github.com/user-attachments/assets/8cdc7dad-22ba-4dcf-aeb9-d607cb9bbde1" />




