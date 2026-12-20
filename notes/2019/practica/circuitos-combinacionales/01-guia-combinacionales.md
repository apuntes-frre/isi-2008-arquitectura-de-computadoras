# Guía de Trabajos Prácticos — Circuitos Combinacionales

> ARQUITECTURA DE COMPUTADORAS
>
> CICLO LECTIVO: 2.018
>
> CIRCUITOS COMBINACIONALES
>
> GUIA DE TRABAJOS PRACTICOS DE CLASE. GUIA DE EJERCICIOS COMPLEMENTARIOS.
>
> Año 2018

Fuente: `01-GuiaCombinacionales.pdf` (8 páginas, U.T.N. F.R.Re.). La cabecera y
el pie de cada página del original no se repiten; ver
[«Notas sobre el original»](#notas-sobre-el-original).

## Contenido

- [Trabajos Prácticos de Clase](#trabajos-pr%C3%A1cticos-de-clase)
  - [Ejercicio 1](#ejercicio-1)
  - [Ejercicio 2](#ejercicio-2)
  - [Ejercicio 3](#ejercicio-3)
  - [Ejercicio 4](#ejercicio-4)
  - [Ejercicio 5](#ejercicio-5)
  - [Ejercicio 6](#ejercicio-6)
  - [Ejercicio 7](#ejercicio-7)
  - [Ejercicio 8](#ejercicio-8)
  - [Ejercicio 9](#ejercicio-9)
  - [Ejercicio 10](#ejercicio-10)
  - [Ejercicio 11](#ejercicio-11)
  - [Ejercicio 12](#ejercicio-12)
- [Ejercicios Complementarios](#ejercicios-complementarios)
  - [Ejercicio 1](#ejercicio-1-1)
  - [Ejercicio 2](#ejercicio-2-1)
  - [Ejercicio 3](#ejercicio-3-1)
  - [Ejercicio 4](#ejercicio-4-1)
  - [Ejercicio 5](#ejercicio-5-1)
  - [Ejercicio 6](#ejercicio-6-1)
  - [Ejercicio 7](#ejercicio-7-1)
  - [Ejercicio 8](#ejercicio-8-1)
  - [Ejercicio 9](#ejercicio-9-1)
  - [Ejercicio 10](#ejercicio-10-1)
  - [Ejercicio 11](#ejercicio-11-1)
  - [Ejercicio 12](#ejercicio-12-1)
  - [Ejercicio 13](#ejercicio-13)
  - [Ejercicio 14](#ejercicio-14)
  - [Ejercicio 15](#ejercicio-15)
  - [Ejercicio 16](#ejercicio-16)
  - [Ejercicio 17](#ejercicio-17)
  - [Ejercicio 18](#ejercicio-18)
  - [Ejercicio 19](#ejercicio-19)
  - [Ejercicio 20](#ejercicio-20)
  - [Ejercicio 21](#ejercicio-21)
  - [Ejercicio 22](#ejercicio-22)
  - [Ejercicio 23](#ejercicio-23)
  - [Ejercicio 24](#ejercicio-24)
- [Notas sobre el original](#notas-sobre-el-original)

## Trabajos Prácticos de Clase

### Ejercicio 1

Escriba la tabla de verdad de las funciones OR, NOR, AND, NAND, OR-EXCLUSIVA.

| A | B | OR | NOR | AND | NAND | OR-EX |
| -- | -- | -- | -- | -- | -- | -- |
| 0 | 0 | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| 0 | 1 | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| 1 | 0 | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| 1 | 1 | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |

### Ejercicio 2

Dada la siguiente tabla de verdad; con variables de entradas A, B, C y salidas
X, Y, Z . Se solicita:

- a.- Obtener la función booleana como producto de sumas.
- b.- Obtener la función booleana como suma de productos.
- c.- Construir el diagrama de subconjuntos. (Diagramas de Karnaught)
- d.- Construir el circuito simplificado.

| A | B | C | X | Y | Z |
| -- | -- | -- | -- | -- | -- |
| 0 | 0 | 0 | 0 | 1 | 1 |
| 0 | 0 | 1 | 1 | 1 | 0 |
| 0 | 1 | 0 | 0 | 1 | 0 |
| 0 | 1 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 | 1 | 1 |
| 1 | 1 | 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 1 | 1 |

### Ejercicio 3

Dada la siguiente tabla de verdad; con variables de entradas X, Y, Z y salidas
C, S . Se solicita:

- a.- Obtener la función booleana como producto de sumas.
- b.- Obtener la función booleana como suma de productos.
- c.- Construir el diagrama de subconjuntos. (Diagramas de Karnaught)
- d.- Construir el circuito simplificado.

| X | Y | Z | C | S |
| -- | -- | -- | -- | -- |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 1 |

La página incluye, a la derecha de la tabla anterior, una segunda tabla:

| X | Y | C | S |
| -- | -- | -- | -- |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 |

### Ejercicio 4

Obtener una salida S igual a la del siguiente circuito, pero utilizando
únicamente compuertas NAND (el menor número posible).

![Circuito con entradas D, C, B y A y salida S: una AND de D y C; una OR de esa salida con B; una AND de esa salida con A; una AND de D y B; y una OR final de las dos últimas AND, que da S.](img/comb-003-003.png)

### Ejercicio 5

Simplificar la siguiente expresión, utilizando el método de las reglas del
álgebra de Boole, explique en cada paso la ley utilizada. Compruebe con el
método de Karnaught:

```math
F = A \cdot \overline{B} \cdot C \cdot \overline{D} + \overline{A} \cdot B \cdot C \cdot \overline{D} + A \cdot \overline{B} \cdot \overline{C} \cdot D + \overline{A} \cdot B \cdot \overline{C} \cdot D
```

### Ejercicio 6

Simplifique la siguiente expresión utilizando los teoremas del Algebra de Boole.
Compruebe con el método de Karnaught. Luego transformarlo a un circuito NOT –
NOR

```math
F = A \cdot D + B \cdot C \cdot D + \overline{A} \cdot C + \overline{A} \cdot \overline{B} \cdot \overline{C} \cdot \overline{D} + A \cdot C
```

### Ejercicio 7

Simplifique las siguientes expresiones utilizando las leyes del Algebra de BOOLE
y dibuje el circuito correspondiente. Indique en cada paso la ley aplicada.

```math
Z = \left(\overline{A \cdot B + C \cdot D}\right) \cdot A \cdot D + B \cdot C \cdot D + A \cdot C + \overline{B \cdot C}
```

### Ejercicio 8

Un circuito combinacional tiene cuatro entradas y una salida; la salida es
verdadera cuando:

- Todas las entradas son iguales a 1.
- Ninguna de las entradas es igual a 1.
- Un número impar de entradas son iguales a 1.

Se solicita:

- a.- Obtener la tabla de verdad.
- b.- Obtener la función booleana como producto de sumas.
- c.- Obtener la función booleana como suma de productos.
- d.- Construir el diagrama de subconjuntos. (Diagramas de Karnaught)
- e.- Construir el circuito simplificado.

### Ejercicio 9

Diseñe un circuito combinacional que convierta un dígito decimal del código BCD
en el código AIKEN.

### Ejercicio 10

Diseñe un circuito combinacional que genere los bits de paridad, según el método
de Hamming para 4 bits de información.

### Ejercicio 11

Diseñe un circuito que compare dos números de 4 bits (A y B). El circuito deberá
tener tres salidas que indiquen si A > B, si A < B o si A = B.

### Ejercicio 12

Construir un circuito combinacional cuya entrada es un número de 4 bits y cuya
salida es el complemento a la base del número de entrada.

## Ejercicios Complementarios

### Ejercicio 1

Simplifique la función F tanto como sea posible utilizando el método de las
reglas del álgebra de Boole, explique en cada paso la ley utilizada. Compruebe
con el método de Karnaught

- a.
  $`\displaystyle F = U\overline{A}Y + (U\overline{A}E + A\overline{U})\left[E(A + U) + \overline{E}A + \overline{E}U\overline{A}\right]`$
- b.
  $`\displaystyle F = (U + \overline{A}\,\overline{U})\left[UE + U\overline{E}(A + \overline{A})\right]`$

El PDF agrega, debajo del inciso b y sin rótulo, esta tercera expresión (en el
original es una imagen):

```math
F = X\overline{Z}Y + \left(X\overline{Z}Y + Z\overline{X}\right)\left[Y(Z + X) + \overline{Y}Z + \overline{Y}X\overline{Z}\right]
```

### Ejercicio 2

Demuestre que:

- a.
  $`\displaystyle (A + B)(\overline{A} + C)(B + C) = (A + B)(\overline{A} + C)`$
- b.
  $`\displaystyle (AB + O + D)(\overline{O} + D)(\overline{O} + D + E) = AB\,\overline{O} + D`$

### Ejercicio 3

Realice

- a. un inversor a partir de compuertas NOR
- b. una OR a partir de compuertas NOR
- c. una AND a partir de compuertas NOR
- d. una AND a partir de compuertas NAND

### Ejercicio 4

Se necesita diseñar un inversor (NOT); pero solo dispone de compuertas XOR
¿Puede realizar el diseño? Justifique su respuesta.

### Ejercicio 5

Diseñe un circuito combinacional que detecte un error en la representación de un
dígito decimal representado en BCD. En otras palabras, obtenga un diagrama
lógico cuya salida sea 1 cuando las entradas contienen una combinación no usada
en el código BCD.

### Ejercicio 6

Diseñe un circuito combinacional que convierta un dígito decimal del código 8,
4, -2, -1 en el código BCD.

### Ejercicio 7

Diseñe un circuito combinacional que convierta un dígito decimal del código BCD
en el código exceso en 3.

### Ejercicio 8

Diseñar un circuito de 4 entradas y 4 salidas tal que transforme una entrada
Binaria en una salida GRAY.

### Ejercicio 9

Diseñar un circuito de 4 entradas y 4 salidas tal que convierta un dígito
decimal del código BCD en el código [2 4 2 1].

### Ejercicio 10

Es necesario multiplicar dos números binarios, cada uno de dos bits de largo,
con objeto de formar su producto en binario. Los dos números se representan por
las entradas A1, A0 y B1, B0, donde el subíndice 0 denota el bit menos
significativo.

- Determine el número de líneas de salidas requeridas.
- Encuentre las expresiones booleanas simplificadas para cada salida.

### Ejercicio 11

Se tienen dos números de dos bits cada uno, para lo cual, se requiere un
circuito combinacional que utilice esos números como entrada para realizar el
cálculo de las siguientes operaciones lógicas:

- OR
- AND
- XOR
- NOR
- NAND

![Caja rotulada C.C. con cuatro entradas a la izquierda (A1, A2, B1, B2) y cinco salidas a la derecha (OR, AND, XOR, NOR, NAND).](img/comb-005-005.png)

### Ejercicio 12

En una Organización los cuatro socios se distribuyen las acciones según A=45%,
B=30%, C=15% y D=10%. Cada miembro tiene un porcentaje de voto igual a su número
de acciones. Para aprobar una moción los votos afirmativos deben superar el 50
\%. Si los votos superan el 30% pero no alcanza el 50% requerido para su
aprobación se la deja pendiente, y si igual o inferior a 30% se descarta la
moción. Diseñar un Circuito Combinacional para resolver el problema.

### Ejercicio 13

Diseñe un circuito combinacional que tome un número de 5 bits (A4, A3, A2, A1,
A0) y produzca una salida Y que sea verdadera si la entrada presenta un número
primo.

### Ejercicio 14

Diseñe un circuito combinacional que tome un número de 5 bits (A4, A3, A2, A1,
A0) y produzca una salida Y que sea verdadera si la entrada es múltiplo de 3.

### Ejercicio 15

Diseñe un circuito combinacional para controlar el funcionamiento de dos motores
M1 y M2. Para ello se posee tres interruptores A, B y C, y su funcionamiento es
el siguiente:

1. Si A está cerrado y los otros dos no, se activa M1.
1. Si C está cerrado y los otros dos no, se activa M2.
1. Si los tres interruptores están cerrados se activan M1 y M2.

Para el resto de condiciones los motores estarán parados.

### Ejercicio 16

Un circuito combinacional posee cuatro entradas para su control: A, B, C y D. El
circuito indica que esta encendido cuando están cerrados 3 y sólo 3 de ellos.
Construir el esquema lógico mediante compuertas NOR.

### Ejercicio 17

Diseñe un circuito combinacional con un total de 4 entradas (A4, A3, A2, A1) y 3
salidas (Z2, Z1, Z0). La salida del circuito representa el equivalente binario
al número del subíndice de la entrada activa (1 lógico). Puesto que
simultáneamente puede haber varias entradas activas se fijará prioridad a la
entrada activa de menor subíndice. En el caso de que ninguna de las entradas se
encuentre activa, a la salida se obtiene el equivalente binario del decimal “5”.
Realizar el circuito lógico mediante puertas NAND de 2 entradas. Ejemplo:

![Tabla de ejemplo con las columnas A4, A3, A2, A1, Z2, Z1 y Z0 y una fila: A4 = 1, A3 = 0, A2 = 1 (resaltada), A1 = 0, Z2 = 0, Z1 = 1, Z0 = 0 (resaltadas). Bajo las salidas, el rótulo «2 (subíndice)».](img/comb-005-006.png)

### Ejercicio 18

Se desea diseñar un circuito que sirva de interfaz entre dos computadoras, que
permita transmitir desde la computadora 1 a la computadora 2 las primeras cuatro
letras del alfabeto.

![Diagrama de bloques: la computadora 1 envía las líneas x1, x2 y x3 a la interfaz, que entrega y1 e y2 a la computadora 2. Debajo, dos tablas de códigos para las letras a, b, c y d: x1 = 1 1 0 1, x2 = 0 1 0 1, x3 = 0 x x 1; y1 = 0 0 1 1, y2 = 0 1 0 1.](img/comb-006-007.png)

Como se observa en el diagrama, la computadora 1 utiliza un código de
representación de 3 bits y la computadora 2 utiliza un código de representación
de 2 bits. La interfaz a diseñar tendrá como función la de modificar el código
de las letras.

### Ejercicio 19

A los lados de un río hay un hombre (H), un lobo (L), una oveja (V) y un repollo
(R). El hombre no está hambriento, luego no tiene la menor intención de comer
nada, pero además tampoco permite que ninguno de los demás coma. El lobo y la
oveja sí que están hambrientos, pero el lobo (exclusivamente carnívoro) no podrá
comerse a la oveja si el hombre está en su misma orilla y lo mismo le sucederá a
la oveja (exclusivamente vegetariana) con el repollo. Se pide:

- Hallar la tabla de verdad de la función Fc (H,L,V,R) sabiendo que debe valer 1
  si alguien ha comido a alguien o; a algo. Cero 0 en caso contrario.
  Sugerencia: codificar las variables con 1 para la orilla izquierda y 0 para la
  derecha.
- Expresar la función en forma de producto de maxitérminos.
- Simplificar la función dejándola en forma de producto de sumas con variables
  simples, utilizando el método más conveniente.
- Materializar la función empleando únicamente puertas NOR (de dos o más
  entradas) e inversores.

### Ejercicio 20

Se desea controlar dos bombas B1 y B2 de acuerdo con el nivel de líquido
existente en un depósito. Su funcionamiento ha de ser tal como se indica a
continuación: Cuando el nivel de líquido se encuentra comprendido entre los dos
sensores “c” y “d”, debe funcionar la bomba B1 (o B2 si la temperatura de su
motor alcanza un cierto límite prefijado), y se detiene cuando se activa el
sensor “d”. Si el nivel de líquido se encuentra por debajo de “c” se deben de
activar ambas bombas. En caso de funcionamiento anormal de los sensores del
depósito (se active “d” cuando no lo esté “c”), ambas bombas se pararán. Además,
ambas bombas cuentan con sendos detectores de temperatura “a” y “b” para B1 y B2
respectivamente, de forma que si la temperatura de su motor supera un cierto
límite, el detector se activará y la correspondiente bomba se debe parar de
forma automática.

![Esquema de un depósito con los sensores de nivel «d» (arriba) y «c» (abajo), dos bombas B1 y B2 con sus detectores de temperatura «a» y «b», y el pozo.](img/comb-006-008.png)

Se pide diseñar el circuito de control según el orden siguiente:

- Definir cuáles son las variables de entrada y de salida.
- Obtener la tabla de verdad que represente el funcionamiento del circuito.
- Expresar las funciones en forma de minitérminos y simplificarlas por Karnaugh.
- Implementar el circuito de control de la señal B1con puertas NAND.
- Implementar el circuito de control de la señal B2 con puertas NOR.

### Ejercicio 21

El esquema de la figura representa el sistema de llenado de dos depósitos de
combustible. Para el control de este sistema se dispone de una electroválvula de
cierre y otra de selección de depósito gobernadas por las señales digitales X e
Y respectivamente. Cuando la señal X está a “0” la electroválvula de entrada se
abre y cuando está a “1” se cierra. La electroválvula de selección de depósito
dirige todo el caudal de entrada al depósito 1 cuando la señal Y está a “0” y al
depósito 2 en caso contrario. Para el control del nivel de los depósitos se han
dispuesto cuatro detectores de nivel a, b, c y d. Estos detectores proporcionan
una señal digital que toma valor “1” cuando el nivel de combustible sube por
encima de la posición del sensor y permanece a “0” en otro caso. Los detectores
a y c indican el nivel mínimo de los depósitos, mientras que b y d el nivel
máximo.

![Esquema del llenado de dos depósitos: una entrada con la electroválvula X y el selector Y reparte el caudal al depósito 1 (detectores b arriba y a abajo) o al depósito 2 (detectores d arriba y c abajo).](img/comb-007-009.png)

El comportamiento deseado para el sistema de control debe cumplir las siguientes
reglas:

- Si ambos depósitos están por debajo del mínimo el caudal de entrada debe
  dirigirse al depósito 1.
- Si ambos depósitos están a medias (por encima del mínimo y por debajo del
  máximo) el caudal de entrada debe dirigirse también al depósito 1.
- Si se alcanza el nivel máximo en los dos depósitos se debe cerrar la
  electroválvula de entrada.
- En caso de que el nivel detectado en un depósito sea superior al del otro el
  caudal de entrada se dirigirá al depósito más vacío.
- En caso de detección anómala de nivel (nivel por encima del máximo y por
  debajo del mínimo simultáneamente en alguno de los depósitos) se cerrará la
  electroválvula de entrada por seguridad.
- Cuando la electroválvula de entrada está cerrada el valor de la señal de
  selección de depósito es irrelevante.

Determinar la tabla de verdad del circuito necesario para el gobierno de las
señales X e Y a partir de los niveles de a, b, c y d. Realizar el circuito de
control.

### Ejercicio 22

Diseñe un circuito combinacional que responda al comportamiento de la siguiente
tabla. El mismo indica los tipos de monedas a ingresar (y la combinación de
ellos indica su monto) y como salida el vuelto que la máquina expendedora de
tickets tiene que dar a cambio. Basándose en la tabla, se solicita
simplificación y circuito asociado.

En el original la tabla es una imagen. Sus columnas llevan el rótulo PAGO (0,10
→ A, 0,25 → B, 0,50 → C, 1,00 → D) y VUELTO (0,10 → W, 0,25 → X, 0,50 → Y, 1,00
→ Z).

| PAGO 0,10 (A) | PAGO 0,25 (B) | PAGO 0,50 (C) | PAGO 1,00 (D) | VUELTO 0,10 (W) | VUELTO 0,25 (X) | VUELTO 0,50 (Y) | VUELTO 1,00 (Z) |
| -- | -- | -- | -- | -- | -- | -- | -- |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 |
| 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 |
| 0 | 0 | 1 | 1 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |
| 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 |
| 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 |
| 1 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 1 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |

### Ejercicio 23

En un proceso de evaluación de calidad de un software se utilizan cuatro
parámetros para evaluar su calidad. Para eso se analizan cada módulo de programa
con las siguientes consideraciones:

- (A) Tiempo: Si el modulo fue desarrollado en menos de 8 (1) horas o en un
  tiempo superior (0).
- (B) Errores: Si contiene errores de sintaxis (1) o está bien escrito (0).
- (C) Respuesta a los requisitos: Si cumple exactamente con el objetivo (1) del
  programa o no (0).
- (D) Reutilización de código: Si el código escrito puede ser reutilizado en
  otras aplicaciones (1) o no (0).

Se solicita la confección de un circuito combinacional que nos devuelva como
resultado una evaluación del software, la cual nos interesa conocer los
siguientes resultados:

- (Z1) Programa aceptado: Se realizó en menos de 8hs, no tiene errores, cumple
  con el objetivo y se puede reutilizar.
- (Z2) Programa rechazado: Contiene errores y no cumple con el objetivo para el
  cual fue desarrollado.
- (Z3) Programa a revisión: Si el tiempo utilizado es inferior a 8hs, pero no es
  reutilizable y contiene errores de programación.

Para esto se pide:

1. Tabla de comportamiento
1. Ecuaciones de salidas simplificadas

Circuito Combinacional asociado.

### Ejercicio 24

Utilizando el álgebra de Boole hallar la forma simplificada de las siguientes
funciones:

## Notas sobre el original

- Cada página del PDF lleva la cabecera «Arquitectura de Computadoras — U.T.N.
  F.R.Re. — Guía de Trabajos Prácticos — Circuitos Combinacionales» y el pie
  «Año 2018 — Página Nro. N». No se repiten.
- La portada escribe «2.018» y los títulos «GUIA» sin acento; se conservó. Las
  grafías «Karnaught», «Algebra», «B1con», «modulo» y «esta encendido» son del
  original.
- La viñeta del título «Ejercicios Complementarios» es una flecha «←» en el
  original.
- Las expresiones de los ejercicios 5, 6 y 7 y la tercera expresión del
  ejercicio complementario 1 son imágenes en el PDF; se transcribieron a LaTeX y
  se retiraron las imágenes. La tabla del ejercicio complementario 22 también es
  una imagen y se transcribió como tabla.
- En el ejercicio complementario 2 b el original escribe la letra «O» (con
  barra) donde las demás expresiones usan «C»; se conservó sin corregir.
- En el ejercicio complementario 23 el último punto del pedido («Circuito
  Combinacional asociado») no está numerado.
- El ejercicio complementario 24 enuncia «las siguientes funciones», pero el PDF
  no las incluye.
- Los ejercicios de clase y los complementarios están sin resolver en el
  original; no se resolvieron.
