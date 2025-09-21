---
layout: post
title: "Cómo crear un repositorio de prueba para practicar comandos de git"
date: 2025-01-06 11:37:00 -0600
categories: [Git y GitHub]
tags: [Git]
meta_description: Aprende a preparar un repositorio de prueba para Git. Desde la inicialización y el git add hasta el primer commit, esta guía te prepara para dominar el control de versiones.
description: En el vasto universo del desarrollo de software, Git se erige como una de las herramientas más poderosas y versátiles.....
img: /assets/img/git-014.webp
---

---

### Preparando el terreno: Creando un repositorio de prueba para Git
En el vasto universo del desarrollo de software, Git se erige como una de las herramientas más poderosas y versátiles. Antes de sumergirnos en conceptos avanzados como los **viajes en el tiempo** a través de **git checkout** o la **fusión de ramas**, es crucial tener un entorno de trabajo sólido. Este post te guiará paso a paso en la creación y preparación de un repositorio de prueba, que usaremos para practicar los comandos clave de Git. Al final de este tutorial, tendrás un proyecto listo para manipular su historial y entender su funcionamiento a fondo.

1. **Configuración del proyecto de prueba**     
Para esta práctica, utilizaremos una carpeta con varios archivos que nos servirán para ejecutar nuestros comandos de Git.

    **Paso 1: Descarga del proyecto**    
    Descarga el archivo comprimido del proyecto desde el siguiente enlace:    
    <a href="https://drive.google.com/file/d/1HwMFdhMIurrfpOQbrwm-8ZhBwCeygpEf/view?usp=sharing" target="_blank"><strong>Descarga del proyecto</strong></a>

    **Paso 2: Acceso desde la terminal**    
    Una vez descargado y descomprimido, accede a la carpeta desde tu terminal de Git (git bash en Windows, terminal regular en macOS/Linux) usando el comando cd. Reemplaza [ruta_de_la_carpeta] con la ubicación de tu proyecto.   

    ``` bash
    cd [ruta_de_la_carpeta]
    ```

    Una vez que la terminal esté apuntando a la carpeta de tu proyecto, ya estamos listos para continuar. Es vital seguir estos pasos al pie de la letra para evitar errores en las prácticas futuras.

2. **Inicializar el repositorio e iniciar el seguimiento de archivos**     
Lo primero es convertir nuestra carpeta de proyecto en un repositorio de Git. Esto permite que Git comience a **rastrear** los cambios en los archivos.

    1. **Inicializar el repositorio**    
        Para inicializar Git en tu carpeta, ejecuta el siguiente comando:

        ``` bash
        git init
        ```

        ![alt text](/assets/img/git-014-1.webp){: width="700" }

        Este comando crea una carpeta oculta llamada .git dentro de tu proyecto, que contiene todo lo necesario para que Git funcione.

    2. **Añadir archivos al área de preparación**    
        Ahora, debemos añadir los archivos al **staging area** (área de preparación). En este ejemplo, lo haremos de uno en uno para entender mejor el proceso.

        ![alt text](/assets/img/git-014-2.webp){: width="300" }

        Primero, añadimos el archivo `README.md`:

        ``` bash
        git add README.md
        ```

        ![alt text](/assets/img/git-014-3.webp){: width="600" }

        Luego, el archivo `misiones.md`:

        ``` bash
        git add misiones.md
        ```

        ![alt text](/assets/img/git-014-4.webp){: width="650" }

        Seguimos con `heroes.md`:

        ``` bash
        git add heroes.md
        ```

        ![alt text](/assets/img/git-014-5.webp){: width="650" }

        Después, `ciudades.md`:

        ``` bash
        git add ciudades.md
        ```

        ![alt text](/assets/img/git-014-6.webp){: width="700" }

        Finalmente, añadimos la carpeta historia completa, que contiene los archivos `batman.md` y `superman.md`:

        ``` bash
        git add historia/
        ```

        ![alt text](/assets/img/git-014-7.webp){: width="700" }

3. **Corrigiendo el mensaje**  

    1. **Realizar modificaciones en el commit inicial**   
        Cuando ya se encuentren los cambios dentro del commit haremos como práctica la modificación de nuestro mensaje meidante el uso de comando git **commit --amend**.
        
        ``` bash
        git commit --amend
        ```

        Al ejecutar git commit --amend, Git abrirá tu editor de texto predeterminado (como VS Code o Vim) para que puedas modificar el mensaje.

        ![alt text](/assets/img/git-014-8.webp){: width="600" }

        ![alt text](/assets/img/git-014-9.webp){: width="500" }

    2. **Verificar el historial de commits**
    
        Para asegurarte de que los commits y los cambios se han registrado correctamente, puedes usar el comando **git log**.

        ``` bash
        git lg
        ```

        ![alt text](/assets/img/git-014-10.webp){: width="700" }
        
        Esto mostrará un historial con los commits que has realizado.
    
4. **Realizando las primeras modificaciones**     
Con el repositorio ya inicializado y con un primer commit, podemos empezar a trabajar en él y a registrar nuevos cambios.

    1. **Modificar archivos**    
        Abre los archivos `README.md` y `heroes.md` y realiza cualquier modificación que desees. Esto simula el trabajo habitual de un desarrollador.

        ![alt text](/assets/img/git-014-11.webp){: width="350" }

    2. **Registrar un nuevo commit**    
        Después de modificar los archivos, solo queremos registrar los cambios del archivo `heroes.md`. Para ello, lo añadimos de nuevo al área de preparación y hacemos un commit.

        ``` bash
        git commit -am "Heroes.md: Agregamos a Linterna Verde"
        ```

        ![alt text](/assets/img/git-014-12.webp){: width="650" }

        Con este commit, hemos capturado la primera modificación sobre el archivo de héroes, creando una nueva **instantánea** en el **historial** de nuestro proyecto.

5. **Próximos pasos**     
Hemos dado nuestros primeros pasos con Git, creando un repositorio, añadiendo archivos, y realizando commits. En futuros posts, exploraremos conceptos más avanzados como **ramas** (branches), **viajes en el tiempo con git** checkout, y la **gestión de conflictos**. Estas bases son esenciales para trabajar en proyectos de desarrollo más grandes y complejos.

¡No te pierdas la continuación de esta serie para dominar el control de versiones con Git!




