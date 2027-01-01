<!-- # Con Criterio Lingüístico

**Asistente inteligente para mejorar la escritura, enriquecer el vocabulario y comprender el lenguaje.**

Proyecto enfocado en la corrección y mejora de palabras, frases y expresiones cotidianas mediante inteligencia artificial. Más allá de corregir errores ortográficos y gramaticales, busca ayudar al usuario a comprender por qué se utilizan determinadas palabras, cómo influye su orden en el significado y qué alternativas existen para expresar una misma idea.

La plataforma pretende enriquecer el léxico del usuario mediante sinónimos contextualizados, explicaciones lingüísticas, recomendaciones de redacción y sugerencias de expresiones más precisas. Su objetivo es convertir cada consulta en una oportunidad de aprendizaje, permitiendo que las personas mejoren su forma de escribir, amplíen su vocabulario y desarrollen progresivamente su propio criterio lingüístico.


- Mejora tus preposiciones


enfasis en musica, matematicas, proximanete...


Recuerda la ultima frase, recuerda la ultima palabra, (Complementarlo con iA, por ejemplo: algun enfoque, algun consejo, algun patron, mejores formas de mejorar la memoria por refuerzo. esto puede ser parte del proyecto o un proyecto aparte. 


---  -->

<!-- Nueva idea: ingresas algo y te devuelve una respuesta. quiero hacer x cosa. Procesando...: te has saltado todas estas etapas, debes considerar estos temas, conceptos, etc. -->

# Acribia

**Sistema de análisis de ideas y detección de omisiones.**

Acribia es un proyecto que busca analizar ideas, problemas y procedimientos para identificar elementos que podrían faltar en su planteamiento.

La idea es que el sistema no se limite a responder lo que el usuario pregunta, sino que también examine su planteamiento y advierta sobre aspectos que posiblemente no está considerando: etapas pendientes, requisitos, conocimientos previos, dependencias o posibles contradicciones.

Por ejemplo, si un usuario plantea que quiere desarrollar una aplicación web, Acribia podría analizar su propuesta y señalar que todavía necesita definir los usuarios, los requisitos, la estructura de datos, la arquitectura y las medidas de seguridad.

El objetivo es ayudar a construir planteamientos más completos y orientar al usuario sobre qué debería considerar antes de continuar.

---

## Problema que busca resolver

Al desarrollar una idea o intentar resolver un problema, es común pasar por alto ciertos aspectos que pueden afectar el resultado.

En ocasiones, el problema no está en la solución elegida, sino en que el planteamiento inicial está incompleto o no considera todos los elementos necesarios.

Acribia busca abordar esta situación mediante un análisis que permita reconocer posibles omisiones y comprender su importancia.

## Objetivo

Desarrollar un sistema capaz de examinar los planteamientos del usuario, identificar aspectos que podrían faltar y entregar observaciones que ayuden a mejorar su desarrollo.

## ¿Cómo funcionaría?

El usuario introduce una idea, objetivo o problema. A partir de esa información, el sistema realiza un análisis y presenta los elementos que deberían revisarse.

**Ejemplo:**

**Entrada del usuario:**

> Quiero desarrollar una aplicación web para administrar una empresa.

**Posibles observaciones de Acribia:**

- No se han definido los tipos de usuarios ni sus permisos.
- No se han identificado los requisitos funcionales.
- Falta determinar qué información almacenará el sistema.
- No se ha considerado la seguridad de los datos.
- No existe una planificación de las etapas de desarrollo.

Además de identificar estos puntos, el sistema debería explicar por qué son importantes y cuáles conviene resolver primero.

## Funcionalidades previstas

- **Detección de omisiones:** identificar elementos, requisitos o etapas que podrían faltar.
- **Análisis de coherencia:** reconocer contradicciones e inconsistencias en el planteamiento.
- **Identificación de dependencias:** determinar qué conocimientos o actividades deben abordarse previamente.
- **Orientación:** proponer próximos pasos según el contexto del problema.
- **Explicación de observaciones:** justificar por qué un aspecto debería considerarse.
- **Análisis contextual:** adaptar los criterios de evaluación al tipo de problema que se está examinando.

## Flujo de análisis

El siguiente diagrama representa el funcionamiento que se busca desarrollar. Es una propuesta conceptual y puede cambiar durante la implementación.

```mermaid
%%{init: {
  "theme": "base",
  "themeVariables": {
    "fontSize": "11px"
  },
  "flowchart": {
    "nodeSpacing": 25,
    "rankSpacing": 25,
    "curve": "linear",
    "padding": 5
  }
}}%%
flowchart TD
    A([Usuario]) --> B[Introduce una idea o problema]
    B --> C[Interpretación del planteamiento]
    C --> D[Clasificación del contexto]
    D --> E{¿Información suficiente?}

    E -->|No| F[Solicitar información adicional]
    F --> B

    E -->|Sí| G[Análisis del planteamiento]

    G --> H[Detección de omisiones]
    G --> I[Análisis de coherencia]
    G --> J[Identificación de dependencias]

    H --> K[Motor de evaluación]
    I --> K
    J --> K

    K --> L[Generación de observaciones]
    L --> M[Justificación y recomendaciones]
    M --> N[Presentación de resultados]
    N --> O([Usuario revisa su planteamiento])
```

## Investigación tecnológica

El desarrollo contempla investigar distintas herramientas y enfoques que permitan construir el sistema.

### Inteligencia artificial

Se considera utilizar modelos de lenguaje para interpretar las entradas, reconocer el contexto y generar explicaciones. Entre las herramientas que se evaluarán se encuentra Ollama, para ejecutar modelos localmente.

### Motor de evaluación

Una parte importante del proyecto será desarrollar mecanismos propios para evaluar los planteamientos. Esto podría incluir reglas, criterios, estructuras de conocimiento y algoritmos que permitan identificar elementos faltantes.

### Métodos computacionales

Se investigará la aplicación de diferentes métodos según las necesidades del sistema:

- **Teoría de grafos:** representar relaciones y dependencias entre actividades o conceptos.
- **Lógica formal:** analizar relaciones y posibles contradicciones.
- **Probabilidad:** trabajar con incertidumbre en las evaluaciones.
- **Algoritmos de priorización:** ordenar las observaciones según su importancia.

### Modelos especializados

A futuro se podría investigar el entrenamiento o adaptación de modelos propios para tareas específicas, como clasificar omisiones o reconocer patrones en determinados tipos de problemas.

## Áreas de aplicación

Aunque el desarrollo inicial deberá centrarse en un ámbito concreto, la propuesta podría extenderse a otras áreas:

- Programación e ingeniería de software.
- Matemáticas y razonamiento lógico.
- Educación y aprendizaje.
- Música y teoría musical.
- Administración y gestión.
- Planificación y resolución de problemas.

## Proyección futura

Se busca que Acribia pueda ampliar sus capacidades mediante criterios de evaluación especializados, bases de conocimiento y modelos adaptados a diferentes disciplinas.

También se contempla investigar mecanismos que permitan considerar el historial de interacciones y las dificultades identificadas durante el uso del sistema.

Estas posibilidades dependerán de los resultados obtenidos durante las primeras etapas de desarrollo.

---

## Estado del proyecto

**Etapa actual:** conceptualización e investigación.

El alcance, las funcionalidades y las tecnologías todavía se encuentran en evaluación. Las características descritas representan objetivos de desarrollo y no funcionalidades necesariamente implementadas.

## Principio del proyecto

Acribia busca que una idea no se evalúe únicamente por lo que contiene, sino también por aquello que podría estar faltando.

Criterium no busca únicamente proporcionar respuestas. Busca identificar qué falta, explicar por qué importa y ayudar al usuario a comprender qué debería considerar antes de continuar.
