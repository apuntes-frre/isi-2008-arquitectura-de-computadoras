# ABACUS — Condiciones iniciales de funcionamiento

> Fuente: OneDrive, `2019/ABACUS/condiciones iniciales funcionamiento.docx`.
> El documento no consigna autor ni fecha; se conserva en el archivo de 2019.

Tras un arduo análisis del comportamiento del decodificador, así como de los diferentes cronogramas de las instrucciones presentados en el libro de Meinadier se llega a la conclusión de que el decodificador para que el secuenciador funcione correctamente debe estar previamente activado en la fase de operando de la instrucción precedente, por dicho motivo no es posible modelar este comportamiento en el diagrama presentado más que de forma manual. Es decir que las ejecuciones de todas las instrucciones presentadas en el libro siempre se inician con una instrucción precedente ya en ejecución que es la encargada de mantener activo el decodificador.  

## Valores de inicio de biestables

Activar el reloj

$\text{Marcha/Detención}=1$

Distribuidor de Fases = Biestable Para N0/I1 = 1 (el biestable superior)

Pin del decodificador $=1$ 

CO = (algunas de las operaciones que intervienen en el seteo del biestable I 011/100/101/110/111)

$O=1$ 


Ver el [proyecto del secuenciador](proyecto-abacus.md).
