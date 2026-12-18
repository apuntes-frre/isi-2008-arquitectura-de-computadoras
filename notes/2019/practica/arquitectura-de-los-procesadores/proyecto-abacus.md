# Trabajo práctico: Secuenciador de ABACUS

> Universidad Tecnológica Nacional — Facultad Regional Resistencia. Ingeniería
> en Sistemas de Información — Arquitectura de las Computadoras. Autores:
> AGUILAR, María Laura; OCHOTECO, Pablo. Año: 2014. Fuente: OneDrive,
> `2019/ABACUS/Proyecto Unidad de Control ABACUS.docx`.

## Contenido

- [Introducción](#introducci%C3%B3n)
- [Concepto de secuenciador](#concepto-de-secuenciador)
- [Secuenciadores cableados y microprogramados](#secuenciadores-cableados-y-secuenciadores-microprogramados)
- [Distribuidor de fases](#el-distribuidor-de-fases)
- [Biestables de estado](#biestables-de-estado)
- [Ecuaciones lógicas](#ecuaciones-l%C3%B3gicas)
- [Proyecto](#proyecto)
- [Condiciones iniciales del simulador](abacus-condiciones-iniciales.md)

## Introducción

Para analizar el funcionamiento de un computador digital partimos de la
siguiente base: un programa es registrado en memoria antes de comenzar su
ejecución. Esta memoria se llama Memoria Central o Memoria Principal y entorno
suyo se organiza el resto de las diferentes unidades de la máquina. Esta memoria
almacena dos clases de información: las instrucciones del programa que la
máquina deberá ejecutar y los datos (operandos) con los cuales efectuará la
máquina los tratamientos dictados por las instrucciones. La Unidad de Control
tratará las instrucciones y la Unidad Aritmética y Lógica tratará los datos, de
acuerdo a lo “indicado” por la Unidad de Control (UC).

La UC extrae de la memoria central la nueva instrucción a ejecutar, la analiza y
establece las conexiones eléctricas correspondientes dentro de la ALU, extrae de
la memoria central los datos implicados por la instrucción, desencadena el
tratamiento de dichos datos en la ALU y, eventualmente, almacena el resultado en
MC. La ALU opera con los datos que recibe siguiendo órdenes de la UC.

Al conjunto UC y ALU se lo denomina Unidad Central de Procesamiento (UCP) o
Procesador Central (cuando están integradas en una sola pastilla -chip- se
denomina microprocesador).

La UC necesita dos registros para operar:

1. Contador de instrucciones, contador de programa o contador ordinal, que
   contiene la dirección de la próxima instrucción por ejecutarse. Este registro
   aumenta su contenido en uno para pasar a la siguiente instrucción.

1. Registro de instrucción, que contiene la instrucción extraída de la MC. Este
   registro tiene (al menos en Abacus) dos partes: el código de operación, que
   indica que tratamiento se debe seguir, y la dirección del operando.

La UC tiene un órgano denominado Generador de secuencias o Secuenciador que,
luego de analizar el código de operación, distribuye las microórdenes al
conjunto de unidades del computador para hacerles ejecutar las distintas fases
de la instrucción en curso.

![Esquema 1 del proyecto original](../../../../resources/2019/abacus/esquema-01.png)

![Esquema 2 del proyecto original](../../../../resources/2019/abacus/esquema-02.png)

Ahora, ¿Cómo “indica” la Unidad de Control a las distintas partes del computador
lo que debe hacer para llevar a cabo una instrucción? La Unidad de Control es el
órgano más complejo dentro del computador, junto con los biestables de estado de
la máquina, el distribuidor de fases y el código de operación del registro
instrucción (RI) se provee la información necesaria para que le máquina sepa lo
que se debe hacer. Por lo que el secuenciador toma estos datos como entrada para
poder lanzar las microordenes necesarias para el funcionamiento de dicha
instrucción.

A continuación se verán los componentes de la Unidad de Control y al finalizar
se mostrará un esquema de la máquina completa.

## Concepto de Secuenciador

El secuenciador central de un ordenador es el órgano que genera las
microórdenes, que son distribuidas a lo largo de la ruta de datos para activarla
y gobernar sus diversos elementos constituyentes. Es un circuito combinacional
que tiene de entrada la información de los biestables de estado, junto con el
distribuidor de fases y el C.O. del registro instrucción.

![Esquema 3 del proyecto original](../../../../resources/2019/abacus/esquema-03.png)

## Secuenciadores Cableados y Secuenciadores Microprogramados

Existen dos tipos de secuenciadores, los de lógica cableada y los
microprogramados. Los Secuenciadores Cableados son realizados en forma de
circuito combinacional, son más antiguos y fueron en un principio los utilizados
y presentados en la máquina de Abacus. Pero a medida que fue aumentando la
cantidad de instrucciones de los computadores y por ende la cantidad de
microordenes a ejecutar, este sistema fue quedando en desuso y dando espacio a
una nueva era de secuenciadores, los microprogramados. Los Secuenciadores
Microprogramados introducen una memoria de control dentro de la Unidad de
Control, junto con un pequeño programa llamado microprograma para cada
instrucción. Estos nuevos secuenciadores hacen un uso más eficiente y velozde la
UC para poder ejecutar cada instrucción y mandar las microordenes necesarias
para tu correcta ejecución.

Nosotros estudiaremos a fondo el secuenciador de lógica cableada.

## Secuenciadores de Lógica Cableada

Principio del Secuenciamiento:

El Objetivo es generar microórdenes distanciadas en el tiempo por retardos
apropiados, Una cadena de retardos permite, en el plano teórico, realizar esta
función. Por ejemplo, el inicio de la instrucción de almacenamiento en Abacus,
suponiendo que la dirección de la instrucción se encuentre sobre el bus S será
efectuado por la cadena de retardos, muy esquemáticamente indicada a
continuación:

![Esquema 4 del proyecto original](../../../../resources/2019/abacus/esquema-04.png)

## El Distribuidor de Fases

En la mayoría de los casos se sincronizan las distintas microórdenes con señales
temporales regularmente espaciadas, provenientes de un mismo reloj. A cada
impulso de reloj debe ser generado un cierto número de microórdenes.

Al ser idénticas todas las señales de reloj, es preciso dar al secuenciador los
medios para situarse por referencia al tiempo, por ejemplo, para saber en qué
fase del ciclo de la instrucción se encuentra; ésta es la función del
distribuidor de fases, que partiendo de los impulsos periódicos del reloj,
produce señales de impulso o de nivel acordes a las diferentes fases del ciclo
de memoria o de la instrucción.

En la máquina de Abacus, todas las instrucciones se realizan en 2 fases, es por
esto que solo tiene dos biestables en su distribuidos de fases.

![Esquema 5 del proyecto original](../../../../resources/2019/abacus/esquema-05.png)

En un instante determinado, solamente uno de los biestables B<sub>0</sub>,
B<sub>1</sub> está posicionado a 1. El próximo impulso de reloj devolverá este
biestable a cero y posicionará el siguiente biestable a 1. Los niveles lógicos
Θ<sub>0</sub>, Θ<sub>1</sub>, serán ciertos uno a continuación del otro, pero
solo uno en un momento dado. Los impulsos θ<sub>0</sub>, θ<sub>1</sub>,
sincronizados con las señales de reloj, se producirán cada dos batidos.

## Decodificación de la Instrucción

La instrucción consta de diferentes campos de información de interés para el
secuenciador, como son el código de operación, las condiciones de
direccionamiento, la dirección de registros o de unidades periféricas, etc. El
decodificador de instrucción se encarga de realizar esta decodificación.

## Biestables de Estado

Se define al estado del computador por el contenido de un cierto número de
biestables, llamados biestables de estado. Abacus consta de los cuatro
biestables representados en la siguiente figura:

![Esquema 6 del proyecto original](../../../../resources/2019/abacus/esquema-06.png)

El primer biestable, detención/marcha trabaja en conjunto con el reloj interno
de la máquina, conforme dicho biestable este en 1, la maquina va estar en
marcha, si ocurre alguna eventualidad o error por la que hay que parar el
funcionamiento, se la pone en 0 y la máquina deja de funcionar.

Los biestable de ciclo instrucción y ciclo operando también trabajan en
conjunto, indican a la maquina si se encuentra en un ciclo de búsqueda de la
instrucción a realizar o en un ciclo de ejecución de la operación. Solamente uno
de los dos está puesto en 1 a la vez.

El ultimo biestable se encuentra en la ALU e indica el signo del acumulador, se
encuentra en 1 si el signo es negativo (AN: acumulador negativo) o en 0 si es
positivo (acumulador positivo).

## Esquema Completo de Abacus

![Esquema 7 del proyecto original](../../../../resources/2019/abacus/esquema-07.png)

## Señales de Control y Microordenes

Para que la unidad de control realice su tarea debe tener entradas que le
permitan determinar el estado del sistema y salidas que le permitan controlar el
comportamiento del mismo.

Como se ha indicado anteriormente, continuando con el ejemplo de Abacus, las
entradas al secuenciador serán:

- Las señales del distribuidor de fases.

- Señal de los biestables que indican el subciclo que se está ejecutando
  (I-subciclo de búsqueda de la instrucción, O-subciclo de búsqueda del
  operando)

- Señal del biestable S que indica el signo del acumulador

- Código de operación y condiciones de direccionamiento del reg. de instrucción.

- Señales de control de bus de control, incluye interrupciones, de
  reconocimiento, etc. (no se contempla en el análisis a fin de facilitar el
  estudio del funcionamiento)

Las salidas del secuenciador serán:

- Señales de control que gobiernan la transferencia de datos, funciones
  específicas de la ALU, control de memoria y control de los módulos de
  entrada/salida.

Resumiendo, se podría decir que el objetivo del secuenciador es general las
señales de control o microórdenes para gobernar el funcionamiento del
computador. En la siguiente figura se observa un esquema general de lo descrito
anteriormente.

Para lograr diseñar los circuitos que generan estas señales se deben seguir dos
pasos:

1. Trazar los cronogramas deseados para cada instrucción del conjunto de
   instrucciones que admite la CPU.

1. Relacionar cada microórden que aparece en los cronogramas con los batidos del
   reloj del distribuidor de fases y con las distintas informaciones de entrada
   y de estado del secuenciador. Esto se denomina formular las ecuaciones
   lógicas de la máquina.

## Ecuaciones Lógicas

Un vez realizados todos los cronogramas, el paso siguiente consiste en,
microórden por microórden, buscar todas las veces que debe ser activada y de
ellas deducir la expresión lógica en relación con las informaciones de entrada y
de estado del secuenciador. El conjunto de estas expresiones constituye las
ecuaciones lógicas del ordenador.

A continuación se observan todas las ecuaciones para formar el secuenciador de
Abacus:

| Microorden | Ecuación |
| -- | -- |
| ENS | $ENS=\theta_0$ |
| ICM | $ICM=\theta_0$ |
| PACM | $PACM=\theta_0$ |
| LEC | $LEC=I+O\cdot\overline{alm}+(\overline I\cdot\overline O)$ |
| ESC | $ESC=O\cdot alm$ |
| SRM | $SRM=I\cdot\Theta_0+O\cdot\overline{alm}+IND\cdot\Theta_1\cdot(\overline I\cdot\overline O)$ |
| TMS | $TMS=IND\cdot\overline I\cdot\overline O\cdot\Theta_1$ |
| ENI | $ENI=\theta_1\cdot I$ |
| SRD | $SRD=\Theta_1\cdot I\cdot(sum+sus+and+or+alm+sap\cdot AP+sai)$ |
| SRP | $SRP=\Theta_1\cdot I\cdot(pac+sap\cdot AN)+\Theta_1\cdot O$ |
| INCP | $INCP=\theta_1\cdot I$ |
| ENP | $ENP=\theta_0\cdot(sap\cdot AP+sai)$ |
| SUM | $SUM=sum\cdot O$ |
| SUS | $SUS=sus\cdot O$ |
| AND | $AND=and\cdot O$ |
| OR | $OR=or\cdot O$ |
| ENA | $ENA=O\cdot\overline{alm}$ |
| EAC | $EAC=O\cdot\overline{alm}\cdot\theta_0$ |
| PAC | $PAC=pac\cdot\theta_0$ |
| SAC | $SAC=O\cdot\Theta_0\cdot alm$ |
| ENM | $ENM=O\cdot\theta_1\cdot alm$ |
| SI | $SI=\Theta_0\cdot O$ |
| RI | $RI=\theta_0\cdot I\cdot(sum+sus+or+and+alm)$ |
| SO | $SO=\overline{IND}\cdot\theta_0\cdot I\cdot(sum+sus+or+and+alm)+IND\cdot\theta_0\cdot\overline I\cdot\overline O$ |
| RO | $RO=\theta_0\cdot O$ |

La notación conserva la distinción del original: $\Theta_i$ representa señales
de nivel y $\theta_i$ señales de impulso. $\overline{alm}$, $\overline I$,
$\overline O$ y $\overline{IND}$ mantienen sus barras de negación.

El secuenciador de abacus será la materialización de sus biestables de estado y
del circuito combinacional correspondiente a las ecuaciones lógicas. Es de
destacar que el ordenador Abacus es una máquina simple con un conjunto de
instrucciones reducido para facilitar su estudio.

## Proyecto

Como se pudo observar, más allá de las definiciones y la idea que nos podemos
hacer del Secuenciador de la máquina de Abacus, no existe ningún esquema
completo de como es el secuenciador por dentro. Esto es debido a la complejidad
del circuito, ya que al poseer tantas ecuaciones lógicas para funcionar hace que
el esquema sea muy denso.

Nosotros como proyecto quisimos simular el secuenciador de Abacus, dimos con un
programa que se llama Logisim. Un simulador lógico que permite diseñar y simular
circuitos electrónicos digitales mediante una interfaz gráfica de usuario.

Nos dividimos las ecuaciones lógicas y las representamos a todas, para dicha
nuestra el circuito funcionó. Por lo que venimos a mostrar por primera vez una
imagen visual del secuenciador por dentro. Obvio que para poder hacerlo
funcionar también tuvimos que diseñar el entorno del mismo, para que tenga las
entradas necesarias para poder funcionar.

## Material del simulador

- [Condiciones iniciales de funcionamiento](abacus-condiciones-iniciales.md).
- [Circuito Logisim original](../../../../resources/2019/abacus/secuenciador-abacus.circ).

El circuito se conserva sin modificaciones; la incorporación documenta el
proyecto y no certifica la corrección de su simulación.
