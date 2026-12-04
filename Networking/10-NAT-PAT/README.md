# Laboratorio NAT/PAT — Traducción de direcciones de red

## 1. Introducción

En este laboratorio se implementó y configuró NAT (Network Address Translation) y PAT (Port Address Translation) utilizando Cisco Packet Tracer.

El objetivo fue comprender cómo un router puede traducir direcciones IP privadas para permitir que varios dispositivos de una red interna se comuniquen con una red externa utilizando una misma dirección IP.

La práctica se realizó mediante dos routers Cisco 2911, un switch Cisco 2960, dos computadoras y un servidor.

## 2. Objetivos

### Objetivo general

Implementar NAT/PAT en un router Cisco y comprobar su funcionamiento mediante pruebas de conectividad y análisis de las traducciones generadas.

### Objetivos específicos

- Comprender las diferencias entre NAT estático, NAT dinámico y PAT.
- Configurar interfaces internas y externas.
- Crear una ACL para identificar la red privada.
- Implementar PAT mediante el comando `overload`.
- Analizar las traducciones de direcciones IP.
- Comprobar la comunicación entre equipos internos y un servidor externo.
- Verificar que el router externo no necesita una ruta específica hacia la red privada cuando PAT está funcionando.

## 3. Fundamentos teóricos

### NAT (Network Address Translation)

NAT es un mecanismo que permite modificar direcciones IP de origen o destino de los paquetes que atraviesan un router.

Se utiliza principalmente para permitir la comunicación entre redes que utilizan diferentes esquemas de direccionamiento.

### Tipos de NAT

**NAT estático**

Establece una relación fija entre una dirección IP privada y una dirección IP pública.

**NAT dinámico**

Asigna temporalmente direcciones IP de un conjunto disponible (pool).

**PAT (Port Address Translation)**

Permite que múltiples dispositivos compartan una misma dirección IP traducida. Para diferenciarlos utiliza información de puertos o identificadores de protocolo.

En este laboratorio se implementó PAT mediante `overload`.

## 4. Topología de red

La topología está compuesta por:

- R1-NAT: router encargado de realizar la traducción.
- R2-INTERNET: router que representa la red externa.
- Switch0: conecta los equipos internos.
- PC0 y PC1: dispositivos de la red privada.
- Server0: servidor de la red externa.

Las computadoras se conectan al switch, que se comunica con R1-NAT. Este router se conecta con R2-INTERNET, que proporciona acceso a la red donde se encuentra Server0.

## 5. Plan de direccionamiento IP

| Dispositivo | Interfaz | Dirección IP | Máscara |
|---|---|---|---|
| PC0 | FastEthernet0 | 192.168.10.10 | 255.255.255.0 |
| PC1 | FastEthernet0 | 192.168.10.20 | 255.255.255.0 |
| R1-NAT | G0/0 | 192.168.10.1 | 255.255.255.0 |
| R1-NAT | G0/1 | 200.10.10.1 | 255.255.255.252 |
| R2-INTERNET | G0/0 | 200.10.10.2 | 255.255.255.252 |
| R2-INTERNET | G0/1 | 203.0.113.1 | 255.255.255.0 |
| Server0 | FastEthernet0 | 203.0.113.10 | 255.255.255.0 |

**Puertas de enlace:**

- PC0 y PC1: 192.168.10.1
- Server0: 203.0.113.1

Nota: las direcciones utilizadas pertenecen a un entorno de laboratorio. El bloque 203.0.113.0/24 está reservado para documentación y ejemplos; no representa una red pública real.

## 6. Configuración de R1-NAT

Se configuraron las interfaces del router para identificar la red interna y la red externa.

### Interfaz interna

```bash
enable
configure terminal
interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
ip nat inside
no shutdown
exit
```

### Interfaz externa

```bash
interface gigabitEthernet 0/1
ip address 200.10.10.1 255.255.255.252
ip nat outside
no shutdown
exit
```

### Ruta hacia la red externa

```bash
ip route 203.0.113.0 255.255.255.0 200.10.10.2
```

Esta ruta permite que R1 envíe tráfico destinado a la red del servidor hacia R2.

## 7. Configuración de R2-INTERNET

Se configuraron las interfaces del segundo router.

```bash
enable
configure terminal
hostname R2-INTERNET

interface gigabitEthernet 0/0
ip address 200.10.10.2 255.255.255.252
no shutdown
exit

interface gigabitEthernet 0/1
ip address 203.0.113.1 255.255.255.0
no shutdown
exit
```

Inicialmente se utilizó una ruta estática hacia la red privada para comprobar la conectividad antes de implementar PAT.

Posteriormente se eliminó dicha ruta para verificar que la comunicación continuara funcionando mediante la traducción de direcciones.

## 8. Configuración de ACL y PAT

### ACL 1

Se creó una lista de control de acceso para identificar los dispositivos pertenecientes a la red privada.

```bash
access-list 1 permit 192.168.10.0 0.0.0.255
```

Esta ACL permite identificar las direcciones de origen pertenecientes a 192.168.10.0/24.

### Activación de PAT

Se configuró PAT utilizando la dirección IP de la interfaz externa G0/1.

```bash
ip nat inside source list 1 interface gigabitEthernet 0/1 overload
```

El parámetro `overload` permite que múltiples dispositivos compartan la misma dirección IP traducida mediante diferentes puertos o identificadores.

## 9. Verificación de traducciones NAT

Se utilizó el siguiente comando para observar las traducciones:

```bash
show ip nat translations
```

Durante las pruebas se observaron las siguientes direcciones:

| Equipo | Inside Local | Inside Global |
|---|---|---|
| PC0 | 192.168.10.10 | 200.10.10.1 |
| PC1 | 192.168.10.20 | 200.10.10.1 |

Ambos equipos utilizaron la misma dirección traducida.

En las entradas ICMP se observaron identificadores diferentes, que permitieron distinguir las solicitudes de los equipos internos.

## 10. Estadísticas NAT

Se utilizó:

```bash
show ip nat statistics
```

En una de las consultas se obtuvieron los siguientes resultados:

| Indicador | Resultado |
|---|---:|
| Total translations | 0 |
| Hits | 16 |
| Misses | 32 |
| Expired translations | 16 |
| Inside Interface | GigabitEthernet0/0 |
| Outside Interface | GigabitEthernet0/1 |

Las traducciones ICMP son temporales y pueden expirar después de finalizar el tráfico. Por esta razón, el contador de traducciones activas podía mostrar cero aunque las pruebas anteriores hubieran funcionado correctamente.

## 11. Pruebas de conectividad

Se realizaron pruebas mediante el comando `ping`.

### PC0 hacia Server0

```bash
ping 203.0.113.10
```

Resultado:

- Paquetes enviados: 4.
- Paquetes recibidos: 4.
- Paquetes perdidos: 0.
- Pérdida: 0 %.

### PC1 hacia Server0

```bash
ping 203.0.113.10
```

Resultado:

- Paquetes enviados: 4.
- Paquetes recibidos: 4.
- Paquetes perdidos: 0.
- Pérdida: 0 %.

### Prueba sin ruta estática de retorno

Se eliminó de R2 la ruta estática hacia la red privada:

```bash
no ip route 192.168.10.0 255.255.255.0 200.10.10.1
```

Posteriormente se comprobó que PC0 y PC1 continuaban comunicándose con Server0.

Esto permitió demostrar que R2 no necesita conocer la red privada para devolver el tráfico traducido, ya que recibe las solicitudes con origen 200.10.10.1 y puede responder directamente a R1.

## 12. Evidencias del laboratorio

Las capturas originales se encuentran en la carpeta `Screenshots/`.

| Archivo | Descripción |
|---|---|
| 01-Topology.png | Topología completa |
| 02-IP-Configuration-PC0.png | Configuración IP de PC0 |
| 03-IP-Configuration-PC1.png | Configuración IP de PC1 |
| 04-IP-Configuration-Server.png | Configuración IP del servidor |
| 05-IP-Interfaces-R1.png | Interfaces de R1-NAT |
| 06-R2-Without-Static-Route.png | Tabla de rutas de R2 sin ruta privada |
| 07-PAT-Configuration-R1.png | Configuración de NAT/PAT y ACL |
| 08-PAT-Translations-PC0-PC1.png | Traducciones de ambos equipos |
| 09-NAT-Statistics.png | Estadísticas NAT |
| 10-Connectivity-PC0-Without-Static-Route.png | Conectividad de PC0 |
| 11-Connectivity-PC1-Without-Static-Route.png | Conectividad de PC1 |

## 13. Conclusiones

1. Se comprendió el funcionamiento de NAT y sus principales variantes.
2. Se implementó PAT mediante una ACL y el parámetro `overload`.
3. Se comprobó que PC0 y PC1 pueden compartir una misma dirección IP traducida.
4. Se identificaron las direcciones Inside Local, Inside Global, Outside Local y Outside Global.
5. Se verificó la comunicación entre los equipos internos y el servidor externo mediante pruebas ICMP.
6. Se comprobó que PAT permite que el router externo no necesite una ruta específica hacia la red privada para devolver las respuestas.
7. Se comprendió la importancia de las tablas de traducción y las estadísticas para verificar el funcionamiento de NAT.

## 14. Evaluación y resultado

Se completaron las prácticas de configuración, verificación y análisis de NAT/PAT.

**Resultado de la evaluación de comprensión: 3/3 — 100 %.**

El laboratorio permitió aplicar los conceptos teóricos mediante una topología funcional en Cisco Packet Tracer.

## 15. Herramientas utilizadas

- Cisco Packet Tracer.
- Routers Cisco 2911.
- Switch Cisco 2960.
- Computadoras virtuales de Packet Tracer.
- Servidor de Packet Tracer.
- Comandos IOS para configuración y diagnóstico.

---

**Proyecto:** Cybersecurity-Professional-Roadmap  
**Área:** Networking  
**Módulo:** 5.3 — NAT/PAT  
**Autor:** Laboratorio académico y práctico personal.
