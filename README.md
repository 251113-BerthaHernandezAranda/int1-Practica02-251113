"# int1-Practica02-251113"
---
En esta práctica aprenderemos a utilizar las herramientas Git y GitHub para el control de versiones de proyectos de desarrollo de software, aplicando principios de buenas prácticas en Documentación, Desarrollo Colaborativo y Respaldo en la Nube del Proyecto Integrador.


Elaborado por: **Bertha Hernández Aranda**
Materia: **Proyecto Integrador**
Docente: **M.T.I. Marco Antonio Ramírez Hernández**
Periodo: *Mayo - Agosto 2026*

---

## Comandos Básicos para Maquetado de la Documentación utilizando el estandar de Markdown (.md)
---
;

Markdown es el estándar utilizado por Git y GitHub, para estilizar (maquetar) la documentación de proyectos, lo que permite a usuarios y colaboradores del proyecto entender el contexto y operación del mismo.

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

 ### 4. Enfatizado de Texto
-Texto en Negritas: Para realizar texto importante que no sea un título porque esto inicialmente esta en negrita, deberemos encerrar el texto deseado entre dobles asteriscos (**).

Ejemplo: Este texto esta en **Negrita**.

-Texto en cursiva (Itálico): Para hacer referencia a texto utilizando formato inclinado o itálico bastará con encerrar el texto deseado entre dos asteriscos simples (*).
Ejemplo: Este *texto* estará *inclinado*.

-Texto en Cursiva y Negrita: Para lograr esta estilización en la documentación basta con juntar ambas configuraciones, es decir, encerramos el texto en un triple asterisco (***)

Ejemplo: ***Este texto esta Negrita e Itálico***

-Texto Tachado: En algunas ocasiones es necesario dar formato al texto con un efecto de como es incorrecto, generalmente esta idea se transmite porque el texto esta tachado, es decir, con una línea que lo marca por la mitad. Para lograr este efecto tendremos que encerrar el texto entre una doble tilde de (~)

Ejemplo: Se dice haya no ~haiga~.

-Texto subrayado: En este tipo de formato el texto queda sobre una línea inferior para denotar su relevancia, este formato no tiene una versión rápida en el estándar de MARKDOWN, pero dada su similitud con HTML podemos utilizar las etiquetas ```<u>´´´ y ```<u>´´´.

Ejemplo: El <u> texto </u> debe estar <u> subrayado </u>.

- Texto en Super Índice: En algunas ocasiones se requiere dar formato a fórmulas estadísticas que requiere potencias entre otras aplicaciones, podemos utilizar el tag de HTML ``` <sup> ´´´ y ```</sup>´´´ para delimitar el formato.

Ejemplo: Para elevar x al cuadrado tendríamos lo siguiente: x <sup>2</sup>

- Texto en Subíndice: En el caso de Química se utilizan subíndices para representar fórmulas, para ello podemos utilizar el formato de texto con la etiqueta HTML. ```<sub> ``` y ```</sub>```.

Ejemplo: La fórmula del Agua es: H <sub>2</sub>O.

### 5. Listas

Cuando realizamos documentación utilizando el estándar de MARKDOWN, es común que tengamos que listar elementos, requisitos de hardware, requisitos de software, respetando
**Desordenadas (Viñetas)** y **Mixtas (Viñetas y Números)**.
1. Listas ordenadas
Estas deberán estar enumeradas con un número seguido por un punto y un espacio en blanco para comenzar con el listado.
1. PC
2. Wifi
3. Módem
4. Smartphone
6. Smart TV
5. Tablet

Ejemplo: Para reiniciar el conteo se debe poner una línea de texto sin numeraria.

2. Listas Desordenadas
Estas listas no llevan un número, sino una viñeta (símbolo), y suele listar elementos que no requieren un orden específico.
- Pan
- Leche
- Huevo
- Azúcar

3. Listas Mixtas
Son aquellas que mezclan ambos elementos
- 3° C DSM
	1. Juan
	2. Pedro
	3. Alejandra
- 3°B DSM
	1. Romina
	2. Daniel
- 3°C DSM
	1. Yahir
	2. Lizbeth
	3. Jeovanny
	4. Erick

### 6. Bloques de Código (CODE BLOCKS) o Citas (BLOCK QUOTES)

Estos estilos de texto se utilizan para llamar la atención del lector, en pasos que son importantes, realizar alguna reseña o segmentar líneas de código que se deberán ingresar en una terminal de comandos o líneas de ejecución.

-Cuadro de Citas (Block Quotes)
Son cajas estilizadas en colores grises por defecto con un margen más claro.

Ejemplo:

Para listar las carpetas y archivos desde una terminal de comandos en el sistema operativo de Windows debemos usar el siguiente comando:

<C:/dir

Después oprimimos la tecla *Enter¨*.

También podemos usar texto multilínea.

**EJEMPLO**
Pasos para instalar MySQL
> - Descargar el archivo instalador desde la página oficial www.mysql.com
> - Instalar el Servidor de Bases de Datos
> - Definir el puerto y contraseña para el usuario ***root***
> - Inicializar el servidor de Base de Datos usando el comando *mysql*
> - Conectarnos a la base de datos para verificar que se instaló correctamente.

-Bloques de código:

Es común que en la documentación del proyecto de software, demos al usuario un par de instrucciones de como instalar, configurar, desplegar y testear (pruebas), nuestro producto desarrollado. Por tal motivo el estándar markdown nos permite enfatizar estas instrucciones, simulando estar en una terminal de sistema operativo, para delimitar este código basta encerrarlo en triples carácteres de bacltic (acento o tilde inversa ``` ` ``` )

Para clonar el proyecto ingresa la siguiente instrucción:
```
C:\Users\PC-07\Desktop>git clone https://github.com/251113-BerthaHernandezAranda/int1-Practica02-251113
```

A diferencia de los bloques de citas, la tipografía y significado asociado cambian.

### 7. Tablas

En caso de que necesitemos estructurar datos o información relevante para la documentación podremos utilizar el formato de tablas, para lo que tenemos considerar la estructura base de una tabla:

- Usa | para delimitar las columnas
- Usa --- para separar las filas del encabezado

Ejemplo:
| Título 1 | Título 2 | Título 3 | Título 4 |
|---|---|---|---|
|Fila 1, Celda 1|Fila 1, Celda 2|Fila 1, Celda 3|Fila 1, Celda 4|
|Fila 2, Celda 1|Fila 2, Celda 2|Fila 2, Celda 3|Fila 2, Celda 4|
|Fila 3, Celda 1|Fila 3, Celda 2|Fila 3, Celda 3|Fila 3, Celda 4|

### 8. Hipervínculos (Links)

Para poder hacer referencias a documentos internos o externos dentro del repositorio, debemos respetar la siguiente estructura

```
[Texto que el usuario leera](url a donde te dirigirá) "texto que aparecerá cuando pongas el cursor sobre la liga"
```

Ejemplo:

- Ligas externas
[Google](http://google.com)

- Ligas internas
[Acerca del Autor](./aboutme.md "Cónoceme más!")

### 9. Imágenes

El estándar de markdown nos permite incrustar imágenes dentro de nuestra documentación lo que nos permitirá poner logotipos, capturas de pantalla o cualquier archivo gráfico importante.

La estructura varía un poco de las referencias de hipervínculos, siendo:
```
[Texto que el usuario leerá](url a donde se encuentra la imagen)
```

Ejemplo:
![Dojocat](./imagenes/homerus.png)

Es importante comprender que la resolución de la imagen será la original del archivo.

**Tip PRO:**
Si el tamaño de la imagen no se ajusta a lo que deseas para tu documento, lo más recomendable es ajustar el tamaño del archivo original con algún software procesador de imágenes cómo: Paint, Ilustrator, Ink o Photoshop, pero si quiere modificarlo desde el código, el estándar no tiene parámetros deifnidos por lo que necesitaremos hechar líneas de código HTML.

Cambiando la estructura de maquetado por la etiqueta ``` <img> ```

Ejemplo:
<img src = "./imagenes/homerus.png" width="100" heigth="50">

### 10. Nota al pie

### [Footnotes] (https://github.com/markdown-it-footnote)

si nuestra documentación requiere ubicar notas de importancia o relevancia posterios podemos usar notas al pie de manera dinámica.

Nota al pie 1 [^first].
Nota al pie 1 [^second].

Referencias al pie dentro de un párrafo ^[Nota interna] extenso dentro de nuestra documentación.

Segunda referencia a la nota 2 [^second].

[^first]: Nota al pie **puede ser formateada**

	y tener múltiples líneas de párrafo
[^second]: Texto de la segunda nota al pie.


### 11. Abreviaciones (https://github.com/markdown-it/markdown-it-abbr)

<p>Este es <abbr title="Hyper Text Markup Language"> un ejemplo de </abbr> abreviatura HTML. <p>

<p>Convierte &quot;<abbr title="Hyper Text Markup Language">"HTML"</abbr>&quot;, pero conserva intactas las entradas parciales como &quot;"xxxHTMLyyy",&quot; etc.</p>

*[HTML]: Hyper Text Markup Language

### 12. Contenedores Personalizados (https://github.com/markdown-it/markdown-it-container)

<div class="warning">
<p><em>Aquí hay dragones</em></p>
</div>
<hr class="footnotes-sep">
<section class="footnotes">
<ol class="footnotes-list">
<li id="fn1" class="footnote-item"><p>Nota <strong>puede tener marcado</strong></p>
<p>y múltiples párrafos. <a href="#fnref1" class="footnote-backref">↩︎</a></p>
</li>
<li id="fn2" class="footnote-item"><p>Nota. <a href="#fnref2" class="footnote-backref">↩︎</a> <a href="#fnref2:1" class="footnote-backref">↩︎</a></p>
</li>
<li id="fn3" class="footnote-item"><p>Texto de la nota al pie en línea <a href="#fnref3" class="footnote-backref">↩︎</a></p>
</li>
</ol>
</section>