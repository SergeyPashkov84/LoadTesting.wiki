Эти настройки отвечают за потоки передачи данных между FRONT и CRM.

Файл /etc/php/8.2/fpm/pool.d/www.conf

***

Значения было:

_pm.max_children = 1000_

_pm.start_servers = 50_

_pm.min_spare_servers = 50_

_pm.max_spare_servers = 200_

***
Значения стало:

_pm.max_children = 600_

_pm.start_servers = 100_

_pm.min_spare_servers = 100_

_pm.max_spare_servers = 300_

***

Максимальное значение потоков мы урезали чтобы снизить нагрузку на CRM.

Остальные настройки увеличили чтобы держать изначально больше включенных коннектов.

Более подробно про оптимизацию воркеров смотрите [здесь](https://habr.com/ru/companies/otus/articles/582442/) и [здесь](https://jakondo.ru/nastrojka-pm-max_children-dlya-php-fpm/)
