```bash
# Прошлая директория
cd ~/docker-security-labs/nginx-lab
ls -la
# Проверяем что все на месте
```
![[Linux/Container Security/Assets/29.png]]
```bash
# Команда огромная, потому что она вообще всё охватывает по харденингу из прошлых лабов, в принципе тут ничего сложного, если читали то что было до

docker run -d \
  --name nginx-hardened-v7 \ # название
  --user 101:101 \           # начинаем с nginx юзера
  --read-only \              # read-only контейнер
  --cap-drop=ALL \           # дропаем все cap
  --mount type=bind,src="$PWD/html",dst=/usr/share/nginx/html,readonly \ # маунт html директории только для чтения
  --tmpfs /run:rw,noexec,nosuid,nodev,size=1m,uid=101,gid=101,mode=0700 \ # маунт /run директории только для юзера 101
  --tmpfs /var/cache/nginx:rw,noexec,nosuid,nodev,size=16m,uid=101,gid=101,mode=0700 \ # то же самое, временная директория 
  -p 127.0.0.1:7070:80 \
  nginx:alpine # ну и главный образ
```
![[Linux/Container Security/Assets/21.png]]
```bash
# Ну вот и все, вроде всё запустилось, осталось только последние проверки

echo "===== 1. CONTAINER STATUS ====="
docker ps --filter name=nginx-hardened-v7

echo "===== 2. PROCESS ENUMERATION ====="
docker exec nginx-hardened-v7 ps

echo "===== 3. IDENTITY ====="
docker exec nginx-hardened-v7 id

echo "===== 4. CAPABILITIES ====="
docker exec nginx-hardened-v7 grep '^Cap' /proc/1/status

echo "===== 5. ROOT FILESYSTEM ====="
docker inspect -f '{{.HostConfig.ReadonlyRootfs}}' nginx-hardened-v7

echo "===== 6. MOUNT FLAGS ====="
docker exec nginx-hardened-v7 mount | grep -E ' on /run | on /var/cache/nginx | on /usr/share/nginx/html '

echo "===== 7. HTTP AVAILABILITY ====="
curl -i http://127.0.0.1:7070

echo "===== 8. FILESYSTEM CHANGES ====="
docker diff nginx-hardened-v7
```
![[Linux/Container Security/Assets/22.png]]
```bash
# Контейнер доступен и работает
```