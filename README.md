# Monitoreo Ambiental en Tiempo Real

Sistema concurrente de monitoreo ambiental — Equipo 2, Programación Concurrente,
UVM Campus San Rafael. Vinculado a los **ODS 11** (Ciudades y comunidades sostenibles) y
**ODS 13** (Acción por el clima): ingesta simultánea de N sensores y procesamiento paralelo
de agregados con detección de umbrales de contaminación.

## Equipo

| Rol Scrum | Integrante |
|---|---|
| Product Owner | Ríos Olivares César Antonio |
| Scrum Master | Delgadillo Escartín Eduardo Abraham |
| Dev Team (Base de Datos) | Delgadillo Escartín Eduardo Abraham |
| Dev Team (Núcleo concurrente) | Gutiérrez Ponce Sebastián, Delgadillo Escartín Eduardo Abraham |
| Dev Team (Servicio/Red) | Gutiérrez Ponce Sebastián, Delgadillo Escartín Eduardo Abraham |

## Documentación

- **¿Solo quieres ejecutar la demo?** Sigue la
  [guía fácil de ejecución en Windows](docs/Guia_facil_ejecucion_Monitoreo_Ambiental.docx):
  prepara Docker Compose, crea tu cuenta y abre el dashboard.
- **¿Necesitas la explicación detallada?** Consulta el
  [manual de usuario desde cero](docs/manual_usuario.md): instalación de Python y MySQL sin
  Workbench, preparación de la base de datos, ejecución de la demo y solución de problemas.
- [Documentación técnica](docs/documentacion_tecnica.docx): arquitectura, operación,
  autenticación multiusuario y estado verificado del acceso privado por Tailscale.
- [Documento de Justificación original del Sprint 0](docs/justificacion/Documento_Justificacion_Equipo_PC.pdf)
  (incluye un complemento de integrantes del 22-oct-2026 y conserva una sección de arquitectura
  en borrador; para la arquitectura implementada, consulta
  [docs/arquitectura.md](docs/arquitectura.md))
- [Reporte Técnico de Métricas JSON](docs/reportes/Reporte_Tecnico_Metricas_JSON.pdf)
  (propuesta inicial por lotes) y el [esquema vigente del payload MQTT por lectura](docs/metricas_schema.json)
- [Diagrama de clases UML en PlantUML](docs/uml/diagrama_clases.puml) (fuente editable y
  actualizada; el [PDF](<docs/uml/Clase UML.pdf>) es una exportación anterior y podría no
  reflejar los últimos cambios del modelo)
- [Arquitectura de la solución](docs/arquitectura.md) (componentes, flujo de datos,
  modelo OSI capa por capa, concurrencia y persistencia)
- [Cronograma del proyecto](docs/cronograma/cronograma.xlsx) (9 semanas, 4 sprints)
- [Convenciones de ramas y commits](CONTRIBUTING.md)

## Estructura del repositorio

```
.
├── docs/                 # Documentación, UML, JSON de métricas, cronograma
├── src/
│   ├── cpp_ingestion/    # Núcleo concurrente (C++17): simulación, colas, hilos y persistencia MySQL
│   ├── database/         # Esquema MySQL, datos de prueba y pruebas de carga concurrente
│   ├── api_fastapi/      # API REST (FastAPI) — consulta MySQL real
│   └── dashboard/        # Dashboard web (HTML/CSS/JS), servido por la API
└── CONTRIBUTING.md
```

## Arquitectura (resumen)

```
Ruta C++:  SensorHiloProductor -> ColaConcurrente -> ThreadPoolConsumidor -> DatabaseManager -> MySQL
Ruta MQTT: publicador -> Mosquitto -> IngestorMQTT (FastAPI) -> MySQL
```

FastAPI consulta MySQL y entrega datos al dashboard por REST/WebSocket.

Ver el detalle completo en [docs/arquitectura.md](docs/arquitectura.md).

**Capas OSI en breve:** las capas 1–3 corresponden al medio, los enlaces e IP que gestionan
el equipo, Docker y Tailscale; la capa 4 usa TCP y los puertos de API, MQTT y MySQL; las capas
5–6 cubren de forma conceptual las sesiones y la representación JSON/UTC; la capa 7 reúne
HTTP/REST, WebSocket, MQTT y el protocolo MySQL. La [explicación por capa y recorrido](docs/arquitectura.md#modelo-osi-aplicado-al-proyecto)
aclara qué hace el proyecto y qué delega a la infraestructura.

## Qué tecnologías se usan

| Tecnología o componente | Para qué se usa | ¿Siempre se necesita? |
|---|---|---|
| C++17, `std::thread`, mutex y cola concurrente | Simular productores y procesar lecturas en paralelo; guardar resultados en MySQL. | No para la demo MQTT; es una ruta de ingesta alternativa. |
| Python, FastAPI y Uvicorn | FastAPI implementa la API; Uvicorn la ejecuta como servidor web local. La API consulta MySQL, recibe MQTT opcionalmente y sirve el dashboard. | Sí para mostrar el dashboard y consultar los datos. |
| MySQL Server | Base de datos persistente: sensores, lecturas, umbrales y alertas. En desarrollo local se instala por separado; en el despliegue multiusuario lo ejecuta Compose con un volumen persistente. | Sí para el flujo completo. |
| MQTT y Mosquitto | MQTT es el protocolo de mensajería; Mosquitto es el broker que recibe y reenvía mensajes MQTT. | Solo para usar la ruta MQTT. |
| Docker Desktop y Docker Compose | Ejecuta el stack multiusuario actual (FastAPI, MySQL persistente, Mosquitto y simulador). Caddy queda como alternativa para un futuro despliegue público. | Necesario para la configuración compartida actual. |
| HTML, CSS y JavaScript | Interfaz servida por FastAPI. Al abrirla, REST carga los datos iniciales; después, la conexión WebSocket persistente recibe de la API el estado y las alertas aproximadamente cada 2 s. REST también consulta el historial y sirve de respaldo si WebSocket se desconecta. | Sí para ver la interfaz; no requiere Node.js ni un paso de compilación. |

Las dos rutas de entrada son alternativas: **simulador C++ → cola/hilos → MySQL** o
**simulador/publicador MQTT → Mosquitto → API FastAPI → MySQL**. Ambas escriben en la misma
base; después la API entrega los datos al dashboard. La ruta C++ no pasa por el broker ni por
la API para guardar lecturas. Los simuladores producen datos sintéticos: el proyecto no incluye
hardware físico ni consulta un servicio meteorológico. Consulta [la arquitectura detallada](docs/arquitectura.md)
y el [manual desde cero](docs/manual_usuario.md) para conocer requisitos, comandos y límites.

**¿Qué hace WebSocket?** Es el canal persistente entre el navegador y FastAPI para enviar al
dashboard el estado y las alertas nuevos sin que la página tenga que pedirlos continuamente.
La API consulta MySQL y difunde un snapshot compartido aproximadamente cada 2 s. WebSocket no
recibe las publicaciones MQTT ni guarda datos; eso corresponde al ingestor y a MySQL.

## Cómo correr la demo de extremo a extremo

En Windows, con MySQL en ejecución y el esquema `monitoreo_ambiental` creado, abre una
terminal PowerShell en `src\api_fastapi`. Para la ruta MQTT, inicia Docker Desktop y el
contenedor local de Mosquitto con `docker compose -f compose.mqtt.yaml up -d`. Este comando
inicia únicamente el broker; la API y el dashboard se ejecutan por separado en la demo local.
Configura la cuenta MySQL de aplicación, habilita `MQTT_ENABLED=true` y arranca FastAPI. En otra
terminal, publica lecturas sintéticas con
`python -m app.simulador_mqtt --sensores 3 --intervalo 2`. Abre `/dashboard/`; verifica el
estado en `/salud` y las lecturas guardadas en `/estado-clima`. Los comandos completos están
en la [guía de ingesta MQTT y API](src/api_fastapi/README.md).

El acceso multiusuario ya está activo de forma **privada** mediante Tailscale Serve: los
integrantes autorizados en el tailnet pueden abrir
`https://<TAILNET_HOSTNAME>/dashboard/` e iniciar sesión con su propia cuenta
de la aplicación. La computadora anfitriona debe permanecer encendida y conectada. No es un
sitio público; el despliegue público con Caddy/VM/DNS es una alternativa separada que todavía
no está configurada. Consulta la [guía operativa de Tailscale](src/api_fastapi/README.md#compartir-de-forma-privada-con-tailscale).

El núcleo C++ es una ruta de ingesta simulada independiente; sus requisitos y comandos están
en [su guía](src/cpp_ingestion/README.md). Si usas únicamente la ruta C++, no necesitas iniciar
Docker ni Mosquitto. El broker MQTT anónimo está limitado a desarrollo en localhost.

> **Alcance de la demo:** MySQL, MQTT y WebSocket son integraciones ejecutables. Las lecturas
> de demostración son sintéticas y se generan con los simuladores C++/MQTT; la integración de
> sensores físicos no forma parte del proyecto. No se consulta un servicio meteorológico. La
> ubicación mostrada es una etiqueta configurable (`CIUDAD_NOMBRE`), no una ubicación calculada
> a partir de sensores.

Ver el README de cada carpeta para el detalle (variables de entorno, cómo instalar el
conector de MySQL, etc.).

## Cómo correr cada parte por separado

- **Núcleo concurrente (C++):** ver [src/cpp_ingestion/README.md](src/cpp_ingestion/README.md)
  (`make run-demo`, `make test`).
- **Base de datos (MySQL + pruebas de carga):** ver
  [src/database/README.md](src/database/README.md).
- **API (FastAPI):** ver [src/api_fastapi/README.md](src/api_fastapi/README.md)
  (`uvicorn app.main:app --reload`).
- **Dashboard web:** se sirve automáticamente junto con la API en
  `http://127.0.0.1:8000/dashboard/` (ver [src/dashboard/](src/dashboard)).

> En la ejecución local con PowerShell, configura las variables `MYSQL_*` en la misma
> terminal desde la que inicias Uvicorn. Las variables no se comparten automáticamente entre
> terminales; el [manual de usuario](docs/manual_usuario.md) incluye los comandos completos.

## Estado del proyecto

Ver [docs/cronograma/cronograma.xlsx](docs/cronograma/cronograma.xlsx) para el detalle
semana a semana (9 semanas, 4 sprints). El equipo confirmó que la presentación final se realizó;
su fecha exacta no está registrada en el repositorio. La demo
funcional cubre productores simulados → cola concurrente → pool de consumidores → MySQL →
API REST → dashboard WebSocket. La implementación también ofrece una suscripción MQTT opcional
para dispositivos compatibles y conserva un simulador para demostración sin hardware. El
historial muestra hasta 100 alertas recientes; los promedios móviles globales se consultan con
sus umbrales diferenciados y son indicadores orientativos, no evaluaciones de cumplimiento
normativo. La prueba MySQL concurrente de 10 000 intentos pasó el 14 de octubre
de 2026; la interpretación y alcance de los umbrales están documentados en el
[informe de pruebas](docs/informe_pruebas.md).

**Revalidación técnica (25 de noviembre de 2026):** pasaron 27/27 pruebas de API con Mosquitto
real, 1/1 prueba de configuración SQL y las dos pruebas C++ (400 000 incrementos protegidos y
30 000 elementos en la cola). `docker compose config --quiet` también pasó. Después de reiniciar
la instancia local, `/salud` informó MySQL y MQTT conectados y cero errores en el contador del
proceso nuevo; `/estado-clima` confirmó la fecha de CDMX y el dashboard continuó actualizándose.
El informe describe el alcance y las limitaciones de estas verificaciones; no son una garantía
de ausencia absoluta de bugs ni una certificación para producción.

Los simuladores generan lecturas continuamente y el contenido de MySQL cambia durante la
ejecución; las cifras de cargas anteriores son evidencia histórica, no describen el estado
actual de la base. Si el dashboard aparece vacío, verifica que esté activo algún productor y
que la API esté conectada a la instancia MySQL correcta.

Documentos de cierre: [manual de usuario](docs/manual_usuario.md), [guion de demo](docs/guion_demo.md),
y [informe de pruebas](docs/informe_pruebas.md).
