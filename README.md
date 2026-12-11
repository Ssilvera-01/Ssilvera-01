# Santiago Silvera Vallejo

**Ingeniero Electrónico** · Datos, machine learning e IoT · Manizales, Colombia

Busco roles en datos, machine learning, IoT o desarrollo con Python, remotos o híbridos.

---

## Herramientas

| | |
| :-- | :-- |
| **Uso con soltura** | Python, pandas, SQL y PostgreSQL, machine learning y deep learning (PyTorch, scikit-learn), IoT (ESP32, C, MQTT, Node-RED), Docker, Linux, FastAPI |
| **He trabajado con** | TimescaleDB, Vue 3, TypeScript, GitHub Actions, XGBoost, LightGBM |

---

## Experiencia

### CHEC (Grupo EPM) · Práctica de Ingeniería Electrónica · Ene – May 2026

En el Cubo de Innovación CHEC, un equipo interdisciplinario evaluó si los paneles solares integrados al edificio funcionan bien en el clima de Manizales y si el edificio sigue siendo confortable. Yo me encargué de la plataforma de datos.

- Construí el gemelo digital del edificio, un dashboard con temperatura, humedad, irradiancia y confort en tiempo real.
- Desplegué toda la plataforma con Docker en un servidor de 4 GB de RAM. Los datos llegan por MQTT cifrado, se guardan en una base de series de tiempo y se consultan por una API.
- Calculé el confort térmico (ASHRAE 55), un sensor virtual de irradiancia y el rendimiento diario de los paneles.
- Participé en el desarrollo de uno de los tres nodos de medición con ESP32.

El frontend del dashboard lo hice en Vue, que no había usado antes. Lo fui aprendiendo mientras construía la plataforma; no soy experto en Vue, pero el gemelo digital quedó funcionando.

**Tecnologías:** Python · FastAPI · PostgreSQL / TimescaleDB · MQTT · Docker · ESP32 · Vue

<details>
<summary><b>Detalle técnico</b></summary>

- **Ingesta:** un worker asíncrono en Python recibe los mensajes MQTT con TLS (Mosquitto) y los valida con esquemas Pydantic. Los valores físicamente imposibles se descartan antes de guardarlos.
- **Almacenamiento:** el histórico va en PostgreSQL con TimescaleDB (hypertables particionadas por tiempo). El último estado de cada nodo se guarda aparte, con el patrón Device Shadow en JSONB, así que el dashboard sigue mostrando datos aunque un nodo se desconecte.
- **API y visualización:** FastAPI con WebSockets para el tiempo real. Las series históricas se reducen con downsampling LTTB antes de enviarlas al dashboard.
- **Servidor:** todo corre en Docker Compose sobre 4 GB de RAM. Un watchdog reinicia los servicios cuando fallan.
- **Cálculos:** temperatura radiante media según ISO 7726, PMV/PPD según ASHRAE 55-2023, irradiancia estimada desde iluminancia con el modelo de Ruiz et al. y Performance Ratio diario de la teja y la pérgola.

</details>

![Arquitectura de la telemetría con procesamiento en el borde](assets/chec-arquitectura.png)

![Gemelo digital y monitoreo bioclimático del Cubo de Innovación CHEC](assets/chec-gemelo-digital.png)

| Nodo de medición ESP32 | Eficiencia fotovoltaica (pérgola) |
| :--: | :--: |
| ![Nodo de medición](assets/chec-nodo-esp32.jpg) | ![Eficiencia fotovoltaica](assets/chec-fotovoltaica.png) |

### Pure Fruits · Ingeniero Electrónico · May 2026 – actual

Sistema interno para una empresa de pulpas de fruta. Junta la producción, la trazabilidad de lotes y las ventas, y se sincroniza con el software contable. Está en la versión 0.1, en pruebas.

- Registro de planta: bodega, procesos y empaque, con el rendimiento de cada fruta por proveedor.
- Lotes con vencimiento automático y código QR, como pide el INVIMA para la trazabilidad.
- Sincronización en ambos sentidos con Alegra. Inventario, clientes y proveedores coinciden en los dos sistemas.
- Pronóstico de demanda por producto. Comparo varios modelos y me quedo con el mejor para cada uno (todavía en validación).

Lo más difícil no fue programar los módulos, sino que cada uno sirviera de verdad. Cada pantalla tenía que resolver algo concreto para los operarios de planta o para la administración, y no estar ahí solo para que el sistema se viera completo.

**Tecnologías:** Python · FastAPI · PostgreSQL · Docker · XGBoost / LightGBM · GitHub Actions

<details>
<summary><b>Detalle técnico</b></summary>

- **Backend:** API asíncrona en FastAPI con SQLAlchemy y PostgreSQL; migraciones versionadas con Alembic.
- **Seguridad:** autenticación JWT con renovación de sesión, contraseñas con bcrypt y permisos por rol y por módulo para cada usuario.
- **Planta:** bodega con consumo FIFO, procesos de despulpado, mezcla y cocción con rendimiento L/kg por fruta y proveedor, y conteo de empaque diario que genera un lote por producto.
- **Integración con Alegra:** lectura programada de productos, clientes, proveedores y facturas, y envío de la producción como ajuste de inventario. El envío tiene reintento idempotente, así un fallo no duplica movimientos.
- **Pronóstico:** comparación por producto entre AutoARIMA, Croston, Prophet, XGBoost y LightGBM; se guarda el mejor de cada producto y la API lo sirve al panel de producción.
- **Calidad:** más de 500 pruebas con pytest. GitHub Actions corre lint y pruebas, y revisa que todas las migraciones suban y bajen limpias.

</details>

![Arquitectura del sistema de gestión de planta](assets/pf-arquitectura.png)

**Plan de producción:** inventario general sincronizado con Alegra y cantidad sugerida por producto.

![Plan de producción con inventario general](assets/pf-inventario.png)

| Bodega | Procesos de planta |
| :--: | :--: |
| ![Bodega con fruta, insumos y pulpa](assets/pf-bodega.png) | ![Proceso de despulpado con rendimiento y origen de la fruta](assets/pf-procesos.png) |

**Lotes y trazabilidad:** cada lote tiene vencimiento y un QR que enlaza al portal INVIMA.

![Lotes registrados con trazabilidad y QR](assets/pf-trazabilidad.png)

**Ventas y metas:** avance de la meta del período con las facturas de Alegra, por vendedor (montos y nombres difuminados).

![Ventas y metas del período](assets/pf-ventas.png)

---

## Proyectos

### Desagregación de consumo eléctrico con deep learning (NILM)

Normalmente, saber cuánto consume cada electrodoméstico exige un sensor en cada enchufe. Este proyecto lo estima con una sola medición en el medidor principal. Lo hice en el Grupo de Investigación en Automática de la UAM.

- Construí el pipeline de datos con más de un millón de mediciones a 1 Hz. La potencia reactiva la calculé a partir de armónicos y fases.
- Entrené en PyTorch una red híbrida CNN-LSTM que estima 12 electrodomésticos a la vez. Empecé con un modelo base de una sola carga y lo fui extendiendo.
- En 8 de las 12 cargas el F1 quedó entre 0,85 y 0,98. Las esporádicas, como el hervidor o la estufa, casi no aparecen en los datos y el modelo no las detecta. Eso es lo siguiente por mejorar.

**Tecnologías:** Python · PyTorch (CUDA) · pandas · Parquet · Linux (entrenamiento remoto por SSH)

<details>
<summary><b>Detalle técnico</b></summary>

- **Datos:** dataset ECO (casa 02). ETL de las señales a 1 Hz, manejo de faltantes y cálculo de la potencia reactiva Q a partir de armónicos, fases y frecuencia. Entrada del modelo: ventanas de 30 pasos con 3 canales (P, Q, I).
- **Pipeline *on-the-fly*:** la serie continua queda en Parquet y el DataLoader corta cada ventana durante el entrenamiento. Así no se duplican datos en disco.
- **Modelo:** partí de un baseline Seq2Point (CNN) para una sola carga y lo extendí a una red de dos ramas: una profunda (Conv1D → LSTM 120 → Conv1D 64 y 128 → MaxPool → Dense 120) para patrones locales, y una superficial (LSTM 30) para la vista global. Las dos se concatenan en una salida lineal multi-cabeza.
- **Entrenamiento:** pérdida L1 (MAE), Adam, early stopping y particiones temporales sin solape; entrenado en GPU en un servidor remoto por SSH.
- **Evaluación:** MAE en W por carga y F1 de detección encendido/apagado. Agregar la potencia reactiva redujo los falsos positivos. Para las cargas raras habría que ponderar la pérdida o conseguir más datos.
- **Referencia:** la arquitectura se inspira en el esquema multi-salida LSTM-CNN de Belguermi et al. (2021), adaptado a ECO con 12 cargas.

</details>

<img src="assets/nilm-modelo.png" alt="Pipeline, modelo HybridCNNLSTM y resultados por carga" width="100%">

| Señales calculadas (P, Q, I) y cargas | Convergencia del entrenamiento |
| :--: | :--: |
| <img src="assets/nilm-senales.png" alt="Potencia activa, reactiva, corriente y consumo por electrodoméstico" width="400"> | <img src="assets/nilm-convergencia.png" alt="Curva de pérdida MAE de entrenamiento y validación" width="420"> |

### Inspección de calidad con visión artificial

Proyecto final de Sistemas Inteligentes, en equipo de 4. Una banda transportadora revisa cajas con visión artificial y saca sola las defectuosas.

- Programé los microcontroladores: el ESP32 que controla la banda y el servomotor, y la tarjeta Ameba donde corre el modelo de visión.
- Hice el dashboard en Node-RED para operar la banda desde la pantalla, con parada de emergencia, reanudar y nuevo lote.
- Participé en la construcción del dataset de 1.200 imágenes y en el diseño y ensamble.
- En operación logró 93,3 % de acierto en cajas buenas, 90 % en defectuosas y 100 % de expulsiones correctas.

**Tecnologías:** ESP32 · MQTT · Node-RED · visión por computador · Scrum

<details>
<summary><b>Detalle técnico</b></summary>

- **Visión:** modelo YOLOv4-tiny con 4 clases (correcta, mal cerrada, abierta y mal etiquetada) corriendo en una tarjeta Ameba AMB82-Mini; en validación obtuvo mAP de 99,8 % y F1 de 0,99. El entrenamiento lo hizo un compañero.
- **Comunicación:** la Ameba envía cada detección por UART al ESP32, que decide si la caja se expulsa.
- **Control:** el ESP32 maneja el motor de la banda y el servomotor expulsor, publica cada decisión por MQTT y recibe órdenes de parada y arranque desde Node-RED.
- **Validación vs. operación:** en validación el modelo dio 99,8 %, pero en la banda bajó a 90–93 %. La diferencia viene del movimiento, el ángulo de entrada y la luz. Si lo repitiera, entrenaría con fotos tomadas con la banda andando.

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
