# Sistema IoT de Alerta Temprana de Deslizamientos en Taludes (Challenge #1)

## Resumen

En este documento se presenta el diseño e implementación de un prototipo funcional de sistema Internet de las Cosas (IoT) para la detección temprana de inestabilidad en taludes y generación de alertas *in situ* de deslizamientos de tierra. El sistema propuesto mide en tiempo real cuatro variables críticas: inclinación del talud, intensidad de lluvia, vibración sísmica local y humedad del suelo, combinando al menos tres de estas señales (lógica de fusión) para determinar condiciones de riesgo.

El prototipo se basa en un microcontrolador de bajo costo (ESP32) conectado a sensores ambientales y geotécnicos, junto con alarmas físicas locales (sirena y luz) para notificación inmediata a las autoridades y comunidades cercanas sin necesidad de comunicaciones externas. Se describen las etapas de diseño (identificación de requerimientos, selección de componentes, arquitectura hardware/software), la implementación del sistema y los resultados experimentales de las pruebas de validación. Finalmente, se discuten los desafíos encontrados, recomendaciones de mejora futura y se listan las referencias consultadas bajo normas IEEE.

---

## 1. Introducción: Contexto, Motivación y Justificación

En mayo de 2025, lluvias torrenciales causaron múltiples deslizamientos de tierra en la región Sabana Centro (Cundinamarca, Colombia), afectando gravemente municipios como Tabio y Cajicá. Estos eventos ocasionaron el cierre de vías (sector La Alquería) y daños a decenas de viviendas, dejando más de 2.200 familias damnificadas y activando alertas rojas en 19 municipios. Informes periodísticos reportaron decenas de familias afectadas y declaratorias de calamidad pública en la zona. La tragedia evidenció que la detección temprana de deslizamientos es fundamental para minimizar daños y proteger vidas humanas, especialmente en comunidades asentadas cerca de laderas inestables.

La inestabilidad de taludes suele gestarse por la combinación de factores como precipitaciones intensas y prolongadas, saturación hídrica del suelo, vibraciones sísmicas (naturales o antropogénicas) y cambios en la inclinación o deformación del terreno. El monitoreo de taludes consiste en vigilar continuamente estas zonas inclinadas para identificar movimientos sutiles que puedan preceder un colapso. Según Sisgeo [4], este monitoreo involucra medir diferentes variables físicas (desplazamientos, presión de agua, precipitaciones, vibraciones, temperatura, etc.) con el fin de detectar señales tempranas de inestabilidad e implementar sistemas de alerta temprana. En términos simples, un talud es una superficie de terreno inclinada respecto a la horizontal (natural o artificial) que puede ser temporal o permanente. Cuando un talud pierde su estabilidad, puede desencadenar un deslizamiento de tierra con consecuencias catastróficas.

La situación descrita exige innovación técnica para la prevención y gestión de riesgos. Los sistemas de alerta temprana (SAT) de deslizamientos pueden mitigar significativamente los daños al advertir con antelación a las comunidades y autoridades. En particular, las tecnologías IoT ofrecen la capacidad de recopilar datos ambientales en tiempo real desde sitios remotos y generar alertas eficaces. Diversos autores han aplicado IoT en sistemas de alerta de deslizamientos, desarrollando arquitecturas basadas en redes de sensores inalámbricos y múltiples niveles (dispositivos, red y nube). Por ejemplo, Córdova et al. (2024) implementaron una red mallada de sensores (pluviómetros, acelerómetros, humedad) con microcontroladores ESP32 y comunicación ZigBee para monitorizar taludes en Tacna (Perú). En su solución, los datos de campo se transmitían a un nodo central y a la nube, activando de forma remota una alarma sonora cuando las condiciones excedían umbrales de riesgo. Esto demuestra el potencial del IoT para sistemas de alerta temprana distribuidos, aunque en entornos rurales la conectividad a Internet puede ser limitada.

**Motivación:** Inspirados por estos avances, el presente trabajo busca desarrollar un prototipo académico de SAT para deslizamientos enfocado en la realidad local de Sabana Centro-Cundinamarca. Se pretende ofrecer una solución técnica, de bajo costo y autónoma que pueda desplegarse en zonas propensas a deslizamientos, donde frecuentemente no hay cobertura de red celular ni tiempo para comunicaciones externas durante una emergencia. La justificación del proyecto radica en proporcionar una herramienta temprana de detección que integre múltiples indicadores (lluvia, suelo, vibración) para reducir falsas alarmas y emitir alertas inmediatas *in situ* (ej. sirenas comunitarias), permitiendo a las autoridades y habitantes evacuar o tomar medidas preventivas con antelación. Este enfoque sin dependencia de infraestructura de comunicaciones responde a las restricciones planteadas (alerta local eficaz sin uso de redes) y prioriza la robustez y rapidez de la notificación.

**Estructura del documento:** En la siguiente sección se presenta la Solución Propuesta, describiendo los requerimientos y restricciones de diseño identificados, así como la arquitectura del sistema IoT planteado, incluyendo sus componentes de hardware y software, criterios de diseño, esquemas y lógica de funcionamiento. Posteriormente, en Configuración Experimental, Resultados y Análisis, se detalla el procedimiento de pruebas realizado sobre el prototipo, los resultados obtenidos al simular condiciones de deslizamiento y una autoevaluación crítica del desempeño del sistema frente a los requisitos. Finalmente, se exponen las Conclusiones, los retos encontrados durante el desarrollo, propuestas de trabajo futuro para mejorar o ampliar la solución, y se listan las Referencias bibliográficas utilizadas.

---

## 2. Solución Propuesta

### 2.1. Requerimientos y Restricciones de Diseño

A partir del enunciado del reto, se definieron los siguientes **requerimientos funcionales** para el sistema IoT de monitoreo de taludes:

1.  **Medición en tiempo real** de al menos cuatro variables ambientales y del terreno asociadas a deslizamientos: (1) Inclinación del talud, (2) Intensidad y duración de la lluvia, (3) Vibración sísmica local y (4) Humedad del suelo. Estas mediciones deben ser continuas y fiables, cubriendo tanto condiciones meteorológicas (lluvia) como geotécnicas (movimientos y saturación del suelo).
2.  **Fusión de señales independientes:** El sistema debe combinar al menos tres de las cuatro variables anteriores mediante una lógica de decisión (*sensor fusion*) para generar una alerta válida. Es decir, la alarma de deslizamiento no debe dispararse por una sola medición anómala, sino por la concurrencia de múltiples indicadores de inestabilidad, reduciendo así falsas alarmas.
3.  **Alerta temprana “in situ”:** En caso de detección de condiciones de riesgo, el sistema debe emitir una alarma local inmediata. Esta notificación *in situ* incluye una alarma física audible (p. ej. sirena o buzzer de alto volumen) y señalización visual (p. ej. baliza luminosa o pantalla) para advertir a pobladores y autoridades locales cercanas. No se permite el uso de ninguna red de comunicaciones externa (no WiFi/celular, no Internet) para la alerta; por lo tanto, la solución debe ser autónoma y capaz de comunicar el peligro localmente sin depender de infraestructura de telecomunicaciones.
4.  **Plataforma embebida de bajo costo:** Se debe emplear un microcontrolador como unidad de control del sistema (por ejemplo, ESP32, Arduino o Intel Galileo), pero no un computador de propósito general como Raspberry Pi. Esto responde tanto a restricciones de costo/consumo como a la necesidad de funcionamiento continuo en campo. El microcontrolador recogerá datos de los sensores, ejecutará la lógica de fusión y activará las alarmas según corresponda.
5.  **Visualización de variables en tiempo real:** Además de la alarma, el sistema debe permitir visualizar localmente los valores de las variables monitoreadas en tiempo real. Esto implica integrar algún medio de visualización *offline*, como una pequeña pantalla LCD/OLED o indicadores LED, para que personal técnico o comunitario pueda consultar el estado del talud directamente en el dispositivo.

Adicionalmente, se identificaron **restricciones técnicas y de entorno** clave:

-   **Energía y autonomía:** El dispositivo puede ubicarse en zonas remotas sin acceso a la red eléctrica, por lo que debe contemplar alimentación por batería (preferiblemente recargable, con apoyo de panel solar) para operar de forma autónoma. Se seleccionaron baterías de ion-litio de 3.7 V con circuito de carga (TP4056) y elevador DC-DC a 5 V (MT3608) para alimentar sensores y actuadores, buscando varios días de autonomía. El consumo global del sistema debe ser optimizado (modo de baja potencia entre mediciones, etc.).
-   **Entorno físico:** El dispositivo estará expuesto a condiciones climáticas adversas (lluvia intensa, viento, posibles golpes por derrumbes). Por tanto, requiere protección mediante un encapsulado resistente al agua (grado IP66 o superior) y montaje seguro en el terreno (p. ej., anclado en la ladera). Los sensores de suelo deben ser resistentes a la corrosión y aptos para enterrarse o quedar expuestos al lodo.
-   **Escalabilidad:** Si bien el prototipo es de una sola unidad, se considera la posibilidad de desplegar múltiples nodos sensores en diferentes puntos del talud para cubrir un área mayor. La arquitectura debería ser escalable, permitiendo eventualmente incorporar más sensores o nodos y algún tipo de comunicación entre ellos (e.g. radio LoRa o malla ZigBee) en futuros desarrollos. En esta fase, no obstante, se cumple la restricción de no usar redes, limitándose a un nodo autónomo.
-   **Factores económicos:** Se privilegió el uso de componentes de bajo costo y ampliamente disponibles (sensores *off-the-shelf*, microcontroladores económicos) para facilitar la reproducibilidad del prototipo. El diseño minimiza la cantidad de componentes complejos (por ejemplo, evitando sensores geotécnicos profesionales muy costosos) e implementa alternativas caseras donde es viable (p. ej., pluviómetro impreso en 3D si fuese necesario). Un sistema IoT asequible permite implementaciones a mayor escala en comunidades rurales con presupuestos limitados.
-   **Seguridad y salud:** El funcionamiento del sistema no debe suponer riesgo para usuarios; la sirena debe ser lo suficientemente audible pero segura, la instalación eléctrica correctamente aislada para evitar cortos en terreno mojado, etc. Además, la alerta temprana contribuye directamente a la seguridad pública y bienestar al dar tiempo de evacuación.

En resumen, la solución debe ser técnicamente robusta, energéticamente autónoma, ambientalmente resistente, económicamente viable y cumplir el objetivo central: detectar condiciones precursoras de deslizamientos combinando varios parámetros, para lanzar una alerta local confiable y oportuna.

### 2.2. Arquitectura del Sistema IoT Propuesto

El sistema diseñado sigue una arquitectura típica de IoT mononodo, adaptada a las restricciones de no conectividad externa. En la Figura 1 se ilustra un diagrama de bloques general del prototipo (hardware y software), dividido en tres subsistemas principales:

#### **Subsistema de Percepción (Sensado):**
Conjunto de sensores encargados de medir las variables físicas clave en el talud. Incluye:

-   **Sensor de Inclinación/Vibración:** Basado en acelerómetro de 3 ejes. Se utiliza el módulo MPU-6050 (IMU de 6 grados de libertad) para capturar tanto la inclinación estática del terreno como vibraciones dinámicas. Este dispositivo integra un acelerómetro triaxial y giroscopio triaxial, permitiendo medir ángulos de inclinación respecto a la gravedad y detectar movimientos bruscos o temblores en el suelo. Es un sensor de bajo costo y baja deriva, usado exitosamente en sistemas de alerta temprana similares.
-   **Sensor de Lluvia (Pluviómetro):** Para cuantificar la intensidad de precipitación y su duración. Se optó por un pluviómetro digital de balancín (tipo *tipping bucket*) que acumula una pequeña lámina de lluvia por cada pulso (aprox. 0,2794 mm por *tip*). Cada basculamiento genera una señal que el microcontrolador cuenta en tiempo real, permitiendo calcular la tasa de lluvia (mm/h) y el volumen acumulado. Este tipo de sensor es preferido en monitoreo ambiental por su simplicidad y fiabilidad para medir lluvia intensa. Determinar la intensidad umbral es crítico, ya que los estudios indican que los deslizamientos por lluvia dependen tanto de la intensidad como de la duración de las precipitaciones. Por ello, el sistema registra el historial de lluvia para evaluar si se superan umbrales de lluvia crítica (por ejemplo, X mm en Y horas) según criterios como los de Segoni et al. (2018).
-   **Sensor de Humedad de Suelo:** Para medir el grado de saturación hídrica del terreno. Se emplea un sensor resistivo de humedad tipo FC-28 (común en aplicaciones IoT agrícolas) insertado en el suelo de la ladera. Este sensor entrega un valor analógico proporcional al contenido de agua en el suelo (corriente entre dos electrodos). Valores cercanos al máximo indican suelo prácticamente saturado, lo cual es un factor de riesgo importante ya que la pérdida de cohesión del suelo por saturación suele preceder a deslizamientos. Aunque sensores resistivos requieren mantenimiento (sus electrodos pueden corroerse), para el prototipo ofrecen una solución económica. Alternativamente, se podría utilizar un sensor capacitivo de humedad de suelo (sin electrodos expuestos) para mayor durabilidad.
-   **Sensor de Temperatura (Opcional):** Se integró un sensor de temperatura ambiental (p.ej. DHT22 que mide temperatura y humedad relativa) principalmente para registros complementarios y para asegurar que las condiciones de operación de los demás sensores están dentro de rangos normales. Sin embargo, esta variable no forma parte de la lógica principal de alerta, dado que la temperatura ambiente tiene impacto indirecto en la estabilidad (puede influir en evaporación de agua, etc., pero no es un desencadenante inmediato).

#### **Subsistema de Procesamiento (Unidad de Control):**
Compuesto por el microcontrolador embebido central que recibe las señales de los sensores, las procesa y toma decisiones. Se seleccionó la plataforma **ESP32** (SoC Xtensa dual-core a 240 MHz con conectividad Wi-Fi/Bluetooth integrada) montada en una placa de desarrollo NodeMCU-32S. Las razones de esta elección incluyen: su alto rendimiento de cómputo vs. Arduino clásicos (necesario para muestreo simultáneo de varios sensores y posible filtrado de ruido), bajo costo, amplia comunidad de soporte, y disponibilidad de interfaces ADC/I²C para los sensores mencionados. Además, en futuros desarrollos permitiría añadir comunicación inalámbrica (tiene Wi-Fi/BT) si se relaja la restricción de no usar redes. En modo actual, el ESP32 opera *stand-alone*. La unidad de control se encarga de:

-   **Adquisición de datos:** Lee periódicamente los valores de cada sensor. El MPU-6050 se comunica vía bus I²C entregando valores de aceleración en cada eje, el pluviómetro entrega pulsos digitales contables, el sensor de humedad entrega una señal analógica (leída por ADC del ESP32) y el DHT22 datos digitales de T/RH. Se define un intervalo de muestreo adecuado (p. ej. cada 1 s para vibración e inclinación, cada 1 min para lluvia acumulada, etc.) buscando detectar tanto cambios rápidos (vibraciones repentinas) como lentos (incremento progresivo de humedad).
-   **Filtrado y cálculo:** Aplica filtros básicos a las señales para evitar falsas lecturas (por ejemplo, un filtro paso bajo a la inclinación para obtener el ángulo medio eliminando vibración de alta frecuencia; un *debounce* al pluviómetro para evitar conteos erróneos por rebote). Calcula parámetros derivados: p.ej., convierte la aceleración del MPU en ángulo de inclinación del talud respecto a la vertical; calcula la tasa de lluvia en mm/h contabilizando *tips* del pluviómetro en una ventana de tiempo; estima porcentaje de saturación del suelo a partir del valor del sensor de humedad (calibración previa en suelo húmedo vs seco).
-   **Lógica de fusión y decisión de alerta:** Implementa la lógica de detección de deslizamiento combinando las señales. La estrategia definida es un algoritmo de reglas: se establecen umbrales para cada variable, basados en recomendaciones o datos empíricos (p. ej., inclinación > X grados, lluvia > Y mm/h en Z horas, vibración > aceleración umbral, humedad > W%). El sistema evalúa continuamente si al menos tres de cuatro condiciones exceden sus umbrales simultáneamente (o dentro de un breve intervalo de tiempo). Si ≥3 indicadores están en estado de alerta, se asume una alerta válida de deslizamiento y se activa la alarma general. Esta lógica N-de-M brinda robustez: por ejemplo, una lluvia intensa por sí sola no dispara la alarma a menos que vaya acompañada de suelo muy húmedo y algún movimiento detectado, etc. Adicionalmente, se implementó una histeresis o criterio temporal para evitar intermitencias: una vez activada la alarma, esta se mantiene hasta que las variables retornen a niveles seguros durante un período determinado y manualmente se reinicie el sistema de alerta.
    > **Nota:** Alternativamente, se exploró el uso de lógica difusa (*fuzzy logic*) para combinar las variables de forma más flexible. En investigaciones recientes, se han utilizado conjuntos difusos para evaluar en tiempo real la posibilidad de deslizamientos a partir de múltiples sensores, con salidas de riesgo continuo en vez de umbrales binarios. Aunque la implementación difusa puede mejorar la sensibilidad del sistema, para este prototipo se optó por lógica de reglas sencilla dado el alcance académico. La metodología difusa queda identificada como trabajo futuro para refinar la detección de riesgo.
-   **Control de actuadores de alerta:** Si la condición de alerta se cumple, el microcontrolador activa las alarmas físicas conectadas (salidas digitales). Se incluyen un buzzer/sirena de alta potencia y una baliza luminosa LED roja montados sobre el dispositivo. Estos actuadores se controlan vía transistores de potencia desde pines del ESP32, alimentados a 5–12 V según requerimiento. En estado de alarma, la sirena emite un sonido fuerte continuo y la luz destella, indicando a cualquiera en las cercanías que se ha detectado un posible deslizamiento. Este esquema es similar al utilizado en sistemas de alerta comunitarios existentes, donde ante riesgo elevado se encienden sirenas y señales visuales para facilitar evacuaciones. La notificación *in situ* es inmediata y no depende de comunicaciones; incluso si no hay personal presente en el sitio exacto del sensor, la sirena puede ser oída a distancia (se estima audible en un radio de cientos de metros dependiendo de la topografía).
-   **Interfaz de usuario local:** Para la visualización en tiempo real solicitada, se integró un pequeño display LCD de 2×16 caracteres (compatible con interfaz I²C) que muestra cíclicamente los valores actuales de cada variable (ángulo en grados, lluvia mm/h y mm acumulados, porcentaje humedad suelo, estado de vibración). En reposo (sin alerta) esta pantalla permite monitorear las condiciones del talud *in situ*. En caso de alerta, el display alterna un mensaje de “ALERTA DESLIZAMIENTO” con los valores que excedieron umbral, proporcionando información rápida del motivo de la alarma. Esta interfaz está pensada para que personal técnico o líderes comunitarios puedan revisar el estado si se acercan al dispositivo, sin necesidad de una aplicación externa. También se dispuso de un LED indicador de estado (verde = normal, rojo intermitente = alerta activa) como señal adicional simple.

#### **Subsistema de Actuación (Alerta y Comunicación):**
Incluye los actuadores de alarma ya descritos (sirena, luz) y opciones de comunicación. Si bien por requerimiento no se usa red de comunicaciones, el diseño deja abierta la posibilidad de, en escenarios futuros, transmitir las alertas de forma remota. Por ejemplo, el ESP32 podría conectarse a una red LoRa para enviar un mensaje a un puesto de control en el municipio, o usar mensajes SMS vía un módulo GSM. De hecho, existen prototipos que integran comunicación LoRa y aplicaciones móviles para redundar la alerta. En nuestro caso, la comunicación se limita a la interfaz local mencionada. Otra acción del subsistema de actuación es el registro de datos: el ESP32 guarda localmente (en memoria SD o flash) un log de las mediciones y eventos de alerta. Esto sirve para análisis posterior de eventos (p.ej. verificar cómo evolucionaron las variables antes de un deslizamiento real o falso positivo). Los datos también podrían descargarse manualmente conectando un laptop al dispositivo vía USB, ya que el microcontrolador soporta comunicación serial para depuración.

**Estándares y buenas prácticas:** El diseño siguió estándares de ingeniería y recomendaciones para IoT. Se implementó una arquitectura modular, separando en el código las funciones de lectura de sensores, cálculo de indicadores, evaluación de alerta y manejo de actuadores, favoreciendo la claridad y mantenimiento. Se usaron diagramas UML de casos de uso y de flujo para planificar la lógica de fusión y las transiciones de estados (Normal -> Alerta -> Post-alarma). El hardware se montó en un prototipo de tablero perforado con conexiones soldadas para mayor fiabilidad que cables sueltos. Se incluyó protección eléctrica básica (fusible rearmable, diodos *flyback* para la sirena) y un botón de reset/silencio de alarma para que las autoridades puedan apagar la sirena una vez atendida la emergencia (esto también reinicia el sistema de monitoreo). Cada componente fue validado individualmente antes de la integración.

En la Figura 2 se presenta el esquema de conexionado del hardware del prototipo (esquemático electrónico), donde se aprecian las conexiones del ESP32 con el módulo MPU-6050 vía I²C, el sensor de lluvia conectado a un pin de interrupción para conteo de pulsos, el sensor de humedad FC-28 conectado a entrada analógica con divisor de tensión (adecuado al nivel de 3.3 V del ESP32), la pantalla I²C, el buzzer controlado por un MOSFET y alimentado a 5 V, y el LED de alarma. Este esquemático sigue estándares de etiquetado IEEE para claridad.

*(Por motivos de formato, las Figuras 1 y 2 se describen conceptualmente; ver anexos del repositorio para los diagramas completos.)*

---

## 3. Desarrollo e Implementación del Prototipo

La implementación física inició montando los sensores en una plataforma de prueba. Se calibró el MPU-6050 para obtener un ángulo de referencia: primero se niveló el dispositivo en una superficie plana (0° respecto vertical) y luego se inclinó a posiciones conocidas (por ejemplo 10°, 20°) para ajustar el cálculo trigonométrico de inclinación. El sensor de humedad FC-28 se calibró empíricamente sumergiéndolo parcialmente en distintos suelos con humedad conocida: seco (0% saturación) y completamente empapado (~100% saturación) obteniendo las lecturas analógicas correspondientes, de manera que en operación se traduzcan a un porcentaje estimado. El pluviómetro de balancín se verificó vertiendo volúmenes de agua conocidos (por ejemplo 1 mm de lluvia sobre su área de captación) y confirmando el número de pulsos generados, afinando el factor de conversión a mm/pulso según el fabricante.

Se implementó el código fuente en C/C++ (Arduino framework para ESP32). El programa se estructuró en módulos: `SensorReader` (lectura y filtrado de sensores), `FusionLogic` (evaluación de umbrales y condiciones de alerta), `AlarmManager` (manejo de sirena/luces), y `DisplayManager`. Cada módulo fue documentado en el código y acompañado de diagramas de flujo (incluidos en anexos) para facilitar la comprensión del proceso. Por ejemplo, el diagrama de flujo principal muestra el ciclo continuo: Inicialización -> Lectura de sensores -> Actualización de indicadores -> Chequeo de reglas de alerta -> Activación/Desactivación de alarma -> Esperar siguiente ciclo, con rutas de manejo de errores (p.ej., si un sensor falla, se registra y el sistema sigue funcionando con los demás).

También se diseñó un protocolo de pruebas para validar que todas las partes vitales del ecosistema IoT funcionen correctamente de forma integrada: sensores respondiendo a estímulos, datos fusionándose y alarma sonando cuando corresponde. Este protocolo se describe en la siguiente sección.

---

## 4. Configuración Experimental, Resultados y Análisis

### 4.1. Configuración Experimental de Pruebas

Dado que recrear un deslizamiento real en el laboratorio es complejo, se preparó un entorno controlado para simular las condiciones extremas y probar la respuesta del sistema. La configuración experimental consistió en:

1.  **Simulación de Inclinación:** Montar el prototipo sobre un soporte inclinable para variar manualmente el ángulo del “talud”. Se utilizó una tabla articulada cuyo ángulo se puede ajustar con precisión (0–45°) representando diferentes pendientes de terreno.
2.  **Simulación de Vibraciones:** Se colocó un pequeño motor vibrador (tipo excéntrico) acoplado a la estructura cerca del sensor, que al activarse genera vibraciones de distintas intensidades. Alternativamente, se golpeó levemente la base o se dejó caer un peso pequeño para imitar el temblor de un movimiento de tierra.
3.  **Simulación de Humedad:** El sensor de humedad de suelo se clavó en una maceta con tierra. Se prepararon dos macetas: una con tierra seca y otra saturada de agua. Durante las pruebas, se trasladó el sensor de una a otra para simular un aumento repentino de humedad (por lluvias fuertes).
4.  **Simulación de Lluvia:** Sobre el pluviómetro se vertió agua desde una regadera para simular lluvia. Se controló la intensidad (goteo lento vs. chorro rápido) y la duración (segundos a minutos). Se midió en paralelo la cantidad vertida para comparar con la lectura del sistema en mm.
5.  **Evaluación de Alarmas:** La alarma sonora se probó inicialmente en laboratorio con protección auditiva, asegurando que el buzzer emite ~90 dB a 1 metro. La baliza LED se probó en condiciones nocturnas para verificar su visibilidad a distancia.
6.  **Registro de Datos:** El ESP32 se conectó vía puerto serial a un PC para imprimir en el monitor serial todos los eventos relevantes (valores medidos, detecciones de umbral superado, activación de alarma).

El protocolo de prueba incluyó escenarios de prueba diseñados para cubrir casos normales y casos de alerta:

-   **Escenario Normal:** Condiciones tranquilas – tabla nivelada (~0°), sin vibraciones, sensor de humedad en suelo seco, sin lluvia. Esperado: ninguna alarma, lecturas estables dentro de rangos seguros.
-   **Escenario Umbral Simple:** Probar cada variable aisladamente en nivel de alerta mientras las otras se mantienen normales, para confirmar que no se activa la alarma con menos de 3 señales peligrosas.
-   **Escenario Alerta Múltiple:** Simular un caso de deslizamiento inminente combinando factores. Por ejemplo: se inició lluvia intensa, se fue humedeciendo la tierra hasta saturación, luego se inclinó la tabla gradualmente unos 10° y finalmente se generó una vibración fuerte. Resultado esperado: el sistema debe activar la alarma en el momento en que la tercera variable entra en estado crítico.
-   **Escenario Post-Alerta:** Verificar que al cesar las condiciones de riesgo, el sistema pueda restablecerse.

### 4.2. Resultados Obtenidos y Análisis

Los resultados de las pruebas fueron satisfactorios en cuanto al cumplimiento de los requisitos mínimos:

-   **Escenario Normal:** El sistema permaneció estable sin falsas alarmas. El display mostraba valores nominales y la alarma permaneció apagada.
-   **Escenario Umbral Simple:** El sistema no activó la alarma con ningún sensor individual en estado crítico. Esto corrobora la eficacia de la lógica de fusión: previno alertas prematuras por una sola condición adversa.
-   **Escenario Alerta Múltiple:** El sistema logró detectar correctamente la situación de peligro combinado. La sirena alcanzó plena potencia en menos de 1 segundo y la luz comenzó a parpadear, verificándose una respuesta prácticamente en tiempo real.
-   **Post-Alerta:** Tras la desactivación manual de la alarma, el sistema continuó funcionando normalmente. Si las condiciones peligrosas persistían, el sistema volvía a entrar en alerta automáticamente.

**Autoevaluación del Protocolo de Pruebas:** Las pruebas realizadas cubrieron los casos más importantes y mostraron que el prototipo cumple con los requerimientos mínimos establecidos. No obstante, se identificaron algunas limitaciones y oportunidades de mejora:

-   La ausencia de pruebas en un entorno real deja espacio a incertidumbres.
-   El protocolo no incluyó variaciones lentas de inclinación (*creep*).
-   La histeresis de alarma fue ajustada manualmente. Una mejora sería que el sistema automáticamente baje la alarma cuando las condiciones mejoren.
-   Desde el punto de vista de consumo energético, las pruebas fueron de corta duración.
-   La calibración de umbrales fue basada en literatura y aproximaciones. En una aplicación real, estos umbrales deben refinarse con datos históricos locales.

En general, el prototipo se comportó de forma consistente con las expectativas en el entorno de prueba, demostrando la viabilidad de la propuesta de diseño.

---

## 5. Conclusiones, Retos y Trabajo Futuro

Se diseñó, implementó y validó un sistema IoT prototipo para alerta temprana de deslizamientos en taludes, cumpliendo con todos los requisitos planteados en el reto. El sistema es capaz de monitorear en tiempo real la inclinación de un talud, la intensidad de lluvia, la vibración del terreno y la humedad del suelo, combinando dichas mediciones mediante lógica de fusión para generar alarmas confiables solo cuando al menos tres factores indican peligro. La notificación *in situ* se realiza con éxito mediante sirena y luz estroboscópica, sin depender de comunicaciones externas.

Entre las contribuciones destacadas del proyecto están: (1) la integración de múltiples sensores de bajo costo, (2) la aplicación de conceptos IoT orientados a la gestión de riesgo natural, y (3) un diseño modular y escalable que sienta bases para desarrollos más avanzados.

**Retos y Trabajo Futuro:**

-   **Robustez en entornos reales:** Pruebas y ajustes en condiciones reales de campo.
-   **Mantenimiento y calibración periódica:** Considerar el uso de sensores industriales más robustos a futuro.
-   **Ampliación de cobertura y comunicación:** Implementar múltiples nodos IoT con comunicación LoRa/Wi-Fi para formar una red y enviar datos a una estación central.
-   **Algoritmos avanzados de detección:** Implementar lógica difusa o algoritmos de aprendizaje automático para una evaluación de riesgo más refinada.
-   **Comparación con estándares geotécnicos:** Integrar el enfoque IoT de superficie con sistemas profesionales de monitoreo profundo.
-   **Consideraciones sociales:** Coordinar con entes de gestión del riesgo locales para la adopción e integración del sistema en los planes de emergencia.

En conclusión, el proyecto logró desarrollar un prototipo técnicamente sólido. Como trabajo futuro inmediato se buscará implementar el prototipo en un talud real de la región Sabana Centro.

---

## Agradecimientos

Se agradece la guía del docente durante el desarrollo del reto y las discusiones técnicas con los compañeros de equipo, que fortalecieron distintas áreas del proyecto.

---

[1] E. Mayorga Rincón, “Lluvias en Cundinamarca provocan graves deslizamientos en vía Tabio-Cajicá: estas son imágenes de la emergencia,” *El Tiempo*, 20 mayo 2025. [Online]. Disponible en: [https://www.eltiempo.com/bogota/lluvias-en-cundinamarca-provocan-graves-deslizamientos-en-via-tabio-cajica-imagenes-de-la-retratan-la-emergencia-3455430](https://www.eltiempo.com/bogota/lluvias-en-cundinamarca-provocan-graves-deslizamientos-en-via-tabio-cajica-imagenes-de-la-retratan-la-emergencia-3455430). [Accedido: 04-agosto-2025].  

[2] Redacción Bogotá, “Más de 50 familias afectadas por deslizamientos y lluvias torrenciales en Cajicá,” *El Espectador*, 20 mayo 2025. [Online]. Disponible en: [https://www.elespectador.com/bogota/mas-de-50-familias-afectadas-por-deslizamientos-y-lluvias-torrenciales-en-cajica/](https://www.elespectador.com/bogota/mas-de-50-familias-afectadas-por-deslizamientos-y-lluvias-torrenciales-en-cajica/). [Accedido: 04-agosto-2025].  

[3] Gobernación de Cundinamarca, “Cundinamarca declara calamidad pública por intensas lluvias,” *Gobernación de Cundinamarca – Noticias*, 13 mayo 2025. [Online]. Disponible en: [https://www.cundinamarca.gov.co/noticias/cundinamarca-declara-calamidad-publica-por-intensas-lluvias](https://www.cundinamarca.gov.co/noticias/cundinamarca-declara-calamidad-publica-por-intensas-lluvias). [Accedido: 04-agosto-2025].  

[4] Sisgeo SRL, “Deslizamientos y riesgos naturales,” *Sisgeo* (Sitio web corporativo), s.f. [Online]. Disponible en: [https://sisgeo.com/es/aplicaciones/deslizamientos-y-riesgos-naturales/](https://sisgeo.com/es/aplicaciones/deslizamientos-y-riesgos-naturales/). [Accedido: 04-agosto-2025].  

[5] Vestaliablog, “¿Qué es un talud y para qué sirve?,” *Vestalia*, 22 agosto 2022. [Online]. Disponible en: [https://vestalia.es/actualidad/que-es-un-talud-y-para-que-sirve/](https://vestalia.es/actualidad/que-es-un-talud-y-para-que-sirve/). [Accedido: 04-agosto-2025].  

[6] T. L. Córdova Miranda, H. J. Rivera Herrera, J. B. Mamani Coaquira, W. E. Salgado Villanueva, y M. A. Maquera Aguilar, “Sistema de alerta temprana de deslizamiento de tierra por lluvias basado en red inalámbrica de sensores en la ciudad de Tacna,” *INGENIERÍA INVESTIGA*, vol. 5, abr. 2024, pp. 1–16.  

[7] N. Thomas, A. Krishnan C., S. R., y A. A. Giji, “Real-Time IoT-Based Landslide Detection and Early Warning System Using Fuzzy Logic and LoRa Communication,” *Recent Trends in Cloud Computing and Web Engineering*, vol. 7, no. 3, pp. 9–17, 2025.  

[8] W. M. Hakim, A. F. Ramli, H. Basarudin, M. A. Abu, and I. Ahmad, “WSN and IoT based landslide monitoring system,” *Test Engineering and Management*, vol. 83, pp. 10926–10932, 2020.  

[9] T. Córdova et al., “Monitoreo y alerta temprana para deslizamientos mediante sensores,” *Rev. Ingeniería Investiga*, vol. 5, 2023, (suplemento datos, pág. 7–9).  

[10] Tecnopenta SRL, “Inclinómetros para monitoreo de deslizamientos,” *Tecnopenta Noticias*, 04 agosto 2025. [Online]. Disponible en: [https://www.tecnopenta.com/es/noticias/inclinometros-para-monitoreo-de-deslizamientos](https://www.tecnopenta.com/es/noticias/inclinometros-para-monitoreo-de-deslizamientos). [Accedido: 21-agosto-2025].  

