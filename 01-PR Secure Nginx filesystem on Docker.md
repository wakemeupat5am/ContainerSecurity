## Setup
```bash
mkdir -p ~/docker-security-labs/nginx-lab/html
cd ~/docker-security-labs/nginx-lab

nano html/index.html
```
![Photo](Assets/04.png)

## Starting Docker container
```bash
docker run -d --name nginx-lab -p 127.0.0.1:7070:80 --mount type=bind,src="$PWD/html",dst=/usr/share/nginx,readonly nginx:alpine

docker ps

curl 127.0.0.1:7070
```
## Container audit
```bash
# Процессы
docker exec nginx-lab ps

# Изменения файловой системы
docker diff nginx-lab

# Логи
docker logs nginx-lab

# Nginx конфигурация
docker exec nginx-lab nginx -T 2>&1 | grep -E 'pid |user |temp_path|error_log|access_log'

# Проверка режима корневой системы
docker inspect -f '{{.HostConfig.ReadonlyRootfs}}' nginx-lab
```
![Photo](Assets/05.png)

## Filesystem analysis
```bash
docker diff
```
Data category:
```txt
# Runtime data, нет причин его хранить долгосрок
C /run
A /run/nginx.pid

# Temporary data, тоже временные данные
A /var/cache/nginx/fastcgi_temp
A /var/cache/nginx/proxy_temp
A /var/cache/nginx/scgi_temp
A /var/cache/nginx/uwsgi_temp
A /var/cache/nginx/client_temp

# Configuration files
C /etc/nginx/conf.d/default.conf
```
![Photo](Assets/06.png)

```bash
# Прочтение логов
docker exec nginx-lab ls -la /var/log/nginx/
docker logs nginx-lab
```
## Secure Nginx docker startup
```bash
# Файлы внутри /var/cache/nginx нам не нужны, судя по анализу через docker diff, поэтому мы их скидываем в tmpfs

#Nginx хочет записывать файлы, но мы запустили readonly, поэтому мы его временным файлам даем доступ к записи на tmpfs через монтирование, а основной html сайт мы оставляем только readonly

docker run -d \
  --name nginx-readonly-v3 \
  --read-only \
  -p 127.0.0.1:7070:80 \
  --mount type=bind,src="$PWD/html",dst=/usr/share/nginx/html,readonly \
  --mount type=tmpfs,dst=/var/cache/nginx,tmpfs-size=16777216 \
  --mount type=tmpfs,dst=/run,tmpfs-size=1048576 \
  nginx:alpine
```
## Итоговая архитектура

![Photo](Assets/07.png)

### Test 01 — Container Availability
```bash
docker ps --filter name=nginx-readonly-v3
# Контейнер должным быть запущен
```
### Test 02 — Application Availability
```bash
curl -i http://127.0.0.1:7070
# Сайт должен работать 200 OK
```
### Test 03 — Root Filesystem Protection
```bash
docker inspect -f '{{.HostConfig.ReadonlyRootfs}}' nginx-readonly-v3

docker exec nginx-readonly-v3 touch /root/test.txt
# Нам он должен дать отказ в записи
```
### Test 04 — Website Integrity Protection
```bash
docker exec nginx-readonly-v3 touch /usr/share/nginx/html/test.txt
# Нам он должен дать отказ в записи
```
### Test 06 — Runtime Storage Validation
```bash
# Должен быть 1
docker exec nginx-readonly-v3 cat /run/nginx.pid

# Кеш файлы должны быть на месте
docker exec nginx-readonly-v3 ls -la /var/cache/nginx
```

