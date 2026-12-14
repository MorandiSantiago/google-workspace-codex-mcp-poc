# Codex + Google Workspace mediante MCP

Prueba de concepto de integración de **OpenAI Codex en VS Code** con Google Sheets, Apps Script y Drive utilizando MCP, OAuth 2.0 y APIs de Google.

## Objetivo y contribución

Investigué, instalé, configuré y validé el servidor de terceros [Google Workspace MCP](https://github.com/taylorwilsdon/google_workspace_mcp), de taylorwilsdon. No desarrollé ese servidor.

Preparé el proyecto de Google Cloud y OAuth, habilité APIs y herramientas de forma progresiva, resolví problemas de autorización y comprobé el acceso a datos y código de un entorno de prueba. La experiencia incluyó herramientas complementarias como clasp, gcloud, Python y APIs directas.

## Arquitectura

```mermaid
flowchart LR
    U[Usuario] --> C[Codex en VS Code]
    C -->|MCP / stdio| M[Google Workspace MCP]
    M -->|OAuth 2.0| A[Google APIs]
    A --> S[Sheets]
    A --> G[Apps Script]
    A --> D[Drive]
    C -.-> T[clasp, gcloud, Python, APIs directas]
    T -.-> A
```

## Resultados documentados

| Área | Evidencia |
| --- | --- |
| MCP | Inventario local de 27 herramientas iniciales y 30 tras añadir Drive. |
| Sheets | Lectura de estructura mediante MCP; también consultas GET directas. |
| Apps Script | Acceso al proyecto y lectura completa de código mediante MCP. |
| Escritura y Drive | Modificaciones en Sheets y Apps Script, acceso a archivos, creación de carpetas y copia del CRM verificados durante la experiencia, sin trazabilidad suficiente para atribuir cada operación a MCP. |

La configuración MCP examinada habilitó búsqueda, listado y copia en Drive, no la creación de carpetas. La validación local de lectura no ejecutó funciones de Apps Script ni escrituras remotas. El inventario de herramientas no prueba que todas ellas se hayan utilizado.

## Instalación y evidencia

1. Configurar un proyecto de Google Cloud y habilitar las APIs necesarias.
2. Configurar OAuth 2.0 y el acceso de usuario a Apps Script API.
3. Instalar el servidor de terceros y registrarlo en Codex con transporte stdio.
4. Autorizar una cuenta de prueba y comprobar herramientas y operaciones con permisos mínimos.

- [Guía técnica de instalación](docs/instalacion.md)
- [Configuración ficticia de ejemplo](examples/config.toml.example)
- [Alcance, pruebas y resultados detallados](docs/alcance-y-validacion.md)

## Aplicación empresarial y límites

La integración puede servir para consultar datos operativos, analizar scripts, localizar documentos y preparar cambios sujetos a revisión. Se trata de una prueba de concepto, no de un despliegue productivo ni de una medición de ahorro de tiempo.

No se publican credenciales, identificadores privados ni datos de clientes. Para una implementación empresarial se requieren permisos mínimos, auditoría y autorización explícita para operaciones sensibles.
