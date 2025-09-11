---
layout: post
title: "El rol del arquitecto y desarrollador: Una guía práctica para la colaboración"
date: 2024-08-30 06:07:00 -0600
categories: [Desarrollo de software]
tags: [Fundamentos de arquitectura de software]
meta_description: Aprende a diferenciar la arquitectura del diseño de software. Conoce las responsabilidades del arquitecto y del desarrollador y cómo colaborar para construir sistemas sólidos.
description: En el desarrollo de software, es crucial entender la distinción entre *rquitectura de software y diseño de software, así como las responsabilidades de cada una.....
img: https://orion-protocol.aj-martinez.com/assets/img/arq-003.webp
---

--- 

### Arquitectura vs. Diseño de Software: Decisiones, Colaboración y Errores Comunes
En el **desarrollo de software**, es crucial entender la distinción entre **arquitectura de software** y **diseño de software**, así como las responsabilidades de cada una. Esta claridad no solo define quién toma las decisiones, sino también cómo deben colaborar los **arquitectos de software** y **desarrolladores** para construir sistemas eficientes y sostenibles.

A menudo, la línea que separa ambas disciplinas no está claramente definida. Sin embargo, podemos entender sus roles y responsabilidades en el ciclo de vida del desarrollo. Mientras la **arquitectura** establece la estructura fundamental del sistema, el **diseño** se enfoca en los detalles internos de sus componentes.

![alt text](https://orion-protocol.aj-martinez.com/assets/img/arq-003-1.webp){: width="600" }

En el gráfico anterior, la izquierda representa las decisiones de **arquitectura de software** y la parte superior derecha, las de **diseño de software**. El centro del gráfico ilustra el punto de colaboración entre ambos roles.

Para diferenciar el tipo de decisión, se aplican los siguientes criterios:
- Una decisión se considera de **arquitectura** si es de naturaleza estratégica y tiene implicaciones a largo plazo. Estas decisiones, al ser estratégicas, impactan directamente en otras partes del sistema y son difíciles de revertir sin un esfuerzo significativo.
- Una decisión se considera de **diseño** (o táctica) si no tiene correlación con otras, por lo que se la considera independiente. Son decisiones locales, fáciles de cambiar sin afectar la estructura general.

Veamos un ejemplo práctico:

**Decisión de arquitectura**: Cambiar el **estilo de arquitectura** de un **monolito** a **microservicios**. Este cambio requiere un esfuerzo masivo, ya que implica redefinir la comunicación entre servicios, la gestión de datos, el despliegue y la escalabilidad de todo el sistema. Es una decisión estratégica que impacta a la empresa a nivel técnico y operativo.

**Decisión de diseño**: Elegir una librería de *logging* (como Log4j en lugar de SLF4J) o un *framework* para la interfaz de usuario (por ejemplo, **React** en vez de **Angular**). Aunque importantes, estas decisiones son más limitadas. Si se comete un error, el costo de cambiar la librería es mucho menor que el de reestructurar la arquitectura completa.

### Los Roles del Arquitecto y el Desarrollador
Como se puede observar, los roles clave en este contexto son el **desarrollador** y el **arquitecto**. Ambos son cruciales, pero con responsabilidades distintas.

![alt text](https://orion-protocol.aj-martinez.com/assets/img/arq-003-2.webp){: width="700" }

Las principales funciones del **arquitecto de software** son:
- Determinar las características del sistema, derivadas de los requisitos de negocio.
- Definir el estilo de arquitectura que mejor se adapte a las necesidades del negocio.
- Establecer los modelos y principios que se utilizarán para asegurar un código limpio, mantenible y escalable.
- Definir la interacción entre los componentes del sistema a lo largo de su ciclo de vida.

A través de la **toma de decisiones de arquitectura**, se crean artefactos que el desarrollador debe implementar:
- **Clases**: qué clases se implementarán y cómo se estructurarán en el sistema.
- **UI (Interfaz de Usuario)**: la interfaz gráfica del sistema.
- **Código**: el desarrollo del código que hace funcional el sistema.

El desarrollador, por su parte, se enfoca en la implementación de los detalles. Se asegura de que el código cumpla con los principios y estándares definidos por la arquitectura. Su rol es transformar los artefactos de la arquitectura en un producto funcional y de calidad.

### Colaboración y Buenas Prácticas
Una colaboración efectiva entre arquitectos y desarrolladores es la clave para el éxito. El arquitecto debe comunicar claramente sus decisiones y el porqué de las mismas, mientras que el desarrollador debe proporcionar retroalimentación sobre la viabilidad y las posibles dificultades de la implementación.

Errores comunes a evitar:
- **Falta de comunicación**: Si el arquitecto no explica las decisiones estratégicas, los desarrolladores pueden tomar decisiones de diseño que no se alinean con la visión general, causando futuros problemas.
- **Decisiones unilaterales**: Un arquitecto que ignora la experiencia de los desarrolladores puede proponer una arquitectura inviable o ineficiente.
- **Líneas borrosas**: Cuando los desarrolladores toman decisiones de arquitectura sin la guía adecuada, el sistema puede volverse inconsistente y difícil de mantener a largo plazo.

Buenas prácticas para un proceso de desarrollo fluido:
- **Diagramas y documentación**: La arquitectura debe estar documentada en diagramas claros que todos los miembros del equipo puedan entender.
- **Sesiones de trabajo**: Fomentar reuniones regulares donde el arquitecto y los desarrolladores revisen el diseño, discutan desafíos y tomen decisiones conjuntamente.
- **Feedback constante**: Establecer un canal de comunicación abierto para que los desarrolladores puedan dar su opinión sobre la arquitectura y proponer mejoras.

En resumen, la distinción entre arquitectura y diseño no se trata de una jerarquía de roles, sino de una división de responsabilidades. La arquitectura de software es el plan estratégico, mientras que el diseño de software es la implementación táctica. Juntos, y a través de una sólida colaboración, construyen sistemas robustos y eficientes.


