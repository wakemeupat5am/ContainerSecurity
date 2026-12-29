## Capability Dropping
```bash
# Убираем возможность(capability) на chown у контейнера
docker run --rm -it \
  --name cap-restricted \
  --cap-drop=CHOWN \
  alpine:3.22 sh
  
chown 1000 /root/test01.txt
# chown: /root/test01.txt: Operation not permitted
```
![[Linux/Container Security/Assets/08.png]]
## Linux Capabilities
```bash
# Standart container
CapInh: 0000000000000000 # Inheritable	Наследуемые
CapPrm: 00000000a80425fb # Permitted	Разрешённые
CapEff: 00000000a80425fb # Effective	Действующие
CapBnd: 00000000a80425fb # Bounding	    Ограничивающие
CapAmb: 0000000000000000 # Ambient	    Окружающие

# --cap-drop=CHOWN
CapInh: 0000000000000000
CapPrm: 00000000a80425fa
CapEff: 00000000a80425fa
CapBnd: 00000000a80425fa
CapAmb: 0000000000000000

# Before: 00000000a80425fb
# After:  00000000a80425fa
```
