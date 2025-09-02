# Используем официальный образ Nginx в качестве базового
# https://disel.laba
FROM nginx:alpine

# Устанавливаем необходимые инструменты
RUN apk add --no-cache curl wget bind-tools net-tools iputils busybox-extras

# Копируем созданный HTML-файл в контейнер
COPY index.html /usr/share/nginx/html/index.html

# Обновляем конфигурацию Nginx для прослушивания порта 8082
RUN sed -i 's/listen       80;/listen       8082;/g' /etc/nginx/conf.d/default.conf

# Открываем порт 8082
EXPOSE 8082

# Запускаем Nginx
CMD ["nginx", "-g", "daemon off;"]

