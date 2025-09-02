# Используем официальный образ nginx в качестве базового
# https://benzin.laba
#FROM nginx:alpine
FROM nginx:1.28.0-alpine-perl

# Устанавливаем необходимые инструменты
RUN apk add --no-cache \
    bind-tools \
    iputils \
    net-tools \
    busybox-extras \
    curl \
    wget

# Копируем наш HTML файл в контейнер
COPY index.html /usr/share/nginx/html/index.html

# Настраиваем nginx для прослушивания на порту 8081
RUN sed -i 's/listen       80;/listen       8081;/g' /etc/nginx/conf.d/default.conf

# Открываем порт 8081
EXPOSE 8081

# Запускаем nginx
CMD ["nginx", "-g", "daemon off;"]

