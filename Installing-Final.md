# CLONE GITLAB REPOSITORY

## 1. Clone the Gitlab repository
Clone the Gitlab repository inside the folder:
/var/www/html

## 2. Give permission for all users access the repository
sudo chmod -R 777 /var/www/html/myproject

## 3. Install composer globally

## 4. Inside the project execute the command:
composer install

## 5. To run the myproject use the command:
php artisan serve
You should be able to see the laravel page by typing localhost:8000 on your browser