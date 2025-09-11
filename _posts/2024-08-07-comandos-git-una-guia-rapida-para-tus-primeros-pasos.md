---
layout: post
title: "Comandos Git: Una guía rápida para tus primeros pasos"
date: 2024-08-07 09:07:00 -0600
categories: [Git y GitHub]
tags: [Git]
meta_description: Aprende los comandos esenciales de Git como init, status, add y commit con esta guía práctica. Un tutorial ideal para principiantes que buscan empezar con el control de versiones.
description: En el mundo de Git y GitHub, los proyectos se organizan en carpetas, aunque a estas se les denomina comúnmente repositorios.....
img: https://orion-protocol.aj-martinez.com/assets/img/git-003.webp
---

---

### Guía Práctica de Git: Comandos Esenciales para Empezar
Este post es una guía rápida y práctica para principiantes que buscan familiarizarse con los comandos esenciales de Git. Aprenderás a inicializar un repositorio, gestionar archivos y guardar los cambios con commit, todo con ejemplos directos. Si eres nuevo en el **control de versiones**, esta es una excelente introducción.

### Preparación del Entorno
Para este tutorial, utilizaremos una carpeta de ejemplo. Puedes descargarla y abrirla en tu **terminal de Git** (**Git Bash**).
1. Descarga el proyecto: Descarga el archivo .zip <a href="https://drive.google.com/file/d/1HwMFdhMIurrfpOQbrwm-8ZhBwCeygpEf/view?usp=sharing" target="_blank"><strong>aquí.</strong></a>  
2. Descomprime el archivo y navega a la carpeta usando el comando cd en la terminal.

``` bash
cd /ruta a la carpeta
```

![alt text](https://orion-protocol.aj-martinez.com/assets/img/git-003-8.webp){: width="300" }

![alt text](https://orion-protocol.aj-martinez.com/assets/img/git-003-9.webp){: width="600" }  

Una vez dentro, estamos listos para comenzar.

### Comandos de git esenciales
1. git init  
    Este comando inicializa Git en tu proyecto. Es el primer paso para convertir una carpeta común en un repositorio de Git.

    ``` bash
    git init
    ```

    ![alt text](https://orion-protocol.aj-martinez.com/assets/img/git-003-1.webp){: width="700" }

    Al ejecutarlo, Git crea una **rama principal** por defecto, que tradicionalmente se llamaba master. Actualmente, la industria prefiere usar main para evitar connotaciones negativas. Puedes configurar esto globalmente con el siguiente comando:

    ``` bash
    git config --global init.defaultBranch main
    ```

    Tras la inicialización, Git crea una carpeta oculta llamada .git en tu directorio. Esta carpeta es crucial, ya que almacena todo el **historial de versiones**, los estados y los cambios. ¡Es fundamental no borrarla!

    ![alt text](https://orion-protocol.aj-martinez.com/assets/img/git-003-2.webp){: width="300" }

2. git status  
    Este comando es tu mejor aliado. Proporciona información sobre el estado actual de tu repositorio: en qué rama te encuentras y qué archivos han sido modificados, agregados o aún no están bajo el **control de Git**.

    ![alt text](https://orion-protocol.aj-martinez.com/assets/img/git-003-3.webp){: width="700" }

    Como puedes ver en la imagen, todos los archivos están en rojo, indicando que aún no han sido "rastreados" por Git.

3. git add  

    Para que Git comience a rastrear y versionar un archivo, debes agregarlo al **"área de staging"** (zona de preparación).
    - Agregar un archivo específico:

    ``` bash
    git add nombre_del_archivo.extensión
    ```

    ![alt text](https://orion-protocol.aj-martinez.com/assets/img/git-003-4.webp){: width="700" }

    - Agregar todos los archivos nuevos y modificados:    
    Si tienes muchos archivos, agregarlos uno por uno es tedioso. Para agregar todos los cambios de golpe, usa el siguiente comando:

    ``` bash
    git add .
    ```

    ![alt text](https://orion-protocol.aj-martinez.com/assets/img/git-003-5.webp){: width="700" }

    ![alt text](https://orion-protocol.aj-martinez.com/assets/img/git-003-6.webp){: width="700" }

    Una vez agregados, si ejecutas git status de nuevo, verás que los archivos ahora están en verde, listos para ser "confirmados" o guardados.

    - Deshacer git add:    
    Si agregaste un archivo por error, puedes sacarlo del área de staging con **git reset**.

    ``` bash
    git reset nombre_del_archivo.extensión
    ```
4. git commit

    Un **commit** es como tomar una "instantánea" del estado de tu repositorio en un momento dado. Cada commit tiene un mensaje descriptivo que resume los cambios realizados.
    
    ``` bash
    git commit -m "Mensaje descriptivo de los cambios"
    ```

    *Ejemplo:*

    ``` bash
    git commit -m "Primer commit: inicializando el proyecto"
    ```

    ![alt text](https://orion-protocol.aj-martinez.com/assets/img/git-003-7.webp){: width="700" }

    Al ejecutar este comando, estás guardando de forma permanente los cambios que preparaste con git add.

Has completado tu primer ciclo de trabajo con Git: inicializar un repositorio, preparar los archivos y guardar los cambios. Estos comandos son la base para cualquier flujo de trabajo de **control de versiones**. Dominarlos te permitirá gestionar proyectos de forma más eficiente.