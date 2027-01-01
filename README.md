<!-- # Con Criterio Lingüístico

**Asistente inteligente para mejorar la escritura, enriquecer el vocabulario y comprender el lenguaje.**

Proyecto enfocado en la corrección y mejora de palabras, frases y expresiones cotidianas mediante inteligencia artificial. Más allá de corregir errores ortográficos y gramaticales, busca ayudar al usuario a comprender por qué se utilizan determinadas palabras, cómo influye su orden en el significado y qué alternativas existen para expresar una misma idea.

La plataforma pretende enriquecer el léxico del usuario mediante sinónimos contextualizados, explicaciones lingüísticas, recomendaciones de redacción y sugerencias de expresiones más precisas. Su objetivo es convertir cada consulta en una oportunidad de aprendizaje, permitiendo que las personas mejoren su forma de escribir, amplíen su vocabulario y desarrollen progresivamente su propio criterio lingüístico.


- Mejora tus preposiciones


enfasis en musica, matematicas, proximanete...


Recuerda la ultima frase, recuerda la ultima palabra, (Complementarlo con iA, por ejemplo: algun enfoque, algun consejo, algun patron, mejores formas de mejorar la memoria por refuerzo. esto puede ser parte del proyecto o un proyecto aparte. 


---  -->

<!-- Nueva idea: ingresas algo y te devuelve una respuesta. quiero hacer x cosa. Procesando...: te has saltado todas estas etapas, debes considerar estos temas, conceptos, etc. -->

# Criterium

**Sistema inteligente de análisis crítico, evaluación de ideas y detección de omisiones.**

Criterium es un proyecto orientado al análisis de ideas, problemas, objetivos y procedimientos mediante inteligencia artificial, lógica computacional y modelos de evaluación.

Su propósito es ir más allá de las respuestas convencionales generadas por los asistentes de inteligencia artificial. En lugar de limitarse a responder una consulta o proporcionar una solución, busca examinar el planteamiento del usuario para identificar aspectos que podrían haberse pasado por alto: etapas incompletas, requisitos no considerados, contradicciones, dependencias y conocimientos previos necesarios.

La plataforma pretende ayudar a las personas a construir planteamientos más completos, comprender las implicaciones de sus decisiones y desarrollar progresivamente un pensamiento más estructurado y crítico.

---

## Objetivo del proyecto

Desarrollar un sistema inteligente capaz de analizar planteamientos del usuario, identificar posibles omisiones y proporcionar observaciones fundamentadas que permitan mejorar la comprensión, planificación y resolución de problemas.

El sistema busca que cada interacción sea una oportunidad para reconocer aquello que todavía no se ha considerado, comprender por qué es importante y determinar cómo continuar.

## ¿Qué lo diferencia?

A diferencia de un asistente convencional, cuyo funcionamiento se centra principalmente en responder preguntas y generar contenido, Criterium busca evaluar la calidad y completitud del planteamiento antes de orientar al usuario.

Su enfoque se fundamenta en tres conceptos:

| Concepto | Propósito |
|---|---|
| Corrección | Identificar errores o elementos incorrectos. |
| Evaluación | Determinar el grado de coherencia y completitud de un planteamiento. |
| Análisis de omisiones | Identificar elementos importantes que no han sido considerados. |

La detección de omisiones constituye el eje central de la propuesta.

## Funcionalidades previstas

- **Detección de omisiones:** identificar etapas, requisitos o elementos que faltan en un planteamiento.
- **Análisis de coherencia:** reconocer contradicciones, inconsistencias y supuestos no fundamentados.
- **Identificación de conocimientos previos:** señalar conceptos que el usuario necesita comprender antes de avanzar.
- **Análisis de dependencias:** determinar qué actividades o conocimientos deben desarrollarse previamente.
- **Orientación progresiva:** proponer una secuencia lógica de acciones para completar un planteamiento.
- **Justificación de observaciones:** explicar por qué cada elemento identificado es importante y qué consecuencias podría tener ignorarlo.
- **Aprendizaje adaptativo:** considerar las dificultades y conocimientos del usuario para mejorar progresivamente las recomendaciones.
```mermaid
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
    N --> O([Usuario comprende qué debe considerar])
```
    
## Enfoque tecnológico

El proyecto contempla una arquitectura híbrida que combine modelos de inteligencia artificial con mecanismos propios de evaluación y análisis.

### Componentes principales

**1. Modelo de lenguaje general**

Integración de modelos disponibles mediante herramientas como Ollama, encargados de interpretar las entradas del usuario, comprender el contexto y generar explicaciones.

**2. Motor de evaluación propio**

Desarrollo de mecanismos computacionales para analizar los planteamientos mediante reglas, criterios de evaluación, lógica y estructuras de conocimiento.

**3. Modelos especializados**

Como evolución futura, se contempla desarrollar o adaptar modelos propios para tareas específicas, como la clasificación de omisiones, identificación de patrones y evaluación de planteamientos.

**4. Modelos matemáticos y computacionales**

Exploración de herramientas como teoría de grafos, lógica formal, probabilidad y algoritmos de priorización para representar dependencias, evaluar relaciones y estructurar los resultados.

## Arquitectura conceptual

El funcionamiento general de la plataforma contempla el siguiente flujo:

1. Recepción de la idea, problema u objetivo del usuario.
2. Interpretación y clasificación del planteamiento.
3. Identificación de requisitos, etapas y dependencias.
4. Evaluación de coherencia y detección de posibles omisiones.
5. Generación de observaciones y explicaciones fundamentadas.
6. Presentación de recomendaciones y siguientes pasos.

## Visión a futuro

Evolucionar hacia una plataforma multidisciplinaria capaz de analizar planteamientos de diferentes áreas del conocimiento, adaptando sus criterios de evaluación a las características de cada disciplina.

Entre las áreas de expansión consideradas se encuentran:

- Programación e ingeniería de software.
- Matemáticas y razonamiento lógico.
- Música y teoría musical.
- Educación y aprendizaje.
- Administración y gestión.
- Resolución de problemas.

También se contempla incorporar mecanismos de aprendizaje adaptativo y modelos especializados que permitan mejorar progresivamente la precisión de los análisis.

---

## Estado del proyecto

**En etapa de conceptualización y diseño.**

Las funcionalidades, modelos y componentes tecnológicos descritos representan objetivos de desarrollo y no necesariamente implementaciones existentes.

## Principio fundamental

Criterium no busca únicamente proporcionar respuestas. Busca identificar qué falta, explicar por qué importa y ayudar al usuario a comprender qué debería considerar antes de continuar.
