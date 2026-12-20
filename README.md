# Amazon Connect | Cloud Contact Center

### Proyecto final — Amazon Connect Developer Academy

**Desarrollado por Aissa Galante**

## Sobre el proyecto

Conecta Company es una solución de atención al cliente en la nube, desarrollada como proyecto final de Amazon Connect Developer Academy.

El proyecto integra servicios de AWS para automatizar conversaciones, identificar las necesidades de los usuarios y facilitar la derivación a agentes humanos.

## Objetivos

- Automatizar la atención al cliente.
- Mejorar la experiencia del usuario.
- Implementar inteligencia artificial conversacional.
- Diseñar flujos de contacto dinámicos.
- Facilitar la comunicación entre clientes y agentes.

## Arquitectura de la solución

```mermaid
flowchart TD
    A[Usuario] --> B[Sitio web - Amazon S3]
    B --> C[Amazon Connect - Web Chat]
    C --> D[Contact Flow]
    D <--> E[Amazon Lex V2]
    D --> F[Respuesta automatizada]
    D --> G[Cola de atención]
    G --> H[Agente humano - CCP]
```

## Tecnologías utilizadas

| Servicio | Funcionalidad |
|---|---|
| Amazon Connect | Centro de contacto en la nube |
| Amazon Lex V2 | Inteligencia artificial conversacional |
| Amazon S3 | Alojamiento del sitio web |
| Contact Flows | Diseño y gestión de flujos de atención |
| Contact Control Panel | Interacción con agentes humanos |
| HTML y CSS | Interfaz web |

## Funcionalidades

- Consultas sobre cursos y capacitaciones.
- Información sobre inscripciones.
- Duración y contenido de los cursos.
- Certificados de finalización.
- Soporte técnico.
- Información financiera.
- Contacto con el equipo comercial.
- Transferencia a agentes humanos.
- Manejo de errores y tiempos de espera.

## Demostración del proyecto

El video demostrativo presenta la interacción entre el usuario, el chatbot y el centro de contacto.

🎬 [Ver demostración completa de Conecta Company en YouTube](https://youtu.be/jeAMzkQnYc4)

## Competencias desarrolladas

- Cloud Computing.
- Diseño de arquitecturas en AWS.
- Inteligencia artificial conversacional.
- Procesamiento de lenguaje natural.
- Automatización de procesos.
- Configuración de flujos de contacto.
- Resolución de problemas técnicos.
- Integración de servicios cloud.

## Seguridad y privacidad

Este repositorio tiene fines educativos y de portfolio profesional.

La documentación presenta una descripción general de la solución. No se incluyen credenciales, identificadores privados, configuraciones sensibles ni información confidencial del entorno AWS.

## Agradecimientos

A Amazon Web Services (AWS), Potrero Digital, Campinho Digital e In2clouds, por hacer posible esta experiencia de formación y crecimiento profesional.

Un especial agradecimiento a Michael Sancivier, Armstrong Carvajal y Jorge Valdés, por compartir sus conocimientos, su acompañamiento y su apoyo durante este recorrido.

A todos los compañeros de Amazon Connect Developer Academy, por el aprendizaje compartido.

## Autora

**Aissa Galante**

Amazon Connect Developer

## 🏅 Insignias obtenidas | AWS Amazon Connect

<p align="center">
  <strong>Amazon Connect Developer</strong>
</p>

<p align="center">
  <img src="badges/aws-knowledge-amazon-connect-developer-training-bad.png" width="200" alt="Amazon Connect Developer">
</p>

<p align="center">
  <img src="badges/aws-knowledge-amazon-connect-fundamentals-training-.png" width="130" alt="Amazon Connect Fundamentals">
  <img src="badges/aws-knowledge-amazon-connect-reporting-analytics-tr.png" width="130" alt="Amazon Connect Reporting and Analytics">
  <img src="badges/aws-knowledge-amazon-connect-ai-fundamentals-traini.png" width="130" alt="Amazon Connect AI Fundamentals">
  <img src="badges/aws-knowledge-amazon-connect-communications-special.png" width="130" alt="Amazon Connect Communications Specialist">
</p>

- [GitHub](https://github.com/issulu)
- [LinkedIn](https://www.linkedin.com/in/aissa-galante)

---

*Conectemos · Compartamos · Sigamos aprendiendo*
