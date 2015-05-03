Welcome to the LookItsALaravelCrud wiki!

Create the Laravel project with a:
composer create-project laravel/laravel --prefer-dist project_name

Rename the .env file because we aren't maintaining a separate dev and production - we're just practicing our code now.

Add Illuminate HTML with a:
composer require illuminate/html

Then, add the Html service provider and aliases for the Html and Form Facade classes.

Hook the public directory up to the root of an Apache virtual host

Configure the DB

Generate models with a:
php artisan make:model ModelName

Then, edit the migrations file to add columns and constraints, and run:
php artisan migrate

Finally, get started with writing code - controllers, views, and models