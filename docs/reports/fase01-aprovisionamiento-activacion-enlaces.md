# Fase 01: Aprovisionamiento Inicial y Activación de Enlaces (Capa 1)

Se realiza la configuración base de los dispositivos para preparar la topología física antes de aplicar la configuración lógica.

## Objetivos
* Asignación de nombres estandarizados según su rol en la arquitectura jerárquica:
  * **Borde:** `HQ-CMX-RTR01`, `HQ-CMX-RTR02`
  * **Núcleo (Core):** `HQ-CMX-SWC01`, `HQ-CMX-SWC02`
  * **Acceso:** `HQ-CMX-SWA01`, `HQ-CMX-SWA02`, `HQ-CMX-SWA03`
* Etiquetado de cada puerto con el dispositivo destino o VLAN a la que da acceso.
* Encendido de todas las interfaces troncales, de interconexión y de acceso.
---

## Configuración

### Routers de borde
Se configuran como routers de borde para salida a WAN, habilitando tres interfaces:
- Enlace WAN hacia el primer y segundo proveedor `RTR-ISP01` y `RTR-ISP02` en `gigabitEthernet0/0`, respectivamente.
- Enlace descendente hacia switch core `HQ-CMX-SWC01` en `gigabitEthernet1/0`
- Enlace descendente hacia switch core `HQ-CMX-SWC02` en `gigabitEthernet2/0`

#### HQ-CMX-RTR01

```bash
enable
configure terminal
hostname HQ-CMX-RTR01

interface GigabitEthernet0/0
 description Link to RTR-ISP01 Gi0/0
 no shutdown

interface GigabitEthernet1/0
 description Link to HQ-CMX-SWC01
 no shutdown

interface GigabitEthernet2/0
 description Link to HQ-CMX-SWC02
 no shutdown

end
write memory
```

#### HQ-CMX-RTR02

```bash
enable
configure terminal
hostname HQ-CMX-RTR02

interface GigabitEthernet0/0
 description Link to RTR-ISP02
 no shutdown

interface GigabitEthernet1/0
 description Link to HQ-CMX-SWC01
 no shutdown

interface GigabitEthernet2/0
 description Link to HQ-CMX-SWC02
 no shutdown

end
write memory
```

### Switches de núcleo

Se configuran como switches de núcleo, habilitando ocho interfaces en cada switch:
- Enlace ascendente hacia router de borde `HQ-CMX-RTR01` en `gigabitEthernet0/1`
- Enlace ascendente hacia router de borde `HQ-CMX-RTR02` en `gigabitEthernet0/2`
- Dos enlaces descendentes hacia switch de acceso `HQ-CMX-SWA01` en `gigabitEthernet1/1` y `gigabitEthernet1/2` para Etherchannel.
- Dos enlaces descendentes hacia switch de acceso `HQ-CMX-SWA02` en `gigabitEthernet2/1` y `gigabitEthernet2/2` para Etherchannel.
- Dos enlaces descendentes hacia switch de acceso `HQ-CMX-SWA03` en `gigabitEthernet3/1` y `gigabitEthernet3/2` para Etherchannel.

#### HQ-CMX-SWC01

```bash
enable
configure terminal
hostname HQ-CMX-SWC01

interface GigabitEthernet0/1
    description Link to HQ-CMX-RTR01
    no shutdown

interface GigabitEthernet0/2
    description Link to HQ-CMX-RTR02
    no shutdown

interface GigabitEthernet1/1
    description Link to HQ-CMX-SWA01
    no shutdown

interface GigabitEthernet1/2
    description Link to HQ-CMX-SWA01
    no shutdown

interface GigabitEthernet2/1
    description Link to HQ-CMX-SWA02
    no shutdown

interface GigabitEthernet2/2
    description Link to HQ-CMX-SWA02
    no shutdown

interface GigabitEthernet3/1
    description Link to HQ-CMX-SWA03
    no shutdown

interface GigabitEthernet3/2
    description Link to HQ-CMX-SWA03
    no shutdown
end
write memory
```

#### HQ-CMX-SWC02

```bash
enable
configure terminal
hostname HQ-CMX-SWC02

interface GigabitEthernet0/1
    description Link to HQ-CMX-RTR01
    no shutdown

interface GigabitEthernet0/2
    description Link to HQ-CMX-RTR02
    no shutdown

interface GigabitEthernet1/1
    description Link to HQ-CMX-SWA01
    no shutdown

interface GigabitEthernet1/2
    description Link to HQ-CMX-SWA01
    no shutdown

interface GigabitEthernet2/1
    description Link to HQ-CMX-SWA02
    no shutdown

interface GigabitEthernet2/2
    description Link to HQ-CMX-SWA02
    no shutdown

interface GigabitEthernet3/1
    description Link to HQ-CMX-SWA03
    no shutdown

interface GigabitEthernet3/2
    description Link to HQ-CMX-SWA03
    no shutdown
end
write memory
```

### Switches de Acceso

Se configuran como switches de acceso para los equipos finales, habilitando ocho interfaces en cada switch:
- Dos enlaces ascendentes hacia el switch de núcleo primario `HQ-CMX-SWC01` en `gigabitEthernet1/1` y `gigabitEthernet1/2` para EtherChannel.
- Dos enlaces ascendentes hacia el switch de núcleo secundario `HQ-CMX-SWC02` en `gigabitEthernet2/1` y `gigabitEthernet2/2` para EtherChannel.
- Puerto de acceso para equipo final proyectado en VLAN 10 en `gigabitEthernet0/0`.
- Puerto de acceso para equipo final proyectado en VLAN 20 en `gigabitEthernet0/1`.
- Puerto de acceso para equipo final proyectado en VLAN 30 en `gigabitEthernet0/2`.
- Puerto de acceso para equipo final proyectado en VLAN 40 en `gigabitEthernet0/3`.

#### HQ-CMX-SWA01

```bash
enable
configure terminal
hostname HQ-CMX-SWA01

interface GigabitEthernet1/1
    description Link to HQ-CMX-SWC01
    no shutdown

interface GigabitEthernet1/2
    description Link to HQ-CMX-SWC01
    no shutdown

interface GigabitEthernet2/1
    description Link to HQ-CMX-SWC02
    no shutdown

interface GigabitEthernet2/2
    description Link to HQ-CMX-SWC02
    no shutdown

interface GigabitEthernet0/0
    description Link to PC in VLAN 10
    no shutdown

interface GigabitEthernet0/1
    description Link to PC in VLAN 20
    no shutdown

interface GigabitEthernet0/2
    description Link to PC in VLAN 30
    no shutdown

interface GigabitEthernet0/3
    description Link to PC in VLAN 40
    no shutdown
end
write memory
```

#### HQ-CMX-SWA02

```bash
enable
configure terminal
hostname HQ-CMX-SWA02

interface GigabitEthernet1/1
    description Link to HQ-CMX-SWC01
    no shutdown

interface GigabitEthernet1/2
    description Link to HQ-CMX-SWC01
    no shutdown

interface GigabitEthernet2/1
    description Link to HQ-CMX-SWC02
    no shutdown

interface GigabitEthernet2/2
    description Link to HQ-CMX-SWC02
    no shutdown

interface GigabitEthernet0/0
    description Link to PC in VLAN 10
    no shutdown

interface GigabitEthernet0/1
    description Link to PC in VLAN 20
    no shutdown

interface GigabitEthernet0/2
    description Link to PC in VLAN 30
    no shutdown

interface GigabitEthernet0/3
    description Link to PC in VLAN 40
    no shutdown
end
write memory
```

#### HQ-CMX-SWA03

```bash
enable
configure terminal
hostname HQ-CMX-SWA03

interface GigabitEthernet1/1
    description Link to HQ-CMX-SWC01
    no shutdown

interface GigabitEthernet1/2
    description Link to HQ-CMX-SWC01
    no shutdown

interface GigabitEthernet2/1
    description Link to HQ-CMX-SWC02
    no shutdown

interface GigabitEthernet2/2
    description Link to HQ-CMX-SWC02
    no shutdown

interface GigabitEthernet0/0
    description Link to PC in VLAN 10
    no shutdown

interface GigabitEthernet0/1
    description Link to PC in VLAN 20
    no shutdown

interface GigabitEthernet0/2
    description Link to PC in VLAN 30
    no shutdown

interface GigabitEthernet0/3
    description Link to PC in VLAN 40
    no shutdown
end
write memory
```
---
## Verificación

***show interfaces description***

> [!NOTE]
> Muestra todas las interfaces junto con su estado (`Status / Protocol`) y la etiqueta configurada en `Description`.
> Los puertos habilitados deben aparecer como `up / up` (los no utilizados seguirán en `admin down / down`) y deben coincidir con el equipo destino documentado.

#### HQ-CMX-RTR01

```text
HQ-CMX-RTR01#show interfaces description
Interface                      Status         Protocol Description
Et0/0                          admin down     down
Gi0/0                          up             up       Link to RTR-ISP01 Gi0/0
Gi1/0                          up             up       Link to HQ-CMX-SWC01
Gi2/0                          up             up       Link to HQ-CMX-SWC02
Gi3/0                          admin down     down
Gi4/0                          admin down     down
HQ-CMX-RTR01#
```

#### HQ-CMX-RTR02

```text
HQ-CMX-RTR02#show interfaces description
Interface                      Status         Protocol Description
Et0/0                          admin down     down
Gi0/0                          up             up       Link to RTR-ISP02
Gi1/0                          up             up       Link to HQ-CMX-SWC01
Gi2/0                          up             up       Link to HQ-CMX-SWC02
HQ-CMX-RTR02#
```

#### HQ-CMX-SWC01

```text
HQ-CMX-SWC01#show interfaces description
Interface                      Status         Protocol Description
Gi0/0                          down           down
Gi0/1                          up             up       Link to HQ-CMX-RTR01
Gi0/2                          up             up       Link to HQ-CMX-RTR02
Gi0/3                          down           down
Gi1/0                          down           down
Gi1/1                          up             up       Link to HQ-CMX-SWA01
Gi1/2                          up             up       Link to HQ-CMX-SWA01
Gi1/3                          down           down
Gi2/0                          down           down
Gi2/1                          up             up       Link to HQ-CMX-SWA02
Gi2/2                          up             up       Link to HQ-CMX-SWA02
Gi2/3                          down           down
Gi3/0                          down           down
Gi3/1                          up             up       Link to HQ-CMX-SWA03
Gi3/2                          up             up       Link to HQ-CMX-SWA03
Gi3/3                          down           down
HQ-CMX-SWC01#
```

#### HQ-CMX-SWC02

```text
HQ-CMX-SWC02#show interfaces description
Interface                      Status         Protocol Description
Gi0/0                          down           down
Gi0/1                          up             up       Link to HQ-CMX-RTR01
Gi0/2                          up             up       Link to HQ-CMX-RTR02
Gi0/3                          down           down
Gi1/0                          down           down
Gi1/1                          up             up       Link to HQ-CMX-SWA01
Gi1/2                          up             up       Link to HQ-CMX-SWA01
Gi1/3                          down           down
Gi2/0                          down           down
Gi2/1                          up             up       Link to HQ-CMX-SWA02
Gi2/2                          up             up       Link to HQ-CMX-SWA02
Gi2/3                          down           down
Gi3/0                          down           down
Gi3/1                          up             up       Link to HQ-CMX-SWA03
Gi3/2                          up             up       Link to HQ-CMX-SWA03
Gi3/3                          down           down
HQ-CMX-SWC02#
```

#### HQ-CMX-SWA01

```text
HQ-CMX-SWA01#show interfaces description
Interface                      Status         Protocol Description
Gi0/0                          down           down     Link to PC in VLAN 10
Gi0/1                          down           down     Link to PC in VLAN 20
Gi0/2                          down           down     Link to PC in VLAN 30
Gi0/3                          down           down     Link to PC in VLAN 40
Gi1/0                          down           down
Gi1/1                          up             up       Link to HQ-CMX-SWC01
Gi1/2                          up             up       Link to HQ-CMX-SWC01
Gi1/3                          down           down
Gi2/0                          down           down
Gi2/1                          up             up       Link to HQ-CMX-SWC02
Gi2/2                          up             up       Link to HQ-CMX-SWC02
Gi2/3                          down           down
Gi3/0                          down           down
Gi3/1                          down           down
Gi3/2                          down           down
Gi3/3                          down           down
HQ-CMX-SWA01#
```

#### HQ-CMX-SWA02

```text
HQ-CMX-SWA02#show interfaces description
Interface                      Status         Protocol Description
Gi0/0                          down           down     Link to PC in VLAN 10
Gi0/1                          down           down     Link to PC in VLAN 20
Gi0/2                          down           down     Link to PC in VLAN 30
Gi0/3                          down           down     Link to PC in VLAN 40
Gi1/0                          down           down
Gi1/1                          up             up       Link to HQ-CMX-SWC01
Gi1/2                          up             up       Link to HQ-CMX-SWC01
Gi1/3                          down           down
Gi2/0                          down           down
Gi2/1                          up             up       Link to HQ-CMX-SWC02
Gi2/2                          up             up       Link to HQ-CMX-SWC02
Gi2/3                          down           down
Gi3/0                          down           down
Gi3/1                          down           down
Gi3/2                          down           down
Gi3/3                          down           down
HQ-CMX-SWA02#
```

#### HQ-CMX-SWA03

```text
HQ-CMX-SWA03#show interfaces description
Interface                      Status         Protocol Description
Gi0/0                          down           down     Link to PC in VLAN 10
Gi0/1                          down           down     Link to PC in VLAN 20
Gi0/2                          down           down     Link to PC in VLAN 30
Gi0/3                          down           down     Link to PC in VLAN 40
Gi1/0                          down           down
Gi1/1                          up             up       Link to HQ-CMX-SWC01
Gi1/2                          up             up       Link to HQ-CMX-SWC01
Gi1/3                          down           down
Gi2/0                          down           down
Gi2/1                          up             up       Link to HQ-CMX-SWC02
Gi2/2                          up             up       Link to HQ-CMX-SWC02
Gi2/3                          down           down
Gi3/0                          down           down
Gi3/1                          down           down
Gi3/2                          down           down
Gi3/3                          down           down
HQ-CMX-SWA03#
```

***show cdp neighbors***
> [!NOTE]
> Confirma que el cableado físico coincide con las descripciones configuradas, mostrando el `hostname` real del equipo conectado al otro extremo y el puerto exacto donde se recibió.

#### HQ-CMX-SWC01

```text
HQ-CMX-SWC01#show cdp neighbors
Capability Codes: R - Router, T - Trans Bridge, B - Source Route Bridge
                  S - Switch, H - Host, I - IGMP, r - Repeater, P - Phone,
                  D - Remote, C - CVTA, M - Two-port Mac Relay

Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
HQ-CMX-SWA02     Gig 2/1           130             R S I            Gig 1/1
HQ-CMX-SWA02     Gig 2/2           167             R S I            Gig 1/2
HQ-CMX-SWA03     Gig 3/2           140             R S I            Gig 1/2
HQ-CMX-SWA03     Gig 3/1           162             R S I            Gig 1/1
HQ-CMX-SWA01     Gig 1/1           128             R S I            Gig 1/1
HQ-CMX-SWA01     Gig 1/2           153             R S I            Gig 1/2
HQ-CMX-RTR02     Gig 0/2           150               R    7206VXR   Gig 1/0
HQ-CMX-RTR01     Gig 0/1           151               R    7206VXR   Gig 1/0

Total cdp entries displayed : 8
HQ-CMX-SWC01#
```

#### HQ-CMX-SWC02

```text
HQ-CMX-SWC02#show cdp neighbors
Capability Codes: R - Router, T - Trans Bridge, B - Source Route Bridge
                  S - Switch, H - Host, I - IGMP, r - Repeater, P - Phone,
                  D - Remote, C - CVTA, M - Two-port Mac Relay

Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
HQ-CMX-SWA02     Gig 2/1           137             R S I            Gig 2/1
HQ-CMX-SWA02     Gig 2/2           162             R S I            Gig 2/2
HQ-CMX-SWA03     Gig 3/2           136             R S I            Gig 2/2
HQ-CMX-SWA03     Gig 3/1           130             R S I            Gig 2/1
HQ-CMX-SWA01     Gig 1/2           140             R S I            Gig 2/2
HQ-CMX-SWA01     Gig 1/1           154             R S I            Gig 2/1
HQ-CMX-RTR02     Gig 0/2           165               R    7206VXR   Gig 2/0
HQ-CMX-RTR01     Gig 0/1           166               R    7206VXR   Gig 2/0

Total cdp entries displayed : 8
HQ-CMX-SWC02#
```
