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

<details>
<summary><b>Detalle técnico</b></summary>

- **Ingesta:** worker asíncrono en Python que recibe los mensajes MQTT con TLS (Mosquitto), los valida con esquemas Pydantic y descarta valores físicamente imposibles antes de guardarlos.
- **Almacenamiento:** PostgreSQL con TimescaleDB (hypertables particionadas por tiempo) para el histórico, y patrón Device Shadow en JSONB para tener siempre el último estado conocido de cada nodo, aunque se caiga la conexión.
- **API y visualización:** FastAPI con WebSockets para el tiempo real; las series históricas se reducen con downsampling LTTB antes de enviarlas al dashboard, para no saturar el navegador.
- **Restricciones del servidor:** todo corre en Docker Compose sobre 4 GB de RAM, con un watchdog que reinicia los servicios si fallan.
- **Cálculos:** temperatura radiante media según ISO 7726, PMV/PPD según ASHRAE 55-2023, irradiancia estimada desde iluminancia con el modelo de Ruiz et al. y Performance Ratio diario de la teja y la pérgola.

</details>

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

<details>
<summary><b>Detalle técnico</b></summary>

- **Backend:** API asíncrona en FastAPI con SQLAlchemy y PostgreSQL; migraciones versionadas con Alembic.
- **Seguridad:** autenticación JWT con renovación de sesión, contraseñas con bcrypt y permisos por rol y por módulo para cada usuario.
- **Planta:** bodega con consumo FIFO, procesos de despulpado, mezcla y cocción con rendimiento L/kg por fruta y proveedor, y conteo de empaque diario que genera un lote por producto.
- **Integración con Alegra:** lectura programada de productos, clientes, proveedores y facturas, y envío de la producción como ajuste de inventario con reintento idempotente, para no duplicar movimientos si algo falla.
- **Pronóstico:** comparación por producto entre AutoARIMA, Croston, Prophet, XGBoost y LightGBM; se guarda el mejor de cada producto y la API lo sirve al panel de producción.
- **Calidad:** más de 500 pruebas con pytest y un flujo de GitHub Actions que corre lint, pruebas y verifica que todas las migraciones suban y bajen limpias.

</details>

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

<details>
<summary><b>Detalle técnico</b></summary>

- **Datos:** dataset ECO (casa 02). ETL de las señales a 1 Hz, manejo de faltantes y cálculo de la potencia reactiva Q a partir de armónicos, fases y frecuencia. Entrada del modelo: ventanas de 30 pasos con 3 canales (P, Q, I).
- **Pipeline *on-the-fly*:** la serie continua se guarda en Parquet y el DataLoader corta cada ventana durante el entrenamiento, sin duplicar datos en disco.
- **Modelo:** partí de un baseline Seq2Point (CNN) para una sola carga y lo extendí a una red de dos ramas: una profunda (Conv1D → LSTM 120 → Conv1D 64 y 128 → MaxPool → Dense 120) para patrones locales, y una superficial (LSTM 30) para la vista global. Las dos se concatenan en una salida lineal multi-cabeza.
- **Entrenamiento:** pérdida L1 (MAE), Adam, early stopping y particiones temporales sin solape; entrenado en GPU en un servidor remoto por SSH.
- **Evaluación:** MAE en W por carga y F1 de detección encendido/apagado. La potencia reactiva redujo los falsos positivos. Las cargas raras necesitan ponderar la pérdida o aumentar los datos.
- **Referencia:** la arquitectura se inspira en el esquema multi-salida LSTM-CNN de Belguermi et al. (2021), adaptado a ECO con 12 cargas.

</details>

<img src="assets/nilm-modelo.png" alt="Pipeline, modelo HybridCNNLSTM y resultados por carga" width="100%">

| Señales calculadas (P, Q, I) y cargas | Convergencia del entrenamiento |
| :--: | :--: |
| <img src="assets/nilm-senales.png" alt="Potencia activa, reactiva, corriente y consumo por electrodoméstico" width="400"> | <img src="assets/nilm-convergencia.png" alt="Curva de pérdida MAE de entrenamiento y validación" width="420"> |

### Inspección de calidad con visión artificial

Proyecto final de Sistemas Inteligentes, en equipo de 4: una banda transportadora que revisa cajas con visión artificial y saca sola las defectuosas, en lugar de inspeccionarlas a mano.

- Programé los microcontroladores: el ESP32 que controla la banda y el servomotor, y la tarjeta Ameba donde corre el modelo de visión.
- Hice el dashboard en Node-RED para operar la banda desde la pantalla: parada de emergencia, reanudar y nuevo lote.
- Participé en la construcción del dataset de 1.200 imágenes y en el diseño y ensamble.
- En operación logró 93,3 % de acierto en cajas buenas, 90 % en defectuosas y 100 % de expulsiones correctas.

**Tecnologías:** ESP32 · MQTT · Node-RED · visión por computador · Scrum

<details>
<summary><b>Detalle técnico</b></summary>

- **Visión:** modelo YOLOv4-tiny con 4 clases (correcta, mal cerrada, abierta y mal etiquetada) corriendo en una tarjeta Ameba AMB82-Mini; en validación obtuvo mAP de 99,8 % y F1 de 0,99. El entrenamiento lo hizo un compañero.
- **Comunicación:** la Ameba envía cada detección por UART al ESP32, que la combina con una votación ponderada en una ventana de tiempo antes de decidir, para que una lectura aislada no expulse una caja buena.
- **Control:** el ESP32 maneja el motor de la banda y el servomotor expulsor, publica cada decisión por MQTT y recibe órdenes de parada y arranque desde Node-RED.
- **Validación vs. operación:** la diferencia entre validación (99,8 %) y banda (90–93 %) viene del movimiento, el ángulo de entrada y la luz; la mejora sería entrenar con imágenes tomadas con la banda andando.

</details>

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
