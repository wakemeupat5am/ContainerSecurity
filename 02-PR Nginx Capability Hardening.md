## Zero cap Nginx container
```bash
docker run -d \
  --name nginx-drop-all \
  --cap-drop=ALL \
  nginx:alpine
```
##### Диагностика
```bash
# По логам видно что nginx попытался применить CHOWN, но у него нету CAP_CHOWN
docker logs nginx-drop-all

docker inspect -f '{{.State.ExitCode}}' nginx-drop-all
```
![[Linux/Container Security/Assets/09.png]]
```bash
# Конкретно попытка системного вызова chown, передача прав на 101 юзера
chown("/var/cache/nginx/client_temp", 101, /* group */);

# Master Process: UID 0
# Worker Process: UID 101
```
## Nginx with restricted CAPs
```bash
# Раз Nginx очень нужен CHOWN то вернем его ему
docker run -d \
  --name nginx-cap-v2 \
  --cap-drop=ALL \
  --cap-add=CHOWN \
  nginx:alpine
  
docker logs nginx-cap-v2
```
![[Linux/Container Security/Assets/10.png]]
```bash
# Вышла ошибка что worker не может set group id на юзера 101, поэтому запускаем через:
docker run -d \
  --name nginx-cap-v3 \
  --cap-drop=ALL \
  --cap-add=CHOWN \
  --cap-add=SETGID \
  nginx:alpine
```
![[Linux/Container Security/Assets/11.png]]
```bash
# Теперь он хочет setuid
docker run -d \
  --name nginx-cap-v4 \
  --cap-drop=ALL \
  --cap-add=CHOWN \
  --cap-add=SETGID \
  --cap-add=SETUID \
  nginx:alpine
```
![[Linux/Container Security/Assets/12.png]]
##### Total CAPs restriced:

| Capability           | Baseline | Hardened V4 |
| -------------------- | -------- | ----------- |
| CAP_CHOWN            | ✅        | ✅           |
| CAP_DAC_OVERRIDE     | ✅        | ❌           |
| CAP_FOWNER           | ✅        | ❌           |
| CAP_FSETID           | ✅        | ❌           |
| CAP_KILL             | ✅        | ❌           |
| CAP_SETGID           | ✅        | ✅           |
| CAP_SETUID           | ✅        | ✅           |
| CAP_SETPCAP          | ✅        | ❌           |
| CAP_NET_BIND_SERVICE | ✅        | ❌           |
| CAP_NET_RAW          | ✅        | ❌           |
| CAP_SYS_CHROOT       | ✅        | ❌           |
| CAP_MKNOD            | ✅        | ❌           |
| CAP_AUDIT_WRITE      | ✅        | ❌           |
| CAP_SETFCAP          | ✅        | ❌           |
| **Total**            | **14**   | **3**       |
![[Linux/Container Security/Assets/13.png]]
### Test 01 — проверяем процессы
```bash
docker top nginx-cap-v4 -eo pid,user,comm
```
### Test 02 — проверяем действующие привилегии Master Process
```bash
docker exec nginx-cap-v4 grep '^Cap' /proc/1/status
```
### Test 03 — проверяем действующие привилегии Worker Process
```bash
docker exec nginx-cap-v4 grep '^Cap' /proc/30/status

# Спойлер ответ будет таким
capsh --decode=00000000000000c1
# cap_chown,cap_setgid,cap_setuid <- только то, что нужно
```
### Test 04 — проверяем HTTP
```bash
docker exec nginx-cap-v4 wget -S -O - http://127.0.0.1/
```
### Test 05 — проверяем настройку привилегированных портов
```bash
docker exec nginx-cap-v4 cat /proc/sys/net/ipv4/ip_unprivileged_port_start
# 0 <- никаких привелигированных портов нет
# Потому что разные Network Namespace могут иметь разные настройки. А именно у этого контейнера первые 1000 портов непривелигированные. У обычного Linux обычно 1024

# Nginx работает полностью судя по изображению внизу и может свободно слушать 80 
```
![[Linux/Container Security/Assets/14.png]]
## Nginx graceful shutdown
```bash
# Проверка на то что Nginx полностью правильно отключится, обработав последние задачи
docker inspect -f '{{.Config.StopSignal}}' nginx-cap-v4
# SIGQUIT <- сигнал который означает что так и будет (graceful shutdown)
time docker stop -t 15 nginx-cap-v4
docker logs --tail 25 nginx-cap-v4
```
![[Linux/Container Security/Assets/15.png]]
## Nginx Configuration Reload
```bash
docker start nginx-cap-v4

docker exec nginx-cap-v4 nginx -t
docker exec nginx-cap-v4 nginx -s reload
docker logs --tail 35 nginx-cap-v4

# Nginx смог перезагрузить конфигурации
```
![[Linux/Container Security/Assets/16.png]]
