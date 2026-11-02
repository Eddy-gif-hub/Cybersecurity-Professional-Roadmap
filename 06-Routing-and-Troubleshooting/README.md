
# Routing and Troubleshooting

## 1. Descripción

Documentación de los fundamentos de enrutamiento y diagnóstico de redes, incluyendo rutas estáticas, protocolos dinámicos, selección de rutas, resolución de problemas y controles de tráfico mediante ACL.

## 2. Objetivos

- Comprender cómo los routers reenvían paquetes entre redes.
- Interpretar tablas de enrutamiento.
- Configurar y comprender rutas estáticas y predeterminadas.
- Identificar los fundamentos de OSPF, RIP y BGP.
- Comprender la selección de rutas y la convergencia.
- Diagnosticar problemas de conectividad.
- Comprender ACL, MTU y MSS.

## 3. Fundamentos de Routing

El routing es el proceso mediante el cual un router determina por dónde reenviar un paquete para alcanzar una red de destino.

### Tabla de enrutamiento

Códigos principales:

| Código | Significado |
|---|---|
| C | Connected |
| L | Local |
| S | Static |
| O | OSPF |
| R | RIP |
| S* | Ruta estática predeterminada candidata |

Comando:

```cisco
show ip route
```

## 4. Rutas estáticas

Una ruta estática se configura manualmente para indicar cómo alcanzar una red.

Sintaxis:

```cisco
ip route DESTINO MASCARA NEXT_HOP
```

Ejemplo:

```cisco
ip route 192.168.40.0 255.255.255.0 10.0.0.2
```

### Ruta predeterminada

Se utiliza cuando no existe una ruta más específica que coincida con el destino.

```cisco
ip route 0.0.0.0 0.0.0.0 NEXT_HOP
```

### Floating Static Route

Es una ruta estática de respaldo configurada con una distancia administrativa superior a la ruta principal.

No garantiza por sí sola la detección de cualquier caída del siguiente salto.

## 5. Selección de rutas

### Longest Prefix Match

El router selecciona la ruta coincidente más específica.

Por ejemplo, una ruta /24 tiene preferencia frente a una /16 o una /0 cuando todas coinciden con el destino.

### Distancia administrativa (AD)

Permite comparar rutas hacia el mismo destino aprendidas de diferentes fuentes.

Valores predeterminados habituales en Cisco:

| Origen | AD |
|---|---:|
| Connected | 0 |
| Static | 1 |
| EIGRP interno | 90 |
| OSPF | 110 |
| RIP | 120 |

Una AD menor es preferida al comparar rutas equivalentes de distintas fuentes.

### Métrica

Permite que un protocolo de routing seleccione su mejor camino según sus propios criterios.

La AD y la métrica cumplen funciones diferentes.

## 6. Routing dinámico

Los protocolos dinámicos permiten que los routers intercambien información de enrutamiento.

### RIP
- Protocolo de vector de distancia.
- Utiliza el número de saltos.
- Máximo de 15 saltos utilizables.
- El valor 16 representa destino inalcanzable.

### OSPF
- Protocolo de estado de enlace.
- Utiliza el algoritmo SPF de Dijkstra.
- Calcula rutas mediante el costo.
- Utiliza áreas; el área 0 es el backbone.

Proceso general:

1. Hello.
2. Formación de vecindades y adyacencias.
3. Intercambio de LSAs.
4. Construcción de la LSDB.
5. Cálculo SPF.
6. Instalación de rutas.

Conceptos adicionales:
- ABR: conecta áreas OSPF.
- ASBR: conecta OSPF con otros dominios de routing.
- DR/BDR: reducen la cantidad de adyacencias en redes multiacceso.

Comandos:

```cisco
show ip protocols
show ip ospf neighbor
show ip route
```

### BGP
- Protocolo utilizado para intercambiar rutas entre sistemas autónomos.
- Fundamental para el enrutamiento entre redes de Internet.

## 7. Convergencia y ECMP

**Convergencia:** proceso mediante el cual los routers actualizan su información de enrutamiento después de un cambio en la topología.

**ECMP:** permite utilizar múltiples rutas válidas de igual costo hacia un destino, cuando la plataforma y el protocolo lo permiten.

## 8. TTL y diagnóstico de rutas

El TTL de IPv4 disminuye cuando un router reenvía un paquete. Cuando llega a cero, el paquete se descarta.

Comandos:

Windows:

```powershell
tracert 192.168.40.10
```

Linux:

```bash
traceroute 192.168.40.10
```

Las respuestas con asteriscos no demuestran necesariamente que un router esté apagado; puede estar filtrando o limitando respuestas.

### Bucles de enrutamiento

Ocurren cuando los paquetes circulan repetidamente entre routers debido a información de routing incorrecta.

Mecanismos relacionados con RIP:
- Split Horizon.
- Route Poisoning.
- Hold-down timers.

El TTL limita la circulación de paquetes, pero no corrige la configuración del routing.

## 9. Diagnóstico y Troubleshooting

Orden de revisión:

1. Dirección IP, máscara y gateway del equipo.
2. Estado físico y lógico de las interfaces.
3. Conectividad local y VLAN.
4. Tabla de enrutamiento.
5. Alcance del siguiente salto.
6. Ruta de retorno.
7. ACL y firewalls.
8. Servicios de red.

Comandos importantes:

```cisco
show ip interface brief
show ip route
show interfaces
show ip arp
show ip protocols
show ip ospf neighbor
show access-lists
show running-config
```

Comandos de diagnóstico en equipos:

```powershell
ipconfig
ping 192.168.40.10
tracert 192.168.40.10
```

## 10. ARP y resolución del siguiente salto

ARP permite resolver una dirección IPv4 local en una dirección MAC.

Cuando un equipo envía tráfico a una red remota, normalmente necesita la dirección MAC de su gateway, no la MAC del equipo remoto.

La resolución recursiva del siguiente salto consiste en determinar cómo alcanzar la dirección del siguiente router indicada en una ruta.

## 11. ACL — Access Control Lists

Las ACL permiten controlar el tráfico según reglas de filtrado.

### ACL estándar
Filtra principalmente por dirección IPv4 de origen.

Ejemplo:

```cisco
access-list 10 permit 192.168.10.0 0.0.0.255
```

### ACL extendida
Puede filtrar por:
- IP de origen.
- IP de destino.
- Protocolo.
- Puertos TCP y UDP.

Ejemplo:

```cisco
access-list 101 permit tcp 192.168.10.0 0.0.0.255 host 192.168.40.10 eq 80
```

Reglas importantes:
- Se evalúan de arriba hacia abajo.
- La primera coincidencia determina la acción.
- Existe un deny implícito al final.
- Inbound: al entrar por una interfaz.
- Outbound: al salir por una interfaz.

## 12. MTU y MSS

**MTU:** tamaño máximo de paquete IP que puede transportarse por un enlace sin fragmentación.

En Ethernet es habitual una MTU de 1500 bytes.

**MSS:** cantidad máxima de datos TCP que se anuncia para un segmento, sin contar las cabeceras IP y TCP.

Ejemplo IPv4/TCP sin opciones:

1500 - 20 - 20 = 1460 bytes de MSS.

### Path MTU Discovery

Mecanismo que permite descubrir la MTU más pequeña del camino.

Cuando se utiliza IPv4 con DF activado y el paquete supera la MTU, puede descartarse y generarse un mensaje ICMP de fragmentación necesaria.

En IPv6 los routers no fragmentan los paquetes; el origen debe ajustar su tamaño mediante los mecanismos correspondientes.

### MSS Clamping

Ajusta el MSS anunciado durante el establecimiento TCP para evitar segmentos demasiado grandes, algo especialmente útil en determinadas conexiones VPN.

Ejemplo de diagnóstico en Windows:

```powershell
ping 192.168.40.10 -f -l 1472
```

1472 bytes de datos ICMP + 20 bytes de cabecera IPv4 + 8 bytes de cabecera ICMP = 1500 bytes.

## 13. Conclusión

El routing permite la comunicación entre redes diferentes. Su funcionamiento depende de las tablas de enrutamiento, la selección correcta de rutas, los protocolos dinámicos y la conectividad de los siguientes saltos.

El troubleshooting requiere analizar las capas de comunicación, verificar las rutas de ida y retorno, revisar los controles de tráfico y comprobar las condiciones de MTU cuando corresponda.

## 14. Estado del aprendizaje

- [x] Fundamentos de Routing.
- [x] Rutas estáticas y predeterminadas.
- [x] Routing dinámico.
- [x] OSPF, RIP y BGP.
- [x] Selección de rutas.
- [x] Convergencia y ECMP.
- [x] TTL y troubleshooting.
- [x] ARP y siguiente salto.
- [x] ACL.
- [x] MTU y MSS.
- [ ] Evaluación integral de la Fase 4.
- [ ] Laboratorios prácticos.
