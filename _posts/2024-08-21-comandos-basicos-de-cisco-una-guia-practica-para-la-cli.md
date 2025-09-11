---
layout: post
title: "Comandos básicos de cisco: Una guía práctica para la CLI"
date: 2024-08-21 06:21:00 -0600
categories: [Redes]
tags: [CCNA]
meta_description: Aprende los comandos esenciales para configurar routers Cisco. Guía práctica para principiantes sobre la CLI de Cisco, desde la configuración de interfaces hasta el uso de líneas de consola y VTY.
description: Dentro del software de Cisco, podemos hacer uso de diversos dispositivos como routers, switches, laptops, etc.....
img: https://orion-protocol.aj-martinez.com/assets/img/net-010.webp
---

---

### Fundamentos de Configuración en Routers Cisco: Comandos Esenciales para Principiantes
En el mundo de las redes, los dispositivos de Cisco son la base de muchas infraestructuras tecnológicas. Este post es una guía práctica con los comandos esenciales para configurar routers Cisco, ideal para quienes se inician en el **networking**. Aprenderás a navegar por la **interfaz de línea de comandos** (CLI) y a realizar las configuraciones más comunes.**

### Comandos Esenciales para la CLI de Cisco
La **interfaz de línea de comandos** (CLI) es el método principal para configurar y gestionar los equipos Cisco. Dominar estos comandos básicos te permitirá realizar las tareas más importantes.

- **enable**    
Este comando te da acceso al modo de **configuración privilegiada**, donde puedes ejecutar comandos de diagnóstico y gestión, y también acceder a otros modos de configuración.

![alt text](https://orion-protocol.aj-martinez.com/assets/img/net-010-1.webp){: width="150" }

- **?**    
El signo de interrogación ? es tu mejor aliado. Al usarlo, el sistema te muestra una lista de los comandos disponibles para el modo en el que te encuentras, junto con una breve descripción de su función. Esto es extremadamente útil para explorar las opciones y aprender de forma interactiva.

![alt text](https://orion-protocol.aj-martinez.com/assets/img/net-010-2.webp){: width="600" }

- **config terminal**   
Este comando te mueve al modo de configuración global. Desde aquí, puedes aplicar cambios que afectan a todo el dispositivo, como asignar un nombre, configurar contraseñas o establecer **protocolos de enrutamiento**.

![alt text](https://orion-protocol.aj-martinez.com/assets/img/net-010-3.webp){: width="500" }

- **hostname [nombre_del_dispositivo]**     
Un nombre descriptivo es crucial para la gestión de múltiples dispositivos en una red. Con este comando, puedes asignar un nombre a tu router, lo que facilita su identificación.

![alt text](https://orion-protocol.aj-martinez.com/assets/img/net-010-4.webp){: width="400" }

### Tipos de Conexión y Configuración de Terminales
Para administrar un router, existen diferentes métodos de conexión. Cada uno utiliza una "línea" de configuración específica.

- *line vty 0 15*    
Las Líneas de Terminal Virtual (VTY) se usan para **conexiones remotas**, como Telnet o SSH. Cisco IOS permite hasta 16 sesiones simultáneas por defecto (de 0 a 15). Si solo necesitas menos sesiones, puedes especificar un rango más pequeño, por ejemplo, line vty 0 4 para cinco sesiones.

![alt text](https://orion-protocol.aj-martinez.com/assets/img/net-010-5.webp){: width="400" }

Una vez dentro del modo de configuración de la línea, el comando ? te mostrará las opciones disponibles para asegurar la conexión, como password, login y transport input.

![alt text](https://orion-protocol.aj-martinez.com/assets/img/net-010-6.webp){: width="600" }

- **line console 0**    
La ***Línea de Consola*** (Console) es para conexiones directas usando un cable de consola desde una computadora al puerto de consola del router. Solo hay una sesión disponible (0), ya que solo se puede conectar un cable a la vez. Es la forma más segura de acceder a un dispositivo nuevo o si la red está inoperativa.

![alt text](https://orion-protocol.aj-martinez.com/assets/img/net-010-7.webp){: width="600" }

### Configuración de Interfaces y Asignación de IP
Las interfaces son los puertos físicos del router por donde fluye el tráfico de red.

- **interface g0/0/0**    
Para configurar un puerto específico, debes especificar su tipo y número. En este caso, g0/0/0 se refiere a la primera interfaz Gigabit Ethernet del router.

![alt text](https://orion-protocol.aj-martinez.com/assets/img/net-010-8.webp){: width="600" }

- **ip address 192.168.0.1 255.255.255.0**    
Una vez en el modo de configuración de la interfaz, este comando asigna una dirección IPv4 y su máscara de subred. En este ejemplo, se configura la **interfaz g0/0/0** con la dirección 192.168.0.1 y una **máscara de 24 bits** (/24).

![alt text](https://orion-protocol.aj-martinez.com/assets/img/net-010-9.webp){: width="450" }

![alt text](https://orion-protocol.aj-martinez.com/assets/img/net-010-10.webp){: width="650" }

Como se puede ver, la dirección IP ha sido asignada correctamente a la interfaz del router.

### Navegación y Gestión de la Configuración

- **end**    
Este comando te regresa directamente al modo de **configuración privilegiada** desde cualquier sub-modo (como **config-if** o **config-line**). Es más rápido que usar exit varias veces.

![alt text](https://orion-protocol.aj-martinez.com/assets/img/net-010-11.webp){: width="550" }

### Contenido Adicional: show Commands
Para verificar la configuración y el estado operativo del router, es crucial saber usar los comandos show.

- **show running-config**    
Muestra la configuración actual en la memoria RAM del dispositivo. Es útil para verificar rápidamente los cambios que has hecho.

- **show ip interface brief**    
Proporciona un resumen conciso de todas las interfaces del router, sus direcciones IP y su estado (up/down, protocol up/down). Es el comando más rápido para verificar si una interfaz está activa.

- **show version**    
Muestra información detallada sobre el hardware y el software del router, incluyendo la versión de Cisco IOS, la memoria RAM y la memoria Flash.



