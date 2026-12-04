# Fase 02: VLANs, STP, EtherChannel, Trunk y Access (Capa 2)

Se configura la lógica de Capa 2 en los switches de núcleo y acceso para segmentación  del tráfico mediante VLANs, agrupación de ancho de banda con EtherChannel (LACP) y balanceo de carga mediante Rapid-PVST+.

## Objetivos
* Creación de VLANs de datos, voz, gestión, nativa y agujero negro (*blackhole*).
* Configuración de *Rapid STP* por VLAN, designando a `HQ-CMX-SWC01` y `HQ-CMX-SWC02` como puentes raíz (*Root Bridge*) primario y secundario de forma alternada para balanceo de tráfico.
* Agregación de enlaces (*EtherChannel*) entre los switches de núcleo y acceso mediante LACP para duplicación de ancho de banda y redundancia.
* Configuración de enlaces troncales (`802.1Q`), restringiendo el tráfico a las VLANs autorizadas y aislando de VLAN nativa (`99`).

---

## Configuración

### VLANs

Se crean y nombran las VLANs acorde al diseño en todos los switches (`HQ-CMX-SWC01`, `HQ-CMX-SWC02`, `HQ-CMX-SWA01`, `HQ-CMX-SWA02` y `HQ-CMX-SWA03`) manteniendo una base de datos VLAN consistente en toda la red:
- `VLAN 10 (MANAGEMENT)`: Administración de dispositivos de red.
- `VLAN 20 (USERS)`: Equipos de usuarios finales.
- `VLAN 30 (VoIP)`: Telefonía IP.
- `VLAN 40 (SERVERS)`: Servidores internos.
- `VLAN 99 (NATIVE)`: Tráfico sin etiquetar en enlaces troncales (seguridad).
- `VLAN 999 (BLACKHOLE)`: Cuarentena para puertos no utilizados.

```bash
enable
configure terminal
vlan 10
    name MANAGEMENT
vlan 20
    name USERS
vlan 30
    name VoIP
vlan 40
    name SERVERS
vlan 99
    name NATIVE
vlan 999
    name BLACKHOLE
end
write memory
```

### STP

Se habilita *rapid-pvst* en toda la red para acelerar la convergencia ante *failovers* y distribuir la carga entre ambos switches de núcleo, obteniendo el siguiente balanceo de carga:

`HQ-CMX-SWC01` se configura como **Root Bridge primario** para las `VLANs 1, 10, 40, 999` y Root Bridge secundario para las VLANs 20, 30, 99.

`HQ-CMX-SWC02` se configura como **Root Bridge primario** para las `VLANs 20, 30, 99` y Root Bridge secundario (priority 4096) para las VLANs 1, 10, 40, 999.

#### HQ-CMX-SWC01

```bash
enable
configure terminal
spanning-tree mode rapid-pvst
spanning-tree vlan 1 priority 0
spanning-tree vlan 10 priority 0
spanning-tree vlan 40 priority 0
spanning-tree vlan 999 priority 0

spanning-tree vlan 20 priority 4096
spanning-tree vlan 30 priority 4096
spanning-tree vlan 99 priority 4096
end
write memory

```

#### HQ-CMX-SWC02

```bash
enable
configure terminal
spanning-tree mode rapid-pvst
spanning-tree vlan 20 priority 0
spanning-tree vlan 30 priority 0
spanning-tree vlan 99 priority 0

spanning-tree vlan 1 priority 4096
spanning-tree vlan 10 priority 4096
spanning-tree vlan 40 priority 4096
spanning-tree vlan 999 priority 4096
end
write memory
```

### Switches de Acceso

Se eleva la prioridad en todas las VLANs para garantizar que ningún switch de acceso asuma el rol de Root Bridge.

#### HQ-CMX-SWA01, HQ-CMX-SWA02 y HQ-CMX-SWA03

```bash
enable
configure terminal
spanning-tree mode rapid-pvst
spanning-tree vlan 1 priority 36864
spanning-tree vlan 10 priority 36864
spanning-tree vlan 20 priority 36864
spanning-tree vlan 30 priority 36864
spanning-tree vlan 40 priority 36864
spanning-tree vlan 99 priority 36864
spanning-tree vlan 999 priority 36864
end
write memory
```

### Etherchannel



Se agrupan los enlaces utilizando LACP en modo activo (`mode active`) en ambos extremos siguiendo la siguiente configuración:

**Configuración en switches núcleo**

**Port-Channel 1 (`Gi1/1-2`)**: Enlace agregado hacia `HQ-CMX-SWA01`.
**Port-Channel 2 (`Gi2/1-2`)**: Enlace agregado hacia `HQ-CMX-SWA02`.
**Port-Channel 3 (`Gi3/1-2`)**: Enlace agregado hacia `HQ-CMX-SWA03`.

**Configuración en switches de acceso**

**Port-Channel 1 (`Gi1/1-2`)**: Enlace agregado hacia `HQ-CMX-SWC01`.
**Port-Channel 2 (`Gi2/1-2`)**: Enlace agregado hacia `HQ-CMX-SWC02`.

#### HQ-CMX-SWC01 y HQ-CMX-SWC02

```bash
enable
configure terminal
interface range GigabitEthernet1/1-2
    channel-group 1 mode active
interface range GigabitEthernet2/1-2
    channel-group 2 mode active
interface range GigabitEthernet3/1-2
    channel-group 3 mode active
end
write
```

#### HQ-CMX-SWA01, HQ-CMX-SWA02 y HQ-CMX-SWA03

```bash
enable
configure terminal
interface range GigabitEthernet1/1-2
    channel-group 1 mode active
interface range GigabitEthernet2/1-2
    channel-group 2 mode active
end
write
```

### TRUNK

Una vez creados los Port-Channel, se configuran como enlaces troncales con encapsulación `802.1Q`, cambiando la VLAN nativa a la `99` y filtrando el tráfico permitido únicamente a las `VLANs 10, 20, 30, 40`.

#### HQ-CMX-SWC01 y HQ-CMX-SWC02

```bash
enable
configure terminal
interface port-channel 1
    switchport trunk encapsulation dot1q
    switchport mode trunk
    switchport trunk allowed vlan 10,20,30,40
    switchport trunk native vlan 99
interface port-channel 2
    switchport trunk encapsulation dot1q
    switchport mode trunk
    switchport trunk allowed vlan 10,20,30,40
    switchport trunk native vlan 99
interface port-channel 3
    switchport trunk encapsulation dot1q
    switchport mode trunk
    switchport trunk allowed vlan 10,20,30,40
    switchport trunk native vlan 99
end
write memory
```

#### HQ-CMX-SWA01, HQ-CMX-SWA02 y HQ-CMX-SWA03

```bash
enable
configure terminal
interface port-channel 1
    switchport trunk encapsulation dot1q
    switchport mode trunk
    switchport trunk allowed vlan 10,20,30,40
    switchport trunk native vlan 99
interface port-channel 2
    switchport trunk encapsulation dot1q
    switchport mode trunk
    switchport trunk allowed vlan 10,20,30,40
    switchport trunk native vlan 99
end
write
```

### ACCESS PORTS

Se configuran las interfaces de borde en los switches de acceso (`HQ-CMX-SWA01`, `HQ-CMX-SWA02` y `HQ-CMX-SWA03`).
Los puertos activos de usuario se establecen en modo acceso y se asignan a la VLAN correspondiente. Por buenas prácticas de seguridad, los puertos sin uso se establecen en modo acceso, se aíslan en la VLAN `999` (`BLACKHOLE`) y se deshabilitan administrativamente.

#### HQ-CMX-SWA01, HQ-CMX-SWA02 y HQ-CMX-SWA03

```bash
enable
configure terminal
interface GigabitEthernet0/0
    switchport mode access
    switchport access vlan 10
    no shutdown
interface GigabitEthernet0/1
    switchport mode access
    switchport access vlan 20
    no shutdown
interface GigabitEthernet0/2
    switchport mode access
    switchport access vlan 30
    no shutdown
interface GigabitEthernet0/3
    switchport mode access
    switchport access vlan 40
    no shutdown
interface GigabitEthernet1/0
    switchport mode access
    switchport access vlan 999
    shutdown
interface GigabitEthernet1/3
    switchport mode access
    switchport access vlan 999
    shutdown
interface GigabitEthernet2/0
    switchport mode access
    switchport access vlan 999
    shutdown
interface GigabitEthernet2/3
    switchport mode access
    switchport access vlan 999
    shutdown
interface GigabitEthernet3/0
    switchport mode access
    switchport access vlan 999
    shutdown
interface GigabitEthernet3/1
    switchport mode access
    switchport access vlan 999
    shutdown
interface GigabitEthernet3/2
    switchport mode access
    switchport access vlan 999
    shutdown
interface GigabitEthernet3/3
    switchport mode access
    switchport access vlan 999
    shutdown
end
write
```

---
## Verificación

***show vlan brief***
> [!NOTE]
> Confirma que las VLANs 10, 20, 30, 40, 99 y 999 estén creadas, activas y con los nombres correctos en todos los switches.

#### HQ-CMX-SWA01

```text
HQ-CMX-SWA01#show vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active
10   MANAGEMENT                       active    Gi0/0
20   USERS                            active    Gi0/1
30   VoIP                             active    Gi0/2
40   SERVERS                          active    Gi0/3
99   NATIVE                           active
999  BLACKHOLE                        active    Gi1/0, Gi1/3, Gi2/0, Gi2/3
                                                Gi3/0, Gi3/1, Gi3/2, Gi3/3
1002 fddi-default                     act/unsup
1003 token-ring-default               act/unsup
1004 fddinet-default                  act/unsup
1005 trnet-default                    act/unsup
HQ-CMX-SWA01#
```
#### HQ-CMX-SWA02

```text
HQ-CMX-SWA02#show vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active
10   MANAGEMENT                       active    Gi0/0
20   USERS                            active    Gi0/1
30   VoIP                             active    Gi0/2
40   SERVERS                          active    Gi0/3
99   NATIVE                           active
999  BLACKHOLE                        active    Gi1/0, Gi1/3, Gi2/0, Gi2/3
                                                Gi3/0, Gi3/1, Gi3/2, Gi3/3
1002 fddi-default                     act/unsup
1003 token-ring-default               act/unsup
1004 fddinet-default                  act/unsup
1005 trnet-default                    act/unsup
HQ-CMX-SWA02#
```
#### HQ-CMX-SWA03

```text
HQ-CMX-SWA03#show vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active
10   MANAGEMENT                       active    Gi0/0
20   USERS                            active    Gi0/1
30   VoIP                             active    Gi0/2
40   SERVERS                          active    Gi0/3
99   NATIVE                           active
999  BLACKHOLE                        active    Gi1/0, Gi1/3, Gi2/0, Gi2/3
                                                Gi3/0, Gi3/1, Gi3/2, Gi3/3
1002 fddi-default                     act/unsup
1003 token-ring-default               act/unsup
1004 fddinet-default                  act/unsup
1005 trnet-default                    act/unsup
HQ-CMX-SWA03#
```


***show etherchannel summary***

> [!NOTE]
> Verifica que los grupos Po1, Po2 y Po3 en los switches núcleo estén operativos en capa 2 (`SU`) y que sus interfaces miembro aparezcan empaquetadas (`P`) bajo el protocolo `LACP`.

#### HQ-CMX-SWC01

```text
HQ-CMX-SWC01#show etherchannel summary
Flags:  D - down        P - bundled in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      N - not in use, no aggregation
        f - failed to allocate aggregator


Number of channel-groups in use: 3
Number of aggregators:           3

Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
1      Po1(SU)         LACP      Gi1/1(P)    Gi1/2(P)
2      Po2(SU)         LACP      Gi2/1(P)    Gi2/2(P)
3      Po3(SU)         LACP      Gi3/1(P)    Gi3/2(P)

HQ-CMX-SWC01#
```

#### HQ-CMX-SWC02

```text
HQ-CMX-SWC02#show etherchannel summary
Flags:  D - down        P - bundled in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      N - not in use, no aggregation
        f - failed to allocate aggregator


Number of channel-groups in use: 3
Number of aggregators:           3

Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
1      Po1(SU)         LACP      Gi1/1(P)    Gi1/2(P)
2      Po2(SU)         LACP      Gi2/1(P)    Gi2/2(P)
3      Po3(SU)         LACP      Gi3/1(P)    Gi3/2(P)

HQ-CMX-SWC02#
```

***show interfaces trunk***
> [!NOTE]
> Valida que las interfaces Po1, Po2 y Po3 operen en modo on con encapsulación 802.1q, estado trunking, VLAN nativa 99 y que las VLANs 10, 20, 30, 40 estén activas y reenviando tráfico (forwarding).

#### HQ-CMX-SWC01

```text
HQ-CMX-SWC01>show interfaces trunk

Port        Mode             Encapsulation  Status        Native vlan
Po1         on               802.1q         trunking      99
Po2         on               802.1q         trunking      99
Po3         on               802.1q         trunking      99

Port        Vlans allowed on trunk
Po1         10,20,30,40
Po2         10,20,30,40
Po3         10,20,30,40

Port        Vlans allowed and active in management domain
Po1         10,20,30,40
Po2         10,20,30,40
Po3         10,20,30,40

Port        Vlans in spanning tree forwarding state and not pruned
Po1         10,40
Po2         10,40
Po3         10,20,30,40
HQ-CMX-SWC01>
```

#### HQ-CMX-SWC02

```text
HQ-CMX-SWC02>show interfaces trunk

Port        Mode             Encapsulation  Status        Native vlan
Po1         on               802.1q         trunking      99
Po2         on               802.1q         trunking      99
Po3         on               802.1q         trunking      99

Port        Vlans allowed on trunk
Po1         10,20,30,40
Po2         10,20,30,40
Po3         10,20,30,40

Port        Vlans allowed and active in management domain
Po1         10,20,30,40
Po2         10,20,30,40
Po3         10,20,30,40

Port        Vlans in spanning tree forwarding state and not pruned
Po1         20,30
Po2         20,30
Po3         10,20,30,40
HQ-CMX-SWC02>
```

#### HQ-CMX-SWA02

```text
HQ-CMX-SWA02>show interfaces trunk

Port        Mode             Encapsulation  Status        Native vlan
Po1         on               802.1q         trunking      99
Po2         on               802.1q         trunking      99

Port        Vlans allowed on trunk
Po1         10,20,30,40
Po2         10,20,30,40

Port        Vlans allowed and active in management domain
Po1         10,20,30,40
Po2         10,20,30,40

Port        Vlans in spanning tree forwarding state and not pruned
Po1         10,20,30,40
Po2         10,20,30,40
HQ-CMX-SWA02>
```

Como `HQ-CMX-SWC01` y `HQ-CMX-SWC02` no están conectados directamente entre sí, necesitan atravesar uno de los switches de acceso (`SWA03`) para alcanzarse mutuamente en las VLANs donde no son Root Bridge.

STP eligió `Po3` sobre `Po1` y `Po2` como enlace de tránsito porque `HQ-CMX-SWA03` tiene un Bridge ID menor.


***show spanning-tree root***
> [!NOTE]
> Comprueba que el modo activo sea rapid-pvst y que HQ-CMX-SWC01 sea el puente raíz para las VLANs 1, 10, 40, 999, mientras que HQ-CMX-SWC02 sea el puente raíz para las VLANs 20, 30, 99.

#### HQ-CMX-SWC01

```text
HQ-CMX-SWC01>show spanning-tree root

                                        Root    Hello Max Fwd
Vlan                   Root ID          Cost    Time  Age Dly  Root Port
---------------- -------------------- --------- ----- --- ---  ------------
VLAN0001             1 0cbd.8f1f.0000         0    2   20  15
VLAN0010            10 0cbd.8f1f.0000         0    2   20  15
VLAN0020            20 0c5f.9765.0000         6    2   20  15  Po3
VLAN0030            30 0c5f.9765.0000         6    2   20  15  Po3
VLAN0040            40 0cbd.8f1f.0000         0    2   20  15
HQ-CMX-SWC01>
```

#### HQ-CMX-SWC02

```text
HQ-CMX-SWC02>show spanning-tree root

                                        Root    Hello Max Fwd
Vlan                   Root ID          Cost    Time  Age Dly  Root Port
---------------- -------------------- --------- ----- --- ---  ------------
VLAN0001          4097 0c5f.9765.0000         0    2   20  15
VLAN0010            10 0cbd.8f1f.0000         6    2   20  15  Po3
VLAN0020            20 0c5f.9765.0000         0    2   20  15
VLAN0030            30 0c5f.9765.0000         0    2   20  15
VLAN0040            40 0cbd.8f1f.0000         6    2   20  15  Po3
HQ-CMX-SWC02>
```

Ambos switches aparecen con Root Cost: 0 en `VLAN0001` porque la `VLAN 1` fue excluida de los enlaces troncales, evitando que sus BPDUs crucen entre equipos.
