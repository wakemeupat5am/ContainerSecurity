```bash
# Стартуем докер и выбрасываем вывод в пустоту и если команда выполнится то смотрим /proc/1/uid_map
docker start nginx-hardened-v7 >/dev/null && 
docker exec nginx-hardened-v7 cat /proc/1/uid_map
```
![[Linux/Container Security/Assets/23.png]]
```bash

```