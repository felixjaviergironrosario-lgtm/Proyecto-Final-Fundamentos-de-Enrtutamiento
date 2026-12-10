# Documentación de Configuración de Red

---

## 1. Resumen de la Topología

La red se divide en dos zonas principales que se conectan hacia un router central de servicios  y salen hacia Internet a través del router ISP:

* **Lado Izquierdo (Redundancia y Router-on-a-Stick):** Formada por los switches `SW1` y `SW2` conectados en redundancia hacia los routers `R1` y `R2`.
* **lado Derech0 (Núcleo Multicapa y Red Inalámbrica):** Formada por el switch multicapa `SMC1`, el switch de acceso `SW3` y el switch inalámbrico `SW4` (donde se conectan el WLC y los Access Points).
* **Núcleo Central y Salida:** El router `R3-DHCP` centraliza la entrega de direcciones IP (DHCP) y conecta ambas zonas con el router `ISP` y los servicios externos.

---

## 2. Segmentación por VLANs

### Zona de R1 y R2 (SW1 y SW2)
* **VLAN 300 (Docentes-Estudiantes):** Red `6.10.64.0/21`
* **VLAN 500 (Academicos):** Red `6.10.75.32/27`
* **VLAN 999 (Admin-Nativa):** Usada para el tráfico troncal nativo y para aislar puertos que no se utilizan.

### Zona de SMC1, SW3 y SW4
* **VLAN 2 (Servidores):** Red `6.10.74.128/25` (alberga los servidores MAIL, DNS-WEB_INTRANET y FTP con IP fija).
* **VLAN 3 (Empleados):** Red `6.10.74.0/25`
* **VLAN 4 (Finanzas):** Red `6.10.75.0/27`
* **VLAN 5 (TI):** Red `6.10.75.64/27`
* **VLAN 6 (WIFI):** Red `6.10.72.0/23` (red inalámbrica para WLC, APs y laptops).
* **VLAN 7 (Nativa):** VLAN nativa para los enlaces troncales de esta zona.

---

## 3. Configuración por Dispositivo

### Switches de Acceso y Distribución (SW1 y SW2)
* **Enlaces Troncales y EtherChannel:** Se agrupan dos puertos físicos en un enlace lógico (`Port-channel 1` usando LACP) entre `SW1` y `SW2` para sumar ancho de banda y dar respaldo. También tienen enlaces troncales hacia `R1` y `R2` usando la VLAN 999 como nativa.
* **Puente Raíz (Spanning Tree):** `SW2` tiene prioridad `4096` para ser el puente raíz principal y evitar bucles en la red.
* **Puertos de Acceso:** Se asignan los puertos de usuarios a las VLANs 300 y 500.

### Switch de Acceso de Usuarios y Servidores (SW3)
* **EtherChannel 2:** Se conecta con doble enlace LACP hacia `SMC1` transportando las VLANs 2 a la 7.
* **Asignación de Puertos:** Distribuye los puertos físicos en modo acceso hacia las VLANs 2 (Servidores), 3 (Empleados), 4 (Finanzas), 5 (TI) y 6 (WIFI).

### Switch Inalámbrico (SW4)
* **Enlace hacia el Núcleo:** Se conecta por troncal hacia `SMC1` permitiendo únicamente la VLAN 6 (WIFI) y la VLAN 7 (Nativa).
* **Conexión de Equipos WIFI:** Conecta en modo acceso al controlador inalámbrico (WLC) y a los puntos de acceso (`AP-BIBLIOTECA` y `AP-LOBBY`) dentro de la VLAN 6.

### Switch Multicapa (SMC1)
* **Conmutación Capa 2:** Gestiona las VLANs 2 a la 7 y mantiene los enlaces troncales hacia `SW3` (EtherChannel 2) y `SW4`.
* **Enrutamiento Capa 3:** Tiene activo `ip routing` y funciona como puerta de enlace (gateway) para las VLANs 2, 3, 4, 5 y 6 mediante interfaces virtuales (SVI).
* **Reenvío DHCP:** Usa `ip helper-address` para enviar las solicitudes de IP de los clientes hacia el router `R3-DHCP`.
* **Acceso Remoto Seguro:** Configurado con **SSH versión 2** mediante dominio local (`itla.local`) y usuarios locales cifrados (`Admin` y `20260610`).

### Routers de Redundancia (R1 y R2)
* **Router-on-a-Stick:** Usan subinterfaces (`0.300` y `0.500`) para enrutar el tráfico de las VLANs de la zona izquierda.
* **Alta Disponibilidad (HSRP):** Ambos routers comparten una IP virtual de gateway (`6.10.64.1` para VLAN 300 y `6.10.75.33` para VLAN 500). `R2` tiene prioridad `110` para actuar como router principal y `R1` queda en respaldo con prioridad `100`.
* **Reenvío DHCP y Rutas:** Reenvían peticiones DHCP a `R3-DHCP` y mantienen una ruta por defecto hacia él.

### Router Central y Servidor DHCP (R3-DHCP)
* **Interconexión Central:** Une mediante enlaces punto a punto a `R1`, `R2`, `SMC1` y al router `ISP`.
* **Servidor DHCP:** Administra los pools de direcciones para Empleados, Finanzas, TI, WIFI (incluyendo la `option 43` para que los APs encuentren al WLC en la IP `6.10.72.2`), Docentes y Académicos, excluyendo las direcciones reservadas para gateways y servidores.
* **Enrutamiento Estático:** Dirige el tráfico de las VLANs 300 y 500 preferentemente por `R2` (con ruta de respaldo por `R1`), envía las redes internas hacia `SMC1` y manda todo el tráfico externo hacia el `ISP`.

### Router de Internet (ISP)
* **Salida Externa:** Conecta `R3-DHCP` con la red del servidor externo (`8.8.8.0/24`) y mantiene una ruta de regreso hacia toda la red interna `6.10.0.0/16`.

---

## 4. Medidas de Seguridad Aplicadas en los Switches

* **Apagado de Puertos Sin Uso:** Todos los puertos libres están apagados (`shutdown`) y aislados en la VLAN 999.
* **Seguridad de Puerto (Port-Security):** Limita a un máximo de 2 direcciones MAC por puerto de acceso activo, aprende las direcciones automáticamente (`sticky`) y apaga el puerto si ocurre una violación.
* **Protección de Spanning Tree:** Se activa `PortFast` y `BPDU Guard` en puertos finales para acelerar la conexión de PCs y bloquear switches no autorizados. En `SW2` se usa `Root Guard` para proteger su rol de puente raíz.
* **Control de Troncales:** Se desactiva la negociación automática (`nonegotiate`) en enlaces troncales para evitar ataques de salto de VLAN.
* **DHCP Snooping y DAI:** Se bloquean servidores DHCP falsos y suplantación ARP (`Dynamic ARP Inspection`) confiando únicamente en los puertos troncales autorizados de `SW1`, `SW2`, `SW4` y `SMC1`. En `SW3` se omite para evitar bloqueos de tráfico ARP en los clientes finales.

---

