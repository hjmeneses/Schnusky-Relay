# Schnusky Relay

> **Your stream. Your cloud. Your rules.**
> Un producto de **SchnuskySoft** — Independent Software Lab.

Schnusky Relay recibe una sola señal de OBS Studio por **SRT cifrado** y la redistribuye por **RTMP/RTMPS** a varias plataformas (Twitch, Kick, YouTube, RTMP personalizado) **sin recodificar**, desde una VM en **tu propia cuenta de Oracle Cloud (OCI)**. La aplicación despliega, configura, monitorea, recupera y elimina esa infraestructura por ti.

- Sin cuenta SchnuskySoft, sin servidor central, sin suscripción, sin telemetría.
- Tus credenciales se quedan en tu equipo y en tu nube.
- Pensado para streamers que saben usar OBS pero nunca han configurado una VM.

## Estado

🚧 **Especificación en borrador (v0.1.1). Todavía no hay código ni binarios.**

La fuente de verdad es [`SPEC.md`](SPEC.md). Cualquier implementación debe seguirla y registrar desviaciones como ADR en [`docs/adr/`](docs/adr/).

## Arquitectura (resumen)

```mermaid
flowchart LR
  OBS[OBS Studio] -->|SRT cifrado| MTX[MediaMTX]
  MTX -->|RTSP local| W[Workers FFmpeg -c copy]
  W --> P[Twitch / Kick / YouTube / RTMP]
  M[Manager Windows] -->|OCI API + IaC| VM[VM OCI del usuario]
  M -->|túnel SSH| A[Relay Agent]
  A --> W
```

## Estructura

| Ruta | Contenido |
|---|---|
| `SPEC.md` | Especificación (fuente de verdad) |
| `apps/manager/` | App de escritorio (Tauri + TypeScript) |
| `apps/cli/` | CLI |
| `services/relay-agent/` | Relay Agent (Go) |
| `deploy/oci/` | Módulos IaC para OCI |
| `deploy/linux/` | Compose, bootstrap y systemd |
| `contracts/` | JSON Schema, OpenAPI y fixtures |
| `tests/` | Unitarias, integración, e2e y benchmarks |
| `docs/` | Documentación y ADR |
| `scripts/` | PowerShell (Windows) y POSIX (VM) |

## Licencia

Aún **no se ha elegido licencia** (la SPEC propone Apache-2.0, pendiente de revisión de dependencias). Mientras no exista un archivo `LICENSE`, todos los derechos quedan reservados.

## Seguridad

Consulta [`SECURITY.md`](SECURITY.md). No publiques vulnerabilidades en issues.
