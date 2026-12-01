# Arquitectura de la solución — Monitoreo ambiental en tiempo real

> Describe la arquitectura implementada y actualiza la propuesta inicial de la sección 5 del
> [Documento de Justificación de Sprint 0](justificacion/Documento_Justificacion_Equipo_PC.pdf),
> que conserva contenido de borrador. También se apoya en el
> [diagrama de clases UML](uml/diagrama_clases.puml).

## Diagrama de componentes — ruta C++

```
┌─────────────────────┐      ┌───────────────────────────┐      ┌───────────────────────────┐
│ SensorHiloProductor  │      │     Cola Concurrente      │      │   ThreadPoolConsumidor     │
│ (N hilos, uno por    │ push │ (recurso compartido)      │ pop  │ (pool de hilos             │
│  sensor/fuente IoT)  ├─────►│  buffer: queue<Metrica>   ├─────►│  trabajadores)             │
│                      │      │  mtx + cv_productores/    │      │  - calcula promedios       │
│                      │      │  cv_consumidores          │      │  - evalúa umbrales         │
└──────────────────────┘      └───────────────────────────┘      └─────────────┬─────────────┘
                                                                                │ persiste
                                                                                ▼
                                                                  ┌───────────────────────────┐
                                                                  │     DatabaseManager        │
                                                                  │  (transacciones ACID:      │
                                                                  │  lectura + alerta)         │
                                                                  └─────────────┬─────────────┘
                                                                                │
                                                                                ▼
                                                                  ┌───────────────────────────┐
                                                                  │   MySQL: monitoreo_ambiental│
                                                                  │  sensores/lecturas/umbrales/│
                                                                  │  alertas                   │
                                                                  └─────────────┬─────────────┘
                                                                                │ consulta
                                                                                ▼
                                                                  ┌───────────────────────────┐
                                                                  │   APIServiceFastAPI        │
                                                                  │  get_estado_clima()/       │
                                                                  │  get_alertas()              │
                                                                  └─────────────┬─────────────┘
                                                                                │
                                                                                ▼
                                                                        Dashboard / clientes
```

La ruta alternativa de ingesta MQTT es:
`publicador/simulador → Mosquitto → IngestorMQTT (FastAPI) → MySQL`; después FastAPI
consulta MySQL y entrega snapshots al dashboard por REST/WebSocket.

## Descripción

El sistema admite dos rutas de entrada que comparten MySQL: el productor simulado en C++
atraviesa la cola y el pool de consumidores; el suscriptor MQTT de FastAPI valida mensajes
QoS 1 y confirma la lectura con alerta puntual en una transacción. Clientes del dashboard
reciben snapshots por `WS /ws/dashboard`; un único publicador consulta MySQL cada dos segundos
y difunde el estado a todos los clientes conectados. El dashboard usa consultas REST periódicas
solo como compatibilidad durante la reconexión o mientras la API desplegada se actualiza.
Las cuentas autenticadas mantienen sesiones individuales, pero no particionan los datos: todos
los usuarios autorizados consultan las mismas lecturas y alertas.

**WebSocket** (`/ws/dashboard`) es el canal persistente entre el navegador y FastAPI para
actualizaciones del dashboard: al conectar, el navegador recibe un snapshot JSON con el estado
y las alertas; mientras hay clientes conectados, el hub consulta MySQL aproximadamente cada
dos segundos y difunde el snapshot compartido a todos ellos. El cliente envía `ping` cada
20 segundos y la API responde `pong` para comprobar que la conexión sigue viva. WebSocket no
transporta las publicaciones MQTT ni escribe en MySQL. REST carga el estado inicial y el
historial, y sirve como respaldo temporal mientras el cliente reconecta WebSocket.

El despliegue multiusuario actualmente operativo ejecuta FastAPI, MySQL 8.4 con volumen
persistente, Mosquitto y el simulador mediante Docker Compose. Tailscale Serve termina HTTPS y
permite llegar a la aplicación únicamente desde dispositivos autorizados en el tailnet; no es
un servicio abierto a Internet. La API y MySQL no publican puertos en interfaces externas.
La opción separada con Caddy permite preparar un futuro acceso público, pero requiere VM,
DNS y reglas de red que no forman parte del despliegue actual. Consulta la
[guía operativa de Tailscale](../src/api_fastapi/README.md#compartir-de-forma-privada-con-tailscale).
La ruta C++ escribe directamente en MySQL y puede utilizarse sin iniciar Docker ni Mosquitto.

## Tecnologías y responsabilidades

| Pieza | Qué es y qué hace | Qué no hace |
|---|---|---|
| C++17 (`src/cpp_ingestion`) | Productores simulados, `std::thread`, cola bloqueante, pool de consumidores y escritura transaccional a MySQL mediante el conector C de MariaDB compatible con MySQL. | No se conecta al broker MQTT ni pasa por FastAPI para guardar la lectura. |
| Python + FastAPI (`src/api_fastapi/app`) | Implementa rutas REST, ingesta MQTT opcional, consultas y WebSocket. | FastAPI no es el servidor de procesos: Uvicorn inicia y mantiene la aplicación HTTP. |
| Uvicorn | Servidor ASGI que ejecuta FastAPI; localmente escucha en `127.0.0.1:8000` y en el contenedor de despliegue en la red interna. | No almacena datos ni crea MySQL. |
| MySQL 8 / InnoDB | Servidor y motor relacional que persisten sensores, lecturas, umbrales y alertas. | En el desarrollo local puede ejecutarse por separado; en el despliegue multiusuario actual Compose lo ejecuta en una red privada y persiste sus datos en volumen. |
| MQTT / Mosquitto | MQTT es el protocolo publish/subscribe. Mosquitto es el broker que recibe publicaciones del simulador o dispositivo y las entrega al suscriptor MQTT de la API. | El broker transporta mensajes; no es la base de datos ni evalúa los umbrales del sistema. |
| Docker / Compose | Ejecuta los servicios de la aplicación y MySQL persistente. El perfil local limita la API y MQTT a localhost; el perfil multiusuario usa cookies seguras y host permitido para Tailscale. | El despliegue actual no expone MySQL ni la API a Internet. Caddy es opcional para un futuro servicio público. |
| HTML / CSS / JavaScript | Dashboard sin framework ni build: FastAPI sirve los archivos; REST carga estado/historial y WebSocket actualiza estado y alertas. | No necesita Node.js ni es un servicio separado. |

**Rutas de datos:** C++ → cola concurrente → consumidores → MySQL; o publicador MQTT →
Mosquitto → ingestor MQTT de FastAPI → MySQL. En ambas rutas, FastAPI consulta MySQL y entrega
el estado al dashboard por WebSocket/REST. Son lecturas sintéticas si se ejecuta un simulador;
los sensores físicos y su calibración no forman parte del prototipo.

## Modelo OSI aplicado al proyecto

El modelo OSI sirve aquí para ubicar qué ocurre en cada nivel de comunicación; no significa
que el repositorio implemente siete capas propias. Las capas 1–4 dependen principalmente del
sistema operativo, Docker, las interfaces de red y Tailscale. Las capas 5–7 describen funciones
de sesión, representación de datos y protocolos que utilizan las aplicaciones. En una
implementación real, varios protocolos abarcan más de una capa, así que esta correspondencia es
didáctica, no una separación estricta del código.

| Capa OSI | Función general | Cómo aparece en este proyecto |
|---|---|---|
| **7. Aplicación** | Protocolos y operaciones que usan directamente los programas. | MQTT 3.1.1 transporta publicaciones con topic `monitoreo/lecturas/{sensor_id}`; FastAPI ofrece REST (`/estado-clima`, `/alertas`, `/alertas/historial`, `/salud`) y WebSocket (`/ws/dashboard`); C++ y Python consultan/escriben MySQL mediante conectores. El DNS interno de Docker resuelve nombres de servicio como `api`, `mqtt` y `mysql` a direcciones IP. Aquí se validan lecturas, se consultan umbrales, se guardan transacciones y se prepara el estado del dashboard. |
| **6. Presentación** | Formato, codificación y transformación de la información. | Las lecturas y snapshots se representan como JSON UTF-8. El contrato MQTT define nombres, tipos y rangos de los campos; los timestamps ISO 8601 con zona horaria se convierten a UTC al entrar por MQTT. FastAPI serializa las respuestas JSON y el navegador las decodifica. TLS cifra la conexión privada HTTPS, aunque su asignación exacta a una capa OSI varía según el modelo de referencia. |
| **5. Sesión** | Inicio, mantenimiento y cierre de intercambios entre pares. | La conexión WebSocket permanece abierta mientras el navegador y FastAPI intercambian snapshots y latidos `ping`/`pong`; MQTT mantiene una conexión entre publicador, broker y suscriptor. Cuando está habilitado el login, la API además conserva una sesión de usuario firmada en cookie y aplica su expiración. Son funciones de las bibliotecas y de la aplicación, no una implementación independiente de una “capa 5”. |
| **4. Transporte** | Comunicación extremo a extremo y multiplexación por puertos. | TCP lleva HTTP/REST, WebSocket, MQTT y las conexiones de los conectores MySQL. En desarrollo local se usan normalmente API `127.0.0.1:8000`, Mosquitto `127.0.0.1:1883` y MySQL `:3306`. Dentro de Compose los servicios se comunican por sus nombres y puertos internos (`api:8000`, `mqtt:1883`, `mysql:3306`); MySQL no tiene un puerto publicado al host en el compose principal. QoS 1 es una garantía de entrega de MQTT en capa de aplicación, no una propiedad de TCP. |
| **3. Red** | Direccionamiento lógico y encaminamiento de paquetes IP. | En local, `127.0.0.1` identifica servicios accesibles desde la misma computadora. Compose crea una red privada y encamina paquetes IP entre contenedores; la resolución de nombres de servicio es DNS y corresponde a la capa de aplicación. Para el acceso remoto privado, los dispositivos autorizados usan las direcciones/rutas del tailnet Tailscale; Serve acepta HTTPS del tailnet y lo reenvía al puerto local de FastAPI. No se publica el servicio en Internet mediante esta ruta. |
| **2. Enlace de datos** | Entrega de tramas dentro de un enlace local. | Ethernet, Wi-Fi y las interfaces virtuales/puentes de Docker transportan tramas entre equipos o contenedores. El sistema operativo y la plataforma de virtualización gestionan direcciones MAC, tramas y puenteo; la lógica Python/C++ del proyecto no los procesa directamente. Tailscale también crea una interfaz de red virtual, pero el proyecto no implementa sus mecanismos de enlace. |
| **1. Física** | Señales y medio físico que conectan los dispositivos. | En una ejecución real, la computadora anfitriona utiliza su tarjeta Ethernet o Wi-Fi y el medio físico disponible; el tráfico puede continuar por la infraestructura de red hacia otros dispositivos autorizados. No se conectan sensores físicos en la demostración: los simuladores generan lecturas dentro de software. Esta capa y el hardware quedan fuera del código del proyecto. |

### Recorrido de los datos a través de las capas

**Entrada MQTT:** el publicador forma una lectura JSON y la envía a Mosquitto con MQTT (7);
el cliente mantiene la sesión/conexión (5) y serializa JSON como bytes UTF-8 (6); TCP entrega
los bytes a los puertos del broker y de la API (4); IP los enruta entre la máquina o los
contenedores (3); las interfaces y el enlace local transmiten las tramas (2), usando el medio
disponible (1). Mosquitto entrega el mensaje al suscriptor FastAPI, que valida topic,
identidad, valores y timestamp, persiste lectura/alerta en una transacción MySQL y envía el ACK
después del commit.

**Ruta C++:** comienza dentro del proceso y no usa MQTT ni HTTP para ingerir. Los productores
coordinan las lecturas con la cola y el pool de hilos; `DatabaseManager` abre su propia conexión
al servidor MySQL usando el conector C de MariaDB compatible. Esa conexión sí atraviesa las
capas de red/transporte disponibles en el entorno, y lleva el protocolo MySQL/SQL en aplicación
(7), pero no pasa por la API ni por el broker.

**Consulta y visualización:** el navegador carga la página y realiza peticiones REST; luego
mantiene WebSocket con FastAPI. Son protocolos de aplicación sobre TCP/IP. FastAPI consulta
MySQL por una conexión separada y comparte snapshots JSON por WebSocket; si este canal se pierde,
el navegador recurre temporalmente a REST mientras intenta reconectar. En el acceso privado,
Tailscale Serve añade el extremo HTTPS/TLS delante de FastAPI. Así, cada tramo tiene su propia
conexión: MQTT no se “convierte” en WebSocket, y WebSocket no transporta la escritura MQTT ni
la persistencia SQL.

**Qué no debe atribuirse a OSI:** los hilos, mutex, cola concurrente y transacciones ACID son
mecanismos de concurrencia y persistencia de la aplicación/base de datos, no capas OSI. Docker
Compose organiza procesos y redes virtuales; tampoco reemplaza el modelo OSI. La aplicación
define y usa protocolos de las capas superiores, mientras que sistema operativo y servicios de
infraestructura implementan la mayor parte del transporte físico y de red.

Cada **sensor simulado** es atendido por un hilo productor
(`SensorHiloProductor`) que nunca escribe directamente en la base de datos ni en un
acumulador compartido: en su lugar empaqueta cada lectura como un objeto `MetricaSensor`
(`sensor_id`, `pm2.5`, `co2`, `tmp`, `timestamp`) y lo entrega a la **cola concurrente**, el
único recurso compartido entre productores y consumidores. La cola protege su buffer interno
con un `std::mutex` y usa dos `std::condition_variable` (una para avisar a los consumidores
que hay datos nuevos, otra para avisar a los productores cuando hay espacio libre), evitando
tanto la condición de carrera descrita en la sección 3.1 del documento de justificación como el
desperdicio de ciclos de CPU por *busy-waiting*.

Del otro lado, un **pool de hilos consumidores** (`ThreadPoolConsumidor`) extrae métricas de la
cola de forma segura, acumula estadísticas por sensor durante el proceso y evalúa si algún
valor puntual supera los umbrales de lectura configurados en `src/database/schema.sql` (tabla
`umbrales`). La API calcula los promedios móviles de 8 h y 24 h por separado y los compara con
sus propios límites. Son promedios aritméticos de todas las filas de todos los sensores dentro
de ventanas móviles; cada fila pesa igual, aunque los sensores publiquen con frecuencias
distintas. La lectura más reciente del estado también es global, mientras que `sensores_activos`
cuenta sensores marcados `activo = 1` en el catálogo, no conectividad reciente. Estos indicadores
no verifican cobertura de muestreo ni equivalen a una evaluación de cumplimiento normativo.
El ingestor MQTT normaliza timestamps con zona horaria a UTC y rechaza fechas futuras. Las
consultas también limitan resultados a `UTC_TIMESTAMP()` para excluir filas futuras, incluso si
se insertaron por la ruta C++ o directamente en MySQL. No se rechazan lecturas antiguas, por lo
que la última fila puede ser obsoleta si no hay una reciente; los relojes de publicadores, API y
MySQL deben estar sincronizados.
Las alertas persistidas actuales son puntuales; se genera como máximo una por lectura. Los
límites tienen las fuentes y reservas descritas en el esquema; no todos aplican a lecturas puntuales. Aquí ocurre
el **procesamiento paralelo**: cada trabajador procesa un dato de forma independiente y solo
se sincroniza con el resto al leer/escribir el acumulador compartido de agregados, protegido
con mutex.

Ambas rutas persisten la lectura y, si corresponde, su alerta asociada dentro de una transacción
ACID. En C++, `DatabaseManager` ejecuta esa transacción; el `INSERT IGNORE` que registra un sensor
ocurre antes y puede persistir aunque falle la lectura. En la ruta MQTT, `persistir_lectura_mqtt()`
incluye el registro del sensor en la transacción y el suscriptor confirma el mensaje después del
commit. En C++, el mutex serializa el uso de la conexión compartida y la restricción
`UNIQUE KEY uq_sensor_momento` evita duplicar la misma lectura.

Finalmente, la aplicación FastAPI expone endpoints REST de consulta, ingesta MQTT y un endpoint
WebSocket (`/ws/dashboard`) que difunde snapshots basados en MySQL a los navegadores. El
simulador MQTT facilita validar el protocolo sin hardware; un dispositivo real debe publicar
el formato documentado y requiere calibración. La ubicación del panel se configura con
`CIUDAD_NOMBRE`; el prototipo no envía notificaciones a autoridades.

## Dónde ocurre cada preocupación

| Preocupación | Componente | Mecanismo |
|---|---|---|
| Concurrencia (ingesta) | `SensorHiloProductor` → `ColaConcurrente` | hilos productores + mutex/condition_variable |
| Concurrencia (procesamiento) | `ThreadPoolConsumidor` | pool de hilos + mutex sobre el acumulador de agregados |
| Persistencia | `DatabaseManager` (C++) / `persistir_lectura_mqtt()` (FastAPI) → MySQL | transacción para lectura y alerta asociada |
| Entrada de red | `IngestorMQTT` → MySQL | suscripción MQTT QoS 1, validación, commit antes del ACK |
| Actualizaciones del dashboard | `HubDashboard` → `WS /ws/dashboard` | canal persistente; snapshot JSON compartido de estado y alertas cada ~2 s, `ping`/`pong` |

## Estado de implementación por sprint

Ver [docs/cronograma/cronograma.xlsx](cronograma/cronograma.xlsx) para el detalle semana a
semana. Resumen rápido (actualizado tras conectar el flujo extremo a extremo de verdad):

- **Sprint 1 (semanas 1-2):** JSON de métricas, UML, simuladores IoT y núcleo concurrente
  (`src/cpp_ingestion/`) — hecho.
- **Sprint 2 (semanas 3-4):** esquema de base de datos y persistencia transaccional
  (`src/database/`) — hecho; `DatabaseManager` ya inserta lecturas y alertas reales en MySQL
  con transacciones `START TRANSACTION`/`COMMIT`/`ROLLBACK` (adelantado desde la Semana 4).
- **Sprint 3 (semanas 5-6):** API REST (FastAPI) consultando MySQL (`src/api_fastapi/`) y
  dashboard (`src/dashboard/`) — demo funcional; la API incluye suscriptor MQTT opcional,
  consulta histórica y WebSocket para los clientes.
- **Sprint 4 (semanas 7-8):** dashboard, pruebas concurrentes/de persistencia, manual y guion de
  demostración — código/documentación entregados. Las pruebas que requieren MySQL se ejecutan
  con credenciales autorizadas y su resultado debe quedar registrado.

### Revalidación funcional del 25 de noviembre de 2026

La API pasó 27/27 pruebas con Mosquitto real; la prueba de configuración SQL pasó 1/1 y las
dos pruebas C++ pasaron. Compose validó su configuración. Tras reiniciar la instancia local,
FastAPI informó MySQL y MQTT conectados y el dashboard mostró la fecha de CDMX correctamente.
El [informe de pruebas](informe_pruebas.md) detalla comandos, resultados históricos y límites
de la evidencia.

### Cómo correr el flujo completo

Ver el [manual de usuario](manual_usuario.md) y la sección "Cómo correr la demo de extremo a
extremo" del [README](../README.md): el núcleo C++ o el simulador MQTT insertan lecturas en
MySQL mientras FastAPI comparte snapshots al dashboard por WebSocket.
