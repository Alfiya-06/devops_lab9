# Лабораторная работа П09

**Выполнила: Аптракова Альфия, студентка группы ИТ-1-2024**

## Что сделано

1. Запущен локальный кластер Kubernetes в Minikube и проверена готовность узла (`Ready`, `v1.37.0`).
2. Подготовлены образы в Minikube: собран образ `flask:v1` из `~/flask_redis/` и загружен образ `redis:alpine`.
3. Созданы манифесты Kubernetes в `~/flask_redis_k8s/` (`flask.yml`, `flask-service.yml`, `redis.yml`, `redis-service.yml`).
4. Развёрнуты `Deployment` для Flask (5 реплик, лимит памяти `256Mi`) и Redis (1 реплика), а также сервисы `service-devops` (`LoadBalancer`, порт `8000` → `5000`) и `redis` (`ClusterIP`, порт `6379`).
5. Проверена работа счётчика посещений в Redis и балансировка запросов между подами (`http://192.168.49.2:8000`).
6. Выполнено плавное обновление (`RollingUpdate`) до образа `flask:v2` с устранением стартовой ошибки `SyntaxError` в `app.py` и проверкой нового ответа приложения.
7. Проверена структура рабочих каталогов `~/flask_redis` и `~/flask_redis_k8s`, а после завершения работы выполнена выгрузка WSL для освобождения памяти.

## Структура проекта

- `~/flask_redis/app.py` — веб-приложение Flask со счётчиком `hits` в Redis и выводом имени пода.
- `~/flask_redis/dockerfile` — инструкция сборки образа приложения Flask.
- `~/flask_redis/requirements.txt` — зависимости Python для приложения.
- `~/flask_redis_k8s/flask.yml` — манифест `Deployment` для 5 реплик `flask-app`.
- `~/flask_redis_k8s/flask-service.yml` — манифест `Service` (`LoadBalancer`) для внешнего доступа к приложению.
- `~/flask_redis_k8s/redis.yml` — манифест `Deployment` для базы данных Redis.
- `~/flask_redis_k8s/redis-service.yml` — манифест `Service` (`ClusterIP`) для внутреннего доступа по DNS-имени `redis`.
- `screenshots/` — скриншоты этапов выполнения и вывода результатов.

## Скриншоты выполнения

- **Статус Minikube и узла кластера:**
 ![project files](screenshots/01-minikube-status.png)


- **Образы в Minikube (`flask:v1`, `redis:alpine`):**
 ![project files](screenshots/02-minikube-images.png)

  
- **Поды и сервисы в кластере:**
 ![project files](screenshots/03-pods-services.png)

- **Ответы приложения, счётчик Redis и балансировка:**
 ![project files](screenshots/04-app-response.png)

- **Обновление до `flask:v2` (`RollingUpdate`):**
 ![project files](screenshots/05-rolling-update.png)

- **Структура каталогов проекта:**
 ![project files](screenshots/06-dir-git.png)

---

## Вывод

В ходе лабораторной работы были освоены базовые принципы работы с Kubernetes в среде Minikube: подготовка образов, описание рабочих нагрузок и сетевых сервисов (`LoadBalancer` и `ClusterIP`) в YAML-манифестах, проверка балансировки и состояния в Redis, а также проведение и отладка плавного обновления приложения.
