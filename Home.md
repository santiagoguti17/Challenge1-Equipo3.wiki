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

