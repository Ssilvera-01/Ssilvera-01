# Santiago Silvera Vallejo

**Ingeniero Electrónico · Backend Python y datos · IoT · Machine Learning**
Universidad Autónoma de Manizales (UAM) · Colombia · Disponible para trabajo remoto

Construyo sistemas completos que llevan el dato desde el sensor o la fuente hasta un software en producción: APIs asíncronas, bases de datos de series de tiempo, despliegue con contenedores y modelos de machine learning servidos por API.

**Busco:** roles de backend Python, datos / machine learning o IoT, preferiblemente remotos-híbridos.

---

## Stack

| Nivel | Herramientas |
| :-- | :-- |
| **Dominio** | Python, pandas, SQL, PostgreSQL, machine learning y deep learning (PyTorch, scikit-learn, Keras), series de tiempo, ETL, IoT (ESP32, lenguaje C, MQTT, Node-RED), Docker, Linux, FastAPI |
| **Con experiencia en proyectos** | TimescaleDB, SQLAlchemy, Alembic, Vue 3, TypeScript, Apache ECharts, WebSockets, GitHub Actions, pytest, Caddy, XGBoost, LightGBM |
| **Forma de trabajo** | Desarrollo asistido por IA (Claude Code): yo defino la arquitectura y reviso el código, y todo pasa por pruebas e integración continua |

---

## Experiencia

### CHEC (Grupo EPM) · Práctica empresarial · Ene – May 2026
**Para qué:** evaluar si las tecnologías fotovoltaicas integradas a edificios funcionan en el clima de Manizales y si mantienen el confort de quienes usan el edificio. Participé como practicante de Ingeniería Electrónica en el equipo interdisciplinario del Cubo de Innovación CHEC. Mi aporte fue la plataforma de datos completa, desde la medición hasta la visualización:
- Desarrollé el gemelo digital y el dashboard (Vue 3, Pinia, Apache ECharts), con actualización en tiempo real por WebSockets y patrón Device Shadow en PostgreSQL (JSONB).
- Desplegué la plataforma en un servidor edge de 4 GB de RAM con Docker: ingesta asíncrona en Python desde MQTT con TLS, PostgreSQL + TimescaleDB, API en FastAPI, downsampling LTTB de las series históricas y watchdog para recuperación automática.
- Desarrollé uno de los tres nodos de medición con ESP32 (temperatura, humedad, presión e iluminancia, con globo negro para temperatura radiante).
- Hice el tratamiento y análisis de los datos: validación y limpieza, sensor virtual de irradiancia, confort térmico (PMV/PPD, ASHRAE 55) y Performance Ratio diario de los sistemas fotovoltaicos de teja y pérgola.

![Arquitectura de la telemetría con procesamiento en el borde](assets/chec-arquitectura.png)

![Gemelo digital y monitoreo bioclimático del Cubo de Innovación CHEC](assets/chec-gemelo-digital.png)

| Nodo de medición ESP32 | Eficiencia fotovoltaica (pérgola) |
| :--: | :--: |
| ![Nodo de medición](assets/chec-nodo-esp32.jpg) | ![Eficiencia fotovoltaica](assets/chec-fotovoltaica.png) |

### Pure Fruits · Desarrollador de software · May 2026 – actual
**Para qué:** centralizar en un solo sistema la producción, la trazabilidad de lotes que exige el INVIMA y las ventas de una empresa colombiana de pulpas de fruta, sincronizado con su software contable. Versión 0.1, en etapa de pruebas antes de salir a producción.
- Backend en FastAPI y PostgreSQL con autenticación JWT, roles y permisos por módulo para cada usuario.
- Módulo de planta: bodega de fruta e insumos con consumo FIFO, procesos de despulpado, mezcla y cocción con rendimiento L/kg por fruta y proveedor, y conteo de empaque diario que genera los lotes.
- Trazabilidad INVIMA: lote por producto con vencimiento automático, código QR y portal público del lote.
- Sincronización bidireccional con el software contable Alegra por su API: el inventario, los precios, los clientes y los proveedores se leen de Alegra, y la producción registrada en planta se publica de vuelta como ajuste de inventario, con reintento idempotente.
- Pronóstico de demanda por producto: comparación de modelos estadísticos y de machine learning (AutoARIMA, Croston, Prophet, XGBoost, LightGBM) para elegir el mejor de cada producto, y panel de producción que sugiere cuánto producir con semáforo de stock. Los modelos están en validación.
- CRM, catálogo en PDF y dashboard de ventas con metas por vendedor.
- Más de 500 pruebas automatizadas e integración continua con GitHub Actions.

![Arquitectura del sistema de gestión de planta](assets/pf-arquitectura.png)

| Bodega y procesos de planta | Lotes y trazabilidad INVIMA |
| :--: | :--: |
| ![Bodega](assets/pf-bodega.png) <br> ![Procesos de planta](assets/pf-procesos.png) | ![Lotes y trazabilidad](assets/pf-trazabilidad.png) |

| Dashboard de ventas y metas | Inventario sincronizado con Alegra |
| :--: | :--: |
| <img src="assets/pf-ventas.png" alt="Dashboard de ventas con metas por vendedor" width="340"> | <img src="assets/pf-inventario.png" alt="Inventario general sincronizado con Alegra" width="460"> |

---

## Proyectos

- **Desagregación de cargas eléctricas (NILM) con deep learning.** Proyecto de investigación del Grupo de Automática de la UAM. **Para qué:** saber cuánto consume cada aparato de una vivienda sin instalar un sensor en cada enchufe, a partir de la medición del medidor principal, como base para ahorrar energía. Red híbrida CNN-LSTM multi-salida en PyTorch que estima, a partir de la medición total de una vivienda, el consumo de 12 electrodomésticos a la vez (dataset ECO). Construí el pipeline completo: ETL de las señales a 1 Hz, cálculo de la potencia reactiva a partir de armónicos, fases y frecuencia, almacenamiento en Parquet y generación de ventanas *on-the-fly* durante el entrenamiento. Partí de un modelo base Seq2Point (CNN) para una sola carga y lo extendí a la arquitectura híbrida con dos ramas, una profunda (Conv1D + LSTM) para patrones locales y otra superficial (LSTM) para la vista global. Resultado: F1 entre 0,85 y 0,98 en 8 de las 12 cargas, con MAE de 2 a 4 W. Las cargas esporádicas (hervidor, estufa) no se detectan por desbalance de datos y quedan como línea de mejora.

  <img src="assets/nilm-modelo.png" alt="Pipeline, modelo HybridCNNLSTM y resultados por carga" width="100%">

  | Señales calculadas (P, Q, I) y cargas | Convergencia del entrenamiento |
  | :--: | :--: |
  | <img src="assets/nilm-senales.png" alt="Potencia activa, reactiva, corriente y consumo por electrodoméstico" width="400"> | <img src="assets/nilm-convergencia.png" alt="Curva de pérdida MAE de entrenamiento y validación" width="420"> |

- **Inspección de calidad con visión artificial (capstone, equipo de 4).** **Para qué:** reemplazar la inspección manual de cajas en una línea de producción. Banda transportadora que clasifica cajas en línea con un modelo de visión y expulsa las defectuosas con un servomotor. Mi aporte: el código de los microcontroladores (ESP32 para el control de la banda, el servomotor y MQTT, y el módulo de visión que envía cada detección por UART), el dashboard en Node-RED con control de la banda desde la pantalla (parada de emergencia, reanudar, nuevo lote), la construcción del dataset propio de unas 1.200 imágenes en 4 clases, y parte del diseño y el ensamble. Resultado: mAP de 99,8 % y F1 de 0,99 en validación; en operación sobre la banda, 93,3 % de acierto en cajas buenas, 90 % en defectuosas y 100 % de expulsiones correctas. Desarrollado con Scrum en 8 sprints. ▶ [Video del sistema funcionando](https://youtu.be/iVa3ljIcc8k) · [prueba de sincronización y detección](https://youtu.be/cczYt9siA30)

  | Banda transportadora | Detección en línea |
  | :--: | :--: |
  | <img src="assets/vision-banda.jpg" alt="Banda transportadora" width="420"> | <img src="assets/vision-inferencia.jpg" alt="Detección de cajas mal cerrada y correcta" width="260"> |

- **Ponencias de semillero: evaluación de confort térmico e irradiancia mediante IoT.** Presentada en el Encuentro Departamental de Semilleros de Investigación RREDSI Nodo Caldas (Manizales, mayo de 2026), de donde clasificó al XVI Encuentro Regional de Semilleros de Investigación RREDSI (Pereira, noviembre de 2026). Semillero de Energías Renovables, UAM.

---

## Formación

- **Ingeniero Electrónico** · Universidad Autónoma de Manizales (UAM) · 2026
- **Idiomas:** español nativo · inglés B1 (MCER), certificado por la UAM

---

## Contacto

- LinkedIn: [linkedin.com/in/santiago-silvera-vallejo](https://www.linkedin.com/in/santiago-silvera-vallejo)
- Correo: [silveravallejo2301@gmail.com](mailto:silveravallejo2301@gmail.com)
