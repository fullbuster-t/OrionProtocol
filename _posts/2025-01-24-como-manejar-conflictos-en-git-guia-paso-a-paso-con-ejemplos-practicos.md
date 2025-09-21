---
layout: post
title: "Cómo manejar conflictos en git: Guía paso a paso con ejemplos prácticos"
date: 2025-01-24 11:37:00 -0600
categories: [Git y GitHub]
tags: [Git]
meta_description: Aprende a resolver conflictos en Git de manera rápida y efectiva. Esta guía práctica te enseña a identificar y solucionar problemas de merge con ejemplos detallados.
description: Los conflictos en Git son situaciones que ocurren cuando Git no puede fusionar automáticamente los cambios de dos ramas.....
img: /assets/img/git-022.webp
---

---

### Cómo resolver conflictos en Git: Guía práctica para desarrolladores
Los **conflictos en Git** son situaciones que ocurren cuando Git no puede fusionar automáticamente los cambios de dos ramas. Esto sucede cuando hay modificaciones en la misma línea de código o en el mismo archivo, obligando a Git a detener el proceso y a solicitar nuestra intervención para resolver dicho conflicto.

### ¿Por qué ocurren los conflictos?
Los conflictos surgen principalmente por dos razones:

- Un compañero de equipo modificó la misma línea de código que nosotros.
- Nosotros mismos hicimos cambios en el mismo archivo y en las mismas líneas en dos ramas diferentes.

Git nos ayuda a gestionar estos escenarios, pero es fundamental saber cómo tomar el control cuando el proceso automático de **fusión** falla.

### Escenario práctico: creando un conflicto de merge
Para entender cómo solucionar un conflicto de **merge**, vamos a replicar el problema. Sigue estos pasos para crear un escenario de conflicto y practicar su resolución:

1. **Crear una nueva rama**:      
    Comenzaremos creando una nueva rama llamada rama-conflicto.

    ``` bash
    git checkout -b rama-conflicto
    ```

    ![alt text](/assets/img/git-022-1.webp){: width="550" }

2. **Hacer cambios en la nueva rama**:      
    Ahora, modifica el archivo misiones.md en la **rama rama-conflicto** y guarda los cambios.

    ![alt text](/assets/img/git-022-2.webp){: width="500" }

    Realiza el commit de estos cambios.

    ![alt text](/assets/img/git-022-3.webp){: width="700" }

3. **Hacer cambios en la rama master**:      
    Vuelve a la **rama principal** (master) y haz un cambio en la misma línea del archivo misiones.md que modificaste anteriormente.

    ``` bash 
    git checkout master
    ```

    ![alt text](/assets/img/git-022-4.webp){: width="450" }

    Guarda el archivo.

    ![alt text](/assets/img/git-022-5.webp){: width="550" }

    Realiza el commit de esta nueva modificación.

    ![alt text](/assets/img/git-022-6.webp){: width="550" }

### Resolviendo el conflicto de merge
Ahora que hemos modificado el mismo archivo en dos ramas distintas, al intentar unirlas, Git nos mostrará un conflicto. El proceso de **unificación de ramas**, conocido como **merge**, no se completará automáticamente.

1. **Intentar la fusión**:    
    Desde la rama master, ejecuta el comando git merge para intentar unir rama-conflicto.

    ``` bash
    git merge rama-conflicto
    ```

    ![alt text](/assets/img/git-022-7.webp){: width="550" }

    Como se esperaba, Git detiene el proceso y nos avisa del conflicto.

2. **Identificar y editar los cambios**:    
    Si regresas a tu editor de código (como VS Code), verás que el archivo misiones.md ahora tiene marcadores especiales que indican las áreas del conflicto.

    ![alt text](/assets/img/git-022-8.webp){: width="600" }

    Estos marcadores te muestran los cambios de ambas ramas:

    - **<<<<<<< HEAD**: Indica el inicio de los cambios de la rama actual (master).
    - **=======**: Separa los cambios de la rama actual de los de la rama que quieres fusionar.
    - **>>>>>>> rama-conflicto**: Indica el final de los cambios de la otra rama (rama-conflicto).

3. **Solucionar el problema manualmente**:     
    Para solucionar el conflicto, debes editar el archivo manualmente y decidir con qué cambios te quieres quedar. Puedes:

    - Mantener solo los cambios de master.
    - Mantener solo los cambios de rama-conflicto.
    - Combinar ambas versiones.
    - Crear una versión completamente nueva.

    Una vez que hayas editado el contenido y eliminado los marcadores de conflicto, guarda el archivo.

    ![alt text](/assets/img/git-022-9.webp){: width="500" }

4. **Finalizar la fusión**:    
    Después de guardar los cambios, el conflicto de Git ya está resuelto. Ahora solo queda indicar a Git que el problema ha sido solucionado. Para ello, añade el archivo al staging area y realiza un nuevo commit.

    ``` bash
    git commit -am "Unión de ramas con conflicto solucionado"
    ```

    ![alt text](/assets/img/git-022-10.webp){: width="700" }

    Con este commit, la **fusión** queda registrada en el historial del proyecto.

### Limpieza de ramas
Una vez que la fusión se ha completado con éxito, ya no necesitas la rama que causó el conflicto. Es una buena práctica eliminar las ramas que ya no son necesarias para mantener tu repositorio limpio y organizado.

``` bash
git branch -d rama-conflicto
```

![alt text](/assets/img/git-022-11.webp){: width="500" }

Al dominar esta técnica, podrás resolver conflictos de Git con confianza y mantener un flujo de trabajo fluido en cualquier proyecto.





