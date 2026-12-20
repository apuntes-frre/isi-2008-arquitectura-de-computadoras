# Guía de Autoestudio — Codificación, Códigos Autocorrectores y Diagramas de Karnaugh

> Arquitectura de Computadoras — U.T.N. F.R.Re. — Ciclo lectivo 2018. Fuente
> canónica: OneDrive, archivo `2019/Practica/00-GuiaAutoestudio.pdf` (35
> páginas). La portada y las primeras páginas indican 2018; desde la página 7
> los pies conservan 2015.

Se restituyen el texto, las tablas, los ejercicios y las derivaciones del
original. Las ecuaciones se expresan en LaTeX y los diagramas conservan su
contenido gráfico. Las erratas identificadas se señalan explícitamente.

La codificación acompaña la
[UT-2](../practica/sistemas-numericos-y-codificacion/) y los circuitos
combinacionales la [UT-1](../practica/circuitos-combinacionales/). Los
ejercicios también están disponibles en la
[Guía de Codificación](../practica/sistemas-numericos-y-codificacion/00-guia-codificacion.md),
junto con la tabla ASCII–EBCDIC.

## Contenido

- [Sistema de información y procesamiento de datos](#concepto-de-sistema-de-informaci%C3%B3n-y-procesamiento-de-datos)
- [Codificación de la información](#codificaci%C3%B3n-de-la-informaci%C3%B3n)
- [Códigos redundantes](#3-c%C3%B3digos-redundantes)
- [Circuitos combinacionales](#circuitos-combinacionales)
- [Leyes del álgebra de Boole](#3-leyes-del-%C3%A1lgebra-de-boole)
- [Circuitos equivalentes](#4-circuitos-equivalentes)
- [Formas normales](#5-formas-normales)
- [Diagramas de Karnaugh](#6-diagramas-de-karnaugh)
- [Erratas del original](#erratas-del-original)

## CONCEPTO DE SISTEMA DE INFORMACIÓN Y PROCESAMIENTO DE DATOS

**SISTEMA:** Conjunto de componentes coordinados que trabajan juntos para lograr
objetivos comunes. Estos son la razón de su existencia y lo determinan en un
ámbito dado.

COMPONENTES + RELACIONES → **SISTEMA** (puede dividirse en SUBSISTEMAS)

**DATO:** Representación simbólica de propiedades de entes o sucesos.

- Los **datos** tienen la propiedad de que se pueden:

  - Transmitir

  - Almacenar (para su uso posterior)

  - Transformar (operando sobre ellos para obtener nuevos datos)

**INFORMACIÓN:** Representación simbólica de entes, hechos, sucesos, cualidades,
etc. que, por el significado que les atribuye quien las percibe e interpreta,
permiten disminuir la incertidumbre en una decisión.-

La información permite, además de tomar la decisión, concretar la acción
determinando los pasos a realizar y la secuencia a seguir. Esta _información
descriptiva_ es la que permite la acción.-

En las máquinas la _información descriptiva_ se encuentra en la memoria
constituyendo **_programas_** que indican la _secuencia de operaciones_ a seguir
para lograr el resultado deseado.-

También existe _información de control_ que permite verificar si las acciones
planificadas se realizan correctamente.

DATOS e INFORMACIÓN: ambos son representaciones simbólicas.

- Datos: hechos, atributos y valores.
- Información: conjunto de datos que quien los necesita e interpreta puede usar
  para decidir una acción entre varias. Puede ocurrir que un mismo mensaje
  provea información distinta para dos o más decisiones a tomar.
- La información es una representación simbólica: no es material ni tangible.
- La información puede ser transmitida, almacenada y procesada para obtener
  nuevas informaciones.
- Transmitir no es lo mismo que comunicar. Hay comunicación cuando el receptor
  asigna el mismo significado que el que transmite.

<!-- Fin de la página 2 del PDF fuente. -->

## PROCESAMIENTO DE DATOS

```text
INPUTS: DATOS (conjunto de símbolos) → PROCESO DE DATOS → OUTPUTS: Información
```

ESTRUCTURA DE DATOS: Es un conjunto de datos o símbolos pero organizado
respondiendo a relaciones que no existen antes de procesarlos.

PROCESO: Conjunto finito de pasos que deben llevarse a cabo en un cierto orden
para resolver un problema.

PROCESOS SECUENCIALES: Operaciones, totalmente ordenadas en el tiempo que se
realizan una por vez.-

![Figura del original (figura-0003-08)](../../../resources/2019/autoestudio/figura-0003-08.png)

Las máquinas con arquitectura Von Neumann realizan el procesamiento siguiendo
este modelo, no comienzan una operación hasta haber terminado la anterior.-

PROCESOS CONCURRENTES: Hay operaciones que en su ejecución se superponen en el
tiempo.

![Procesos concurrentes](../../../resources/2019/autoestudio/procesos-concurrentes.png)

Muchos procesadores actuales realizan procesos en forma simultanea, siempre y
cuando que no utilicen los mismos recursos (memoria, buses, etc.)

<!-- Fin de la página 3 del PDF fuente. -->

## PROCESAMIENTO AUTOMÁTICO DE DATOS

![Figura del original (figura-0004-03)](../../../resources/2019/autoestudio/figura-0004-03.png)

Las máquinas (computadoras, ordenadores) que procesan según este esquema están
basadas en modelo VON NEUMANN.

La computadora dio origen a la INFORMÁTICA que podemos definir como: “todas las
tecnologías que colectivamente tratan la recolección, procesamiento y
transmisión de información con asistencia de un computador”

## SISTEMAS DE INFORMACIÓN

Una computadora puede considerarse un sistema que a su vez puede dividirse en
subsistemas (memoria, procesador, periféricos, etc.); pero también puede ser un
subsistema de otro sistema mayor como por ejemplo en un sistema de procesamiento
distribuido geográficamente y que esta interconectado mediante un sistema de
comunicación.

_El sistema de información es un subsistema de la organización_ : elabora datos
útiles (información) para la toma de decisiones.

En una organización las áreas de información, decisión y control están
distribuidos en todo el sistema. La información presta servicios a cada
subsistema componente y a la organización en conjunto, para lograr el _control,
coordinación y cooperación_ de dichos subsistemas, al ser transmitida de unos a
otros.

<!-- Fin de la página 4 del PDF fuente. -->

## ORGANIZACIÓN GENERAL DE UNA COMPUTADORA

![Figura del original (figura-0005-03)](../../../resources/2019/autoestudio/figura-0005-03.png)

<strong>PERIFERICOS CANAL UNIDAD CENTRAL DE PROCESAMIENTO</strong>

**PERIF. DE ENTRADA** : Proporcionarán al sistema los datos provenientes del
exterior

La función es _sensar_ (detectar) la existencia de señales que representan
símbolos (letras, números, etc.) y _convertir_ esa señal eléctrica detectada en
señales eléctricas binarias internas.

**PERIF. DE SALIDA** : Envían al exterior los resultados almacenados en memoria.

Las señales eléctricas binarias internas que _codifican_ los datos provenientes
de la memoria deben _convertirse_ en el periférico en señales adecuadas para el
almacenamiento, visualización o transmisión.

**MEMORIA PRINCIPAL O CENTRAL** : almacena instrucciones y datos provenientes
desde los periféricos y guarda resultados intermedios y finales.

En general un periférico no puede pasar información a otro sin que intervenga la
M.C.-

**PROCESADOR CENTRAL** : Lugar donde se ejecutan las instrucciones contenidas en
MC

Si el procesador central está constituido por un único **circuito integrado** se
denomina _microprocesador (mP)._

### El procesador tiene 3 secciones principales

- \*U.C: Unidad de control

- \*UAL: Unidad Aritmético Lógica.

\*Registros auxiliares

<!-- Fin de la página 5 del PDF fuente. -->

**CANALES** (Interfases de Adaptación y Control de Periféricos y Unidades de
Acceso Directo a Memoria - **IACP y UADM** -)

Son dispositivos intermedios entre los periféricos y la memoria. Su función es
adaptar las diferencias de velocidad de funcionamiento existente entre la CPU y
los periféricos.

Analicemos las diferencia de velocidad:

El tiempo de acceso a memoria para leer o escribir una información está en el
orden de 10 a 100 ns. (1 ns = 10<sup>-9</sup> s) por lo tanto en 1 s se podrían
realizar 10<sup>7</sup> escrituras o lecturas.

En un disco, teniendo en cuenta que posee elementos mecánicos, necesita de 1 a 5
ms. Para que la cabeza de lectura se posicione sobre la pista y sector
correspondiente y luego la información puede transmitirse a aproximadamente
500.000 a un millón de transferencias /segundo.

En una impresora rápida se pueden lograr 6000 transferencias/segundo.

Los canales (IACP) deben adaptar estas disímiles velocidades y para ello poseen
una _memoria buffer_ de capacidad limitada.

## HARDWARE Y SOFTWARE

**HARDWARE:** Constituye la porción material o “dura” que no cambia, que
permanece con cada proceso particular de datos.

Es la totalidad física, conformada por todos los componentes de su equipamiento:
circuitos electrónicos, plaquetas que los soportan, cables, mecanismos, discos,
cintas, gabinetes, tornillos, pantallas, etc.

**SOFTWARE:** Se utiliza como sinónimo de programa. Se refiere a todos los
programas que se pueden ejecutar en un equipo de computación.

**FIRMWARE:** Es posible incluir programas y datos en una parte de la memoria
principal que tenga almacenamiento permanente (no se borra al desconectar los
circuitos de la fuente de alimentación).-

Esos **circuitos integrados** constituyen las denominadas memorias ROM (Read
Only Memory). Los programas y tablas de datos contenidos no pueden cambiarse.
Solo pueden leerse.

Los programas incluidos en firmware son de uso muy frecuente, tales como
programas iniciadores de funcionamiento de máquina, de verificación de
funcionamiento del hardware, programas traductores, etc..-

<!-- Fin de la página 6 del PDF fuente. -->

## CODIFICACIÓN DE LA INFORMACIÓN

### 1. Introducción

Para poder transmitir información existen dos problemas fundamentales: el
HARDWARE y el LENGUAJE DE COMUNICACIÓN. Haciendo una analogía entre las
computadoras y la comunicación humana podemos decir que, si bien todas las
personas del mundo tienen el mismo hardware para la comunicación hablada
(labios, lengua, dientes y el resto del complejo aparato bucal) para transmitir
y los oídos para recibir, la comunicación oral es posible solamente cuando dos
personas conocen el mismo lenguaje, es decir la misma manera de **codificar la
información.**

Así como el habla sería imposible sin lenguajes comunes, la comunicación entre
computadoras sería imposible sin coordinación de _códigos de caracteres._

Todas las computadoras digitales actuales usan un **lenguaje binario** para
representar la información, internamente. Debido a que algunos de los
dispositivos con los que se deben comunicar las computadoras están diseñados
para uso humano (específicamente teclados, monitores e impresoras), es
importante que estos **periféricos** utilicen un código de comunicación
compatible con la comunicación humana.

Existen varios métodos para alcanzar dicha compatibilidad y cada uno utiliza un
modo diferente de codificar los números y las letras, que conforman la base de
la comunicación escrita entre las personas.

Actualmente es frecuente encontrar en los _sistemas de cómputo,_ dispositivos
provistos por distintos fabricantes. La posibilidad de conectar estos
dispositivos existe únicamente si éstos utilizan un código común para la
transmisión y recepción de la información.

Son claras las ventajas de conseguir que todas las computadoras utilicen el
mismo código de comunicación. Aún cuando la calidad de los códigos varía
enormemente, casi cualquier estándar universal sería mejor que ninguno. Si bien
hay códigos que prácticamente son aceptados por todos los fabricantes, aún no
existe un estándar que optimice el aprovechamiento tanto de los recursos del
hardware como las nuevas teorías sobre codificación e información.

En sentido genérico **CÓDIGO** significa: Sistema de signos y de reglas que
permite formular y comprender un mensaje.

La codificación consiste en establecer una ley de correspondencia, llamada
**CÓDIGO** , entre las informaciones por representar y las posibles
configuraciones binarias, de tal manera que a cada información corresponda una y
generalmente solo una, configuración binaria.

El proceso ce **CODIFICAR** significa: Transformar, mediante las reglas de un
código, la formulación de un mensaje.

Llamamos **CODIFICACIÓN** al proceso de convertir un símbolo complejo en un
grupo de símbolos más simples. Ejemplo: convertir una letra del alfabeto en un
código de cinco bits.

**DECODIFICAR** : Aplicar inversamente las reglas de su código a un mensaje
codificado para obtener la forma primitiva de este.

**TRANSCODIFICAR:** aplicar un cambio de código a una información ya codificada.
Ejemplo: EBCDIC a ASCII.

**DECODIFICACIÓN** es el proceso inverso al de codificación, se convierte a un
código donde la cantidad de símbolos es menor, pero cada una contiene más
información.

**TRANSCODIFICACIÓN** : Aplicación de un cambio de código a una información ya
codificada. Ejemplo: EBCDIC a ASCII.

<!-- Fin de la página 7 del PDF fuente. -->

### OTRAS DEFINICIONES

In communications, a **code** is a rule for converting a piece of information
(for example, a letter, word, or phrase) into another object or action, not
necessarily of the same sort. One reason for this is to enable communication in
places where ordinary spoken or written language is difficult or impossible. For
example, a cable code replaces words (eg, ship, invoice, ...) into shorter
words, allowing the same information to be sent with fewer characters, more
quickly, and most important, less expensively. Another example is the use of
semaphore flags, where the configuration of flags held by a signaller or the
arms of a semaphore tower encodes parts of the message, typically individual
letters and numbers. Another person standing a great distance away can interpret
the flags and reproduce the words sent.

In communications systems, **coding** is the altering of the characteristics of
a signal to make the signal more suitable for an intended application, such as
optimizing the signal for transmission, improving transmission quality and
fidelity, modifying the signal spectrum, increasing the information content,
providing error detection and/or correction, and providing data security (Note:
A single coding scheme usually does not provide more than one or two specific
capabilities. Different codes have different sets of advantages and
disadvantages.)

In communications and information processing, **decoding** is the process of
converting message data, which has been sent by a source, into information
understandable by a receiver.

In telecommunication, **transcoding** is the direct digital-to-digital
conversion from one encoding scheme, such as voice LPC-10, to a different
encoding scheme without returning the signals to analog form.

<em>Source: Federal Standard 1037C and from MIL-STD-188</em>

<http://www.free-definition.com/Glossary-of-coding-terms.html>

**BITS:** Teniendo en cuenta que las computadoras manejan un lenguaje binario
analizaremos los **DÍGITOS BINARIOS** como caracteres para comunicación de
datos.

La condición binaria es la que posee una calidad BIVALUADA. En el sistema
binario de numeración esas condiciones están representadas por los dígitos **0**
y **1.** Se denomina **BIT** (contracción de **BINARY DIGIT** ) al dígito
binario, independientemente del valor asignado (0 o 1).

Los dígitos binarios llevan, ambos, la misma cantidad de información, ya que la
presencia de uno significa la ausencia del otro.

Un proceso fundamental en la codificación binaria es determinar la cantidad de
BITS necesarios para representar las informaciones. De manera que podamos
identificar una entre varias posibles.

Como un bit puede ser 1 o 0, podremos utilizarlos para seleccionar una
información entre dos; con dos bits, una entre cuatro; tres bits una entre ocho;
etc. Las posibilidades aumentan como potencias de dos:

- Un bit: $2^1 = 2$ elecciones.
- Dos bits: $2^2 = 4$ elecciones.
- Tres bits: $2^3 = 8$ elecciones.

<!-- Fin de la página 8 del PDF fuente. -->

Si quisiéramos conocer cuantos bits necesitamos para una de ocho situaciones
utilizamos logaritmos en base 2, así:

$$
\log_2 8 = 3
$$

En general el número de bits **(I)** que necesitaremos para poder codificar una
determinada cantidad de informaciones **(N)** estará determinado por:

$$
I = \log_2 N
$$

Como ejemplo, para poder representar en forma binaria los 26 caracteres de
nuestro alfabeto necesitaríamos:

$$
I = \log_2 26 \approx 4{,}7 \quad\Longrightarrow\quad I=5\text{ bits}
$$

### 2. Codificación de la información en la máquina

Analizaremos los siguientes Puntos:

- **2.1. Codificación de la información numérica.**

  - **2.1.1 Códigos ponderados.**

  - **2.1.2 Códigos no ponderados.**

- **2.2. Codificación de la información no numérica.**

  - **2.2.1. Codificación de los caracteres.**

  - **2.2.2 codificación de las instrucciones.**

### 2.1. CODIFICACIÓN DE LA INFORMACIÓN NUMÉRICA

Estudiaremos la representación de los símbolos del sistema decimal de numeración
mediante símbolos binarios (BIT).

### ¿Cuántos bits necesitamos para representar los 10 símbolos del sistema decimal de numeración?

$$
I=\log_2 10=3{,}162\ldots\approx 4
$$

> **Nota de transcripción:** se conserva el valor `3,162…` del original;
> $\log_2 10 \approx 3{,}322$. En ambos casos hacen falta 4 bits.

Esto nos indica que cualquier código que utilicemos para representar los números
del sistema decimal precisará, como mínimo, 4 Dígitos Binarios (Bits). _Cuando
el código utilice más dígitos que los que necesita lo denominaremos_ **_CODIGO
REDUNDANTE_** _._

<!-- Fin de la página 9 del PDF fuente. -->

### 2.1.1. Códigos Ponderados

Se denomina código ponderado a aquel que respeta, para la representación de cada
dígito decimal, el “peso” que corresponde a cada dígito binario de acuerdo a la
posición que ocupa. Ejemplos: BCD (8421), AIKEN(2421), 84-2-1.

**NOTA I:** En cualquiera de los códigos numéricos (ponderados y no ponderados)
un número decimal se codificará cada dígito decimal por separado.

**Ejemplo** : el número 345 se codificará

| Código | 3 | 4 | 5 | Representación del original |
| -- | -- | -- | -- | -- |
| BCD | 0011 | 0100 | 0101 | $345_{10}=001101000101_{\mathrm{BCD}}$ |
| AIKEN | 0011 | 0100 | 1011 | $345_{10}=001101000111_{\mathrm{AIKEN}}$ |

> **Errata del original:** en la última celda AIKEN aparece `001101000111`;
> concatenando los grupos de la propia tabla se obtiene `001101001011`.

**NOTA II:** si bien los símbolos utilizados se corresponden con los del sistema
binario, la representación codificada **no tiene nada que ver** con el SISTEMA
BINARIO DE NUMERACIÓN.

### Ejercicios propuestos

Codifique los siguientes números decimales utilizando los distintos códigos
ponderados.

### BCD (Pesos 8, 4, 2, 1)

El código **BCD** (DECIMAL CODIFICADO BINARIO) respeta para cada dígito decimal
el “peso” que corresponde a cada dígito binario de acuerdo a la posición que
ocupa, teniendo en cuenta el “peso” asignado en el sistema binario de
numeración.

| Decimal | 8421 | 8421 | 8421 | 8421 | 8421 |
| -- | -- | -- | -- | -- | -- |
| $70922_{10}$ | `0111` | `0000` | `1001` | `0010` | `0010` |
| $12345_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $68284_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $95135_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $35746_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $87453_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $25846_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |

<!-- Fin de la página 10 del PDF fuente. -->

### 2, 4, 2, 1

| Decimal | 2421 | 2421 | 2421 | 2421 | 2421 |
| -- | -- | -- | -- | -- | -- |
| $70922_{10}$ | `0111` | `0000` | `1111` | `0010` | `1000` |
| $12345_{10}$ | <!-- vacío --> | `0010` | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $68284_{10}$ | <!-- vacío --> | <!-- vacío --> | `1000` | <!-- vacío --> | <!-- vacío --> |
| $95135_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $35746_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $87453_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $25846_{10}$ | `0010` | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |

Aclaración: El código 2, 4, 2, 1, permite dos combinaciones de los dígitos 2, 3,
4, 5, 6 y 7. Cualquiera es válida, más aún, en un mismo número de varios dígitos
iguales pueden usarse codificaciones distintas. Ver ejemplo en la tabla
anterior.

### AIKEN (Pesos 2, 4, 2, 1)

Construcción de la tabla de código AIKEN

![Figura del original (figura-0011-07)](../../../resources/2019/autoestudio/figura-0011-07.png)

### Ejercicios AIKEN

| Decimal | 2421 | 2421 | 2421 | 2421 | 2421 |
| -- | -- | -- | -- | -- | -- |
| $70922_{10}$ | `0111` | `0000` | `1111` | `0010` | `0010` |
| $12345_{10}$ | <!-- vacío --> | `0010` | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $68284_{10}$ | <!-- vacío --> | <!-- vacío --> | `0010` | <!-- vacío --> | <!-- vacío --> |
| $95135_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $35746_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $87453_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $25846_{10}$ | `0010` | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |

### 8, 4, −2, −1

| Decimal | 8 4 −2 −1 | 8 4 −2 −1 | 8 4 −2 −1 | 8 4 −2 −1 | 8 4 −2 −1 |
| -- | -- | -- | -- | -- | -- |
| $70922_{10}$ | `1001` | `0000` | `1111` | `0110` | `0110` |
| $12345_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $68284_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $95135_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $35746_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $87453_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $25846_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |

<!-- Fin de la página 11 del PDF fuente. -->

### Exceso en tres

La representación en el código exceso de 3, cada dígito decimal se representa
como en BCD pero excedido en 3. Ejemplo la representación del 2 es la BCD del
5.-

| Decimal | Exceso de 3 | Exceso de 3 | Exceso de 3 | Exceso de 3 | Exceso de 3 |
| -- | -- | -- | -- | -- | -- |
| $70922_{10}$ | `1010` | `0011` | `1100` | `0101` | `0101` |
| $12345_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $68284_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $95135_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $35746_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $87453_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $25846_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |

### 2.1.2. Códigos no Ponderados

En estos códigos la representación de cada dígito decimal es en principio
arbitraria o responde a características que no son el “peso” de acuerdo a la
posición que ocupan. Ejemplos: Código de GRAY.

### Construcción de la tabla del código de GRAY

I. Se colocan los dos bits (0 y 1) y se traza una línea debajo de ellos
(espejo), se copian los bits como si se reflejaran en dicho espejo.

```text
0
1
── espejo
1
0
```

II. se completa la siguiente columna con 1 por debajo del espejo y con 0 por
encima del mismo.

```text
0 0
0 1
─── espejo
1 1
1 0
```

III. Se repite la operación de reflejado con los cuatro números obtenidos.

```text
0 0
0 1
1 1
1 0
─── espejo
1 0
1 1
0 1
0 0
```

<!-- Fin de la página 12 del PDF fuente. -->

IV. Se completa la tercer columna con 1 debajo del espejo y 0 por encima.

```text
0 0 0
0 0 1
0 1 1
0 1 0
───── espejo
1 1 0
1 1 1
1 0 1
1 0 0
```

V. Se vuelve a realizar la operación hasta completar los diez dígitos.

![Figura del original (figura-0013-07)](../../../resources/2019/autoestudio/figura-0013-07.png)

### Ejercicios propuestos

Codifique los siguientes números decimales utilizando el código de GRAY.

| Decimal | Gray | Gray | Gray | Gray | Gray |
| -- | -- | -- | -- | -- | -- |
| $70922_{10}$ | `0100` | `0000` | `1101` | `0011` | `0011` |
| $12345_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $68284_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $95135_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $35746_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $87453_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| $25846_{10}$ | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |

### Algunos códigos númericos mas usuales

| **Dígito**<br>**Decimal** | **B.C.D**<br>**(8421)** | **Exces**<br>**o**<br>**de tres** | **A I K E N**<br>**(2421)** | **8 4 -2 -1** | **Código**<br>**de Gray** |
| -- | -- | -- | -- | -- | -- |
| **0** | **0000** | **0011** | **0000** | **0000** | **0000** |
| **1** | \*\*0001 \*\* | **0100** | \*\*0001 \*\* | **0111** | \*\*0001 \*\* |
| **2** | **0010** | \*\*0101 \*\* | **0010** | **0110** | **0011** |
| **3** | **0011** | **0110** | **0011** | \*\*0101 \*\* | **0010** |
| **4** | **0100** | **0111** | **0100** | **0100** | **0110** |
| **5** | \*\*0101 \*\* | **1000** | **1011** | **1011** | **0111** |
| **6** | **0110** | \*\*1001 \*\* | **1100** | **1010** | \*\*0101 \*\* |
| **7** | **0111** | **1010** | \*\*1101 \*\* | \*\*1001 \*\* | **0100** |
| **8** | **1000** | **1011** | **1110** | **1000** | **1100** |
| **9** | **1001** | **1100** | **1111** | **1111** | **1101** |

<!-- Fin de la página 13 del PDF fuente. -->

### Algunos comentarios sobre los códigos

**I.** Los códigos Exceso de 3, el 2421 y 84-2-1 son autocomplementarios, o sea
que el complemento a 9 del número decimal se obtiene cambiando los ceros por
unos y los unos por ceros.

**II.** El código de Gray o BINARIO REFLEJADO tiene la particularidad que de un
dígito decimal al siguiente cambia siempre un solo dígito por vez.

### 2.2. Codificación de la información no numérica

### 2.2.1. Codificación de los caracteres

Luego de ver como pueden representarse los números, analizaremos ahora como
extender el sistema de codificación al conjunto de signos de la máquina de
escribir: letras, signos de puntuación, operadores y caracteres especiales.

### Condiciones que se imponen para la codificación de caracteres

I) La representación debe englobar a las de las cifras en una de las formas
descriptas (BCD, 2421, etc.)

y permitir distinguir las cifras rápidamente de los otros caracteres.

II) La representación debe permitir añadir nuevos caracteres específicos para
una aplicación determinada. III) En el caso de las transmisiones, la
representación debe incluir un sistema de redundancia que permita la detección
de errores.

### Carácter

El concepto de caracter aparece como la cantidad de BITS necesarios para
representar los diferentes símbolos del alfabeto (letras, cifras, signos de
puntuación, etc.).

De acuerdo al código utilizado cada caracter puede codificarse con un número
variable de BITS, pero dentro de un sistema todos los caracteres se representan
con el mismo número de bits.

El código **ASCII** se definió inicialmente con 6 bits, esto permitía
representar **2**<sup>**6**</sup> **= 64** caracteres. Posteriormente la ANSI
(Instituto Nacional Norteamericano de Normas) definió un nuevo **ASCII** (que se
mantiene como norma) de 7 bits. Esta nueva definición permite codificar 128
caracteres; haciéndolo más apto, fundamentalmente para la transmisión donde
parte de los “caracteres” codifican funciones de control. El código **EBCDIC**
creado por IBM utiliza 8 bits para representar cada caracter.

### Palabra

La palabra es un conjunto de caracteres, fijo o variable, según el caso, que la
computadora trata como unidad.

Es una unidad de información de rango superior al caracter. Generalmente
contiene un número entero de caracteres.

La palabra es la unidad de información procesada por la máquina.

<!-- Fin de la página 14 del PDF fuente. -->

### Byte

El término BYTE (octeto), se utiliza para describir un conjunto de 8 bits
consecutivos que se toman como unidad.

El BYTE muchas veces no es práctico para manipular datos en problemas de
programación, recurriéndose al concepto de PALABRA (WORD), de acuerdo a la
siguiente relación:

- 1 BYTE = 8 bits 1 PALABRA = 2 Bytes 1 DOBLE PALABRA = 4 Bytes 1 CUDRUPLE
  PALABRA = 8 Bytes 1 DECABYTE = 10 Bytes

**NOTA III:** El KILOBYTE (KB): Unidad de capacidad de memoria que representa
2<sup>10</sup> unidades de información, por lo tanto una memoria de 1 KB podrá
almacenar 1024 caracteres.

### Código EBCDIC (expanded binary code decimal interchange code)

Este código fue diseñado y utilizado exclusivamente por IBM. Su importancia
radica en que sirvió como base para los códigos posteriores normalizados.

Utiliza 8 dígitos binarios para representar cada caracter. La correspondencia
entre las informaciones por representar la correspondiente secuencia binaria se
encuentra en tablas con distintos formatos.

Con respecto a los caracteres alfabéticos y signos de puntuación no tiene
características que lo destaquen, salvo que podemos encontrar pequeñas
alteraciones al ser utilizados en países con distintos alfabetos.

### Representación de la información numérica (EBCDIC)

Cada dígito decimal es representado internamente con 8 bits, distribuidos de la
siguiente forma:

| **ZONA** | **DIGITO** |
| -- | -- |
| 4 Bits | 4 Bits |

**ZONA:** Ocupa los 4 bits de orden superior del Byte, tiene una secuencia
binaria fija para cualquier número: **1111(2 = F(16**

**DIGITO** : En este espacio se representa el número decimal codificado en
**BCD**

Los datos numéricos codificados en **EBCDIC con zona,** no son técnicamente
aptos para ser procesados aritméticamente. Si necesitamos realizar operaciones
aritméticas con ellos, se debe eliminar la parte correspondiente a la ZONA de
cada byte. Esta operación se llama **empaque** y la información resultante,
información **empacada (empaquetada) o decimal sin zona** . Los datos numéricos
con zona se denominan información **desempacada o zoneada** .-

<!-- Fin de la página 15 del PDF fuente. -->

EJEMPLO: Queremos representar el número 36045 en EBCDIC

![Figura del original (figura-0016-03)](../../../resources/2019/autoestudio/figura-0016-03.png)

En las representaciones internas de memoria, de los números, el punto decimal
(coma) no se representa, queda implícitamente considerado en el lugar
correspondiente, nunca forma parte física de la cifra, es el programador quien
debe tenerlo en cuenta cuando efectúe la salida de los resultados.

### Código ASCII (American Standard Code for Information Interchange)

Se trata de un código que utiliza 7 bits para representar cada caracter. Parte
de las configuraciones binarias son utilizadas para codificar funciones de
control.

La mayor parte de las máquinas actuales utilizan este código normalizado, pero
generalmente agregar un octavo bit, que les permite extender el código para
representaciones no previstas o para utilizarlo como bit de control de paridad
en las transmisiones.

El éxito de este código se basa en que cumple con todas las condiciones
impuestas para la codificación de caracteres:

- Utiliza relaciones para establecer el código.

- Los valores correspondientes a las letras de alfabeto y a los restantes
  caracteres, siguen una secuencia binaria continua, la computadora no tiene que
  dejar su propio lenguaje binario para realizar operaciones secuenciales con
  esos caracteres.

- Agrupamiento de las funciones de control, con solo analizar los dos primeros
  bits de una combinación cualquiera codificada, la computadora puede determinar
  si se trata de una función de control (dos ceros) o de un caracter (uno de los
  dos no es cero).

### Representación de los números

En este código, al igual en el EBCDIC, la representación de la información
numérica contempla representar los símbolos del sistema decimal de numeración en
forma binaria. Cada dígito se codifica con 7 bits que también se encuentran
asociados en dos grupos ZONA Y DIGITO.

La zona es siempre 011 y dígito corresponde a la representación BCD del número.

Aquí surge el mismo inconveniente visto en el código EBCDIC, la dificultad para
realizar operaciones matemáticas con los números representados con la ZONA, la
solución es la misma que la indicada para el código anterior. Como la mayor
parte de las máquinas utilizan 8 bits para cada dígito no surgen conflictos al
producirse el EMPAQUE.

<!-- Fin de la página 16 del PDF fuente. -->

### Ejercicios propuestos

Completar el siguiente cuadro utilizando las tablas de ASCII y EBCDIC. Tenga en
cuenta que la información codificada se refiere a formatos internos de memoria.

| Caracteres | EBCDIC zoneado | EBCDIC empacado con signo | ASCII hexadecimal | ASCII octal |
| -- | -- | -- | -- | -- |
| U.T.N. F.R.Re. | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| Arquitectura | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| Computadoras | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| 17/08/2002 | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| user | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| -1298 | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| +100,001 | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| <!-- vacío --> | 4D40D5F1405D | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| <!-- vacío --> | F3F2F7D3 | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| <!-- vacío --> | <!-- vacío --> | 007423C | <!-- vacío --> | <!-- vacío --> |
| <!-- vacío --> | <!-- vacío --> | 0063346D | <!-- vacío --> | <!-- vacío --> |
| <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | 492E532E492E | <!-- vacío --> |
| <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | 3430313236 | <!-- vacío --> |
| <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | 062063065060 |
| <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | 124145162155151156145 |

Nota: Tenga en cuenta que en la columna Caracteres la coma (del número +100,001)
no se representa si se la trata como número.

### 2.2.2. Codificación de las instrucciones

La codificación de las instrucciones se desarrollará cuando junto con la
ARQUITECTURA DEL PROCESADOR.

## 3. Códigos redundantes

Es difícil pensar en un equipo que funcione sin fallas durante un tiempo
indefinido. Para cualquier máquina se define un Tiempo Medio Entre Fallas
(MTBF), el objetivo de los desarrollos tecnológicos es incrementar ese tiempo.

Teniendo en cuenta esa premisa, es de esperar que la información pueda verse
alterada en transcurso de la transmisión o almacenamiento, si nuestro equipo
tiene la posibilidad de detectar o , mejor aún, corregir esas modificaciones es
evidente que aumentará la confiabilidad del mismo.

### 3.1. Códigos autodetectores

Código en el que mediante un determinado número de bits de redundancia se puede
detectar si la información recibida es correcta o no. El ejemplo mas clásico de
este tipo de códigos es de CONTROL DE PARIDAD.

<!-- Fin de la página 17 del PDF fuente. -->

### Control de paridad

Este código, si bien no permite detectar errores dobles, es el mas utilizado
debido a su simplicidad y a que en los ordenadores la probabilidad de que ocurra
un error es muy pequeña, por lo tanto que ocurran 2 es mucho menos probable.

Consiste en agregar a los bits de información transmitidos un bit mas
(generalmente el primero de la izquierda), que hace que la cantidad de unos
transmitidos sea PAR (PARIDAD PAR) o IMPAR (PARIDAD IMPAR).

### Ejercicios propuestos

Los siguientes mensajes se verifican mediante un bit de paridad par (de unos)
que corresponde al primer bit de la izquierda. Indique si la información es
correcta, o no, en cada caso :

| Mensaje | Correcta | Incorrecta |
| -- | -- | -- |
| **100010100100** | Correcta | Incorrecta |
| **011110001000** | **Correcta** | **Incorrecta** |
| **000001000100** | **Correcta** | **Incorrecta** |
| **100000001010** | **Correcta** | **Incorrecta** |
| **111110010111** | **Correcta** | **Incorrecta** |
| **000000000000** | **Correcta** | **Incorrecta** |
| **101010101010** | **Correcta** | **Incorrecta** |
| **111111111111** | **Correcta** | **Incorrecta** |
| **000111000111** | **Correcta** | **Incorrecta** |

Agregue el bit de paridad impar (de ceros) en los siguientes mensajes. La
ubicación del bit de paridad es al final de la cadena de bits.

```text
100010100100___
011110001000___
000001000100___
100000001010___
111110010111___
000000000000___
101010101010___
111111111111___
000111000111___
```

### 3.2. Códigos autocorrectores

Mediante el uso de estos códigos, el receptor puede determinar si la información
recibida es correcta o no y en este caso corregir el error producido durante la
transmisión.

<!-- Fin de la página 18 del PDF fuente. -->

### Control 2 en 3

Para transmitir una información cualquiera de **“n”** bits, se envían 3 veces
esos **“n”** bits, en forma sucesiva. El receptor de la información, al efectuar
el análisis de la misma, pueden presentársele tres situaciones distintas:

I. Las tres son idénticas. La información se toma como correcta.

II. Dos son iguales y una distinta. El código se comporta como **AUTOCORRECTOR**
, selecciona una de las dos iguales y la toma como correcta.

III. Las tres son distintas. El código se comporta como **AUTODETECTOR** , la
máquina detecta

que hay error pero no puede determinar cual es la información correcta.

### Ejercicios propuestos

Ejemplifique los tres casos que se pueden dar en la transmisión de información
utilizando control 2 en 3.

### Código de hamming

### Codificación

Estos códigos permiten detectar y corregir uno o mas errores producidos durante
la transmisión para palabras de cualquier número de bits.

Analizaremos el método para construir un código de Hamming para corregir un solo
error. El primer paso consiste en determinar, para un código de **“i”** dígitos
binarios de información, cuantos bits de control de paridad **“p”** son
necesarios para detectar y corregir un error único.

Si consideramos que tenemos **i** dígitos de información y **p** bits de control
y con la premisa que los casos que se pueden presentar son de ningún error o un
solo error por vez, tendremos **i + p + 1** condiciones que deben identificarse
usando los **p** bits de control de paridad.

Teniendo en cuenta que con **p** bits podemos formar **2**<sup>**p**</sup>
combinaciones, entonces la cantidad de bits de control de paridad debe ser tal
que satisfaga que

$$
2^p \ge i+p+1
$$

Mediante esta expresión podemos construir la siguiente tabla:

| Cantidad | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| $i$ (información) | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| $p$ (control) | 2 | 3 | 3 | 3 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 5 |
| $n$ (mensaje) | 3 | 5 | 6 | 7 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 17 |

La forma en que se distribuyen los bits de información y los de control, para
conformar el mensaje, es en principio arbitraria.

Analizaremos una distribución en el mensaje de la siguiente forma, considerando
un mensaje de 4 bits de información y que por lo tanto necesitará 3 bits de
control:

| Posición | 7 | 6 | 5 | 4 | 3 | 2 | 1 |
| -- | -- | -- | -- | -- | -- | -- | -- |
| Bit | $i_3$ | $i_2$ | $i_1$ | $p_2$ | $i_0$ | $p_1$ | $p_0$ |

**Los bits de control se colocan en las posiciones que corresponden a las
potencias de dos.**

Se desea que los dígitos de control (en nuestro ejemplo 3) que indican el
resultado del test de paridad sobre los dígitos de paridad, den (en binario) la
posición del dígito erróneo.

<!-- Fin de la página 19 del PDF fuente. -->

Para determinar el valor que tomará cada bit de paridad se construye una tabla
de combinaciones binarias de tantas columnas como la cantidad de bits de paridad
determinada para la codificación. Para el caso anterior serían 3 columnas (
**p0, p1 y p2** )

| Posición | $p_2$ | $p_1$ | $p_0$ |
| -- | -- | -- | -- |
| 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 |
| 2 | 0 | 1 | 0 |
| 3 | 0 | 1 | 1 |
| 4 | 1 | 0 | 0 |
| 5 | 1 | 0 | 1 |
| 6 | 1 | 1 | 0 |
| 7 | 1 | 1 | 1 |

Cada bit de paridad controla la posición que coincide con un 1 en su columna de
la tabla binaria:

- $p_0$: posiciones 1, 3, 5 y 7.
- $p_1$: posiciones 2, 3, 6 y 7.
- $p_2$: posiciones 4, 5, 6 y 7.

> **Errata del original:** el último rótulo dice $p_3$; la columna de la tabla
> es $p_2$.

Para mayor cantidad de bits de paridad se agregan más columnas a la tabla.

El bit de paridad debe hacer que la cantidad de bit unos controlados sea par.

**NOTA IV:** Para el caso de un byte (8bits) de información, corresponde un
mensaje de 12 bits.

### Control y corrección

Cuando el mensaje es enviado, el receptor calcula el valor del los bits de
control de la siguiente forma:

```math
\begin{aligned}
c_0 &= 1 \oplus 3 \oplus 5 \oplus 7
\\ c_1 &= 2 \oplus 3 \oplus 6 \oplus 7
\\ c_2 &= 4 \oplus 5 \oplus 6 \oplus 7
\end{aligned}
```

**NOTA V:** los números corresponden a la posición de cada bit utilizado para el
cálculo de los bits de control (ej. **“3”** corresponde al bit ubicado en la
posición 3) y el símbolo ⊕ designa la operación OR exclusiva.

Si el bit de control es igual a 0 es correcto, si es 1 es incorrecto. La
posición del error se determina según los valores obtenidos en los bits de
control ordenados en forma decreciente, es decir **c2, c1 y c0** . Si todos los
bits de control son igual a cero no se detecta error en el mensaje.

### Ejemplo

Información a transmitir:

![Figura del original (figura-0020-14)](../../../resources/2019/autoestudio/figura-0020-14.png)

$p=3$, con $2^p\ge i+p+1$.

| Posición | 7 | 6 | 5 | 4 | 3 | 2 | 1 |
| -- | -- | -- | -- | -- | -- | -- | -- |
| Información | 1 | 1 | 0 | <!-- vacío --> | 1 | <!-- vacío --> | <!-- vacío --> |
| Bit | $i_3$ | $i_2$ | $i_1$ | $p_2$ | $i_0$ | $p_1$ | $p_0$ |

- $p_0$: posiciones 1, 3, 5, 7 → **0**, 1, 0, 1; para mantener paridad par toma
  el valor 0.
- $p_1$: posiciones 2, 3, 6, 7 → **1**, 1, 1, 1; para mantener paridad par toma
  el valor 1.
- $p_2$: posiciones 4, 5, 6, 7 → **0**, 0, 1, 1; para mantener paridad par toma
  el valor 0.

<!-- Fin de la página 20 del PDF fuente. -->

Mensaje transmitido:

![Figura del original (figura-0021-03)](../../../resources/2019/autoestudio/figura-0021-03.png)

Supongamos que al receptor llega el siguiente mensaje: **1 1 0 1 1 1 0** Al
calcular, el receptor, los bit de control determina:

```math
\begin{aligned}
c_0 &= 0\oplus1\oplus0\oplus1=0 &&\text{correcto}
\\ c_1 &= 1\oplus1\oplus1\oplus1=0 &&\text{correcto}
\\ c_2 &= 1\oplus0\oplus1\oplus1=1 &&\text{incorrecto}
\end{aligned}
```

$c_2c_1c_0=100_2=4$: indica la posición del error.

![Figura del original (figura-0021-07)](../../../resources/2019/autoestudio/figura-0021-07.png)

**Ejercicios propuestos.**

Codifique utilizando el código de HAMMING.

$i_8,i_7,i_6,i_5,i_4,p_3,i_3,i_2,i_1,p_2,i_0,p_1,p_0$

| Información | Mensaje Hamming |
| -- | -- |
| `011010001` | <!-- vacío --> |
| `101010101` | <!-- vacío --> |
| `100000010` | <!-- vacío --> |
| `111100010` | <!-- vacío --> |
| `111000111` | <!-- vacío --> |

Verifique si los siguientes mensajes codificados según el método de HAMMING, son
correctos. En caso de que exista error corregirlo.

| Mensaje | Error en posición | Mensaje corregido |
| -- | -- | -- |
| `100010010001011` | <!-- vacío --> | <!-- vacío --> |
| `011001101100110` | <!-- vacío --> | <!-- vacío --> |
| `000001111000000` | <!-- vacío --> | <!-- vacío --> |
| `110011001100110` | <!-- vacío --> | <!-- vacío --> |
| `001111110001111` | <!-- vacío --> | <!-- vacío --> |

**Mas información sobre códigos redundantes puede obtenerse en:**

- **M. Morris Mano: INGENIERIA COMPUTACIONAL; 1ª Edic.1991; Edit. Prentice
  Hall** - **Julio M. Perez: TECNICAS DIGITALES Y MICROELECTRONICA; 1ª Edic.
  1985; Edit. Arbó**

<!-- Fin de la página 21 del PDF fuente. -->

- **John P. Hayes: COMPUTER ARCHITECTURE AND ORGANIZATION; 6ª Reimpresión. 1985;
  Edit. Mc Graw Hill**

<!-- Fin de la página 22 del PDF fuente. -->

## CIRCUITOS COMBINACIONALES

### 1. Introducción

### 1.1. Sistema digital

Un sistema digital es cualquier dispositivo destinado a la generación,
transmisión, procesamiento y almacenamiento de señales digitales. Una señal
digital corresponde a magnitudes físicas limitadas a tomar sólo unos
determinados valores discretos.

Los ordenadores digitales usan lógica binaria: la corriente pasa o no pasa por
los componentes electrónicos del ordenador. La lógica binaria trabaja con
variables binarias y operaciones lógicas. Así, las variables sólo tomarán dos
valores discretos: V (verdadero) y F (falso), si y no, 1 y 0, etc. Para el
análisis y la simplificación de sistemas digitales binarios se utiliza como
herramienta el álgebra de Boole. Las operaciones lógicas booleanas básicas son
tres:

**AND: También representada mediante '∙' OR: También epresentada mediante '+'
NOT: También representada mediante un apóstrofe ',o una barra encima de la
variable.**

Los sistemas digitales pueden ser de dos tipos:

- **Sistemas digitales combinacionales** : Son aquellos en los que la salida del
  sistema sólo depende de la entrada presente. Por lo tanto, no necesita módulos
  de memoria, ya que la salida no depende de entradas previas.

- **Sistemas digitales secuenciales** : La salida depende de la entrada actual y
  de las entradas anteriores. Esta clase de sistemas necesitan elementos de
  memoria que recojan la información de la 'historia pasada' del sistema.

### 1.2. Circuitos Combinacionales

Los circuitos combinacionales son aquellos en los que sus valores de salida
dependen de las combinaciones de valores en sus entradas. Este tipo de circuitos
no tiene en cuenta la variable tiempo, es decir, a menos que se redefina su
estructura interna, un circuito combinacional entrega siempre el mismo valor de
salida para una combinación dada de entradas. Están formados por combinaciones
de puertas lógicas que propagan los valores de verdad a través del circuito.

Los circuitos combinacionales basan su funcionamiento en el álgebra de Boole.
Las funciones básicas de producto lógico, suma lógica y negación (más otras
funciones derivadas de la combinación de estas tres) tienen su representación en
los circuitos combinacionales.

### Definición formal del álgebra de Boole

Sea un conjunto B y dos operadores que llamaremos '+' y '∙', una estructura
algebraica es un álgebra de Boole si satisface las siguiente propiedades:

- B es un conjunto cerrado respecto de '+'

- B es un conjunto cerrado respecto de '∙'

- Existe un elemento identidad con respecto a '+' y es el 0. Se cumple:
  $x+0=0+x=x$

- Existe un elemento identidad con respecto a '∙' y es el 1. Se cumple:
  $x\cdot1=1\cdot x=x$

- Conmutatividad respecto de '+'. Se cumple: $x+y=y+x$

- Conmutatividad respecto de '∙'. Se cumple: $x\cdot y=y\cdot x$

- Distributividad de '∙' respecto de '+'. Se cumple:
  $x\cdot(y+z)=(x\cdot y)+(x\cdot z)$

- Distributividad de '+' respecto de '∙' . Se cumple:
  $x+(y\cdot z)=(x+y)\cdot(x+z)$

- Para todo elemento x de B existe un complemento x' que pertenece a B, y que
  cumple que $x+\overline x=1$ y $x\cdot\overline x=0$

- Existen al menos dos elementos x e y en el conjunto B y son distintos.

<!-- Fin de la página 23 del PDF fuente. -->

### Principio de dualidad

Todas las expresiones booleanas permanecen válidas si se intercambian los
operadores '+' y '∙', y los elementos '0' y '1'. Así para obtener una expresión
algebraica dual, se intercambian los operadores AND y OR y se reemplazan unos
por ceros y viceversa.

### Notas Históricas

_George Boole (1815-1864) introdujo en 1854 un tratamiento sistemático de lógica
para un sistema algebraico; una estructura algebraica definida para un conjunto
de elementos junto con dos operadores que satisfacen ciertas propiedades._

_Claude E. Shannon (1916-2001) introduce en 1938 un álgebra de Boole de dos
valores llamada álgebra de conmutación. Este álgebra puede representar las
propiedades de los circuitos de conmutación eléctrica biestables._

_La introducción anterior corresponde a un compendio extraído de:_

<!-- markdownlint-disable MD034 -->

http://enciclopedia.us.es/index.php/%C1lgebra_de_Boole
_http://enciclopedia.us.es/index.php/L%F3gica_binaria
http://enciclopedia.us.es/index.php/Sistemas_digitales_

<!-- markdownlint-enable MD034 -->

Lo que el alumno encontrará a partir de este punto es una referencia general de
los métodos de representación, diseño y simplificación de circuitos
combinacionales.

### 2. COMPUERTAS LOGICAS

Una compuerta es la representación de la realización de una función booleana,
que recibe una o mas señales de entrada y produce una señal de salida:

### Compuerta OR

La compuerta OR realiza la suma lógica de sus entradas.

| $X$ | $Y$ | $Z=X+Y$ |
| -- | -- | -- |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

![Figura del original (figura-0024-15)](../../../resources/2019/autoestudio/figura-0024-15.png)

### Compuerta AND

La compuerta AND realiza la multiplicación lógica de los valores de entrada,
produciendo una salida 1 sólo cuando todas sus entradas son iguales a 1.

| $X$ | $Y$ | $Z=X\cdot Y$ |
| -- | -- | -- |
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

![Figura del original (figura-0024-19)](../../../resources/2019/autoestudio/figura-0024-19.png)

### Compuerta NOT

La compuerta NOT obtiene el complemento o negación de un valor de entrada.

| $X$ | $Z=\overline{X}$ |
| -- | -- |
| 0 | 1 |
| 1 | 0 |

![Figura del original (figura-0024-23)](../../../resources/2019/autoestudio/figura-0024-23.png)

<!-- Fin de la página 24 del PDF fuente. -->

<!-- Fin de la página 25 del PDF fuente. -->

También podemos complementar el resultado de una operación. Por ejemplo:

### AND complementado

| $X$ | $Y$ | $XY$ | $\overline{XY}$ |
| -- | -- | -- | -- |
| 0 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 |

### OR complementado

| $X$ | $Y$ | $X+Y$ | $\overline{X+Y}$ |
| -- | -- | -- | -- |
| 0 | 0 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 |

> **Errata del original:** la última fila repite $X=1,Y=0$; para completar la
> tabla corresponde $X=1,Y=1$, cuya salida NOR también es 0.

El AND complementado corresponde a compuerta NAND:

![Figura del original (figura-0026-08)](../../../resources/2019/autoestudio/figura-0026-08.png)

![Figura del original (figura-0026-09)](../../../resources/2019/autoestudio/figura-0026-09.png)

El OR complementado corresponde a la compuerta NOR.

![Figura del original (figura-0026-10)](../../../resources/2019/autoestudio/figura-0026-10.png)

![Figura del original (figura-0026-11)](../../../resources/2019/autoestudio/figura-0026-11.png)

**Convención** : el pequeño círculo a la salida de la compuerta indica que
internamente se realiza una inversión luego de la operación realizada.

### Compuerta OR Exclusiva

Similar a la suma lógica con la diferencia de que la salida va a ser igual 1
cuando alguna de sus entradas es igual a 1 pero no simultáneamente.

| $X$ | $Y$ | $Z=X\oplus Y$ |
| -- | -- | -- |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

![Figura del original (figura-0026-16)](../../../resources/2019/autoestudio/figura-0026-16.png)

### Compuerta NOR Exclusiva

Corresponde a la negación de la operación OR exclusiva.

| $X$ | $Y$ | $X\oplus Y$ | $Z=\overline{X\oplus Y}$ |
| -- | -- | -- | -- |
| 0 | 0 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

![Figura del original (figura-0026-19)](../../../resources/2019/autoestudio/figura-0026-19.png)

<!-- Fin de la página 26 del PDF fuente. -->

## 3. LEYES DEL ÁLGEBRA DE BOOLE

| Ley | Expresiones del original |
| -- | -- |
| Elementos nulos | $A+1=1$; $A\cdot0=0$ |
| Identidad | $A\cdot1=A$; $A+0=A$ |
| Complemento | $A+\overline A=1$; $A\cdot\overline A=0$ |
| Idempotencia | $A+A=1$; $A\cdot A=A$ |
| Involutiva | $\overline{\overline A}=A$ |
| Conmutativas | $A+B=B+A$; $A\cdot B=B\cdot A$ |
| Asociativas | $A+(B+C)=(A+B)+C$; $A\cdot(B\cdot C)=(A\cdot B)\cdot C$ |
| Distributivas | $A+B\cdot C=(A+B)\cdot(A+C)$; $A\cdot(B+C)=A\cdot B+A\cdot C$ |
| Absorción | $A+A\cdot B=A$; $A\cdot(A+B)=A$ |
| De Morgan | $\overline{A+B}=\overline A\cdot\overline B$; $\overline{A\cdot B}=\overline A+\overline B$ |

> **Errata del original:** en idempotencia figura $A+A=1$; la identidad correcta
> es $A+A=A$.

### Ejemplo Nº 1

Dada la siguiente función simplificarla aplicando las leyes del álgebra de
Boole, indicando en cada paso, la ley aplicada.

$$
F=\overline A BC+A\overline B C+A\overline B\overline C+ABC
$$

Resolución:

```math
\begin{aligned}
F &= \overline A BC+A\overline B C+A\overline B\overline C+ABC
\\ &= BC(\overline A+A)+A\overline B(\overline C+C) &&\text{ley distributiva}
\\ &= BC+A\overline B &&\text{ley de complemento}
\end{aligned}
```

<!-- Fin de la página 27 del PDF fuente. -->

### Ejemplo Nº 2

Dada la siguiente función simplificarla aplicando las leyes del álgebra de
Boole, indicando en cada paso, la ley aplicada.

```math
F=AB+ABCD+\overline A\,\overline B\,\overline D+AC+\overline D
```

Resolución del original:

```math
\begin{aligned}
F &= AB+ABCD+\overline A\,\overline B\,\overline D+AC+\overline D &&\text{ley conmutativa}
\\ &= AB+ABCD+\overline A\,\overline B\,\overline D+\overline D+AC &&\text{ley distributiva}
\\ &= AB(1+CD)+\overline D(\overline A\,\overline B+1)+AC &&\text{ley de elementos nulos}
\\ &= AD+\overline D+AC &&\text{ley asociativa}
\\ &= (AD+\overline D)+AC &&\text{ley distributiva}
\\ &= (A+\overline D)(\overline D+D)+AC &&\text{ley de complemento}
\\ &= A+\overline D+AC &&\text{ley distributiva}
\\ &= A(1+C)+\overline D &&\text{ley de elementos nulos}
\\ &= A+\overline D
\end{aligned}
```

> **Errata del original:** el paso de $AB(1+CD)$ a $AD$ cambia $B$ por $D$ sin
> justificación. Se conserva la cadena publicada; para la función inicial
> escrita, la simplificación es $AB+AC+\overline D$.

## 4. Circuitos Equivalentes

Dos o más circuitos construidos por compuertas de distinto tipo, pueden
presentar la misma tabla de verdad o la misma forma normal en cuyo caso serán
equivalentes.

El teorema de De Morgan se utiliza con frecuencia para transformar circuitos y
obtener circuitos equivalentes.

Por ejemplo, considere el siguiente circuito:

```math
\begin{aligned}
Z &= A+BC+DE
\\ \overline Z &= \overline A\cdot\overline{BC}\cdot\overline{DE} &&\text{negación y De Morgan}
\\ \overline{\overline Z} &= \overline{\overline A\cdot\overline{BC}\cdot\overline{DE}} &&\text{negación e involutiva}
\end{aligned}
```

Ésta última expresión de Z, sólo está constituida por compuertas NAND, salvo el
término –A, que se reemplaza por una compuerta NAND que realiza una función de
inversor. Así transformamos un circuito “AND-OR” en un circuito equivalente del
tipo “NAND-NAND”.

![Figura del original (figura-0028-13)](../../../resources/2019/autoestudio/figura-0028-13.png)

También se pueden obtener circuitos del tipo “OR-AND” y “NOR-NOR”.

<!-- Fin de la página 28 del PDF fuente. -->

### Ejemplo Nº 3

Ahora transformaremos la anterior expresión de Z (NAND-NAND) pero utilizando
compuertas NOR-NOR.

```math
\begin{aligned}
Z &= A+BC+DE
\\ \overline Z &= \overline A\cdot(\overline B+\overline C)\cdot(\overline D+\overline E)
  &&\text{negación y De Morgan}
\\ \overline{\overline Z} &= A+\overline{(\overline B+\overline C)}+\overline{(\overline D+\overline E)}
  &&\text{negación y De Morgan}
\\ \overline Z &= \overline{A+\overline{(\overline B+\overline C)}+\overline{(\overline D+\overline E)}}
  &&\text{negación de ambos miembros}
\\ \overline{\overline Z} &= \overline{\overline{A+\overline{(\overline B+\overline C)}+\overline{(\overline D+\overline E)}}}
  &&\text{negación de ambos miembros}
\end{aligned}
```

Las barras anidadas conservan los niveles de negación de la derivación NOR–NOR
de la página 29.

## 5. Formas Normales

De las múltiples expresiones equivalentes de una función, se estudiarán las
denominadas formas normales o canónicas: las sumas de productos-minitérminos o
su equivalente, el producto de sumas-maxiterminos. Cada producto formado por
todas variables en juego (o sus negaciones individuales) se denomina
“minitérmino”.

| $A$ | $B$ | $C$ | Minitérmino |
| -- | -- | -- | -- |
| 0 | 0 | 0 | $\overline A\cdot\overline B\cdot\overline C$ |
| 0 | 0 | 1 | $\overline A\cdot\overline B\cdot C$ |
| 0 | 1 | 0 | $\overline A\cdot B\cdot\overline C$ |
| 0 | 1 | 1 | $\overline A\cdot B\cdot C$ |
| 1 | 0 | 0 | $A\cdot\overline B\cdot\overline C$ |
| 1 | 0 | 1 | $A\cdot\overline B\cdot C$ |
| 1 | 1 | 0 | $A\cdot B\cdot\overline C$ |
| 1 | 1 | 1 | $A\cdot B\cdot C$ |

Para hallar la **Forma Normal Disyuntiva** (FND) a partir de la tabla de verdad,
en las filas donde la función vale 1, se toma el producto de todas las
variables, reemplazando los ceros por sus respectivas negadas y los 1 por sus
correspondientes variables sin negar. Luego se realiza la suma de los
minitérminos así determinados.

| $A$ | $B$ | $C$ | Minitérmino | $S$ |
| -- | -- | -- | -- | -- |
| 0 | 0 | 0 | $\overline A\cdot\overline B\cdot\overline C$ | 1 |
| 0 | 0 | 1 | $\overline A\cdot\overline B\cdot C$ | 0 |
| 0 | 1 | 0 | $\overline A\cdot B\cdot\overline C$ | 0 |
| 0 | 1 | 1 | $\overline A\cdot B\cdot C$ | 1 |
| 1 | 0 | 0 | $A\cdot\overline B\cdot\overline C$ | 0 |
| 1 | 0 | 1 | $A\cdot\overline B\cdot C$ | 1 |
| 1 | 1 | 0 | $A\cdot B\cdot\overline C$ | 1 |
| 1 | 1 | 1 | $A\cdot B\cdot C$ | 0 |

**Ejemplo:** supongamos que la tabla corresponde al funcionamiento de un
circuito cuya salida es 1 cuando sus entradas tienen un número par de unos, o
ninguna entrada es uno.

Cada una de las sumas con todas las variables en juego (o sus negaciones
individuales) se denomina maxitérmino.

```math
\mathrm{FND}=\overline A\,\overline B\,\overline C+\overline A BC+A\overline B C+AB\overline C
```

<!-- Fin de la página 29 del PDF fuente. -->

| $A$ | $B$ | $C$ | Maxitérmino | $S$ |
| -- | -- | -- | -- | -- |
| 0 | 0 | 0 | $A+B+C$ | 1 |
| 0 | 0 | 1 | $A+B+\overline C$ | 0 |
| 0 | 1 | 0 | $A+\overline B+C$ | 0 |
| 0 | 1 | 1 | $A+\overline B+\overline C$ | 1 |
| 1 | 0 | 0 | $\overline A+B+C$ | 0 |
| 1 | 0 | 1 | $\overline A+B+\overline C$ | 1 |
| 1 | 1 | 0 | $\overline A+\overline B+C$ | 1 |
| 1 | 1 | 1 | $\overline A+\overline B+\overline C$ | 0 |

Para hallar la **Forma Normal Conjuntiva** (FNC) de una función a partir de su
tabla de verdad, en las filas donde la función vale cero, se forman las sumas de
todas las variables reemplazando los unos de cada combinación de valores por sus
respectivas variables negadas, y los ceros por sus correspondientes variables
sin negar. Luego, se realiza el producto de los maxitérminos así obtenidos.
Teniendo en cuenta el ejemplo anterior, la FNC que obtendríamos sería:

$$
F=(A+B+\overline C)(A+\overline B+C)(\overline A+B+C)(\overline A+\overline B+\overline C)
$$

## 6. DIAGRAMAS DE KARNAUGH

El diagrama de Karnaugh permite determinar entre las expresiones del tipo suma
de productos o productos de sumas, las más simples, correspondiéndoles circuitos
que presentan el menor número de compuertas y/o entradas por compuerta.

### Método general de minimización

1. Representación de la función a minimizar, que debe ser del tipo suma de
   productos (también puede ser producto de sumas).

1. Agrupamiento de todas las celdas en grupos que sean potencia de 2 (1, 2, 4 u
   8\) sin dejar ninguna libre, buscando el menor número posible de agrupamientos
   (máxima cantidad de elementos agrupados).

1. Eliminación de variables de modo de obtener sumandos que contengan el menor
   número posible de variables.

<!-- Fin de la página 30 del PDF fuente. -->

### Ejemplo Nº 4

Dada la siguiente función F:

```math
F=\overline B DC+\overline A\,\overline B D+\overline B D+B\overline C D+\overline A BCD
```

Se pide:

1. Obtener la tabla de verdad.
1. Simplificar utilizando diagramas de Karnaugh.

| A | B | C | D | F |
| -- | -- | -- | -- | -- |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 1 | 1 |
| 0 | 0 | 1 | 0 | 0 |
| 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 0 | 1 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | 1 | 1 |
| 1 | 1 | 0 | 0 | 0 |
| 1 | 1 | 0 | 1 | 1 |
| 1 | 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 | 0 |

![Figura del original (figura-0031-09)](../../../resources/2019/autoestudio/figura-0031-09.png)

Los diagramas de las figuras 2, 3 y 4 indican tres maneras diferentes de agrupar
las celdas del diagrama de la figura 1, que representa la función original.
Comparadas entre sí las figuras 3 y 4 presentan el mínimo número de
agrupamientos, y además, entre estos dos diagramas, el de la figura 4 contiene
un agrupamiento con mayor número de celdas, resultando así la función mínima:

$$
F=\overline A D+\overline C D+\overline B D
$$

<!-- Fin de la página 31 del PDF fuente. -->

### Ejemplo Nº 5

Podemos observar que el ejemplo 1 resuelto por las leyes del algebra de boole,
ahora es resuelto por mapas de Karnaugh y se obtiene la misma función.

### Ejemplo Nº 6

![Figura del original (figura-0032-05)](../../../resources/2019/autoestudio/figura-0032-05.png)

Podemos observar que el ejemplo 2 resuelto por las leyes del algebra de boole,
ahora es resuelto por mapas de Karnaugh y se obtiene la misma función.

![Figura del original (figura-0032-07)](../../../resources/2019/autoestudio/figura-0032-07.png)

$$
F=A+\overline D
$$

### 6.1. DIAGRAMAS DE KARNAUGH PARA 5 VARIABLES

### METODOLOGÍA DE MINIMIZACIÓN

La minimización de funciones puede efectuarse considerando primero diagramas de
cuatro variables en forma independiente, para luego enlazar las celdas cuyos
“unos” ocupan la misma posición en dos diagramas adyacentes; por último se
agrupan las celdas correspondientes a “unos” ubicados igualmente en los cuatro
diagramas.

Abajo, en figura 5 se definen las coordenadas de las 32 combinaciones posibles
de un diagrama para funciones de 5 variables.

<!-- Fin de la página 32 del PDF fuente. -->

### Ejemplo Nº 7

Dada la siguiente función F simplificarla utilizando el diagrama de Karnaugh:

```math
\begin{aligned}
F={}&\overline A\overline B\overline C\overline D\overline E+\overline A\overline B\overline CD\overline E+\overline A\overline BC\overline D\overline E+\overline ABC\overline D\overline E+\overline AB\overline CD\overline E
\\ &+\overline AB\overline C\overline D\overline E+AB\overline CD\overline E+AB\overline C\overline D\overline E+A\overline B\overline CD\overline E+A\overline B\overline C\overline D\overline E
\\ &+\overline A\overline B\overline C\overline DE+\overline AB\overline C\overline DE+\overline A\overline BC\overline DE+\overline ABC\overline DE+ABC\overline DE
\\ &+ABCDE+A\overline B\overline C\overline DE
\end{aligned}
```

![Figura del original (figura-0033-05)](../../../resources/2019/autoestudio/figura-0033-05.png)

Puesto que en una mitad del diagrama será E = 0 y en la otra E = 1, para
facilitar su manejo se lo dividirá en dos diagramas de 4 variables como muestra
la figura 6. La función obtenida de la figura 6 es:

```math
F=\overline C\,\overline E+ABCE+A\overline D\,\overline E+\overline A D\overline E+\overline B\,\overline C\,\overline D
```

> **Errata del original:** la expresión resultante impresa no coincide con la
> función inicial. Por ejemplo, para $A=1,B=0,C=1,D=0,E=0$, la función inicial
> vale 0 y la expresión resultante vale 1. Se conservan ambas expresiones como
> están impresas en la página 33.

<!-- Fin de la página 33 del PDF fuente. -->

### 6.2. DIAGRAMAS DE KARNAUGH PARA 6 VARIABLES

Siguiendo una metodología similar a la utilizada en los diagramas con 5
variables, las 64 combinaciones de una función de 6 variables pueden
determinarse en 4 diagramas de 4 variables, como se indica en la figura 7.

### Ejemplo Nº 8

![Figura del original (figura-0034-05)](../../../resources/2019/autoestudio/figura-0034-05.png)

La función resultante de la figura 7 es:

```math
F=\overline A\,\overline B\,\overline C+A\overline C E+BC\overline D F+\overline C D\overline E\,\overline F+A\overline B C\overline D E\overline F
```

### 7. Funciones no definidas totalmente

Si bien las salidas de un circuito combinacional de “n” entradas, responden a
cada una de las 2<sup>n</sup> combinaciones distintas que pueden aparecer en
dichas entradas, a veces solo se utilizan realmente un número menor
combinaciones. Las combinaciones que no se utilizan pueden valer indistintamente
1 o 0, y se indican con una “x”.

Las funciones que pueden valer indistintamente 1 o 0 para una o más
combinaciones de valores de sus variables, se conocen como “funciones no
totalmente definidas”. Ver ejemplo Nº 9.

<!-- Fin de la página 34 del PDF fuente. -->

### Problemas con circuitos combinacionales

Dados ciertos requisitos expresados en lenguaje corriente, la realización de un
circuito lógico que lo satisfaga requiere generalmente los siguientes pasos:

1. descomposición del enunciado del problema en el menor numero posible de
   enunciados simples susceptibles de ser representados por variables lógicas.
   De este modo se operará con una cantidad menor de variables, que serán las
   entradas del circuito buscado.

1. confección de la tabla de funcionamiento, en la que se anotará para cada
   combinación de valores lógicos de las variables, el resultado o valor que la
   misma debe producir en las salidas, de acuerdo con los requisitos del
   problema.

1. minimización: a fin de obtener una expresión de la que resulte un circuito
   sencillo.

1. construcción del circuito a partir de la expresión minimizada.

### Ejemplo Nº 9

Se tienen diez teclas numeradas del 0000 al 1001 y se requiere un circuito
lógico cuya salida verifique, según la tecla que se oprima, si la misma presenta
o no un número impar de “unos”, conforme indica siguiente tabla:

| $A$ | $B$ | $C$ | $D$ | $Z$ |
| -- | -- | -- | -- | -- |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 1 | 1 |
| 0 | 0 | 1 | 0 | 1 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | X |
| 1 | 0 | 1 | 1 | X |
| 1 | 1 | 0 | 0 | X |
| 1 | 1 | 0 | 1 | X |
| 1 | 1 | 1 | 0 | X |
| 1 | 1 | 1 | 1 | X |

![Diagrama de Karnaugh del Ejemplo 9](../../../resources/2019/autoestudio/ejemplo-09-karnaugh.png)

Solo deben tomarse las «X» que sirvan para aumentar el tamaño de los grupos que
se obtendrían sin ellas. No deben formarse grupos que contengan solo «X», porque
para estos se consideran las «X» como ceros.

```math
F=B\overline C\,\overline D+\overline A\,\overline B\,\overline C D+BCD+A\overline D+\overline B C\overline D
```

### EJEMPLO Nº 10

Diseñe un circuito combinacional que controle si un número de cuatro bits es
válido en el código de Gray.

| A | B | C | D | F |
| -- | -- | -- | -- | -- |
| 0 | 0 | 0 | 0 | 1 |
| 0 | 0 | 0 | 1 | 1 |
| 0 | 0 | 1 | 0 | 1 |
| 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 |
| 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 0 | 1 | 1 |
| 1 | 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 | 0 |

![Figura del original (figura-0035-15)](../../../resources/2019/autoestudio/figura-0035-15.png)

$$
F=\overline A+B\overline C
$$

<!-- Fin de la página 35 del PDF fuente. -->

## Erratas del original

Las notas de transcripción identifican el logaritmo de 10 (p. 9), la
concatenación AIKEN de 345 (p. 10), el rótulo de paridad $p_3$ (p. 20), la fila
repetida de NOR (p. 26), la ley de idempotencia (p. 27) el cambio de variable en
el Ejemplo 2 (p. 28) y la discrepancia del Ejemplo 7 (p. 33). Las afirmaciones
históricas y las convenciones de tamaño de palabra se conservan como material de
su edición.

Cobertura: portada (p. 1); texto y ejercicios (pp. 2–21); continuación de
bibliografía (p. 22); circuitos (pp. 23–24); página 25 sin contenido didáctico;
compuertas y ejemplos (pp. 26–35).
