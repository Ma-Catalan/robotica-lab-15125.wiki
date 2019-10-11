# 1. Resumen
<p align="justify">En el presente informe se detalla la actividad práctica desarrollada como segunda experiencia en el laboratorio de “Tópico de la especialidad: Robótica”, la cual consistió en un primer acercamiento al mundo de los microcontroladores y la programación al trabajar con una placa Arduino en el desarrollo de circuitos sencillos, iniciando por la instalación del programa, continuando con la realización de las correspondientes conexiones del circuito y finalizando con la configuración, uso y modificación de un código básico a subir y ejecutar para conocer su funcionamiento. Adicionalmente, se investigó sobre el funcionamiento de un LED, elemento básico de un circuito electrónico.</p>

**Palabras clave:** _Arduino, Programación, Circuitos._

***

# 2. Objetivos
## a)	Objetivo General
<p align="justify">Iniciar al alumno en el mundo del hardware libre y los microcontroladores utilizando la plataforma Arduino a partir del primer uso, configuración y trabajo con este microcontrolador al desarrollar un circuito básico con luces LED.</p>

## b)	Objetivos Específicos
* Instalar el entorno de trabajo de Arduino
* Realizar primer uso de software y hardware Arduino.
* Realizar la conexión y configuración inicial de la placa Arduino.
* Conocer las generalidades y funcionamiento de la placa Arduino.
* Conocer el lenguaje de programación que utiliza Arduino.
* Aprender a crear programas, modificarlos, verificarlos y subirlos a la placa Arduino.
* Montar un circuito básico para la manipulación de un led.

***

# 3. Desarrollo Experimental
<p align="justify">Esta sesión práctica se dividió en tres partes principalmente: inicialmente se realizó la instalación del entorno de trabajo de Arduino en el computador, junto a su configuración y conexión de la placa a los puertos USB del computador. Luego, se desarrolló de un circuito electrónico básico consistente en una resistencia y un LED y Finalmente, se modificó un programa básico que permitiera controlar el encendido del LED a partir del microcontrolador Arduino. 

> **Nota:** _Debido a una limitada cantidad de materiales disponibles en el laboratorio, la experiencia se realizó en parejas, realizando esta sesión experimental **Joaquín González** y **Macarena Catalán**._</p>

## 1. Instalación del entorno de trabajo Arduino

Debemos descargar e instalar el entorno de desarrollo de Arduino (IDE), y comprobar que está correctamente configurado. Para ello vamos a la página de descarga: http://arduino.cc/en/main/software.
1. Se debe buscar y descargar la versión más reciente del IDE (Entorno de desarrollo de Arduino), que actualmente corresponde a la versión 1.8.10. 
1. Seleccionar la versión correspondiente a nuestro sistema operativo (Existen versiones para Windows, Mac OS y Linux) y descargar, dependiendo del sistema operativo, el tamaño del archivo a descargar puede ser desde 93 a 200 MB.
1. Una vez finalizada la descarga, ejecutar el archivo descargado como administrador y seguir las instrucciones que se indican para su instalación. En caso de desconocer qué significan las distintas configuraciones que se muestran al instalar, realizar la instalación con las opciones por defecto.
1. Al cabo de unos minutos finalizará la instalación, y en el área de trabajo del equipo aparecerá el icono de Arduino.

> **Nota:** _Debido a las dificultades técnicas presentes en la Universidad con respecto a la conexión a internet, se espera que este paso se realizara de manera individual por cada alumno, llegando a la sesión práctica con el programa y configuraciones ya realizadas._

## 2. Desarrollo de circuito electrónico
<p align="justify">En la actividad relacionada a los circuitos electrónicos, se propuso el desarrollo de dos circuitos básicos, el primero consiste en el ensamblado de un circuito simple compuesto de un LED y una Resistencia sobre la protoboard y el segundo, con la adición de un potenciómetro al circuito antes mencionado. 

> **Nota:** _Debido a las dificultades técnicas de la actividad anterior, correspondiente a la instalación del programa Arduino y a problemas en la conexión y reconocimiento de la placa en los computadores, se realizó únicamente el primer circuito._

1. Para esta parte de la sesión experimental se propuso realizar circuito presentado a continuación, utilizando un LED, una resistencia, una protoboard, cables para realizar las conexiones y la placa Arduino, el objetivo terminal de esta actividad es lograr encender el LED:</p>
<p align="center">
<img src="https://lh3.googleusercontent.com/uYXvz5PBzpgDset5yIGd7KzbOBUUqSfuvIvoVrfh1t2YkEHUNkZxOLRX_HbAh68JuHxfXht4cYb-MpDFny6CxSmd5UUzuw0xY5EMtCYyw7Qir09SdbBmQVRxBSnjO4bNq4FCS8qMRpwTs53-ohWLO8t_djmK_ujtdhKSoNM7AQrcl60psou_WmvGB0O7t0dNehnJOSCBNoIfgsaAeBilOrJOoT1KDeRJWm6yqkXmv2-5IRkr6ZoFuK2lWOMHok9v97gt6XJRVEza356W-gEwfYuG0Jc_crm1wUi1lBs6lLTZN5Gs_iR-2WdyQbvbHUMJljBRpjXM56fML9B6L-51iLl-OOpveKgSpPwm5fquzL3TuRDWC7zL8xkn90_Zgpeo8yjAXaebg86Z3vHlx6qacpbGMtmXTKABGJ5KBxiprCAVS1KArEjCAyvktv7dye-tI6sG8w3IdtYANegmVqvxbYaTEfjCPPd7DbEozDkXW1sqE1Z3J2DERh03-DnO0Lrhnq6fi4nsd6Sw40Fdi6stFC3RYho-3Qt2U7fmMZXRjznAicYIvwhArPrO1wZ7RIcvDWFRv2em8C0YjMACGWHFn63k2g_O0DqwFEc0gpdiL5yCzDRRtmPXg4WG7ZSTK11F765AD3VDO1ekRXH5pW1cpU8NFvw-NzPAg5bu6u0n8LZhOthpJXFe1A">
</p>
<p align="justify">
2. Las conexiones se realizaron de la forma en que se muestra en la figura a continuación, poniendo especial cuidado en la conexión del LED, ya que se debe ubicar de una manera específica para que se encienda. 

> **Nota:** _También se realizaron algunas modificaciones a lo propuesto por el profesor, puesto que pese a que se recomendaba realizar la conexión en el PIN 13 (A la derecha en la placa Arduino), el LED no encendía aunque se encontraran correctamente realizadas las conexiones, por lo que se cambió a la conexión de 5v (A la izquierda en la placa Arduino)._</p>
<p align="center">
<img src="https://lh3.googleusercontent.com/mj29t1Thb0sowcSY4EOMzgk9JnokvK5O3dl0UUDc6B1vF_5FVA84s-giNieBT0wheOpQ_XZBugeDsKCwSQNWIsOvNELqIW1WRBFbINi-ntXcnmVIf_ymDsKwZCJ6w8GYRsMf0X0d0lENh5cmAVeQRvpp3182AEBqpCp2PKhzgGJAxFJDkoYaf5bHCjrv7fELEZ7INq08tMXHWSsBOBcu68hzSm0wZFdsXoDrDR2P1dFuN2Wp9SUITMW2HEv64EiwwFY-GVjUWjP5VlXGRqIHnsKS3tRAdW46fXqikqjdLoeegTD84p-Damj-M5rWA2IHduNdcnJVxVgxH805g8lL43H-9LoQs9CoUYBfrS7JTQvuN251O4UOogWbdVmq8AQ1yYq-nIJoZCJ5RneuXt0rcpj4oe2Cl6X3JPVl2x-CTg8zj3Rz1dOvP3iCAHUPdwlFY_1xpzWKdpkqO71SfpGkZPLm2JjHMsTmoWUkcZ17i7XiEfqxtv1LrkFtz4P_JFHfiVzDifS43BKFAOM274FQ1cgdCJz0bDrBVpPoYQWxIZcOWVtF2U5PILu4g3IFtwZEnwN3t-DMELBUNeKorhXcWAlYFbxIZyVllQdynPZmep01nvRuhzq6OaN4mTZpqqMNQbp161UqfpAhRKp_T89Jk2ATBlRZU882Fx-sd4gmJEnRIoqgWgy16A">
</p>

## 3. Utilización Arduino para controlar LED
<p align="justify">Finalmente, la última parte de esta sesión práctica consistió en controlar en encendido de nuestro LED a partir del microcontrolador Arduino, para esto, se conectó la placa mediante el puerto USB al computador para iniciar con la programación de un código básico. Para esto se debieron seguir los siguientes pasos:

1. Conectar la Placa Arduino en conjunto con el circuito electrónico al computador mediante un puerto USB.
1. Abrir el programa Arduino con permisos de Administrador en el caso de que no se haya instalado de esa forma.
1. Ir a **Herramientas** y verificar que en **Placa** se encuentra seleccionada la opción de **Arduino/Genuino Uno**
1. Ir a **Herramientas** y verificar el puerto USB de nuestro computador en el cual se encuentra conectado Arduino.</p>

> **Nota:** _Debido a problemas de conexión con el computador, posiblemente por Drivers faltantes al no contar con internet al momento de realizar la instalación del programa, los computadores del grupo no reconocían la placa Arduino, y después de mucho rato de mantenerlos conectados (20 minutos aproximadamente) logró hacerlo, no era en todos sus puertos._

Luego, procedemos a editar dos programas que Arduino trae a modo de ejemplos básicos, para esto nos dirigimos a **Archivo,** luego a **Ejemplos**, posteriormente seleccionamos **01. Basics** y finalmente abrimos el programa **Blink**, que es un programa que básicamente enciende y apaga el LED, realizando un ciclo en que mantiene un determinado tiempo el LED encendido o apagado (1000 milisegundos). Para esto se estudian dos casos:

1. La modificación del programa **Blink** definiendo una variable **int Led= 13;** para que en caso de ser necesario cambiarlo, no se deba modificar todo el código sino que únicamente esa línea.</p>
<p align="center">
<img src="https://lh3.googleusercontent.com/QS6mN-150P951RFed6WV0pVRJYa6YrnDd2y9LCeSoEMsoq8ll5JRZkMioahIEi_OM-bXpTxWgIKLY2m_4ORs4LTtReTRvhEx6_JWgSq1Hza7Amek_n_cYxIpxrpcQ01T5b51jufAlBm1jNIJ_5o1HG0I15JyHvw3b-HDtwtyb00MVRvnJn4daJWcNgcSFXgBSsRXZ5F9CRxROKZHXIhMVOTMz-7zOzCOhpjqjdUialY-3Vmn9JRGTWshsFzCuyZOH4AXA4SiiMSJcR1JLFUI9UFyH1VnA4qDUC_y9d9oRYt_tqCza20mOzDEr8VuXCZMo8mmPTuazzk7cgvorlZCfVN1qdHQoE0PCb-UmCwTZtrIjViWcadazrycRZD3k4dH1wjrtLei9sISNELbTWNw4LWIcKof42jJjj8cgVsqb3Re5jporl0NY5co9pDJ4auPmjauAl9_tYPUl2rYjXxtueOdTkJCIKdEW9qzBa8YJsoExTzDNMTvCwEG3peD88502lzqPSazXEVFJ7y-o8vnexrpPyOrN735mriRpANVdt7dnaMGbsPLxTpg5J0o2l2AJyAcy5vmQoHt4UmbLltrtmr0xG577ypmcWcPYaEzhxY6sVyRY6FTsqAzjP-k4TIpH4zpr4c8OlRwguDPLsX51mXsBAo4w9uGE8XxG4-61gsjMJaDOpudsw"></p>

<p align="center">Para revisar el código completo: <a href="https://github.com/Ma-Catalan/robotica-lab-15125/commit/9b4e9ea2cff7ddeb6e1b0e53117ee1aa36ee15bb#diff-e49d427c75b655988bd265d48a31a0b6"> LINK</a></p>

2. La modificación del programa **Blink** para que el tiempo que se mantiene el LED encendido o apagado se vaya incrementando en cada ciclo a razón de **i**, para esto se utiliza la función **For** que repite el ciclo para un **i** desde 1 hasta 11, por lo que en cada etapa se incrementa en 100*i segundos:
<p align="center">
<img src="https://lh3.googleusercontent.com/8hCZStTpL2Km5xf4nWIiSNdgX1xC7Bn5wY71Td83FxM__yOUyLA1I7-IbgGN9GQci9k4K5YXYmspf9nre5B9qu9wZ0icd13gLOKlhwg1xo0rHFImBxPrQq2auIeAd5yA1iwloMflG4bWVwqA8bonZa_bwee_ZW5jx4UB6scoMTyFXHhcN_tTmcbR5DRBIMTujqNn9FvnjGKMilRh0HS_3KqXO-JoQ5voOJJiZrAj_v2uQ1Z05cmZCyzS5HylnZtHkZ8ka-tEA-fmT3efh5D8CcnhxhRuwzZNSrtjk9dxmajkGC-mGLvWwgHyXmlbyHHddRmmI3rola4rK231HS9Kn-l3RddeueFE_w7_pVm-mU6-FafPPesrfskh72YrKROSK8NF3cYuvGQGcbh0rZSt2C3MPZnghW7aP3OkEoWclrgemEvllXPpIzCsz9OP9hYKRJqtrLirToBJP6dwRwbvjRC3YGJwULqOeX-TwJ5Xmsahu9-dCvEJP_GKNTd3-JkCrnt7n3qa8Yror6UX4GPUfH9qzxhF16VPIGdTRcHuU2gC46dOTzY57agEvc2E65JBbYm-k-8-MxkCfGKH5W9_jpElEifeLz57cNopV3RLb7j6-qOzTfHr0mEiSXlZx4S_tAWzau3xAmLEAyBNR6cFMTe9CSmF6cBwN0qOEpc4hZHrwOb2lb31Lg"></p>

<p align="center">Para revisar el código completo: <a href="https://github.com/Ma-Catalan/robotica-lab-15125/commit/caaebee02b0dfe13f72db224420d37f057f7a195#diff-d38fc1f1040506e4d04e53ec3e99bdfc"> LINK</a></p>

3. Finalmente, se debe dar click en **Programa**, luego **Verificar/Compilar** que nos indica si el programa tiene algún error en su código y por último, si el programa está correcto, se debe dar click en **Programa** nuevamente pero ésta vez en **Subir**, lo que enviará nuestro programa a la placa Arduino.

***

# 4. LED (Light Emitting Diode)

## A. Qué es un LED
Un **LED**, acrónimo de “Light Emitting Diode”, o diodo emisor de luz de estado sólido, constituye un tipo especial de semiconductor, cuya característica principal es convertir en luz la corriente eléctrica de bajo voltaje que atraviesa su chip. Desde el punto de vista físico un LED común se presenta como un bulbo miniaturizado, carente de filamento o de cualquier otro tipo de elemento o material peligroso, con la ventaja sobre otras tecnologías que no contamina el medio ambiente.

1. <p align="justify">En la actualidad los nuevos materiales desarrollados por los investigadores han permitido que se puedan reproducir todos los colores del espectro electromagnético visibles al ojo humano incluyendo el blanco, y los no visibles como el infrarrojo (IR) y el ultravioleta (UV), dependiendo principalmente del material semiconductor que se haya empleado en su fabricación. Al mismo tiempo se ha incrementado en varias veces la eficiencia lumínica de los LEDs.

2. Todos los diodos LEDs poseen una construcción sólida. La principal característica que los diferencia de otras fuentes de luz es que no poseen filamento ni partes frágiles de vidrio, lo que les permite absorber vibraciones extremas y golpes sin llegar a romperse ni estropearse. 

3. El chip emisor de luz es la parte principal de un LED y se encuentra encerrado en una envoltura o cápsula de resina epoxi transparente o también tintada del mismo color de la luz que emiten, pudiendo tener formas y tamaños diferentes. Desde el mismo chip que se encuentra encerrado en el interior de la cápsula parten dos terminales que atraviesan su base y salen al exterior para que se puedan conectar a un circuito eléctrico de corriente directa (C.D.), de forma tal que el LED quede polarizado directamente. Cuando el LED es nuevo, el terminal más corto corresponde al polo negativo (–) del chip, mientras el más largo corresponde al polo positivo (+).</p>

## B. Partes que componen un LED
Las Partes que componen un LED común se pueden apreciar en la siguiente imagen, poseen 4 componentes básicos en su estructura:
<p align="center">
<img src="http://www.tecnicasei.com/wp-content/uploads/2014/06/como_funciona_LED2.gif" width="500" height="300"></p>

* Material emisor semiconductor, montado en un chip-reflector. Este material determina el color de la luz.
* Los postes conductores (cátodo y ánodo).
* El cable conductor que une los dos polos.
* Un lente que protege al material emisor del LED y determina el haz de la luz. Éstos poseen polaridad (siendo el ánodo el terminal positivo y el cátodo el terminal negativo), por lo que funcionan únicamente al ser polarizados en directo.

## C. Cómo funciona un LED
<p align="justify">Cuando la electricidad pasa a través de un diodo, los átomos de uno de los materiales (contenido en un chip-reflector) son excitados a un mayor nivel. Los átomos en el primer material retienen mucha energía y requieren liberarla. Esta energía libera electrones al segundo material dentro del chip-reflector y, durante esta liberación, se produce la luz.

En otras palabras, la electroluminiscencia se da cuando, estimulados por un diferencial de voltaje, las cargas eléctricas negativas (electrones) y las cargas eléctricas positivas, al combinarse entre sí, dan como resultado la liberación de energía en forma de fotones.

Esto tiene como resultado una generación de luz mucho más eficiente ya que la conversión energética se da con mucho menos pérdida en forma de calor, como sí ocurre con las bombillas incandescentes tradicionales.</p>

## D. Potencia de trabajo de un LED
Siempre hay variaciones entre las composiciones de los diodos, e incluso pequeñas entre diodos de la misma clase, pero en general, la caída de voltaje depende del color y del brillo del led. La siguiente tabla muestra las caídas de voltaje de varias clases de led.

<p align="center">
<img src="https://lh3.googleusercontent.com/lupWPucs_HHNxt142HwaCKZw_SwgiWIkylRqRBRPn1DbIkz471rO-NgWAh72vIgjqcVOkL3UOzuOgn7HH9qKHYeeH9oW9VM7NMmiMEEKsmTtFBebDNfYVY3dNA_wKxqZp1eeoT63ebqVU6jKHVRpbKqJtRrxoVZEbCAjy3HlyQTY4fqcUG05rhRRJ3mdtlLRl1sNq3oIlYsMxU8NDlcr2MYzME22MxoU5313MMdZZ4FlkH3CGEvuUsfpH6wm14rI8FGYvhpjwGbYFln5cpp9OGAR0xZZpKsi43yVUzmY81ETVojnsuDcwpNCZhP0ZyWKC8Q_XdyniFImYDIboLSR1_-ALkr2V2wM_M2FwucDFaptrgdHsycBc9M3trqjVloxJ-B5EzRoC7DHO538llaV7jFdGycib3PVijQwQqj85SNiPo3o8RNiU6rR5JiEvP007yaj1ragx5EuabRSNg2o3tu9TBHSygu8mZ166X561uheZRMnUv9ijab4VQdidWM9aKEoh4-0MHbsOmtgni3PNzH8ErNluGyQqtCoZ9UskfVgTIjoseKcNNwPXXazF2Nh-RrchV13p6pSrosxjrkNuSFaJC41ywkerkIP7FdYF0Zy0tihScYC_Ul2VJ_V8qnJYHqslDWqOVkmqJgh6125JaBOAFl5qkRZXxgM-tvw2Z9FTlfCOuqF4A=w592-h207-no"></p>

La mayoría de los fabricantes recomiendan 10 mA para los diodos azules de 430 nm, 12 mA para los tipos que funcionan con 3.4 voltios y 20 mA para los diodos de voltajes menores.

En el siguiente <a href="https://www.inventable.eu/medir-tension-led/">LINK</a> se encuentra perfectamente detallado y de manera simple el procedimiento para medir la tensión de un LED común.
***

# 5. Análisis y conclusiones
<p align="justify">Arduino es una plataforma de desarrollo basada en una placa electrónica de hardware libre que incorpora un microcontrolador re-programable y una serie de pines hembra, los que permiten establecer conexiones entre el microcontrolador y los diferentes sensores y actuadores de una manera muy sencilla (principalmente con cables dupont). </p>

<p align="justify">Las razones de su éxito global son ya conocidas por todos, su bajo coste, la facilidad y accesibilidad para aprender a usar la herramienta y el sencillo desarrollo de su software que además permite crear proyectos que se pueden comercializar. A diferencia de un ordenador o incluso un teléfono móvil, la interacción con Arduino permite muchas más posibilidades, ya que su entorno de desarrollo, los interfaces de comunicación, interactúan con las alteraciones en el medio físico (temperatura, luz, etc) y las convierten en señales eléctricas que la máquina entiende.Por eso resulta sumanente útil e interesante conocer el entorno de Arduino y saber trabajar en él. </p>

<p align="justify">Al terminar esta experiencia de laboratorio, se pudo apreciar que Arduino es una plataforma de código abierto que permite el poder simplificar el proceso de trabajar con micro controladores, es una herramienta para la toma de los equipos que pueden detectar y controlar más del mundo físico como sensores, luces, motores. La configuración e instalación son pasos muy fáciles para poder desarrollar sobre el Arduino. La programación es similar a los lenguajes de alto nivel conocidos en la actualidad, por lo que el aprendizaje de la sintaxis no es compleja. </p>

<p align="justify">Si bien se lograron todos los objetivos propuestos al desarrollar esta experiencia, ésta no estuvo exenta de dificultades, no permitiendo desarrollar todas las actividades propuestas inicialmente, sobre todo debido a los problemas técnicos presentes en el laboratorio por la mala señal de wifi que hizo imposible conectarse a internet durante el desarrollo de la actividad y por problemas en nuestros computadores personales que en muchas ocasiones no reconocían la placa Arduino haciendo imposible trabajar con ella. Probablemente estos problemas sean producto de la falta de los Drivers necesarios para que los computadores lo reconozcan, acrecentado por la falta de internet que hizo imposible revisar si efectivamente era esa la causa o descargar nuevamente el programa. </p>