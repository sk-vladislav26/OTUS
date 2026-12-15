# Используем легковесный официальный образ nginx на базе Alpine
FROM nginx:mainline-alpine3.24-perl

# Копируем нашу кастомную страницу, заменяя стандартную
COPY index.html /usr/share/nginx/html/index.html

# Открываем порт 80 для доступа к веб-серверу
EXPOSE 80
