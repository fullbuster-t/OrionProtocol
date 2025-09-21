---
layout: post
title: "Unión de ramas en Git: El escenario de la unión automática"
date: 2025-01-22 11:37:00 -0600
categories: [Git y GitHub]
tags: [Git]
meta_description: Descubre el fast-forward merge de Git. Aprende a gestionar la unión de ramas sin conflictos y a entender el historial de commits para un mejor control de versiones.
description: En el mundo del control de versiones, la unión de ramas es una tarea común. Este post técnico te guiará a través de un escenario de unión automática o fast-forward merge en Git.....
img: /assets/img/git-021.webp
---

---

### Guía práctica: Cómo gestionar una unión automática de ramas en Git
En el mundo del **control de versiones**, la unión de ramas es una tarea común. Este post técnico te guiará a través de un escenario de **unión automática** o **fast-forward merge** en Git. Aprenderás a crear nuevas ramas, a realizar commits en diferentes líneas de tiempo y a entender visualmente cómo Git gestiona el historial de cambios, culminando en la **unión sin conflictos**.

1. **Preparando nuestro entorno**      
    Para este post, usaremos el mismo proyecto del tutorial anterior para ejemplificar un escenario de **unión automática de ramas**.

2. **Creando y trabajando en una nueva rama**
    Normalmente, usaríamos git branch [nombre_rama] y git checkout [nombre_rama] para crear y cambiarnos a una nueva rama. Podemos simplificar este proceso en un solo comando para agilizar nuestro flujo de trabajo:

    ``` bash
    git checkout -b rama-villanos
    ```

    ![alt text](/assets/img/git-021-1.webp){: width="500" }

    Ahora que hemos creado la nueva rama y nos encontramos en ella, procederemos a modificar el archivo villanos.md y a realizar un commit de los cambios.
    ![alt text](/assets/img/git-021-2.webp){: width="350" }

    ![alt text](/assets/img/git-021-3.webp){: width="600" }

    A continuación, haremos una nueva modificación en el mismo archivo y crearemos otro commit para registrar el cambio.
    ![alt text](/assets/img/git-021-4.webp){: width="350" }

    ![alt text](/assets/img/git-021-5.webp){: width="600" }

3. **Entendiendo el historial de commits**     
    Hasta este punto, podemos consultar el **historial de commits** con git log para visualizar el estado actual de cada rama del proyecto.

    ``` bash
    git log --all --decorate --oneline --graph
    ```

    ![alt text](/assets/img/git-021-6.webp){: width="650" }

4. **Cambiando a la rama master y haciendo una modificación**      
    Ahora, nos moveremos de nuevo a la rama principal, master, para hacer una nueva modificación en un archivo diferente, heroes.md.

    ``` bash
    git checkout master
    ```

    ![alt text](/assets/img/git-021-7.webp){: width="500" }

    Eliminamos a Daredevil del archivo heroes.md y registramos el cambio con un nuevo commit.
    ![alt text](/assets/img/git-021-8.webp){: width="350" }

    ![alt text](/assets/img/git-021-9.webp){: width="350" }

    ![alt text](/assets/img/git-021-10.webp){: width="500" }

    Al volver a consultar el historial con git log, veremos algo nuevo en el estado de nuestras ramas. Podemos observar que Git ha detectado una **bifurcación**, mostrando que se han realizado commits en dos ramas diferentes (master y rama-villanos) a partir de un commit común.

    ![alt text](/assets/img/git-021-11.webp){: width="600" }

5. **La unión automática o fast-forward merge**     
    Una vez que nos preparamos para la **unificación de las ramas**, se generará un nuevo escenario: la **unión automática**. Este tipo de merge ocurre cuando una de las ramas, en este caso master, no ha tenido nuevos commits desde que se creó la otra rama. Básicamente, la rama que se va a unir (master) está "adelante" de la rama que se va a fusionar. En lugar de crear un nuevo commit, Git simplemente avanza el puntero de la rama master al último commit de la rama rama-villanos.

    Para realizar la unión, ejecutamos el siguiente comando:

    ``` bash
    git merge rama-villanos
    ```

    ![alt text](/assets/img/git-021-12.webp){: width="500" }

    Al ejecutar el comando, Git nos informará que se ha producido un **Fast-forward merge**. Esto significa que no ha sido necesario crear un nuevo commit de merge ya que no había conflictos que resolver.

    ![alt text](/assets/img/git-021-13.webp){: width="500" }

    ![alt text](/assets/img/git-021-14.webp){: width="500" }

    Finalmente, al ejecutar de nuevo git log, podemos observar el resultado: la rama master ha "**absorbido**" los commits de la rama rama-villanos. En este caso, el historial muestra la separación de las ramas (una en línea roja y otra en verde) y cómo al final se unen y terminan en la rama principal master.

    ![alt text](/assets/img/git-021-15.webp){: width="600" }



Entender el comportamiento de Git frente a los diferentes escenarios de unión nos da un mayor control de versiones en nuestros proyectos. Una unión automática es el escenario más simple y limpio, ya que no requiere la intervención del usuario para resolver conflictos. En futuros posts, exploraremos escenarios más complejos como los conflictos y cómo resolverlos.





