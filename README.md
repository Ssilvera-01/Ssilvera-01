# Santiago Silvera Vallejo

**Ingeniero Electrónico · Backend Python y datos · IoT · Machine Learning**
Universidad Autónoma de Manizales (UAM) · Colombia · Disponible para trabajo remoto

Construyo sistemas completos que llevan el dato desde el sensor o la fuente hasta un software en producción: APIs asíncronas, bases de datos de series de tiempo, despliegue con contenedores y modelos de machine learning servidos por API.

**Busco:** roles de backend Python, datos / machine learning o IoT, preferiblemente remotos-híbridos.

---

## Stack

| Área | Herramientas |
| :-- | :-- |
| Backend | Python (asyncio), FastAPI, SQLAlchemy 2, Pydantic, Alembic, APIs REST, JWT y control de acceso por roles |
| Datos | PostgreSQL, TimescaleDB, SQL, pandas, Parquet, ETL, series de tiempo |
| ML / DL | PyTorch, scikit-learn, Keras, XGBoost, LightGBM, pronóstico de demanda |
| Frontend | Vue 3, TypeScript, Pinia, Apache ECharts, Vite, Tailwind, WebSockets |
| IoT | ESP32, MQTT con TLS, Node-RED |
| DevOps | Docker Compose, GitHub Actions, Caddy, Linux, pytest |
| Desarrollo con IA | Claude Code y agentes de IA, con revisión, pruebas y CI |

---

## Experiencia

### CHEC (Grupo EPM) · Práctica empresarial · Ene – May 2026
Participé como practicante de Ingeniería Electrónica en un equipo interdisciplinario del proyecto de evaluación energética de tecnologías fotovoltaicas integradas a edificios, en el Cubo de Innovación CHEC. Mi aporte fue la plataforma de datos completa, desde la medición hasta la visualización:
- Desarrollé el gemelo digital y el dashboard (Vue 3, Pinia, Apache ECharts), con actualización en tiempo real por WebSockets y patrón Device Shadow en PostgreSQL (JSONB).
- Desplegué la plataforma en un servidor edge de 4 GB de RAM con Docker: ingesta asíncrona en Python desde MQTT con TLS, PostgreSQL + TimescaleDB, API en FastAPI, downsampling LTTB de las series históricas y watchdog para recuperación automática.
- Desarrollé uno de los tres nodos de medición con ESP32 (temperatura, humedad, presión e iluminancia, con globo negro para temperatura radiante).
- Hice el tratamiento y análisis de los datos: validación y limpieza, sensor virtual de irradiancia, confort térmico (PMV/PPD, ASHRAE 55) y Performance Ratio diario de los sistemas fotovoltaicos de teja y pérgola.

![Arquitectura de la telemetría con procesamiento en el borde](assets/chec-arquitectura.png)

![Gemelo digital y monitoreo bioclimático del Cubo de Innovación CHEC](assets/chec-gemelo-digital.png)

| Nodo de medición ESP32 | Eficiencia fotovoltaica (pérgola) |
| :--: | :--: |
| ![Nodo de medición](assets/chec-nodo-esp32.jpg) | ![Eficiencia fotovoltaica](assets/chec-fotovoltaica.png) |

### Pure Fruits · Desarrollador full-stack · May 2026 – actual
Sistema interno de gestión para una empresa colombiana de pulpas de fruta. Versión 0.1, en etapa de pruebas antes de salir a producción.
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

### Ternia · Cofundador y CTO · Sep 2026 – actual
Empresa de desarrollo de software e IoT para automatizar procesos de la industria de alimentos. Fundé la empresa, definí la visión y el primer producto, y conformé el equipo de socios.
- **Lista**, primer producto: plataforma SaaS multi-tenant para la documentación e inocuidad que exige el INVIMA. Avance cercano al 90 %, con lanzamiento previsto en diciembre de 2026.
- Desarrollo del frontend en Vue 3 + TypeScript sobre una API en FastAPI: autenticación con renovación de tokens, registro de empresas con validación de NIT y sesión sincronizada entre pestañas.
- Flujo de trabajo en equipo con tickets, pull requests revisados e integración continua.
- Validación comercial con consultorías y empresas del sector de alimentos para conseguir los primeros usuarios.

---

## Proyectos

- **Desagregación de cargas eléctricas (NILM) con deep learning.** Proyecto de investigación del Grupo de Automática de la UAM. Red híbrida CNN-LSTM multi-salida en PyTorch que estima, a partir de la medición total de una vivienda, el consumo de 12 electrodomésticos a la vez (dataset ECO). Construí el pipeline completo: ETL de las señales a 1 Hz, cálculo de la potencia reactiva a partir de armónicos, fases y frecuencia, almacenamiento en Parquet y generación de ventanas *on-the-fly* durante el entrenamiento. Partí de un modelo base Seq2Point (CNN) para una sola carga y lo extendí a la arquitectura híbrida con dos ramas, una profunda (Conv1D + LSTM) para patrones locales y otra superficial (LSTM) para la vista global. Resultado: F1 entre 0,85 y 0,98 en 8 de las 12 cargas, con MAE de 2 a 4 W. Las cargas esporádicas (hervidor, estufa) no se detectan por desbalance de datos y quedan como línea de mejora.

  <img src="assets/nilm-modelo.png" alt="Pipeline, modelo HybridCNNLSTM y resultados por carga" width="100%">

  | Señales calculadas (P, Q, I) y cargas | Convergencia del entrenamiento |
  | :--: | :--: |
  | <img src="assets/nilm-senales.png" alt="Potencia activa, reactiva, corriente y consumo por electrodoméstico" width="400"> | <img src="assets/nilm-convergencia.png" alt="Curva de pérdida MAE de entrenamiento y validación" width="420"> |

- **Inspección de calidad con visión artificial (capstone, equipo de 4).** Banda transportadora que clasifica cajas en línea con un modelo de visión y expulsa las defectuosas con un servomotor. Mi aporte: el código de los microcontroladores (ESP32 para el control de la banda, el servomotor y MQTT, y el módulo de visión que envía cada detección por UART), el dashboard en Node-RED con control de la banda desde la pantalla (parada de emergencia, reanudar, nuevo lote), la construcción del dataset propio de unas 1.200 imágenes en 4 clases, y parte del diseño y el ensamble. Resultado: mAP de 99,8 % y F1 de 0,99 en validación; en operación sobre la banda, 93,3 % de acierto en cajas buenas, 90 % en defectuosas y 100 % de expulsiones correctas. Desarrollado con Scrum en 8 sprints. ▶ [Video del sistema funcionando](https://youtu.be/iVa3ljIcc8k) · [prueba de sincronización y detección](https://youtu.be/cczYt9siA30)

  | Banda transportadora | Detección en línea |
  | :--: | :--: |
  | <img src="assets/vision-banda.jpg" alt="Banda transportadora" width="420"> | <img src="assets/vision-inferencia.jpg" alt="Detección de cajas mal cerrada y correcta" width="260"> |

- **Ponencia de semillero, RREDSI 2026.** Evaluación de confort térmico e irradiancia mediante IoT. Semillero de Energías Renovables, UAM.

---

## Formación

- **Ingeniero Electrónico** · Universidad Autónoma de Manizales (UAM) · 2026
- **Idiomas:** español nativo · inglés B1 (MCER), certificado por la UAM

---

## Contacto

- LinkedIn: _pendiente_
- Correo: [silveravallejo2301@gmail.com](mailto:silveravallejo2301@gmail.com)
