FROM nginx:latest

# Копирование конфигурации NGINX
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Создание директории сайта
RUN mkdir -p /srv/html

# Копирование HTML-страницы
COPY index.html /srv/html/index.html

# Открытие 80 порта
EXPOSE 80
