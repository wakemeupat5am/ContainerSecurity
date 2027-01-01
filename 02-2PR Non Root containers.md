## What do we have
```bash
# Цель работа Nginx контейнера не от root

docker run -d --name nginx-cap-v5 --user 101:101 --cap-drop=ALL nginx:alpine
516ef5f39e654bb0c00b211c52fbb34edb2d0070dc9110a8062038da57a86278

# Проверяем логи ошибок
docker logs nginx-cap-v5
```
![[Linux/Container Security/Assets/17.png]]
```bash
# По ошибке nginx попытался создать директорию внутри /var/cache/nginx который на прошлых работах я переносил в --tmpfs, но не смог так как его владелец root

docker run --rm --user 101:101 --cap-drop=ALL \
  --entrypoint sh nginx:alpine -c '
    id
    ls -ldn /var /var/cache /var/cache/nginx /run
  '
```
![[Linux/Container Security/Assets/18.png]]
## Fixing and trying again
```bash
## Добавлены 2 tmpfs у которых владелец nginx(101) и только у него имеются все права

docker run -d \
  --name nginx-cap-v6 \
  --user 101:101 \
  --cap-drop=ALL \
  --tmpfs /run:rw,size=1m,uid=101,gid=101,mode=0700 \
  --tmpfs /var/cache/nginx:rw,size=16m,uid=101,gid=101,mode=0700 \
  nginx:alpine
```
![[Linux/Container Security/Assets/19.png]]
```bash
# Всё запустилось без ошибок
```
