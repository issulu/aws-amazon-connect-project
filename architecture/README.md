# Arquitectura técnica — Conecta Company

Este documento presenta la arquitectura conceptual del sistema de atención al cliente implementado con servicios de AWS.

## Diagrama de arquitectura

```mermaid
flowchart TD
    A[Usuario] --> B[Navegador web]
    S[Amazon S3 - Sitio web] --> B
    B --> C[Amazon Connect - Web Chat]
    C --> D[Contact Flow]
    D <--> E[Amazon Lex V2]
    D --> F[Respuesta automatizada]
    D --> G[Cola de atención]
    G --> H[Agente humano - CCP]
```

## Funcionamiento técnico

1. Amazon S3 aloja el sitio web utilizado para acceder al chat.
2. El usuario inicia la conversación desde el widget de Amazon Connect.
3. El Contact Flow administra la interacción y consulta Amazon Lex V2 para identificar las intenciones.
4. Según la solicitud, el flujo presenta una respuesta automatizada o deriva el contacto a una cola de atención.
5. Un agente humano puede atender la conversación mediante el Contact Control Panel (CCP).

## Alcance de la documentación

Este diagrama es conceptual y no incluye credenciales, identificadores de recursos ni configuraciones privadas del entorno AWS.
