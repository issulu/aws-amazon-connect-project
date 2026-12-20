# Arquitectura de la solución

## Conecta Company — Amazon Connect

La solución implementa un centro de contacto en la nube con inteligencia artificial conversacional y derivación a agentes humanos.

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

## Componentes de la solución

- **Amazon S3:** alojamiento del sitio web.
- **Amazon Connect:** gestión del centro de contacto.
- **Amazon Lex V2:** reconocimiento de intenciones y procesamiento del lenguaje natural en español latinoamericano.
- **Contact Flow:** gestión de la lógica conversacional, enrutamiento y manejo de errores.
- **Contact Control Panel (CCP):** atención mediante agentes humanos.

## Flujo de funcionamiento

1. El usuario accede al sitio web.
2. Inicia una conversación mediante el widget de chat.
3. Amazon Connect procesa el contacto.
4. Amazon Lex V2 identifica la intención del usuario.
5. El flujo proporciona una respuesta automatizada o deriva la conversación a un agente humano.

## Seguridad y privacidad

Esta documentación presenta una arquitectura conceptual. No incluye credenciales, identificadores de recursos, ARN ni configuraciones sensibles.

## Autora

Aissa Galante
