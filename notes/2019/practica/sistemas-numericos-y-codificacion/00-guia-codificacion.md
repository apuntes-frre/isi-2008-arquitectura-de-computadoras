# Guía de Trabajos Prácticos — Codificación

> ARQUITECTURA DE COMPUTADORAS
>
> CICLO LECTIVO: 2.018
>
> SISTEMAS DE NUMERACION
>
> CODIFICACION DE LA INFORMACION NUMERICA
>
> CODIGOS AUTOCORRECTORES
>
> CODIFICACION DE LA INFORMACION ALFANUMERICA
>
> Año 2018

Fuente: `00-GuiaCodificacion.pdf` (8 páginas, U.T.N. F.R.Re.) y, para la tabla
de ASCII y EBCDIC, `Tabla ASCII-EBCDIC.pdf` (1 página). La cabecera y el pie de
cada página del original no se repiten; ver
[«Notas sobre el original»](#notas-sobre-el-original).

## Contenido

- [Sistemas de Numeración](#sistemas-de-numeraci%C3%B3n)
- [Códigos numéricos para dígitos decimales](#c%C3%B3digos-num%C3%A9ricos-para-d%C3%ADgitos-decimales)
- [Guía de Ejercicios](#gu%C3%ADa-de-ejercicios)
- [Código Detector de Paridad](#c%C3%B3digo-detector-de-paridad)
- [Código Autocorrector de Hamming](#c%C3%B3digo-autocorrector-de-hamming)
- [Codificación Alfanumérica](#codificaci%C3%B3n-alfanum%C3%A9rica)
- [Notas sobre el original](#notas-sobre-el-original)

## Sistemas de Numeración

1. Convierta a su forma binaria.
   - a) 43027<sub>(8</sub>
   - b) A3CBEFD<sub>(16</sub>
   - c) 356<sub>(10</sub>
   - d) 526<sub>(7</sub>
1. Convierta a la forma octal.
   - a) 1001101.01100001<sub>(2</sub>
   - b) 1F4<sub>(16</sub>
1. Convierta a forma hexadecimal.
   - a) 15321<sub>(10</sub>
   - b) 100101100<sub>(2</sub>
1. Convierta a forma decimal.
   - a) 3D4Bf<sub>(16</sub>
   - b) 3E8.ABF<sub>(16</sub>
1. Convierta a la forma binaria aplicando pasaje directo.
   - a) 3D59<sub>(16</sub>
   - b) 7BA3.BC<sub>(16</sub>
   - c) 3D59<sub>(16</sub>
   - d) 5274<sub>(8</sub>
   - e) 3614<sub>(8</sub>
1. Convertir :
   - a) el número decimal 7820 a octal, binario, Hex, BCD y a su equivalente en
     base 5.
   - b) el binario 0,01001111 a decimal.
   - c) a decimales y hexadecimal el número octal 1024,75.
   - d) a octal y binario los números Hex.: 3AE y 7F,CB.
1. Dados los símbolos “3” y “9” decir cuánto vale si se leen dichos símbolos en
   Hex, en decimal y en octal.
1. Sean los símbolos 1011, leer dicha información en binario, en octal y en base
   5, diciendo en cada caso cual es el equivalente decimal.
1. Dado un número del tipo 10<sub>(X)</sub> [uno cero en base x] indicar que
   número es en base 10.

## Códigos numéricos para dígitos decimales

| Dígito Decimal | B.C.D (8421) | Exceso de tres | AIKEN (2421) | 8 4 -2 -1 | Código de Gray |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 0 | 0000 | 0011 | 0000 | 0000 | 0000 |
| 1 | 0001 | 0100 | 0001 | 0111 | 0001 |
| 2 | 0010 | 0101 | 0010 | 0110 | 0011 |
| 3 | 0011 | 0110 | 0011 | 0101 | 0010 |
| 4 | 0100 | 0111 | 0100 | 0100 | 0110 |
| 5 | 0101 | 1000 | 1011 | 1011 | 0111 |
| 6 | 0110 | 1001 | 1100 | 1010 | 0101 |
| 7 | 0111 | 1010 | 1101 | 1001 | 0100 |
| 8 | 1000 | 1011 | 1110 | 1000 | 1100 |
| 9 | 1001 | 1100 | 1111 | 1111 | 1101 |

## Guía de Ejercicios

### 1. Código BCD (Pesos 8, 4, 2, 1)

```text
            8421   8421   8421   8421   8421

70922(10 =  0111   0000   1001   0010   0010
12345(10 =
68284(10 =
95135(10 =
35746(10 =
87453(10 =
25846(10 =
```

### 2. 2, 4, 2, 1

```text
            2421   2421   2421   2421   2421

70922(10 =  0111   0000   1111   0010   1000
12345(10 =         0010
68284(10 =                1000
95135(10 =
35746(10 =
87453(10 =
25846(10 =  0010
```

Aclaración: El código 2, 4, 2, 1, permite dos combinaciones de los dígitos 2, 3,
4, 5, 6 y 7. Cualquiera es válida, más aún, en un mismo número de varios dígitos
iguales pueden usarse codificaciones distintas.

### 3. AIKEN (Pesos 2, 4, 2, 1)

```text
            2421   2421   2421   2421   2421

70922(10 =  0111   0000   1111   0010   0010
12345(10 =         0010
68284(10 =                0010
95135(10 =
35746(10 =
87453(10 =
25846(10 =  0010
```

### 4. 8, 4, -2, -1

```text
            8 4-2-1   8 4-2-1   8 4-2-1   8 4-2-1   8 4-2-1

70922(10 =  1001      0000      1111      0110      0110
12345(10 =
68284(10 =
95135(10 =
35746(10 =
87453(10 =
25846(10 =
```

### 5. Exceso en tres

```text
70922(10 =  1010   0011   1100   0101   0101
12345(10 =
68284(10 =
95135(10 =
35746(10 =
87453(10 =
25846(10 =
```

### 6. GRAY

```text
70922(10 =  0100   0000   1101   0011   0011
12345(10 =
68284(10 =
95135(10 =
35746(10 =
87453(10 =
25846(10 =
```

## Código Detector de Paridad

1. Los siguientes mensajes se verifican mediante un bit de paridad par (de unos)
   que corresponde al primer bit de la izquierda. Indique si la información es
   correcta, o no, en cada caso:

   ```text
   100010100100   Correcta   Incorrecta
   011110001000   Correcta   Incorrecta
   000001000100   Correcta   Incorrecta
   100000001010   Correcta   Incorrecta
   111110010111   Correcta   Incorrecta
   000000000000   Correcta   Incorrecta
   101010101010   Correcta   Incorrecta
   111111111111   Correcta   Incorrecta
   000111000111   Correcta   Incorrecta
   ```

1. Agregue el bit de paridad impar (de ceros) en los siguientes mensajes. La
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

## Código Autocorrector de Hamming

1. Codifique utilizando el código de HAMMING.

   | <!-- vacío --> | i₈ i₇ i₆ i₅ i₄ p₃ i₃ i₂ i₁ p₂ i₀ p₁ p₀ |
   | -- | -- |
   | 011010001 | <!-- vacío --> |
   | 101010101 | <!-- vacío --> |
   | 100000010 | <!-- vacío --> |
   | 111100010 | <!-- vacío --> |
   | 111000111 | <!-- vacío --> |

1. Verifique si los siguientes mensajes codificados según el método de HAMMING,
   son correctos. En caso de que exista error corregirlo.

   | <!-- vacío --> | Error en posición | Mensaje corregido |
   | -- | -- | -- |
   | 100010010001011 | <!-- vacío --> | <!-- vacío --> |
   | 011001101100110 | <!-- vacío --> | <!-- vacío --> |
   | 000001111000000 | <!-- vacío --> | <!-- vacío --> |
   | 110011001100110 | <!-- vacío --> | <!-- vacío --> |
   | 001111110001111 | <!-- vacío --> | <!-- vacío --> |

1. Codifique las siguientes cadenas de información utilizando el método Hamming:

   - a. 10110110
   - b. 01011101
   - c. 10101101
   - d. 11011010
   - e. 00110100
   - f. 10101010
   - g. 1001010111
   - h. 0111010111
   - i. 1101101110
   - j. 0101110110

1. Determine si los siguientes mensajes codificados en Hamming son correctos, en
   caso de no serlo indique y corrija el error. Especifique cual es el número de
   dos dígitos codificados en los códigos expresados en cada punto:

   - a. 101010000101 Códigos: Gray y Aiken
   - b. 001100110000 Códigos: Exceso en 3 y BCD
   - c. 111100100010 Códigos: Aiken y 8 4 -2 -1
   - d. 011000110101 Códigos: BCD y Gray
   - e. 110001011110 Códigos: Exceso en 3 y Aiken
   - f. 010100011011 Códigos: BCD y Gray
   - g. 001100000100 Códigos: BCD y Aiken
   - h. 011110110011 Códigos: Exceso en 3 y Gray
   - i. 101111001111 Códigos: Exceso en 3 y 8 4 -2 -1
   - j. 010010000011 Códigos: 8 4 -2 -1 y Gray

## Codificación Alfanumérica

1. Completar el siguiente cuadro utilizando las tablas de ASCII y EBCDIC. Tenga
   en cuenta que la información codificada se refiere a formatos internos de
   memoria.

   | Caracteres | EBCDIC: Zoneado | EBCDIC: Emp. c/signo | ASCII: Hexadecimal | ASCII: Octal |
   | :-: | :-: | :-: | :-: | :-: |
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

   Nota: Tenga en cuenta que en la columna Caracteres la coma (del número
   +100,001) no se representa si se la trata como número.

   Las tablas de ASCII y EBCDIC a las que remite este ejercicio están en
   `Tabla ASCII-EBCDIC.pdf`; se reproducen aquí como imagen, sin el encabezado
   institucional de la página:

   ![Tabla del código ASCII (16 filas, «Dígito» 0 a F, por 8 columnas de «Zona», 0 a 7) y tabla del código EBCDIC (16 filas por 16 columnas de «Zona», 0 a F); cada fila y columna lleva su valor en binario.](img/cod-tabla-ascii-ebcdic.png)

1. Decodificar el siguiente texto en ASCII: 59 6F 75 20 68 61 76 65 20 73 75 63
   63 65 65 64 65 64 2E .

1. Descifra el mensaje en EBCDIC

   ```text
   11100011 11001000 11000101
   11000101 11010101 11000100
   ```

1. Que representa en código EBCDIC los siguientes mensajes

   - D5E4D5C3C1404CC9C7C1E240D5E4D5C3C1
   - F2F0F0F2

1. Que representa el siguiente mensaje, si cada byte es un caracter de ASCII

   - 4553544F5920454E54454E4449454E444E204553544F
   - 32303032

1. Escriba la representación en hexadecimal en los códigos ASCII y EBCDIC de
   siguiente oración:

   - Este es el práctico del curso de Arquitectura de Computadoras

1. Completar las siguientes tablas

   | <!-- vacío --> | EBCDIC ZONEADO | EBCDIC EMPAQUETADO |
   | -- | -- | -- |
   | -9.17 | <!-- vacío --> | <!-- vacío --> |
   | 1024GB | <!-- vacío --> | <!-- vacío --> |
   | UTN.EDU | <!-- vacío --> | <!-- vacío --> |

   | <!-- vacío --> | ASCII | ASCII OCTAL |
   | -- | -- | -- |
   | 4.19 | <!-- vacío --> | <!-- vacío --> |
   | 256MHZ | <!-- vacío --> | <!-- vacío --> |
   | UTN.EDU | <!-- vacío --> | <!-- vacío --> |

## Notas sobre el original

- Cada página del PDF lleva la cabecera «Arquitectura de Computadoras — U.T.N.
  F.R.Re. — Guias de Codificacion» y el pie «Año 2018 — Página Nro. N». No se
  repiten. La página 7 (cuadro de ASCII y EBCDIC) está apaisada.
- Los subíndices de base del original abren el paréntesis y no lo cierran
  («43027 (8», «70922(10 =»); solo «10(X)» lo cierra. Se conservó con `<sub>`.
  El separador decimal de los ejercicios 2, 4 y 5 de «Sistemas de Numeración» es
  el punto («1001101.01100001», «3E8.ABF», «7BA3.BC»); en el 6 es la coma
  («0,01001111», «1024,75», «7F,CB»).
- Se conservaron las grafías del original: «Convertir :», «decimales y
  hexadecimal», «cuánto vale», «cual es», «indicar que número», «Descifra», «Que
  representa», «caracter», «de siguiente oración», «códigos expresados» y «Guias
  de Codificacion».
- En los ejercicios del código detector de paridad, «Correcta» e «Incorrecta»
  son las opciones impresas junto a cada mensaje. Las líneas de respuesta de los
  ejercicios de Hamming están en blanco en el original (celdas vacías).
- Los ejercicios 5 y 6 de la «Guía de Ejercicios» (Exceso en tres y GRAY) no
  tienen encabezado de columnas en el original.
- Los ejercicios están sin resolver (salvo la primera fila de cada código y las
  entradas ya escritas); no se resolvieron.
