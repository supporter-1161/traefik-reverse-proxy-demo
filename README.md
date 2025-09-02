# 🚀 Traefik Reverse Proxy Demo

Этот проект демонстрирует настройку **Traefik v3.5** в качестве reverse proxy для маршрутизации трафика между несколькими Docker-контейнерами с использованием собственных SSL-сертификатов.

## 📋 Описание

В проекте настроен Traefik для:
- Маршрутизации запросов к разным сервисам на основе доменных имен
- Использования собственных SSL-сертификатов для HTTPS
- Доступа к сервисам через доменные имена `disel.laba` и `benzin.laba`

## 🏗️ Архитектура

```
┌─────────────────┐    ┌──────────────────┐
│   disel.laba    │───▶│ diesel_engine    │ (порт 8082)
└─────────────────┘    └──────────────────┘
                                             
┌─────────────────┐    ┌──────────────────┐
│  benzin.laba    │───▶│ benzene_engine   │ (порт 8081)
└─────────────────┘    └──────────────────┘
         ▲                     
         │                     
┌─────────────────┐            
│    Traefik      │            
│  Reverse Proxy  │            
└─────────────────┘            
```

## 📁 Структура проекта

```
.
├── benzene_engine_docker/     # Исходники для benzene сервиса
│   ├── Dockerfile
│   └── index.html
├── diesel_engine_docker/      # Исходники для diesel сервиса
│   ├── Dockerfile
│   └── index.html
├── ssl/                       # SSL сертификаты
│   ├── disel.laba_key.crt     # Сертификат для disel.laba
│   ├── disel.laba.pem         # Приватный ключ для disel.laba
│   ├── benzin.laba_key.crt    # Сертификат для benzin.laba
│   └── benzin.laba.pem        # Приватный ключ для benzin.laba
├── traefik/                   # Конфигурация Traefik
│   ├── traefik.yml            # Статическая конфигурация
│   └── dynamic.yml            # Динамическая конфигурация
└── docker-compose.yml         # Основной docker-compose файл
```

## ⚙️ Конфигурация Traefik

### traefik/traefik.yml
Базовая конфигурация Traefik:
- Настройка entryPoints (порт 80 и 443)
- Подключение file provider
- Включение dashboard на порту 8080

### traefik/dynamic.yml
Динамическая конфигурация:
- Настройка SSL сертификатов
- Определение маршрутов (routers)
- Настройка сервисов (services)

## 🚀 Запуск проекта

1. **Настройка DNS**
   ```bash
   # Добавьте в /etc/hosts
   127.0.0.1 disel.laba
   127.0.0.1 benzin.laba
   ```

2. **Запуск сервисов**
   ```bash
   # Запустите ваши сервисы на портах 8081 и 8082
   # Затем запустите Traefik
   docker-compose up -d
   ```

3. **Доступ к сервисам**
   - https://disel.laba
   - https://benzin.laba
   - http://localhost:8080 (Traefik Dashboard)

## 🔧 Особенности настройки

### Маршрутизация
- Запросы к `disel.laba` → перенаправляются на `http://host-ip:8082`
- Запросы к `benzin.laba` → перенаправляются на `http://host-ip:8081`

### SSL-сертификаты
- Используются собственные сертификаты из директории `ssl/`
- Каждый домен имеет свой сертификат и приватный ключ

### Docker Networking
- Все контейнеры работают в одной сети
- Traefik получает доступ к сервисам через host.docker.internal или IP хоста

## 📊 Мониторинг

Traefik Dashboard доступен по адресу: http://localhost:8080

## 🛠️ Возможные проблемы и решения

### "Bad Certificate" ошибки
- Проверьте, что сертификаты и ключи соответствуют друг другу
- Убедитесь, что пути в `dynamic.yml` указаны правильно

### "502 Bad Gateway"
- Проверьте, что сервисы запущены и доступны по указанным портам
- Убедитесь, что `host.docker.internal` разрешается в правильный IP

### "404 Not Found"
- Проверьте конфигурацию внутренних сервисов
- Убедитесь, что сервисы корректно обрабатывают запросы с указанным Host заголовком

## 📚 Полезные команды

```bash
# Проверка сертификатов
openssl x509 -in ssl/disel.laba_key.crt -text -noout
openssl rsa -in ssl/disel.laba.pem -check -noout

# Проверка сервисов
curl -v http://localhost:8082
curl -H "Host: disel.laba" http://localhost:8082

# Логи Traefik
docker logs traefik

# Перезапуск
docker-compose down && docker-compose up -d
```

## 🎯 Образовательная ценность

Этот проект демонстрирует:
- Настройку reverse proxy с Traefik
- Работу с SSL-сертификатами
- Маршрутизацию трафика на основе доменных имен
- Docker networking и взаимодействие контейнеров
- Конфигурацию Traefik через файлы (static и dynamic)

## 📝 Лицензия

MIT License - свободно используйте для образовательных целей.
