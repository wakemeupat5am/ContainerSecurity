```bash
# Run Alpine Linux on Docker
docker version
docker run --name security-lab -it alpine:3.22 sh
```
## One same kernel, different namespaces
```bash
echo "===== HOST ====="
ls -l /proc/self/ns/

echo "===== CONTAINER ====="
docker exec security-lab ls -l /proc/self/ns/
```
![[Linux/Container Security/Assets/01.png]]

| Namespace | Host       | Container  | Отдельный Namespace? |
| --------- | ---------- | ---------- | -------------------- |
| Cgroup    | 4026531835 | 4026532929 | ✅                    |
| IPC       | 4026531839 | 4026532927 | ✅                    |
| Mount     | 4026531832 | 4026532925 | ✅                    |
| Network   | 4026531833 | 4026532930 | ✅                    |
| PID       | 4026531836 | 4026532928 | ✅                    |
| Time      | 4026531834 | 4026533037 | ✅                    |
| User      | 4026531837 | 4026531837 | ❌                    |
| UTS       | 4026531838 | 4026532926 | ✅                    |
## Read only Docker container
```bash
# Создаем временную директорию и сохраняем путь в переменную LAB_DIR
LAB_DIR=$(mktemp -d)
printf 'version 1\n' > "$LAB_DIR/note.txt"

# Проверяем содержимое
echo "$LAB_DIR"
ls -la "$LAB_DIR"
cat "$LAB_DIR/note.txt"

# Стартуем новый контейнер
docker run -d --name mount-lab --mount type=bind,src="$LAB_DIR",dst=/data,readonly alpine:3.22 sleep 3600

# Выйдет ошибка
docker exec mount-labs sh -c 'echo "version 3" >> /data/note.txt'
```
## Read-Write Docker container
```bash
docker run --name mount-labs-rw -d \
  --mount type=bind,src="$LAB_DIR",dst=/data \
  alpine:3.22 sleep 3600
```
![[Linux/Container Security/Assets/02.png]]
## Why this matters?
Представьте что к контейнеру у подключена директория с конфигурационными файлами production-приложения. Однако DevOps-инженер по невнимательности не указал `readonly`.
```yml
services:
  web:
    image: nginx:alpine
    volumes:
      - ./config:/etc/nginx/conf.d
```
Безопасная версия:
```yml
services:
  web:
    image: nginx:alpine
    volumes:
      - ./config:/etc/nginx/conf.d:ro
```

## Docker Volumes
```bash
docker volume ls
docker volume create security-lab-data
docker volume inspect security-lab-data
```
![[Linux/Container Security/Assets/03.png]]
```bash
# Записали в volume заметку
docker run --rm \
  --mount type=volume,src=security-lab-data,dst=/data \
  alpine:3.22 sh -c 'echo "Important database" > /data/note.txt && cat /data/note.txt'

# Через другой контейнер прочитали в режиме readonly 
docker run --rm \
  --mount type=volume,src=security-lab-data,dst=/archive,readonly \
  alpine:3.22 cat /archive/note.txt
Important database

```
## Аудит Docker Volumes
```bash
# Посмотреть все тома
docker volume ls

# Посмотреть тома, на которые не ссылается ни один контейнер
docker volume ls --filter dangling=true

# Проверить какие контейнеры используют конкретный volume
docker ps -a --filter volume=security-lab-data

# Проверить использование дискового пространства
docker system df -v
```

