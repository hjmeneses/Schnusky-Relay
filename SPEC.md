# Schnusky Relay
## Software Requirements & Architecture Specification (SRAS)

| Campo | Valor |
|---|---|
| Versión | 0.1.1 |
| Fecha | 2026-11-30 |
| Estado | Borrador para revisión; no implementado |
| Producto | Schnusky Relay — SchnuskySoft |
| Metodología | Spec-Driven Development (SDD), independiente del agente |
| Lema | Your stream. Your cloud. Your rules. |

### Cambios en 0.1.1

| Área | Cambio |
|---|---|
| Marca | Nombre unificado: **Schnusky Relay** / **SchnuskySoft**; slug `schnusky-relay`. |
| §2.1, §12 | Motor IaC: OpenTofu (MPL-2.0) como propuesta preferente por redistribución; Terraform (BSL) solo con ADR que confirme licencia. |
| §2.1, NFR-SEC-02/08 | FFmpeg empaquetado en el contenedor del Agent; workers con usuario dedicado y `/proc` con `hidepid`. |
| §2.2, FR-04 | Firewall del SO: reglas ACCEPT insertadas al inicio de INPUT, idempotentes y persistentes; RTSP solo TCP. |
| FR-07, §5 | Periodo de gracia ante pérdida breve de entrada (`input.lossGraceSeconds`). |
| FR-03, FR-10, §5, §8, §12 | Recuperación por inactividad de OCI tratada como escenario esperado: estado `RECLAIMED` y AC-21. |

> Esta especificación es la fuente de verdad del MVP. Los requisitos MUST (DEBE) son obligatorios; SHOULD (DEBERÍA) son recomendados; MAY (PUEDE) son opcionales. Los objetivos de rendimiento requieren pruebas, no son mediciones realizadas. Las decisiones de tecnología y licencia propuestas requieren aprobación del mantenedor antes de una versión pública.

## 1. Visión del producto

Un streamer codifica una sola señal audiovisual en OBS Studio y la envía a un relay de su propiedad. El relay recibe esa señal por SRT cifrado y la redistribuye a múltiples plataformas mediante RTMP/RTMPS, sin decodificar y volver a codificar. Schnusky Relay automatiza el despliegue, configuración, monitoreo, recuperación y eliminación de la infraestructura. El usuario conserva sus credenciales y su cuenta cloud.

El producto no es un servicio SaaS de streaming: es software distribuible que administra recursos del usuario. No requiere una cuenta SchnuskySoft, un servidor central, una suscripción ni telemetría externa. El objetivo es reducir la complejidad técnica para una persona que sabe transmitir con OBS pero nunca ha configurado una VM.

### 1.1 Usuarios e historias

- US-01. Como streamer principiante, quiero un asistente que me guíe para crear y conectar mi cuenta OCI, para instalar un relay sin utilizar una terminal Linux.
- US-02. Como streamer, quiero enviar un único stream y seleccionar mis plataformas, para reducir el consumo de mi conexión de subida.
- US-03. Como usuario de una cuenta gratuita, quiero conocer el impacto económico antes de aprovisionar recursos y durante la emisión.
- US-04. Como operador, quiero que el fallo de una plataforma no interrumpa a las demás.
- US-05. Como usuario, quiero añadir, desactivar y modificar destinos, recuperar un servidor perdido y eliminar lo que la aplicación creó.
- US-06. Como desarrollador, quiero ejecutar el relay localmente y probarlo con destinos simulados sin tener una cuenta cloud ni credenciales de plataformas.

### 1.2 Alcance MVP

Incluye Windows 11 x64 como escritorio de referencia, OCI en la región principal, una VM por instalación, un publicador SRT y una ruta de entrada, destinos Twitch/Kick/YouTube/RTMP personalizado, gestión vía túnel SSH, instalación reproducible, estimación y límite de tráfico propio, diagnósticos y recuperación manual guiada. Ubuntu 24.04 LTS como imagen de referencia; 22.04 LTS solo si se valida. Relay en ARM64 y AMD64. UI en español e inglés. CLI no interactiva para CI y usuarios avanzados.

Fuera del MVP: plugin nativo de OBS, descubrimiento mediante OAuth de plataformas, chat agregado, streaming vertical adicional, transcodificación, grabación, vista previa remota, overlays, autenticación multiusuario, balanceo/HA automática, regiones múltiples, AWS/Azure/GCP, cuentas SaaS y aplicación móvil. El despliegue manual sobre Linux genérico se admite para desarrollo; una experiencia GUI para VPS externos se reserva para una fase posterior.

## 2. Arquitectura

```mermaid
flowchart TD
  OBS[OBS: H.264 + AAC] -->|SRT cifrado UDP 8890| MTX[MediaMTX]
  MTX -->|RTSP privado TCP| W1[Worker FFmpeg Twitch]
  MTX -->|RTSP privado TCP| W2[Worker FFmpeg Kick]
  MTX -->|RTSP privado TCP| W3[Worker FFmpeg N]
  W1 --> TW[Twitch]
  W2 --> KI[Kick]
  W3 --> YT[YouTube / RTMP personalizado]
  UI[Manager local] -->|API OCI + Terraform| OCI[Recursos OCI del usuario]
  OCI -. aloja .-> MTX
  UI -->|SSH autenticado + túnel local| AG[Relay Agent]
  AG --> MTX
  AG --> W1
  AG --> W2
  AG --> W3
  AG --> MET[Estado y mediciones persistentes]
```

### 2.1 Componentes y responsabilidades

| Componente | Responsabilidad | Implementación propuesta |
|---|---|---|
| Manager | Asistente, panel, configuración, claves locales, accesibilidad | Tauri 2 + TypeScript/React, backend Rust |
| Deployer | Preflight, plan, apply, inventario, destroy y recuperación | OpenTofu (preferente) u Terraform + OCI Provider + adaptador local |
| Relay Agent | API privada, ciclo de vida, supervisión de procesos, métricas, límite de tráfico | Go, binarios ARM64/AMD64 |
| Media Gateway | Ingesta autenticada/cifrada, distribución interna | MediaMTX |
| Destination Worker | Remultiplexado FLV, envío RTMP(S), reconexión | Un FFmpeg por destino, proceso hijo del Agent dentro de su mismo contenedor |
| CLI | Operaciones equivalentes a GUI, pruebas y automatización | Backend compartido con Manager |

El Deployer invoca un binario IaC de versión fijada sin ejecutar cadenas de comandos proporcionadas por el usuario. En este documento, «Terraform» designa el motor IaC elegido (OpenTofu o Terraform) y su formato de estado/plan. Como el Agent no tiene acceso al socket Docker (NFR-SEC-08), la imagen del Agent incluye el binario FFmpeg validado y los workers son procesos hijos de ese contenedor. El Agent es el único supervisor del ciclo de vida de workers; no se combina con hooks de reinicio de MediaMTX. Obtiene estado de entrada mediante la API privada de la versión fijada de MediaMTX y usa polling acotado; hooks podrán optimizarse después. Las interfaces entre módulos son versionadas y no dependen de OCI, OBS ni una plataforma de destino concreta. No se crea una capa de abstracción de nube con funcionalidad ficticia: solo OCI tiene implementación en el MVP.

### 2.2 Topología y confianza

Una VM, con IP pública, VCN/subred/Internet Gateway/tabla de rutas y NSG dedicados al relay (o recursos compatibles existentes expresamente seleccionados). Docker Compose en Linux; red host como propuesta inicial, porque permite a los servicios privados enlazarse a loopback de forma explícita. Si se cambia a red bridge, se deben probar publicación de puertos y reglas FORWARD/DOCKER-USER. No usar Load Balancer, NAT Gateway, base de datos gestionada ni almacenamiento extra por defecto.

| Puerto/protocolo | Exposición | Función |
|---|---|---|
| 8890/UDP | Internet, con CIDR de origen configurable | SRT caller desde OBS |
| 22/TCP | IP administrativa /32 por defecto | SSH y túnel de administración |
| 8554/TCP | Loopback | RTSP interno |
| 9997/TCP | Loopback, o puerto fijado por versión | API MediaMTX |
| 9998/TCP | Loopback, o puerto fijado por versión | Métricas MediaMTX |
| 8787/TCP | Loopback | API Agent |
| 443/TCP, 1935/TCP | Saliente cuando corresponda | RTMPS/RTMP y actualizaciones |

Los puertos internos no son publicados por Docker. Se deshabilitan HLS, WebRTC, RTMP de entrada, grabación y protocolos no usados. RTSP se limita a transporte TCP (`rtspTransports: [tcp]`) para no abrir puertos UDP RTP/RTCP. La red de OCI y el firewall Linux aplican reglas compatibles sin borrar reglas existentes ni interrumpir SSH. Las imágenes Ubuntu de OCI incluyen reglas iptables que rechazan el tráfico entrante salvo SSH; abrir el puerto en el NSG no basta. El bootstrap inserta las reglas ACCEPT necesarias al inicio de la cadena INPUT, solo si no existen (comprobación previa, p. ej. `iptables -C`), con el mismo CIDR de origen que el NSG, y las persiste con el mecanismo nativo de la imagen (`netfilter-persistent`, `/etc/iptables/rules.v4`) para que sobrevivan al reinicio. Las pruebas externas verifican exposición, no solo la configuración declarada. El puerto de ingesta puede cambiarse; el valor seleccionado debe reflejarse en todas las capas y en la URL generada.

## 3. Requisitos funcionales

### FR-01 — Asistente de primera ejecución

El Manager DEBE mostrar, en este orden: bienvenida y condiciones; creación de cuenta OCI guiada (navegador oficial); conexión de credenciales; selección de compartment y región principal detectada; preflight; plan y confirmación explícita; despliegue con progreso real; destinos; configuración OBS; comprobación. Nunca solicitar contraseña de Oracle ni datos bancarios dentro de la app. Enlace a registro oficial y explicación de que Oracle puede exigir verificación y rechazar el alta. Permitir cancelar y reanudar en un punto seguro. Mostrar errores accionables en español/inglés sin stack traces o secretos por defecto.

### FR-02 — Autenticación OCI

DEBE importar un perfil válido de configuración OCI y soportar una guía para crear y registrar una clave API de un usuario dedicado mediante la consola oficial; la clave privada queda en el equipo. Puede generar localmente el par y mostrar únicamente la clave pública para el registro. Debe validar identidad, región principal y permisos mínimos antes de aprovisionar. No usar credenciales de root/administrador como requisito. Documentar políticas IAM de mínimo privilegio por compartment, incluyendo lecturas a nivel tenancy estrictamente necesarias para región y cuotas. La autenticación de sesión temporal se admite si el proveedor y las pruebas la soportan; expiración produce un flujo de reautenticación, no un error irrecuperable. No cambiar modalidad de facturación ni políticas IAM sin autorización explícita.

### FR-03 — Preflight y modo Free Tier Only

DEBE determinar elegibilidad, cuotas disponibles de cómputo/volúmenes/red, región principal, arquitectura, imagen, IP pública y compatibilidad con los límites vigentes. Distinguir cuota técnica, disponibilidad de host y franquicia comercial: ninguna implica las otras. Si la API no permite determinar un dato comercial, mostrarlo como desconocido y bloquear el aprovisionamiento en modo estricto hasta verificarlo con evidencia suficiente; un aviso aceptado no convierte recursos desconocidos en gratuitos.

El plan debe preferir VM.Standard.A1.Flex de 1 OCPU y 6 GB RAM; permitir VM.Standard.E2.1.Micro solo si resulta elegible, compatible y el benchmark demuestra capacidad para los destinos solicitados. Arrancar con 50 GB de volumen de inicio, sujeto a cuotas vigentes. Ningún recurso de pago se crea automáticamente para resolver falta de capacidad. Probar dominios de disponibilidad elegibles dentro de la región principal con reintentos acotados y backoff. Después, informar falta de capacidad y permitir reintentar manualmente o cancelar. No crear ni mantener cargas artificiales para evitar recuperación por inactividad.

Antes de apply, el Manager DEBE advertir que en cuentas Always Free Oracle puede reclamar instancias inactivas (CPU p95, red y, en A1, memoria por debajo del 20% durante 7 días) y que un relay usado solo durante emisiones probablemente cumplirá ese criterio. La recuperación (FR-10) es un flujo esperado, no excepcional.

DEBE mostrar antes de apply la lista de recursos a crear, reutilizar, modificar y eliminar, estimación comercial con supuestos, cuotas de la cuenta conocidas y elementos no verificables. Solo se aplica el plan previamente validado y confirmado. Cambios del plan o de la política requieren nueva confirmación. El modo estricto es una protección de mejor esfuerzo, no garantía de cero cargos; el usuario recibe este aviso antes de aprobar. Los créditos de prueba no se consideran Always Free. Por defecto no existe una opción de aprovisionamiento de pago en MVP.

### FR-04 — Aprovisionamiento y bootstrap

Terraform crea únicamente recursos necesarios, etiquetados con `managed-by=schnusky-relay` e identificador aleatorio de instalación. El plan se guarda localmente y se valida contra una lista de tipos/propiedades permitidos. No crear duplicados al reejecutar. Guardar estado protegido y diario de operación antes de cambios; una instalación por workspace con bloqueo de operaciones. Tras apply, esperar SSH verificando huella del host mediante mecanismo independiente/autorización del usuario; nunca desactivar host-key checking. Cloud-init solo instala dependencias sin secretos. Bootstrap idempotente configura firewall (según §2.2: inserción al inicio de INPUT, sin duplicados y persistente), Docker, Compose, servicios de arranque y artefactos verificados. Secretos se transfieren después por SSH autenticado. Verificar salud de Agent, puertos y servicios antes de marcar listo. Si falla, conservar inventario e indicar reanudar o rollback de recursos propios. Nunca borrar infraestructura de terceros para resolver un error.

### FR-05 — Ingesta y configuración OBS

DEBE generar un usuario, contraseña y passphrase SRT independientes con aleatoriedad criptográfica, restringidos a una ruta de publicación (por defecto `live`). La ruta no permite sustituir un publicador activo sin autorización. La URL SRT se construye con codificación URI correcta y parámetros compatibles con la versión validada de OBS/FFmpeg/MediaMTX; valor inicial de latencia 300 ms y tamaño de paquete 1316 bytes. Formato conceptual (no contiene credenciales reales):

```text
srt://RELAY_IP:8890?mode=caller&streamid=publish:live:USER:PASS&latency=300000&pkt_size=1316&passphrase=PASSPHRASE&pbkeylen=32
```

En el MVP, el usuario copia la URL en OBS, servicio personalizado, clave separada vacía si procede. Se muestra oculta por defecto, con botón de copia explícito y aviso de que contiene secretos; no se promete que el portapapeles del SO o un plugin externo los protejan. No editar perfiles OBS sin permiso. Cifrado de SRT obligatorio, validar longitud y restricciones de los parámetros según biblioteca. Perfil recomendado: H.264, AAC, CBR, 1080p60, video 6000 kbps, audio 160 kbps, keyframe 2 s, una pista de video y audio; permitir 720p/30 FPS. El usuario ajusta el bitrate según la plataforma más restrictiva. La app detecta codecs/pistas incompatibles antes de iniciar salidas y explica cómo corregir OBS; nunca recodifica silenciosamente. La señal de entrada desconectada no implica emitir material de relleno.

### FR-06 — Destinos

Crear, editar, eliminar, habilitar y deshabilitar destinos. Campos: nombre, tipo, URL base, referencia a clave, habilitado. Twitch, Kick y YouTube tienen presets editables verificados y enlaces a su documentación oficial. Custom RTMP(S) admite una URL proporcionada por el usuario. Preferir RTMPS con validación de certificados; RTMP sin TLS requiere aviso y confirmación explícitos, nunca degradación automática. Validar esquema, host, puerto, ruta y claves; construir argumentos sin shell, bloquear opciones/URLs con esquemas no autorizados. Bloquear destinos locales, link-local, redes privadas, metadata cloud y red de administración; proteger también contra resolución DNS cambiante/redirecciones mediante controles de red efectivos. No permitir que el destino controlado por el usuario acceda a la API de gestión. No incluir claves en el inventario, stdout, stderr, trazas ni exportaciones diagnósticas.

No imponer límite comercial de destinos; el límite operativo se basa en CPU, RAM, red y presupuesto de tráfico, con información explícita cuando no hay capacidad. El perfil de compatibilidad común del MVP usa stream copy H.264/AAC: el mismo contenido y bitrate de origen se reenvía a cada destino, no se promete compatibilidad con todas las plataformas.

### FR-07 — Supervisión de workers

Un proceso FFmpeg por destino activo, usando transporte RTSP TCP local, `-c copy` y muxer FLV; selección explícita de una pista de video y audio. Validar duración/compatibilidad de pista antes de publicar. El Agent DEBE iniciar workers al detectar una entrada válida y detenerlos cuando la entrada se pierde; no esperar indefinidamente por lectura o escritura de red. Ante una pérdida de entrada, el Agent mantiene los destinos en modo de reconexión rápida durante un periodo de gracia configurable (`input.lossGraceSeconds`, valor inicial 15 s): si la entrada vuelve dentro del periodo, relanza los workers de inmediato sin backoff; si no, pasa los destinos a `WAITING_INPUT`. Sin material de relleno (fuera del MVP) el relay no puede mantener abierta la sesión RTMP; cada plataforma decide si un corte termina la emisión, y la documentación DEBE explicarlo. Configurar timeout verificable, watchdog de progreso, cola/memoria acotadas y backoff exponencial con jitter (1 a 60 s, configurable), sin bucles agresivos. Si un destino se estanca o termina, solo se reinicia ese worker. Evitar más de un worker para un destino; detener el proceso y sus hijos con grace period y terminación forzada acotada. Cambios de un destino no reinician los demás ni MediaMTX. Error de clave confirmado suspende el destino hasta modificación explícita. No inferir error de autenticación a partir de mensajes ambiguos. Las configuraciones deben aplicarse atómicamente y conservar la última versión válida.

Estados de entrada: `WAITING`, `LIVE`, `INVALID_MEDIA`, `ERROR`. Estados de destino: `DISABLED`, `WAITING_INPUT`, `CONNECTING`, `SENDING`, `RETRYING`, `ERROR_AUTH`, `ERROR`, `BUDGET_PAUSED`. `SENDING` significa que FFmpeg reporta progreso y envío al endpoint; no equivale a confirmar que el canal es visible al público. La confirmación pública requeriría API autorizada (fuera del MVP).

### FR-08 — Panel de operación

Mostrar estado de entrada y de cada destino, bitrate, resolución/FPS observados cuando disponibles, duración, errores recientes redactados, CPU/RAM, tráfico por sesión y mes, antigüedad de las métricas y estimación de horas restantes. Mostrar estado desconectado/desactualizado sin valores inventados. Permitir copiar URL, rotar credenciales SRT, deshabilitar destinos, detener todas las salidas, reanudar si es seguro, consultar diagnóstico y reparar/recrear el relay. Operar sin mantener abierta la aplicación: el relay y los guardrails se ejecutan en la VM. Mostrar diferencia entre detener salidas y apagar/eliminar la VM.

### FR-09 — Control de tráfico y costos

Mostrar consumo estimado y cuota de egreso confirmada. La referencia documental OCI al 2026-11-30 es 10 TB/mes; se usa base decimal para estimaciones de interfaz, se verifican unidades/ciclo de facturación del proveedor. No se confunde tráfico de entrada SRT con egreso ni se omite tráfico saliente adicional. La cuota de la tenancy puede estar compartida con otros workloads.

Fórmula aproximada: `GB/h = (video_kbps + audio_kbps) × 3600 × N / 8_000_000 × (1 + overhead)` con margen inicial 5%. Ejemplo: 6000+160 kbps, 2 destinos, 4 h/día × 30 días ≈ 698.544 GB con margen. La predicción nunca sustituye contadores reales.

El Agent mide bytes TX de interfaz de salida y, cuando sea posible, contadores por destino. Persistir acumulados, marca de tiempo, mes de facturación, deltas y reinicios; no sumar dos veces contadores de red globales y por worker. Advertencias por defecto al 70% y 85%; pausa automática de salidas al 90% del presupuesto de tráfico asignado al relay, incluso con Manager cerrado. El presupuesto asignado debe ser <= cuota restante conocida menos margen; si no se conoce consumo externo, pedir un límite local conservador y mostrar que no protege la cuenta completa. Para el modo estricto, bloquear emisiones nuevas cuando el estado del contador sea desconocido/corrupto hasta reconciliarlo, y persistir pausa entre reinicios. El usuario puede reducir el límite, nunca ignorar el guardrail silenciosamente. Pausar salidas no elimina otros tipos de cargos ni otros workloads. Opcionalmente consultar datos OCI de uso/costo con permisos de solo lectura; identificar retrasos y falta de granularidad. No automatizar el upgrade a PAYG. Los presupuestos OCI son alertas, no topes de gasto.

### FR-10 — Recuperación y mantenimiento

Detección de VM parada, eliminada, reclamada por inactividad, IP cambiada, falta de SSH y credenciales expiradas. Una instancia reclamada se reporta como `RECLAIMED`, distinta de un fallo, y ofrece recreación en un solo paso a partir del backup local; el objetivo es que el usuario pueda volver a emitir sin repetir el asistente completo. Mantener copia local cifrada de configuración y secretos, exportación cifrada opcional con recuperación mediante contraseña; no se almacenan emisiones. Recreación guiada reutiliza solo recursos expresamente asociados, aplica preflight y plan nuevo y notifica cambios de URL OBS. No prometer capacidad o IP estable; una reserva de IP solo se considera si se verifica elegibilidad. Actualizaciones verifican firma/checksum, fijan versiones/digests, presentan changelog, requieren aprobación si interrumpen transmisión y permiten rollback de versión/configuración. Nunca actualizar automáticamente en mitad de una emisión. Reinicio de VM debe restaurar configuración y guardrails antes de habilitar workers.

### FR-11 — Desinstalación / destroy

Mostrar lista exacta de recursos y consecuencias; confirmación explícita. Usar estado e identificadores de propiedad, no una eliminación por nombre o tags exclusivamente. Terminar workers y destruir recursos creados y registrados por esta instalación (incluido boot volume propio si se autorizó su eliminación). No borrar VCN, subred, compartment, usuarios, claves ni otros recursos preexistentes reutilizados. Verificar recursos residuales y reportar los que no pudieron eliminarse. Si se pierde estado, recuperación inventariada y confirmación individual; jamás destruir por descubrimiento amplio. Conservar opcionalmente backup local cifrado. Advertir que eliminar la app de Windows no elimina la VM.

### FR-12 — CLI y experiencia de desarrollador

Comandos conceptuales: `doctor`, `plan`, `deploy`, `status`, `destinations list/add/remove/enable/disable`, `pause`, `resume`, `rotate-ingest`, `repair`, `destroy`, `diagnostics`. Las operaciones mutables requieren confirmación interactiva o flag explícito y un plan validado; CLI no recibe claves por argumentos visibles en el historial. JSON de salida versionado, códigos de salida documentados. Modo simulación no crea recursos; fixture OCI y destinos locales de laboratorio permiten pruebas sin cuenta real. Los mock nunca se usan como evidencia de un despliegue real exitoso.

## 4. Seguridad y privacidad

### NFR-SEC-01 a NFR-SEC-09

1. **Credenciales locales:** usar almacén de credenciales del SO (Windows Credential Manager/DPAPI u opción equivalente validada). Claves privadas OCI y SSH con ACL restringidas. No se requiere subir credenciales a SchnuskySoft ni almacenarlas en Terraform state.
2. **Credenciales remotas:** archivos secretos de permisos mínimos y propietario dedicado, transferidos por canal autenticado. Docker inspect, variables de entorno, argv de FFmpeg y logs son superficies de fuga. La clave RTMP forma parte de la URL de salida y queda visible en `/proc/PID/cmdline`: los workers se ejecutan con un usuario dedicado distinto del de MediaMTX y el contenedor monta `/proc` con `hidepid=invisible` (o mecanismo equivalente validado), de modo que otros usuarios no puedan leer argumentos de procesos ajenos. Además, no almacenar claves en compose/env de contenedor; aislar procesos y usuarios, restringir `/proc` y acceso Docker. El root de la VM puede acceder a secretos de ejecución; no prometer protección contra root comprometido. Preferir mecanismo que minimice presencia en argv; documentar riesgo residual y probar redacción.
3. **Acceso de gestión:** API Agent loopback, túnel SSH autenticado y token de administración aleatorio (no transmitido a terceros). Autorización para toda operación, límite de peticiones, protección de origen y sin CORS abierto. No exponer API ni métricas a Internet.
4. **SSH:** usuario no root, login por clave, sin contraseña, restricción IP de origen, verificación de host. Flujo guiado para renovar CIDR si cambia IP; no abrir SSH globalmente para recuperarlo. No permitir ejecución arbitraria desde API.
5. **SRT:** autenticación por ruta, passphrase cifrado y rotación, no publicadores anónimos, sin lectura pública. Limitar conexiones y autenticación fallida sin bloquear indefinidamente a usuarios válidos.
6. **Supply chain:** pin de versiones/digests multiarch, checksum/firma de artefactos, SBOM, análisis de dependencias/imágenes y revisión de licencias. No usar `latest` ni `curl | sh` en producción. Validar soporte TLS y codecs de la compilación FFmpeg. Atribuciones y cumplimiento de licencias de distribución.
7. **Logs:** rotación por tamaño y retención, redacción de claves, tokens, URL SRT completa y material privado. Exportar diagnóstico bajo consentimiento local; vista previa redactada. Sin telemetría por defecto.
8. **Privilegio mínimo:** Agent sin root en operación normal cuando sea viable; acceso al socket Docker equivale a privilegio elevado, no otorgarlo al Agent; supervisar workers como hijos de su proceso o mediante interfaz fija y restringida. No añadir capacidades innecesarias. Separar provisionamiento privilegiado de operación.
9. **Resiliencia a entradas:** validar longitudes, formatos, URLs, esquemas JSON y rutas de archivo; escapar contenido UI; impedir inyección de shell, path traversal, SSRF y fugas por mensajes de FFmpeg; pruebas negativas obligatorias.

## 5. Contrato de configuración y API

El siguiente ejemplo es un contrato conceptual `schemaVersion: 1`; los nombres se estabilizarán antes de congelar la primera interfaz. Referencias a secretos son identificadores opacos, nunca valores reales. Los esquemas JSON Schema se mantienen en `contracts/`.

```yaml
schemaVersion: 1
relayId: relay-demo
provider:
  type: oci
  region: mx-queretaro-1 # ejemplo; debe coincidir con home region real
  mode: free-tier-only
  shapePreference: [VM.Standard.A1.Flex, VM.Standard.E2.1.Micro]
input:
  protocol: srt
  path: live
  port: 8890
  latencyMs: 300
  lossGraceSeconds: 15
  secretRef: ingest-demo
  requireEncryption: true
destinations:
  - id: twitch-demo
    type: twitch
    enabled: true
    ingestUrl: rtmps://EXAMPLE.invalid/app
    secretRef: destination-twitch-demo
  - id: kick-demo
    type: kick
    enabled: false
    ingestUrl: rtmps://EXAMPLE.invalid/app
    secretRef: destination-kick-demo
trafficPolicy:
  localMonthlyBudgetBytes: 1000000000000 # ejemplo: 1 TB asignado al relay
  warnPercent: [70, 85]
  pausePercent: 90
  overheadEstimatePercent: 5
```

API local versionada, vía SSH, HTTP loopback autenticado: `GET /v1/health`, `GET /v1/status`, `GET /v1/destinations`, `POST /v1/destinations`, `PATCH /v1/destinations/{id}`, `DELETE /v1/destinations/{id}`, `POST /v1/ingest/rotate`, `GET /v1/metrics`, `GET /v1/traffic`, `POST /v1/relay/pause`, `POST /v1/relay/resume`. Respuestas excluyen secretos; escritura con revisión/ETag para evitar actualizaciones perdidas y error estructurado `{code, message, retryable, requestId}`. Las claves se reciben solo mediante operaciones autorizadas y nunca se devuelven. Rotación entrega una sola vez los datos necesarios por canal seguro. Esquemas y OpenAPI son entregables de implementación, no APIs existentes.

Estados de despliegue: `UNCONFIGURED → PREFLIGHT → PLANNED → APPLYING → BOOTSTRAPPING → VERIFYING → READY`; fallos conducen a `FAILED` o `RECOVERY_REQUIRED`, conservando el estado real. `READY → RECLAIMED` cuando la instancia fue reclamada por el proveedor; desde `RECLAIMED` la recreación vuelve a `PREFLIGHT`. `DESTROYING → DESTROYED`; si hay residuos, `RECOVERY_REQUIRED`. Operaciones concurrentes se rechazan. No reportar READY sin comprobaciones.

## 6. Experiencia de usuario

- Pantalla de bienvenida: qué hace, requisitos, condiciones OCI y enlace de registro.
- Asistente de conexión: perfil OCI, permisos, región y preflight en lenguaje sencillo.
- Plan: recursos previstos, presupuesto, riesgos, confirmación y detalles avanzados desplegables.
- Progreso: etapas reales, reintentar/cancelar seguro y mensajes útiles.
- Panel principal: estado del relay, entrada, tarjetas de destinos, tráfico, recursos y acciones.
- Destinos: presets, clave oculta, estado, prueba explícitamente autorizada; una prueba real puede iniciar una emisión pública, se avisa antes.
- OBS: copiar dirección, guía ilustrada y detección de entrada; sin exigir plugin.
- Ajustes: seguridad, consumo, diagnóstico, backup, mantenimiento, eliminación.

Estética propuesta: estilo OBS limpio con tema claro/oscuro, navegación lateral, diseño adaptable. No usar únicamente color para comunicar un estado. Navegación por teclado, foco visible, etiquetas accesibles y mensajes de error comprensibles. Objetivo de accesibilidad WCAG 2.2 AA para UI aplicable. Internacionalización por claves desde el inicio.

## 7. Requisitos no funcionales y pruebas de rendimiento

Todos son objetivos propuestos que deben validarse en hardware real. No constituyen una promesa comercial.

| ID | Criterio objetivo |
|---|---|
| NFR-P01 | ARM A1 1 OCPU/6 GB: 1080p60 H.264/AAC 6.16 Mbps, 2 destinos simulados por 8 h sin caída propia, sin recodificación y sin crecimiento sostenido de memoria. |
| NFR-P02 | AMD Micro: misma prueba con 2 destinos por 2 h; si falla, no habilitar fallback para ese perfil hasta validar un perfil menor. |
| NFR-P03 | Agent + gateway + dos workers: RAM pico objetivo <= 600 MiB en AMD, dejando memoria al SO; en A1 documentar CPU/RAM p95. CPU objetivo p95 < 70% de capacidad disponible en prueba estable. |
| NFR-P04 | Una vez recibida una entrada compatible, iniciar conexión a cada destino en <= 5 s p95 en laboratorio; no incluye espera/red de la plataforma. |
| NFR-P05 | Fallo simulado de un destino no causa reinicio ni discontinuidad introducida por el relay en otro durante 10 min; recuperación en <= 90 s tras restablecer destino alcanzable, con el perfil de backoff definido. |
| NFR-P06 | Reinicio de VM: servicios disponibles en <= 120 s desde SO operativo, sin pérdida de configuración ni guardrail. OBS puede necesitar reconectar. |
| NFR-P07 | Despliegue objetivo <= 15 min desde capacidad y credenciales válidas, excluyendo registro OCI, colas de host, descargas lentas y reintentos. Medir y reportar. |
| NFR-P08 | Sin crecimiento no acotado de logs/colas; límites comprobados en sesiones largas. |
| NFR-P09 | Prueba de red SRT con 1% pérdida aleatoria, RTT 80 ms y jitter 20 ms: registrar continuidad, recuperación, bitrate y latencia; ajustar el preset antes de release si hay fallos. No garantizar resultados para toda conexión real. |

Método: generar fuente H.264/AAC reproducible con FFmpeg local, capturar ambos destinos de laboratorio, inspeccionar timestamps, codecs, continuity y checks de payload audiovisual cuando proceda; usar ffprobe y contadores de red. Verificar ausencia de encoder en parámetros/proceso, no comparar bytes de contenedores distintos como prueba de igualdad. Las pruebas con Twitch/Kick/YouTube reales son opt-in, con claves de prueba y consentimiento de publicación. No intentar realizar una emisión sin autorización.

## 8. Criterios de aceptación

| ID | Dado / Cuando / Entonces (resumen verificable) |
|---|---|
| AC-01 | Perfil OCI válido + cuota suficiente / plan y despliegue confirmados / una instalación saludable, solo recursos permitidos, URL usable. |
| AC-02 | Cuenta fuera de cuota, recurso no elegible o dato comercial desconocido / plan estricto / bloqueo explícito sin apply ni cargo automático. |
| AC-03 | A1 sin capacidad / reintentos y fallback / solo AMD elegible y perfil probado; si tampoco existe, finalizar con error recuperable. |
| AC-04 | Plan confirmado / reejecutar tras interrupción / no crear duplicados, recuperar estado y no tocar recursos ajenos. |
| AC-05 | Escaneo externo / relay listo / únicamente SSH autorizado y SRT configurado accesibles; API/RTSP/métricas privadas. |
| AC-06 | Credenciales inválidas, ausencia de cifrado o ruta distinta / publicar / rechazo; el publicador legítimo no se sustituye. |
| AC-07 | OBS con perfil válido / activar dos destinos / ambos reciben stream copy H.264/AAC; detener OBS detiene workers. |
| AC-08 | Destino A bloquea escritura, pierde red o rechaza clave / B sigue conectado / B no reinicia; A recupera o muestra estado correcto. |
| AC-09 | Cambiar solo destino A / configuración válida aplicada / B no reinicia, secretos no aparecen en logs; no se ejecutan argumentos inyectados. |
| AC-10 | Límite local simulado alcanzado / Manager cerrado / Agent pausa salidas y conserva estado tras reboot; contador corrupto activa bloqueo seguro. |
| AC-11 | Credenciales nuevas / rotación autorizada / anteriores dejan de funcionar; usuario recibe nueva URL y aviso de interrupción. |
| AC-12 | VM retirada o cambiada / recuperación confirmada / preflight nuevo, destinos recuperados del backup, IP/URL actualizadas si procede. |
| AC-13 | Destroy confirmado / recursos propios y recursos reutilizados / elimina solo propios; informe de residuos y conservación de reutilizados. |
| AC-14 | Destino apunta a metadata, localhost, red privada o DNS rebinding / guardar o conectar / rechazo y ningún acceso no autorizado. |
| AC-15 | Logs, diagnósticos, state, artefactos CI / inspección automatizada / no contienen valores secretos; archivos de secretos con permisos comprobados. |
| AC-16 | Reinicio, red caída, datos atrasados / dashboard / indica estado real o desconocido; no confunde envío con publicación visible. |
| AC-17 | GUI sin conexión a SchnuskySoft / instalar y administrar con acceso OCI y dependencias autorizadas / no exige cuenta, suscripción o servidor central. |
| AC-18 | Windows limpio / usuario de prueba sin experiencia cloud / completar flujo con guía OCI, sin terminal Linux, e iniciar OBS (registro y capacidad son dependencias externas). |
| AC-19 | Build release / comprobar ambos sistemas Linux / artefactos ARM64 y AMD64 funcionan con dependencias fijadas y verificación de integridad. |
| AC-20 | Actualización fallida / rollback / configuración y versión anterior restauradas, sin pérdida de contadores ni claves. |
| AC-21 | Instancia reclamada por inactividad (simulada en fixture) / abrir Manager / estado `RECLAIMED` distinto de fallo; recreación desde backup con preflight y plan nuevos, destinos restaurados y nueva URL OBS. |
| AC-22 | Pérdida de entrada de duración menor y mayor que `lossGraceSeconds` / laboratorio / dentro del periodo los workers se relanzan sin backoff; fuera de él los destinos pasan a `WAITING_INPUT`; nunca se emite relleno. |

## 9. Estructura propuesta del repositorio

```text
schnusky-relay/
├── SPEC.md                  # este documento como fuente de verdad
├── README.md
├── LICENSE                  # pendiente de aprobación
├── apps/manager/            # Tauri + UI TypeScript
├── apps/cli/
├── services/relay-agent/    # Go
├── deploy/oci/              # Terraform, módulos y políticas
├── deploy/linux/            # Compose, bootstrap, systemd
├── contracts/               # JSON Schema, OpenAPI, fixtures
├── tests/unit/
├── tests/integration/
├── tests/e2e/
├── tests/benchmarks/
├── docs/                    # usuario, seguridad, costos, recuperación
├── docs/adr/                # decisiones de arquitectura
├── scripts/                 # PowerShell para Windows, scripts POSIX para VM
└── .github/workflows/       # CI, builds, SBOM y release
```

Licencia propuesta Apache-2.0 para código original; no se declara adoptada hasta revisar compatibilidad, forma de distribución y obligaciones de FFmpeg, MediaMTX, Tauri y dependencias. No asumir que una imagen redistribuible equivale a permiso de relicenciarla. Evaluar alternativa MIT. Usar contribuciones con política documentada y canal privado de reporte de vulnerabilidades.

## 10. Fases de implementación (sin fechas comprometidas)

| Fase | Entregables y puerta de salida |
|---|---|
| P0 — Spike | Probar SRT OBS → MediaMTX → 2 FFmpeg → simuladores, aislamiento de fallo, TLS, codecs y benchmark A1/Micro; registrar versiones y resultados. Probar factibilidad real del preflight OCI antes de comprometer automatización. |
| P1 — Core | Agent, Compose multiarch, contratos, workers, estado, guardrails, tests locales. AC-06 a AC-10, AC-14 a AC-16 y AC-22 locales. |
| P2 — Deployer | OCI auth, políticas, Terraform, plan estricto, bootstrap, estado, destroy, recuperación. AC-01 a AC-05, AC-12 a AC-13 y AC-21 en OCI con consentimiento y cuenta de prueba. |
| P3 — Manager | Asistente, panel, manejo de secretos, CLI, i18n, OBS y accesibilidad. AC-11, AC-17 y AC-18. |
| P4 — Release | CI, pruebas reales opt-in, actualizaciones/rollback, documentación, instalador firmado o advertencia de firma, licencias, SBOM y auditoría. AC-19 y AC-20; todos los requisitos MUST cubiertos. |

Fases posteriores: Linux/macOS desktop, adaptador BYO VPS, control OBS mediante plugin, más protocolos, múltiples entradas y proveedores alternativos. No implementar hasta que el MVP sea reproducible y estable. No agregar transcodificación sin una revisión de arquitectura y costo.

## 11. Instrucciones para agentes de programación

1. Leer `SPEC.md` antes de escribir código. No cambiar requisitos silenciosamente. Anotar ambigüedades como ADR o preguntas para el mantenedor.
2. Empezar por P0; proponer `design.md`, `tasks.md` y matriz requisito→test. En Kiro se puede derivar `requirements.md`; en Codex/Claude Code, adaptar el archivo de instrucciones del agente sin alterar la fuente de verdad.
3. Generar primero contratos, fixtures y tests negativos; construir verticalmente. Usar versiones fijadas, documentar decisiones y dependencias. No incluir credenciales reales.
4. No hacer apply/destroy, llamadas a plataformas reales, registro de cuentas ni pruebas con costo sin aprobación explícita del operador. CI predeterminado usa simuladores. No simular resultados de tests reales.
5. Cada cambio debe registrar requisitos afectados, comandos de prueba ejecutados, resultados, limitaciones y riesgos. Mantener actualizada la matriz de trazabilidad.
6. Para comparar implementaciones entre modelos, usar repos separados/ramas independientes, mismo spec, fixtures, recursos, presupuesto de pruebas y criterios. Evaluar: conformidad funcional 35%, seguridad/costos 25%, pruebas y resiliencia 20%, UX 10%, mantenibilidad 10%. Un fallo crítico de seguridad/costo o una prueba MUST fallida bloquea release sin importar puntaje. No medir calidad solo por número de líneas.

### Definition of Done

Todos los MUST tienen test o inspección trazable y evidencia; no hay fallos críticos abiertos; pruebas multiarch pasan; el flujo de despliegue y destrucción fue comprobado con autorización; los riesgos residuales están documentados; ningún secreto se publica; manual de usuario incluye condiciones de OCI, permisos, límites, diagnóstico y recuperación. La documentación diferencia resultados medidos, estimaciones y supuestos. No se publica un instalador que afirme costo cero garantizado.

## 12. Riesgos y decisiones pendientes

| Riesgo o decisión | Mitigación / estado |
|---|---|
| Oracle modifica precios/cuotas o retira VM inactiva | Escenario esperado para relays de uso intermitente. Aviso previo al apply, estado `RECLAIMED`, backup local y recreación en un paso; política comercial versionada; no evadir la política de uso. |
| Sin capacidad ARM/AMD en home region | Reintentos acotados y fallback verificado; no crear shape de pago ni migrar región automáticamente. |
| No es posible verificar elegibilidad comercial o consumo de toda la cuenta vía API | Spike P0 obligatorio; modo estricto bloquea provisión con datos críticos desconocidos; contador local y advertencia de alcance. |
| Twitch/Kick/YouTube cambian endpoints y términos | Presets editables; revisión periódica de docs; mostrar condiciones de simulcast, no prometer cumplimiento automático. |
| E2 Micro insuficiente o red limitada | Benchmark real antes de habilitar fallback; no usar cifra de rendimiento sin evidencia. |
| Secretos en argumentos de procesos y reportes de errores | Aislamiento, redacción, permisos, revisión de implementación y riesgo root residual. |
| Windows SmartScreen/firmas | Decidir firma de instalador, presupuesto de certificados y estrategia de distribución antes de release. |
| Terraform / OpenTofu, stack UI y licencia | Terraform usa BSL 1.1; redistribuir su binario dentro del instalador requiere revisión. OpenTofu (MPL-2.0) es la opción preferente y es compatible con el provider OCI. Tauri/Rust/React + Go son propuestas; ADR P0 confirma o modifica con aprobación. |
| Cortes breves de OBS | Sin relleno, la sesión RTMP se cierra; periodo de gracia reduce el hueco. Material de relleno opcional queda como decisión posterior al MVP. |
| Pérdida de estado local, dirección IP o clave SSH | Estado protegido y backups cifrados, recuperación guiada; no asumir IP persistente. |
| Acceso remoto / errores de firewall | Aplicar reglas de manera incremental y probar; acceso de recuperación autorizado, sin abrir gestión a Internet. |

## 13. Referencias oficiales y contexto de verificación

Consultadas el 30 de noviembre de 2026. Deben revalidarse al implementar y fijar las versiones. Las condiciones comerciales no forman parte de una garantía del producto.

- OCI Always Free Resources: https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm — región principal; para cuentas Always Free, A1 equivalente a 2 OCPU/12 GB totales, 200 GB de volumen combinado, recuperación por inactividad y 10 TB de egreso. Otras modalidades pueden tener cupos distintos; no codificarlos como universales.
- Oracle Free Tier FAQ: https://www.oracle.com/cloud/free/faq/ — alta, capacidad y cuentas.
- OCI Billing: https://docs.oracle.com/en-us/iaas/Content/Billing/ — gestión de costos y alertas.
- OCI Terraform Provider: https://registry.terraform.io/providers/oracle/oci/latest/docs — fijar versión compatible, validar permisos y plan.
- MediaMTX configuration: https://mediamtx.org/docs/references/configuration-file — configurar cifrado SRT y API privada conforme a versión fijada; no asumir que hooks de versiones previas siguen vigentes.
- MediaMTX authentication: https://github.com/bluenviron/mediamtx/blob/main/docs/2-features/05-authentication.md — autenticación de publicación SRT y formato streamid; comprobar versión exacta.
- FFmpeg: https://ffmpeg.org/ffmpeg.html y https://ffmpeg.org/ffmpeg-protocols.html — stream copy, protocolos y opciones.
- OBS Studio: https://obsproject.com/kb/ — revisar soporte SRT de la versión objetivo.
- Twitch video broadcast: https://dev.twitch.tv/docs/video-broadcast/ y https://help.twitch.tv/s/twitch-ingest-recommendation — selección de ingest.
- Twitch simulcasting: https://help.twitch.tv/s/article/simulcasting-guidelines — condiciones de calidad y experiencia; el usuario verifica su cumplimiento.
- Kick streaming: https://help.kick.com/en/articles/7066931-how-to-stream-on-kick-com — endpoint RTMPS y parámetros de codificación.
- YouTube Live: https://support.google.com/youtube/answer/2853702 — configurar el codificador; validar preset antes de release.

---

**Fin de la especificación v0.1.1.** Es un borrador implementable, no software desplegado. Las verificaciones documentales no sustituyen pruebas técnicas, de seguridad, capacidad ni facturación en una cuenta real.
