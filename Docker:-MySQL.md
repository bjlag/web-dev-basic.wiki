## Подключение

Параметры подключения указываются в файле _docker-compose.yml_ у контейнера **db** в секции **environment**.

````
Имя конейнера           Хост                    db
MYSQL_DATABASE          Имя базы                dev
MYSQL_USER              Имя пользователя        dev
MYSQL_PASSWORD          Пароль пользователя     dev
MYSQL_ROOT_PASSWORD     Пароль рута             root
````

## Файлы базы

Файлы базы хранятся в папке _/docker/var/data/mysql_.

## phpMyAdmin
 
Подключение по адресу _dev.local:8080_.

Чтобы подключиться, например, через MySQLWorkbench указываем:

````
Хост:                   localhost
Порт:                   3306
Имя пользователя:       dev
Пароль пользователя:    dev
````