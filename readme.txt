1. apt install -y nginx php8.3-fpm php-xml 
2. apt install -y npm composer
3. Create staging and production folders
 in /var/www/html
4. Clone from https://github.com/taltongsreng/i4gic2024.git
  into both folders
5. cd to production folder the run
 composer install
 npm install
6. config nginx to point website
 i4gic2024.com to /var/www/html/production/public
sudo nano /etc/nginx/sites-available/default

server {
       listen 80;
       listen [::]:80;

       server_name i4gic2024.com;

       root /var/www/html/production/public;
       index index.php;

       location / {
               try_files $uri $uri/ =404;
       }
       # pass PHP scripts on Nginx to FastCGI (PHP-FPM) server
       location ~ \.php$ {
         include snippets/fastcgi-php.conf;

         # Nginx php-fpm sock config:
         fastcgi_pass unix:/run/php/php8.3-fpm.sock;
         # Nginx php-cgi config :
         # Nginx PHP fastcgi_pass 127.0.0.1:9000;
       }

       # deny access to Apache .htaccess on Nginx with PHP,
       # if Apache and Nginx document roots concur
       location ~ /\.ht {
         deny all;
       }
}
7.Update C:\Windows\System32\drivers\etc\hosts
172.24.188.255 i4gic2024.staging
172.24.188.255 i4gic2024.com
8. cp .env.example .env
 change dbname and credentials
9.  php artisan key:generate
10. apt install -y mariadb-server
11. sudo mysql_secure_installation
12. apt install -y php-mysql
