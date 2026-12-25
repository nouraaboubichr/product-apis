FROM php:8.2-fpm-alpine AS php
RUN docker-php-ext-install pdo_mysql
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer
WORKDIR /var/www
RUN composer create-project laravel/laravel . "10.*" --no-interaction \
 && composer require "darkaonline/l5-swagger:^8.6" doctrine/annotations --no-interaction
COPY overlay/ .
RUN chown -R www-data:www-data storage bootstrap/cache

FROM nginx:alpine AS web
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=php /var/www/public /var/www/public
