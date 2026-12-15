# ICMP — Network Diagnostics

---

## 1. OBJETIVOS

- Comprender el funcionamiento del protocolo ICMP.
- Ejecutar pruebas de conectividad mediante `ping`.
- Analizar las rutas de comunicación entre equipos.
- Identificar posibles problemas de conectividad.

---

## 2. ¿QUÉ ES ICMP?

ICMP (Internet Control Message Protocol) es un protocolo utilizado para enviar mensajes de control y diagnóstico relacionados con las comunicaciones IP.

Se utiliza para identificar problemas de conectividad y proporcionar información sobre el estado de las comunicaciones entre dispositivos.

### 2.1. Características de ICMP

- Opera asociado a la capa de red (capa 3 del modelo OSI).
- No utiliza puertos TCP o UDP.
- Permite enviar mensajes de control y error.
- Es utilizado por herramientas como `ping` y `traceroute`.

---

## 3. FUNCIONAMIENTO DE PING

El comando `ping` permite comprobar la conectividad entre dos equipos mediante mensajes ICMP.

### 3.1. Echo Request

Es el mensaje que envía el equipo de origen para solicitar una respuesta.

- Tipo ICMP: 8.
- Función: solicitar una respuesta al destino.

### 3.2. Echo Reply

Es el mensaje que devuelve el equipo de destino cuando recibe y responde correctamente a la solicitud.

- Tipo ICMP: 0.
- Función: confirmar la recepción de la solicitud.

### 3.3. Comandos utilizados

**Windows:**

```cmd
ping -n 4 10.10.10.30
```

**Ubuntu:**

```bash
ping -c 4 10.10.10.10
```

### 3.4. Interpretación de resultados

- `Reply from`: se recibió una respuesta.
- `Request timed out`: no se recibió respuesta dentro del tiempo establecido.
- `Destination host unreachable`: se informa que no se puede alcanzar el destino.
- `Packet loss`: porcentaje de paquetes que no recibieron respuesta.

---

## 4. DIRECCIÓN LOOPBACK

La dirección Loopback permite comprobar la comunicación interna de un sistema operativo sin depender de una conexión con otro equipo.

Dirección IPv4:

```text
127.0.0.1
```

### 4.1. Prueba en Windows

```cmd
ping -n 4 127.0.0.1
```

### 4.2. Prueba en Ubuntu

```bash
ping -c 4 127.0.0.1
```

Cada sistema operativo utiliza su propia interfaz Loopback.

---

## 5. DIAGNÓSTICO DE RUTAS

### 5.1. Tracert en Windows

El comando `tracert` permite identificar los saltos que siguen los paquetes hasta llegar a un destino.

```cmd
tracert -d 10.10.10.30
```

### 5.2. Traceroute en Ubuntu

El comando `traceroute` permite analizar la ruta desde Ubuntu hasta otro equipo.

```bash
traceroute -n 10.10.10.10
```

### 5.3. Interpretación

- Cada salto representa un router o dispositivo de encaminamiento que responde a las sondas.
- El TTL permite limitar la cantidad de saltos.
- `* * *` indica que no se recibió respuesta dentro del tiempo de espera.

---

## 6. TABLAS DE ENRUTAMIENTO

### 6.1. Windows

```cmd
route print -4
```

Permite consultar las rutas IPv4 disponibles en Windows.

### 6.2. Ubuntu

```bash
ip route
```

Permite visualizar las rutas de red configuradas en Ubuntu.

### 6.3. Selección de ruta en Ubuntu

```bash
ip route get 10.10.10.10
```

Muestra la ruta seleccionada por Ubuntu para alcanzar la dirección IP de destino.

### 6.4. Interpretación

- `dev`: interfaz de red seleccionada.
- `src`: dirección IP de origen.
- `default`: ruta predeterminada.
- `metric`: valor utilizado para comparar rutas.

---

## 7. RESULTADOS DEL LABORATORIO

Durante las prácticas se realizaron pruebas de conectividad entre Windows 11 y Ubuntu Server.

Se comprobó la comunicación desde Windows hacia Ubuntu mediante ICMP. En sentido contrario, Ubuntu no recibió respuestas ICMP desde Windows, situación compatible con el filtrado de solicitudes entrantes por el firewall de Windows.

También se realizaron pruebas Loopback en ambos sistemas operativos, consultas de rutas y diagnósticos mediante `tracert` y `traceroute`.

Se comprobó que Ubuntu selecciona la interfaz `enp0s8` y la dirección `10.10.10.30` para alcanzar Windows `10.10.10.10`.

---

## 8. CONCLUSIONES

- ICMP permite realizar pruebas de conectividad y obtener información de diagnóstico.
- `ping` permite comprobar si un equipo responde a solicitudes Echo Request.
- Las pruebas Loopback permiten verificar la comunicación interna de cada sistema operativo.
- `tracert` y `traceroute` permiten analizar los saltos de una ruta.
- Las tablas de enrutamiento permiten identificar las interfaces y rutas utilizadas para alcanzar otros dispositivos.
- El firewall puede impedir respuestas ICMP aunque exista una ruta de red válida.

---

## 9. EVIDENCIAS DEL LABORATORIO

Las capturas de pantalla de las prácticas se encuentran organizadas en la carpeta `Evidencias/`.

| N.º | Evidencia | Archivo |
|---|---|---|
| 1 | Ping Windows hacia Ubuntu | `01-Ping-Windows-to-Ubuntu.png` |
| 2 | Ping continuo | `02-Ping-Continuous-Windows.png` |
| 3A | Loopback Windows | `03A-Loopback-Windows.png` |
| 3B | Loopback Ubuntu | `03B-Loopback-Ubuntu.png` |
| 4A | Tracert Windows | `04A-Tracert-Windows.png` |
| 4B | Traceroute Ubuntu | `04B-Traceroute-Ubuntu.png` |
| 5A | Tabla de rutas Windows | `05A-Routing-Table-Windows.png` |
| 5B | Tabla de rutas Ubuntu | `05B-Routing-Table-Ubuntu.png` |
| 6A | Selección de ruta Ubuntu | `06A-Route-Selection-Ubuntu.png` |
| 6B | Selección de ruta Windows | `06B-Route-Selection-Windows.png` |

---

## 10. HERRAMIENTAS UTILIZADAS

- VirtualBox.
- Windows 11.
- Ubuntu Server.
- CMD.
- Terminal Linux.
- ICMP.
- Ping.
- Tracert.
- Traceroute.
- Route.
- IP Route.

### 9.1. Ping Windows hacia Ubuntu

![Ping Windows hacia Ubuntu](Evidencias/01-Ping-Windows-to-Ubuntu.png)

### 9.2. Ping continuo en Windows

![Ping continuo](Evidencias/02-Ping-Continuous-Windows.png)

### 9.3A. Loopback en Windows

![Loopback Windows](Evidencias/03A-Loopback-Windows.png)

### 9.3B. Loopback en Ubuntu

![Loopback Ubuntu](Evidencias/03B-Loopback-Ubuntu.png)

### 9.4A. Tracert en Windows

![Tracert Windows](Evidencias/04A-Tracert-Windows.png)

### 9.4B. Traceroute en Ubuntu

![Traceroute Ubuntu](Evidencias/04B-Traceroute-Ubuntu.png)

### 9.5A. Tabla de rutas en Windows

![Tabla de rutas Windows](Evidencias/05A-Routing-Table-Windows.png)

### 9.5B. Tabla de rutas en Ubuntu

![Tabla de rutas Ubuntu](Evidencias/05B-Routing-Table-Ubuntu.png)

### 9.6A. Selección de ruta en Ubuntu

![Selección de ruta Ubuntu](Evidencias/06A-Route-Selection-Ubuntu.png)

### 9.6B. Selección de ruta en Windows

![Selección de ruta Windows](Evidencias/06B-Route-Selection-Windows.png)