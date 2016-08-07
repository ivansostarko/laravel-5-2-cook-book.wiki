# Requirements
* [Composer](https://getcomposer.org/)
* [Laravel 5.2](https://github.com/laravel/laravel/)
* [Redis](https://github.com/antirez/redis)
* [NodeJS](https://github.com/nodejs/node)

## Clone repository
```sh
git clone https://github.com/IvanSostarko/laravel-5-2-cook-book/
```

## Environment file
Rename .env.example to .env and copy source

## Edit MySQL config
Create database and edit .env
```sh
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=
DB_USERNAME=
DB_PASSWORD=
```
## Running Migrations
```sh
php artisan migrate
```
## Running Seeders
```sh
php artisan db:seed
```
## Setting App Name
```sh
php artisan app:name YourAppName
```

## Setting App URL
Edit line in .env file
```sh
APP_URL=
```
## Redis settings
Edit lines in .env file
```sh
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379
```
## Setting App URL
Edit lines in .env file
```sh
MAIL_ADDRESS=
MAIL_FROM=""
MAIL_DRIVER=smtp
MAIL_HOST=
MAIL_PORT=
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_ENCRYPTION=null
SWIFT_MAIL_LOG=true
```
## App Key
This is APP_KEY variable in .env file. You can generate one via
```sh
php artisan key:generate
```
## Run composer
```sh
composer install
```

## Setting file permissions
Most folders should be normal "755" and files, "644"

Laravel requires some folders to be writable for the web server user. 

```sh
sudo chgrp -R www-data storage bootstrap/cache
sudo chmod -R ug+rwx storage bootstrap/cache
```

