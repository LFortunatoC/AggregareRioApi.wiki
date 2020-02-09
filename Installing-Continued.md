# INSTALL PHP7.3 AND SQLSRV DRIVERS

## 1. Install PHP7.3
sudo su
add-apt-repository ppa:ondrej/php -y
apt-get update
apt-get install php7.3 php7.3-dev php7.3-xml -y --allow-unauthenticated

## 2. Install prerequisites
sudo su
curl https://packages.microsoft.com/keys/microsoft.asc | apt-key add -
#Ubuntu 18.04
curl https://packages.microsoft.com/config/ubuntu/18.04/prod.list > /etc/apt/sources.list.d/mssql-release.list
exit
sudo apt-get update
sudo ACCEPT_EULA=Y apt-get install msodbcsql17

## 3. Install the PHP drivers for Microsoft SQL Server
sudo pecl install sqlsrv
sudo pecl install pdo_sqlsrv
sudo su
printf "; priority=20\nextension=sqlsrv.so\n" > /etc/php/7.3/mods-available/sqlsrv.ini
printf "; priority=30\nextension=pdo_sqlsrv.so\n" > /etc/php/7.3/mods-available/pdo_sqlsrv.ini
exit
sudo phpenmod -v 7.3 sqlsrv pdo_sqlsrv

## 4. Install Nginx
sudo apt update
sudo apt install nginx

## 5. Configuring Nginx to Use the PHP Processor
Copy the default and edit the myproject.com file:
sudo cp default myproject.com
sudo vim /etc/nginx/sites-available/myproject.com
and paste the content:
> server {
>         listen 80;
>         root /var/www/html/myproject/public;
>         index index.php index.html index.htm index.nginx-debian.html info.php;
>         server_name myproject.com;

>         location / {
>                 try_files $uri $uri/ =404;
>         }

>         location ~ \.php$ {
>                 include snippets/fastcgi-php.conf;
>                 fastcgi_pass unix:/var/run/php/php7.3-fpm.sock;
>         }

>         location ~ /\.ht {
>                 deny all;
>         }
> }

## 5. Define myproject.com as default
sudo ln -s /etc/nginx/sites-available/myproject.com /etc/nginx/sites-enabled/
sudo unlink /etc/nginx/sites-enabled/default
Note: If you ever need to restore the default configuration, you can do so by recreating the symbolic link, like this:
sudo ln -s /etc/nginx/sites-available/default /etc/nginx/sites-enabled/

Test nginx configuration

sudo nginx -t

Restart the server

sudo systemctl reload nginx