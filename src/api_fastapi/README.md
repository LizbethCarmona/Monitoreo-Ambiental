# API REST (`api_fastapi`)

La API implementada en `app.main` consulta en MySQL las lecturas que ingresan por el núcleo C++
o por MQTT (`src/database/schema.sql`). El UML la representa como `APIServiceFastAPI` por
claridad; en el código real son manejadores de ruta a nivel de módulo. La base de datos y las
consultas son reales; las lecturas de los simuladores no son mediciones físicas ni provienen
de un servicio meteorológico.

Si es la primera vez que ejecutas el proyecto, sigue el
[manual de usuario desde cero](../../docs/manual_usuario.md). Incluye la instalación de
MySQL Server sin Workbench, la creación inicial de la base de datos y el arranque de la demo
en Windows.

## Variables de entorno (conexión a MySQL)

Las mismas que usa `src/database/carga_concurrente.py` y el núcleo en C++:

```powershell
$env:MYSQL_HOST = "127.0.0.1"        # opcional, por defecto 127.0.0.1
$env:MYSQL_PORT = "3306"             # opcional, por defecto 3306
$env:MYSQL_USER = "monitoreo_app"    # recomendado: cuenta de aplicación con permisos mínimos
$clave = Read-Host "Contraseña MySQL" -AsSecureString
$env:MYSQL_PASSWORD = [System.Net.NetworkCredential]::new("", $clave).Password
$env:MYSQL_DATABASE = "monitoreo_ambiental"  # opcional
```

La base debe estar creada antes de iniciar el servicio, y la cuenta configurada requiere
permisos `SELECT` e `INSERT` sobre ese esquema. Usa una cuenta administradora únicamente para
crear el esquema y asignar esos permisos.

En PowerShell, las variables `MYSQL_*` solo están disponibles en la terminal donde se definieron.
Configúralas y ejecuta Uvicorn desde esa misma terminal; si Uvicorn ya se inició en otra, detenlo
con `Ctrl+C` y vuelve a iniciarlo en la terminal configurada. Abrir otra terminal para el
simulador no transfiere allí las variables ni cambia el entorno de la API.

## Cómo correrlo

`app.main` contiene la aplicación FastAPI y sus rutas; `uvicorn` es el servidor ASGI que la
ejecuta y publica localmente. FastAPI sirve también los archivos estáticos del dashboard:
no hay un servidor Node.js separado. `mysql-connector-python` conecta la API a MySQL y
`paho-mqtt` implementa el cliente MQTT opcional. Para la demo local, Docker Compose puede
iniciar solo Mosquitto. El despliegue multiusuario actual ejecuta FastAPI, MySQL 8.4 y Mosquitto
en Compose; MySQL permanece en la red privada y usa un volumen persistente. Tailscale Serve
proporciona HTTPS privado. Caddy es una alternativa no desplegada para acceso público. La ruta
C++ local escribe directamente en la base configurada para su entorno.

Instala el entorno una vez desde la raíz del repositorio:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r src\api_fastapi\requirements.txt
```

Después, desde la raíz, inicia la API en PowerShell:

```powershell
Set-Location src\api_fastapi
..\..\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Luego abre `http://127.0.0.1:8000/docs` para la documentación interactiva (Swagger UI), o
prueba directamente:

- `GET /estado-clima` — implementado por `get_estado_clima()`: última lectura
  global, mínimo/máximo de temperatura del día calendario de Ciudad de México,
  promedios móviles de PM2.5 (24 h) y CO2 (8 h), y agregados observados por hora,
  calculados sobre la tabla `lecturas`. Los
  promedios son `AVG` aritméticos
  de todas las filas de todos los sensores en cada ventana; no están ponderados por tiempo ni
  exigen una cobertura mínima. `sensores_activos` cuenta filas con `activo = 1` en el catálogo,
  no sensores con conectividad reciente. Los timestamps MQTT deben incluir zona horaria, se
  normalizan a UTC y se rechazan si están en el futuro. Las consultas filtran filas posteriores
  a `UTC_TIMESTAMP()`, incluso si se insertaron por otra ruta. No se rechazan timestamps antiguos,
  por lo que la última lectura puede ser obsoleta si no hay una reciente. El historial horario
  incluye promedios separados de PM2.5 y temperatura, clasificación PM2.5 y fecha/hora UTC;
  contiene solo horas con lecturas
  dentro de las últimas 24 h. La fecha del encabezado se presenta en la zona `America/Mexico_City`;
  timestamps y horas del historial permanecen en UTC.
- `GET /alertas` — implementado por `get_alertas()`: lee la tabla `alertas`
  (`WHERE atendida = 0`), devuelve el total de alertas no atendidas y una lista de hasta 20
  recientes. “Activa” aquí significa no marcada como atendida; no es un detector continuo de
  condiciones actuales.
- `GET /alertas/historial?limite=N` — devuelve el total y las alertas recientes, atendidas o no.
  `limite` es 100 por defecto y acepta valores de 1 a 500; el dashboard solicita 100.
- `GET /salud` — valida MySQL y muestra el estado/conteos de MQTT sin exponer credenciales.
- `WS /ws/dashboard` — abre una conexión persistente entre el navegador y FastAPI. Al conectarse,
  envía un snapshot JSON de estado y alertas; después el hub comparte una consulta y difunde
  las nuevas instantáneas a todos los clientes aproximadamente cada 2 s. El cliente envía
  `ping` y recibe `pong` como latido. Este canal solo entrega datos al dashboard: no recibe
  publicaciones MQTT ni guarda en MySQL.
- `http://127.0.0.1:8000/dashboard/` — dashboard web (ver [src/dashboard/](../dashboard)),
  que recibe actualizaciones por WebSocket; usa REST para la carga inicial, el historial y
  consultas temporales si WebSocket se desconecta y está reconectando.

### Capas OSI que usa la API

- **Capa 7 (aplicación):** FastAPI implementa HTTP/REST y el upgrade a WebSocket; el cliente
  Paho implementa MQTT 3.1.1; `mysql-connector-python` usa el protocolo cliente-servidor MySQL.
  Aquí se validan topics/payloads, se ejecutan consultas y se gestionan ACK y transacciones.
- **Capa 6 (presentación):** el payload MQTT y las respuestas REST/WebSocket son JSON UTF-8;
  las fechas con zona se normalizan a UTC. Tailscale Serve proporciona HTTPS/TLS al acceder
  de forma privada; la ubicación exacta de TLS en OSI depende del esquema didáctico usado.
- **Capa 5 (sesión):** se mantiene el ciclo de vida de WebSocket y del cliente MQTT. Con login
  habilitado, una cookie de sesión firmada identifica al usuario; esto no crea una capa OSI
  independiente en el código.
- **Capa 4 (transporte):** TCP transporta HTTP/WebSocket hacia la API, MQTT hacia el broker y
  MySQL hacia su servidor. En local los puertos usuales son 8000, 1883 y 3306; Compose usa los
  puertos internos y no publica MySQL al host. QoS 1 pertenece a MQTT, no a TCP.

La API no implementa capas físicas, de enlace o encaminamiento IP: las proporcionan Windows o
Linux, Docker y, en el acceso remoto, Tailscale. El flujo y el mapeo completo de las siete capas
están en [la arquitectura OSI del proyecto](../../docs/arquitectura.md#modelo-osi-aplicado-al-proyecto).

### Ejecutar localmente la demo multiusuario completa

Este perfil inicia MySQL en un volumen persistente, la API protegida por login y un simulador
MQTT con datos sintéticos. Publica la interfaz solo en `127.0.0.1`; no la hace accesible desde otros equipos. El acceso
privado entre dispositivos se habilita mediante la sección de Tailscale a continuación;
Caddy se reserva para una futura publicación pública.

Guarda una copia de `.env.example` fuera de la carpeta sincronizada del proyecto:

```powershell
New-Item -ItemType Directory -Force "$env:LOCALAPPDATA\Monitoreo-Ambiental"
Copy-Item src\api_fastapi\.env.example "$env:LOCALAPPDATA\Monitoreo-Ambiental\demo.env"
```

En `demo.env`, establece `DASHBOARD_DOMAIN=localhost`, genera secretos distintos para
`DASHBOARD_SESSION_SECRET`, `MYSQL_ROOT_PASSWORD` y `MYSQL_PASSWORD`, y reemplaza
`DASHBOARD_USERS` con las cuentas personales que vayas a utilizar. Para cada cuenta, genera una
línea `usuario:hash` de manera interactiva, sin guardar la contraseña en el historial:

```powershell
Set-Location src\api_fastapi
py create_user_hash.py sebas
```

Pega la salida en `DASHBOARD_USERS`; agrega más cuentas separando sus líneas con `;`. No
compartas una misma cuenta entre integrantes. Desde la raíz del repositorio, inicia los servicios:

```powershell
docker compose -f src\api_fastapi\compose.yaml -f src\api_fastapi\compose.local.yaml `
  --env-file "$env:LOCALAPPDATA\Monitoreo-Ambiental\demo.env" --profile demo up -d --build
```

Abre `http://localhost:8000/dashboard/`. Para inspeccionar o detener los servicios, utiliza los
mismos argumentos de Compose y ejecuta `ps`, `logs -f api mysql simulador` o `down`. `down`
conserva los datos de MySQL; evita `down -v` salvo que quieras borrarlos.

### Compartir de forma privada con Tailscale

Tailscale Serve publica el dashboard solo a los dispositivos autorizados en tu tailnet y ofrece
HTTPS. No uses Funnel: Funnel haría el servicio público para cualquier persona. Esta opción no
requiere una VM ni un dominio comprado, pero todos los equipos deben instalar Tailscale, iniciar
sesión en el tailnet autorizado y tu computadora debe permanecer encendida, en línea y con Docker.

El endpoint se forma como `https://<TAILNET_HOSTNAME>/dashboard/`, con el nombre MagicDNS
completo del equipo configurado en el archivo privado `demo.env`. Después de habilitar HTTPS
en la consola Tailscale, desde la raíz aplica la
configuración de Compose:

```powershell
docker compose -f src\api_fastapi\compose.yaml -f src\api_fastapi\compose.local.yaml `
  -f src\api_fastapi\compose.tailnet.yaml `
  --env-file "$env:LOCALAPPDATA\Monitoreo-Ambiental\demo.env" --profile demo up -d api simulador
```

Inicia Serve en PowerShell:

```powershell
& "C:\Program Files\Tailscale\tailscale.exe" serve --bg 8000
```

Comparte la URL indicada por Tailscale solo con integrantes autorizados en tu tailnet. En la
consola de Tailscale, invita a cada integrante con su correo desde
[Users](https://login.tailscale.com/admin/users); cada persona instala Tailscale en su equipo y
se conecta con su propia cuenta. Luego cada una inicia sesión también en la aplicación con su
usuario individual. El plan Personal de Tailscale incluye hasta seis usuarios según su
[página de precios](https://tailscale.com/pricing). Para cerrar el acceso remoto, ejecuta
`tailscale serve reset`; la demo seguirá disponible en `http://localhost:8000/dashboard/` en
esta computadora.

## Ingesta por MQTT

La API incluye un suscriptor MQTT 3.1.1. Al recibir un mensaje QoS 1, valida el topic, la
identidad, las tres métricas y un timestamp ISO-8601 con zona horaria; guarda lectura y alerta
puntual en una transacción MySQL; y confirma el mensaje MQTT solamente después del commit.
Un fallo transitorio de MySQL deja el mensaje sin ACK para permitir su reentrega por el broker.
Cada proceso API que se conecte al mismo broker debe usar un `MQTT_CLIENT_ID` distinto, pues
Mosquitto desconecta la sesión anterior si otro cliente usa su mismo identificador. Compose
asigna `monitoreo-api-compose` por defecto; si ejecutas otra instancia local al mismo tiempo,
define `$env:MQTT_CLIENT_ID = "monitoreo-api-local"` antes de iniciar Uvicorn.

1. Inicia un broker solo de desarrollo en localhost desde `src/api_fastapi`:

   ```powershell
   docker compose -f compose.mqtt.yaml up -d
   ```

   Este broker de demostración permite mensajes anónimos y debe exponerse únicamente a la
   máquina local. En Windows se requiere Docker Desktop en ejecución con WSL instalado. Para
   una red real, configura un broker administrado con autenticación y TLS.
2. Define `$env:MQTT_ENABLED = "true"` y, si hacen falta, `MQTT_HOST`, `MQTT_PORT` y
   `MQTT_TOPIC` (`monitoreo/lecturas/+` por defecto). Para credenciales seguras usa
   `MQTT_USERNAME`, `MQTT_PASSWORD` y `MQTT_TLS_ENABLED=true`.
3. Inicia la API; comprueba `"mqtt.estado": "conectado"` en `/salud`.
4. Publica una lectura de prueba:

   ```powershell
   ..\..\.venv\Scripts\python.exe -m app.simulador_mqtt --sensores 3 --intervalo 2
   ```

Cada topic tiene la forma `monitoreo/lecturas/{sensor_id}` y transporta un objeto JSON con una
sola lectura, conforme a [docs/metricas_schema.json](../../docs/metricas_schema.json). El
`sensor_id` del JSON debe coincidir con el topic. La API valida los rangos numéricos y la fecha,
normaliza el timestamp a UTC y rechaza fechas futuras; los campos adicionales se ignoran. El
reporte PDF de métricas conserva la propuesta inicial por lotes, no el contrato MQTT actual.
El publicador es un simulador de prueba, no un sensor físico.
El simulador incluido fecha las lecturas 2 segundos antes para absorber desfases pequeños
entre el reloj del host y el de Docker; los publicadores reales deben sincronizar sus relojes,
porque la API rechaza timestamps futuros.
Para apagar el simulador, pulsa `Ctrl+C` en su terminal. Para apagar el broker de desarrollo,
ejecuta `docker compose -f compose.mqtt.yaml down` desde esta carpeta.

## Para ver datos cambiando en vivo

La API por sí sola solo lee lo que ya haya en la base de datos. Para ver el dashboard
actualizarse con valores nuevos, usa el simulador MQTT anterior o corre en paralelo el núcleo
concurrente C++ (`make run-continuo`). Ambos publican lecturas simuladas que el dashboard
recibe por WebSocket. MQTT es el canal para sensores conectados a un broker compatible.

## Pruebas automatizadas

Instala las dependencias de desarrollo una vez desde la raíz del repositorio:

```powershell
.\.venv\Scripts\python.exe -m pip install -r src\api_fastapi\requirements-dev.txt
```

Después ejecuta la suite desde `src\api_fastapi`. Para incluir la prueba contra un broker
Mosquitto real, inicia antes `docker compose -f compose.mqtt.yaml up -d` y define
`$env:MQTT_TEST_BROKER = "127.0.0.1"`:

```powershell
Set-Location src\api_fastapi
..\..\.venv\Scripts\python.exe -m unittest discover -s tests -p "test_*.py" -v
```

Revalidación final del 25-nov-2026: 27/27 pruebas pasaron con Mosquitto real, incluyendo
autenticación, API, WebSocket, MQTT, normalización UTC/CDMX y rechazo de timestamps futuros.
Si no defines `MQTT_TEST_BROKER`, la prueba de integración con el broker real se omite.
Consulta el [informe de pruebas](../../docs/informe_pruebas.md) para el alcance completo.

## Nota técnica: `use_pure=True`

`db.py` fuerza la implementación pura en Python del conector (`use_pure=True`) en vez de su
extensión en C. Se detectó que la extensión en C puede crashear (access violation) en
Windows cuando uvicorn atiende varias peticiones concurrentes en hilos distintos del pool;
la versión pura es mas lenta pero segura para este caso de uso (pocas peticiones por
segundo).

## Alcance de las alertas y los datos

Las alertas puntuales se generan en cada lectura usando los límites aplicables a `lectura`;
como máximo se persiste una alerta por lectura. La API presenta promedios móviles de 8 h y 24 h
con sus propios límites y no los compara con umbrales instantáneos. El esquema conserva
únicamente alertas puntuales; límites de promedios se muestran como métricas de referencia, no
como eventos disparados. El promedio móvil de PM2.5 no equivale al promedio diario de NOM-025:
no usa el periodo de 00:00 a 24:00, no valida el mínimo de 18 concentraciones horarias y no
calcula el percentil 99 ni el promedio anual requeridos. El promedio de CO2 tampoco verifica
exposición laboral ni pondera la duración de cada muestra. Por tanto, estos indicadores no
demuestran cumplimiento normativo. Valores por lectura de PM2.5 y temperatura del aire son
aproximaciones/provisionales. La ubicación de la interfaz es fija hasta que los sensores
aporten ubicación. Sincroniza los relojes del publicador, API y MySQL; además, las lecturas
antiguas pueden almacenarse y la última lectura mostrada podría no ser reciente.

## Alternativa futura: despliegue multiusuario en Internet

Esta ruta es una alternativa futura y distinta al acceso privado actual por Tailscale. El
Compose conserva un servicio Caddy que termina HTTPS, pero **no hay VM, DNS público ni
publicación general configurados**. Para activarla se requiere administrar un servidor
Linux/VM, un nombre DNS que apunte a él, reglas de firewall para TCP 80/443, secretos propios
y una política de copias de seguridad. No abras MySQL (3306), MQTT (1883) ni FastAPI (8000)
directamente a Internet. La base MySQL del Compose usa un volumen persistente; `docker compose
down` lo conserva y `docker compose down -v` lo elimina. Revisa la
[guía oficial de HTTPS automático de Caddy](https://caddyserver.com/docs/automatic-https)
antes de configurar esa arquitectura.
