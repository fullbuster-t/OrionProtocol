---
layout: post
title: "Guía rápida para renombrar la rama 'master' a 'main' en Git."
date: 2024-08-14 09:20:00 -0600
categories: [Git y GitHub]
tags: [Git]
meta_description: Aprende a cambiar el nombre de la rama principal de Git de 'master' a 'main' con comandos sencillos. Guía para repositorios locales y configuración global.
description: Git es una herramienta fundamental para el control de versiones, y su estructura se basa en el concepto de ramas.....
img: https://orion-protocol.aj-martinez.com/assets/img/git-006.webp
---

---

### Cambiar el nombre de la rama principal de Git: de 'master' a 'main'
Git es una herramienta fundamental para el **control de versiones**, y su estructura se basa en el concepto de ramas. Una **rama** es un entorno de trabajo aislado dentro de un repositorio, lo que permite a los desarrolladores trabajar en nuevas características o correcciones sin alterar la versión principal del proyecto. Por convención, la rama principal suele llamarse **master**, aunque actualmente se prefiere el nombre main por su neutralidad y estandarización en la industria tecnológica.
Este post te guiará a través de los comandos esenciales para renombrar la rama principal de Git, tanto en un repositorio local como a nivel global.

1. **¿Por qué cambiar de master a main?**    
    Históricamente, el nombre master se usaba como rama principal por defecto en Git. Sin embargo, en un esfuerzo por promover un lenguaje más inclusivo en la comunidad de desarrollo, plataformas como **GitHub**, **GitLab** y **Bitbucket** han adoptado main como el nombre predeterminado para las nuevas ramas principales. Al estandarizarte a main, te alineas con las mejores prácticas y facilitas la colaboración en proyectos modernos.

2. **Renombrar la rama principal en un repositorio local**    
    Antes de hacer cualquier cambio, puedes verificar la rama en la que te encuentras usando el siguiente comando:

    ``` bash
    git branch
    ```

    ![alt text](https://orion-protocol.aj-martinez.com/assets/img/git-006-1.webp){: width="700" }

    Este comando listará todas las ramas de tu repositorio y marcará la rama activa.

    Para renombrar la rama master a main en tu repositorio local, utiliza el siguiente comando:

    ``` bash
    git branch -m master main
    ```

    ![alt text](https://orion-protocol.aj-martinez.com/assets/img/git-006-2.webp){: width="700" }

    > Nota: Este cambio solo afecta al repositorio local actual. Los cambios no se reflejan en el repositorio remoto hasta que los subas.

3. **Sincronizar el cambio de nombre con el repositorio remoto**    
    Después de renombrar la rama local, es crucial notificar al repositorio remoto del cambio. Primero, sube la nueva rama main al origen y luego elimina la antigua rama master para evitar conflictos.

    - Sube la nueva rama main al servidor:
        
        ``` bash
        git push -u origin main
        ```

        - **git push**: Sube los cambios al repositorio remoto.
        - **u origin main**: Establece main como la rama de seguimiento (upstream) para que los futuros git push y git pull sean más sencillos.

    - Elimina la rama master del servidor:

        ``` bash
        git push origin --delete master
        ```

        - **git push origin**: Envía la solicitud al repositorio remoto.
        - **--delete master**: Borra la rama master.

4. **Configuración global para nuevos repositorios**    
    Para evitar tener que renombrar la rama principal en cada nuevo proyecto, puedes configurar main como el nombre predeterminado a nivel global.

    Usa el siguiente comando para establecer main como la rama principal por defecto en todas las inicializaciones futuras de Git:

    ``` bash
    git config --global init.defaultBranch main
    ```

    Este comando crea una configuración global que indica a Git que, cada vez que ejecutes git init en un nuevo repositorio, la rama inicial se llamará automáticamente **main**, eliminando la necesidad de renombrarla manualmente.

    ![alt text](https://orion-protocol.aj-martinez.com/assets/img/git-006-3.webp){: width="700" }  

    ![alt text](https://orion-protocol.aj-martinez.com/assets/img/git-006-4.webp){: width="400" }

