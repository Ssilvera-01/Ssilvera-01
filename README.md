# Santiago Silvera Vallejo

**Ingeniero Electrónico** · Datos, machine learning e IoT · Manizales, Colombia

Me gusta construir sistemas completos: tomar un dato desde un sensor o una base de datos y llevarlo hasta una herramienta que alguien usa todos los días.

Busco roles en datos, machine learning, IoT o desarrollo con Python, remotos o híbridos.

---

## Herramientas

| | |
| :-- | :-- |
| **Uso con soltura** | Python, pandas, SQL y PostgreSQL, machine learning y deep learning (PyTorch, scikit-learn), IoT (ESP32, C, MQTT, Node-RED), Docker, Linux, FastAPI |
| **He trabajado con** | TimescaleDB, Vue 3, TypeScript, GitHub Actions, XGBoost, LightGBM |
| **Cómo trabajo** | Uso IA para programar más rápido; la arquitectura, la revisión y las pruebas las hago yo |

---

## Experiencia

### CHEC (Grupo EPM) · Práctica de Ingeniería Electrónica · Ene – May 2026

En el Cubo de Innovación CHEC, un equipo interdisciplinario evaluó si los paneles solares integrados al edificio funcionan bien en el clima de Manizales y si el edificio sigue siendo confortable. Yo me encargué de la plataforma de datos.

- Construí el gemelo digital del edificio: un dashboard que muestra en tiempo real temperatura, humedad, irradiancia y confort.
- Desplegué la plataforma en un servidor de 4 GB de RAM con Docker: recepción de datos por MQTT cifrado, base de datos de series de tiempo y API.
- Calculé el confort térmico (ASHRAE 55), un sensor virtual de irradiancia y el rendimiento diario de los paneles.
- Participé en el desarrollo de uno de los tres nodos de medición con ESP32.

**Tecnologías:** Python · FastAPI · PostgreSQL / TimescaleDB · MQTT · Docker · ESP32

![Arquitectura de la telemetría con procesamiento en el borde](assets/chec-arquitectura.png)

![Gemelo digital y monitoreo bioclimático del Cubo de Innovación CHEC](assets/chec-gemelo-digital.png)

| Nodo de medición ESP32 | Eficiencia fotovoltaica (pérgola) |
| :--: | :--: |
| ![Nodo de medición](assets/chec-nodo-esp32.jpg) | ![Eficiencia fotovoltaica](assets/chec-fotovoltaica.png) |

### Pure Fruits · Ingeniero Electrónico · May 2026 – actual

Sistema interno para una empresa de pulpas de fruta, que reúne en un solo lugar la producción, la trazabilidad de lotes y las ventas, y se mantiene sincronizado con su software contable. Versión 0.1, en pruebas.

- Registro de planta: bodega, procesos y empaque, con el rendimiento de cada fruta por proveedor.
- Lotes con vencimiento automático y código QR para cumplir la trazabilidad que exige el INVIMA.
- Sincronización en ambos sentidos con Alegra, para que inventario, clientes y proveedores coincidan en los dos sistemas.
- Pronóstico de demanda por producto, comparando varios modelos para elegir el mejor de cada uno (en validación).
- Más de 500 pruebas automatizadas con integración continua.

**Tecnologías:** Python · FastAPI · PostgreSQL · Docker · XGBoost / LightGBM · GitHub Actions

![Arquitectura del sistema de gestión de planta](assets/pf-arquitectura.png)

| Bodega y procesos de planta | Lotes y trazabilidad INVIMA |
| :--: | :--: |
| ![Bodega](assets/pf-bodega.png) <br> ![Procesos de planta](assets/pf-procesos.png) | ![Lotes y trazabilidad](assets/pf-trazabilidad.png) |

| Dashboard de ventas y metas | Inventario sincronizado con Alegra |
| :--: | :--: |
| <img src="assets/pf-ventas.png" alt="Dashboard de ventas con metas por vendedor" width="340"> | <img src="assets/pf-inventario.png" alt="Inventario general sincronizado con Alegra" width="460"> |

---

## Proyectos

### Desagregación de consumo eléctrico con deep learning (NILM)

Saber cuánto consume cada electrodoméstico de una casa normalmente exige un sensor en cada enchufe. Este proyecto lo estima con una sola medición del medidor principal. Grupo de Investigación en Automática, UAM.

- Construí el pipeline de datos: más de un millón de mediciones a 1 Hz, con la potencia reactiva calculada a partir de armónicos y fases.
- Entrené en PyTorch una red híbrida CNN-LSTM que estima 12 electrodomésticos a la vez, partiendo de un modelo base de una sola carga.
- Logré un F1 entre 0,85 y 0,98 en 8 de las 12 cargas. Las cargas esporádicas, como el hervidor o la estufa, no se detectan por falta de datos: es la siguiente mejora.

**Tecnologías:** Python · PyTorch · pandas · Parquet · Linux (entrenamiento remoto por SSH)

<img src="assets/nilm-modelo.png" alt="Pipeline, modelo HybridCNNLSTM y resultados por carga" width="100%">

| Señales calculadas (P, Q, I) y cargas | Convergencia del entrenamiento |
| :--: | :--: |
| <img src="assets/nilm-senales.png" alt="Potencia activa, reactiva, corriente y consumo por electrodoméstico" width="400"> | <img src="assets/nilm-convergencia.png" alt="Curva de pérdida MAE de entrenamiento y validación" width="420"> |

### Inspección de calidad con visión artificial

Proyecto final de Sistemas Inteligentes, en equipo de 4: una banda transportadora que revisa cajas con visión artificial y saca sola las defectuosas, en lugar de inspeccionarlas a mano.

- Programé los microcontroladores: el ESP32 que controla la banda y el servomotor, y el módulo de visión que envía cada detección.
- Hice el dashboard en Node-RED para operar la banda desde la pantalla: parada de emergencia, reanudar y nuevo lote.
- Participé en la construcción del dataset de 1.200 imágenes y en el diseño y ensamble.
- En operación logró 93,3 % de acierto en cajas buenas, 90 % en defectuosas y 100 % de expulsiones correctas.

**Tecnologías:** ESP32 · MQTT · Node-RED · visión por computador · Scrum

▶ [Video del sistema funcionando](https://youtu.be/iVa3ljIcc8k) · [Prueba de sincronización y detección](https://youtu.be/cczYt9siA30)

| Banda transportadora | Detección en línea |
| :--: | :--: |
| <img src="assets/vision-banda.jpg" alt="Banda transportadora" width="420"> | <img src="assets/vision-inferencia.jpg" alt="Detección de cajas mal cerrada y correcta" width="260"> |

### Ponencia de semillero

"Evaluación de confort térmico e irradiancia mediante IoT", presentada en el Encuentro Departamental de Semilleros RREDSI Nodo Caldas (Manizales, mayo de 2026), de donde clasificó al XVI Encuentro Regional RREDSI (Pereira, noviembre de 2026). Semillero de Energías Renovables, UAM.

---

## Formación

- **Ingeniería Electrónica** · Universidad Autónoma de Manizales · 2026
- **Idiomas:** español nativo · inglés B1 (MCER), certificado por la UAM

---

## Contacto

- LinkedIn: [linkedin.com/in/santiago-silvera-vallejo](https://www.linkedin.com/in/santiago-silvera-vallejo)
- Correo: [silveravallejo2301@gmail.com](mailto:silveravallejo2301@gmail.com)
