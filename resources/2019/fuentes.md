# Fuentes de las transcripciones recuperadas

Fuente canónica: carpeta **Arquitectura de Computadoras** de OneDrive, indicada por el propietario del repositorio. Las rutas de la tabla son relativas a esa carpeta; el año de archivo no sustituye la fecha de elaboración indicada por cada documento.

## Documentos

| Archivo en OneDrive | Contenido incorporado | SHA-256 del original |
| --- | --- | --- |
| `2019/Apunte_de_Arquitectura/06 - UCP.odt` | 33 figuras recuperadas en UT-4 | `55bc2dc43600724c15bd2d552d88cb301e9293c4b5e7ff57cf5a8e277e3439af` |
| `2019/Apunte_de_Arquitectura/05 - ALU.odt` | Diagrama del multiplicador celular en UT-4 | `e6c148390fcba757f282a8eda93b3ccc98f20aefd063953293370c3e047af4e2` |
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
- Las imágenes PNG/JPEG se extraen del documento. Los objetos WMF de teoría se convierten a SVG; se recortan los márgenes y se normalizan los caracteres de la fuente Symbol para conservar su representación.
- Las ecuaciones, tablas booleanas y los 25 microórdenes de ABACUS se transcriben en LaTeX dentro de Markdown. Se distinguen $\Theta_i$ y $\theta_i$ y se conservan las barras de negación.
- Los diagramas PDF se extraen o se reproducen mediante recortes de las páginas, conservando los rótulos y conexiones del original.
- Las erratas matemáticas y las inconsistencias de programas se identifican junto al contenido. No se confunde fidelidad documental con corrección matemática o ejecución verificada.
- Se compararon las 35 páginas de autoestudio, las 12 de soluciones y las 7 de problemas complementarios. La página 25 de autoestudio solo tiene encabezado y pie; la página 22 continúa la bibliografía.

## Recorrido para revisar

- [Autoestudio](../../notes/2019/guia-autoestudio/README.md).
- [UT-4: teoría con figuras recuperadas](../../notes/2019/teoria/UT-4/README.md).
- [UT-6: teoría con figuras recuperadas](../../notes/2019/teoria/UT-6/README.md).
- [Proyecto ABACUS](../../notes/2019/practica/UT-4/proyecto-abacus.md).
- [Condiciones iniciales](../../notes/2019/practica/UT-4/abacus-condiciones-iniciales.md).
- [Soluciones de lenguaje de máquina](../../notes/2019/practica/UT-5/guia-resuelta-lenguaje-maquina.md).
- [Problemas complementarios](../../notes/2019/practica/UT-3/problemas-complementarios-secuenciales.md).
- [Temas del final integrador](../../study-guides/guia-final-integrador-2019.md).
