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
## Setting App name
```sh
php artisan app:name YourAppName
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
