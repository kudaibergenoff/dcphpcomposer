FROM php:8.3-cli-alpine

# Установка системных зависимостей
RUN apk add --no-cache \
    curl \
    git \
    unzip \
    libzip-dev \
    libpng-dev \
    libjpeg-turbo-dev \
    libwebp-dev \
    libxml2-dev \
    oniguruma-dev \
    freetype-dev \
    mysql-client \
    mariadb-dev \
    autoconf \
    g++ \
    make \
    linux-headers

# Установка PHP расширений по одному
RUN docker-php-ext-install zip && \
    docker-php-ext-install pdo_mysql && \
    docker-php-ext-install pcntl && \
    docker-php-ext-install bcmath && \
    docker-php-ext-install exif

# Конфигурация и установка GD расширения с полной поддержкой
RUN docker-php-ext-configure gd \
    --with-freetype \
    --with-jpeg \
    --with-webp \
    && docker-php-ext-install gd

# Очистка ненужных пакетов для разработки
RUN apk del --no-cache \
    autoconf \
    g++ \
    make \
    linux-headers

# Установка Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Настройка рабочей директории
WORKDIR /app

# Установка прав на Composer
RUN chmod +x /usr/bin/composer

# Метаданные
LABEL maintainer="Your Name"
LABEL description="PHP 8.3 with Composer"
LABEL version="1.0"

# Проверка версий
RUN php -v && composer --version

# Команда по умолчанию
CMD ["php", "-a"]