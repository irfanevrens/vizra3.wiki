# Geliştirme Ortamı

Geliştirme ortamı olarak docker tercih edilebilir. Proje için vizra isimli genel bir klasör oluşturulduktan sonra
bu repo site isimli bir klasöre `git clone` yöntemi ile çekilir.

Son durumda proje dizin yapısı şu şekilde olacaktır;

* vizra
  * site

vizra klasörüne `.env` dosyası eklenir;

```dotenv
DB_HOST=db
DB_PORT=3306
DB_DATABASE=db
DB_USERNAME=user
DB_PASSWORD=secret

MAIL_HOST=mailhog
MAIL_PORT=1025
```

vizra klasörüne `docker-compose.yaml` dosyası eklenir;

```yaml
version: '3.8'
services:
    
    # Application
    app:
        build:
            context: ./site
            dockerfile: ../app.dockerfile
        working_dir: /var/www
        volumes:
            - ./site:/var/www
        depends_on:
            - "db"
    # Web Server
    web:
        build:
            context: ./site
            dockerfile: ../web.dockerfile
        working_dir: /var/www
        volumes:
            - ./site:/var/www
            - ./vhost.conf:/etc/nginx/conf.d/default.conf
        depends_on:
            - "app"
        ports:
            - 8001:80
    # Database
    db:
        image: mysql:5.7.43
        volumes:
            - dbdata:/var/lib/mysql
        environment:
            MYSQL_DATABASE: ${DB_DATABASE}
            MYSQL_ROOT_PASSWORD: ${DB_PASSWORD}
            MYSQL_PASSWORD: ${DB_PASSWORD}
            MYSQL_USER: ${DB_USERNAME}
        ports:
            - 33061:3306

    # Database management
    adminer:
        image: adminer
        depends_on:
            - db
        ports:
            - 8002:8080

    # Mailing Server
    mailhog:
        image: mailhog/mailhog
        logging:
            driver: 'none'
        ports:
            - 1025:1025 
            - 8025:8025 

volumes:
    dbdata:
```

vizra klasörüne `app.dockerfile` dosyası eklenir;

```shell
FROM php:5.6-fpm-alpine

RUN docker-php-ext-install mysql

RUN docker-php-ext-install pdo_mysql

RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer
```

vizra klasörüne `web.dockerfile` dosyası eklenir;

```shell
FROM nginx:1.21

RUN ln -sf /dev/stdout /var/log/nginx/access.log \
    && ln -sf /dev/stderr /var/log/nginx/error.log
```

vizra klasörüne `vhost.conf` dosyası eklenir;

```nginx
server {
    listen 80;
    index index.php index.html;
    root /var/www;

    location / {
        try_files $uri /index.php?$args;
    }

    location ~ \.php$ {
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass app:9000;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;
    }
}
```

müşteri arayüzü ana sayfa ekran görüntüsü

<https://i.ibb.co/7Q3s5ch/2023-10-02-16-02.png>

müşteri arayüzü sepete ekleme ekran görüntüsü

<https://i.ibb.co/KL38kbz/2023-10-02-16-03.png>
