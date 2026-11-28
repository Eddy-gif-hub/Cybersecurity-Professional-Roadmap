# Laboratorio DNS — Análisis y resolución de nombres

## 1. Información general

**Proyecto:** Cybersecurity Professional Roadmap  
**Fase:** 5 — Protocolos y servicios de red  
**Módulo:** 5.2 — DNS (Domain Name System)  
**Entorno de prácticas:** Kali Linux  
**Herramienta principal:** DiG (Domain Information Groper)  
**Dominio utilizado:** google.com  
**Finalidad:** Académica y educativa.

## 2. Objetivos

### Objetivo general

Comprender el funcionamiento del sistema DNS mediante consultas prácticas, análisis de registros y comparación de servidores resolvers públicos.

### Objetivos específicos

- Comprender la resolución de nombres de dominio.
- Identificar los principales registros DNS.
- Interpretar respuestas DNS y sus códigos de estado.
- Ejecutar consultas utilizando DiG.
- Analizar la resolución inversa mediante registros PTR.
- Comparar los resultados de Google Public DNS, Cloudflare y Quad9.
- Identificar aspectos de seguridad relacionados con DNS.

## 3. Fundamentos teóricos

El Domain Name System (DNS) es un sistema distribuido y jerárquico que permite traducir nombres de dominio en información utilizada para localizar servicios en una red.

Por ejemplo, permite consultar información asociada al dominio `google.com` sin tener que recordar directamente sus direcciones IP.

DNS utiliza principalmente el puerto 53, mediante UDP y TCP.

### 3.1 Funcionamiento general

El proceso de resolución DNS puede involucrar:

1. Cliente que solicita resolver un dominio.
2. Resolver recursivo que busca la respuesta.
3. Servidores raíz.
4. Servidores TLD.
5. Servidor DNS autoritativo.
6. Respuesta entregada al cliente y almacenamiento temporal en caché según el TTL.

## 4. Registros DNS analizados

| Registro | Función |
|---|---|
| A | Relaciona un nombre de dominio con una dirección IPv4. |
| AAAA | Relaciona un nombre de dominio con una dirección IPv6. |
| MX | Identifica los servidores responsables del correo electrónico. |
| NS | Identifica los servidores DNS autoritativos de una zona. |
| TXT | Almacena información textual, verificaciones y políticas como SPF. |
| PTR | Permite realizar resolución inversa de direcciones IP. |

## 5. Herramientas utilizadas

### DiG

DiG es una herramienta de consulta DNS que permite obtener información sobre registros, servidores, tiempos de respuesta y otros parámetros.

Comandos utilizados:

```bash
dig google.com A
dig google.com AAAA
dig google.com MX
dig google.com NS
dig google.com TXT
dig -x 8.8.8.8
```

### Consultas a resolvers públicos

```bash
dig @8.8.8.8 google.com
dig @1.1.1.1 google.com
dig @9.9.9.9 google.com
```

## 6. Desarrollo práctico y resultados

### 6.1 Registro A — IPv4

**Comando:**

```bash
dig google.com A
```

Se obtuvo una respuesta IPv4 asociada al dominio consultado.

La respuesta observada en la evidencia fue:

`142.251.133.110`

El resultado presentó el estado NOERROR.

### 6.2 Registro AAAA — IPv6

**Comando:**

```bash
dig google.com AAAA
```

Dirección IPv6 observada:

`2800:3f0:4005:419::200e`

La consulta permitió identificar una dirección IPv6 asociada al dominio.

### 6.3 Registro MX — Mail Exchange

**Comando:**

```bash
dig google.com MX
```

Resultado principal:

- Servidor de correo: `smtp.google.com`
- Prioridad: 10

La prioridad MX permite establecer el orden de preferencia de los servidores de correo. Un número menor representa mayor preferencia.

### 6.4 Registro NS — Name Servers

**Comando:**

```bash
dig google.com NS
```

Se identificaron los siguientes servidores:

- ns1.google.com
- ns2.google.com
- ns3.google.com
- ns4.google.com

Estos servidores participan en la administración DNS autoritativa del dominio.

### 6.5 Registro TXT

**Comando:**

```bash
dig google.com TXT
```

Se identificaron registros TXT asociados a verificaciones de servicios y políticas de correo.

También se observó la política SPF:

`v=spf1 include:_spf.google.com ~all`

SPF permite especificar qué servidores están autorizados para enviar correo en nombre de un dominio. El mecanismo `~all` representa SoftFail.

Por seguridad, los valores de verificación se han redactado en la evidencia pública.

### 6.6 Registro PTR — Resolución inversa

**Comando:**

```bash
dig -x 8.8.8.8
```

Resultado:

`8.8.8.8.in-addr.arpa. PTR dns.google.`

La consulta permitió obtener el nombre asociado a la dirección IPv4 pública `8.8.8.8`.

La resolución inversa utiliza registros PTR y permite consultar nombres asociados a direcciones IP.

## 7. Comparación de servidores DNS públicos

Se realizaron consultas al dominio `google.com` utilizando tres resolvers públicos.

| Parámetro | Google DNS | Cloudflare | Quad9 |
|---|---:|---:|---:|
| Dirección del resolver | 8.8.8.8 | 1.1.1.1 | 9.9.9.9 |
| Estado | NOERROR | NOERROR | NOERROR |
| TTL observado | 203 s | 85 s | 32 s |
| Tiempo de consulta | 16 ms | 16 ms | 20 ms |
| Respuestas IPv4 | 1 | 6 | 1 |

### Análisis

- Los tres resolvers procesaron correctamente las consultas.
- Google DNS y Cloudflare presentaron 16 ms en las mediciones documentadas.
- Quad9 presentó 20 ms.
- Las direcciones IP obtenidas pueden variar debido a la infraestructura distribuida, la ubicación y las respuestas de caché.
- Los valores TTL representan el tiempo restante de validez de las respuestas almacenadas en caché.

Estas mediciones corresponden a consultas individuales y no constituyen una prueba de rendimiento definitiva.

## 8. Seguridad DNS

Durante el estudio teórico se analizaron los siguientes mecanismos y riesgos:

### DNSSEC

Permite verificar la autenticidad e integridad de la información DNS mediante firmas digitales.

No cifra las consultas DNS.

### DNS over HTTPS (DoH)

Transporta consultas DNS mediante HTTPS.

### DNS over TLS (DoT)

Protege las consultas DNS mediante TLS.

### SPF

Permite especificar servidores autorizados para enviar correo en nombre de un dominio.

### DKIM

Utiliza firmas digitales para ayudar a verificar la autenticidad e integridad de los mensajes de correo.

### DMARC

Define políticas para gestionar mensajes que no superan las comprobaciones de autenticación del correo y permite recibir informes.

### DNS Tunneling

Es una técnica que puede utilizarse para transportar información mediante consultas DNS. Puede ser abusada para comunicación encubierta o exfiltración de datos.

Algunos indicadores que pueden investigarse son subdominios excesivamente largos, cadenas codificadas y patrones inusuales de consultas.

## 9. Evidencias del laboratorio

Las capturas se encuentran organizadas en la carpeta `Screenshots/`.

```text
Screenshots/
├── 01-DNS-A/
├── 02-DNS-AAAA/
├── 03-DNS-MX/
├── 04-DNS-NS/
├── 05-DNS-TXT/
├── 06-DNS-PTR/
└── 07-DNS-Resolvers/
```

Las evidencias públicas fueron revisadas para ocultar información local innecesaria y valores de verificación TXT.

Las capturas originales se conservan separadas de las versiones preparadas para publicación.

## 10. Conclusiones

1. DNS es un servicio fundamental para la comunicación en redes, ya que permite resolver nombres de dominio y obtener información asociada a ellos.
2. Los registros A, AAAA, MX, NS, TXT y PTR cumplen funciones diferentes dentro del sistema DNS.
3. La herramienta DiG permite consultar e interpretar información DNS de manera detallada.
4. Los resolvers públicos pueden entregar diferentes direcciones IP, TTL y tiempos de respuesta para un mismo dominio.
5. La protección de DNS y la autenticación del correo electrónico son aspectos importantes de la seguridad de las redes.

## 11. Recomendaciones

- Utilizar resolvers DNS confiables.
- Implementar DNSSEC cuando corresponda.
- Considerar DoH o DoT para proteger el transporte de las consultas.
- Configurar correctamente SPF, DKIM y DMARC en los dominios administrados.
- Supervisar patrones anómalos de consultas DNS.
- Evitar publicar credenciales, tokens y datos innecesarios de redes privadas.
- Mantener documentación y evidencias de las prácticas realizadas.

## 12. Declaración de uso educativo

Este laboratorio se realizó con fines académicos y educativos mediante consultas DNS ordinarias a dominios y resolvers públicos.

Google, Cloudflare y Quad9 se mencionan únicamente para identificar los servicios consultados. Este proyecto es independiente y no está afiliado, patrocinado ni respaldado por dichas organizaciones.

---

**Proyecto:** Cybersecurity Professional Roadmap  
**Módulo:** 5.2 — DNS  
**Estado:** Documentación y validación para publicación.