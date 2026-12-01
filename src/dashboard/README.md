# Dashboard web (`src/dashboard`)

Interfaz visual del proyecto: tarjeta ambiental, observaciones por hora y panel de alertas,
con datos de MySQL consultados por API. Las fuentes admitidas son simulación C++ o MQTT.
Replica el mockup de referencia acordado por el equipo. Corresponde al
componente "Dashboard" del diagrama de arquitectura
([docs/arquitectura.md](../../docs/arquitectura.md)) y adelanta el Sprint 4 (Semana 7).

## Cómo verlo

Se sirve automáticamente junto con la API (no es necesario un servidor aparte):

```powershell
Set-Location src\api_fastapi
..\..\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

En Linux/macOS, con el entorno virtual activado:

```bash
cd src/api_fastapi
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Abre `http://127.0.0.1:8000/dashboard/` en el navegador.

Antes de iniciar Uvicorn, configura en esa misma terminal las variables `MYSQL_HOST`,
`MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD` y `MYSQL_DATABASE` que correspondan a tu MySQL.
PowerShell no las comparte automáticamente con otras terminales. Si Uvicorn ya está activo
en una terminal sin esas variables, detenlo con `Ctrl+C` y reinícialo en la terminal configurada.

El acceso local de desarrollo no requiere iniciar sesión por defecto. El despliegue multiusuario
actual ejecuta FastAPI y MySQL persistente con autenticación individual; Tailscale Serve entrega
HTTPS únicamente a dispositivos autorizados en el tailnet. No requiere dominio público ni hace
el dashboard accesible a cualquier persona en Internet. Consulta la
[guía de acceso privado](../api_fastapi/README.md#compartir-de-forma-privada-con-tailscale).

## Cómo funciona

- HTML/CSS/JS plano (sin frameworks ni build step) para que cualquiera del equipo lo pueda
  editar sin instalar nada extra.
- El dashboard no es una aplicación o contenedor independiente: FastAPI sirve estos archivos
  estáticos en `/dashboard/`. No requiere Node.js. MySQL debe estar disponible para que la API
  obtenga los datos. Para la demo local Docker es opcional, salvo que se use MQTT con Mosquitto;
  para el despliegue multiusuario actual, Compose ejecuta FastAPI y MySQL persistente; Tailscale
  proporciona el acceso privado HTTPS. Caddy se reserva para un despliegue público futuro.
- Al abrir el dashboard, `app.js` carga el estado inicial y las alertas mediante REST, y se
  conecta a `WS /ws/dashboard`. WebSocket mantiene abierto el canal navegador–API: envía al
  cliente un snapshot JSON inicial y la API comparte una consulta MySQL para difundir el estado
  y las alertas aproximadamente cada 2 s a los clientes conectados. El cliente manda `ping`
  cada 20 s y recibe `pong`. WebSocket solo comunica actualizaciones del dashboard; no recibe
  los mensajes MQTT ni escribe lecturas en MySQL. Si el canal se desconecta, REST consulta cada
  cinco segundos mientras el cliente intenta reconectar. El historial se solicita por
  `/alertas/historial`.
- “Alertas activas” significa alertas que aún no se marcaron como atendidas; son eventos
  puntuales guardados, no una predicción ni una evaluación continua. El panel muestra hasta
  20 recientes y permite consultar hasta 100 del historial.
- Los colores de los puntos (verde/amarillo/rojo) se calculan a partir de los campos
  `*_nivel` que ya vienen en la respuesta de la API (`normal` | `advertencia` | `critico`),
  el mismo vocabulario que usa `ThreadPoolConsumidor::evaluarUmbrales` en el núcleo
  concurrente de C++.
- La tabla de las últimas 24 h muestra por fila una hora con lecturas, el promedio de PM2.5
  (`µg/m³`), su clasificación y la temperatura promedio (`°C`). El color solo corresponde a
  la clasificación de PM2.5, basada en los límites puntuales provisionales del prototipo; las
  horas se presentan en UTC.
- La fecha del encabezado se deriva del timestamp ISO `actualizado` y se presenta en la zona
  IANA `America/Mexico_City`, independientemente de la zona local del navegador.
- En pantallas estrechas, la tabla se transforma en filas tipo ficha con el nombre de cada
  dato visible, para conservar legibles sus valores y unidades.
- La tarjeta de alertas activas se mantiene como un panel independiente junto a la tarjeta
  ambiental. Su lista tiene desplazamiento propio cuando hay muchas alertas; el enlace permite
  cambiar entre alertas activas (hasta 20 recientes) y el historial (hasta 100 recientes).
  En pantallas estrechas, las tarjetas se apilan y la lista conserva su desplazamiento dentro
  del borde.

### Relación del dashboard con OSI

El dashboard usa **capa 7** al pedir recursos por HTTP/REST y al actualizarse por WebSocket.
WebSocket conserva un canal abierto (función de sesión descrita conceptualmente en **capa 5**);
las respuestas se representan en JSON y las fechas se presentan en la zona horaria indicada
(**capa 6**). Ambos protocolos viajan sobre TCP (**capa 4**) e IP (**capa 3**). Ethernet,
Wi-Fi, los puentes virtuales de Docker y el medio físico (**capas 1–2**) los proporcionan el
sistema operativo y la infraestructura. El dashboard no habla directamente con MQTT ni con
MySQL. Consulta el [mapa OSI completo](../../docs/arquitectura.md#modelo-osi-aplicado-al-proyecto).

## Alcance y límites

- El rótulo de ciudad se configura con `CIUDAD_NOMBRE`; el esquema actual no asocia una
  ubicación a cada sensor.
- La temperatura presentada es la lectura más reciente almacenada, no un pronóstico
  meteorológico. La etiqueta «Fuente» identifica el sensor de esa última lectura; con el
  simulador, los valores son sintéticos y no provienen de hardware físico. El origen de los
  mensajes puede ser el simulador o un publicador MQTT configurado.
- Los valores actuales proceden de la última fila global, no de una selección o promedio entre
  sensores. Los promedios móviles y la tabla horaria agregan las filas disponibles de todos los
  sensores.

En la verificación del 25-nov-2026 se comprobó el cruce de medianoche: un timestamp del
26-nov en UTC se muestra como 25-nov en CDMX; las horas del historial siguen siendo UTC. La
última revalidación completa está en el
[informe de pruebas](../../docs/informe_pruebas.md).
