# Fuentes de las transcripciones recuperadas

Fuente canónica: carpeta **Arquitectura de Computadoras** de OneDrive, indicada
por el propietario del repositorio. Las rutas de la tabla son relativas a esa
carpeta; el año de archivo no sustituye la fecha de elaboración indicada por
cada documento.

## Documentos

| Archivo en OneDrive | Contenido incorporado | SHA-256 del original |
| -- | -- | -- |
| `2019/Apunte_de_Arquitectura/06 - UCP.odt` | 33 figuras recuperadas en UT-4 | `55bc2dc43600724c15bd2d552d88cb301e9293c4b5e7ff57cf5a8e277e3439af` |
| `2019/Apunte_de_Arquitectura/05 - ALU.odt` | Diagrama del multiplicador celular en UT-4 | `e6c148390fcba757f282a8eda93b3ccc98f20aefd063953293370c3e047af4e2` |
| `2019/Apunte_de_Arquitectura/08 - Arquitectura Pipe-Line.odt` | Consultado solo para verificar las flechas (`→`) de la sección de pipe-line en UT-4 (páginas 7, 18 y 19) | `f82c33d42bc51b61df9f439bbb4513cc4954566301f33b3beef531f0bdeddab6` |
| `2019/Apunte_de_Arquitectura/perifericos2.odt` | 4 figuras recuperadas en UT-6 | `b4fa6c94c105d163be228d8b4789fbfe39e79102e78aea235011c9c50357a4b6` |
| `2019/Practica/00-GuiaAutoestudio.pdf` | Guía de autoestudio, 35 páginas; portada 2018 y pies históricos 2015 | `703f6607d6f18deddd02c4d18d79588320abf9763ac143125e5322f09fb9b7e9` |
| `2019/GUIA RESUELTA  DE LENGUAJE DE MAQUINA.pdf` | 7 soluciones, 12 páginas; autor y año no consignados | `71266f1d81e4ae3343bfeed1edd4916df2904e6f268d1c764de7887250508bac` |
| `2019/FCproblemas6.pdf` | 21 problemas, UCM, versión 7-10-14, 7 páginas | `b92ab91d4b3126ce5c1e3ac5b9770f199172d64ad6066cf30e99360dd89bda9c` |
| `2019/ABACUS/Proyecto Unidad de Control ABACUS.docx` | Proyecto de Aguilar y Ochoteco, 2014 | `14a1f34a4aab23d87e71f8c377bf386233b79c55ff34c3e396eebc9fde7af7ba` |
| `2019/ABACUS/condiciones iniciales funcionamiento.docx` | Inicialización; autor y año no consignados | `5e73b1f519f88c3dd097487e55830839ff1e617ec70d51ecb27d58588417f176` |
| `2019/ABACUS/Secuenciador Abacus.circ` | Circuito original, copia sin cambios | `d742122042d73619450fed5973ad5af45cf46bd3db73c0522c45176d91dc37af` |
| `2019/final promocional.docx` | 7 temas del final integrador, archivo 2019 | `65f806482bdea3d9a450e7a29c81292f36019436a8cb057643b0ffad91826ac0` |

## Criterios de transcripción

- Se preservan la numeración y los ejercicios sin completar del original.
- Las imágenes PNG/JPEG se extraen del documento. Los objetos WMF de teoría se
  convierten a SVG; se recortan los márgenes y se normalizan los caracteres de
  la fuente Symbol para conservar su representación.
- Las ecuaciones, tablas booleanas y los 25 microórdenes de ABACUS se
  transcriben en LaTeX dentro de Markdown. Se distinguen $\Theta_i$ y $\theta_i$
  y se conservan las barras de negación.
- Los diagramas PDF se extraen o se reproducen mediante recortes de las páginas,
  conservando los rótulos y conexiones del original.
- Las erratas matemáticas y las inconsistencias de programas se identifican
  junto al contenido. No se confunde fidelidad documental con corrección
  matemática o ejecución verificada.
- Se compararon las 35 páginas de autoestudio, las 12 de soluciones y las 7 de
  problemas complementarios. La página 25 de autoestudio solo tiene encabezado y
  pie; la página 22 continúa la bibliografía.

## Revisión de nombres, símbolos y estructura

- Las carpetas `UT-3`, `UT-4`, `UT-5` de práctica y `UT-4`, `UT-6` de teoría
  pasaron a nombres por tema, igual que sus `README.md` (ahora
  `indice-de-practica.md`, `programa-analitico.md`, `guia-autoestudio.md` y los
  apuntes de teoría). Las carpetas `UT-1`/`UT-2` de práctica y `UT-1`, `UT-2`,
  `UT-3`, `UT-5` de teoría conservan su nombre anterior hasta una revisión
  propia.
- Las 132 figuras de UT-4 y UT-6 pasaron de `Pictures/<hash>` a
  `img/<tema>-imagen-NN`; la correspondencia está en
  [mapa-de-imagenes.md](mapa-de-imagenes.md). Los textos alternativos son
  rótulos (`<Tema> — imagen N del original`); falta describir cada figura.
- Los caracteres de fuente privada de UT-4 se verificaron contra páginas del
  original renderizadas con LibreOffice: 17 `U+F0E0` (Wingdings) son `→` (ALU p.
  18; pipe-line pp. 7, 18 y 19) y 14 `U+F051` (Symbol) son `Θ` (UCP p. 41). Los
  16 caracteres privados de la teoría de UT-5 siguen sin revisar.
- La tabla de ecuaciones lógicas de ABACUS (UCP pp. 41–42) quedó rota en la
  conversión: un bloque `math` sin cerrar absorbía unas 1100 líneas posteriores
  de la nota (microprogramación, pipe-line y Tomasulo). Se reconstruyó como
  tabla con las 25 ecuaciones leídas de las anotaciones StarMath del `.odt` y se
  comparó con la página 42 renderizada. La lectura de las ecuaciones no tuvo
  revisión humana.
- Los títulos terminados en `.` o `:`, las negritas usadas como título y los
  listados con numeración distinta de 1 se ajustaron para el lint; los números
  originales se conservan como texto (`3\.`). Las celdas vacías de tablas llevan
  el comentario `<!-- vacío -->`.

## Recorrido para revisar

- [Autoestudio](../../notes/2019/guia-autoestudio/guia-autoestudio.md).
- [UT-4: teoría con figuras recuperadas](../../notes/2019/teoria/arquitectura-de-los-procesadores/arquitectura-de-los-procesadores.md).
- [UT-6: teoría con figuras recuperadas](../../notes/2019/teoria/unidades-de-entrada-salida/unidades-de-entrada-salida.md).
- [Proyecto ABACUS](../../notes/2019/practica/arquitectura-de-los-procesadores/proyecto-abacus.md).
- [Condiciones iniciales](../../notes/2019/practica/arquitectura-de-los-procesadores/abacus-condiciones-iniciales.md).
- [Soluciones de lenguaje de máquina](../../notes/2019/practica/lenguaje-de-maquina/guia-resuelta-lenguaje-maquina.md).
- [Problemas complementarios](../../notes/2019/practica/circuitos-secuenciales/problemas-complementarios-secuenciales.md).
- [Temas del final integrador](../../study-guides/guia-final-integrador-2019.md).
