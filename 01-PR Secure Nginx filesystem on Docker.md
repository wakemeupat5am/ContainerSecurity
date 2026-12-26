## Setup
```bash
mkdir -p ~/docker-security-labs/nginx-lab/html
cd ~/docker-security-labs/nginx-lab

nano html/index.html
```
![[Linux/Container Security/Assets/04.png]]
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
![[Linux/Container Security/Assets/05.png]]
## Filesystem analysis
```bash
# Runtime data 
C /run
A /run/nginx.pid

# Temporary data
A /var/cache/nginx/fastcgi_temp
A /var/cache/nginx/proxy_temp
A /var/cache/nginx/scgi_temp
A /var/cache/nginx/uwsgi_temp
A /var/cache/nginx/client_temp
```
