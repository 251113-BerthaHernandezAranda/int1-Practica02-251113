"# int1-Practica02-251113"
---
En esta práctica aprenderemos a utilizas las herramientas Git y GitHub para el control de versiones de proyectos de desarrollo de software, aplicando principios de buenas prácticas en Documentación, Desarrollo Colaborativo y Respaldo en la Nube del Proyecto Integrador.


Elaborado por: **Bertha Hernández Aranda**
Materia: **Proyecto Integrador**
Docente: **M.T.I. Marco Antonio Ramírez Hernández**
Periodo: *Mayo - Agosto 2026*

---

## Comandos Básicos para Maquetado de la Documentación utilizando el estandar de Markdown (.md)
---
;

Markdown es el estándar utilizado ppor Git y GitHub, para estilizar (maquetar) la documentación de proyectos, lo que permite a usuarios y colaboradores del proyecto entender el contexto y operación del mismo.

### 1. Encabezados o Titulos (HEADERS)
Para poder realizar una buena documentación del proyecto debemos distribuir correctamente los contenidos, para poder delimitar o hacer énfasis (enfatizar), es decir, resaltar las secciones más importantes, podremos utilizar lo siguiente:

**EJEMPLOS**
# Encabezado de Nivel 1
## Encabezado de Nivel 2
### Encabezado de Nivel 3
#### Encabezado de Nivel 4
##### Encabezado de Nivel 5
###### Encabezado de Nivel 6
####### Encabezado de Nivel 7 *El estándar solo permite 6 niveles para títulos, a partir del séptimo serán presentado como texto plano (sin estilo)*

### 2. Separadores (SEPARATORS)

Si se desea marcar una separación visual de los contenidos podemos utilizar una linea horizontal indicando tres carácteres - continuos, en el maquetado

**EJEMPLO:**

#### Título de la sección
---
Texto después del separador

### 3. Párrafos (PARAGRAPHS)

Son utilizados para presentar grandes secciones de texto que describen detalladamente el contenido de las secciones de la documentación, detallan procesos, explican código o contexto teórico.

**EJEMPLO**

Párrafo 1: Este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1 este texto es del párrafo 1.

Párrafo 2: Este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2 este texto es del párrafo 2, el estándar de markdown distingue con un doble salto de línea de texto, si no se desea alinear, es decir, estará alineado a la izquierda por defecto.

En caso de que necesitemos alinear el párrafo a **izquierda**, **derecha**, **centrado** o **justificado**, deberemos utilizar una etiqueta ''''p'''' con la propiedad align y la dirección deseada.

<p align="left"> Párrafo alineado a la izquierda, párrafo alineado a la izquierda párrafo alineado a la izquierda párrafo alineado a la izquierda párrafo alineado a la izquierda párrafo alineado a la izquierda párrafo alineado a la izquierda párrafo alineado a la izquierda párrafo alineado a la izquierda párrafo alineado a la izquierda párrafo alineado a la izquierda párrafo alineado a la izquierda párrafo alineado a la izquierda párrafo alineado a la izquierda párrafo alineado a la izquierda párrafo alineado a la izquierda párrafo alineado a la izquierda párrafo alineado a la izquierda párrafo alineado a la izquierda párrafo alineado a la izquierda párrafo alineado a la izquierda </p>

<p align ="center"> Párrafo alineado al centro párrafo alineado al centro párrafo alineado al centro párrafo alineado al centro párrafo alineado al centro párrafo alineado al centro párrafo alineado al centro párrafo alineado al centro párrafo alineado al centro párrafo alineado al centro párrafo alineado al centro párrafo alineado al centro párrafo alineado al centro párrafo alineado al centro párrafo alineado al centro párrafo alineado al centro párrafo alineado al centro párrafo alineado al centro párrafo alineado al centro párrafo alineado al centro párrafo alineado al centro párrafo alineado al centro párrafo alineado al centro párrafo alineado al centro </p>

<p align="right"> Párrafo alineado a la derecha párrafo alineado a la derecha párrafo alineado a la derecha párrafo alineado a la derecha párrafo alineado a la derecha párrafo alineado a la derecha párrafo alineado a la derecha párrafo alineado a la derecha párrafo alineado a la derecha párrafo alineado a la derecha párrafo alineado a la derecha párrafo alineado a la derecha párrafo alineado a la derecha párrafo alineado a la derecha párrafo alineado a la derecha párrafo alineado a la derecha párrafo alineado a la derecha párrafo alineado a la derecha párrafo alineado a la derecha párrafo alineado a la derecha párrafo alineado a la derecha </p>

<p align="justify"> Párrafo con texto justificado párrafo con texto justificado párrafo con texto justificado párrafo con texto justificado párrafo con texto justificado párrafo con texto justificado párrafo con texto justificado párrafo con texto justificado párrafo con texto justificado párrafo con texto justificado párrafo con texto justificado párrafo con texto justificado párrafo con texto justificado párrafo con texto justificado párrafo con texto justificado párrafo con texto justificado párrafo con texto justificado </p>
