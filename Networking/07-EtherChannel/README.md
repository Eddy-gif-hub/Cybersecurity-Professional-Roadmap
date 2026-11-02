
# EtherChannel — Advanced Switching

## 1. Descripción

EtherChannel es una tecnología de switching que permite agrupar varios enlaces físicos Ethernet en una única interfaz lógica denominada Port-Channel.

Su finalidad es aumentar la capacidad agregada de comunicación y proporcionar tolerancia ante fallos de enlaces.

## 2. Objetivos

- Comprender el funcionamiento de EtherChannel.
- Diferenciar LACP, PAgP y configuración estática.
- Identificar los modos de negociación.
- Conocer los requisitos de compatibilidad.
- Comprender el balanceo de carga.
- Analizar la relación entre EtherChannel y STP.
- Utilizar comandos de verificación y diagnóstico.

## 3. Funcionamiento

EtherChannel agrupa varios enlaces físicos en una interfaz lógica.

Ejemplo:

Cuatro enlaces de 1 Gbps pueden proporcionar hasta 4 Gbps de capacidad agregada teórica.

Importante:
- La capacidad agregada corresponde al conjunto de enlaces.
- Una conexión individual normalmente utiliza un enlace miembro.
- Los diferentes flujos pueden distribuirse mediante algoritmos de hashing.

## 4. Protocolos de EtherChannel

### LACP

Protocolo estándar IEEE 802.1AX.

Modos:
- Active: inicia la negociación.
- Passive: espera la negociación.

Combinaciones:
- Active + Active: funciona.
- Active + Passive: funciona.
- Passive + Passive: no inicia la negociación.

### PAgP

Protocolo propietario de Cisco.

Modos:
- Desirable: inicia la negociación.
- Auto: espera la negociación.

Combinaciones:
- Desirable + Desirable: funciona.
- Desirable + Auto: funciona.
- Auto + Auto: no inicia la negociación.

### Configuración estática

Utiliza el modo `on`, sin negociación mediante LACP o PAgP.

LACP y PAgP no son compatibles entre sí.

## 5. Requisitos de configuración

Los puertos miembros deben tener configuraciones compatibles:

- Velocidad y dúplex.
- Modo de capa 2 o capa 3.
- Modo access o trunk.
- VLAN de acceso.
- VLAN nativa y VLAN permitidas, si utilizan trunk.
- Protocolo y número de grupo compatibles.

## 6. Configuración con LACP

Ejemplo de configuración Cisco IOS:

```cisco
enable
configure terminal

interface range fastEthernet 0/1 - 2
 switchport mode trunk
 channel-group 1 mode active
 no shutdown

interface port-channel 1
 switchport mode trunk
 no shutdown
```

El otro switch debe configurarse con parámetros compatibles.

## 7. Balanceo de carga

EtherChannel utiliza algoritmos de hashing para distribuir los flujos entre los enlaces miembros.

Puede utilizar campos como:
- Dirección MAC de origen y destino.
- Dirección IP de origen y destino.
- Puertos TCP o UDP, según la plataforma.

El balanceo no garantiza una distribución perfectamente uniforme.

Una conexión individual normalmente utiliza un enlace miembro, mientras que diferentes flujos pueden distribuirse entre varios enlaces.

## 8. Relación con STP

Spanning Tree Protocol (STP) evita bucles de capa 2.

Cuando EtherChannel está correctamente formado, STP considera el Port-Channel como un único enlace lógico.

Esto evita que STP trate cada enlace físico miembro como un camino independiente.

## 9. Tolerancia ante fallos

Si uno de los enlaces físicos falla y los demás permanecen operativos:

- El Port-Channel puede continuar funcionando.
- La capacidad agregada disminuye.
- Los enlaces restantes pueden continuar transportando tráfico.

Ejemplo:

Cuatro enlaces de 1 Gbps proporcionan hasta 4 Gbps agregados.

Si falla uno, quedan tres enlaces y hasta 3 Gbps de capacidad agregada teórica.

## 10. Verificación y troubleshooting

Comandos principales:

```cisco
show etherchannel summary
show interfaces port-channel 1
show lacp neighbor
show spanning-tree
show interfaces trunk
show interfaces status
show running-config
```

### Interpretación de show etherchannel summary

El indicador `P` señala que el puerto está integrado en el Port-Channel.

Otros estados pueden indicar que el puerto está independiente, suspendido o no está operativo.

### Problemas frecuentes

- Modos de negociación incompatibles.
- Diferencias de velocidad o dúplex.
- Configuración trunk o VLAN incompatible.
- Problemas físicos.
- Configuración incorrecta del grupo.
- Puertos suspendidos.

## 11. Conclusión

EtherChannel permite agrupar enlaces físicos en una interfaz lógica para aumentar la capacidad agregada y mejorar la disponibilidad de las conexiones entre switches.

Su funcionamiento correcto depende de la compatibilidad de los puertos, la negociación, el balanceo de carga y la integración con STP.

## 12. Estado del aprendizaje

- [x] Fundamentos de EtherChannel.
- [x] Protocolos LACP y PAgP.
- [x] Modos de negociación.
- [x] Requisitos de configuración.
- [x] Balanceo de carga.
- [x] Relación con STP.
- [x] Tolerancia ante fallos.
- [x] Comandos de verificación.
- [ ] Laboratorio práctico en Cisco Packet Tracer.
- [ ] Evidencias del laboratorio.

