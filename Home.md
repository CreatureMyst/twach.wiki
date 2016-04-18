# Инструкции по деплою
Чтобы развернуть проект у себя, необходимо провернуть совсем немного телодвижений.

* Установить backend вендоры. `$ composer install`. После установки вам предложат сформировать файл параметров.
* Установить frontend вендоры. `$ bower install`.
* Создать БД. `$ ./app/console doctrine:database:create`. БД задается в файле параметрах. (этот шаг можно пропустить, если вы привыкли создавать БД другими способами).
* Выполнить местный аналог миграций. `$ ./app/console doctrine:schema:update --force`. Подробнее о создании схемы БД и что такое schema:update [здесь](http://symfony.com/doc/current/book/doctrine.html#creating-the-database-tables-schema).
* Залить файлик sessions.sql в БД. `$ mysql -u %username% -p %pass% %dbname% < sessions.sql`. (Это таблица для сессий. С ней не происходит толком никаких манипуляций в проекте, а нужна для SessionHandler, поэтому я не создавал модель для нее).
* Запилить хост в вашем веб-сервере, либо развернуть встроенный. `$ ./app/console server:start`.
* Запустить вебсокет-сервер. `$ ./app/console gos:websocket:server`. Подробнее [здесь](https://github.com/GeniusesOfSymfony/WebSocketBundle#step-4-launching-the-server).


# Структура БД
![](http://i.imgur.com/qbNmOae.png)
