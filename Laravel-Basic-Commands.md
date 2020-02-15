## Creating tables 
* php artisan make:migration create_articles_table --create=articles

 //open the file and insert the required fields//

* php artisan make:model Article
* php artisan migrate

//open the file and insert the required fields//

## Create Controller and Resources
* php artisan make:controller ArticleController --resource
* php artisan make:resource Article


## Generate Fake data (Optional)
* php artisan make:seeder ArticlesTableSeeder
* php artisan make:factory ArticleFactory
* php artisan db:seed
* To migrate just one class use this command:
* php artisan migrate:refresh --path=database/migrations/2020_01_16_153456_create_organizations_table.php
* php artisan db:seed --class=RequestTypesTableSeeder

* **To drop all tables and migrate **
* php artisan migrate:fresh
* After recreate the tables on the database is necessary to run the passport install command and save the client_id and secret on .env file
* php artisan passport:install
