# Guía resuelta de Lenguaje de Máquina

> Fuente canónica: OneDrive, `2019/GUIA RESUELTA  DE LENGUAJE DE MAQUINA.pdf`
> (12 páginas). No consigna autor ni año de elaboración. Contiene siete
> soluciones, con tablas y diagramas de flujo.

Consultar la [guía de enunciados de la UT-5](06-guia-lenguaje-maquina.md). Se
transcriben las soluciones publicadas; los campos vacíos y las inconsistencias
del original se conservan y se explican al final.

## Contenido

- [1. Intercambio de posiciones](#1-intercambio-de-posiciones)
- [2. Intercambio con registro accesorio](#2-intercambio-con-registro-accesorio)
- [3. Multiplicación](#3-multiplicaci%C3%B3n)
- [4. División](#4-divisi%C3%B3n)
- [5. Traslado de un intervalo](#5-traslado-de-un-intervalo)
- [6. Potencia negativa](#6-potencia-negativa)
- [7. Conteo de números negativos](#7-conteo-de-n%C3%BAmeros-negativos)
- [Observaciones del original](#observaciones-del-original)

## 1. Intercambio de posiciones

En memoria están almacenados dos números en las posiciones 5(16 y 6(16. Realice
un programa en lenguaje de máquina (definiendo el set de instrucciones) que pase
el contenido de 5(16 a la dirección 6(16 y viceversa.

El formato del registro de instrucción es el siguiente:

| Campo del RI | Bits |
| -- | -- |
| CO | 0–3 |
| D | 4–12 |

| CO | Operación |
| -- | -- |
| 00 | FIN |
| 01 | Cargar AC |
| 10 | Almacenar |

| DIR MEMORIA | CO | D | Comentarios |
| -- | -- | -- | -- |
| 0x007 | 01 | 0x05 | AC←0x05 |
| 0x008 | 10 | 0x04 | AC→0x04 |
| 0x009 | 01 | 0x06 | AC←0x06 |
| 0x00A | 10 | 0x05 | AC→0x05 |
| 0x00B | 01 | 0x04 | AC←0x04 |
| 0x00C | 10 | 0x06 | AC→0x06 |
| 0x00D | 00 | xxxxx | FIN |

![Diagrama del original 1](../../../../resources/2019/lenguaje-maquina/figura-01.png)

## 2. Intercambio con registro accesorio

En memoria están almacenados dos números en las posiciones 5(16 y 6(16. Realice
un programa en lenguaje de máquina (definiendo el set de instrucciones) que pase
el contenido de 5(16 a la dirección 6(16 y viceversa. Considere que ahora
dispone un registro Accesorio.

El formato del registro de instrucción es el siguiente:

![Diagrama del original 2](../../../../resources/2019/lenguaje-maquina/figura-02.png)

(El Código de instrucción que utiliza es el mismo del ejercicio anterior)

ACC: 0-AC 1-Aux

| DIR MEM | CO | ACC | D | COMENT |
| -- | -- | -- | -- | -- |
| 0x07 | 01 | 0 | 0X06 | AC←0X06 |
| 0x08 | 01 | 1 | 0X05 | AUX←0X05 |
| 0x09 | 10 | 0 | 0X05 | AC→0X05 |
| 0x0A | 10 | 1 | 0X06 | AUX→0X06 |
| 0x0B | 00 | X | XXX | FIN |

## 3. Multiplicación

Realizar un programa en lenguaje de máquina que realice la operación de
multiplicación. $C=A\cdot B$. Las direcciones de los operandos son: A= 0x08 , B=
0x1A y C= 0x11.

![Diagrama del original 3](../../../../resources/2019/lenguaje-maquina/figura-03.png)

| CO | Descripcion |
| -- | -- |
| 000 | FIN |
| 001 | Cargar AC |
| 010 | Almacenar AC |
| 011 | Sumar AC |
| 100 | Restar al AC |
| 101 | Salto Incondicional |
| 110 | Salto Condicional AC = 0 |
| 111 | Salto Condicional AC > 0 |

MD: 0 – DIR; 1 -INM

| DIR MEM | CO | MD | D | COMENT |
| -- | -- | -- | -- | -- |
| 0X1B | 001 | 0 | 0X08 | AC←(0X08) |
| 0X1C | 110 | X | 0X2C | SC si AC=0 |
| 0X1D | 001 | 0 | 0X1A | AC←(0X1A) |
| 0X1E | 110 | X | 0X2C | SC si AC=0 |
| 0X1F | 010 | 0 | 0X011 | AC→0X011 |
| 0X20 | 001 | 0 | 0X08 | AC←(0X08) |
| 0X21 | 100 | 1 | 0X01 | AC←AC-0X01 |
| 0X22 | 010 | 0 | 0X08 | AC→0X08 |
| 0X23 | 110 | X | 0X2D | SC si AC=0 |
| 0X24 | 001 | 0 | 0X011 | AC←(0X11) |
| 0X25 | 011 | 0 | 0X1A | AC←AC+(0X1A) |
| 0X26 | 010 | 0 | 0X011 | AC→0X011 |
| 0X27 | 001 | 0 | 0X08 | AC←(0X08) |
| 0X28 | 100 | 1 | 0X01 | AC←AC-0X01 |
| 0X29 | 010 | 0 | 0X08 | AC→0X08 |
| 0X2A | 110 | X | 0X2D | SC si AC=0 |
| 0X2B | 101 | X | 0X24 | S Incondicional |
| 0X2C | 010 | 0 | 0X011 | AC→0X011 |
| 0X2D | 000 | X | XXX | FIN |

## 4. División

Realizar un programa en lenguaje de máquina que realice la operación $C=A/B$.
Tener en cuenta la posibilidad de que B = 0. Las direcciones de los operandos
son:

$A=011101110111_2=777_{16}$; $B=000001000010_2=042_{16}$;
$C=111111111000_2=FF8_{16}$.

Se pide:

- Definición del R.I.

- Definición del set de instrucciones.

- Programa en lenguaje de máquina.

- Esquema general de la arquitectura empleada.

| CO | Descripcion |
| -- | -- |
| 000 | FIN |
| 001 | Cargar AC |
| 010 | Almacenar AC |
| 011 | Sumar AC |
| 100 | Restar al AC |
| 101 | Salto Incondicional |
| 110 | Salto Condicional AC = 0 |
| 111 | Salto Condicional AC > 0 |

| DIR MEM | CO | MD | ACC | D | COMENT |
| -- | -- | -- | -- | -- | -- |
| 0X778 | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | AC← (0x42) |
| 0X779 | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | SC si AC=0 |
| 0X77A | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | AUX←AUX +1 |
| 0X77B | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | AC←AC –(0X42) |
| 0X77C | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | SC si AC=0 |
| 0X77D | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | SC si AC>0 |
| 0X77E | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | AC←AC +(0x42) |
| 0X77F | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | AUX←AUX -1 |
| 0X780 | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | AUX→0xFF8 |
| 0X781 | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | FIN |

![Diagrama del original 4](../../../../resources/2019/lenguaje-maquina/figura-04.png)

Si B=0X42 es 0 salta directo al fin porque no se puede dividir por cero.

## 5. Traslado de un intervalo

Realice un programa de lenguaje de máquina que mueva los contenidos desde las
posiciones [3F(16 ;A2(16] (inclusive los extremos del intervalos) hasta las
posiciones [B1(16 ; 114(16].

El formato del registro de instrucción es el siguiente:

| Campo del RI | Bits |
| -- | -- |
| CO | 0–3 |
| CD | 4 |
| Ix | 5–6 |
| D | 7–16 |

CD: 0 = inmediato; 1 = directo. Ix: 00 = no direcciona registro índice; 01 =
Ix1; 10 = Ix2; 11 = Ix3.

El set de instrucciones es el siguiente:

| CO | CD | Ix | D | Significado |
| -- | -- | -- | -- | -- |
| 0000 | x | xx | x…x | Fin |
| 0001 | x | xx | x…x | Cargar AC |
| 0010 | x | xx | x…x | Cargar Ix |
| 0011 | x | xx | x…x | Almacenar AC |
| 0100 | x | xx | x…x | Salto condicional si Ix = 0 |
| 0101 | x | xx | x…x | Salto incondicional |
| 0110 | x | xx | x…x | Decrementar Ix |

$A2_{16}-3F_{16}=63_{16}$ y $114_{16}-B1_{16}=63_{16}$; sumando 1 por el primer
valor del índice, ambos intervalos tienen $64_{16}$ posiciones.

![Diagrama del original 5](../../../../resources/2019/lenguaje-maquina/figura-05.png)

![Diagrama del original 6](../../../../resources/2019/lenguaje-maquina/figura-06.png)

| DIR MEM | CO | CD | IX | D | COMENT |
| -- | -- | -- | -- | -- | -- |
| 0XA3 | 0010 | 0 | 01 | 0X63 | Ix←0X63 |
| 0XA4 | 0001 | 1 | 01 | 0X3F | AC←(Ix+0X3F) |
| 0XA5 | 0011 | 1 | 01 | 0XB1 | AC→Ix+0XB1 |
| 0XA6 | 0110 | X | 01 | 0X01 | Ix←Ix-0X1 |
| 0XA7 | 0100 | X | XX | 0XA4 | SC si Ix=0 |
| 0XA8 | 0001 | 1 | 00 | OX3F | AC←(0x3F) |
| 0XA9 | 0011 | 1 | 00 | 0XB1 | AC→0XB1 |
| 0XAA | 0000 | X | XX | XXX | FIN |

## 6. Potencia negativa

Realizar un programa en lenguaje de máquina que realice la operación
$C=(A+B)^{-10}$. Las direcciones de los operandos son:

$A=011101110111_2=777_{16}$; $B=000001000010_2=042_{16}$;
$C=111111111000_2=FF8_{16}$.

Se pide:

- Definición del R.I.

- Definición del set de instrucciones.

- Programa en lenguaje de máquina.

- Esquema general de la arquitectura empleada.

| Código de Operación | Descripción |
| -- | -- |
| 0000 | FIN |
| 0001 | Cargar AC |
| 0010 | Almacenar AC |
| 0011 | Multiplicar AC |
| 0100 | Dividir al AC |
| 0101 | Salto Incondicional |
| 0110 | Salto Condicional si AC=0 |
| 0111 | Salto Condicional si Ix=0 |
| 1000 | Cargar Ix |
| 1001 | Decrementar Ix |
| 1010 | Sumar al AC |

| DIR MEM | CO | MD | Ix | D | Comentarios |
| -- | -- | -- | -- | -- | -- |
| 0x43 | 0001 | 0 | 0 | 0x777 | AC←(0x777) |
| 0x44 | 1010 | 0 | 0 | 0x042 | AC←AC+(0x042) |
| 0x45 | 0110 | X | X | 0x04c | SC si AC = 0 |
| 0x46 | 0010 | 0 | 0 | 0xFF8 | AC→0xFF8 |
| 0x47 | 1000 | 1 | 1 | 0x009 | Ix←0x09 |
| 0x48 | 0011 | 0 | 0 | 0xFF8 | AC←AC \*(0xFF8) |
| 0x49 | 1001 | X | 1 | xxxxx | Ix←Ix – 1 |
| 0x4A | 0111 | X | 1 | 0x04E | SC si Ix = 0 |
| 0x4B | 0101 | X | X | 0x048 | SI |
| 0x4C | 0001 | 1 | 0 | 0x000 | AC←0x000 |
| 0x4D | 0010 | 0 | 0 | 0xFF8 | AC→0xFF8 |
| 0x4E | 0101 | X | X | 0x052 | SI |
| 0x4F | 0010 | 0 | 0 | 0xFF8 | AC→0xFF8 |
| 0x50 | 0001 | 1 | 0 | 0x001 | AC←0X001 |
| 0x51 | 0100 | 0 | 0 | 0xFF8 | AC←AC/(0xFF8) |
| 0x52 | 0000 | x | x | XXXXX | FIN |

![Diagrama del original 7](../../../../resources/2019/lenguaje-maquina/figura-07.png)

## 7. Conteo de números negativos

Realice un programa en lenguaje de máquina que recorra tres intervalos de
memoria [70h, 90h]; [A0h,C0h] y [E0h, 100h] y determine la cantidad de números
negativos contenidos en cada uno de ellos. Dichas cantidades deberán ser
almacenadas en 07h para el primer intervalo, en 0Ah para el segundo y en 0Eh
para el tercero.

Se pide:

- Diagrama de Flujo o Algoritmo correspondiente.

- Definición del RI.

- Definición del set de instrucciones.

- Programa en lenguaje de máquina.

- Esquema de la máquina.

| Campo del RI | Bits |
| -- | -- |
| CO | 0–3 |
| MD | 4 |
| Ix | 5 |
| ACC | 6–7 |
| D | 8–17 |

CD: 0 = inmediato; 1 = directo. Ix: 0 = sin registro índice; 1 = Ix1. ACC: 00 =
acumulador; 01 = AUX1; 10 = AUX2; 11 = AUX3.

| Código de Operación | Descripción |
| -- | -- |
| 0000 | FIN |
| 0001 | Cargar AC |
| 0010 | Almacenar AC |
| 0011 | Multiplicar AC |
| 0100 | Sumar al AC |
| 0101 | Salto Incondicional |
| 0110 | Salto Condicional si AC\<0 |
| 0111 | Salto Condicional si Ix=0 |
| 1000 | Cargar Ix |
| 1001 | Decrementar Ix |
| 1010 | Sumar al AC |

| DIR MEM | CO | MD | Ix | ACC | D | COMENT |
| -- | -- | -- | -- | -- | -- | -- |
| 0x0F | 0001 | 0 | 0 | 01 | 0X00 | AUX1←0X00 |
| 0x10 | 0001 | 0 | 0 | 10 | 0X00 | AUX2←0X00 |
| 0X011 | 0001 | 0 | 0 | 11 | 0X00 | AUX3←0X00 |
| 0X12 | 1000 | 0 | 1 | X | 0X21 | Ix←0x21 |
| 0X13 | 1001 | X | 1 | X | XXXX | Ix←Ix-1 |
| 0X14 | 0001 | 1 | 1 | 00 | 0X70 | AC←(Ix+0x70) |
| 0X15 | 0110 | X | X | 00 | OX1C | SC si AC \<0 |
| 0X16 | 0001 | 1 | 1 | 00 | 0XA0 | AC←(Ix+0xA0) |
| 0X17 | 0110 | X | X | 00 | 0X1E | SC si AC \<0 |
| 0X18 | 0001 | 1 | 1 | 00 | 0X03 | AC←(Ix+0xE0) |
| 0X19 | 0110 | X | X | 00 | 0X20 | SC si AC \<0 |
| 0X1A | 0111 | X | 1 | X | 0X22 | SC si Ix=0 |
| 0X1B | 0101 | X | X | X | 0X13 | Salto Incondicional |
| 0X1C | 0100 | 0 | 0 | 01 | 0X01 | AUX1←AUX1+0X01 |
| 0X1D | 0101 | X | X | X | 0X16 | Salto Incondicional |
| 0X1E | 0100 | 0 | 0 | 10 | 0X01 | AUX2←AUX2+0X01 |
| 0X1F | 0101 | X | X | X | 0X18 | Salto Incondicional |
| 0X20 | 0100 | 0 | 0 | 11 | 0X01 | AUX3←AUX3+0X01 |
| 0X21 | 0101 | X | X | X | 0X1A | Salto Incondicional |
| 0X22 | 0010 | 1 | 0 | 01 | 0X07 | AUX1→0X07 |
| 0X23 | 0010 | 1 | 0 | 10 | 0X0A | AUX2→0X0A |
| 0X24 | 0010 | 1 | 0 | 11 | 0X03 | AUX3→0X03 |
| 0X25 | 0000 | x | x | X | XXXXX | FIN |

![Diagrama del original 8](../../../../resources/2019/lenguaje-maquina/figura-08.png)

## Observaciones del original

- Ejercicio 1: el dibujo del RI asigna bits 0–3 al CO, pero el set lo escribe
  con dos bits. Se conserva esa diferencia.
- Ejercicio 4: la tabla deja CO, MD, ACC y D sin completar; solo publica
  direcciones y comentarios. El diagrama contiene pasos adicionales.
- Ejercicio 5: el set describe el salto como «Ix = 0», mientras el flujo repite
  el bucle cuando Ix no es cero. Se conserva el comentario de la tabla.
- Ejercicio 6: el programa y el diagrama presentan diferencias en saltos y
  almacenamiento. No se corrigen ni se consideran una implementación verificada.
- Ejercicio 7: el operando de la fila `0X18` dice `0X03`, aunque el comentario
  accede a `Ix + 0xE0`. La fila final de AUX3 almacena en `0X03`, frente al
  `0Eh` solicitado. El diagrama también repite etiquetas AUX1/AUX2 en algunos
  pasos de AUX3. Estas diferencias pertenecen al PDF fuente.

La transcripción conserva las siete soluciones del material complementario; no
agrega una solución para ejercicios que el documento no resuelve.
