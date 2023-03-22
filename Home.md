# Welcome to the tugas-kelompok-2 wiki!

You Can pull this repo


***
## Preparation

on directory please run command

`composer install`

Create file .env from copy .env.example
change database config with :

`DB_CONNECTION=sqlite` <br />
`DB_HOST=127.0.0.1`

Create Databse Sqllite on directory **database** <br /> <br />
file format = **database.sqlite**

***
## Running with data dummy

Create table and data dummy
run command

`php artisan migrate:fresh --seed`

***
## Running Aplication

run command

`php artisan serve --port=80`

