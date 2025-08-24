# Sistema IoT de Alerta Temprana de Deslizamientos (Challenge #1)

## Resumen

En este documento se presenta el diseño e implementación de un prototipo funcional de un sistema de Internet de las Cosas (IoT) para la detección temprana de inestabilidad en taludes y la generación de alertas in situ frente a deslizamientos de tierra. El sistema propuesto mide en tiempo real tres variables críticas asociadas al riesgo de deslizamiento: inclinación y vibración del terreno (sensor giroscopio/acelerómetro MPU6050), intensidad de lluvia (sensor MH-RD) y humedad del suelo (sensor resistivo HW080). Mediante una lógica de fusión, el sistema combina estas señales para reducir falsas alarmas y determinar condiciones de riesgo de manera confiable.

El prototipo utiliza un microcontrolador ESP32 como unidad de procesamiento, encargado de la adquisición de datos, la evaluación de umbrales y la activación de los actuadores de alerta. La notificación temprana se realiza localmente mediante un buzzer acústico y un LED indicador, garantizando una respuesta inmediata sin necesidad de redes de comunicación externas.

El documento describe las etapas de diseño (identificación de requerimientos, selección de sensores y actuadores, arquitectura hardware/software), la implementación del sistema y los resultados experimentales obtenidos en pruebas de validación. Finalmente, se discuten los principales desafíos encontrados, posibles mejoras futuras y se listan las referencias consultadas en formato IEEE.

---

## 1. Introducción: Contexto, Motivación y Justificación

En mayo de 2025, lluvias torrenciales provocaron múltiples deslizamientos de tierra en la región de Sabana Centro (Cundinamarca, Colombia), con especial afectación en los municipios de Tabio y Cajicá. Estos eventos ocasionaron el cierre de vías —como el sector de La Alquería—, daños en decenas de viviendas y más de 2.200 familias damnificadas, lo que llevó a declarar la calamidad pública en 19 municipios ￼. Esta situación evidenció la necesidad urgente de contar con sistemas de alerta temprana (SAT) que permitan detectar condiciones de inestabilidad antes del colapso y, de este modo, proteger la vida humana y reducir pérdidas materiales en comunidades asentadas en zonas de riesgo.

La inestabilidad de taludes se origina comúnmente por la interacción de factores como precipitaciones intensas y prolongadas, saturación hídrica del suelo, vibraciones sísmicas de origen natural o antropogénico, y variaciones en la inclinación del terreno. El monitoreo continuo de estas variables es esencial para identificar señales tempranas de deslizamiento. Tal como señala Sisgeo [4], este proceso implica medir parámetros como desplazamientos, presión de agua, lluvia, vibraciones y temperatura, con el fin de implementar medidas preventivas a tiempo. Un talud, definido como una superficie inclinada respecto a la horizontal, puede ser natural o artificial y, al perder estabilidad, desencadenar un deslizamiento con consecuencias potencialmente catastróficas.

En este contexto, la aplicación de tecnologías de Internet de las Cosas (IoT) representa una alternativa innovadora para el monitoreo ambiental en tiempo real. Diversos autores han implementado prototipos basados en microcontroladores y sensores que recopilan variables críticas y generan alertas inmediatas. Por ejemplo, Córdova et al. (2024) desarrollaron una red de sensores con ESP32, pluviómetros, acelerómetros y módulos ZigBee para detectar condiciones de riesgo en Tacna (Perú), transmitiendo datos a un nodo central y activando alarmas sonoras remotas cuando los valores superaban umbrales críticos. Estos estudios demuestran el potencial del IoT en sistemas distribuidos de alerta temprana, aunque también revelan limitaciones en zonas rurales debido a la escasa conectividad a Internet.

**Motivación y justificación**: Inspirados por estos avances, el presente trabajo propone el desarrollo de un prototipo académico de SAT para deslizamientos, adaptado a las necesidades de la región de Sabana Centro. La solución se centra en el uso de sensores de bajo costo y fácil disponibilidad: un sensor de lluvia (MH-RD), un giroscopio/acelerómetro MPU6050 para inclinación y vibración, y un sensor resistivo HW-080 para humedad de suelo, todos gestionados por un microcontrolador ESP32. La detección de condiciones críticas activa un buzzer acústico y un LED de alerta, notificando localmente a la comunidad sin depender de infraestructura de comunicaciones externas. Este enfoque cumple con las restricciones del reto —autonomía, bajo costo y notificación in situ—, buscando reducir falsas alarmas mediante la lógica de fusión de señales y garantizar una respuesta rápida y confiable ante emergencias.

**Estructura del documento**: La siguiente sección presenta la Solución Propuesta, detallando requerimientos y restricciones de diseño, así como la arquitectura hardware y software implementada. Posteriormente, se describen la Configuración Experimental, los Resultados y el Análisis, incluyendo la autoevaluación del protocolo de pruebas. Finalmente, se exponen las Conclusiones, retos, propuestas de trabajo futuro y las referencias bibliográficas utilizadas.

---

## **2. Solución Propuesta**

### **2.1. Requerimientos y Restricciones de Diseño**

A partir del enunciado del reto , se definieron los siguientes **requerimientos funcionales** para el sistema IoT de monitoreo de taludes:

1.  **Medición en tiempo real** de al menos tres variables ambientales y del terreno: (1) vibración/inclinación del terreno, (2) intensidad y duración de la lluvia y (3) humedad del suelo. Estas mediciones deben ser continuas y fiables, cubriendo tanto condiciones meteorológicas como geotécnicas.

2.  **Fusión de señales independientes:** La lógica de decisión no se basa en un único sensor, sino en la combinación ponderada de las tres señales. Se busca reducir falsas alarmas y establecer niveles de alerta diferenciados (normal, preventivo y crítico).

3.  **Alerta temprana in situ:** En caso de superar condiciones críticas, el sistema debe emitir una alarma local inmediata. Esta notificación se realiza mediante un buzzer de alta intensidad y un LED rojo intermitente, de modo que la comunidad pueda reaccionar sin necesidad de red de comunicaciones externas.

4.  **Plataforma embebida de bajo costo:** El sistema utiliza un microcontrolador ESP32 como unidad de control. Se descarta explícitamente el uso de computadores de propósito general como Raspberry Pi, cumpliendo con la restricción de bajo consumo y costo. El módulo ESP32, aunque posee conectividad WiFi/Bluetooth, permanece deshabilitado para ajustarse a la restricción de "no uso de redes externas".

5.  **Visualización de variables en tiempo real:** Además de las alarmas, el sistema cuenta con una pantalla LCD/OLED conectada vía I²C, que muestra continuamente los valores de humedad, lluvia e inclinación/vibración, ofreciendo transparencia en la supervisión local.

Adicionalmente, se identificaron **restricciones técnicas y de entorno** clave:

-   **Energía y autonomía:** El prototipo actual funciona conectado por USB a una fuente de laboratorio, pero se plantea a futuro el uso de baterías recargables con cargador TP4056 y elevador DC-DC MT3608, para operación autónoma en campo.

-   **Entorno físico:** Los sensores estarán expuestos a condiciones adversas (lluvia, lodo, golpes por deslizamiento). Se considera el montaje del sensor de lluvia (MH-RD) en la parte superior de la maqueta, el sensor de humedad HW-080 enterrado en la tierra, y el MPU6050 en la parte alta de la pendiente para detectar vibraciones y movimientos.

-   **Escalabilidad:** Aunque el prototipo es mononodo, la arquitectura podría escalar a múltiples nodos en un talud real, integrando tecnologías LoRa o ZigBee para comunicación distribuida en futuras versiones (actualmente deshabilitadas por restricción).

-   **Factores económicos:** Se eligieron componentes de bajo costo ampliamente disponibles:

    -   Sensor de lluvia MH-RD: ~3 USD

    -   Sensor de humedad HW-080: ~2 USD

    -   Giroscopio/acelerómetro MPU6050: ~5 USD

    -   ESP32 (devkit): ~7 USD

    -   Buzzer + LED + pantalla LCD: ~6 USD

        En total, el costo estimado del prototipo no supera los **23 USD (~90.000 COP)**, lo que lo hace económicamente viable para implementaciones en comunidades rurales.

-   **Seguridad y salud:** El buzzer se calibró para emitir un sonido perceptible pero seguro para la audición. La instalación eléctrica se aisló adecuadamente, evitando riesgos en ambientes húmedos. El diseño cumple con el objetivo de ser seguro para usuarios y operadores.

En síntesis, el sistema cumple con las restricciones planteadas: bajo costo, robustez técnica, autonomía potencial y alerta inmediata *in situ*. La lógica de fusión asegura confiabilidad al evitar falsas alarmas y priorizar alertas oportunas.

* * * * *

### **2.2. Arquitectura del Sistema IoT Propuesto**

El sistema sigue una arquitectura IoT de nodo único, con tres subsistemas principales: **percepción, procesamiento y actuación**.

#### **Subsistema de Percepción (Sensado):**

-   **Sensor de lluvia MH-RD:** Detecta presencia de agua en superficie. Genera una señal digital baja cuando hay lluvia confirmada.

-   **Sensor de humedad HW-080:** Mide la saturación hídrica del suelo a partir de la conductividad eléctrica. Se calibró con un rango de referencia (humMin = 3000 aire seco; humMax = 1200 tierra mojada), normalizando valores para definir niveles bajo, medio y alto.

-   **Sensor de vibración/inclinación MPU6050:** IMU de 6 ejes (acelerómetro + giroscopio). Detecta cambios de inclinación de la pendiente y vibraciones en el terreno. Se establecieron umbrales basados en RMS y picos de aceleración.

#### **Subsistema de Procesamiento (Unidad de Control):**

-   Plataforma **ESP32** programada en C/C++ (Arduino Framework).

-   **Adquisición de datos:** Lecturas periódicas cada 1 s (vibración/inclinación y lluvia) y 1 min (humedad).

-   **Lógica de fusión y umbrales:**

    -   Humedad: alta ≥0.8, media ≥0.6, baja <0.6.

    -   Lluvia: incipiente (Sr = 0.2), confirmada (Sr = 0.5).

    -   Vibración: fuerte (Sv = 1.0) si pico >0.20 g o RMS > rmsBase+6σ; moderada (Sv = 0.6) si RMS ≥ rmsBase+3σ.

    -   Fórmula de combinación:

        Score = 0.45 \cdot Sv + 0.35 \cdot Sh + 0.20 \cdot Sr

    -   Niveles de alerta: normal (Score < 0.4), preventivo (Score ≥ 0.4), crítico (Score ≥ 0.7 o vibración fuerte + humedad media/alta).

-   **Interfaz local:** Una pantalla LCD/OLED muestra en tiempo real los valores de humedad, lluvia y vibración, junto con el estado del sistema (Normal/Alerta).

#### **Subsistema de Actuación (Alerta y Comunicación):**

-   **Buzzer acústico** y **LED rojo intermitente** activados en nivel de alerta preventivo o crítico.

-   **Registro local:** El ESP32 permite visualizar en el monitor serial la evolución de variables y alarmas, facilitando análisis de pruebas.

-   **Conectividad futura:** Aunque el ESP32 incluye WiFi/BT, estas funciones se encuentran deshabilitadas para cumplir el requisito de no usar redes externas .


---

## 3. Desarrollo e Implementación del Prototipo

La implementación del prototipo se llevó a cabo sobre una maqueta física construida en una caja plástica tipo RIMAX, con dimensiones aproximadas de 50 cm de largo por 30 cm de ancho, simulando una pendiente de tierra. En esta superficie se dispusieron los sensores de acuerdo con su función:

-   El **sensor de lluvia MH-RD** se ubicó en la parte superior de la pendiente con la placa sensora expuesta y el módulo comparador protegido, de manera que pudiera detectar agua de forma directa.

-   El **sensor de humedad HW-080** se enterró a pocos centímetros en la tierra de la maqueta, simulando la saturación hídrica del suelo en caso de lluvia intensa.

-   El **sensor inercial MPU6050** se colocó en la parte alta de la pendiente, sin anclaje rígido, de forma que pudiera desplazarse en caso de que la tierra se deslizara, generando lecturas anómalas de inclinación y vibración.

El cableado entre sensores y ESP32 se realizó mediante jumpers para mantener la protoboard separada físicamente de la maqueta, reduciendo el riesgo de cortocircuitos por humedad. El sistema fue alimentado exclusivamente mediante conexión USB a un PC (5 V, corriente estimada ~300 mA), sin incluir aún una etapa de batería autónoma.

### **3.1. Calibración de sensores**

La calibración de cada sensor se llevó a cabo de manera empírica, ajustando valores de referencia para la lógica de fusión:

-   **Humedad HW-080:** Se estableció un rango de operación aproximado, con valores humMin = 3000 en aire seco y humMax = 1200 en suelo mojado, definidos a partir de pruebas sobre la tierra de la maqueta. Estos valores se normalizaron a un índice de saturación Sh, clasificando humedad baja (<0.6), media (≥0.6) y alta (≥0.8).

-   **Lluvia MH-RD:** Se utilizó tanto la salida digital como la analógica. En modo digital, se configuró RAIN_ACTIVE_LOW = 1 y un retardo de confirmación RAIN_CONFIRM_MS = 1000 ms para evitar falsos positivos por gotas aisladas. En modo analógico, se interpretaron variaciones de voltaje como indicios de intensidad de lluvia.

-   **Vibración/Inclinación MPU6050:** Se definieron umbrales en base a la literatura de monitoreo de deslizamientos【4】【6】. Los parámetros fueron rmsBase = 0.02 g, rmsSigma = 0.01 g y THR_V_PEAK = 0.20 g. Se consideró vibración fuerte cuando el pico superaba 0.20 g o el RMS excedía rmsBase + 6-σ, vibración moderada cuando el RMS ≥ rmsBase + 3-σ, y baja en los demás casos. No se aplicó filtrado digital adicional, lo que deja espacio a mejoras futuras.

### **3.2. Frecuencias de muestreo y ventanas**

El sistema adquirió datos con las siguientes frecuencias:

-   **IMU y lluvia:** cada 1 segundo.

-   **Humedad:** cada 1 minuto.

-   **Cálculo de RMS (IMU):** ventanas de 1--2 s, lo que permitió detectar tanto vibraciones súbitas como movimientos progresivos.

### **3.3. Software y lógica de fusión**

El firmware se desarrolló en C/C++ bajo el framework Arduino para ESP32. La arquitectura del código se organizó en responsabilidades lógicas:

-   SensorReader → lectura y normalización de señales.

-   FusionLogic → cálculo de Score y niveles de alerta.

-   AlarmManager → activación de buzzer y LED.

-   DisplayManager → actualización de la pantalla LCD con valores en tiempo real.

El ciclo principal del programa siguió la secuencia: **Inicialización → Lectura de sensores → Normalización → Cálculo de Score → Evaluación de umbrales → Activación/desactivación de alarma → Espera al siguiente ciclo**.

Los niveles de alerta se calcularon con la ecuación:

Score = 0.45 \cdot Sv + 0.35 \cdot Sh + 0.20 \cdot Sr

donde Sv corresponde al índice de vibración, Sh al índice de humedad y Sr al índice de lluvia. Los estados se definieron como:

-   **Normal:** Score < 0.4.

-   **Preventivo (amarillo):** Score ≥ 0.4.

-   **Crítico (rojo):** Score ≥ 0.7 o combinación de vibración fuerte + humedad media/alta.

El ESP32 muestra los valores en pantalla LCD 16×2 (dirección I²C 0x27) y simultáneamente en el monitor serial para depuración. Ejemplo de salida en consola:

```
[HUM] adc=4095  H=0.0%

[RAIN] raw=0 conf=0  [H] 0%  [VIB] RMS=0.145g Peak=1.23g  [Score]=0.45  [Nivel]=1

[HUM] adc=4095  H=0.0%

[RAIN] raw=0 conf=0  [H] 0%  [VIB] RMS=0.013g Peak=0.04g  [Score]=0.00  [Nivel]=0

[HUM] adc=4095  H=0.0%

[RAIN] raw=0 conf=0  [H] 0%  [VIB] RMS=0.013g Peak=0.02g  [Score]=0.00  [Nivel]=0

[HUM] adc=4095  H=0.0%

[RAIN] raw=0 conf=0  [H] 0%  [VIB] RMS=0.013g Peak=0.02g  [Score]=0.00  [Nivel]=0

[HUM] adc=4095  H=0.0%

[RAIN] raw=0 conf=0  [H] 0%  [VIB] RMS=0.013g Peak=0.02g  [Score]=0.00  [Nivel]=0

[HUM] adc=4095  H=0.0%

[RAIN] raw=0 conf=0  [H] 0%  [VIB] RMS=0.014g Peak=0.04g  [Score]=0.00  [Nivel]=0

[HUM] adc=4095  H=0.0%

```

El sistema activa buzzer y LED en los niveles preventivo y crítico. No se definieron patrones diferenciados, de modo que la alarma sonora y luminosa se mantienen constantes durante la condición de alerta.

### **3.4. Restricciones y limitaciones en software**

En cumplimiento del enunciado del reto , la conectividad inalámbrica se encuentra explícitamente deshabilitada en el código (WiFi.mode(WIFI_OFF); btStop();). No se implementaron rutinas de tolerancia a fallos para pérdida de comunicación con la IMU o fallos de inicialización, lo que representa un área de mejora futura.

### **3.5. Repositorio y anexos**

El código fuente del prototipo se encuentra disponible en el repositorio público de GitHub:

<https://github.com/santiagoguti17/Challenge1-Equipo3.git>

En los anexos se incluirán fotografías del montaje físico, donde se evidencia la disposición de sensores en la maqueta y el conexionado a la protoboard.



---

## 4. Configuración Experimental, Resultados y Análisis

### **4.1. Configuración Experimental de Pruebas**

La validación del prototipo se llevó a cabo en condiciones de laboratorio, empleando una maqueta de tierra contenida en una caja plástica tipo RIMAX. Dado que recrear un deslizamiento real en campo era inviable, se optó por simular las condiciones críticas de forma controlada:

1.  **Simulación de inclinación y vibración:** La maqueta con tierra se inclinó y se agitó manualmente, de modo que el sensor MPU6050 quedara expuesto a movimientos bruscos y pudiera registrar cambios en aceleración e inclinación, simulando el inicio de un deslizamiento.

2.  **Simulación de lluvia:** Se utilizó una botella plástica con pequeños orificios en su base, permitiendo verter agua de manera controlada sobre el sensor MH-RD. Esta configuración generó un flujo que imitaba diferentes intensidades de lluvia (desde goteo constante hasta chorro más fuerte).

3.  **Simulación de humedad del suelo:** El sensor HW-080 se mantuvo enterrado en la tierra de la maqueta. La simulación de suelo seco consistió en mantener la tierra sin riego previo, y la condición de saturación se logró al humedecer completamente el recipiente, sin necesidad de trasladar el sensor a otra muestra.

4.  **Evaluación de alarmas:** El buzzer y el LED se verificaron en los distintos escenarios. Aunque no se realizó una medición instrumental de nivel sonoro ni tiempo de respuesta, se constató subjetivamente que la activación era inmediata (<1 s desde el cambio de condiciones).

5.  **Registro de datos:** El ESP32 envió al monitor serial los valores procesados de humedad, lluvia e inclinación, junto con el estado de alerta calculado. Esto permitió verificar que la lógica de fusión funcionaba según los umbrales programados.

El protocolo de pruebas se diseñó para cubrir distintos escenarios:

-   **Escenario Normal:** tierra seca, sin lluvia y maqueta estable. Se esperaba estado "Normal" sin activación de alarmas.

-   **Escenario Umbral Simple:** activar una sola variable (ej. lluvia sin vibración ni humedad, o vibración aislada). Se esperaba que el sistema mantuviera estado "Normal" o "Preventivo" sin entrar en alarma crítica.

-   **Escenario Alerta Múltiple:** simular lluvia fuerte con la botella, humedecer la tierra y agitar la maqueta para inducir vibraciones. Se esperaba que, al combinarse las tres señales críticas, el sistema entrara en nivel "Crítico" y activara las alarmas.

-   **Escenario Post-Alerta:** dejar de aplicar estímulos, observar el retorno del sistema a condiciones normales y verificar que las alarmas se apagaran al desaparecer los factores de riesgo.

### **4.2. Resultados Obtenidos y Análisis**

Los resultados cualitativos confirmaron que el prototipo cumple con los requisitos definidos en el enunciado :

-   **Escenario Normal:** El sistema permaneció estable, mostrando valores nominales en la pantalla LCD y sin activar buzzer ni LED, lo que evidenció ausencia de falsas alarmas.

-   **Escenario Umbral Simple:** Ante lluvia aislada, humedad elevada o vibración puntual, el sistema no activó la alarma crítica, validando la lógica de fusión que evita disparos por una sola variable. En algunos casos, se observó la notificación temprana en el LCD (nivel preventivo).

-   **Escenario Alerta Múltiple:** Cuando coincidieron lluvia intensa, humedad alta y vibración, el prototipo pasó a estado crítico y activó buzzer y LED de forma inmediata, confirmando la efectividad del algoritmo de Score implementado.

-   **Escenario Post-Alerta:** Al cesar las condiciones adversas, el sistema retornó a estado normal sin presentar bloqueos, manteniendo la operatividad para nuevas pruebas.

**Autoevaluación del protocolo de pruebas:**

-   Las pruebas se realizaron únicamente en laboratorio sobre maqueta, lo que limita la validez de los resultados frente a un escenario real en campo.

-   La calibración de umbrales fue empírica y aproximada, sin respaldo en series históricas de datos locales.

-   La validación no contempló variaciones graduales de inclinación (*creep*), que son frecuentes en taludes reales【4】.

-   El sistema no implementa aún rutinas de tolerancia a fallos (ej. pérdida de comunicación con la IMU), lo que representa un área de mejora futura.

-   La autonomía energética no se evaluó, dado que el prototipo dependió exclusivamente de alimentación por USB.

En conclusión, aunque limitado al entorno de maqueta, el prototipo demostró ser consistente con el diseño planteado. Detectó de manera confiable las condiciones de riesgo cuando múltiples factores coincidieron, redujo falsas alarmas por señales aisladas y generó una respuesta local inmediata mediante buzzer y LED. Estos resultados, coherentes con lo reportado en otros trabajos de IoT para sistemas de alerta temprana【6】【7】【8】, evidencian la viabilidad técnica de la propuesta y sientan bases para futuras pruebas en campo.

---

## 5. Conclusiones, Retos y Trabajo Futuro

El proyecto permitió diseñar, implementar y validar un prototipo IoT para **alerta temprana de deslizamientos en taludes**, cumpliendo con los requisitos establecidos en el reto . El sistema integra tres variables clave de riesgo ---**humedad del suelo, lluvia y vibración/inclinación**--- medidas en tiempo real y procesadas mediante una lógica de fusión basada en umbrales. Esta estrategia evitó falsas alarmas por factores aislados y permitió activar notificaciones *in situ* de manera confiable, mediante un buzzer acústico y un LED intermitente, sin depender de redes externas.

Entre los aportes más relevantes se destacan:

1.  La **integración de sensores económicos y de fácil acceso**, que facilita la replicabilidad del prototipo en contextos de bajos recursos.

2.  La **aplicación de conceptos de IoT** al monitoreo de amenazas naturales, mostrando cómo un microcontrolador de bajo costo (ESP32) puede ejecutar tareas de adquisición, procesamiento y alerta en tiempo real.

3.  Un **diseño modular y escalable**, que, aunque se validó en maqueta, sienta bases para futuras implementaciones en escenarios reales.

Los resultados obtenidos en laboratorio evidencian que el sistema es viable y que su lógica responde adecuadamente a la coincidencia de múltiples factores de riesgo. Este hallazgo coincide con lo reportado en la literatura reciente, donde soluciones IoT han mostrado ser herramientas prometedoras para la gestión del riesgo de deslizamientos【6】【7】【8】.


### **Retos y Trabajo Futuro**

-   **Validación en campo real:** Es prioritario someter el prototipo a pruebas prolongadas en taludes naturales de la región Sabana Centro, para evaluar su comportamiento frente a condiciones ambientales reales (lluvias prolongadas, suelos heterogéneos, variaciones graduales de inclinación).

-   **Calibración y robustez de sensores:** Sustituir los módulos de bajo costo (HW-080, MH-RD) por versiones industriales resistentes a la corrosión y con calibraciones certificadas, garantizando fiabilidad a largo plazo【4】.

-   **Autonomía energética:** Incorporar baterías recargables y paneles solares para asegurar funcionamiento continuo en zonas sin acceso a la red eléctrica.

-   **Comunicación distribuida:** Ampliar la solución hacia una red de nodos IoT con comunicación LoRa o ZigBee, capaz de transmitir datos a un centro de monitoreo municipal, complementando la alerta local.

-   **Algoritmos avanzados:** Implementar técnicas de lógica difusa o aprendizaje automático para refinar la evaluación de riesgo, superando las limitaciones de los umbrales estáticos.

-   **Integración con estándares geotécnicos:** Complementar el monitoreo superficial con instrumentos profesionales (inclinómetros, piezómetros) para comparación y validación【10】.

-   **Enfoque social y comunitario:** Coordinar la adopción del sistema con entidades de gestión del riesgo y comunidades locales, fortaleciendo la apropiación social de la tecnología y su integración en planes de emergencia.



**En conclusión**, el prototipo constituye una primera aproximación académica sólida al problema de la detección temprana de deslizamientos en la región. Aunque limitado a pruebas de laboratorio, demuestra el potencial de las tecnologías IoT para contribuir a la prevención de desastres naturales. Como siguiente paso, se propone implementar el sistema en un talud real de Sabana Centro, con miras a consolidar su confiabilidad y transformarlo en una herramienta útil para la gestión del riesgo en comunidades vulnerables.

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

