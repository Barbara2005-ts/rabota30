# Используем официальный образ Nginx
FROM nginx:alpine

# Копируем HTML-файл в контейнер
COPY index.html /usr/share/nginx/html/

# Копируем CSS-файл (дополнительная задача)
COPY style.css /usr/share/nginx/html/

# Копируем изображение (дополнительная задача)
COPY docker-logo.png /usr/share/nginx/html/

# Открываем порт 80
EXPOSE 80

# Nginx автоматически запускается при старте контейнера
CMD ["nginx", "-g", "daemon off;"]