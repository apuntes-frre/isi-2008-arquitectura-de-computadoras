# Guía de Trabajos Prácticos — Sistemas Numéricos

> ARQUITECTURA DE COMPUTADORAS
>
> Guía de Trabajos Prácticos Sistemas Numéricos
>
> Ing. Marcelo Karanik
>
> Damián Agostón (Becario Alumno)
>
> AUS Emiliano Ivaniszyn
>
> 2009

Fuente: `SistemasNumericos.pdf` (14 páginas, U.T.N. Facultad Regional
Resistencia). La cabecera y el pie de cada página del original no se repiten;
ver [«Notas sobre el original»](#notas-sobre-el-original).

## Contenido

- [Objetivos](#objetivos)
- [Pasaje de base por descomposición polinómica](#pasaje-de-base-por-descomposici%C3%B3n-polin%C3%B3mica)
- [Pasaje directo de bases](#pasaje-directo-de-bases)
- [Operaciones aritméticas en diferentes bases](#operaciones-aritm%C3%A9ticas-en-diferentes-bases)
- [Complemento a la base y a la base menos uno](#complemento-a-la-base-y-a-la-base-menos-uno)
- [Notas sobre el original](#notas-sobre-el-original)

## Objetivos

En la presente guía de trabajos prácticos se presentan una serie de ejercicios
resueltos y propuestos de operaciones utilizando distintos sistemas numéricos.
El objetivo de esta guía es que el alumno utilice estos trabajos prácticos a fin
de comprender la representación de la información numérica en distintas bases y
la utilización de las operaciones básicas.

Para profundizar estos temas puede remitirse a la bibliografía:

MEINADIER, J. P., *Estructura y Funcionamiento de los Computadores Digitales*.
Ed. AC. 1.975

BARTEE, T. C., *Fundamentos de computadores digitales*. Ed. Mc Graw-Hill. 1.986

GINZBURG, M.C. *Algebra de Boole aplicada a circuitos de Computación y
codificación de números*. Ed. Biblioteca Técnica Superior - Bs. As. 1.996

## Pasaje de base por descomposición polinómica

### Ejercicios resueltos

Los pasajes entre bases se pueden realizar utilizando la descomposición
polinómica del número. Por ejemplo, pasar el número 2301 de base 4 a base 10
utilizando descomposición polinómica implica tomar cada dígito decimal y
multiplicarlo por la base a la que se quiere pasar (en este caso 4) elevada a la
posición que ocupa el dígito, es decir:

2 x 4<sup>3</sup> + 3 x 4<sup>2</sup> + 0 x 4<sup>1</sup> + 1 x 4<sup>0</sup> =
177

Nota: las posiciones de los dígitos se numeran de derecha a izquierda desde 0.

Para realizar el proceso inverso (de base 10 a cualquier base) se utiliza el
método de las divisiones sucesivas. Este método consiste en tomar el número en
decimal y hacer la división ENTERA utilizando la base a la que se quiere pasar.
Para el ejemplo anterior, si se quiere pasar el número 177 a base 4 se tiene:

```text
177/4 = 44;       Resto = 1
44/4 = 11;        Resto = 0
11/4 = 2;         Resto = 3
2/4 = 0;          Resto = 2
```

Las divisiones se realizan hasta obtener como cociente el número 0. Para
reconstruir el número en base 4 se toman los RESTOS obtenidos desde el último
hasta el primero, es decir:

177 = 2301<sub>(4</sub>

Nota: Recuerde que para los resultados obtenidos ningún dígito puede alcanzar el
valor de la base, es decir, en el ejemplo ninguno de los dígitos obtenidos
alcanza el valor 4.

Esto mismo se puede hacer para cualquier base, suponiendo que se quiere pasar el
número 177 a binario, se obtendría:

```text
177/2 = 88;       Resto = 1
88/2 = 44;        Resto = 0
44/2 = 22;        Resto = 0
22/2 = 11;        Resto = 0
11/2 = 5;         Resto = 1
5/2 = 2;          Resto = 1
2/2 = 1;          Resto = 0
1/2 = 0;          Resto = 1
```

Reconstruyendo se obtiene el resultado siguiente:

177 = 10110001<sub>(2</sub>

Si elige otra base, por ejemplo base 7, debe realizar el mismo procedimiento
teniendo en cuenta que para las divisiones sucesivas debe utilizar esa base. Es
decir, si se quiere pasar a base 7 debe hacer las divisiones sucesivas con
divisor 7.

Nota: El método de pasaje por divisiones sucesivas se hace solo de sistema
decimal a cualquiera de los otros sistemas, a menos que opere en la base a la
que quiere pasar. Es decir, si desea pasar el número 177<sub>(8</sub> a base 4
debe operar en base 8.

```text
177(8 / 4(8 = 37(8;        Resto = 3
37(8 / 4(8 = 7(8;          Resto = 3
7(8 / 4(8 = 1(8;           Resto = 3
1(8 / 4(8 = 0(8;           Resto = 1
```

177<sub>(8</sub> = 1333<sub>(4</sub>

Para comprobar podemos aplicar la descomposición polinómica y pasar ambos
valores a decimal:

177<sub>(8</sub> = 1 x 8<sup>2</sup> + 7 x 8<sup>1</sup> + 7 x 8<sup>0</sup> =
127

1333<sub>(4</sub> = 1 x 4<sup>3</sup> + 3 x 4<sup>2</sup> + 3 x 4<sup>1</sup> +
3 x 4<sup>0</sup> = 127

### Ejercicios propuestos

Dados los siguientes números en las bases indicadas, pasarlos a base 10
(decimal). Luego transformar el número resultante a base binaria.

1. 2301 <sub>4)</sub>
1. 53,11<sub>(6</sub>
1. -412<sub>(8</sub>
1. 25AB<sub>(16</sub>
1. 7AC <sub>(16</sub>
1. FFF<sub>(16</sub>
1. ABF<sub>(16</sub>
1. FE0<sub>(16</sub>
1. 11010001<sub>(2</sub>
1. 732 <sub>(8</sub>
1. 7AC <sub>(16</sub>
1. 11001100101010<sub>(2</sub>

Dados los siguientes números en sistema decimal, convertirlos a las bases: 2, 7,
8, 16 expresando de forma ordenada en una tabla.

1. 1874
1. -312
1. 85
1. 824
1. 512
1. 256
1. 1500

## Pasaje directo de bases

### Ejercicios resueltos

El pasaje directo es un procedimiento que se puede realizar solamente entre
bases que, elevándolas a alguna potencia entera, dan como resultado otras bases.
Por ejemplo, si tenemos un número en base 3, podremos utilizar el procedimiento
de pasaje directo a base 9 (3<sup>2</sup>) o base 27 (3<sup>3</sup>) o cualquier
base que sea potencia de 3. Si tenemos un número en base 2 podremos utilizar
este mecanismo para pasarlo a base 4 (2<sup>2</sup>), base 8 (2<sup>3</sup>) o
base 16 (2<sup>4</sup>) o cualquier base que sea potencia de 2.

Esto significa que podremos hacer el pasaje desde:

*b*<sub>1</sub><sup>*k*</sup> = *b*<sub>2</sub>

Donde *k* representa la potencia de *b*<sub>1</sub>.

Si se tiene el número 11100011110011<sub>(2</sub> y se lo quiere pasar a base 8
(2<sup>3</sup>) el procedimiento es el siguiente:

2<sup>3</sup> = 8 → *k* = 3

El valor de *k* determina que del número original se deben hacer grupos de 3
dígitos comenzando desde la derecha del número es decir:

| 11 | 100 | 011 | 110 | 011 |
| -- | -- | -- | -- | -- |

Note que el último grupo solamente tiene dos dígitos por lo que debe completarse
con ceros.

| 011 | 100 | 011 | 110 | 011 |
| -- | -- | -- | -- | -- |

Con esta agrupación se determina cuál es el valor de cada grupo en la base a la
que se quiere pasar, en este caso 8.

| 011 | 100 | 011 | 110 | 011 |
| -- | -- | -- | -- | -- |
| 3 | 4 | 3 | 6 | 3 |

11100011110011<sub>(2</sub> = 34363<sub>(8</sub>

Si tenemos un número en una base mayor que otra, también se puede aplicar el
pasaje directo, siempre y cuando la base menor elevada a alguna potencia sea
igual la base mayor. Es decir, si tenemos un número en base 16 se puede pasar a
base 2 (2<sup>4</sup>).

En este caso, el procedimiento es inverso, se toma cada dígito de la base mayor
y se lo descompone en tantos dígitos como indica el valor de k (en nuestro
ejemplo k = 3). El número 34363<sub>(8</sub> lo podemos pasar a binario
haciendo:

| 3 | 4 | 3 | 6 | 3 |
| -- | -- | -- | -- | -- |
| 011 | 100 | 011 | 110 | 011 |

34363<sub>(8</sub> = 11100011110011<sub>(2</sub>

Nota: En ningún caso, alguno de los dígitos del resultado debe alcanzar el valor
de la base.

Otro ejemplo: pasar 34025<sub>(9</sub> a base 3.

9 = 3<sup>2</sup> → k=2

Para este caso k indica que cada dígito en base nueve debe descomponerse en 2
dígitos de base 3 (este caso corresponde al pasaje de una base mayor a una
menor). Por ende, se tiene que:

| 3 | 4 | 0 | 2 | 5 |
| -- | -- | -- | -- | -- |
| 10 | 11 | 00 | 02 | 12 |

Resultando:

34025<sub>(9</sub> = 1011000212<sub>(3</sub>

Tenga en cuenta la condición de la potencia entre bases. Esto quiere decir que
no se puede aplicar pasaje directo de base 8 a base 16, porque no existe una
potencia de 8 que dé como resultado 16 (este error suele ser común, al confundir
potencia con múltiplo). Lo que se puede hacer en este caso es usar una base
intermedia. Por ejemplo pasar 37025<sub>(8</sub> a base 16:

8<sup>k</sup> = 16 → no existe valor entero para k

Pero en este caso se cumple que:

8 = 2<sup>2</sup> → k=3

y

2<sup>4</sup> = 16 → k=4

Entonces se puede aplicar dos veces el procedimiento de pasaje directo, primero
para pasar de base 8 a binario con k = 3:

| 3 | 7 | 0 | 2 | 5 |
| -- | -- | -- | -- | -- |
| 011 | 111 | 000 | 010 | 101 |

37025<sub>(8</sub> = 0111110000101001<sub>(2</sub>

Ahora aplicamos el pasaje de binario a hexadecimal, pero con k = 4 en este caso:

| 0011 | 1110 | 0001 | 0101 |
| -- | -- | -- | -- |
| 3 | E | 1 | 5 |

Resultando:

0111110000101001<sub>(2</sub> = 3E15<sub>(16</sub>

Resumiendo: 37025<sub>(8</sub> = 3E15<sub>(16</sub>

### Ejercicios propuestos

Realizar las conversiones indicadas utilizando las propiedades de las bases ( )

1. 34025<sub>(9</sub> a base tres
1. AB4<sub>(16</sub> a base dos
1. 347<sub>(8</sub> a base dos
1. 1200<sub>(3</sub> a base nueve
1. 110010101100010<sub>(2</sub> a base dieciséis
1. 1011110101011<sub>(2</sub> a base ocho

Pasar los siguientes números a la base indicada de forma directa ( ):

De Hexadecimal a Binario:

1. ABAC<sub>(16</sub>
1. FAC<sub>(16</sub>
1. C1A<sub>(16</sub>
1. 111<sub>(16</sub>
1. 8A2<sub>(16</sub>
1. 4B<sub>(16</sub>

De Octal a Binario:

1. 470<sub>(8</sub>
1. 111<sub>(8</sub>
1. 220<sub>(8</sub>
1. 40<sub>(8</sub>
1. 3120<sub>(8</sub>
1. 654<sub>(8</sub>

De Binario a Octal y a Hexadecimal:

1. 11110001<sub>(2</sub>
1. 10100111<sub>(2</sub>
1. 11101000110<sub>(2</sub>
1. 1000001<sub>(2</sub>
1. 1000000100<sub>(2</sub>

De hexadecimal a octal y a base 4:

1. 12AB<sub>(16</sub>
1. BAAB<sub>(16</sub>
1. 1C4B<sub>(16</sub>
1. 7777<sub>(16</sub>

## Operaciones aritméticas en diferentes bases

Las operaciones aritméticas pueden ser abstraídas de la base que se esté
utilizando. Esto significa que independientemente de la base con la que se
opere, los procedimientos son los mismos, solamente se debe tener cuidado con la
representación de los números. De esta manera, utilizando sistemas numéricos
posicionales, la suma, la resta, la multiplicación, división y las demás
operaciones se realizan teniendo en cuenta los mismos algoritmos utilizados en
decimal. A partir de aquí se muestran algunos ejemplos y se proponen algunos
ejercicios para realizar con distintas bases.

### Ejercicios resueltos

Resoluciones de operaciones aritméticas en diferentes bases numéricas:

<strong>Binario (suma)</strong>

```text
        1   1   1   1
        1   1   1   0   1(2
  +
        1   0   1   1   1(2
    ---------------------
    1   1   0   1   0   0(2
```

<strong>Binario (multiplicación)</strong>

```text
        1   0   0   1(2
            x   1   1(2
    ---------------------
        1   0   0   1(2
  +
    1   0   0   1(2
    ---------------------
    1   1   0   1   1(2
```

<strong>Octal (suma)</strong>

```text
    0   1
    2   2   7(8
  +
    5   2   2(8
    -------------
    7   5   1(8
```

<strong>Octal (multiplicación)</strong>

```text
            2   2   2   1(8
            x   1   2   7(8
    -------------------------
        1   7   7   6   7(8
  +
        4   4   4   2(8
  +
    2   2   2   1(8
    -------------------------
    3   0   6   5   0   7
```

### Ejercicios propuestos

Realizar las siguientes operaciones aritméticas en los sistemas numéricos
indicados y verificar los resultados usando el sistema decimal.

Binario

1. 1011101 + 1100111
1. 11101 + 10111
1. 11101 + 10101 + 10111
1. 1001 - 10010
1. 1011 - 10101101
1. 1010111 * 1011
1. 111 * 101
1. 1001 * 11
1. 1011101011010 / 110
1. 111001001 / 101
1. 1010 / 10
1. (111001 + 1010) / 111
1. (110011 * 11) - 100010

Octal

1. 1532 + 125
1. 227 + 522
1. 771 + 231 + 111
1. 2121 - 5342
1. 2543 – 1756
1. 10217 * 743
1. 2221 * 127
1. 2323 / 43
1. 56 / 3
1. (127 + 415) – 512
1. (124 * 16) / 12

Base doce

1. 5689 + 14A42
1. 4A2 – 9
1. 89A3 – 18
1. 145 * 2A
1. A21219 / 7

Hexadecimal

1. ABC32 + 1582
1. A741 – 7F14
1. 5A3 / 7
1. AAF + BCD1
1. 9482 * 14
1. A14 – F14
1. 12 + 14F5
1. 23AF56 / 3B
1. (F141 – A71) + B134
1. (FA01 + 127) / A

## Complemento a la base y a la base menos uno

### Ejercicios resueltos

Las operaciones de complemento a la base y complemento a la base menos uno (o
también llamado complemento restringido) son de gran utilidad a la hora de
implementar circuitos para la resta de dos números, división, etc. A
continuación, se explica el concepto y se desarrollan algunos ejemplos que serán
utilizados en el estudio de la unidad aritmético lógica de las computadoras.

El complemento de un número *a* de *n* dígitos (en cualquier base) se define
como:

*Comp*(a) = 10<sup>*n*</sup> - a

Donde 10 representa la base (este valor siempre es 10 para todas las bases).

Es decir, el complemento del número 27 se calcula:

*Comp*(27) = 10<sup>2</sup> – 27 = 100 – 27 = 73

De la misma manera, el complemento de 27<sub>(8</sub> es:

*Comp*(27<sub>(8</sub>) = (10<sub>(8</sub>)<sup>2</sup> – 27<sub>(8</sub> =
100<sub>(8</sub> – 27<sub>(8</sub> = 51<sub>(8</sub>

Debido a que en cualquier base 10<sup>*n*</sup> resulta un 1 seguido de *n*
ceros, cuando se calcule el complemento de un número, se generará en la resta al
menos el arrastre en el dígito de menor peso. Para evitar esta operación, que a
veces puede ser compleja de implementar, se utiliza lo que se define como
complemento a la base menos uno.

Hallar el complemento a la base menos uno de un número difiere del proceso
anterior en que antes de realizar la resta, se decrementa una unidad a la base
elevada a la cantidad de dígitos, es decir:

*compRest*(a) = (10<sup>n</sup> – 1) - a

Para los ejemplos utilizados se tiene:

*compRest*(27) = (10<sup>2</sup> – 1) – 27 = 99 – 27 = 72

*compRest*(27<sub>(8</sub>) = (10<sub>(8</sub>)<sup>2</sup> – 1<sub>(8</sub> –
27<sub>(8</sub> = 77<sub>(8</sub> – 27<sub>(8</sub> = 50<sub>(8</sub>

Para hallar el complemento a la base, se utiliza el resultado del complemento a
la base menos uno y se suma 1. La ventaja, como se puede apreciar en los
ejemplos anteriores es que en la resta no se genera ningún acarreo. Esto es
beneficioso a la hora de implementar las operaciones en la unidad
aritmético-lógica.

Una forma práctica de hallar el complemento a la base menos uno (en cualquier
base) es, dado un número cualquiera, preguntar cuánto le falta a cada dígito
para llegar al valor máximo en esa base es decir:

*compRest*(27) = 72

ya que al valor 7 le faltan 2 para llegar a 9 (máximo valor de un dígito en
decimal) y al valor 2 le faltan 7 para llegar a 9. De la misma manera:

*compRest*(27<sub>(8</sub>) = 50<sub>(8</sub>

porque al valor 7 le faltan 0 para llegar a 7 (máximo valor de un dígito en
octal) y al valor 2 le faltan 5 para llegar a 7.

Un caso particular es el sistema binario, en el que el cálculo del complemento
restringido consiste en cambiar ceros por unos y unos por ceros, ya que a un bit
1 le falta 0 para llegar al valor máximo en binario y al bit 0 le falta 1 para
llegar al valor máximo en binario. Esto es:

*compRest*(1000101010<sub>(2</sub>) = 0111010101<sub>(2</sub>

Para hallar el complemento a la base simplemente se debe sumar uno al
complemento restringido y de esta manera se evitan los acarreos en las restas.

Nota: En el sistema binario inclusive no hace falta hacer ninguna operación de
resta, pues para hallar el complemento de un número se cambian ceros por unos y
unos por ceros y se suma uno.

Ahora bien, la verdadera utilidad del complemento de un número (nuevamente, en
cualquier base) es que posibilita implementar la operación de resta mediante
sumas. Volvamos a la expresión:

*comp*(a) = 10<sup>n</sup> - a

Haciendo un simple pasaje de términos tenemos que:

\- a = *comp*(a) - 10<sup>n</sup>

Y finalmente tenemos que

b - a = b + *comp*(a) - 10<sup>n</sup>

Ahora bien, supongamos que necesitamos realizar la diferencia:

485 – 34 = 451

Lo que podemos hacer es reemplazar -34 por su complemento. Para ello debemos
completar los números hasta contar con la misma cantidad de dígitos en cada uno
(034):

*compRest*(034) = 965

Y luego sumamos uno obteniendo 966. Con el complemento calculado se lo sumamos
al minuendo:

486 + 966 = 1451

Podemos observar que el resultado está excedido en 10<sup>n</sup> con n = 3, por
lo que debemos restar ese número al resultado, pero lo destacado es que esa
resta implica solamente eliminar el 1 de mayor peso. Esto sucede siempre en
todas las bases siempre y cuando el minuendo sea mayor que el sustraendo. Veamos
que sucede cuando el minuendo es menor que el sustraendo:

34 – 485 = -451

En este caso 485 ya tiene la cantidad de dígitos máxima, por lo que no debe ser
completado con ceros antes de calcular el complemento. Es decir:

*compRest*(485) = 514

Sumando uno tenemos 515 que es el complemento a la base del sustraendo. Si
sumamos este valor al minuendo tenemos:

034 + 515 = 549

Ahora debemos restar 10<sup>n</sup> con n = 3. En este caso no tenemos para
eliminar el uno de mayor peso por lo que debemos hacer la resta, pero aquí hay
una cuestión destacable que es que esa resta implica hallar el complemento del
resultado nuevamente:

*compRest*(549) = 450

Sumando 1 tenemos 451, que es el resultado verdadero de la resta, en este caso y
por convención debemos agregar el signo menos adelante resultando:

-451

También se puede trabajar con una representación con complementos de los números
negativos. Para ello se debe establecer la cantidad de dígitos del número y
reservar el dígito de mayor peso para el signo. Siendo 0 para signo positivo y 9
para negativo (siempre se toma el mayor valor de un dígito en la base que se
esté trabajando). Para nuestro ejemplo anterior:

34 – 485 = ????

Primero completamos la cantidad de dígitos para el número, en este caso 3 y el
dígito de mayor peso para el signo. Como son positivos ambos resulta:

0034 – 0485 = ????

Hallamos el complemento del sustraendo:

*compRest*(0485) = 9514

*comp*(0485) = 9515

Sumamos al minuendo:

0034 + 9515 = 9549

Que es el resultado final negativo (recuerde que el primer dígito establece el
signo, en este caso negativo).

Para comprobar el resultado podemos complementarlo y ver qué se obtiene:

*compRest*(9549) = 0450

*comp*(9549) = 0451

Qué justamente es el valor positivo del resultado original. En definitiva,
cuando se trabaja con formato de complemento para los negativos, no debe volver
a complementar el resultado.

Ahora bien, en binario se aconseja trabajar con la representación por
complemento de los números negativos. Para ello SIEMPRE se debe definir la
cantidad de dígitos correspondientes al número y se reserva uno bit para el
signo, siendo cero para los positivos y uno para los negativos. Veamos el
siguiente ejemplo (tres bits para el número y uno para el signo):

0111<sub>(2</sub> – 0101<sub>(2</sub> = 0010<sub>(2</sub>

Si utilizamos la resta por complementos tenemos (cambiando ceros por unos y unos
por ceros y sumando 1):

*comp*(0101<sub>(2</sub>) = 1011<sub>(2</sub>

Ahora hacemos la suma

0111<sub>(2</sub> + 1011<sub>(2</sub> = 10010<sub>(2</sub>

Resultado que está excedido en 10<sub>(2</sub><sup>4</sup>, por ende podemos
eliminar el primer bit, resultando:

0010<sub>(2</sub>

Nota: el bit de signo es el bit 3 (recuerde que los bits se numeran de derecha a
izquierda comenzando desde 0).

Veamos que sucede si el resultado es negativo:

0101<sub>(2</sub> - 0111<sub>(2</sub> = ????<sub>(2</sub>

Si hallamos el complemento del sustraendo tenemos:

*comp*(0111<sub>(2</sub>) = 1001<sub>(2</sub>

Sumando al minuendo:

0101<sub>(2</sub> + 1001<sub>(2</sub> = 1110<sub>(2</sub>

Como sucediera con el ejemplo en decimal si complementamos el resultado
obtenemos el valor positivo.

*comp*(1110<sub>(2</sub>)= 0010<sub>(2</sub>

Aquí aparece una cuestión muy importante, cuando se trabaja con representación
complementada de los valores negativos y la cantidad de dígitos es igual en el
minuendo y el sustraendo, después de hacer la resta por complementos, NO SE DEBE
COMPLEMENTAR EL RESULTADO ya que esa es la representación del valor de la resta.
Para nuestro ejemplo:

0101<sub>(2</sub> – 0111<sub>(2</sub> = 1110<sub>(2</sub>

### Ejercicios propuestos

Hallar el complemento a la base y a la base menos uno de los siguientes números:

1. 1011101101<sub>(2</sub>
1. 174AB23<sub>(16</sub>
1. 3524<sub>(8</sub>
1. 10001010<sub>(2</sub>

Realizar las siguientes restas, en el sistema binario utilizando el complemento
a la base (recuerde definir si trabaja con representación complementada de los
negativos o si utiliza signo y dígito).

1. 11011011<sub>(2</sub> – 11100011<sub>(2</sub>
1. 1110001<sub>(2</sub> – 100100101<sub>(2</sub>
1. 110101011<sub>(2</sub> – 101010<sub>(2</sub>
1. 101100<sub>(2</sub> – 11101110<sub>(2</sub>
1. 10110101<sub>(2</sub> – 1010101<sub>(2</sub>
1. 101011<sub>(2</sub> – 11100111<sub>(2</sub>

Restar en sistema binario usando complemento a la base menos uno.

1. 10111101<sub>(2</sub> – 1101010<sub>(2</sub>
1. 1110001<sub>(2</sub> – 1001001011<sub>(2</sub>
1. 110101011<sub>(2</sub> – 101010<sub>(2</sub>
1. 101100<sub>(2</sub> – 11101110<sub>(2</sub>
1. 10110101<sub>(2</sub> – 1010101<sub>(2</sub>
1. 101011<sub>(2</sub> - 11100111<sub>(2</sub>

## Notas sobre el original

- Cada página del PDF lleva la cabecera «Arquitectura de Computadoras — Sistemas
  Numéricos — UNIVERSIDAD TECNOLÓGICA NACIONAL – Facultad Regional Resistencia»
  y el pie «Año 2009 — Página N». No se repiten. Los títulos del original están
  en mayúsculas y con punto o dos puntos finales («Objetivos.», «EJERCICIOS
  RESUELTOS:»); aquí se escriben en minúsculas y sin ese signo.
- Los números de los ejercicios propuestos llevan cero a la izquierda en el
  original («01.», «02.»); la lista los numera sin él.
- Los subíndices de base abren el paréntesis y no lo cierran («177 = 2301(4»,
  «27(8»); el paréntesis que sigue, en «Comp(27(8)», es el de la función. En el
  ejercicio propuesto 1 del primer grupo el subíndice es «4)» (cierra sin
  abrir). Se conservó con `<sub>`.
- Los operadores de multiplicación son «x» (en los ejemplos) y «\*» (en los
  ejercicios propuestos de operaciones); se conservaron.
- En la resta por complementos, el original escribe «486 + 966 = 1451» donde
  corresponde «485 + 966 = 1451» (el minuendo es 485); se conservó sin corregir.
- Los paréntesis «( )» al final de las dos consignas de «Pasaje directo de
  bases» están vacíos en el original.
- Los ejemplos de operaciones aritméticas están dibujados con una tabla de
  dígitos alineados; se reproducen como texto con la misma disposición. Los
  ejercicios propuestos están sin resolver; no se resolvieron.
