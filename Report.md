<div align="center">

![UPC](Recursos/images/upc.png)

<br>

# Universidad Peruana de Ciencias Aplicadas

# Carrera de Ingeniería de Software

# 1ASI0729

# Desarrollo de Aplicaciones Open Source

## NRC

# 7760

# Informe del Trabajo Final

## Docente

# Flores Moroco, Juan Antonio

## Equipo

# Proxy

## Proyecto

# BodeGo

# Integrantes:

| Código | Nombre |
| :---: | :--- |
| U20241F385 | Blanco Medina, Jhorch Jhoseff |
| U20241G404 | Caldas Bravo, Mateo |
| U20241G610 | Chavez Sandoval, Dany Yohel |
| U202421082 | Saravia Hiso, Johan Alvaro |
| U202316162 | Trejo Espejo, Giordano Sebastian del Ángel |

<br>

# Período 202620

# Noviembre 2026

</div>

### **Informe de Trabajo Final**

* **Nombre del Startup:** Proxy
* **Nombre del Producto:** BodeGo

---

### **Relación de Integrantes**

| Código | Apellidos y Nombres |
| :--- | :--- |
| U20241F385 | Blanco Medina, Jhorch Jhoseff |
| U20241G404 | Caldas Bravo, Mateo |
| U20241G610 | Chavez Sandoval, Dany Yohel |
| U202421082 | Saravia Hiso, Johan Alvaro |
| U202316162 | Trejo Espejo, Giordano Sebastian del Ángel |

---

* **Fecha:** 12/09/2026

---

# Registro de Versiones del Informe

| Versión | Fecha | Autor | Descripción de modificación |
| :---: | :---: | :--- | :--- |
| 1.0 | 08/09/2026 | Caldas Bravo, Mateo | Creación y estructuración del documento de trabajo en formato Markdown. |
| 1.0 | 10/09/2026 | Saravia Hiso, Johan Alvaro | Desarrollo de los capítulos I y II. |
| 1.0 | 10/09/2026 | Blanco Medina, Jhorch Jhoseff | Desarrollo de los capítulos III y IV. |
| 1.0 | 10/09/2026 | Chavez Sandoval, Dany Yohel | Desarrollo de los capítulos III y IV. |
| 1.0 | 10/09/2026 | Trejo Espejo, Giordano Sebastian del Ángel | Desarrollo del capítulo IV. |
| 2.0 | 08/10/2026 | Caldas Bravo, Mateo | Desarrollo del capítulo 5.2: planificación de los Sprints y documentación de los avances de implementación. |
| 2.0 | 10/10/2026 | Saravia Hiso, Johan Alvaro | Desarrollo del capítulo 5.2: planificación de los Sprints y documentación de los avances de implementación. |
| 2.0 | 10/10/2026 | Chavez Sandoval, Dany Yohel | Desarrollo del capítulo 5.2: planificación de los Sprints y documentación de los avances de implementación. |
| 2.0 | 10/10/2026 | Blanco Medina, Jhorch Jhoseff | Desarrollo del capítulo 5.2: elaboración de evidencias de desarrollo, ejecución y revisión de los Sprints. |
| 2.0 | 10/10/2026 | Trejo Espejo, Giordano Sebastian del Ángel | Desarrollo del capítulo 5.2: elaboración de evidencias de desarrollo, ejecución y revisión de los Sprints. |
| 3.0 | 10/11/2026 | Saravia Hiso, Johan Alvaro; Chavez Sandoval, Dany Yohel; Caldas Bravo, Mateo | Desarrollo del capítulo 5.3: diseño y registro de entrevistas de validación (secciones 5.3.1 y 5.3.2). |
| 3.0 | 10/11/2026 | Trejo Espejo, Giordano Sebastian del Ángel; Blanco Medina, Jhorch Jhoseff | Desarrollo del capítulo 5.3: evaluaciones según heurísticas (sección 5.3.3). |
| 4.0 | 01/12/2026 | Caldas Bravo, Mateo; Chavez Sandoval, Dany Yohel; Blanco Medina, Jhorch Jhoseff | Desarrollo y actualización del capítulo 5.2.4: Sprint Planning 4, Sprint Backlog 4, evidencias de desarrollo, ejecución y documentación de los servicios REST del Backend. |
| 4.0 | 01/12/2026 | Saravia Hiso, Johan Alvaro; Trejo Espejo, Giordano Sebastian del Ángel | Actualización del capítulo 5.2.4: evidencias de despliegue, colaboración del equipo mediante GitHub Insights y revisión general del informe para la entrega final. |

---

# Contenido

## Tabla de Contenidos

* [Carátula](#carátula)
* [Registro de Versiones del Informe](#registro-de-versiones-del-informe)
* [Project Report Collaboration Insights](#project-report-collaboration-insights)
* [Contenido](#contenido)
* [Student Outcome](#student-outcome)

* [Capítulo I: Introducción](#capítulo-i-introducción)
  * [1.1. Startup Profile](#11-startup-profile)
    * [1.1.1. Descripción de la Startup](#111-descripción-de-la-startup)
    * [1.1.2. Perfiles de integrantes del equipo](#112-perfiles-de-integrantes-del-equipo)
  * [1.2. Solution Profile](#12-solution-profile)
    * [1.2.1. Antecedentes y problemática](#121-antecedentes-y-problemática)
    * [1.2.2. Lean UX Process](#122-lean-ux-process)
      * [1.2.2.1. Lean UX Problem Statements](#1221-lean-ux-problem-statements)
      * [1.2.2.2. Lean UX Assumptions](#1222-lean-ux-assumptions)
      * [1.2.2.3. Lean UX Hypothesis Statements](#1223-lean-ux-hypothesis-statements)
      * [1.2.2.4. Lean UX Canvas](#1224-lean-ux-canvas)
  * [1.3. Segmentos objetivo](#13-segmentos-objetivo)

* [Capítulo II: Requirements Elicitation & Analysis](#capítulo-ii-requirements-elicitation--analysis)
  * [2.1. Competidores](#21-competidores)
    * [2.1.1. Análisis competitivo](#211-análisis-competitivo)
    * [2.1.2. Estrategias y tácticas frente a competidores](#212-estrategias-y-tácticas-frente-a-competidores)
  * [2.2. Entrevistas](#22-entrevistas)
    * [2.2.1. Diseño de entrevistas](#221-diseño-de-entrevistas)
    * [2.2.2. Registro de entrevistas](#222-registro-de-entrevistas)
    * [2.2.3. Análisis de entrevistas](#223-análisis-de-entrevistas)
  * [2.3. Needfinding](#23-needfinding)
    * [2.3.1. User Personas](#231-user-personas)
    * [2.3.2. User Task Matrix](#232-user-task-matrix)
    * [2.3.3. User Journey Mapping](#233-user-journey-mapping)
    * [2.3.4. Empathy Mapping](#234-empathy-mapping)
  * [2.4. Big Picture EventStorming](#24-big-picture-eventstorming)
  * [2.5. Ubiquitous Language](#25-ubiquitous-language)

* [Capítulo III: Requirements Specification](#capítulo-iii-requirements-specification)
  * [3.1. User Stories](#31-user-stories)
    * [Épicas](#épicas)
    * [User Stories](#user-stories)
    * [Technical Stories](#technical-stories)
  * [3.2. Impact Mapping](#32-impact-mapping)
  * [3.3. Product Backlog](#33-product-backlog)

* [Capítulo IV: Product Design](#capítulo-iv-product-design)
  * [4.1. Style Guidelines](#41-style-guidelines)
    * [4.1.1. General Style Guidelines](#411-general-style-guidelines)
    * [4.1.2. Web Style Guidelines](#412-web-style-guidelines)
  * [4.2. Information Architecture](#42-information-architecture)
    * [4.2.1. Organization Systems](#421-organization-systems)
    * [4.2.2. Labeling Systems](#422-labeling-systems)
    * [4.2.3. SEO Tags and Meta Tags](#423-seo-tags-and-meta-tags)
    * [4.2.4. Searching Systems](#424-searching-systems)
    * [4.2.5. Navigation Systems](#425-navigation-systems)
  * [4.3. Landing Page UI Design](#43-landing-page-ui-design)
    * [4.3.1. Landing Page Wireframe](#431-landing-page-wireframe)
    * [4.3.2. Landing Page Mock-ups](#432-landing-page-mock-ups)
  * [4.4. Web Applications UX/UI Design](#44-web-applications-uxui-design)
    * [4.4.1. Web Applications Wireframes](#441-web-applications-wireframes)
    * [4.4.2. Web Applications Wireflow Diagrams](#442-web-applications-wireflow-diagrams)
    * [4.4.3. Web Applications Mock-ups](#443-web-applications-mock-ups)
    * [4.4.4. Web Applications User Flow Diagrams](#444-web-applications-user-flow-diagrams)
  * [4.5. Web Applications Prototyping](#45-web-applications-prototyping)
  * [4.6. Domain-Driven Software Architecture](#46-domain-driven-software-architecture)
    * [4.6.1. Design-Level EventStorming](#461-design-level-eventstorming)
    * [4.6.2. Software Architecture Context Diagram](#462-software-architecture-context-diagram)
    * [4.6.3. Software Architecture Container Diagrams](#463-software-architecture-container-diagrams)
    * [4.6.4. Software Architecture Components Diagrams](#464-software-architecture-components-diagrams)
  * [4.7. Software Object-Oriented Design](#47-software-object-oriented-design)
    * [4.7.1. Class Diagrams](#471-class-diagrams)
  * [4.8. Database Design](#48-database-design)
    * [4.8.1. Database Diagrams](#481-database-diagrams)

* [Capítulo V: Product Implementation, Validation & Deployment](#capítulo-v-product-implementation-validation--deployment)
  * [5.1. Software Configuration Management](#51-software-configuration-management)
    * [5.1.1. Software Development Environment Configuration](#511-software-development-environment-configuration)
    * [5.1.2. Source Code Management](#512-source-code-management)
    * [5.1.3. Source Code Style Guide & Conventions](#513-source-code-style-guide--conventions)
    * [5.1.4. Software Deployment Configuration](#514-software-deployment-configuration)
  * [5.2. Landing Page, Services & Applications Implementation](#52-landing-page-services--applications-implementation)
    * [5.2.1. Sprint 1](#521-sprint-1)
      * [5.2.1.1. Sprint Planning 1](#5211-sprint-planning-1)
      * [5.2.1.2. Aspect Leaders and Collaborators](#5212-aspect-leaders-and-collaborators)
      * [5.2.1.3. Sprint Backlog 1](#5213-sprint-backlog-1)
      * [5.2.1.4. Development Evidence for Sprint Review](#5214-development-evidence-for-sprint-review)
      * [5.2.1.5. Execution Evidence for Sprint Review](#5215-execution-evidence-for-sprint-review)
      * [5.2.1.6. Services Documentation Evidence for Sprint Review](#5216-services-documentation-evidence-for-sprint-review)
      * [5.2.1.7. Software Deployment Evidence for Sprint Review](#5217-software-deployment-evidence-for-sprint-review)
      * [5.2.1.8. Team Collaboration Insights during Sprint](#5218-team-collaboration-insights-during-sprint)
    * [5.2.2. Sprint 2](#522-sprint-2)
      * [5.2.2.1. Sprint Planning 2](#5221-sprint-planning-2)
      * [5.2.2.2. Aspect Leaders and Collaborators](#5222-aspect-leaders-and-collaborators)
      * [5.2.2.3. Sprint Backlog 2](#5223-sprint-backlog-2)
      * [5.2.2.4. Development Evidence for Sprint Review](#5224-development-evidence-for-sprint-review)
      * [5.2.2.5. Execution Evidence for Sprint Review](#5225-execution-evidence-for-sprint-review)
      * [5.2.2.6. Services Documentation Evidence for Sprint Review](#5226-services-documentation-evidence-for-sprint-review)
      * [5.2.2.7. Software Deployment Evidence for Sprint Review](#5227-software-deployment-evidence-for-sprint-review)
      * [5.2.2.8. Team Collaboration Insights during Sprint](#5228-team-collaboration-insights-during-sprint)
    * [5.2.3. Sprint 3](#523-sprint-3)
      * [5.2.3.1. Sprint Planning 3](#5231-sprint-planning-3)
      * [5.2.3.2. Aspect Leaders and Collaborators](#5232-aspect-leaders-and-collaborators)
      * [5.2.3.3. Sprint Backlog 3](#5233-sprint-backlog-3)
      * [5.2.3.4. Development Evidence for Sprint Review](#5234-development-evidence-for-sprint-review)
      * [5.2.3.5. Execution Evidence for Sprint Review](#5235-execution-evidence-for-sprint-review)
      * [5.2.3.6. Services Documentation Evidence for Sprint Review](#5236-services-documentation-evidence-for-sprint-review)
      * [5.2.3.7. Software Deployment Evidence for Sprint Review](#5237-software-deployment-evidence-for-sprint-review)
      * [5.2.3.8. Team Collaboration Insights during Sprint](#5238-team-collaboration-insights-during-sprint)
    * [5.2.4. Sprint 4](#524-sprint-4)
      * [5.2.4.1. Sprint Planning 4](#5241-sprint-planning-4)
      * [5.2.4.2. Aspect Leaders and Collaborators](#5242-aspect-leaders-and-collaborators)
      * [5.2.4.3. Sprint Backlog 4](#5243-sprint-backlog-4)
      * [5.2.4.4. Development Evidence for Sprint Review](#5244-development-evidence-for-sprint-review)
      * [5.2.4.5. Execution Evidence for Sprint Review](#5245-execution-evidence-for-sprint-review)
      * [5.2.4.6. Services Documentation Evidence for Sprint Review](#5246-services-documentation-evidence-for-sprint-review)
      * [5.2.4.7. Software Deployment Evidence for Sprint Review](#5247-software-deployment-evidence-for-sprint-review)
      * [5.2.4.8. Team Collaboration Insights during Sprint](#5248-team-collaboration-insights-during-sprint)
  * [5.3. Validation Interviews](#53-validation-interviews)
    * [5.3.1. Diseño de Entrevistas](#531-diseño-de-entrevistas)
    * [5.3.2. Registro de Entrevistas](#532-registro-de-entrevistas)
    * [5.3.3. Evaluaciones según heurísticas](#533-evaluaciones-según-heurísticas)
  * [5.4. Video About-the-Product](#54-video-about-the-product)

* [Conclusiones](#conclusiones)
  * [Conclusiones y recomendaciones](#conclusiones-y-recomendaciones)
* [Video About-the-Team](#video-about-the-team)
* [Bibliografía](#bibliografía)
* [Anexos](#anexos)
---


# Student Outcome

| **Criterio específico** | **Acciones realizadas** | **Conclusiones** |
| --- | --- | --- |
| **Comunica oralmente con efectividad a diferentes rangos de audiencia.** | **Caldas Bravo, Mateo** <br><br> **AV1:** Participé en las reuniones iniciales del equipo, comunicando ideas sobre la problemática de los minimarkets y explicando la propuesta de valor de BodeGo. Contribuí a organizar las discusiones para que los integrantes comprendieran los objetivos del proyecto y las necesidades de los usuarios. <br><br> **TB1:** Expliqué a mis compañeros los avances relacionados con el Dashboard Administrativo y la gestión visual de lotes del Frontend. Participé en conversaciones técnicas para comunicar las funcionalidades desarrolladas y coordinar ajustes que permitieran mantener la coherencia entre los módulos de la aplicación. <br><br> **AV2:** Participé en la comunicación de los avances y correcciones del Frontend, explicando las necesidades de integración con los servicios del Backend. Durante el desarrollo de la primera versión de los servicios REST, compartí observaciones sobre las operaciones de inventario y su relación con los movimientos, ajustes de stock y mermas, utilizando términos técnicos comprensibles para el equipo. <br><br> **TB2:** Participé en las reuniones de seguimiento y en la preparación de la revisión final, explicando el funcionamiento de las alertas de inventario y la consulta de registros de auditoría del Backend. Compartí observaciones sobre la demostración de los servicios mediante Swagger UI y coordiné con el equipo la presentación de las operaciones REST de manera clara y ordenada. <br><br> **Saravia Hiso, Johan Alvaro** <br><br> **AV1:** Participé en las reuniones de análisis del problema, comunicando las necesidades identificadas en los usuarios de minimarkets. Compartí observaciones relacionadas con el registro manual de inventarios y la importancia de contar con una herramienta accesible para Administradores y Empleados. <br><br> **TB1:** Comuniqué los avances de las funcionalidades relacionadas con movimientos de inventario y consulta de información de productos y lotes. Expliqué el funcionamiento de las vistas desarrolladas y participé en la coordinación de ajustes necesarios para mantener una navegación comprensible dentro del Frontend. <br><br> **AV2:** Participé en las coordinaciones relacionadas con las correcciones del Frontend y el desarrollo del Backend. Comuniqué aspectos técnicos sobre el registro de lotes, la consulta de existencias y la organización de las responsabilidades de inventario, explicando la importancia de mantener reglas de negocio consistentes entre los servicios REST y las interfaces de usuario. <br><br> **TB2:** Comuniqué los avances relacionados con los servicios de gestión de usuarios y su relación con las operaciones del negocio. En las coordinaciones de TB2 expliqué cómo se consultan y administran los usuarios desde el Backend y participé en la revisión conjunta de las evidencias de ejecución y despliegue de la API. <br><br> **Chavez Sandoval, Dany Yohel** <br><br> **AV1:** Participé en las conversaciones iniciales sobre la propuesta tecnológica de BodeGo, explicando las funcionalidades necesarias para resolver los problemas de control de inventario. Compartí recomendaciones sobre la organización de la plataforma y comuniqué mis ideas utilizando un lenguaje adecuado para facilitar la comprensión del equipo. <br><br> **TB1:** Expliqué los avances realizados en el Dashboard Administrativo y la estructura de navegación de la aplicación web. Participé en la coordinación de los módulos del Frontend, comunicando observaciones técnicas y propuestas para mejorar la presentación de la información y la consistencia de la experiencia de usuario. <br><br> **AV2:** Participé en las discusiones técnicas sobre las correcciones del Frontend y la construcción del Backend con Java y Spring Boot. Compartí avances relacionados con la organización de los servicios y las funcionalidades de monitoreo, recomendaciones y ofertas estratégicas, explicando sus relaciones con los demás componentes y la importancia de documentar los contratos REST. <br><br> **TB2:** Expliqué al equipo los servicios REST de recomendaciones y ofertas estratégicas, describiendo el propósito de sus operaciones de generación, consulta y actualización. Participé en la organización de las demostraciones con Swagger UI, comunicando los contratos y las respuestas de la API de forma comprensible para los integrantes. <br><br> **Blanco Medina, Jhorch Jhoseff** <br><br> **AV1:** Participé en las reuniones de revisión de la propuesta inicial de BodeGo, comunicando sugerencias sobre sus funcionalidades y características principales. Expresé observaciones orientadas a mejorar la comprensión de los requisitos y colaboré en la discusión de las necesidades de los usuarios. <br><br> **TB1:** Comuniqué los avances de las funcionalidades relacionadas con la gestión de accesos, roles y permisos del Frontend, así como las vistas de inventario y productos. Expliqué a mis compañeros los aspectos que debían considerarse para mantener una experiencia consistente entre los módulos y facilitar su posterior integración. <br><br> **AV2:** Participé en la comunicación de las correcciones identificadas en el Frontend y en las coordinaciones sobre los servicios REST del Backend. Expliqué avances relacionados con el catálogo de productos, las categorías y las operaciones de inventario, utilizando conceptos de Java, Spring Boot y arquitectura REST para facilitar la comprensión de las responsabilidades de cada módulo. <br><br> **TB2:** Expliqué las características del inicio de sesión mediante JWT y la protección de los servicios REST con Spring Security. Durante la revisión del Backend, comuniqué los aspectos relevantes de autenticación, roles y configuración del entorno, contribuyendo a la coordinación de las evidencias técnicas de la entrega final. <br><br> **Trejo Espejo, Giordano Sebastian del Ángel** <br><br> **AV1:** Participé en las reuniones de organización del proyecto, comunicando observaciones relacionadas con la estructura del informe y los objetivos de BodeGo. Compartí sugerencias para mejorar la presentación de la información y facilitar la comprensión de los entregables elaborados por el equipo. <br><br> **TB1:** Expliqué los avances relacionados con la interfaz de conteos físicos, reportes y gestión visual de negocios. Participé en las coordinaciones del Frontend, comunicando observaciones sobre la presentación de la información y la relación entre las operaciones del inventario y las vistas desarrolladas. <br><br> **AV2:** Participé en las coordinaciones para revisar las correcciones del Frontend y continuar con la construcción del Backend. Comuniqué aspectos relacionados con los conteos físicos, el cálculo de diferencias de inventario y las solicitudes de corrección, explicando cómo estas operaciones contribuyen al control del stock y cuáles son sus dependencias con los demás servicios. <br><br> **TB2:** Participé en las reuniones de revisión de la etapa final, compartiendo observaciones sobre los indicadores de negocio, los reportes operativos y su relación con los datos de la plataforma. Colaboré en la organización de la presentación del proyecto y en la explicación de las evidencias de ejecución y colaboración del equipo. | **AV1:** Durante la primera entrega, desarrollamos habilidades de comunicación oral mediante las reuniones de coordinación y el intercambio de ideas sobre la problemática, los usuarios objetivo y la propuesta de valor de BodeGo. Estas actividades contribuyeron a expresar conceptos de manera comprensible y establecer una visión compartida del proyecto. <br><br> **TB1:** Durante el desarrollo del Frontend Web, fortalecimos nuestra capacidad para comunicar avances técnicos, explicar funcionalidades y compartir observaciones sobre los diferentes módulos de la aplicación. La comunicación entre los integrantes facilitó la coordinación de los componentes y la identificación de aspectos que requerían ajustes. <br><br> **AV2:** Durante la tercera etapa, continuamos desarrollando nuestra comunicación oral al explicar las correcciones del Frontend y los avances de la primera versión del Backend REST. El intercambio de información sobre reglas de negocio, servicios y dependencias permitió mejorar la comprensión técnica entre los integrantes y practicar la explicación de decisiones de ingeniería con un lenguaje adecuado para diferentes audiencias. <br><br> **TB2:** Durante esta etapa, fortalecimos nuestra capacidad de comunicación oral al compartir los resultados de la etapa final del Backend de BodeGo, explicar sus servicios REST y presentar las evidencias obtenidas mediante Swagger UI. Las coordinaciones sobre alertas, auditoría, recomendaciones, ofertas, gestión de usuarios y autenticación nos permitieron expresar conceptos técnicos con claridad y mantener una comprensión compartida de los avances del proyecto. |
| **Comunica por escrito con efectividad a diferentes rangos de audiencia.** | **Caldas Bravo, Mateo** <br><br> **AV1:** Colaboré en la elaboración y revisión de la documentación inicial de BodeGo, especialmente en la descripción de la problemática, la propuesta de valor y los objetivos del proyecto. Procuré organizar las ideas de manera clara para que el informe pudiera ser comprendido tanto por los integrantes del equipo como por los lectores externos. <br><br> **TB1:** Contribuí a la documentación de las funcionalidades del Frontend relacionadas con el Dashboard Administrativo y la gestión de productos y lotes. Participé en la organización de la información necesaria para describir los avances del Sprint 2 y mantener coherencia entre los requisitos y las vistas desarrolladas. <br><br> **AV2:** Colaboré en la actualización de la información técnica correspondiente a las correcciones del Frontend y al desarrollo del Backend. Contribuí a describir los avances relacionados con las operaciones de inventario, movimientos y ajustes de stock, procurando que las explicaciones utilizaran terminología consistente y mantuvieran relación con las User Stories y Technical Stories correspondientes. <br><br> **TB2:** Contribuí a actualizar el capítulo 5.2.4, organizando las actividades del Sprint Backlog y documentando los servicios de alertas y auditoría mediante tablas de endpoints, parámetros y respuestas. Procuré mantener la trazabilidad entre las historias, las tareas y las evidencias presentadas mediante Swagger UI. <br><br> **Saravia Hiso, Johan Alvaro** <br><br> **AV1:** Contribuí a organizar la información obtenida durante el análisis de los usuarios objetivo y sus necesidades. Participé en la elaboración de descripciones relacionadas con los procesos de inventario de los minimarkets, procurando utilizar un lenguaje claro y comprensible dentro de la documentación del proyecto. <br><br> **TB1:** Colaboré en el registro y descripción de los avances del Frontend relacionados con los movimientos de inventario y la consulta de productos y lotes. Procuré mantener claridad en las explicaciones para que las funcionalidades pudieran relacionarse con los requisitos previamente definidos. <br><br> **AV2:** Contribuí a la documentación técnica de los avances del Backend, considerando las funcionalidades de registro de lotes, disponibilidad de inventario y las reglas asociadas al stock. También participé en la revisión de las descripciones relacionadas con los ajustes del Frontend, buscando mantener consistencia entre los conceptos utilizados en la interfaz y en los servicios REST. <br><br> **TB2:** Participé en la revisión de la documentación correspondiente a la gestión REST de usuarios y a la infraestructura del Backend. Colaboré en la descripción de las evidencias de configuración y despliegue, procurando que los pasos y las capturas fueran comprensibles y coherentes con la versión del proyecto. <br><br> **Chavez Sandoval, Dany Yohel** <br><br> **AV1:** Colaboré en la documentación de la propuesta tecnológica de BodeGo, aportando descripciones sobre los componentes necesarios para el funcionamiento de la plataforma. Procuré expresar los conceptos técnicos de manera ordenada para facilitar su comprensión y posterior utilización durante el desarrollo. <br><br> **TB1:** Participé en la elaboración y revisión de la documentación correspondiente al Dashboard Administrativo y los avances generales del Frontend. Organicé información técnica sobre las funcionalidades desarrolladas, procurando mantener una redacción coherente con los requisitos del proyecto y la estructura del informe. <br><br> **AV2:** Contribuí a la documentación de los avances del Backend, incluyendo aspectos de su organización técnica, los servicios relacionados con monitoreo y recomendaciones estratégicas y sus dependencias con otros módulos. También colaboré en la revisión de información sobre las correcciones del Frontend, utilizando una terminología adecuada para describir las responsabilidades de los componentes y facilitar la comprensión de su funcionamiento. <br><br> **TB2:** Colaboré en la documentación de los servicios de recomendaciones y ofertas estratégicas, describiendo sus operaciones REST y organizando ejemplos de solicitudes y respuestas. También participé en la redacción de las evidencias de desarrollo y ejecución, utilizando terminología técnica consistente con Swagger UI y las historias del Sprint 4. <br><br> **Blanco Medina, Jhorch Jhoseff** <br><br> **AV1:** Participé en la revisión de la documentación inicial, proponiendo mejoras en la descripción de las funcionalidades y características principales de BodeGo. Procuré que las ideas estuvieran expresadas con claridad y que los apartados mantuvieran coherencia con la problemática identificada. <br><br> **TB1:** Contribuí a la descripción de los avances relacionados con la gestión de accesos, roles, permisos e inventario dentro del Frontend. Participé en la revisión de la información necesaria para explicar las funcionalidades y sus relaciones con los requisitos de la plataforma. <br><br> **AV2:** Colaboré en la documentación de los avances de los servicios REST de productos, categorías y operaciones de inventario. Participé en la revisión de descripciones técnicas sobre solicitudes, respuestas y validaciones del Backend, procurando mantener correspondencia con las historias del Product Backlog y distinguir las funcionalidades desarrolladas de aquellas pendientes de revisión o pruebas. <br><br> **TB2:** Contribuí a la documentación de la autenticación JWT, los roles y las medidas de protección de acceso del Backend. Participé en la revisión del historial de commits y de las evidencias técnicas, procurando describir de manera precisa los servicios y las configuraciones utilizados en la entrega final. <br><br> **Trejo Espejo, Giordano Sebastian del Ángel** <br><br> **AV1:** Participé en la organización y revisión de la documentación inicial del proyecto, contribuyendo a mantener una estructura comprensible y coherente entre los apartados. Presté atención a la presentación escrita de las ideas y a su relación con los objetivos de BodeGo. <br><br> **TB1:** Colaboré en la descripción de las funcionalidades relacionadas con los conteos físicos y las vistas de reportes y gestión de negocios. Participé en la revisión del contenido del informe, buscando que los avances del Frontend estuvieran explicados de manera organizada y comprensible. <br><br> **AV2:** Contribuí a organizar la documentación sobre el desarrollo del Backend relacionado con conteos físicos, diferencias de inventario y solicitudes de corrección. Participé en la revisión de las explicaciones técnicas y de los ajustes del Frontend, procurando mantener una relación clara entre las reglas de negocio, los servicios REST y las funcionalidades previstas para los usuarios. <br><br> **TB2:** Colaboré en la organización y revisión de los apartados finales del informe, especialmente en la presentación de indicadores, reportes y evidencias de colaboración mediante GitHub Insights. Procuré mantener una redacción uniforme, una estructura clara y correspondencia entre la planificación del Sprint 4 y la documentación presentada. | **AV1:** Durante la primera entrega, fortalecimos nuestras habilidades de comunicación escrita mediante la elaboración del informe inicial, la descripción de la problemática, el análisis de los usuarios y la documentación de la solución propuesta. La organización de las ideas permitió presentar información comprensible sobre el alcance y los objetivos de BodeGo. <br><br> **TB1:** Durante la segunda entrega, mejoramos nuestra capacidad para documentar avances de desarrollo mediante la descripción de las funcionalidades del Frontend y su relación con las User Stories. La documentación escrita facilitó el seguimiento de las actividades y permitió comunicar de forma estructurada las características de la aplicación. <br><br> **AV2:** Durante la tercera etapa, continuamos desarrollando la comunicación escrita mediante la actualización de la documentación de BodeGo, incorporando información sobre las correcciones del Frontend y la construcción de la primera versión del Backend REST. La descripción de los componentes, las reglas de negocio y los avances de implementación contribuyó a mejorar la claridad técnica del informe y a mantener la trazabilidad entre los requisitos, la arquitectura y el desarrollo realizado. <br><br> **TB2:** Durante esta etapa, consolidamos nuestras habilidades de comunicación escrita mediante la actualización del informe final de BodeGo. La documentación del Sprint 4, las tablas de servicios REST, los ejemplos de solicitudes y respuestas y las evidencias de GitHub, Swagger UI y Render nos permitieron comunicar de forma estructurada los resultados del Backend y mantener coherencia entre los requisitos, el desarrollo y la presentación del proyecto. |

---

---

# Capítulo I: Introducción
## 1.1. Startup Profile

### 1.1.1. Descripción de la Startup

**Nombre del Startup:** Proxy  

**Nombre del Producto:** BodeGo  

**Enfoque de Negocios:** Aplicación web para la gestión integral de inventario, mermas y control operativo interno en minimarkets.  

**Propuesta de Valor:** BodeGo es una solución web de gestión interna que optimiza el control de stock y reduce las mermas por productos perecibles mediante un sistema de doble rol operativo. La plataforma permite al Administrador visualizar reportes, configurar el sistema y lanzar ofertas estratégicas, mientras que facilita al Empleado la actualización rápida de stock y el registro de las operaciones diarias en el punto de venta.  

**Mercado Objetivo:** El producto está dirigido al personal operativo y directivo de minimarkets, dividiendo a sus usuarios en dos segmentos clave: Administradores (dueños o gestores del negocio) y Empleados (personal de atención y almacén).


### 1.1.2. Perfiles de integrantes del equipo
| **Mateo Caldas Bravo (U20241G404)** |
| :--- |
| Soy un estudiante de 19 años cursando el quinto ciclo de la carrera de Ingeniería de Software. Considero que mi capacidad de tener un enfoque analítico y la eficiencia de desarrollar una solución eficiente. Mis habilidades blandas me permiten empatizar con los usuarios y acompañado de mi resiliencia, compromiso y productividad me permiten realizar propuestas mas estructuradas y optimas. |
| ![Foto Mateo](https://github.com/SirEthan04/Proxy_Open_Source/blob/main/Recursos/images/mateofoto.jpg) |

| **Johan Alvaro Saravia Hiso (U202421082)** |
| :--- |
| Soy un estudiante de 20 años actualmente en el quinto ciclo de la carrera de Ingeniería de Software. Me considero una persona responsable y comprometida con los demás, especialmente al trabajar en equipo. Tengo facilidad para analizar problemas y buscar soluciones prácticas. Además, procuro escuchar y comprender las ideas de mis compañeros para lograr un buen trabajo en conjunto. |
| ![Foto Johan](https://github.com/SirEthan04/Proxy_Open_Source/blob/main/Recursos/images/johanfoto.jpg) |

| **Chavez Sandoval, Dany Yohel (U20241G610)** |
| :--- |
| Soy un estudiante de 20 años actualmente en el quinto ciclo de la carrera de Ingeniería de Software. Me considero una persona responsable y comprometida con los demás, especialmente al trabajar en equipo. Tengo facilidad para analizar problemas y buscar soluciones prácticas. Además, procuro escuchar y comprender las ideas de mis compañeros para lograr un buen trabajo en conjunto. |
| ![Flujo Dany](https://github.com/SirEthan04/Proxy_Open_Source/blob/main/Recursos/images/danyfoto.jpg) |

| **Blanco Medina, Jhorch Jhoseff (U20241F385)** |
| :--- |
| Soy un estudiante de 20 años actualmente en el quinto ciclo de la carrera de Ingeniería de Software. Me considero una persona responsable y comprometida con los demás, especialmente al trabajar en equipo. Tengo facilidad para analizar problemas y buscar soluciones prácticas. Además, procuro escuchar y comprender las ideas de mis compañeros para lograr un buen trabajo en conjunto. |
| ![Foto Jhorch](https://github.com/SirEthan04/Proxy_Open_Source/blob/main/Recursos/images/jhorch%20foto.jpg) |

| **Trejo Espejo, Giordano Sebastian del Ángel (U202316162)** |
| :--- |
| Soy un estudiante de 20 años actualmente en el quinto ciclo de la carrera de Ingeniería de Software. Me considero una persona responsable y comprometida con los demás, especialmente al trabajar en equipo. Tengo facilidad para analizar problemas y buscar soluciones prácticas. Además, procuro escuchar y comprender las ideas de mis compañeros para lograr un buen trabajo en conjunto. |
| ![Foto Gio](https://github.com/SirEthan04/Proxy_Open_Source/blob/main/Recursos/images/giofoto.jpg) |

## 1.2. Solution Profile
### 1.2.1 Antecedentes y problemática

En el sector del comercio minorista, específicamente en los minimarkets, la gestión operativa se realiza de manera empírica y manual. Esta falta de digitalización genera una baja visibilidad sobre el estado real de los inventarios, impactando directamente en la rentabilidad del negocio debido a la acumulación de mermas y a una deficiente comunicación interna entre el personal.

**Técnica de las 5 'W's y 2 'H's:**

**Who (¿Quién?):** Personal operativo y directivo de los minimarkets, dividido en dos roles clave: Administradores (dueños o gestores) y Empleados (personal de atención y almacén).  

**What (¿Qué?):** Deficiente gestión del inventario perecible que ocasiona mermas por productos vencidos, sumado a la falta de un sistema centralizado de control operativo y actualización de stock en tiempo real.  

**Where (¿Dónde?):** En las instalaciones, almacenes y puntos de venta de los minimarkets de Lima Metropolitana.  

**When (¿Cuándo?):** Ocurre de forma continua durante la operación diaria, intensificándose al momento de la recepción de mercadería, el despacho en caja y la rotación de productos en anaqueles.  

**Why (¿Por qué?):** Debido a la ausencia de herramientas digitales accesibles para el control de stock, la falta de asignación de permisos según el rol operativo y la dependencia de métodos manuales para identificar fechas de vencimiento y registrar operaciones.  

**How (¿Cómo?):** El Administrador gestiona el negocio sin visibilidad centralizada de reportes ni capacidad para lanzar ofertas estratégicas de liquidación. A su vez, el Empleado realiza el control de inventario mediante anotaciones físicas o de memoria, lo que dificulta detectar a tiempo los productos próximos a caducar e impide mantener el stock actualizado durante la jornada.  

**How Much (¿Cuánto?):** Pérdidas económicas constantes para el minimarket por mermas no detectadas a tiempo, descuadres de stock en el punto de venta y una reducción en el margen de ganancia al no poder liquidar estratégicamente la mercadería de baja rotación.

### 1.2.2 Lean UX Process
#### 1.2.2.1. Lean UX Problem Statements
Actualmente, los minimarkets presentan dificultades para mantener un control adecuado de su inventario debido al uso de registros manuales o herramientas poco especializadas. Esto ocasiona diferencias en el stock, poca visibilidad sobre los productos disponibles y dificultades para identificar productos próximos a vencer.

Los Administradores necesitan contar con información centralizada que les permita supervisar el inventario, consultar reportes y tomar decisiones frente a posibles mermas. Por otro lado, los Empleados necesitan una forma rápida y sencilla de actualizar el stock y registrar las operaciones realizadas durante la jornada.

BodeGo busca solucionar esta problemática mediante una plataforma web que centralice la gestión del inventario, permita controlar productos perecibles y diferencie las funcionalidades disponibles para Administradores y Empleados.

#### 1.2.2.2. Lean UX Assumptions

##### Business Assumptions

1. Existe una necesidad de mejorar la gestión de inventario en minimarkets que actualmente utilizan procesos manuales.
2. La reducción de mermas por productos vencidos puede generar un beneficio económico para el negocio.
3. Una plataforma web puede facilitar la gestión interna sin requerir herramientas especializadas.
4. La separación de funcionalidades entre Administradores y Empleados puede mejorar el control operativo.

##### User Assumptions

1. Los Administradores necesitan conocer rápidamente el estado general del inventario.
2. Los Administradores necesitan identificar productos próximos a vencer para tomar decisiones oportunas.
3. Los Empleados necesitan actualizar el stock de manera rápida y sencilla.
4. Los Empleados prefieren una interfaz simple para realizar sus tareas operativas.
5. Ambos usuarios necesitan acceder únicamente a las funcionalidades relacionadas con su rol.

##### Business Outcome Assumptions

1. Reducción de productos que vencen sin ser detectados previamente.
2. Mayor frecuencia de actualización del stock.
3. Disminución del uso de registros manuales para controlar el inventario.
4. Mayor visibilidad del estado del inventario para los Administradores.

##### User Outcome and Benefit Assumptions

1. Los Administradores podrán tener mayor control sobre el inventario y las mermas.
2. Los Administradores podrán tomar decisiones utilizando información organizada y actualizada.
3. Los Empleados podrán registrar cambios en el inventario con mayor facilidad.
4. Los Empleados podrán identificar rápidamente productos que requieren atención.
5. Ambos usuarios reducirán su dependencia de registros manuales.

##### Feature Assumptions

1. Un sistema de gestión de inventario permitirá mantener actualizado el stock de productos.
2. Las alertas de vencimiento permitirán identificar productos perecibles antes de que se conviertan en mermas.
3. Un dashboard con reportes permitirá al Administrador conocer rápidamente el estado del inventario.
4. La gestión de ofertas permitirá al Administrador impulsar la salida de productos próximos a vencer.
5. Un sistema de roles permitirá diferenciar las acciones disponibles para Administradores y Empleados.

#### 1.2.2.3. Lean UX Hypothesis Statements

##### Hypothesis Statement 1

Creemos que si implementamos un sistema de gestión de inventario, entonces los Administradores y Empleados podrán mantener el stock actualizado con mayor facilidad, reduciendo las diferencias entre el inventario registrado y el inventario disponible.

##### Hypothesis Statement 2

Creemos que si implementamos alertas para productos próximos a vencer, entonces los Administradores y Empleados podrán identificarlos con anticipación y reducir la cantidad de productos que se convierten en mermas.

##### Hypothesis Statement 3

Creemos que si proporcionamos un dashboard con reportes del inventario, entonces los Administradores podrán conocer rápidamente el estado del negocio y tomar decisiones utilizando información organizada.

##### Hypothesis Statement 4

Creemos que si implementamos una funcionalidad para crear ofertas sobre productos próximos a vencer, entonces los Administradores podrán promover su salida antes de que estos productos se conviertan en pérdidas.

##### Hypothesis Statement 5

Creemos que si implementamos un sistema de roles para Administradores y Empleados, entonces cada usuario podrá acceder únicamente a las funcionalidades correspondientes a sus responsabilidades, mejorando el control de las operaciones.

#### 1.2.2.4. Lean UX Canvas

<table>
<tr>
<td width="33%" valign="top">

### Business Problem

Actualmente, los minimarkets presentan dificultades para mantener un control adecuado de su inventario debido al uso de registros manuales o herramientas poco especializadas.

Esto genera diferencias entre el stock registrado y el stock real, poca visibilidad sobre los productos disponibles y dificultades para identificar productos próximos a vencer.

Como consecuencia, los Administradores tienen dificultades para supervisar el negocio y tomar decisiones oportunas, mientras que los Empleados presentan complicaciones para mantener actualizado el inventario durante las operaciones diarias.

---

### Users

- **Administradores:** dueños o gestores del minimarket encargados de supervisar el inventario, revisar reportes, configurar el sistema y tomar decisiones sobre productos y ofertas.

- **Empleados:** personal de atención y almacén encargado de actualizar el stock, registrar operaciones y controlar los productos durante la jornada.

</td>

<td width="34%" valign="top">

### Solutions

- **Gestión centralizada de inventario**, permitiendo registrar, consultar y actualizar la información de los productos.

- **Control de productos perecibles**, facilitando la identificación de productos próximos a vencer.

- **Alertas de vencimiento** que permitan actuar antes de que los productos se conviertan en mermas.

- **Dashboard y reportes** para que el Administrador pueda visualizar información relevante sobre el inventario.

- **Gestión de ofertas** para productos próximos a vencer o con poca rotación.

- **Sistema de roles y permisos**, diferenciando las funcionalidades disponibles para Administradores y Empleados.

</td>

<td width="33%" valign="top">

### Business Outcomes

- Reducir la cantidad de productos que vencen sin ser identificados previamente.

- Incrementar la frecuencia de actualización del inventario.

- Disminuir la dependencia de registros manuales.

- Mejorar la visibilidad del estado del inventario.

- Facilitar la toma de decisiones relacionadas con stock, mermas y productos próximos a vencer.

---

### User Outcomes & Benefits

- **Administradores:** mayor control y visibilidad del inventario, acceso a información organizada y mejor capacidad para tomar decisiones.

- **Empleados:** mayor facilidad para actualizar el stock, identificar productos que requieren atención y registrar operaciones.

- Reducción del esfuerzo requerido para realizar tareas relacionadas con el control del inventario.

- Mayor claridad sobre las funciones correspondientes a cada usuario.

</td>
</tr>
</table>

<br>

<table>
<tr>
<td width="34%" valign="top">

### Hypothesis

Creemos que si BodeGo proporciona una plataforma web que centralice el control del inventario, permita identificar productos próximos a vencer y diferencie las funciones de Administradores y Empleados, entonces será posible mejorar la gestión operativa del minimarket y reducir las pérdidas relacionadas con productos perecibles.

Consideraremos que esta propuesta genera resultados positivos cuando los usuarios logren mantener el stock actualizado con mayor frecuencia, identificar productos próximos a vencer antes de que se conviertan en mermas y reducir su dependencia de registros manuales.

</td>

<td width="33%" valign="top">

### What's the most important thing we need to learn first?

- ¿Los problemas relacionados con el control del stock ocurren con suficiente frecuencia en los minimarkets?

- ¿La pérdida de productos por vencimiento representa una preocupación importante para los Administradores?

- ¿Los Empleados estarían dispuestos a utilizar una plataforma web para registrar y actualizar el inventario?

- ¿Las alertas de vencimiento aportarían valor durante las operaciones diarias del minimarket?

</td>

<td width="33%" valign="top">

### What's the least amount of work we need to do to learn the next most important thing?

- Realizar entrevistas a Administradores y Empleados de minimarkets para conocer sus procesos actuales.

- Desarrollar un prototipo de baja fidelidad con las principales funciones de BodeGo.

- Realizar pruebas de usuario enfocadas en tareas como actualizar stock, buscar productos e identificar productos próximos a vencer.

- Recopilar comentarios de los usuarios para validar o modificar los supuestos planteados.

</td>
</tr>
</table>

## 1.3. Segmentos objetivo

BodeGo está dirigido al personal involucrado en la gestión y operación de minimarkets de Lima Metropolitana. Para el desarrollo de la solución se consideran dos segmentos principales: los **Administradores**, responsables de supervisar y gestionar el negocio, y los **Empleados**, encargados de las actividades operativas relacionadas con el inventario, almacén y atención.

### Segmento: Administradores de minimarkets

Este segmento está conformado por dueños, administradores o encargados de minimarkets que necesitan mantener control sobre el inventario, las mermas y las operaciones realizadas dentro del establecimiento.

- **Aspectos Demográficos:**
  - Edad: 31 a 60 años.
  - Nivel educativo: Secundaria completa, formación técnica o universitaria.
  - Ocupación: Dueños, administradores o gestores de minimarkets.
  - Nivel tecnológico: Medio, con uso frecuente de smartphones, computadoras y aplicaciones de gestión o comunicación.

- **Aspectos Geográficos:**
  - Ubicación: Lima Metropolitana.
  - Zona geográfica: Distritos urbanos con presencia de minimarkets y comercios minoristas.
  - Acceso: Usuarios con conexión a internet y acceso a dispositivos móviles o computadoras.

- **Aspectos Psicográficos:**
  - Interés por mejorar la organización y rentabilidad de su negocio.
  - Buscan reducir pérdidas ocasionadas por productos vencidos o de baja rotación.
  - Valoran tener mayor control sobre el inventario y las actividades de sus empleados.
  - Interés en herramientas que faciliten la toma de decisiones.
  - Preferencia por soluciones sencillas que no compliquen las operaciones del negocio.

### Segmento: Empleados de minimarkets

Este segmento está compuesto por trabajadores encargados de realizar actividades operativas dentro del minimarket, como la recepción de mercadería, reposición de productos, atención al cliente y actualización del inventario.

- **Aspectos Demográficos:**
  - Edad: 18 a 45 años.
  - Nivel educativo: Secundaria completa, formación técnica o universitaria.
  - Ocupación: Personal de atención, caja, almacén o reposición.
  - Nivel tecnológico: Medio, familiarizados principalmente con smartphones y aplicaciones de uso cotidiano.

- **Aspectos Geográficos:**
  - Ubicación: Lima Metropolitana.
  - Zona geográfica: Minimarkets ubicados principalmente en zonas urbanas y comerciales.
  - Acceso: Personal con acceso a internet y dispositivos disponibles dentro del establecimiento.

- **Aspectos Psicográficos:**
  - Buscan realizar sus actividades de manera rápida y sencilla.
  - Valoran herramientas que reduzcan el trabajo manual y repetitivo.
  - Prefieren interfaces intuitivas y fáciles de aprender.
  - Necesitan acceder rápidamente a información sobre stock y productos.
  - Valoran tener claridad sobre las tareas y responsabilidades asignadas.

# Capítulo II: Requirements Elicitation & Analysis

## 2.1. Competidores

| Competidor | Descripción |
|---|---|
| **Bsale** | Es una plataforma de gestión comercial orientada a pequeñas y medianas empresas. Integra punto de venta, facturación electrónica, control de inventario en tiempo real y reportes. Cada venta o ingreso de mercadería puede actualizar automáticamente el stock, por lo que compite con BodeGo en el control y seguimiento del inventario. |
| **FácilVenta** | Es un software peruano dirigido a negocios como bodegas, minimarkets y tiendas. Integra punto de venta, facturación electrónica SUNAT y gestión de inventario. Para minimarkets incluye funciones como lector de códigos de barras, control de stock mínimo y alertas de productos próximos a vencer, por lo que es uno de los competidores más cercanos a la propuesta de BodeGo. |
| **Adiasoft** | Es un sistema ERP que cuenta con una solución específica para minimarkets, bodegas y retail. Ofrece punto de venta, inventario en tiempo real, códigos de barras, promociones, facturación electrónica, reportes y gestión de múltiples áreas del negocio. Se diferencia por tener un enfoque más amplio y empresarial que BodeGo. |
### 2.1.1. Análisis competitivo
| Competidor | Descripción |
|---|---|
| **Bsale** | Es una plataforma de gestión comercial orientada a pequeñas y medianas empresas. Integra punto de venta, facturación electrónica, control de inventario en tiempo real y reportes. Cada venta o ingreso puede actualizar automáticamente el stock. |
| **FácilVenta** | Es un software peruano dirigido a negocios como bodegas, minimarkets y tiendas. Integra punto de venta, facturación electrónica SUNAT y gestión de inventario. Para minimarkets incluye funciones como lector de códigos de barras, control de stock mínimo y alertas de productos próximos a vencer. |
| **Adiasoft** | Es un sistema ERP que cuenta con una solución específica para minimarkets, bodegas y retail. Ofrece punto de venta, inventario en tiempo real, códigos de barras, promociones, facturación electrónica, reportes y gestión de múltiples áreas del negocio. |
### 2.1.1. Análisis competitivo

| Categoría | Aspecto | **BodeGo** | **Bsale** | **FácilVenta** | **Adiasoft** |
|---|---|---|---|---|---|
| **Perfil** | **Overview** | BodeGo es una aplicación web pensada para ayudar a minimarkets a llevar un mejor control de su inventario. Busca facilitar tareas como registrar productos, controlar lotes, revisar vencimientos, registrar mermas. Además, diferencia las funciones que puede realizar un Administrador y un Empleado. | Bsale es una plataforma que reúne diferentes herramientas para manejar un negocio, como ventas, inventario, facturación electrónica y reportes. Permite que los movimientos realizados en el sistema actualicen el stock del negocio. | FácilVenta es un sistema peruano orientado a pequeños negocios como bodegas y minimarkets. Permite manejar ventas, inventario, facturación electrónica y productos próximos a vencer. | Adiasoft es un sistema de gestión empresarial que cuenta con soluciones para minimarkets y comercios. Permite manejar ventas, inventario, facturación, promociones y otras áreas del negocio. |
| **Perfil** | **Ventaja competitiva ¿Qué valor ofrece a los clientes?** | La principal propuesta de BodeGo es enfocarse en problemas comunes de los minimarkets, como diferencias de stock y productos que vencen sin ser detectados. Busca que el usuario pueda controlar lotes, recibir alertas y tomar acciones antes de que los productos se conviertan en pérdidas. | Su principal ventaja es que reúne varias funciones del negocio en una sola plataforma, permitiendo controlar ventas, inventario y facturación desde un mismo lugar. | Su ventaja es que está bastante orientado a bodegas y minimarkets peruanos. Incluye funciones útiles como control de vencimientos, códigos de barras, stock mínimo y facturación electrónica. | Su ventaja es la cantidad de funciones que ofrece. Puede ser utilizado por negocios que necesitan controlar no solo inventario y ventas, sino también otras áreas de la empresa. |
| **Perfil de Marketing** | **Mercado objetivo** | Dueños, administradores y empleados de minimarkets, especialmente pequeños y medianos negocios que necesitan mejorar el control de sus productos. Inicialmente se busca trabajar con minimarkets de Lima Metropolitana. | Pequeñas y medianas empresas que necesitan controlar ventas, inventario y facturación. | Bodegas, minimarkets, tiendas y pequeños o medianos comercios del Perú. | Minimarkets, tiendas, comercios retail y empresas que necesitan una herramienta de gestión más completa. |
| **Perfil de Marketing** | **Estrategias de marketing** | BodeGo podría promocionarse mediante redes sociales, una landing page, demostraciones del sistema y pruebas con minimarkets. La comunicación estaría enfocada principalmente en mostrar cómo el sistema puede ayudar a reducir pérdidas y facilitar el trabajo diario. | Promociona sus diferentes soluciones mediante su página web, demostraciones, contenido informativo y períodos de prueba para que los negocios conozcan la plataforma. | Utiliza su página web, demostraciones del sistema y contacto directo con los clientes. También destaca que su producto está pensado para negocios peruanos y cumple con requerimientos de SUNAT. | Promociona diferentes versiones de su sistema según el tamaño y tipo de negocio. También ofrece demostraciones y contacto con asesores para explicar las funcionalidades de la plataforma. |
| **Perfil de Producto** | **Productos & Servicios** | Control de productos, categorías, stock, lotes, fechas de vencimiento, mermas, alertas, ofertas, reportes, movimientos de inventario y gestión de usuarios según su rol. | Punto de venta, inventario, facturación electrónica, reportes, códigos de barras, clientes, caja y herramientas para ventas online. | Punto de venta, inventario, facturación electrónica SUNAT, códigos de barras, control de vencimientos, stock mínimo, compras, proveedores y reportes. | Punto de venta, inventario, códigos de barras, lotes, vencimientos, promociones, facturación electrónica, reportes y otros módulos empresariales. |
| **Perfil de Producto** | **Precios & Costos** | Se propone comenzar con un precio aproximado de **S/80 al mes** para un minimarket. La idea sería mantener un precio accesible mientras BodeGo se encuentra en crecimiento. | Sus planes se encuentran aproximadamente desde **S/189 mensuales**, aumentando según las herramientas y características que necesite el negocio. | Cuenta con planes aproximadamente desde **S/140 mensuales**, con opciones de mayor precio que incluyen más características y capacidad. | Cuenta con diferentes planes según las necesidades del negocio, desde opciones básicas hasta planes más completos que pueden superar los **S/300 mensuales**. |
| **Perfil de Producto** | **Canales de distribución (Web y/o Móvil)** | BodeGo funcionará principalmente como una aplicación web responsiva, por lo que podrá utilizarse desde una computadora, tablet o celular mediante un navegador. | Se puede utilizar desde la web y también cuenta con opciones para dispositivos móviles. | Puede ser utilizado desde computadoras y diferentes dispositivos para realizar operaciones del negocio. | Su plataforma puede utilizarse mediante internet desde diferentes dispositivos dependiendo del servicio contratado. |
| **Análisis SWOT** | **Fortalezas** | Está pensado específicamente para los problemas de inventario de los minimarkets. Se enfoca en productos perecibles, vencimientos y mermas. También busca tener una interfaz sencilla y separar claramente las funciones del Administrador y del Empleado. | Es una plataforma conocida y con varias herramientas integradas. Cuenta con inventario, ventas, facturación electrónica y funciones móviles. | Está enfocado directamente en bodegas y minimarkets. Cuenta con control de vencimientos, códigos de barras, stock mínimo y facturación electrónica. | Cuenta con una gran variedad de funciones y puede cubrir diferentes áreas de un negocio desde una sola plataforma. |
| **Análisis SWOT** | **Debilidades** | BodeGo todavía está en desarrollo y no tiene reconocimiento en el mercado. Además, actualmente no busca cubrir funciones como facturación electrónica o un sistema completo de punto de venta. | Al contar con muchas funciones, puede ser más de lo necesario para un minimarket pequeño que solamente busca mejorar su inventario. Además, el costo puede ser elevado para algunos negocios pequeños. | Algunas funciones y capacidades dependen del plan contratado, por lo que un negocio puede necesitar pagar un plan mayor conforme crece. | Al ser un sistema más completo, puede resultar más complejo para un pequeño minimarket que solamente necesita controlar su inventario y operaciones básicas. |
| **Análisis SWOT** | **Oportunidades** | Muchos minimarkets todavía trabajan con cuadernos, Excel o registros poco organizados. Existe la oportunidad de ofrecer una herramienta sencilla y económica que ayude a reducir productos vencidos y errores de stock. | Puede continuar creciendo mediante nuevas integraciones, comercio electrónico y herramientas para empresas que venden por diferentes canales. | Puede seguir captando pequeños negocios que desean pasar de procesos manuales a una solución digital con facturación electrónica. | Puede crecer entre negocios que necesitan manejar varias sucursales o centralizar diferentes áreas dentro de un mismo sistema. |
| **Análisis SWOT** | **Amenazas** | Existen competidores que ya cuentan con experiencia, clientes y funciones similares. Además, algunos minimarkets podrían preferir soluciones que también incluyan facturación electrónica y punto de venta. | Existen soluciones más económicas y especializadas que pueden resultar más atractivas para pequeños negocios. | Tiene que competir con plataformas más conocidas y con otras soluciones locales que pueden ofrecer precios similares. | Los minimarkets pequeños pueden preferir soluciones más sencillas y económicas en lugar de utilizar un ERP con una gran cantidad de módulos. |

### 2.1.2. Estrategias y tácticas frente a competidores
BodeGo busca diferenciarse de Bsale, FácilVenta y Adiasoft siendo una opción más simple y pensada especialmente para minimarkets. La idea es que ayude a llevar un mejor control del stock, detectar productos que están por vencer y evitar pérdidas por mermas.
También se plantea que tenga un precio accesible, alrededor de **S/80 al mes**, y que pueda usarse desde computadora o celular. Además, cada usuario tendría funciones según su rol, para que el sistema sea más fácil de entender y usar.
Como parte de la estrategia, se realizarían pruebas con minimarkets para mostrar de forma clara cómo BodeGo puede ayudar a ahorrar tiempo, reducir errores y tener un mejor control de los productos.

## 2.2. Entrevistas
### 2.2.1. Diseño de entrevistas

### Preguntas para el Segmento 1: Administrador (Dueño / Gestor del Minimarket)

1. ¿Cómo realiza actualmente el control del stock de productos en su minimarket?
2. ¿Qué dificultades tiene para conocer la cantidad real de productos disponibles?
3. ¿Cómo identifica actualmente los productos que están próximos a vencer?
4. ¿Con qué frecuencia tiene pérdidas por productos vencidos o que no se venden a tiempo?
5. ¿Cómo se informa sobre los cambios de stock realizados por sus empleados?
6. ¿Qué información considera importante para controlar mejor el inventario de su negocio?
7. ¿Qué acciones realiza cuando detecta productos próximos a vencer o con poca rotación?
8. ¿Cómo decide cuándo aplicar descuentos o promociones a determinados productos?
9. ¿Con qué frecuencia encuentra diferencias entre el stock registrado y el stock real?
10. ¿Qué funciones le gustaría encontrar en un sistema digital para gestionar su inventario?

### Preguntas para el Segmento 2: Empleado (Personal Operativo / Atención y Almacén)

1. ¿Cómo registra actualmente las entradas y salidas de productos durante su jornada?
2. ¿Qué tan fácil le resulta conocer la cantidad disponible de un producto? 
3. ¿Cómo revisa o identifica los productos que están próximos a vencer?
4. ¿Qué hace cuando encuentra un producto vencido o cercano a su fecha de vencimiento? 
5. ¿En qué momentos del día suelen presentarse más errores en el control del inventario?
6. ¿Cómo comunica al administrador los cambios de stock o problemas con los productos?
7. ¿Qué dificultades tiene al momento de registrar la llegada de nueva mercadería?
8. ¿Con qué frecuencia encuentra diferencias entre el stock registrado y el stock disponible?
9. ¿Qué herramienta o función facilitaría el registro de productos durante su trabajo?
10. ¿Qué actividad relacionada con el inventario le parece más lenta o complicada de realizar?

### 2.2.2. Registro de entrevistas
### Segmento Administradores

| |
|---|
| ![Imagen de la entrevista](Recursos/images/Admin3-Entrevista.png) |
| **Nombres y apellidos:** Lucia <br>**Edad:** 28  <br>**Distrito:** San Martin de Porrez  <br>**Resumen de la entrevista:** Lucía, de 28 años, trabaja como administradora de un minimarket en San Martín de Porres. Ella comenta que el control del inventario se realiza mediante un sistema POS, reportes en Excel y conteos físicos en las góndolas y el almacén. Sin embargo, existen diferencias frecuentes entre el stock registrado en el sistema y la cantidad real de productos, principalmente porque algunos productos dañados o retirados no siempre son registrados correctamente. <br><br>El control de los productos próximos a vencer se realiza de forma manual, revisando las fechas y aplicando el método FEFO, que consiste en colocar adelante los productos que vencen primero. A pesar de esto, suelen tener pequeñas pérdidas semanales por productos vencidos, especialmente yogures, embutidos y pan de molde. Para reducir estas pérdidas, Lucía coloca los productos próximos a vencer en zonas más visibles y aplica descuentos cuando faltan pocos días para su vencimiento. <br><br>Además, la comunicación sobre incidencias del inventario se realiza mediante el sistema, guías de remisión y un grupo de WhatsApp. Lucía considera que sería muy útil contar con una aplicación móvil que permita escanear códigos de barras, revisar el stock, las fechas de vencimiento y los pedidos en camino, además de recibir alertas cuando un producto esté por agotarse o próximo a vencer. <br><br>**URL:** https://drive.google.com/file/d/1-8vfUZq2TVlsaK8B5TCyhvH-dXwfndUl/view?usp=drive_link |

| |
|---|
| ![Imagen de la entrevista](Recursos/images/Admin1-Entrevista.png) |
| **Nombres y apellidos:** Jimmy Ruiz <br>**Edad:** 31 <br>**Distrito:** San Juan de Lurigancho <br><br>**Resumen de la entrevista:**  <br>Jimmy, administrador de un pequeño minimarket, comenta que actualmente controla el inventario de forma mixta: registra diariamente los movimientos en un cuaderno y, al finalizar la semana, pasa la información a una plantilla de Excel. Sin embargo, uno de los principales problemas es que durante las horas de mayor venta no siempre se registran correctamente todos los productos, lo que genera diferencias entre el stock registrado y el stock real. <br><br>El control de los productos próximos a vencer se realiza de manera manual. Los trabajadores revisan los estantes y el almacén mientras reponen o limpian los productos. A pesar de estas revisiones, se presentan pérdidas una o dos veces al mes, principalmente en productos como lácteos y panes que pueden quedar poco visibles al fondo de los estantes. <br><br>Cuando un producto está próximo a vencer o tiene poca rotación, lo colocan cerca de la caja o en zonas más visibles para facilitar su venta. También aplican descuentos o promociones para intentar recuperar la inversión antes de que el producto venza. <br><br>Jimmy menciona que las diferencias de stock ocurren casi todas las semanas, especialmente en golosinas, galletas, cereales y gaseosas, debido a errores de registro o consumo del personal. <br><br>Finalmente, considera importante contar con un sistema digital, principalmente desde el celular, que permita recibir alertas automáticas de bajo stock y vencimientos, generar reportes de los productos más vendidos y conectarse con un lector de códigos de barras para registrar fácilmente productos, pérdidas o roturas. <br><br>**URL:** https://drive.google.com/file/d/1eAsgHwrdiH4P3uMjAwPBXgNagRQ5b_eY/view?usp=drive_link |

| |
|---|
| ![Imagen de la entrevista](Recursos/images/Admin2-Entrevista.png) |
| **Nombres y apellidos:** Silvia Bravo <br>**Edad:** 49  <br>**Distrito:** Independencia <br><br>**Resumen de la entrevista:**  <br>Silvia Bravo, de 49 años, participa en la administración de un minimarket y explica que el control del stock se realiza revisando y contando los productos disponibles. Una de las principales dificultades es que, en ocasiones, la cantidad real no coincide con la cantidad que deberían tener registrada, por lo que deben estar pendientes constantemente del inventario. <br><br>La identificación de productos próximos a vencer se realiza revisando manualmente las fechas de vencimiento. Las pérdidas por vencimiento ocurren con frecuencia, especialmente en productos como yogur, leche y panes, ya que tienen una duración más corta. Para mantenerse comunicados sobre los cambios en el inventario, utilizan principalmente WhatsApp y un registro donde anotan información importante, como las fechas de vencimiento y los productos que ingresan. <br><br>Cuando un producto está próximo a vencer o tiene poca rotación, realizan ofertas, por ejemplo, combinándolo con otro producto que sí tiene mayor salida y reduciendo el precio para facilitar su venta. Los descuentos se aplican principalmente cuando los productos están cerca de vencer. Finalmente, Silvia considera que sería útil contar con un sistema digital que envíe alertas sobre los productos próximos a vencer y que también brinde orientación sobre qué acciones tomar para evitar pérdidas. <br><br>**URL:** https://drive.google.com/file/d/1pg_DvKHgaqZ3YP34jLtGyl6jV7oni1yI/view?usp=drive_link |

### Segmento Empleados

| |
|---|
| ![Imagen de la entrevista](Recursos/images/Empleado3-Entrevista.png) |
| **Nombres y apellidos:** Joseph <br>**Edad:** 23 <br>**Distrito:** Puente Piedra <br><br>**Resumen:**  <br>Joseph trabaja en un minimarket realizando tareas de atención al cliente, registro de ventas, reposición de productos y control de almacén. Actualmente, las entradas y salidas de productos se registran manualmente en un cuaderno, lo que puede generar errores o confusiones, especialmente en las horas de mayor movimiento o cuando llega mercadería mientras se atiende a los clientes. <br><br>Para conocer el stock disponible, deben revisar y contar físicamente los productos en los estantes, lo cual puede resultar lento y complicado. La revisión de fechas de vencimiento también se realiza manualmente, generalmente cuando llega nueva mercadería. Si encuentran un producto vencido, lo retiran del estante y se lo comunican al administrador para evitar que llegue al cliente. <br><br>Joseph menciona que los errores en el inventario suelen ocurrir principalmente durante las horas de mayor venta, cuando hay más presión de trabajo. Los cambios de stock o problemas con los productos se comunican de forma verbal y mediante el cuaderno de registro. Además, considera que las tareas más tediosas son contar los productos y revisar uno por uno las fechas de vencimiento. <br><br>Finalmente, señala que sería útil contar con una herramienta digital sencilla que permita registrar entradas y salidas, consultar el stock disponible y facilitar el control del inventario, reduciendo así el tiempo y los errores del proceso manual. <br><br>**URL:** https://drive.google.com/file/d/1TD5vcQrjeOiQnoPlT7bziEpWkTBYGCBs/view?usp=drive_link |

| |
|---|
| ![Imagen de la entrevista](Recursos/images/Empleado2-Entrevista.png) |
| **Nombres y apellidos:** Andres Marzano <br>**Edad:** 20  <br>**Distrito:** San Juan de Lurigancho <br><br>**Resumen:**  <br>Andrés Marzano, de 20 años, tiene experiencia trabajando en atención al cliente y almacén. Explica que las entradas de productos se registraban después de verificar que la mercadería recibida coincidiera con la información del documento de entrega, para luego ingresarla en el sistema. Las salidas, por su parte, se registraban mediante boletas electrónicas. <br><br>Uno de los principales problemas era conocer con precisión la cantidad disponible de productos, especialmente cuando se trataba de artículos pequeños, ya que podían cometerse errores al contarlos. Esta tarea se volvía más complicada cuando, al mismo tiempo, tenían que atender a los clientes. <br><br>Para controlar los productos próximos a vencer, colocaban adelante los que tenían menor tiempo de vida útil y dejaban al fondo los productos recién llegados. Además, revisaban las fechas de vencimiento en los turnos de día y noche. Cuando un producto estaba cerca de vencer, trataban de darle prioridad a su venta; si ya quedaban pocos días y no se lograba vender, se registraba como merma para calcular las pérdidas. <br><br>Finalmente, Andrés señala que los mayores errores en el control del inventario se presentaban principalmente durante las mañanas, cuando había mayor cantidad de clientes y debían dividir su atención entre las ventas y las tareas de inventario. <br><br>**URL:** https://drive.google.com/file/d/1BCO2lHzXeeZyN7DED3hQVZv_ULh0Zdx2/view?usp=drive_link |

| |
|---|
| ![Imagen de la entrevista](Recursos/images/Empleado1-Entrevista.png) |
| **Nombres y apellidos:** Pablo Moreno <br>**Edad:** 20  <br>**Distrito:** Callao <br><br>**Resumen:**  <br>Pablo Moreno, empleado de un minimarket, explica que las entradas y salidas de productos se registran principalmente de forma manual y, en algunos casos, mediante Excel. Este proceso no siempre se actualiza de inmediato, por lo que a veces existen diferencias entre el stock registrado y la cantidad real disponible, especialmente en productos de alta rotación o durante las horas de mayor atención. La revisión de productos próximos a vencer también se realiza manualmente, verificando las fechas directamente en los productos. Cuando un producto está vencido se retira de la venta, mientras que los productos próximos a vencer pueden colocarse en zonas más visibles o venderse con descuento. Pablo también menciona que los errores suelen ocurrir cuando hay muchos clientes o cuando llega bastante mercadería al mismo tiempo. Los problemas de stock se comunican personalmente o por WhatsApp, aunque la información puede perderse entre tantos mensajes. Finalmente, considera que sería útil contar con un sistema digital accesible desde el celular o computadora que permita registrar entradas y salidas, actualizar el stock rápidamente y recibir alertas sobre productos próximos a vencer. <br><br>**URL:** https://drive.google.com/file/d/1_V2W7VMWYRneIBc2ZAb0kEKlw-TLDnwO/view?usp=drive_link |



### 2.2.3. Análisis de entrevistas

## Análisis para el segmento de Administradores
A partir de las entrevistas realizadas a Lucía, Jimmy y Silvia, se pudo ver que los tres tienen problemas parecidos al momento de manejar el inventario de sus minimarkets.
Uno de los problemas que más se repite es la **diferencia entre el stock registrado y el stock real**, ya que el **100 % de los entrevistados** mencionó que en algún momento las cantidades no coinciden. Esto puede pasar por errores al registrar productos, pérdidas, productos dañados o movimientos que no se anotan correctamente.
También se encontró que el **100 % controla las fechas de vencimiento de forma manual**, revisando los productos directamente en los estantes o en el almacén. Esto hace que algunos productos puedan pasar desapercibidos y terminar venciendo, sobre todo los lácteos, yogures, leche y panes.
Por otro lado, los tres entrevistados comentaron que tienen pérdidas por productos vencidos. Para tratar de evitarlo, suelen hacer descuentos, promociones u ofertas. Además, el **66,7 % mencionó que coloca estos productos en lugares más visibles**, como cerca de la caja, para que se vendan más rápido.
En cuanto a las herramientas que utilizan, se puede ver que combinan métodos como Excel, sistemas POS, registros manuales y WhatsApp. Sin embargo, todavía sienten que la información no siempre está actualizada o reunida en un solo lugar.
Respecto a una posible solución, el **100 % considera útil recibir alertas de productos próximos a vencer**. Además, el **66,7 % mostró interés en funciones como alertas de bajo stock, uso desde el celular y registro de productos mediante códigos de barras**.

## Análisis para el segmento de Empleados
A partir de las entrevistas realizadas a Joseph, Andrés y Pablo, se pudo identificar que los tres tienen dificultades con tareas relacionadas con el inventario y el almacén del minimarket.
Uno de los principales problemas es el **registro y control del stock**. El **66,7 % de los entrevistados** mencionó que las entradas y salidas se registran principalmente de forma manual, utilizando cuadernos o Excel. Aunque Andrés trabajaba con un sistema digital, también señaló que podían existir errores al momento de contar los productos.
Otro aspecto que se repite es que los errores suelen aparecer cuando existe mayor carga de trabajo. El **100 % mencionó que los problemas de inventario aumentan durante las horas con mayor cantidad de clientes o cuando llega mercadería**.
La revisión de las **fechas de vencimiento también se realiza manualmente en el 100 % de los casos**. Los trabajadores revisan directamente cada producto y, cuando detectan uno próximo a vencer, tratan de darle mayor prioridad en la venta.
En cuanto a la comunicación, los problemas relacionados con el stock suelen informarse de forma verbal, mediante registros escritos o por WhatsApp. Sin embargo, este proceso puede generar confusiones.
Respecto a una posible solución, el **66,7 % mencionó directamente que sería útil contar con una herramienta digital de gestión**. Entre las funciones más importantes se encuentran el **registro de entradas y salidas, consulta rápida del stock y alertas de productos próximos a vencer**.

## 2.3. Needfinding
### 2.3.1. User Personas

---
Administrador

![User Persona Administrador](Recursos/images/UserPersona-Administrador.jpg)

---
Empleado

![User Persona Empleado](Recursos/images/UserPersona-Empleado.jpg)

### 2.3.2. User Task Matrix
---
 Administradores

| Tareas identificadas | Frecuencia | Importancia | Evidencia / Justificación |
|---|---|---|---|
| Revisar el estado general del inventario | Alta | Alta | El administrador necesita conocer el stock disponible y detectar diferencias entre el inventario registrado y el real. |
| Supervisar productos próximos a vencer | Alta | Alta | Los productos perecibles pueden generar pérdidas si no se identifican y gestionan antes de su vencimiento. |
| Revisar alertas de stock y vencimientos | Alta | Alta | Permite detectar rápidamente productos con stock crítico, bajo nivel de existencias o próximos a caducar. |
| Consultar reportes e indicadores | Media | Alta | Los reportes ayudan a conocer mermas, movimientos y comportamiento del inventario para tomar mejores decisiones. |
| Aplicar promociones u ofertas | Media | Alta | Las ofertas permiten liquidar productos próximos a vencer o con baja rotación antes de que se conviertan en merma. |
| Revisar las operaciones realizadas por empleados | Alta | Media | El administrador necesita mantener control sobre ingresos, salidas y mermas registradas durante la jornada. |
| Gestionar productos y datos del inventario | Media | Alta | Es necesario registrar, editar y mantener actualizada la información de los productos disponibles. |
| Gestionar empleados y permisos | Baja | Media | El administrador debe controlar qué empleados tienen acceso al sistema y las acciones que pueden realizar según su rol. |
| Configurar parámetros de stock y vencimiento | Baja | Media | Permite adaptar las alertas y reglas de inventario a las necesidades particulares del minimarket. |
| Identificar productos con mayor cantidad de mermas | Media | Alta | Conocer qué productos generan más pérdidas facilita tomar decisiones sobre compras, rotación y promociones. |
---
 Empleados

| Tareas identificadas | Frecuencia | Importancia | Evidencia / Justificación |
|---|---|---|---|
| Registrar el ingreso de mercadería | Alta | Alta | La recepción de productos ocurre regularmente y debe registrarse para mantener actualizado el inventario. |
| Registrar salidas de productos | Alta | Alta | Las salidas modifican constantemente las cantidades disponibles y deben reflejarse correctamente en el stock. |
| Consultar el stock disponible | Alta | Alta | El empleado necesita conocer rápidamente cuántas unidades quedan sin realizar revisiones manuales del almacén. |
| Registrar productos dañados, vencidos o perdidos como merma | Media | Alta | Registrar las mermas permite mantener el stock real y conocer las pérdidas generadas durante la operación. |
| Revisar productos próximos a vencer | Alta | Alta | Permite detectar productos perecibles antes de que caduquen y comunicar la situación al administrador. |
| Consultar información de un producto | Alta | Media | Durante la jornada puede necesitar verificar cantidades, categoría, estado o información relacionada con un producto. |
| Actualizar el stock después de una operación | Alta | Alta | Mantener las cantidades actualizadas evita diferencias entre el inventario físico y el registrado en el sistema. |
| Revisar sus operaciones realizadas durante el día | Media | Media | El historial permite verificar que los ingresos, salidas y mermas hayan sido registrados correctamente. |
| Comunicar incidencias de inventario | Media | Alta | El empleado debe informar situaciones como stock crítico, productos dañados o inconsistencias encontradas durante su jornada. |
| Buscar productos dentro del inventario | Alta | Media | Una búsqueda rápida reduce el tiempo necesario para localizar información entre una gran cantidad de productos. |

### 2.3.3. User Journey Mapping

## Administrador

|  | Etapa 1 | Etapa 2 | Etapa 3 | Etapa 4 | Etapa 5 |
|---|---|---|---|---|---|
| **Title** | Supervisión inicial del negocio | Revisión del inventario | Detección de problemas | Toma de decisiones | Seguimiento de resultados |
| **User Goals** | Conocer el estado general del minimarket | Verificar stock y productos disponibles | Detectar stock crítico, mermas o vencimientos | Reducir pérdidas y mejorar la rotación | Comprobar si las acciones tomadas funcionaron |
| **Process** | Revisa ventas, stock y operaciones del día | Consulta cantidades y revisa productos | Identifica productos próximos a vencer o con poco stock | Aplica promociones, repone productos o toma acciones | Revisa reportes, movimientos y resultados |
| **Problems** | Información dispersa o poco actualizada | Diferencias entre stock registrado y real | Detección tardía de productos próximos a vencer | Falta de información para tomar decisiones rápidas | Dificultad para medir mermas y resultados |
| **Experience** | Expectativa | Atención | Preocupación | Decisión | Tranquilidad / Incertidumbre |
| **Ideas / Opportunities** | Dashboard con información resumida | Inventario actualizado y filtros | Alertas automáticas de stock y vencimiento | Recomendaciones y lanzamiento de ofertas | Reportes claros sobre inventario y mermas |

---

## Empleado

|  | Etapa 1 | Etapa 2 | Etapa 3 | Etapa 4 | Etapa 5 |
|---|---|---|---|---|---|
| **Title** | Inicio de la jornada | Recepción de mercadería | Actualización del inventario | Gestión de incidencias | Revisión de operaciones |
| **User Goals** | Conocer las tareas y estado del inventario | Registrar correctamente los productos recibidos | Mantener actualizado el stock durante el día | Registrar mermas y detectar productos próximos a vencer | Confirmar que sus operaciones fueron registradas correctamente |
| **Process** | Revisa productos, stock y pendientes | Recibe productos y verifica cantidades | Registra ingresos, salidas y consulta existencias | Informa o registra productos dañados, vencidos o faltantes | Consulta el historial de operaciones realizadas |
| **Problems** | Falta de información actualizada | Errores al registrar cantidades o lotes | Olvidar actualizar movimientos durante momentos de alta demanda | Dificultad para identificar vencimientos o comunicar incidencias | No saber si una operación fue registrada correctamente |
| **Experience** | Atención | Concentración | Presión | Preocupación | Alivio |
| **Ideas / Opportunities** | Dashboard simple con acciones rápidas | Registro sencillo de ingresos y lotes | Actualización rápida y automática del stock | Alertas y registro simplificado de mermas | Historial de operaciones fácil de consultar |

---

### 2.3.4. Empathy Mapping

## Administrador

![Empathy Map Administrador](Recursos/images/EmphathyMapping-Administrador.jpg)

## Empleado

![Empathy Map Empleado](Recursos/images/EmphathyMapping-Empleado.jpg)

## 2.4. Big Picture EventStorming

Nuestro equipo se enfocó en el dominio del negocio de los minimarkets, identificando los Domain Events más significativos a lo largo de la línea de tiempo operativo, desde que la mercadería ingresa al local hasta que es vendida o registrada como merma.
A continuación se identificaron los siguientes flujos principales a través de Domain Events.

![Big Picture EventStorming](Recursos/images/Bigpicture-eventstorming.png)

## 2.5. Ubiquitous Language

Para asegurar que entre los miembros del equipo y los stakeholders se comuniquen sin ambigüedades, se definieron los términos específicos correspondientes al Business Domain de BodeGo. Todos los términos tienen su nomenclatura en inglés.

- **Product:** Artículo físico que se comercializa en el minimarket. Contiene información general como nombre, código de barras y categoría.
- **Batch:** Conjunto de unidades de un mismo producto que ingresan al inventario en la misma fecha, también comparten la misma fecha de vencimiento.
- **Stock / Inventory:** Cantidad física actual disponible de un producto o lote específico dentro del minimarket.
- **Wastage:** Unidades de un producto que son retiradas del inventario, pudiendo ser por daño físico, vencimiento o robo.
- **Expiration Date:** Día límite establecido por el fabricante para el consumo seguro de un lote.
- **Threshold:** Límite preestablecido por el administrador que al ser sobrepasado, activa una alerta, como por ejemplo Stock mínimo o Días previos al vencimiento.
- **Inventory Movement:** Registro de auditoría que registra cualquier actualización en el Stock (Entrada, Salida, Ajuste o Merma).
- **Offer:** Descuento de precio aplicado a un lote específico que se encuentre próximo a su fecha de vencimiento para acelerar su rotación.
- **Role:** Conjunto de permisos asignados a un usuario, que puede ser Admin o Employee, que define a qué módulos y acciones tiene acceso dentro de BodeGo.

# Capítulo III: Requirements Specification

## 3.1. User Stories

## Épicas

| **EPIC-01** | **Presencia Digital y Landing Page** |
|-------------|---------------------------------------|
| **Descripción:** | **Como** visitante interesado en mejorar la gestión de un minimarket, **quiero** conocer la propuesta de valor, beneficios y funcionalidades de BodeGo mediante una Landing Page informativa **para** comprender cómo la plataforma puede ayudar a organizar el inventario y reducir pérdidas operativas. |

<br>

| **EPIC-02** | **Experiencia Frontend Web** |
|-------------|-------------------------------|
| **Descripción:** | **Como** administrador o empleado, **quiero** utilizar una aplicación web organizada con acceso a las principales funcionalidades de BodeGo **para** consultar información, navegar entre módulos y realizar mis actividades de manera sencilla y eficiente. |

<br>

| **EPIC-03** | **Catálogo e Inventario** |
|-------------|----------------------------|
| **Descripción:** | **Como** administrador o empleado autorizado, **quiero** gestionar categorías, productos, cantidades, lotes y fechas de vencimiento **para** mantener organizada y actualizada la información del inventario del minimarket. |

<br>

| **EPIC-04** | **Movimientos de Inventario** |
|-------------|--------------------------------|
| **Descripción:** | **Como** administrador o empleado, **quiero** registrar y consultar entradas, salidas, ajustes y mermas del inventario **para** mantener la trazabilidad de las operaciones y controlar los cambios realizados sobre las existencias. |

<br>

| **EPIC-05** | **Conteos Físicos de Inventario** |
|-------------|------------------------------------|
| **Descripción:** | **Como** administrador o empleado autorizado, **quiero** registrar conteos físicos y comparar las cantidades encontradas con las registradas en el sistema **para** identificar diferencias y mejorar la precisión del inventario. |

<br>

| **EPIC-06** | **Monitoreo y Alertas** |
|-------------|--------------------------|
| **Descripción:** | **Como** administrador, **quiero** consultar y gestionar alertas relacionadas con situaciones importantes del inventario, como stock bajo o productos vencidos, **para** detectar oportunamente condiciones que requieren atención. |

<br>

| **EPIC-07** | **Reportes y Dashboard** |
|-------------|---------------------------|
| **Descripción:** | **Como** administrador, **quiero** consultar indicadores y reportes relacionados con productos, inventario, movimientos y mermas **para** analizar el estado operativo del negocio y apoyar la toma de decisiones. |

<br>

| **EPIC-08** | **Gestión de Usuarios, Autenticación y Seguridad** |
|-------------|----------------------------------------------------|
| **Descripción:** | **Como** administrador o usuario registrado, **quiero** contar con mecanismos de gestión de usuarios, roles, autenticación, contraseñas y sesiones **para** proteger el acceso a la información y garantizar que cada usuario utilice únicamente las funcionalidades autorizadas. |

---

## User Stories

| **Epic / Story ID** | **Título** | **Descripción** | **Criterios de Aceptación** | **Relacionado con (Epic ID)** |
|---|---|---|---|---|
| US01 | Visualización de la Propuesta de Valor | **Como** visitante, **quiero** conocer la propuesta principal de BodeGo, **para** comprender cómo puede ayudar a mejorar la gestión de un minimarket. | **Scenario:** Consultar propuesta de valor<br><br>**Given** el visitante accede a la Landing Page.<br>**When** consulta la información principal de BodeGo.<br>**Then** obtiene información sobre el propósito y valor de la solución.<br><br>**Scenario:** Consultar información del producto<br><br>**Given** la información de BodeGo se encuentra disponible.<br>**When** el visitante consulta el contenido principal.<br>**Then** puede identificar el problema que busca solucionar la plataforma. | EPIC-01 |
| US02 | Consulta de Beneficios de BodeGo | **Como** visitante, **quiero** conocer los beneficios principales de BodeGo, **para** evaluar el valor que puede aportar a la gestión de mi negocio. | **Scenario:** Consultar beneficios<br><br>**Given** el visitante desea conocer las ventajas de BodeGo.<br>**When** consulta los beneficios del producto.<br>**Then** obtiene información relacionada con control de inventario, reducción de pérdidas y organización operativa.<br><br>**Scenario:** Comprender beneficios<br><br>**Given** existen beneficios publicados.<br>**When** el visitante los consulta.<br>**Then** puede identificar el valor proporcionado por la solución. | EPIC-01 |
| US03 | Presentación Informativa de Funcionalidades Principales | **Como** visitante, **quiero** conocer una descripción resumida de las funcionalidades de BodeGo, **para** comprender el alcance de la solución antes de explorar sus pantallas. | **Scenario:** Consultar funcionalidades descritas<br><br>**Given** el visitante accede a la sección de funcionalidades.<br>**When** revisa las tarjetas o descripciones de los módulos.<br>**Then** encuentra explicaciones de inventario, operaciones, alertas y reportes.<br><br>**Scenario:** Comprender el propósito de cada funcionalidad<br><br>**Given** se presentan las funcionalidades principales.<br>**When** el visitante consulta una descripción.<br>**Then** puede identificar para qué sirve el módulo sin necesitar una demostración visual. | EPIC-01 |
| US04 | Explicación del Funcionamiento de BodeGo | **Como** visitante, **quiero** conocer los pasos generales de uso de BodeGo, **para** entender el flujo de trabajo de un minimarket antes de utilizar la aplicación. | **Scenario:** Revisar el proceso general<br><br>**Given** el visitante consulta la sección Cómo funciona.<br>**When** revisa la secuencia de pasos.<br>**Then** identifica el registro de productos, el control del inventario y la revisión de indicadores.<br><br>**Scenario:** Diferenciar responsabilidades operativas<br><br>**Given** el visitante desea comprender quién realiza cada actividad.<br>**When** lee la explicación del funcionamiento.<br>**Then** distingue las tareas generales del Administrador y el Empleado. | EPIC-01 |
| US05 | Formulario de Contacto Comercial | **Como** visitante interesado, **quiero** enviar mis datos de contacto, **para** solicitar información adicional sobre BodeGo. | **Scenario:** Registrar solicitud válida<br><br>**Given** el visitante proporciona la información obligatoria válida.<br>**When** envía una solicitud de contacto.<br>**Then** la solicitud queda registrada correctamente.<br><br>**Scenario:** Rechazar información incompleta<br><br>**Given** faltan datos obligatorios.<br>**When** se intenta registrar la solicitud.<br>**Then** el sistema rechaza el registro incompleto. | EPIC-01 |
| US06 | Visualización del Dashboard Administrativo | **Como** Administrador, **quiero** consultar indicadores generales y movimientos recientes del negocio, **para** identificar rápidamente el estado operativo y las situaciones que requieren atención. | **Scenario:** Consultar indicadores del negocio<br><br>**Given** existen productos, lotes y registros operativos disponibles.<br>**When** el Administrador consulta el resumen del negocio.<br>**Then** obtiene indicadores de productos activos, lotes, stock bajo, vencimientos próximos y alertas pendientes.<br><br>**Scenario:** Consultar movimientos recientes<br><br>**Given** existen movimientos de inventario registrados.<br>**When** el Administrador consulta el resumen operativo.<br>**Then** obtiene los movimientos recientes asociados al negocio. | EPIC-02 |
| US07 | Navegación Funcional entre Módulos del Sistema | **Como** usuario de BodeGo, **quiero** desplazarme entre los módulos autorizados mediante las rutas de la aplicación, **para** acceder a mis actividades sin perder la navegación de trabajo. | **Scenario:** Acceder a un módulo disponible<br><br>**Given** el usuario tiene una sesión o perfil habilitado.<br>**When** elige un módulo del menú.<br>**Then** el sistema abre la ruta correspondiente al módulo autorizado.<br><br>**Scenario:** Mantener la navegación funcional<br><br>**Given** el usuario se encuentra dentro de la aplicación.<br>**When** cambia entre módulos habilitados.<br>**Then** puede continuar en la aplicación y conoce cuál es el módulo activo. | EPIC-02 |
| US08 | Visualización del Inventario | **Como** Administrador o Empleado, **quiero** consultar los productos registrados, **para** conocer el estado general del inventario. | **Scenario:** Consultar inventario existente<br><br>**Given** existen productos registrados.<br>**When** el usuario consulta el inventario.<br>**Then** obtiene la información disponible de los productos.<br><br>**Scenario:** Consultar inventario vacío<br><br>**Given** no existen productos registrados.<br>**When** el usuario consulta el inventario.<br>**Then** el sistema devuelve una colección vacía. | EPIC-02 |
| US09 | Consulta de Detalles de Productos y Lotes desde Inventario | **Como** Administrador o Empleado, **quiero** consultar el detalle de un producto y sus lotes desde el módulo de inventario, **para** revisar sus características y vencimientos sin iniciar una operación. | **Scenario:** Consultar detalle existente<br><br>**Given** existe un producto registrado y sus lotes asociados.<br>**When** el usuario abre su ficha desde inventario.<br>**Then** obtiene los datos del producto y de sus lotes correspondientes.<br><br>**Scenario:** Consultar detalle inexistente<br><br>**Given** el identificador del producto o lote no existe.<br>**When** el usuario intenta abrir el detalle.<br>**Then** el sistema informa que el recurso no está disponible. | EPIC-02 |
| US10 | Visualización de Operaciones | **Como** Empleado, **quiero** consultar las operaciones registradas, **para** revisar la actividad realizada sobre el inventario. | **Scenario:** Consultar operaciones existentes<br><br>**Given** existen operaciones registradas.<br>**When** el Empleado consulta las operaciones.<br>**Then** obtiene información sobre tipo, producto, cantidad y fecha.<br><br>**Scenario:** Consultar operaciones inexistentes<br><br>**Given** no existen operaciones registradas.<br>**When** se realiza la consulta.<br>**Then** el sistema devuelve una colección vacía. | EPIC-02 |
| US11 | Búsqueda y Filtrado de Productos | **Como** Administrador o Empleado, **quiero** buscar productos mediante criterios disponibles, **para** encontrar rápidamente la información que necesito. | **Scenario:** Buscar productos coincidentes<br><br>**Given** existen productos que cumplen el criterio indicado.<br>**When** el usuario realiza una búsqueda.<br>**Then** obtiene únicamente los productos coincidentes.<br><br>**Scenario:** Buscar sin coincidencias<br><br>**Given** ningún producto cumple el criterio indicado.<br>**When** el usuario realiza la búsqueda.<br>**Then** el sistema devuelve una colección vacía. | EPIC-02 |
| US12 | Visualización de Alertas | **Como** Administrador, **quiero** consultar alertas relacionadas con el inventario, **para** conocer situaciones que requieren atención. | **Scenario:** Consultar alertas existentes<br><br>**Given** existen alertas registradas.<br>**When** el Administrador consulta las alertas.<br>**Then** obtiene su información y estado correspondiente.<br><br>**Scenario:** Consultar sin alertas<br><br>**Given** no existen alertas registradas.<br>**When** el Administrador realiza la consulta.<br>**Then** el sistema devuelve una colección vacía. | EPIC-02 |
| US13 | Visualización de Reportes | **Como** Administrador, **quiero** consultar diferentes reportes, **para** analizar información relacionada con el inventario y las operaciones. | **Scenario:** Consultar tipo de reporte<br><br>**Given** existen datos operativos disponibles.<br>**When** el Administrador solicita un tipo de reporte.<br>**Then** obtiene la información correspondiente al reporte solicitado.<br><br>**Scenario:** Cambiar tipo de reporte<br><br>**Given** existen diferentes reportes disponibles.<br>**When** el Administrador solicita otro tipo de reporte.<br>**Then** obtiene la información correspondiente al nuevo criterio. | EPIC-02 |
| US14 | Gestión Visual de Productos | **Como** Administrador, **quiero** disponer de las acciones necesarias para gestionar productos, **para** mantener organizado el catálogo. | **Scenario:** Consultar acciones autorizadas<br><br>**Given** existe un producto registrado.<br>**When** el Administrador solicita gestionar su información.<br>**Then** dispone de las operaciones autorizadas sobre el producto.<br><br>**Scenario:** Restringir acción no autorizada<br><br>**Given** un usuario no posee autorización administrativa.<br>**When** intenta realizar una operación restringida.<br>**Then** el sistema rechaza la operación. | EPIC-02 |
| US15 | Gestión Visual de Registros de Negocios | **Como** Administrador, **quiero** registrar y consultar la información administrativa de los establecimientos, **para** mantener organizado el listado de negocios gestionados. | **Scenario:** Registrar establecimiento<br><br>**Given** el Administrador proporciona datos obligatorios válidos de un negocio.<br>**When** confirma el registro en el formulario de administración.<br>**Then** el establecimiento se incorpora al listado de negocios.<br><br>**Scenario:** Consultar establecimientos registrados<br><br>**Given** existen negocios en el módulo de administración.<br>**When** el Administrador revisa el listado.<br>**Then** obtiene sus datos de identificación sin cambiar automáticamente la sesión demostrativa. | EPIC-02 |
| US16 | Registro de Productos | **Como** Administrador, **quiero** registrar nuevos productos, **para** mantener actualizado el catálogo del negocio. | **Scenario:** Registrar producto válido<br><br>**Given** se proporcionan los datos obligatorios válidos.<br>**When** el Administrador registra el producto.<br>**Then** el producto queda disponible en el catálogo.<br><br>**Scenario:** Rechazar datos inválidos<br><br>**Given** existen datos obligatorios inválidos o incompletos.<br>**When** se intenta registrar el producto.<br>**Then** el sistema rechaza el registro. | EPIC-03 |
| US17 | Actualización de Productos | **Como** Administrador, **quiero** modificar la información de un producto, **para** mantener sus datos actualizados. | **Scenario:** Actualizar producto existente<br><br>**Given** existe el producto solicitado.<br>**When** el Administrador registra cambios válidos.<br>**Then** la información del producto queda actualizada.<br><br>**Scenario:** Actualizar producto inexistente<br><br>**Given** el producto solicitado no existe.<br>**When** se intenta modificarlo.<br>**Then** el sistema rechaza la operación. | EPIC-03 |
| US18 | Desactivación de Productos | **Como** Administrador, **quiero** desactivar productos que ya no se comercializan, **para** mantener vigente el catálogo sin perder su historial. | **Scenario:** Desactivar producto activo<br><br>**Given** existe un producto activo.<br>**When** el Administrador solicita desactivarlo.<br>**Then** el producto cambia a estado inactivo.<br><br>**Scenario:** Conservar historial del producto<br><br>**Given** el producto posee operaciones registradas.<br>**When** se desactiva.<br>**Then** sus registros históricos permanecen disponibles. | EPIC-03 |
| US19 | Asociación de Categorías Existentes a Productos | **Como** Administrador, **quiero** asignar a cada producto una categoría ya registrada, **para** mantener la clasificación del catálogo coherente. | **Scenario:** Asociar categoría disponible<br><br>**Given** el producto y la categoría seleccionada existen.<br>**When** el Administrador asigna la categoría al producto.<br>**Then** el producto queda relacionado con la categoría existente.<br><br>**Scenario:** Rechazar asociación inexistente<br><br>**Given** la categoría indicada no existe.<br>**When** se intenta asignarla a un producto.<br>**Then** el sistema rechaza la asociación sin crear una categoría nueva. | EPIC-03 |
| US20 | Registro de Lotes | **Como** Administrador o Empleado autorizado, **quiero** registrar lotes de productos, **para** controlar cantidades y fechas de vencimiento. | **Scenario:** Registrar lote válido<br><br>**Given** existe el producto asociado y los datos del lote son válidos.<br>**When** se registra el lote.<br>**Then** queda asociado correctamente al producto.<br><br>**Scenario:** Registrar lote con producto inexistente<br><br>**Given** el producto asociado no existe.<br>**When** se intenta registrar el lote.<br>**Then** el sistema rechaza la operación. | EPIC-03 |
| US21 | Consulta de Lotes y Vencimientos | **Como** usuario autorizado, **quiero** consultar los lotes de un producto, **para** conocer sus cantidades y fechas de vencimiento. | **Scenario:** Consultar lotes existentes<br><br>**Given** el producto posee lotes registrados.<br>**When** el usuario consulta sus lotes.<br>**Then** obtiene las cantidades y fechas correspondientes.<br><br>**Scenario:** Producto sin lotes<br><br>**Given** el producto no posee lotes registrados.<br>**When** se realiza la consulta.<br>**Then** el sistema devuelve una colección vacía. | EPIC-03 |
| US22 | Consulta de Disponibilidad de Inventario por Producto | **Como** Administrador o Empleado, **quiero** conocer la disponibilidad de un producto a partir de las existencias de sus lotes, **para** planificar operaciones y revisar su stock general. | **Scenario:** Consultar disponibilidad por producto<br><br>**Given** el producto posee lotes registrados con cantidades disponibles.<br>**When** el usuario solicita la información de existencias del producto.<br>**Then** puede conocer la disponibilidad a partir de los lotes asociados.<br><br>**Scenario:** Consultar producto sin existencias<br><br>**Given** los lotes del producto no tienen unidades disponibles.<br>**When** el usuario revisa la disponibilidad.<br>**Then** el sistema informa que no hay unidades disponibles para ese producto. | EPIC-03 |
| US23 | Registro de Entradas de Inventario | **Como** Empleado, **quiero** registrar entradas de productos, **para** reflejar el ingreso de mercadería al inventario. | **Scenario:** Registrar entrada válida<br><br>**Given** existe un lote válido y la cantidad ingresada es mayor que cero.<br>**When** el Empleado registra la entrada.<br>**Then** se crea el movimiento correspondiente.<br><br>**Scenario:** Registrar cantidad inválida<br><br>**Given** la cantidad ingresada no es válida.<br>**When** se intenta registrar la entrada.<br>**Then** el sistema rechaza la operación. | EPIC-04 |
| US24 | Registro de Salidas de Inventario | **Como** Empleado, **quiero** registrar salidas de productos, **para** mantener actualizado el inventario después de una operación. | **Scenario:** Registrar salida válida<br><br>**Given** existe disponibilidad suficiente.<br>**When** el Empleado registra la salida.<br>**Then** se crea el movimiento correspondiente.<br><br>**Scenario:** Registrar salida sin disponibilidad<br><br>**Given** la cantidad solicitada supera la disponible.<br>**When** se intenta registrar la salida.<br>**Then** el sistema rechaza la operación. | EPIC-04 |
| US25 | Validación de Disponibilidad al Confirmar Salidas | **Como** Empleado, **quiero** que se compruebe la cantidad realmente disponible antes de confirmar una salida, **para** evitar movimientos que dejen cantidades negativas. | **Scenario:** Confirmar salida permitida<br><br>**Given** la cantidad del lote es suficiente.<br>**When** se confirma una solicitud válida de salida.<br>**Then** el sistema registra el movimiento y actualiza la disponibilidad.<br><br>**Scenario:** Rechazar salida sin stock<br><br>**Given** la salida solicitada supera la disponibilidad actual del lote.<br>**When** se intenta confirmar la operación.<br>**Then** el sistema rechaza la salida sin modificar la cantidad almacenada. | EPIC-04 |
| US26 | Registro de Ajustes de Stock | **Como** Administrador, **quiero** registrar ajustes de stock a partir de diferencias identificadas en el inventario, **para** documentar y corregir discrepancias sin perder la trazabilidad. | **Scenario:** Registrar ajuste válido<br><br>**Given** existe un producto o lote y se identifica una diferencia que requiere ajuste.<br>**When** el Administrador registra el cambio con su cantidad y motivo.<br>**Then** el ajuste queda registrado con los datos necesarios para su seguimiento.<br><br>**Scenario:** Rechazar ajuste inválido<br><br>**Given** la cantidad proporcionada no cumple las reglas de inventario.<br>**When** se intenta registrar el ajuste.<br>**Then** el sistema rechaza la operación sin aplicar cambios inválidos. | EPIC-04 |
| US27 | Historial de Movimientos de Inventario | **Como** Administrador, **quiero** consultar los movimientos registrados, **para** conocer la trazabilidad del inventario. | **Scenario:** Consultar historial existente<br><br>**Given** existen movimientos registrados.<br>**When** el Administrador solicita el historial.<br>**Then** obtiene entradas, salidas y ajustes registrados.<br><br>**Scenario:** Consultar historial vacío<br><br>**Given** no existen movimientos registrados.<br>**When** se realiza la consulta.<br>**Then** el sistema devuelve una colección vacía. | EPIC-04 |
| US28 | Registro de Mermas | **Como** Empleado, **quiero** registrar productos dañados, vencidos o perdidos, **para** documentar las pérdidas del negocio. | **Scenario:** Registrar merma válida<br><br>**Given** existe el producto y la cantidad indicada es válida.<br>**When** el Empleado registra la merma.<br>**Then** la pérdida queda registrada correctamente.<br><br>**Scenario:** Registrar merma superior a disponibilidad<br><br>**Given** la cantidad de merma supera la disponible.<br>**When** se intenta registrar.<br>**Then** el sistema rechaza la operación. | EPIC-04 |
| US29 | Clasificación de Motivos de Merma | **Como** Administrador, **quiero** identificar el motivo de cada merma, **para** analizar las principales causas de pérdida. | **Scenario:** Registrar motivo de merma<br><br>**Given** existe una merma registrada.<br>**When** el Administrador asigna un motivo válido.<br>**Then** la merma conserva dicha clasificación.<br><br>**Scenario:** Consultar motivo registrado<br><br>**Given** existen mermas clasificadas.<br>**When** se realiza la consulta.<br>**Then** se obtiene el motivo asociado a cada registro. | EPIC-04 |
| US30 | Registro de Conteo Físico | **Como** usuario autorizado, **quiero** registrar un conteo físico, **para** comparar las existencias reales con las registradas en el sistema. | **Scenario:** Registrar conteo válido<br><br>**Given** existe un lote válido.<br>**When** el usuario registra la cantidad encontrada físicamente.<br>**Then** el conteo queda almacenado correctamente.<br><br>**Scenario:** Registrar cantidad inválida<br><br>**Given** la cantidad física proporcionada no es válida.<br>**When** se intenta registrar el conteo.<br>**Then** el sistema rechaza la operación. | EPIC-05 |
| US31 | Cálculo de Diferencia de Inventario | **Como** Administrador, **quiero** conocer la diferencia entre la cantidad registrada y la cantidad física, **para** identificar descuadres de inventario. | **Scenario:** Calcular diferencia<br><br>**Given** existe un conteo físico registrado.<br>**When** se compara la cantidad física con la cantidad registrada.<br>**Then** se obtiene la diferencia correspondiente.<br><br>**Scenario:** Cantidades coincidentes<br><br>**Given** ambas cantidades son iguales.<br>**When** se realiza la comparación.<br>**Then** la diferencia obtenida es cero. | EPIC-05 |
| US32 | Consulta del Historial de Conteos | **Como** Administrador, **quiero** consultar conteos físicos anteriores, **para** realizar seguimiento de las verificaciones del inventario. | **Scenario:** Consultar conteos existentes<br><br>**Given** existen conteos físicos registrados.<br>**When** el Administrador consulta el historial.<br>**Then** obtiene los registros correspondientes.<br><br>**Scenario:** Consultar sin conteos<br><br>**Given** no existen conteos físicos registrados.<br>**When** se realiza la consulta.<br>**Then** el sistema devuelve una colección vacía. | EPIC-05 |
| US33 | Registro de Solicitudes de Corrección | **Como** Empleado, **quiero** solicitar la revisión de una diferencia detectada en el inventario, **para** documentar posibles errores antes de que se realice una corrección. | **Scenario:** Registrar solicitud de corrección<br><br>**Given** existe una operación o conteo asociado a una discrepancia.<br>**When** el Empleado registra una solicitud con el motivo correspondiente.<br>**Then** la solicitud queda registrada con estado pendiente de revisión.<br><br>**Scenario:** Rechazar solicitud incompleta<br><br>**Given** la solicitud no contiene la información obligatoria.<br>**When** se intenta registrarla.<br>**Then** el sistema rechaza la solicitud y no crea un registro incompleto. | EPIC-05 |
| US34 | Revisión de Solicitudes de Corrección | **Como** Administrador, **quiero** aprobar o rechazar las solicitudes de corrección recibidas, **para** controlar las modificaciones solicitadas sobre el inventario. | **Scenario:** Aprobar solicitud pendiente<br><br>**Given** existe una solicitud de corrección pendiente.<br>**When** el Administrador aprueba la solicitud.<br>**Then** el estado de la solicitud queda registrado como aprobado.<br><br>**Scenario:** Rechazar solicitud pendiente<br><br>**Given** existe una solicitud de corrección pendiente.<br>**When** el Administrador rechaza la solicitud.<br>**Then** el estado de la solicitud queda registrado como rechazado. | EPIC-05 |
| US35 | Generación de Alertas de Stock Bajo | **Como** Administrador, **quiero** recibir alertas cuando un producto tenga stock bajo, **para** identificar necesidades de reposición. | **Scenario:** Detectar stock bajo<br><br>**Given** un producto cumple la condición definida de stock bajo.<br>**When** se evalúa su estado de inventario.<br>**Then** se genera una alerta asociada al producto.<br><br>**Scenario:** Producto sin condición de alerta<br><br>**Given** el producto no cumple la condición de stock bajo.<br>**When** se evalúa su estado.<br>**Then** no se genera una alerta de stock bajo. | EPIC-06 |
| US36 | Generación de Alertas por Vencimiento | **Como** Administrador, **quiero** identificar lotes vencidos, **para** evitar que continúen siendo considerados disponibles para la operación. | **Scenario:** Detectar lote vencido<br><br>**Given** la fecha de vencimiento del lote es anterior a la fecha actual.<br>**When** se evalúa el lote.<br>**Then** se genera una alerta de vencimiento.<br><br>**Scenario:** Evaluar lote vigente<br><br>**Given** la fecha de vencimiento todavía es válida.<br>**When** se evalúa el lote.<br>**Then** no se genera una alerta de vencimiento. | EPIC-06 |
| US37 | Consulta y Filtrado de Alertas | **Como** Administrador, **quiero** consultar las alertas y filtrarlas por sus características, **para** identificar con mayor facilidad las situaciones que requieren revisión. | **Scenario:** Consultar alertas registradas<br><br>**Given** existen alertas relacionadas con el inventario.<br>**When** el Administrador consulta las alertas.<br>**Then** obtiene sus tipos, niveles, mensajes y estados de atención.<br><br>**Scenario:** Filtrar alertas por estado<br><br>**Given** existen alertas pendientes y atendidas.<br>**When** el Administrador aplica un filtro de estado.<br>**Then** obtiene únicamente las alertas que cumplen el criterio seleccionado. | EPIC-06 |
| US38 | Atención de Alertas | **Como** Administrador, **quiero** marcar una alerta como atendida, **para** diferenciar las situaciones que ya fueron revisadas. | **Scenario:** Atender alerta pendiente<br><br>**Given** existe una alerta pendiente.<br>**When** el Administrador la marca como atendida.<br>**Then** su estado cambia a atendida.<br><br>**Scenario:** Conservar historial de alerta<br><br>**Given** una alerta ha sido atendida.<br>**When** se consulta posteriormente.<br>**Then** continúa disponible como registro histórico. | EPIC-06 |
| US39 | Consulta de Registros de Auditoría | **Como** Administrador, **quiero** consultar los registros de auditoría de las operaciones realizadas, **para** dar seguimiento a las acciones registradas en el sistema. | **Scenario:** Consultar auditoría existente<br><br>**Given** existen registros de auditoría disponibles.<br>**When** el Administrador solicita el historial de acciones.<br>**Then** obtiene los registros y la información de seguimiento disponible.<br><br>**Scenario:** Consultar auditoría sin registros<br><br>**Given** no existen registros para los criterios consultados.<br>**When** el Administrador solicita el historial.<br>**Then** el sistema devuelve una colección vacía. | EPIC-06 |
| US40 | Dashboard de Indicadores del Negocio | **Como** Administrador, **quiero** consultar indicadores consolidados de inventario y operaciones, **para** apoyar la toma de decisiones a partir de información resumida. | **Scenario:** Consultar indicadores operativos<br><br>**Given** existen registros de productos, lotes, movimientos y alertas.<br>**When** se calculan los indicadores del negocio.<br>**Then** se obtienen totales de productos, lotes, vencimientos, stock bajo, alertas y movimientos disponibles.<br><br>**Scenario:** Consultar indicadores sin registros<br><br>**Given** no existen registros suficientes para un indicador.<br>**When** se solicita el resumen del negocio.<br>**Then** el sistema devuelve un valor válido para ausencia de datos. | EPIC-07 |
| US41 | Reporte de Inventario | **Como** Administrador, **quiero** consultar un reporte del inventario, **para** conocer los productos, su stock, precio, categoría y estado. | **Scenario:** Generar reporte de inventario<br><br>**Given** existen productos registrados.<br>**When** el Administrador solicita el reporte de inventario.<br>**Then** obtiene la información consolidada de los productos.<br><br>**Scenario:** Reporte de inventario vacío<br><br>**Given** no existen productos registrados.<br>**When** se solicita el reporte.<br>**Then** el sistema devuelve una colección vacía. | EPIC-07 |
| US42 | Reporte de Movimientos de Inventario | **Como** Administrador, **quiero** consultar reportes de entradas y salidas de inventario, **para** analizar los ingresos y egresos registrados en el negocio. | **Scenario:** Consultar reporte de entradas<br><br>**Given** existen movimientos de tipo entrada.<br>**When** el Administrador solicita el reporte de entradas.<br>**Then** obtiene únicamente los movimientos de entrada registrados.<br><br>**Scenario:** Consultar reporte de salidas<br><br>**Given** existen movimientos de tipo salida.<br>**When** el Administrador solicita el reporte de salidas.<br>**Then** obtiene únicamente los movimientos de salida registrados. | EPIC-07 |
| US43 | Consulta de Recomendaciones Estratégicas | **Como** Administrador, **quiero** consultar y solicitar recomendaciones relacionadas con productos críticos, **para** evaluar posibles acciones para reducir pérdidas operativas. | **Scenario:** Consultar recomendaciones disponibles<br><br>**Given** existen recomendaciones relacionadas con el inventario.<br>**When** el Administrador solicita consultarlas.<br>**Then** obtiene las recomendaciones y la información que permite evaluarlas.<br><br>**Scenario:** Solicitar generación sin condiciones suficientes<br><br>**Given** no existen condiciones o datos suficientes para producir una recomendación.<br>**When** el Administrador solicita generar recomendaciones.<br>**Then** el sistema informa que no hay recomendaciones disponibles y no registra propuestas inexistentes. | EPIC-06 |
| US44 | Reporte de Mermas del Negocio | **Como** Administrador, **quiero** consultar las mermas registradas, **para** analizar las pérdidas generadas en el negocio. | **Scenario:** Consultar reporte de mermas<br><br>**Given** existen registros de merma.<br>**When** el Administrador solicita el reporte.<br>**Then** obtiene producto, cantidad, motivo y fecha asociados.<br><br>**Scenario:** Reporte sin mermas<br><br>**Given** no existen registros de merma.<br>**When** se realiza la consulta.<br>**Then** el sistema devuelve una colección vacía. | EPIC-07 |
| US45 | Gestión de Ofertas Estratégicas | **Como** Administrador, **quiero** registrar y consultar ofertas asociadas a productos, **para** apoyar acciones comerciales sobre productos seleccionados. | **Scenario:** Registrar oferta válida<br><br>**Given** existe un producto registrado y se proporcionan condiciones de oferta válidas.<br>**When** el Administrador registra precio o descuento y período de vigencia.<br>**Then** la oferta queda asociada al producto con sus condiciones comerciales.<br><br>**Scenario:** Rechazar oferta con vigencia inválida<br><br>**Given** el período de vigencia de la oferta no es válido.<br>**When** se intenta registrar la oferta.<br>**Then** el sistema rechaza el registro y conserva la información anterior. | EPIC-06 |
| US46 | Gestión de Usuarios | **Como** Administrador, **quiero** registrar y administrar usuarios, **para** controlar quién puede utilizar BodeGo. | **Scenario:** Registrar usuario válido<br><br>**Given** se proporcionan los datos obligatorios de una nueva cuenta.<br>**When** el Administrador registra al usuario.<br>**Then** la cuenta queda creada correctamente.<br><br>**Scenario:** Registrar usuario duplicado<br><br>**Given** ya existe una cuenta con el identificador proporcionado.<br>**When** se intenta registrar nuevamente.<br>**Then** el sistema rechaza la operación. | EPIC-08 |
| US47 | Gestión de Roles y Permisos | **Como** Administrador, **quiero** asignar roles a los usuarios, **para** controlar las acciones que pueden realizar dentro de BodeGo. | **Scenario:** Asignar rol válido<br><br>**Given** existe un usuario y un rol válido.<br>**When** el Administrador realiza la asignación.<br>**Then** los permisos del usuario corresponden al rol asignado.<br><br>**Scenario:** Restringir acción no autorizada<br><br>**Given** el usuario no posee la autorización requerida.<br>**When** intenta realizar una operación restringida.<br>**Then** el sistema rechaza el acceso. | EPIC-08 |
| US48 | Inicio de Sesión Seguro con Credenciales | **Como** usuario registrado, **quiero** autenticarme con credenciales reales verificadas por el sistema, **para** acceder de manera segura a los recursos autorizados. | **Scenario:** Autenticación válida<br><br>**Given** existe una cuenta activa con credenciales válidas.<br>**When** el usuario envía sus credenciales.<br>**Then** el sistema inicia una sesión autenticada y habilita los recursos autorizados.<br><br>**Scenario:** Autenticación rechazada<br><br>**Given** el usuario proporciona credenciales incorrectas.<br>**When** intenta iniciar sesión.<br>**Then** el servicio rechaza la autenticación sin conceder acceso. | EPIC-08 |
| US49 | Recuperación y Cambio de Contraseña | **Como** usuario, **quiero** cambiar o recuperar mi contraseña, **para** mantener protegido el acceso a mi cuenta. | **Scenario:** Cambiar contraseña válida<br><br>**Given** el usuario cumple las condiciones de validación.<br>**When** proporciona una nueva contraseña válida.<br>**Then** la credencial queda actualizada.<br><br>**Scenario:** Rechazar contraseña inválida<br><br>**Given** la nueva contraseña no cumple las reglas de seguridad.<br>**When** se intenta actualizarla.<br>**Then** el sistema rechaza el cambio. | EPIC-08 |
| US50 | Cierre Seguro de Sesión Autenticada | **Como** usuario autenticado, **quiero** cerrar mi sesión y revocar su acceso, **para** evitar que otras personas utilicen mis credenciales activas. | **Scenario:** Cerrar una sesión activa<br><br>**Given** el usuario tiene una sesión autenticada vigente.<br>**When** solicita cerrar sesión.<br>**Then** el sistema invalida la sesión o credencial activa según el mecanismo implementado.<br><br>**Scenario:** Rechazar acceso posterior<br><br>**Given** una sesión de autenticación ya fue invalidada.<br>**When** se intenta utilizarla para acceder a un recurso protegido.<br>**Then** el sistema deniega el acceso y exige una nueva autenticación. | EPIC-08 |
| US51 | Galería Visual de Módulos de BodeGo en la Landing Page | **Como** visitante, **quiero** visualizar capturas representativas de los módulos con una explicación de cada pantalla, **para** conocer la apariencia real de la aplicación antes de ingresar. | **Scenario:** Consultar la galería<br><br>**Given** el visitante accede a la sección de presentación visual.<br>**When** recorre las capturas mostradas.<br>**Then** puede identificar el nombre y propósito de cada módulo ilustrado.<br><br>**Scenario:** Revisar galería desde móvil<br><br>**Given** el visitante ingresa desde un dispositivo de pantalla reducida.<br>**When** consulta las capturas y descripciones.<br>**Then** la información se muestra legible sin desbordamiento horizontal. | EPIC-01 |
| US52 | Acceso a una Demostración Interactiva desde la Landing Page | **Como** visitante interesado, **quiero** acceder a una demostración interactiva desde la Landing Page, **para** explorar directamente las pantallas de BodeGo. | **Scenario:** Abrir aplicación demostrativa<br><br>**Given** el visitante se encuentra en la Landing Page.<br>**When** selecciona el enlace de demostración.<br>**Then** se abre el selector de sesión demostrativa del Frontend.<br><br>**Scenario:** Requerir selección de perfil<br><br>**Given** el visitante llega a la aplicación desde el acceso de demostración.<br>**When** intenta explorar módulos internos.<br>**Then** debe seleccionar primero un perfil demostrativo disponible. | EPIC-01 |
| US53 | Consulta de Planes y Precios en la Landing Page | **Como** visitante interesado, **quiero** consultar planes, precios y condiciones comerciales publicadas de BodeGo, **para** evaluar la solución antes de solicitar información. | **Scenario:** Consultar oferta comercial<br><br>**Given** el visitante está en la Landing Page.<br>**When** selecciona la opción Precio.<br>**Then** accede a la sección de planes y condiciones aprobadas que estén publicadas.<br><br>**Scenario:** Solicitar información del plan<br><br>**Given** el visitante revisa un plan de BodeGo.<br>**When** elige solicitar más información.<br>**Then** puede acceder al formulario o canal de contacto comercial. | EPIC-01 |
| US54 | Selección de Sesión Demostrativa por Usuario y Negocio | **Como** usuario de demostración, **quiero** elegir un perfil con nombre, rol y negocio asociado, **para** explorar BodeGo en un contexto de muestra. | **Scenario:** Identificar perfiles<br><br>**Given** existen perfiles de demostración configurados.<br>**When** el usuario abre el selector.<br>**Then** visualiza la identificación, rol y negocio de cada perfil.<br><br>**Scenario:** Ingresar con perfil elegido<br><br>**Given** el usuario seleccionó un perfil demostrativo válido.<br>**When** confirma el ingreso.<br>**Then** la aplicación establece el contexto de usuario y negocio asociado a ese perfil. | EPIC-02 |
| US55 | Accesibilidad en Formularios y Tablas de la Aplicación | **Como** usuario que utiliza teclado o tecnologías de asistencia, **quiero** interactuar con formularios y tablas accesibles, **para** realizar mis tareas sin depender exclusivamente del ratón. | **Scenario:** Recorrer formularios con teclado<br><br>**Given** el usuario abre un formulario de BodeGo.<br>**When** avanza mediante el teclado por sus controles.<br>**Then** encuentra etiquetas reconocibles y un orden de foco comprensible.<br><br>**Scenario:** Reconocer información tabular<br><br>**Given** el usuario accede a una tabla del inventario.<br>**When** la recorre con herramientas de asistencia.<br>**Then** puede identificar la sección y los encabezados de sus columnas. | EPIC-02 |
| US56 | Registro y Edición Visual de Categorías con Validaciones | **Como** Administrador, **quiero** registrar y editar categorías desde formularios validados, **para** mantener los datos de clasificación sin errores de captura. | **Scenario:** Crear una categoría válida<br><br>**Given** el Administrador accede al formulario de categorías.<br>**When** ingresa datos válidos y confirma.<br>**Then** el formulario envía la solicitud de creación y muestra su resultado.<br><br>**Scenario:** Rechazar valores inválidos<br><br>**Given** el nombre de categoría es inválido o falta un dato obligatorio.<br>**When** el Administrador intenta guardar el formulario.<br>**Then** se presenta la validación y se evita enviar una solicitud incorrecta. | EPIC-02 |
| US57 | Visualización del Stock Disponible al Seleccionar un Lote | **Como** Empleado, **quiero** ver el stock disponible junto al código de cada lote en el formulario de movimientos, **para** seleccionar el lote adecuado antes de registrar una operación. | **Scenario:** Ver existencias en el selector<br><br>**Given** el formulario tiene lotes cargados.<br>**When** el Empleado abre la lista de lotes.<br>**Then** cada opción muestra el código del lote y su cantidad disponible.<br><br>**Scenario:** Conservar el lote seleccionado<br><br>**Given** se presentan varios lotes en el selector.<br>**When** el Empleado elige uno.<br>**Then** el formulario conserva el identificador para asociarlo al movimiento. | EPIC-02 |
| US58 | Prevención de Registros Duplicados en Formularios | **Como** usuario de BodeGo, **quiero** evitar envíos simultáneos repetidos mientras se procesa un registro, **para** no duplicar accidentalmente una acción desde la interfaz. | **Scenario:** Bloquear envío mientras guarda<br><br>**Given** el usuario ha enviado un formulario válido.<br>**When** el sistema procesa la solicitud.<br>**Then** el botón de envío se deshabilita e impide un segundo envío desde el mismo formulario.<br><br>**Scenario:** Recuperar acción tras fallo<br><br>**Given** la operación de guardado ha fallado.<br>**When** el sistema presenta el error.<br>**Then** el botón se habilita para corregir datos o reintentar la solicitud. | EPIC-02 |
| US59 | Invalidación de Operaciones Obsoletas al Cambiar de Sesión o Negocio | **Como** usuario de BodeGo, **quiero** evitar que respuestas tardías de un contexto anterior se apliquen a la pantalla actual, **para** mantener separados los datos de diferentes sesiones o negocios. | **Scenario:** Ignorar resultado de sesión previa<br><br>**Given** una consulta de la sesión anterior está pendiente.<br>**When** el usuario cambia de sesión antes de recibirla.<br>**Then** la respuesta tardía no reemplaza los datos del perfil actual.<br><br>**Scenario:** Ignorar resultado de negocio previo<br><br>**Given** una operación asíncrona fue iniciada para otro negocio.<br>**When** el contexto activo cambia antes de terminar.<br>**Then** el Frontend evita aplicar el resultado como si correspondiera al nuevo negocio. | EPIC-02 |
| US60 | Cambio de Idioma Español/Inglés en el Frontend | **Como** usuario de BodeGo, **quiero** cambiar el idioma de la interfaz entre español e inglés, **para** utilizar módulos y formularios en mi idioma preferido. | **Scenario:** Cambiar idioma de la interfaz<br><br>**Given** el usuario utiliza BodeGo en español.<br>**When** selecciona inglés en el selector de idioma.<br>**Then** los textos traducibles de los módulos cambian a inglés sin perder la pantalla activa.<br><br>**Scenario:** Mantener preferencia de idioma<br><br>**Given** el usuario seleccionó español o inglés.<br>**When** navega a otro módulo o actualiza la página.<br>**Then** la aplicación conserva su preferencia y permite cambiarla nuevamente. | EPIC-02 |

---

## Technical Stories

| **Technical Stories ID** | **Título** | **Descripción** | **Criterios de Aceptación** | **Relacionado con (Epic ID)** |
|---|---|---|---|---|
| TS01 | Consulta REST Inicial del Catálogo | **Como** Developer, **quiero** disponer de un endpoint REST inicial para consultar productos, **para** permitir que la primera versión del Frontend de BodeGo obtenga información estructurada del catálogo. | **Scenario:** Consultar productos registrados<br><br>**Given** existen productos registrados en el catálogo.<br>**When** el API recibe una solicitud `GET` para consultar los productos.<br>**Then** responde con la colección de productos disponibles y código `200`.<br><br>**Scenario:** Consultar catálogo vacío<br><br>**Given** no existen productos registrados.<br>**When** el API recibe una solicitud `GET` para consultar el catálogo.<br>**Then** responde con una colección vacía y código `200`.<br><br>**Scenario:** Consultar producto inexistente<br><br>**Given** no existe un producto con el identificador solicitado.<br>**When** el API recibe una solicitud `GET` para consultar dicho producto.<br>**Then** responde con código `404` y un mensaje que identifica el recurso inexistente. | EPIC-03 |
| TS02 | Gestión REST de Productos | **Como** Developer, **quiero** disponer de operaciones REST para registrar, consultar y actualizar productos, **para** permitir que la aplicación administre correctamente el catálogo de inventario de BodeGo. | **Scenario:** Registrar un producto<br><br>**Given** el API recibe los datos obligatorios y válidos de un producto.<br>**When** procesa una solicitud `POST` de registro.<br>**Then** crea el producto y responde con el recurso registrado y código `201`.<br><br>**Scenario:** Actualizar un producto<br><br>**Given** existe un producto registrado en el sistema.<br>**When** el API recibe una solicitud `PUT` con información válida.<br>**Then** actualiza los datos del producto y responde con código `200`.<br><br>**Scenario:** Rechazar producto inexistente<br><br>**Given** no existe el producto solicitado.<br>**When** el API recibe una solicitud para actualizarlo.<br>**Then** responde con código `404` y conserva los registros existentes. | EPIC-03 |
| TS03 | Gestión REST de Categorías | **Como** Developer, **quiero** disponer de operaciones REST para consultar categorías y asociarlas a productos, **para** organizar el catálogo y facilitar la clasificación del inventario. | **Scenario:** Consultar categorías<br><br>**Given** existen categorías registradas.<br>**When** el API recibe una solicitud `GET` para consultar las categorías.<br>**Then** responde con la colección correspondiente y código `200`.<br><br>**Scenario:** Asociar categoría a un producto<br><br>**Given** existen un producto y una categoría válidos.<br>**When** el API recibe una solicitud para asociar la categoría al producto.<br>**Then** registra la asociación y responde con código `200`.<br><br>**Scenario:** Categoría inexistente<br><br>**Given** la categoría solicitada no existe.<br>**When** el API procesa una solicitud de asociación.<br>**Then** responde con código `404` y no modifica la clasificación del producto. | EPIC-03 |
| TS04 | Gestión REST de Lotes | **Como** Developer, **quiero** disponer de operaciones REST para registrar y consultar lotes asociados a productos, **para** mantener información sobre cantidades, fechas de ingreso y vencimientos del inventario. | **Scenario:** Registrar un lote<br><br>**Given** existe un producto válido y la solicitud contiene los datos obligatorios del lote.<br>**When** el API recibe una solicitud `POST` para registrarlo.<br>**Then** crea el lote asociado al producto y responde con código `201`.<br><br>**Scenario:** Consultar lotes de un producto<br><br>**Given** existen lotes asociados a un producto.<br>**When** el API recibe una solicitud `GET` para consultarlos.<br>**Then** responde con los lotes, sus cantidades y fechas correspondientes con código `200`.<br><br>**Scenario:** Registrar lote con datos inválidos<br><br>**Given** la solicitud contiene una cantidad o fecha que no cumple las reglas de validación.<br>**When** el API procesa el registro.<br>**Then** rechaza la solicitud con código `400` y no crea el lote. | EPIC-03 |
| TS05 | Consulta REST de Disponibilidad de Inventario | **Como** Developer, **quiero** disponer de operaciones REST para consultar la cantidad disponible de los productos, **para** proporcionar información de inventario actualizada a los diferentes módulos de BodeGo. | **Scenario:** Consultar disponibilidad de producto<br><br>**Given** existe un producto registrado con información de inventario.<br>**When** el API recibe una solicitud `GET` para consultar su disponibilidad.<br>**Then** responde con la cantidad disponible y código `200`.<br><br>**Scenario:** Consultar producto sin stock<br><br>**Given** existe un producto cuya disponibilidad es cero.<br>**When** el API procesa la consulta.<br>**Then** responde con cantidad cero y código `200`.<br><br>**Scenario:** Consultar producto inexistente<br><br>**Given** el producto solicitado no existe.<br>**When** el API recibe la solicitud de consulta.<br>**Then** responde con código `404` y un mensaje de recurso no encontrado. | EPIC-03 |
| TS06 | Registro REST de Movimientos de Inventario | **Como** Developer, **quiero** disponer de operaciones REST para registrar y consultar entradas, salidas y ajustes de inventario, **para** mantener la trazabilidad de las operaciones realizadas sobre los productos y lotes. | **Scenario:** Registrar movimiento de inventario<br><br>**Given** existe un lote válido y la solicitud contiene un tipo de movimiento y una cantidad permitidos.<br>**When** el API recibe una solicitud `POST` para registrar el movimiento.<br>**Then** crea el registro asociado al lote y responde con código `201`.<br><br>**Scenario:** Consultar historial de movimientos<br><br>**Given** existen movimientos registrados.<br>**When** el API recibe una solicitud `GET` para consultar el historial.<br>**Then** responde con los movimientos disponibles y código `200`.<br><br>**Scenario:** Rechazar movimiento inválido<br><br>**Given** la solicitud contiene un tipo de movimiento no permitido o una cantidad inválida.<br>**When** el API procesa la solicitud.<br>**Then** responde con código `400` y no registra el movimiento. | EPIC-04 |
| TS07 | Validación REST de Salidas y Ajustes | **Como** Developer, **quiero** implementar validaciones para las operaciones que modifican las cantidades del inventario, **para** evitar registros que generen existencias negativas o inconsistentes. | **Scenario:** Validar salida con disponibilidad suficiente<br><br>**Given** la cantidad solicitada es menor o igual a la cantidad disponible.<br>**When** el servicio procesa la validación de salida.<br>**Then** permite continuar con la operación.<br><br>**Scenario:** Rechazar salida por disponibilidad insuficiente<br><br>**Given** la cantidad solicitada supera la disponibilidad del lote.<br>**When** el API procesa la solicitud de salida.<br>**Then** responde con código `409` y conserva la cantidad anterior.<br><br>**Scenario:** Rechazar ajuste inválido<br><br>**Given** un ajuste produciría una cantidad de inventario no permitida.<br>**When** el servicio valida la operación.<br>**Then** rechaza el ajuste con código `409` y no modifica el inventario. | EPIC-04 |
| TS08 | Gestión REST de Mermas | **Como** Developer, **quiero** disponer de operaciones REST para registrar y consultar mermas de productos, **para** documentar las pérdidas ocasionadas por daños, vencimientos u otros motivos operativos. | **Scenario:** Registrar una merma<br><br>**Given** existe un producto válido y la solicitud contiene una cantidad y un motivo permitidos.<br>**When** el API recibe una solicitud `POST` para registrar la merma.<br>**Then** registra la pérdida y responde con código `201`.<br><br>**Scenario:** Consultar mermas registradas<br><br>**Given** existen registros de mermas.<br>**When** el API recibe una solicitud `GET` para consultarlos.<br>**Then** responde con los productos, cantidades, motivos y fechas con código `200`.<br><br>**Scenario:** Rechazar merma por cantidad insuficiente<br><br>**Given** la cantidad de merma supera la cantidad disponible.<br>**When** el API procesa la solicitud.<br>**Then** rechaza la operación con código `409` y conserva las cantidades anteriores. | EPIC-04 |
| TS09 | Gestión REST de Conteos Físicos y Solicitudes de Corrección | **Como** Developer, **quiero** disponer de operaciones REST para registrar conteos físicos y administrar solicitudes de corrección, **para** documentar diferencias de inventario y permitir su revisión por un Administrador. | **Scenario:** Registrar conteo físico<br><br>**Given** existe un lote válido y la cantidad física proporcionada es permitida.<br>**When** el API recibe una solicitud `POST` para registrar el conteo.<br>**Then** crea el conteo asociado al lote y responde con código `201`.<br><br>**Scenario:** Consultar conteos registrados<br><br>**Given** existen conteos físicos registrados.<br>**When** el API recibe una solicitud `GET` para consultarlos.<br>**Then** devuelve el historial de conteos y responde con código `200`.<br><br>**Scenario:** Registrar solicitud de corrección<br><br>**Given** existe un conteo registrado y la solicitud contiene un motivo válido.<br>**When** el API recibe una solicitud `POST` de corrección.<br>**Then** crea la solicitud vinculada al conteo y responde con código `201`.<br><br>**Scenario:** Revisar solicitud de corrección<br><br>**Given** existe una solicitud pendiente y el usuario tiene autorización de revisión.<br>**When** el API recibe una solicitud `PATCH` para aprobarla o rechazarla.<br>**Then** actualiza el estado de la solicitud y responde con código `200` sin alterar automáticamente el stock.<br><br>**Scenario:** Rechazar cantidad física inválida<br><br>**Given** la solicitud contiene una cantidad física negativa o inválida.<br>**When** el API procesa el registro del conteo.<br>**Then** responde con código `400` y no registra el conteo. | EPIC-05 |
| TS10 | Gestión REST de Alertas Operativas | **Como** Developer, **quiero** disponer de operaciones REST para registrar y consultar alertas relacionadas con el inventario, **para** permitir que la aplicación informe situaciones que requieren atención. | **Scenario:** Registrar alerta de inventario<br><br>**Given** existe una condición válida de inventario que requiere atención.<br>**When** el API recibe una solicitud válida de registro de alerta.<br>**Then** crea la alerta con su tipo, nivel y mensaje y responde con código `201`.<br><br>**Scenario:** Consultar alertas registradas<br><br>**Given** existen alertas disponibles.<br>**When** el API recibe una solicitud `GET` para consultarlas.<br>**Then** responde con la colección correspondiente y código `200`.<br><br>**Scenario:** Consultar sin alertas<br><br>**Given** no existen alertas registradas.<br>**When** el API recibe la solicitud de consulta.<br>**Then** responde con una colección vacía y código `200`. | EPIC-06 |
| TS11 | Atención de Alertas y Consulta REST de Auditoría | **Como** Developer, **quiero** disponer de operaciones REST para atender y filtrar alertas y consultar registros de auditoría, **para** permitir el seguimiento de las condiciones detectadas y las acciones registradas en BodeGo. | **Scenario:** Marcar alerta como atendida<br><br>**Given** existe una alerta pendiente.<br>**When** el API recibe una solicitud `PATCH` válida para marcarla como atendida.<br>**Then** actualiza el estado de atención y responde con código `200` sin modificar el inventario.<br><br>**Scenario:** Filtrar alertas<br><br>**Given** existen alertas con diferentes tipos, niveles o estados.<br>**When** el API recibe una solicitud `GET` con filtros válidos.<br>**Then** devuelve únicamente las alertas coincidentes y código `200`.<br><br>**Scenario:** Consultar auditoría<br><br>**Given** existen registros de auditoría y la solicitud está autorizada.<br>**When** el API recibe una solicitud `GET` para consultar el historial de auditoría.<br>**Then** devuelve los registros disponibles y responde con código `200`.<br><br>**Scenario:** Consultar auditoría sin registros<br><br>**Given** no existen registros de auditoría para los criterios solicitados.<br>**When** el API recibe una solicitud `GET` válida.<br>**Then** responde con una colección vacía y código `200`.<br><br>**Scenario:** Actualizar alerta inexistente<br><br>**Given** la alerta solicitada no existe.<br>**When** el API recibe una solicitud para actualizarla.<br>**Then** responde con código `404` sin modificar otros registros. | EPIC-06 |
| TS12 | Gestión REST de Recomendaciones y Ofertas Estratégicas | **Como** Developer, **quiero** disponer de operaciones REST para consultar y solicitar recomendaciones y para registrar y consultar ofertas, **para** respaldar acciones comerciales sobre productos que requieren atención. | **Scenario:** Consultar recomendaciones<br><br>**Given** existen recomendaciones registradas.<br>**When** el API recibe una solicitud `GET` para consultarlas.<br>**Then** responde con las recomendaciones disponibles y código `200`.<br><br>**Scenario:** Solicitar generación de recomendaciones<br><br>**Given** existe información suficiente del inventario para evaluar los criterios definidos.<br>**When** el API recibe una solicitud `POST` de generación de recomendaciones.<br>**Then** devuelve el resultado de la evaluación y código `200`.<br><br>**Scenario:** Registrar oferta estratégica<br><br>**Given** existe un producto válido y los datos de la oferta cumplen las reglas definidas.<br>**When** el API recibe una solicitud `POST` para registrar una oferta.<br>**Then** crea la oferta asociada al producto y responde con código `201`.<br><br>**Scenario:** Consultar ofertas<br><br>**Given** existen ofertas registradas.<br>**When** el API recibe una solicitud `GET` para consultarlas.<br>**Then** devuelve las ofertas disponibles y código `200`.<br><br>**Scenario:** Rechazar oferta inválida<br><br>**Given** la oferta contiene un descuento o un período de vigencia no válido.<br>**When** el API procesa el registro solicitado.<br>**Then** responde con código `400` y no registra la oferta. | EPIC-06 |
| TS13 | Consulta REST de Indicadores y Reportes Operativos | **Como** Developer, **quiero** disponer de recursos REST para obtener indicadores del Dashboard y reportes de inventario, movimientos y mermas, **para** presentar información resumida y detallada de las operaciones de BodeGo. | **Scenario:** Consultar indicadores del Dashboard<br><br>**Given** existen datos de productos, lotes y operaciones.<br>**When** el API recibe una solicitud `GET` para consultar los indicadores.<br>**Then** responde con los indicadores calculados y código `200`.<br><br>**Scenario:** Consultar reporte de inventario<br><br>**Given** existen productos registrados.<br>**When** el API recibe una solicitud `GET` para el reporte de inventario.<br>**Then** devuelve los productos y su información disponible con código `200`.<br><br>**Scenario:** Consultar entradas y salidas<br><br>**Given** existen movimientos con distintos tipos.<br>**When** el API recibe una solicitud `GET` con un filtro de tipo válido.<br>**Then** responde con los movimientos coincidentes y código `200`.<br><br>**Scenario:** Consultar reporte de mermas<br><br>**Given** existen mermas registradas.<br>**When** el API recibe una solicitud `GET` para el reporte de mermas.<br>**Then** devuelve productos, cantidades, motivos y fechas con código `200`.<br><br>**Scenario:** Consultar reporte sin datos<br><br>**Given** no existen registros que cumplan los criterios de consulta.<br>**When** el API recibe una solicitud `GET` válida.<br>**Then** responde con una colección vacía o indicadores en cero, según el recurso, y código `200`. | EPIC-07 |
| TS14 | Gestión REST de Negocios y Usuarios | **Como** Developer, **quiero** disponer de operaciones REST para registrar y consultar negocios y administrar usuarios, **para** respaldar la gestión de establecimientos y cuentas autorizadas de BodeGo. | **Scenario:** Registrar negocio<br><br>**Given** los datos obligatorios del negocio son válidos y la solicitud está autorizada.<br>**When** el API recibe una solicitud `POST` de registro.<br>**Then** crea el negocio y responde con código `201`.<br><br>**Scenario:** Consultar negocios<br><br>**Given** existen negocios registrados y la solicitud está autorizada.<br>**When** el API recibe una solicitud `GET` para consultarlos.<br>**Then** devuelve los negocios disponibles y código `200`.<br><br>**Scenario:** Registrar usuario<br><br>**Given** los datos obligatorios del nuevo usuario son válidos y la solicitud está autorizada.<br>**When** el API recibe una solicitud `POST` para registrar la cuenta.<br>**Then** crea el usuario y responde con código `201` sin exponer credenciales sensibles.<br><br>**Scenario:** Consultar usuarios<br><br>**Given** existen usuarios registrados y la solicitud está autorizada.<br>**When** el API recibe una solicitud `GET` para consultarlos.<br>**Then** devuelve la información permitida y código `200`.<br><br>**Scenario:** Rechazar usuario duplicado<br><br>**Given** ya existe una cuenta con el identificador proporcionado.<br>**When** el API recibe una solicitud de registro duplicada.<br>**Then** responde con código `409` y no crea otra cuenta. | EPIC-08 |
| TS15 | Autenticación y Gestión de Sesiones | **Como** Developer, **quiero** disponer de servicios REST para autenticar usuarios y gestionar sesiones, **para** proteger el acceso a las funcionalidades de BodeGo. | **Scenario:** Autenticar usuario válido<br><br>**Given** existe una cuenta activa y las credenciales proporcionadas son correctas.<br>**When** el API recibe una solicitud de autenticación.<br>**Then** valida las credenciales y responde con la información de sesión autorizada.<br><br>**Scenario:** Rechazar credenciales inválidas<br><br>**Given** las credenciales proporcionadas no son válidas.<br>**When** el API procesa la autenticación.<br>**Then** responde con código `401` sin revelar información sensible.<br><br>**Scenario:** Cerrar sesión<br><br>**Given** existe una sesión activa.<br>**When** el API procesa una solicitud válida de cierre de sesión.<br>**Then** invalida la sesión correspondiente e impide su reutilización. | EPIC-08 |
| TS16 | Roles, Contraseñas y Protección de Acceso | **Como** Developer, **quiero** disponer de servicios REST para gestionar roles, actualizar contraseñas y validar autorizaciones, **para** garantizar que cada usuario acceda únicamente a las operaciones permitidas. | **Scenario:** Autorizar operación según rol<br><br>**Given** existe un usuario autenticado con un rol autorizado.<br>**When** el API recibe una solicitud a un recurso protegido.<br>**Then** permite la operación correspondiente.<br><br>**Scenario:** Rechazar operación sin permisos<br><br>**Given** el usuario autenticado no posee el permiso requerido.<br>**When** intenta acceder a un recurso protegido.<br>**Then** el API rechaza la operación con código `403`.<br><br>**Scenario:** Actualizar contraseña<br><br>**Given** el usuario cumple las condiciones de validación y proporciona una nueva contraseña válida.<br>**When** el API procesa la solicitud de actualización.<br>**Then** actualiza la credencial y responde con código `200` sin exponer información sensible.<br><br>**Scenario:** Rechazar contraseña inválida<br><br>**Given** la contraseña proporcionada no cumple las reglas de seguridad.<br>**When** el API procesa la solicitud.<br>**Then** responde con código `400` y conserva la credencial anterior. | EPIC-08 |

---

## 3.2. Impact Mapping

---

| **Business Goals** | **Actors** | **Impact** | **Deliverables** | **User Stories** |
|---|---|---|---|---|
| **Goal N°1:**<br>**Captar el interés de negocios minoristas mediante una presencia digital clara que comunique la propuesta de valor de BodeGo durante los primeros 12 meses.** | Visitante / Cliente potencial | Conocer la solución BodeGo, comprender sus beneficios y solicitar información sobre la plataforma. | Landing Page comercial.<br><br>Secciones informativas del producto.<br><br>Formulario de contacto. | **US01: Visualización del Hero Principal.** Como visitante, quiero visualizar una sección principal con la propuesta de valor de BodeGo, para comprender cómo la plataforma ayuda a gestionar inventarios y reducir mermas.<br><br>**US02: Visualización de Beneficios del Producto.** Como visitante, quiero conocer los beneficios principales de BodeGo, para identificar las ventajas de utilizar una plataforma de gestión operativa.<br><br>**US03: Presentación de Funcionalidades Principales.** Como visitante, quiero visualizar las funcionalidades principales de BodeGo, para conocer las herramientas disponibles antes de utilizar la aplicación.<br><br>**US05: Formulario de Contacto Comercial.** Como visitante, quiero enviar una solicitud de contacto, para recibir información adicional sobre BodeGo. |
| | Visitante / Cliente potencial | Entender el funcionamiento general del producto antes de incorporarlo al negocio. | Sección explicativa del funcionamiento de la plataforma. | **US04: Visualización del Funcionamiento de BodeGo.** Como visitante, quiero conocer cómo funciona BodeGo, para entender el flujo general de uso dentro de una bodega o minimarket. |
| **Goal N°2:**<br>**Mejorar el control operativo del inventario reduciendo errores de registro manual en un 40% durante los primeros 12 meses.** | Administrador | Mantener productos correctamente registrados y organizados dentro del sistema. | Gestión de productos.<br><br>Categorías.<br><br>Detalle de productos. | **US16: Registro de Productos.** Como Administrador, quiero registrar nuevos productos, para mantener actualizado el catálogo de inventario.<br><br>**US17: Edición de Información del Producto.** Como Administrador, quiero modificar la información de un producto registrado, para mantener datos actualizados.<br><br>**US18: Clasificación de Productos por Categoría.** Como Administrador, quiero asignar categorías a los productos, para organizar el inventario y facilitar su búsqueda.<br><br>**US09: Consulta del Detalle de Producto.** Como Administrador o Empleado, quiero visualizar el detalle de un producto, para revisar información específica del artículo. |
| | Administrador / Empleado | Encontrar rápidamente productos y conocer su disponibilidad actual. | Buscador y filtros de inventario.<br><br>Visualización de inventario. | **US08: Visualización del Módulo de Inventario.** Como Administrador o Empleado, quiero visualizar el inventario registrado, para conocer la disponibilidad actual de productos.<br><br>**US11: Filtrado y Búsqueda de Productos.** Como Administrador o Empleado, quiero buscar productos mediante filtros, para encontrar rápidamente los artículos que necesito gestionar.<br><br>**US21: Consulta de Stock Actual.** Como Administrador o Empleado, quiero consultar la cantidad disponible de cada producto, para conocer el estado actual del inventario. |
| **Goal N°3:**<br>**Reducir en un 30% las pérdidas generadas por productos vencidos, dañados o deteriorados durante los primeros 10 meses.** | Administrador / Empleado | Controlar productos perecibles y actuar antes de generar pérdidas económicas. | Gestión de lotes.<br><br>Control de vencimientos.<br><br>Registro de mermas.<br><br>Alertas preventivas. | **US20: Gestión de Lotes y Fechas de Vencimiento.** Como Empleado, quiero registrar lotes con fechas de vencimiento, para controlar productos perecibles.<br><br>**US27: Control de Productos Próximos a Vencer.** Como Administrador, quiero identificar productos próximos a vencer, para tomar acciones preventivas.<br><br>**US31: Registro de Productos Dañados o Vencidos.** Como Empleado, quiero registrar productos dañados o vencidos, para mantener actualizado el inventario.<br><br>**US34: Generación de Alertas de Stock Bajo.** Como Administrador, quiero recibir alertas cuando un producto tenga stock bajo, para anticipar necesidades de reposición. |
| **Goal N°4:**<br>**Digitalizar el 80% de las operaciones diarias realizadas por empleados durante los primeros 6 meses de implementación.** | Empleado Operativo | Registrar correctamente ingresos, salidas y movimientos del inventario. | Registro de operaciones.<br><br>Actualización automática de stock.<br><br>Historial operativo. | **US19: Registro de Ingreso de Inventario.** Como Empleado, quiero registrar ingresos de productos al inventario, para mantener actualizado el stock disponible.<br><br>**US23: Registro de Salida de Productos.** Como Empleado, quiero registrar salidas de productos, para mantener actualizado el inventario.<br><br>**US26: Historial de Movimientos de Inventario.** Como Administrador, quiero consultar el historial de movimientos, para conocer la trazabilidad.<br><br>**US34: Visualización de Operaciones del Empleado.** Como Empleado, quiero consultar mis operaciones realizadas, para verificar movimientos registrados durante mi jornada. |
| **Goal N°5:**<br>**Mejorar la toma de decisiones del administrador mediante indicadores y reportes operativos durante los primeros 12 meses.** | Administrador | Analizar información del negocio para tomar decisiones estratégicas. | Dashboard administrativo.<br><br>Reportes analíticos.<br><br>Indicadores operativos. | **US37: Dashboard de Indicadores del Negocio.** Como Administrador, quiero visualizar indicadores generales del negocio, para conocer rápidamente el estado operativo.<br><br>**US38: Reporte de Rotación de Productos.** Como Administrador, quiero conocer la rotación de productos, para identificar comportamiento del inventario.<br><br>**US39: Reporte de Productos Próximos a Vencer.** Como Administrador, quiero consultar productos próximos a vencer, para planificar acciones preventivas.<br><br>**US40: Reporte de Mermas del Negocio.** Como Administrador, quiero visualizar reportes de mermas, para analizar pérdidas generadas. |
| **Goal N°6:**<br>**Garantizar que todos los accesos al sistema sean seguros mediante autenticación y permisos definidos durante la primera versión productiva.** | Administrador / Empleado | Acceder únicamente a las funcionalidades correspondientes según su responsabilidad. | Gestión de usuarios.<br><br>Roles y permisos.<br><br>Autenticación.<br><br>Gestión de contraseña. | **US46: Registro de Usuarios del Sistema.** Como Administrador, quiero registrar usuarios dentro de BodeGo, para permitir accesos autorizados.<br><br>**US47: Gestión de Roles y Permisos.** Como Administrador, quiero asignar roles y permisos, para controlar el acceso a funcionalidades.<br><br>**US48: Inicio de Sesión Seguro.** Como usuario registrado, quiero iniciar sesión mediante mis credenciales, para acceder de manera segura.<br><br>**US49: Recuperación y Cambio de Contraseña.** Como usuario, quiero recuperar o cambiar mi contraseña, para mantener protegido mi acceso.<br><br>**US50: Cierre de Sesión y Protección de Cuenta.** Como usuario, quiero cerrar mi sesión correctamente, para evitar accesos no autorizados. |

## 3.3. Product Backlog

# Product Backlog — BodeGo

| **# Orden** | **Story ID (US / TS)** | **Título** | **Descripción** | **Story Points** (1 / 2 / 3 / 4 / 5 / 6) |
|---:|:---:|---|---|---:|
| **1** | **US01** | Visualización de la Propuesta de Valor | **Como** visitante, **quiero** conocer la propuesta principal de BodeGo, **para** comprender cómo puede ayudar a mejorar la gestión de un minimarket. | **2** |
| **2** | **US02** | Consulta de Beneficios de BodeGo | **Como** visitante, **quiero** conocer los beneficios principales de BodeGo, **para** evaluar el valor que puede aportar a la gestión de mi negocio. | **2** |
| **3** | **US03** | Presentación Informativa de Funcionalidades Principales | **Como** visitante, **quiero** conocer una descripción resumida de las funcionalidades de BodeGo, **para** comprender el alcance de la solución antes de explorar sus pantallas. | **3** |
| **4** | **US04** | Explicación del Funcionamiento de BodeGo | **Como** visitante, **quiero** conocer los pasos generales de uso de BodeGo, **para** entender el flujo de trabajo de un minimarket antes de utilizar la aplicación. | **2** |
| **5** | **US05** | Formulario de Contacto Comercial | **Como** visitante interesado, **quiero** enviar mis datos de contacto, **para** solicitar información adicional sobre BodeGo. | **4** |
| **6** | **US07** | Navegación Funcional entre Módulos del Sistema | **Como** usuario de BodeGo, **quiero** desplazarme entre los módulos autorizados mediante las rutas de la aplicación, **para** acceder a mis actividades sin perder la navegación de trabajo. | **4** |
| **7** | **US08** | Visualización del Inventario | **Como** Administrador o Empleado, **quiero** consultar los productos registrados, **para** conocer el estado general del inventario. | **3** |
| **8** | **US06** | Visualización del Dashboard Administrativo | **Como** Administrador, **quiero** consultar indicadores generales y movimientos recientes del negocio, **para** identificar rápidamente el estado operativo y las situaciones que requieren atención. | **5** |
| **9** | **US11** | Búsqueda y Filtrado de Productos | **Como** Administrador o Empleado, **quiero** buscar productos mediante criterios disponibles, **para** encontrar rápidamente la información que necesito. | **4** |
| **10** | **US09** | Consulta de Detalles de Productos y Lotes desde Inventario | **Como** Administrador o Empleado, **quiero** consultar el detalle de un producto y sus lotes desde el módulo de inventario, **para** revisar sus características y vencimientos sin iniciar una operación. | **2** |
| **11** | **US14** | Gestión Visual de Productos | **Como** Administrador, **quiero** disponer de las acciones necesarias para gestionar productos, **para** mantener organizado el catálogo. | **3** |
| **12** | **US10** | Visualización de Operaciones | **Como** Empleado, **quiero** consultar las operaciones registradas, **para** revisar la actividad realizada sobre el inventario. | **3** |
| **13** | **US12** | Visualización de Alertas | **Como** Administrador, **quiero** consultar alertas relacionadas con el inventario, **para** conocer situaciones que requieren atención. | **5** |
| **14** | **US13** | Visualización de Reportes | **Como** Administrador, **quiero** consultar diferentes reportes, **para** analizar información relacionada con el inventario y las operaciones. | **5** |
| **15** | **US15** | Gestión Visual de Registros de Negocios | **Como** Administrador, **quiero** registrar y consultar la información administrativa de los establecimientos, **para** mantener organizado el listado de negocios gestionados. | **2** |
| **16** | **TS01** | Consulta REST Inicial del Catálogo | **Como** Developer, **quiero** disponer de un endpoint REST inicial para consultar productos, **para** permitir que la primera versión del Frontend de BodeGo obtenga información estructurada del catálogo. | **2** |
| **17** | **US52** | Acceso a una Demostración Interactiva desde la Landing Page | **Como** visitante interesado, **quiero** acceder a una demostración interactiva desde la Landing Page, **para** explorar directamente las pantallas de BodeGo. | **2** |
| **18** | **US54** | Selección de Sesión Demostrativa por Usuario y Negocio | **Como** usuario de demostración, **quiero** elegir un perfil con nombre, rol y negocio asociado, **para** explorar BodeGo en un contexto de muestra. | **4** |
| **19** | **US51** | Galería Visual de Módulos de BodeGo en la Landing Page | **Como** visitante, **quiero** visualizar capturas representativas de los módulos con una explicación de cada pantalla, **para** conocer la apariencia real de la aplicación antes de ingresar. | **4** |
| **20** | **US53** | Consulta de Planes y Precios en la Landing Page | **Como** visitante interesado, **quiero** consultar planes, precios y condiciones comerciales publicadas de BodeGo, **para** evaluar la solución antes de solicitar información. | **4** |
| **21** | **US55** | Accesibilidad en Formularios y Tablas de la Aplicación | **Como** usuario que utiliza teclado o tecnologías de asistencia, **quiero** interactuar con formularios y tablas accesibles, **para** realizar mis tareas sin depender exclusivamente del ratón. | **6** |
| **22** | **US59** | Invalidación de Operaciones Obsoletas al Cambiar de Sesión o Negocio | **Como** usuario de BodeGo, **quiero** evitar que respuestas tardías de un contexto anterior se apliquen a la pantalla actual, **para** mantener separados los datos de diferentes sesiones o negocios. | **6** |
| **23** | **US16** | Registro de Productos | **Como** Administrador, **quiero** registrar nuevos productos, **para** mantener actualizado el catálogo del negocio. | **4** |
| **24** | **US17** | Actualización de Productos | **Como** Administrador, **quiero** modificar la información de un producto, **para** mantener sus datos actualizados. | **2** |
| **25** | **US18** | Desactivación de Productos | **Como** Administrador, **quiero** desactivar productos que ya no se comercializan, **para** mantener vigente el catálogo sin perder su historial. | **2** |
| **26** | **TS02** | Gestión REST de Productos | **Como** Developer, **quiero** disponer de operaciones REST para registrar, consultar y actualizar productos, **para** permitir que la aplicación administre correctamente el catálogo de inventario de BodeGo. | **5** |
| **27** | **US19** | Asociación de Categorías Existentes a Productos | **Como** Administrador, **quiero** asignar a cada producto una categoría ya registrada, **para** mantener la clasificación del catálogo coherente. | **5** |
| **28** | **US56** | Registro y Edición Visual de Categorías con Validaciones | **Como** Administrador, **quiero** registrar y editar categorías desde formularios validados, **para** mantener los datos de clasificación sin errores de captura. | **4** |
| **29** | **TS03** | Gestión REST de Categorías | **Como** Developer, **quiero** disponer de operaciones REST para consultar categorías y asociarlas a productos, **para** organizar el catálogo y facilitar la clasificación del inventario. | **3** |
| **30** | **US20** | Registro de Lotes | **Como** Administrador o Empleado autorizado, **quiero** registrar lotes de productos, **para** controlar cantidades y fechas de vencimiento. | **4** |
| **31** | **US21** | Consulta de Lotes y Vencimientos | **Como** usuario autorizado, **quiero** consultar los lotes de un producto, **para** conocer sus cantidades y fechas de vencimiento. | **3** |
| **32** | **TS04** | Gestión REST de Lotes | **Como** Developer, **quiero** disponer de operaciones REST para registrar y consultar lotes asociados a productos, **para** mantener información sobre cantidades, fechas de ingreso y vencimientos del inventario. | **5** |
| **33** | **US22** | Consulta de Disponibilidad de Inventario por Producto | **Como** Administrador o Empleado, **quiero** conocer la disponibilidad de un producto a partir de las existencias de sus lotes, **para** planificar operaciones y revisar su stock general. | **5** |
| **34** | **US57** | Visualización del Stock Disponible al Seleccionar un Lote | **Como** Empleado, **quiero** ver el stock disponible junto al código de cada lote en el formulario de movimientos, **para** seleccionar el lote adecuado antes de registrar una operación. | **2** |
| **35** | **TS05** | Consulta REST de Disponibilidad de Inventario | **Como** Developer, **quiero** disponer de operaciones REST para consultar la cantidad disponible de los productos, **para** proporcionar información de inventario actualizada a los diferentes módulos de BodeGo. | **3** |
| **36** | **US23** | Registro de Entradas de Inventario | **Como** Empleado, **quiero** registrar entradas de productos, **para** reflejar el ingreso de mercadería al inventario. | **6** |
| **37** | **US24** | Registro de Salidas de Inventario | **Como** Empleado, **quiero** registrar salidas de productos, **para** mantener actualizado el inventario después de una operación. | **4** |
| **38** | **US25** | Validación de Disponibilidad al Confirmar Salidas | **Como** Empleado, **quiero** que se compruebe la cantidad realmente disponible antes de confirmar una salida, **para** evitar movimientos que dejen cantidades negativas. | **3** |
| **39** | **US58** | Prevención de Registros Duplicados en Formularios | **Como** usuario de BodeGo, **quiero** evitar envíos simultáneos repetidos mientras se procesa un registro, **para** no duplicar accidentalmente una acción desde la interfaz. | **4** |
| **40** | **TS06** | Registro REST de Movimientos de Inventario | **Como** Developer, **quiero** disponer de operaciones REST para registrar y consultar entradas, salidas y ajustes de inventario, **para** mantener la trazabilidad de las operaciones realizadas sobre los productos y lotes. | **5** |
| **41** | **US26** | Registro de Ajustes de Stock | **Como** Administrador, **quiero** registrar ajustes de stock a partir de diferencias identificadas en el inventario, **para** documentar y corregir discrepancias sin perder la trazabilidad. | **3** |
| **42** | **TS07** | Validación REST de Salidas y Ajustes | **Como** Developer, **quiero** implementar validaciones para las operaciones que modifican las cantidades del inventario, **para** evitar registros que generen existencias negativas o inconsistentes. | **6** |
| **43** | **US27** | Historial de Movimientos de Inventario | **Como** Administrador, **quiero** consultar los movimientos registrados, **para** conocer la trazabilidad del inventario. | **5** |
| **44** | **US28** | Registro de Mermas | **Como** Empleado, **quiero** registrar productos dañados, vencidos o perdidos, **para** documentar las pérdidas del negocio. | **5** |
| **45** | **US29** | Clasificación de Motivos de Merma | **Como** Administrador, **quiero** identificar el motivo de cada merma, **para** analizar las principales causas de pérdida. | **5** |
| **46** | **TS08** | Gestión REST de Mermas | **Como** Developer, **quiero** disponer de operaciones REST para registrar y consultar mermas de productos, **para** documentar las pérdidas ocasionadas por daños, vencimientos u otros motivos operativos. | **3** |
| **47** | **US30** | Registro de Conteo Físico | **Como** usuario autorizado, **quiero** registrar un conteo físico, **para** comparar las existencias reales con las registradas en el sistema. | **6** |
| **48** | **US31** | Cálculo de Diferencia de Inventario | **Como** Administrador, **quiero** conocer la diferencia entre la cantidad registrada y la cantidad física, **para** identificar descuadres de inventario. | **3** |
| **49** | **US32** | Consulta del Historial de Conteos | **Como** Administrador, **quiero** consultar conteos físicos anteriores, **para** realizar seguimiento de las verificaciones del inventario. | **3** |
| **50** | **US33** | Registro de Solicitudes de Corrección | **Como** Empleado, **quiero** solicitar la revisión de una diferencia detectada en el inventario, **para** documentar posibles errores antes de que se realice una corrección. | **5** |
| **51** | **US34** | Revisión de Solicitudes de Corrección | **Como** Administrador, **quiero** aprobar o rechazar las solicitudes de corrección recibidas, **para** controlar las modificaciones solicitadas sobre el inventario. | **3** |
| **52** | **TS09** | Gestión REST de Conteos Físicos y Solicitudes de Corrección | **Como** Developer, **quiero** disponer de operaciones REST para registrar conteos físicos y administrar solicitudes de corrección, **para** documentar diferencias de inventario y permitir su revisión por un Administrador. | **6** |
| **53** | **US35** | Generación de Alertas de Stock Bajo | **Como** Administrador, **quiero** recibir alertas cuando un producto tenga stock bajo, **para** identificar necesidades de reposición. | **3** |
| **54** | **US36** | Generación de Alertas por Vencimiento | **Como** Administrador, **quiero** identificar lotes vencidos, **para** evitar que continúen siendo considerados disponibles para la operación. | **5** |
| **55** | **US37** | Consulta y Filtrado de Alertas | **Como** Administrador, **quiero** consultar las alertas y filtrarlas por sus características, **para** identificar con mayor facilidad las situaciones que requieren revisión. | **5** |
| **56** | **TS10** | Gestión REST de Alertas Operativas | **Como** Developer, **quiero** disponer de operaciones REST para registrar y consultar alertas relacionadas con el inventario, **para** permitir que la aplicación informe situaciones que requieren atención. | **3** |
| **57** | **US38** | Atención de Alertas | **Como** Administrador, **quiero** marcar una alerta como atendida, **para** diferenciar las situaciones que ya fueron revisadas. | **5** |
| **58** | **US39** | Consulta de Registros de Auditoría | **Como** Administrador, **quiero** consultar los registros de auditoría de las operaciones realizadas, **para** dar seguimiento a las acciones registradas en el sistema. | **5** |
| **59** | **TS11** | Atención de Alertas y Consulta REST de Auditoría | **Como** Developer, **quiero** disponer de operaciones REST para atender y filtrar alertas y consultar registros de auditoría, **para** permitir el seguimiento de las condiciones detectadas y las acciones registradas en BodeGo. | **3** |
| **60** | **US40** | Dashboard de Indicadores del Negocio | **Como** Administrador, **quiero** consultar indicadores consolidados de inventario y operaciones, **para** apoyar la toma de decisiones a partir de información resumida. | **5** |
| **61** | **US41** | Reporte de Inventario | **Como** Administrador, **quiero** consultar un reporte del inventario, **para** conocer los productos, su stock, precio, categoría y estado. | **5** |
| **62** | **US42** | Reporte de Movimientos de Inventario | **Como** Administrador, **quiero** consultar reportes de entradas y salidas de inventario, **para** analizar los ingresos y egresos registrados en el negocio. | **3** |
| **63** | **US44** | Reporte de Mermas del Negocio | **Como** Administrador, **quiero** consultar las mermas registradas, **para** analizar las pérdidas generadas en el negocio. | **5** |
| **64** | **TS13** | Consulta REST de Indicadores y Reportes Operativos | **Como** Developer, **quiero** disponer de recursos REST para obtener indicadores del Dashboard y reportes de inventario, movimientos y mermas, **para** presentar información resumida y detallada de las operaciones de BodeGo. | **6** |
| **65** | **US43** | Consulta de Recomendaciones Estratégicas | **Como** Administrador, **quiero** consultar y solicitar recomendaciones relacionadas con productos críticos, **para** evaluar posibles acciones para reducir pérdidas operativas. | **5** |
| **66** | **US45** | Gestión de Ofertas Estratégicas | **Como** Administrador, **quiero** registrar y consultar ofertas asociadas a productos, **para** apoyar acciones comerciales sobre productos seleccionados. | **5** |
| **67** | **TS12** | Gestión REST de Recomendaciones y Ofertas Estratégicas | **Como** Developer, **quiero** disponer de operaciones REST para consultar y solicitar recomendaciones y para registrar y consultar ofertas, **para** respaldar acciones comerciales sobre productos que requieren atención. | **5** |
| **68** | **US46** | Gestión de Usuarios | **Como** Administrador, **quiero** registrar y administrar usuarios, **para** controlar quién puede utilizar BodeGo. | **4** |
| **69** | **TS14** | Gestión REST de Negocios y Usuarios | **Como** Developer, **quiero** disponer de operaciones REST para registrar y consultar negocios y administrar usuarios, **para** respaldar la gestión de establecimientos y cuentas autorizadas de BodeGo. | **3** |
| **70** | **US47** | Gestión de Roles y Permisos | **Como** Administrador, **quiero** asignar roles a los usuarios, **para** controlar las acciones que pueden realizar dentro de BodeGo. | **5** |
| **71** | **US48** | Inicio de Sesión Seguro con Credenciales | **Como** usuario registrado, **quiero** autenticarme con credenciales reales verificadas por el sistema, **para** acceder de manera segura a los recursos autorizados. | **4** |
| **72** | **TS15** | Autenticación y Gestión de Sesiones | **Como** Developer, **quiero** disponer de servicios REST para autenticar usuarios y gestionar sesiones, **para** proteger el acceso a las funcionalidades de BodeGo. | **6** |
| **73** | **US49** | Recuperación y Cambio de Contraseña | **Como** usuario, **quiero** cambiar o recuperar mi contraseña, **para** mantener protegido el acceso a mi cuenta. | **3** |
| **74** | **US50** | Cierre Seguro de Sesión Autenticada | **Como** usuario autenticado, **quiero** cerrar mi sesión y revocar su acceso, **para** evitar que otras personas utilicen mis credenciales activas. | **1** |
| **75** | **TS16** | Roles, Contraseñas y Protección de Acceso | **Como** Developer, **quiero** disponer de servicios REST para gestionar roles, actualizar contraseñas y validar autorizaciones, **para** garantizar que cada usuario acceda únicamente a las operaciones permitidas. | **5** |
| **76** | **US60** | Cambio de Idioma Español/Inglés en el Frontend | **Como** usuario de BodeGo, **quiero** cambiar el idioma de la interfaz entre español e inglés, **para** utilizar módulos y formularios en mi idioma preferido. | **6** |

---

# Capítulo IV: Product Design

## 4.1. Style Guidelines
### 4.1.1. General Style Guidelines

El sistema de diseño de **BodeGo** se basa en una estética moderna, limpia y funcional, orientada a facilitar la gestión diaria de inventarios en minimarkets. La interfaz busca mostrar la información de manera clara y ordenada, permitiendo que Administradores y Empleados puedan identificar rápidamente el estado del stock, los productos próximos a vencer y las operaciones realizadas.

- **Branding & Tono:**
  - **Tono:** Profesional, confiable y práctico.
  - **Lenguaje:** Claro, directo y orientado a las operaciones del minimarket.
  - **Personalidad:** BodeGo se presenta como una herramienta de apoyo para mantener el inventario organizado y reducir pérdidas por productos perecibles.
  - **Identidad:** Se prioriza la sensación de control, rapidez y seguridad en las operaciones.

- **Typography:**
  - **Fuente principal:** Hanken Grotesk.
  - **Títulos:** Uso de pesos Bold o SemiBold para destacar nombres de módulos, indicadores y datos importantes.
  - **Contenido:** Peso Regular para tablas, descripciones y textos informativos.
  - **Etiquetas:** Tamaño reducido para estados, categorías, fechas y datos secundarios.
  - Se mantiene una jerarquía visual clara entre títulos, subtítulos, indicadores y contenido.

- **Colors:**
  - **Principal:** Azul `#2563EB`, utilizado para botones, acciones principales, elementos seleccionados y enlaces.
  - **Secundario:** Azul oscuro `#0F172A`, empleado principalmente en textos importantes y elementos de alto contraste.
  - **Terciario:** Verde `#10B981`, utilizado para indicar estados correctos, productos activos, ingresos o acciones exitosas.
  - **Neutral:** Gris `#64748B`, empleado en información secundaria, iconos y etiquetas.
  - **Rojo:** Utilizado para alertas críticas, productos vencidos, stock crítico y errores.
  - **Amarillo/Naranja:** Utilizado para advertencias y productos próximos a vencer.

- **Spacing:**
  - Los módulos mantienen márgenes y separaciones constantes entre tarjetas, tablas y formularios.
  - Las tarjetas utilizan bordes suavemente redondeados.
  - La información se distribuye mediante bloques y columnas para evitar la saturación visual.
  - Los indicadores principales cuentan con mayor espacio para facilitar su identificación.

- **Iconografía:**
  - Se utilizan iconos simples acompañados de texto para facilitar la comprensión.
  - Los iconos permiten diferenciar rápidamente acciones como registrar ingreso, registrar salida, registrar merma, consultar inventario o acceder a reportes.
  - Los colores de los iconos también ayudan a comunicar el estado de cada operación.

---

### 4.1.2. Web Style Guidelines

BodeGo está diseñado principalmente como una **aplicación web de gestión interna**, por lo que la interfaz busca aprovechar el espacio disponible en computadoras utilizadas en caja, oficina o almacén.

Los diseños presentan una navegación lateral permanente y un área principal destinada a dashboards, tablas, gráficos y operaciones.

- **Diseño Responsivo:**
  - **En Computadora (Desktop):** Se mantiene un menú lateral fijo y el contenido se distribuye utilizando tarjetas, tablas y columnas.
  - **En Tablet:** El contenido puede reducir el número de columnas y reorganizar tarjetas de forma vertical.
  - **En Celular:** Las tarjetas y controles se presentan en una sola columna y el menú lateral puede transformarse en un menú desplegable.

- **Componentes Web:**
  - **Botón Primario:** Fondo azul para acciones principales como “Nuevo producto”, “Registrar operación” o “Lanzar oferta”.
  - **Botón Secundario:** Fondo claro o borde azul para acciones complementarias como editar, ver detalle o cancelar.
  - **Botón de Peligro:** Rojo para acciones relacionadas con eliminación, errores o estados críticos.

- **Tarjetas de Indicadores:**
  - Presentan información resumida como productos totales, stock crítico, productos por vencer y mermas.
  - Incluyen iconos y colores que ayudan a diferenciar cada indicador.
  - Se ubican principalmente en la parte superior de los dashboards.

- **Tablas:**
  - Se utilizan para mostrar productos, lotes, empleados y operaciones.
  - Presentan columnas claramente separadas.
  - Incorporan estados mediante etiquetas de colores como **Activo**, **Crítico**, **Próximo a vencer** o **Vencido**.
  - Pueden incluir buscadores, filtros y paginación.

- **Formularios:**
  - Campos de entrada con bordes simples y etiquetas visibles.
  - Los formularios deben mostrar mensajes claros cuando un dato sea incorrecto.
  - Las acciones de guardar o registrar deben destacar sobre las opciones secundarias.

- **Navegación:**
  - Barra lateral ubicada en el lado izquierdo.
  - Logo de BodeGo ubicado en la parte superior.
  - El módulo seleccionado se diferencia mediante color de fondo o texto destacado.
  - En la parte inferior se muestra información del usuario y la opción para cerrar sesión.

- **Interacción:**
  - Los cambios de estado deben mostrarse inmediatamente después de registrar una operación.
  - Las acciones importantes deben generar mensajes de confirmación.
  - Los elementos interactivos deben cambiar visualmente al pasar el cursor.
  - Los gráficos y tablas deben mantener una lectura sencilla sin sobrecargar la pantalla.

- **Accesibilidad:**
  - Alto contraste entre fondo y texto.
  - Los estados no deben identificarse únicamente mediante colores, sino también mediante texto o iconos.
  - Los botones principales deben tener un tamaño suficiente para ser identificados fácilmente.

---

## 4.2. Information Architecture
### 4.2.1. Organization Systems

La arquitectura de información de BodeGo se organiza mediante sistemas **jerárquicos, secuenciales y matriciales**, permitiendo que cada usuario pueda acceder rápidamente a las funciones correspondientes a su rol.

Los mockups muestran una clara separación entre el Dashboard del Administrador y el Dashboard del Empleado, además de módulos especializados para inventario, vencimientos, alertas, reportes, empleados y configuración.

- **Sistema Jerárquico:**
  - **Dashboard Administrador:** Primero se muestran indicadores generales como productos totales, stock crítico, productos por vencer y mermas. Después se muestran alertas, movimientos, productos vendidos y lotes próximos a vencer.
  - **Dashboard Empleado:** Primero se muestran ingresos, salidas y mermas del día; posteriormente aparecen las operaciones rápidas y el historial diario.
  - **Inventario:** Se muestra primero el catálogo general y posteriormente el detalle de cada producto.
  - **Vencimientos:** Se priorizan primero los productos vencidos o próximos a vencer.

- **Sistema Secuencial:**
  - **Registro de Producto:** Datos generales → categoría → stock → precio → información del lote → guardar.
  - **Registro de Ingreso:** Seleccionar producto → ingresar cantidad → registrar lote → confirmar.
  - **Registro de Salida:** Seleccionar producto → indicar cantidad → confirmar operación.
  - **Registro de Merma:** Seleccionar producto → cantidad → motivo → confirmar registro.
  - **Gestión de Vencimiento:** Identificar producto → revisar días restantes → seleccionar acción → actualizar inventario.

- **Sistema Matricial:**
  - **Inventario:** Producto + categoría + estado.
  - **Vencimientos:** Producto + lote + fecha de vencimiento + estado.
  - **Operaciones:** Tipo de operación + empleado + fecha + producto.
  - **Empleados:** Nombre + rol + turno + estado.
  - **Reportes:** Fecha + categoría + producto + tipo de movimiento.

- **Esquemas de Categorización:**
  - **Por Rol:** Administrador y Empleado.
  - **Por Función:** Dashboard, Inventario, Vencimientos, Alertas, Reportes, Empleados y Configuración.
  - **Por Estado:** Activo, stock bajo, stock crítico, próximo a vencer y vencido.
  - **Cronológico:** Las operaciones y alertas se presentan comenzando por las más recientes.
  - **Por Prioridad:** Los productos con mayor riesgo de vencimiento o falta de stock aparecen primero.

---

### 4.2.2. Labeling Systems

El sistema de etiquetado de BodeGo utiliza palabras breves y relacionadas directamente con las actividades realizadas en un minimarket. El objetivo es que Administradores y Empleados puedan reconocer cada función sin conocimientos técnicos.

## Etiquetas Principales de Navegación

- **Dashboard:** Resumen del estado actual del minimarket.
- **Inventario:** Gestión y consulta de productos y stock.
- **Vencimientos:** Control de productos y lotes próximos a caducar.
- **Alertas:** Notificaciones sobre situaciones que requieren atención.
- **Reportes:** Visualización de métricas e indicadores del negocio.
- **Empleados:** Gestión del personal y permisos.
- **Configuración:** Ajustes generales del sistema.

## Etiquetas de Acciones

- **“Nuevo producto”**: Registra un producto en el inventario.
- **“Registrar ingreso”**: Añade unidades al stock.
- **“Registrar salida”**: Registra productos que salen del inventario.
- **“Registrar merma”**: Registra productos perdidos, dañados o vencidos.
- **“Consultar inventario”**: Permite revisar productos disponibles.
- **“Lanzar oferta”**: Permite aplicar una estrategia de liquidación.
- **“Ver producto”**: Abre información detallada del producto.
- **“Editar”**: Permite modificar información registrada.

## Etiquetas Contextuales

- **Éxito:** “Operación registrada correctamente”.
- **Stock bajo:** “Quedan pocas unidades disponibles”.
- **Stock crítico:** “Producto con stock crítico”.
- **Próximo a vencer:** “Producto próximo a vencer”.
- **Vencido:** “Producto vencido”.
- **Error:** “No se pudo completar la operación. Inténtalo nuevamente”.

---

### 4.2.3. SEO Tags and Meta Tags

En esta sección se definen los principales **SEO Tags y Meta Tags** utilizados en BodeGo, tanto para la **Landing Page** como para las páginas principales de la **Web Application**.

El objetivo es mejorar la identificación del sitio en los motores de búsqueda y mantener una estructura clara en los títulos y descripciones de cada página. En el caso de las secciones internas de la aplicación, se evita su indexación debido a que contienen información privada del minimarket.

### Landing Page

La Landing Page es la página pública principal de BodeGo y está orientada a presentar la solución, sus beneficios y funcionalidades.

| Tag | Valor |
|---|---|
| **Title** | BodeGo \| Gestión de Inventario para Minimarkets |
| **Description** | BodeGo es una plataforma web que ayuda a los minimarkets a controlar su stock, gestionar productos perecibles, reducir mermas y supervisar sus operaciones diarias. |
| **Keywords** | BodeGo, gestión de inventario, minimarket, control de stock, productos perecibles, control de vencimientos, mermas, inventario digital |
| **Author** | Equipo BodeGo |
| **Robots** | index, follow |
| **Language** | es |
| **Viewport** | width=device-width, initial-scale=1.0 |

**Implementación:**

```html
<title>BodeGo | Gestión de Inventario para Minimarkets</title>

<meta
  name="description"
  content="BodeGo es una plataforma web que ayuda a los minimarkets a controlar su stock, gestionar productos perecibles, reducir mermas y supervisar sus operaciones diarias."
/>

<meta
  name="keywords"
  content="BodeGo, gestión de inventario, minimarket, control de stock, productos perecibles, control de vencimientos, mermas, inventario digital"
/>

<meta name="author" content="Equipo BodeGo" />
<meta name="robots" content="index, follow" />
<meta name="language" content="Spanish" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

---

### Web Application

Las páginas internas de BodeGo están orientadas al uso de Administradores y Empleados. Debido a que contienen información operativa y requieren autenticación, no deben ser indexadas por los motores de búsqueda.

| Página | Title | Description | Keywords | Author | Robots |
|---|---|---|---|---|---|
| **Inicio de Sesión** | Iniciar Sesión \| BodeGo | Accede a BodeGo para gestionar el inventario, productos, vencimientos y operaciones de tu minimarket. | BodeGo, iniciar sesión, inventario minimarket, gestión de stock | Equipo BodeGo | noindex, nofollow |
| **Dashboard Administrador** | Dashboard Administrador \| BodeGo | Visualiza el estado general del inventario, alertas, productos por vencer y operaciones del minimarket. | dashboard, BodeGo, inventario, stock, alertas, vencimientos | Equipo BodeGo | noindex, nofollow |
| **Inventario** | Inventario \| BodeGo | Consulta y administra los productos, categorías, stock y estado del inventario del minimarket. | inventario, productos, stock, BodeGo, minimarket | Equipo BodeGo | noindex, nofollow |
| **Vencimientos** | Control de Vencimientos \| BodeGo | Supervisa lotes y productos próximos a vencer para reducir pérdidas y mejorar la rotación del inventario. | vencimientos, productos perecibles, lotes, mermas, BodeGo | Equipo BodeGo | noindex, nofollow |
| **Alertas** | Centro de Alertas \| BodeGo | Revisa alertas relacionadas con stock crítico, productos próximos a vencer y operaciones del minimarket. | alertas, stock crítico, vencimientos, BodeGo | Equipo BodeGo | noindex, nofollow |
| **Reportes** | Reportes y Analítica \| BodeGo | Consulta reportes e indicadores sobre inventario, movimientos, productos y mermas del minimarket. | reportes, analítica, inventario, mermas, stock, BodeGo | Equipo BodeGo | noindex, nofollow |
| **Empleados** | Gestión de Empleados \| BodeGo | Administra empleados, roles, permisos y actividad operativa dentro del minimarket. | empleados, roles, permisos, personal, BodeGo | Equipo BodeGo | noindex, nofollow |
| **Dashboard Empleado** | Dashboard Empleado \| BodeGo | Consulta operaciones diarias y accede al registro de ingresos, salidas y mermas del inventario. | empleado, operaciones, inventario, ingresos, salidas, mermas | Equipo BodeGo | noindex, nofollow |
| **Operaciones** | Operaciones de Inventario \| BodeGo | Registra ingresos, salidas y mermas de productos para mantener actualizado el stock del minimarket. | operaciones, ingresos, salidas, mermas, stock, BodeGo | Equipo BodeGo | noindex, nofollow |

---

### Consideraciones de Indexación

La **Landing Page** utiliza:

```html
<meta name="robots" content="index, follow" />
```

Esto permite que los motores de búsqueda puedan encontrar y mostrar BodeGo en los resultados de búsqueda.

Por otro lado, las páginas internas de la **Web Application** utilizan:

```html
<meta name="robots" content="noindex, nofollow" />
```

Esto evita que páginas como Dashboard, Inventario, Empleados, Reportes u Operaciones sean indexadas, ya que contienen información interna y requieren autenticación para acceder.

---

### 4.2.4. Searching Systems

El sistema de búsqueda de BodeGo permite localizar rápidamente productos, lotes, empleados y operaciones, reduciendo el tiempo necesario para revisar grandes cantidades de información.

- **Herramientas de Búsqueda:**
  - **Barra de búsqueda:** Disponible principalmente en Inventario y otras pantallas con grandes cantidades de registros.
  - **Filtro por categoría:** Permite visualizar productos pertenecientes a una categoría determinada.
  - **Filtro por estado:** Permite mostrar productos activos, con stock bajo, críticos o vencidos.
  - **Filtro por fechas:** Utilizado en reportes, operaciones y vencimientos.
  - **Filtro por lote:** Facilita la identificación de productos perecibles.

- **Búsqueda en Inventario:**
  - Código del producto.
  - Nombre.
  - Categoría.
  - Estado.
  - Cantidad disponible.

- **Búsqueda en Vencimientos:**
  - Producto.
  - Número de lote.
  - Fecha de vencimiento.
  - Días restantes.
  - Nivel de prioridad.

- **Visualización de Resultados:**
  - Los resultados se presentan principalmente mediante tablas.
  - Los estados importantes se identifican mediante colores y etiquetas.
  - Los resultados pueden organizarse por prioridad o fecha de vencimiento.
  - Cuando no existan coincidencias se puede mostrar: **“No se encontraron resultados con los filtros seleccionados.”**

---

### 4.2.5. Navigation Systems

El sistema de navegación de BodeGo busca reducir la cantidad de pasos necesarios para acceder a las principales funciones del minimarket. La navegación se adapta de acuerdo con los permisos del Administrador y del Empleado.

## Estructura de Navegación del Administrador

La barra lateral puede incluir:

**Dashboard | Inventario | Vencimientos | Alertas | Reportes | Empleados | Configuración**

El Administrador tiene acceso a funciones de supervisión, análisis y configuración.

## Estructura de Navegación del Empleado

La navegación del Empleado debe concentrarse principalmente en las operaciones necesarias durante su jornada:

**Dashboard | Inventario | Operaciones**

Desde el Dashboard también dispone de accesos rápidos para:

- Registrar ingreso.
- Registrar salida.
- Registrar merma.
- Consultar inventario.

## Técnicas de Navegación

- **Menú lateral:** Permite desplazarse entre módulos sin regresar al inicio.
- **Acciones rápidas:** Permiten realizar las operaciones más frecuentes desde el Dashboard.
- **Breadcrumbs o rutas:** Facilitan regresar desde el detalle de un producto hacia el inventario.
- **Paginación:** Utilizada en tablas con gran cantidad de productos, empleados u operaciones.
- **Filtros:** Permiten reducir el contenido sin cambiar de pantalla.

## Estados de Navegación

- **Cargando:** Se muestran indicadores visuales mientras se obtiene la información.
- **Sin resultados:** Se informa cuando una búsqueda o filtro no tiene coincidencias.
- **Error:** Se muestra un mensaje indicando que no fue posible cargar la información.
- **Operación exitosa:** Se confirma inmediatamente después de registrar un ingreso, salida o merma.
- **Alerta crítica:** Los elementos que necesitan atención inmediata se destacan mediante rojo.
- **Advertencia:** Los productos próximos a vencer o con stock bajo se identifican con amarillo o naranja.

---

## 4.3. Landing Page UI Design
### 4.3.1. Landing Page Wireframe

![WireframeL1](Recursos/images/Landing1.png)
---
![WireframeL2](Recursos/images/Landing2.png)
---
![WireframeL3](Recursos/images/Landing3.png)
---
![WireframeL4](Recursos/images/Landing4.png)
---
![WireframeL5](Recursos/images/Landing5.png)
---

### 4.3.2. Landing Page Mock-ups

![LPMock-Up1](Recursos/images/LandingPage-mockup1.jpg)
---

![LPMock-Up2](Recursos/images/LandingPage-mockup2.jpg)
---

## 4.4. Web Applications UX/UI Design
### 4.4.1. Web Applications Wireframes

![Wireframe 1](Recursos/images/WF1.png)

---

![Wireframe 2](Recursos/images/WF2.png)

---

![Wireframe 3](Recursos/images/WF3.png)

---

![Wireframe 4](Recursos/images/WF4.png)

---

![Wireframe 5](Recursos/images/WF5.png)

---

![Wireframe 6](Recursos/images/WF6.png)

---

![Wireframe 7](Recursos/images/WF7.png)

---

![Wireframe 8](Recursos/images/WF8.png)

---

![Wireframe 9](Recursos/images/WF9.png)

---

![Wireframe 10](Recursos/images/WF10.png)

---

![Wireframe 11](Recursos/images/WF11.png)

---

![Wireframe 12](Recursos/images/WF12.png)

---

![Wireframe 13](Recursos/images/WF13.png)

---

![Wireframe 14](Recursos/images/WF14.png)

---
enlace: https://www.figma.com/design/lkkyQ42TCu70ZypY4hiuMi/Figma-Proxy?node-id=4-2&t=ZKhGhyVBP4tT2C8g-1

### 4.4.2. Web Applications Wireflow Diagrams
![Wireflow 0](Recursos/images/Wireflow_App.png)

---

enlace: https://www.figma.com/design/lkkyQ42TCu70ZypY4hiuMi/Figma-Proxy?node-id=9-8766&t=ZKhGhyVBP4tT2C8g-1

---

### 4.4.3. Web Applications Mock-ups
![Mockup App 1](Recursos/images/Mockup-App1.png)

---

![Mockup App 2](Recursos/images/Mockup-App2.png)

---

![Mockup App 3](Recursos/images/Mockup-App3.png)

---

![Mockup App 4](Recursos/images/Mockup-App4.png)

---

![Mockup App 5](Recursos/images/Mockup-App5.png)

---

![Mockup App 6](Recursos/images/Mockup-App6.png)

---

![Mockup App 7](Recursos/images/Mockup-App7.png)

---

![Mockup App 8](Recursos/images/Mockup-App8.png)

---

![Mockup App 9](Recursos/images/Mockup-App9.png)

---

![Mockup App 10](Recursos/images/Mockup-App10.png)

---

![Mockup App 11](Recursos/images/Mockup-App11.png)

---

![Mockup App 12](Recursos/images/Mockup-App12.png)

---

![Mockup App 13](Recursos/images/Mockup-App13.png)

---

![Mockup App 14](Recursos/images/Mockup-App14.png)

---
Enlace de Figma: https://www.figma.com/design/lkkyQ42TCu70ZypY4hiuMi/Figma-Proxy?node-id=4-2&t=ZKhGhyVBP4tT2C8g-1
---

### 4.4.4. Web Applications User Flow Diagrams

## LEYENDA

![Leyenda Flow Diagram](Recursos/images/LEYENDA.jpg)

## FLUJO DE USUARIO

![Flujo de Usuario Flow Diagram](Recursos/images/FLUJO%20DE%20USUARIO.jpg)

## FLUJO DE ADMINISTRADOR

![Flujo de Administrador Flow Diagram](Recursos/images/FLUJO%20DE%20ADMINISTRADOR.jpg)

## FLUJO DE EMPLEADO

![Flujo de Empleado Flow Diagram](Recursos/images/FLUJO%20DE%20EMPLEADO.jpg)

---

## 4.5. Web Applications Prototyping

---

![WireflowApp](Recursos/images/wireflowapp45.jpg)

Enlance de Figma: https://www.figma.com/design/lkkyQ42TCu70ZypY4hiuMi/Figma-Proxy?node-id=4-2&t=ZKhGhyVBP4tT2C8g-1

![PrototypingVideo](Recursos/images/prototypingvideo.jpg)

Enlace del video: https://drive.google.com/drive/folders/1l4HlhDxX7ZoHEbH96fOAfosutOivB_S6?usp=sharing

---

## 4.6. Domain-Driven Software Architecture
### 4.6.1. Design-Level EventStorming
![Estructura / Captura 1](Recursos/images/es1.png)

---

![Estructura / Captura 2](Recursos/images/es2.png)

---

![Estructura / Captura 3](Recursos/images/es3.png)

---

![Estructura / Captura 4](Recursos/images/es4.png)

---

![Estructura / Captura 5](Recursos/images/es5.png)

---

![Estructura / Captura 6](Recursos/images/es6.png)

---

![Estructura / Captura 7](Recursos/images/es7.png)

---

![Estructura / Captura 8](Recursos/images/es8.png)

---

![Estructura / Captura 9](Recursos/images/es9.png)

---

![Estructura / Captura 9](Recursos/images/es91.png)

---

![Estructura / Captura 9](Recursos/images/es92.png)

---

![Estructura / Captura 9](Recursos/images/es93.png)

---
[Nuestro link del miro](https://miro.com/app/board/uXjVHm55KfI=/)
---

### 4.6.2. Software Architecture Context Diagram
![Context](Recursos/images/SystemContext.png)
### 4.6.3. Software Architecture Container Diagrams
![Container](Recursos/images/Containers.png)

### 4.6.4. Software Architecture Components Diagrams
![Components-Worker](Recursos/images/Components-Worker.png)

---

![Components-API](Recursos/images/Components-API.png)

---
## 4.7. Software Object-Oriented Design

### 4.7.1. Class Diagrams

Los diagramas de clases UML presentan las principales clases, atributos, métodos y relaciones del Backend REST de BodeGo, desarrollado con Java y Spring Boot. El diseño sigue una organización basada en Domain-Driven Design (DDD) y distingue cinco Bounded Contexts: `catalog`, `inventory`, `monitoring`, `operations` y `strategicoffers`.

A continuación, se presenta primero una vista general y luego un diagrama individual para cada Bounded Context. El módulo `shared` contiene componentes reutilizables y no constituye un sexto Bounded Context.

#### Diagrama de clases general

<p align="center">
  <img src="Recursos/images/diagramaClasesOpen.jpeg" alt="Diagrama UML general de clases de BodeGo, organizado en cinco Bounded Contexts" width="95%" />
</p>

<p align="center"><em>Figura 1. Diagrama general de clases UML de BodeGo.</em></p>

#### Bounded Context: Catalog

Contiene las clases relacionadas con la administración de categorías y productos del minimarket.

<p align="center">
  <img src="Recursos/images/catalogOpen.jpeg" alt="Diagrama UML de clases del Bounded Context Catalog" width="90%" />
</p>

<p align="center"><em>Figura 2. Diagrama de clases del Bounded Context Catalog.</em></p>

#### Bounded Context: Inventory

Se centra en la gestión de lotes y sus existencias, de acuerdo con la separación actual del Backend.

<p align="center">
  <img src="Recursos/images/InventoryOpen.jpeg" alt="Diagrama UML de clases del Bounded Context Inventory" width="85%" />
</p>

<p align="center"><em>Figura 3. Diagrama de clases del Bounded Context Inventory.</em></p>

#### Bounded Context: Monitoring

Agrupa las clases relacionadas con alertas de inventario y registros de auditoría.

<p align="center">
  <img src="Recursos/images/MonitoringOpen.jpeg" alt="Diagrama UML de clases del Bounded Context Monitoring" width="90%" />
</p>

<p align="center"><em>Figura 4. Diagrama de clases del Bounded Context Monitoring.</em></p>

#### Bounded Context: Operations

Representa las operaciones de inventario, incluyendo movimientos, conteos físicos, ajustes de stock, mermas y solicitudes de corrección.

<p align="center">
  <img src="Recursos/images/OperationsOpen.jpeg" alt="Diagrama UML de clases del Bounded Context Operations" width="95%" />
</p>

<p align="center"><em>Figura 5. Diagrama de clases del Bounded Context Operations.</em></p>

#### Bounded Context: Strategic Offers

Contiene las clases correspondientes a las ofertas y recomendaciones estratégicas relacionadas con productos y existencias.

<p align="center">
  <img src="Recursos/images/StrategicOfferts.jpeg" alt="Diagrama UML de clases del Bounded Context Strategic Offers" width="90%" />
</p>

<p align="center"><em>Figura 6. Diagrama de clases del Bounded Context Strategic Offers.</em></p>

## 4.8. Database Design

El diseño de base de datos de BodeGo representa la persistencia relacional de los agregados del Backend en PostgreSQL. Los siguientes diagramas muestran las tablas documentadas y sus referencias lógicas, así como su organización según los cinco Bounded Contexts. Las relaciones por identificador representadas en el diseño lógico no deben interpretarse automáticamente como claves foráneas físicas de PostgreSQL.

### 4.8.1. Database Diagrams

#### Diagrama entidad-relación general

La vista general reúne las tablas y referencias lógicas del sistema para facilitar el análisis de sus relaciones.

<p align="center">
  <img src="Recursos/images/dbOpen.jpeg" alt="Diagrama entidad-relación general de la base de datos de BodeGo" width="95%" />
</p>

<p align="center"><em>Figura 7. Diagrama entidad-relación general de BodeGo.</em></p>

#### Diagrama de base de datos por Bounded Context

La siguiente vista presenta las tablas dentro de los límites conceptuales de `catalog`, `inventory`, `monitoring`, `operations` y `strategicoffers`. Esta separación visual corresponde a la organización del dominio, no necesariamente a bases de datos físicas independientes.

<p align="center">
  <img src="Recursos/images/dbOpenBC.jpeg" alt="Diagrama de base de datos de BodeGo agrupado por cinco Bounded Contexts" width="95%" />
</p>

<p align="center"><em>Figura 8. Diagrama de base de datos agrupado por Bounded Context.</em></p>

---

# Capítulo V: Product Implementation, Validation & Deployment

En este capítulo se documenta el proceso de implementación, validación y despliegue de BodeGo, plataforma web desarrollada por la startup Proxy para apoyar la gestión de inventarios y las operaciones de minimarkets. Se presentan las decisiones de configuración del entorno de trabajo, las convenciones de desarrollo y las evidencias correspondientes a los Sprints.

La solución contempla una Landing Page, una aplicación web Frontend y un Backend REST basado en Java y Spring Boot con PostgreSQL. La documentación distingue las actividades planificadas de los resultados implementados, probados y desplegados, de acuerdo con las evidencias disponibles.

## 5.1. Software Configuration Management

La gestión de la configuración de software de BodeGo establece las herramientas, convenciones y recursos que permiten organizar el trabajo del equipo durante el ciclo de vida del proyecto. Esta sección comprende la configuración del entorno de desarrollo, el control de versiones, las convenciones de código y la configuración de despliegue.

## 5.1.1. Software Development Environment Configuration

Para las actividades de gestión, análisis, diseño, implementación, documentación, pruebas y despliegue, el equipo utiliza o considera las siguientes herramientas. Se presentan agrupadas según su propósito, con las direcciones web oficiales visibles y sus imágenes de identificación.

#### Project Management

| Herramienta | Propósito en BodeGo | Imagen |
| :--- | :--- | :---: |
| **Discord** | Facilita la comunicación del equipo, las reuniones de voz, el intercambio de avances y la coordinación de actividades. https://discord.com/ | <img src="Recursos/images/dc1.jpg" alt="Logo de Discord" width="100"> |

**Evidencia de coordinación del equipo:**

<p align="center">
  <img src="Recursos/images/dc2.jpg" alt="Evidencia de reunión del equipo de BodeGo en Discord" width="78%">
</p>
<p align="center"><em>Figura. Evidencia de comunicación y coordinación mediante Discord.</em></p>

#### Requirements Management

| Herramienta | Propósito en BodeGo | Imagen |
| :--- | :--- | :---: |
| **Miro** | Apoya el análisis visual y colaborativo de requisitos y los ejercicios de EventStorming e Impact Mapping. https://miro.com/es/ | <img src="Recursos/images/miro.png" alt="Logo de Miro" width="100"> |
| **UXPressia** | Permite elaborar y organizar artefactos de investigación y UX, como User Personas y User Journey Maps. https://uxpressia.com/ | <img src="Recursos/images/ux.png" alt="Logo de UXPressia" width="100"> |
| **Structurizr** | Permite modelar y documentar la arquitectura mediante el modelo C4 y sus vistas de contexto, contenedores y componentes. https://structurizr.com/ | <img src="Recursos/images/struc.png" alt="Logo de Structurizr" width="100"> |

#### Product UX/UI Design

| Herramienta | Propósito en BodeGo | Imagen |
| :--- | :--- | :---: |
| **Figma** | Facilita la creación colaborativa de wireframes, mock-ups, wireflows y prototipos de la aplicación web. https://www.figma.com/es-la/ | <img src="Recursos/images/figma.png" alt="Logo de Figma" width="100"> |
| **Lucidchart** | Apoya la elaboración de diagramas UML, flujos y diagramas de base de datos para documentar el diseño del sistema. https://lucid.co/es/lucidchart | <img src="Recursos/images/lucid.png" alt="Logo de Lucidchart" width="100"> |

#### Software Development

La solución contempla tecnologías web para la Landing Page y el Frontend, y Java con Spring Boot y PostgreSQL para el Backend REST. Las siguientes herramientas y tecnologías forman parte del entorno de desarrollo descrito en el informe:

| Herramienta o tecnología | Propósito en BodeGo | Imagen |
| :--- | :--- | :---: |
| **HTML5** | Define la estructura y el contenido de las páginas web. https://developer.mozilla.org/es/docs/Web/HTML | <img src="Recursos/images/html.png" alt="Logo de HTML5" width="85"> |
| **CSS** | Define estilos y presentación visual de las interfaces web. https://developer.mozilla.org/es/docs/Web/CSS | <img src="Recursos/images/css.png" alt="Logo de CSS" width="85"> |
| **JavaScript** | Permite implementar interactividad y comportamientos en componentes web cuando corresponde. https://developer.mozilla.org/es/docs/Web/JavaScript | <img src="Recursos/images/js.png" alt="Logo de JavaScript" width="85"> |
| **IntelliJ IDEA** | Entorno de desarrollo utilizado para trabajar con el código Java del Backend. https://www.jetbrains.com/es-es/idea/download/ | <img src="Recursos/images/intell.jpg" alt="Logo de IntelliJ IDEA" width="100"> |

#### Software Testing

**Gherkin** es un lenguaje utilizado para expresar escenarios de comportamiento y criterios de aceptación con la estructura **Given–When–Then**. Su redacción facilita que los integrantes del equipo comprendan las condiciones iniciales, las acciones y los resultados esperados, sin confundir los escenarios documentados con pruebas efectivamente ejecutadas.

#### Software Documentation

| Herramienta | Propósito en BodeGo | Imagen |
| :--- | :--- | :---: |
| **GitHub** | Aloja el informe y los repositorios de código fuente; permite organizar cambios y revisar contribuciones mediante el historial de versiones. https://github.com/ | <img src="Recursos/images/gh6.jpg" alt="Logo de GitHub" width="100"> |

#### Software Deployment

| Herramienta | Propósito en BodeGo | Imagen |
| :--- | :--- | :---: |
| **GitHub Pages** | Servicio de publicación de sitios estáticos utilizado para alojar la Landing Page de BodeGo. https://pages.github.com/ | <img src="Recursos/images/gh7.png" alt="Logo de GitHub Pages" width="100"> |
| **Swagger UI** | Herramienta de documentación interactiva de los endpoints REST del Backend de BodeGo, integrada con OpenAPI mediante `springdoc-openapi`. Permite explorar operaciones, parámetros y respuestas de la API. No constituye por sí misma un servicio de despliegue. https://swagger.io/open-source/swagger-ui/ | <img src="Recursos/images/Swagger-logo.png" alt="Logo de Swagger" width="100"> |

#### Repositorios del proyecto

Los siguientes enlaces corresponden a los repositorios identificados para los artefactos y componentes de BodeGo:

| Repositorio | Enlace |
| :--- | :--- |
| Informe y documentación | https://github.com/SirEthan04/Proxy_Open_Source |
| Landing Page | https://github.com/SirEthan04/Proxy_Open_Source_LandingPage |
| Frontend | https://github.com/Bleim-154/Bodego-frontend.git |
| Backend | https://github.com/Bleim-154/bodego-platform-backend |

#### Software Deployment

| Servicio | Componente y dirección registrada en el informe |
| :--- | :--- |
| **GitHub Pages** | Landing Page pública de BodeGo: https://sirethan04.github.io/Proxy_Open_Source_LandingPage/ |
| **Frontend** | Frontend web desarrollado en Angular: https://bodego-frontend.onrender.com/session |
| **Render** | URL base del Backend: user: shupapisteam@gmail.com password: HolaMundo123+ |

---
### 5.1.2. Source Code Management
---

![Estructura / Captura 9](Recursos/images/gh9.jpg)

---
## GitFlow Implementation
Para organizar el trabajo colaborativo del equipo se utilizará **GitFlow** como modelo de ramificación, empleando Git para el control de versiones.
Este modelo permitirá separar el código estable de BodeGo de las funcionalidades que se encuentren en desarrollo, facilitando que diferentes integrantes del equipo puedan trabajar simultáneamente en módulos como inventario, productos, lotes, mermas, ofertas, usuarios y reportes.

### Main Branch

La rama main será la rama principal y contendrá las versiones estables de BodeGo que se encuentren preparadas para producción.
No se desarrollarán funcionalidades directamente sobre esta rama. Los cambios llegarán a main mediante la integración de ramas release y hotfix.

## Develop Branch

La rama develop contendrá los cambios más recientes del proyecto que serán incluidos en próximas versiones de BodeGo.
Funcionará como punto de integración de las diferentes funcionalidades desarrolladas por el equipo. Antes de que una versión sea incorporada a main, las nuevas características serán integradas y verificadas previamente en develop.

## Feature Branch

Las ramas feature serán utilizadas para desarrollar nuevas funcionalidades de **BodeGo** de forma independiente.
Cada característica deberá contar con su propia rama, permitiendo que los integrantes del equipo trabajen en diferentes módulos sin modificar directamente la rama develop.

## Release Branch

Las ramas release serán utilizadas cuando las funcionalidades previstas para una nueva versión de BodeGo ya hayan sido integradas en develop.
Su objetivo será preparar una versión antes de pasarla a producción. Durante esta etapa podrán realizarse pruebas, ajustes menores y correcciones de errores sin impedir que el equipo continúe desarrollando nuevas características en develop.

## Hotfix Branch

Las ramas hotfix serán utilizadas para corregir errores importantes encontrados en una versión de BodeGo que ya se encuentre en producción.
Estas ramas permitirán solucionar rápidamente un problema sin interrumpir el desarrollo de nuevas funcionalidades que continúe realizándose en develop.

## Support Branch

Para la primera etapa del desarrollo de BodeGo no se utilizarán ramas supoort, debido a que el proyecto no contempla inicialmente el mantenimiento simultáneo de múltiples versiones antiguas del producto.
En caso de que en el futuro BodeGo deba mantener diferentes versiones en producción, podrán incorporarse ramas de soporte específicas.

## Conventional Commits

Para mantener un historial de cambios claro y comprensible, los mensajes de los commits del proyecto BodeGo seguirán la especificación Conventional Commits.

Esta convención permitirá identificar rápidamente el propósito de cada modificación realizada por los integrantes del equipo.¿

La estructura general será: git commit -m <type>[optional scope]: <title>“ -m “<description” 

### Tipos de Conventional Commits
- feat: Incorporación de una nueva funcionalidad.
- fix: Corrección de un error. 
- docs: Cambios en documentación. 
- style: Cambios de formato que no modifican el funcionamiento. 
- refactor: Reestructuración del código sin agregar funcionalidades ni corregir errores. 
- test: Adición o modificación de pruebas. 
- chore: Tareas de mantenimiento o configuración. 
- perf: Mejoras relacionadas con el rendimiento. 

### 5.1.3. Source Code Style Guide & Conventions
Como norma general, todo el código desarrollado para BodeGo deberá utilizar nombres en inglés. Esto incluye variables, funciones, métodos, clases, archivos, atributos y demás elementos utilizados durante el desarrollo.

La finalidad de estas reglas es mantener un código ordenado y fácil de entender para todos los integrantes del equipo.

---

HTML

Use Lowercase Element Names

Los elementos HTML se escribirán en minúsculas.

```html
<section>
    <h2>Inventory</h2>
    <p>Available products</p>
</section>
```

Close All HTML Elements

Todos los elementos HTML que necesiten una etiqueta de cierre deberán cerrarse correctamente.

```html
<section>
    <h2>Inventory</h2>
    <p>Available products</p>
</section>
```

Use Lowercase Attribute Names

Los atributos HTML también se escribirán en minúsculas.

```html
<a href="/inventory">View inventory</a>
```

Use Alternative Text for Images

Las imágenes utilizadas en BodeGo deberán incluir el atributo alt para indicar brevemente su contenido.

```html
<img
    src="assets/bodego-logo.png"
    alt="BodeGo logo">
```

Use Semantic HTML Elements

Cuando sea posible, se utilizarán etiquetas semánticas para organizar mejor las páginas.
Algunas de las etiquetas que se utilizarán son:

```text
header
nav
main
section
article
footer
```

Spaces and Equal Signs

No se utilizarán espacios innecesarios alrededor del signo igual en los atributos.

Correcto:

```html
<link rel="stylesheet" href="styles.css">
```

Incorrecto:

```html
<link rel = "stylesheet" href = "styles.css">
```


CSS

ID and Class Naming

Las clases e identificadores CSS deberán utilizar nombres claros y relacionados con el elemento que representan.

```css
#inventory {
}

#dashboard {
}

.product-card {
}

.stock-alert {
}
```
Se evitarán nombres poco descriptivos como:

```css
.box1 {
}

.element2 {
}
```

ID and Class Name Style

Para los nombres de clases e identificadores CSS se utilizará kebab-case.

```css
.product-card {
}

.inventory-table {
}

.stock-alert {
}
```

Shorthand Properties

Cuando sea posible, se utilizarán propiedades abreviadas para evitar código innecesario.

En lugar de:

```css
.product-card {
    margin-top: 16px;
    margin-right: 16px;
    margin-bottom: 16px;
    margin-left: 16px;
}
```

Se utilizará:

```css
.product-card {
    margin: 16px;
}
```

Declaration Order

Las propiedades CSS deberán mantenerse ordenadas para facilitar la lectura del código.

```css
.product-card {
    background: white;
    border: 1px solid #e5e7eb;
    border-radius: 8px;
    display: flex;
    margin: 16px;
    padding: 16px;
    text-align: left;
}
```

JavaScript

Use Expanded Syntax

El código JavaScript deberá escribirse de manera clara y ordenada, colocando cada instrucción en una línea diferente cuando sea necesario.

```javascript
function calculateAvailableStock() {
    console.log("Calculating available stock");
}
```
Variable Naming

Las variables utilizarán camelCase y deberán tener nombres descriptivos en inglés.

```javascript
let availableStock = 20;
let productName = "Milk";
let expirationDate = "2026-10-20";
let criticalStockThreshold = 5;
```

Se evitarán nombres poco claros como:

```javascript
let x;
let data1;
let thing;
```

Declaring Variables

Se utilizará const cuando el valor no necesite cambiar.

```javascript
const productId = 10;
const productName = "Milk";
```

Se utilizará let cuando el valor pueda modificarse.

```javascript
let availableStock = 20;

availableStock = availableStock - 1;
```

Function Naming

Las funciones utilizarán camelCase y sus nombres deberán indicar claramente la acción que realizan.

Ejemplos:

```javascript
function registerProduct() {
}
```

```javascript
function calculateStock() {
}
```

```javascript
function showExpirationAlert() {
}
```

Constants

Las constantes globales podrán utilizar UPPER_SNAKE_CASE.

Ejemplos:

```javascript
const MAX_LOGIN_ATTEMPTS = 5;
const DEFAULT_STOCK_THRESHOLD = 10;
```
Java

PascalCase

Las clases utilizarán PascalCase.

```java
public class ProductService {
}
```

```java
public class InventoryService {
}
```

```java
public class BatchService {
}
```

---

camelCase

Los métodos, variables locales, parámetros y atributos utilizarán camelCase.

```java
private int productId;
private String productName;
```
---
Clear Comments

Los comentarios se utilizarán cuando ayuden a entender partes del código que los demas integrantes del grupo no comprendan.

```java
// Checks whether the batch is close to its expiration date.
public boolean isNearExpiration(LocalDate expirationDate) {
    return expirationDate.isBefore(LocalDate.now().plusDays(7));
}
```

---

Single Responsibility

Cada clase deberá encargarse principalmente de una responsabilidad.

- ProductService se encargará de las operaciones relacionadas con productos.
- InventoryService se encargará de las operaciones relacionadas con inventario.
- BatchService se encargará de la gestión de lotes.
- WastageService se encargará del registro y gestión de mermas.

Gherkin

Los escenarios y criterios de aceptación de BodeGo deberán seguir una estructura uniforme y utilizar nombres en inglés.

escriptive and Concise Titles for Scenarios

Los escenarios deberán tener títulos claros que permitan entender rápidamente qué comportamiento se está evaluando.

```gherkin
Feature: User authentication

Scenario: Successful login
    Given the user has an active account
    When the user enters valid credentials
    Then the system should grant access according to the user role
```

Follow the Given-When-Then Structure Consistently

Los escenarios deberán utilizar la estructura Given, When y Then.

- Given: representa la condición inicial.
- When: representa la acción realizada.
- Then: representa el resultado esperado.


Focus on Business-Readable Language

Los escenarios deberán utilizar un lenguaje relacionado con las actividades del minimarket y evitar detalles técnicos de programación.

```gherkin
Scenario: Register damaged product as wastage

    Given the employee finds a damaged product
    When the employee registers the product as wastage
    Then the stock should be updated
    And the wastage should be recorded
```
Add Comments When Necessary

Se podrán agregar comentarios cuando sea necesario explicar el propósito de un escenario.

```gherkin
# This scenario checks the registration of expired products as wastage.

Scenario: Register expired product as wastage

    Given a product batch has expired
    When the employee registers the expired units
    Then the units should be recorded as wastage
    And the stock should be updated
```

### 5.1.4. Software Deployment Configuration

En esta sección se describe la arquitectura y configuración técnica del despliegue de BodeGo para el curso **Desarrollo de Aplicaciones Open Source**, considerando las plataformas y herramientas utilizadas para publicar sus componentes, gestionar la base de datos y permitir la comunicación entre el Frontend Web y los servicios REST.

El ecosistema de BodeGo se compone de tres productos de software diferenciados:

1. **Landing Page y Documentación del Proyecto:** la Landing Page está desarrollada utilizando **HTML, CSS y JavaScript**, permitiendo su publicación mediante alojamiento estático. El informe del proyecto y sus evidencias se administran en el repositorio `Proxy_Open_Source` de GitHub.

2. **Frontend Web Application (Web App):** desarrollada con **Angular 22, TypeScript y Angular Material**. El proyecto utiliza Angular CLI para generar los archivos de producción mediante `npm run build`. Las evidencias del Sprint 3 muestran un despliegue exitoso del Frontend en **Render**, plataforma utilizada para la publicación de la aplicación web.

3. **Backend REST API:** desarrollado con **Java 25, Spring Boot 4, Spring Data JPA y PostgreSQL**. El Backend se encuentra configurado como servicio web en **Render**, utilizando Docker para su construcción y ejecución. La base de datos se administra mediante una instancia PostgreSQL de Render y la documentación REST se proporciona mediante OpenAPI y Swagger UI.

**Configuración técnica del despliegue**

| Componente | Plataforma / Tecnología | Configuración |
|---|---|---|
| Landing Page | HTML, CSS y JavaScript | Publicación mediante alojamiento estático; URL de producción pendiente de verificación. |
| Documentación | GitHub | Almacenamiento del informe, imágenes y evidencias del proyecto. |
| Frontend Web | Angular 22 y Render | Compilación con `npm run build` y publicación de la aplicación web. |
| Backend REST | Java 25, Spring Boot 4, Docker y Render | Construcción del servicio desde GitHub utilizando `Dockerfile`. |
| Base de datos | PostgreSQL y Render | Servicio de base de datos administrado, con conexión configurada mediante variables de entorno. |

La configuración del Backend en Render contempla la vinculación con su repositorio de GitHub, la selección de la rama `master` y la construcción mediante Docker. Asimismo, se utilizan variables de entorno para la conexión con PostgreSQL, la configuración de CORS y los parámetros de seguridad necesarios para ejecutar la API.

Durante el proceso de despliegue se verificaron los registros de inicio de Spring Boot y el estado del servicio en Render. Las evidencias recopiladas para el Sprint 3 muestran la creación de la instancia PostgreSQL, la configuración del Backend y el despliegue exitoso tanto del Backend como del Frontend Web.

Para completar la validación funcional del sistema publicado, se requiere comprobar que el Frontend utilice la URL pública correcta del Backend y que las solicitudes REST puedan realizarse desde el dominio autorizado.

**Repositorio del informe:**

https://github.com/SirEthan04/Proxy_Open_Source

---

## 5.2. Landing Page, Services & Applications Implementation
### 5.2.1. Sprint 1
## Sprint 1 - Desarrollo de la Landing Page de BodeGo
Durante el Sprint 1, el equipo se enfocó en desarrollar la primera versión funcional de la Landing Page de BodeGo.
El objetivo fue transformar los wireframes y diseños realizados previamente en una página web funcional que permitiera presentar de manera clara la solución propuesta para los minimarkets.

#### 5.2.1.1. Sprint Planning 1

El Sprint Planning permitió organizar y definir las actividades que serían desarrolladas durante el Sprint 1 de BodeGo.

Durante esta reunión, el equipo estableció como objetivo principal desarrollar la primera versión funcional de la Landing Page de BodeGo, con el propósito de presentar la propuesta de valor del producto, sus beneficios, sus principales funcionalidades y un medio de contacto para los visitantes.

| **Sprint #** | **Sprint 1** |
|---|---|
| **Sprint Planning Background** | El Sprint tiene como objetivo desarrollar la primera versión funcional de la Landing Page de BodeGo, enfocándose en la presentación del producto y sus principales características. |
| **Date** | 17-09-2026 |
| **Time** | 5:00 pm |
| **Location** | Discord |
| **Prepared By** | Equipo de desarrollo BodeGo |
| **Attendees (to planning meeting)** | Dany / Mateo / Yorch / Johan / Gior |
| **Sprint 0 Review Summary** | No existe un sprint previo, debido a que este es el primer sprint del proyecto. |
| **Sprint 0 Retrospective Summary** | No existe un sprint previo del cual obtener conclusiones o acciones de mejora. |
| **Sprint Goal & User Stories** | **US01–US05** |
| **Sprint 1 Goal** | Desarrollar una Landing Page funcional y responsive para BodeGo que permita a los visitantes conocer la propuesta de valor de la plataforma, sus beneficios, sus principales funcionalidades y su funcionamiento general, además de proporcionar un formulario de contacto para solicitar información adicional. |
| **Sprint 1 Velocity** | 13 Story Points (estimación actualizada del trabajo comprometido). |
| **Sum of Story Points** | 13 Story Points. |

#### 5.2.1.2. Aspect Leaders and Collaborators

Durante el Sprint 1 se identificaron los principales aspectos de trabajo necesarios para implementar la Landing Page de BodeGo.

| Team Member (Last Name, First Name) | GitHub Username | Landing Page Structure & Navigation | Product Benefits & Impact | Product Features & Explanation | Contact & Footer Section | Responsive Design |
|---|---|---|---|---|---|---|
| Dany Chavez | Danysss-cmd | L | C | C | - | C |
| Mateo Caldas | Ethan.Matt | C | L | C | - | C |
| Yorch Blanco | Bleim-154 | C | C | L | - | C |
| Johan Saravia | yowuan | - | C | C | L | C |
| Giordano Trejo | igogriogriorgiori | C | C | C | C | L |

#### 5.2.1.3. Sprint Backlog 1

Durante el Sprint 1, las actividades estuvieron orientadas al desarrollo de la primera versión funcional de la Landing Page de BodeGo.

El objetivo principal fue transformar los wireframes y mockups previamente diseñados en una interfaz web funcional que permita comunicar la propuesta de valor del producto, presentar sus principales funcionalidades y captar potenciales usuarios interesados en la solución.

![Evidencia Sprint Backlog N1](Recursos/images/sprintbacklogN1OP.jpg)
Enlace: [https://trello.com/invite/b/6aac64ebaf51e9bfb4c107de/ATTI7980c4d39c19509f8439a763ed2f3081F674FEDD/bodego](https://trello.com/invite/b/6aac64ebaf51e9bfb4c107de/ATTI7980c4d39c19509f8439a763ed2f3081F674FEDD/bodego)

---


| **User Story ID** | **Story Title** | **Task ID** | **Task Title** | **Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
|---|---|---|---|---|---:|---|---|
| US01 | Visualización de la Propuesta de Valor | TSK001 | Create Landing Page Structure | Crear la estructura inicial de la Landing Page tomando como referencia los wireframes definidos, incluyendo componentes, archivos y estilos generales. | 2 | Dany | Done |
| US01 | Visualización de la Propuesta de Valor | TSK002 | Implement Navigation Bar | Implementar la barra de navegación principal con el logo de BodeGo, enlaces de navegación y acceso a las secciones informativas. | 2 | Dany | Done |
| US01 | Visualización de la Propuesta de Valor | TSK003 | Implement Hero Section | Desarrollar la sección principal de la Landing Page para comunicar la propuesta de valor de BodeGo mediante un título, descripción e información destacada del producto. | 3 | Dany | Done |
| US02 | Consulta de Beneficios de BodeGo | TSK004 | Implement Benefits Section | Implementar la sección de beneficios para presentar las ventajas de BodeGo relacionadas con el control de inventario, reducción de mermas y organización del negocio. | 4 | Mateo | Done |
| US02 | Consulta de Beneficios de BodeGo | TSK005 | Implement Impact Section | Desarrollar la sección de impacto para explicar cómo BodeGo contribuye a mejorar el control de productos y reducir pérdidas operativas. | 2 | Mateo | Done |
| US03 | Presentación de Funcionalidades Principales | TSK006 | Implement Solutions Section | Desarrollar la sección que presenta las funcionalidades principales de BodeGo, incluyendo inventario, movimientos, alertas y reportes. | 3 | Yorch | Done |
| US03 | Presentación de Funcionalidades Principales | TSK007 | Adapt Features Section to Responsive Design | Adaptar la presentación de funcionalidades y sus elementos visuales para mantener una distribución adecuada en dispositivos móviles, tablets y computadoras. | 2 | Diego | Done |
| US04 | Explicación del Funcionamiento de BodeGo | TSK008 | Implement How It Works Section | Implementar la sección que explica el funcionamiento general de BodeGo y las actividades que pueden realizar el Administrador y el Empleado. | 3 | Yorch | Done |
| US04 | Explicación del Funcionamiento de BodeGo | TSK009 | Adapt How It Works Section to Responsive Design | Adaptar los pasos y elementos de la sección de funcionamiento para asegurar su correcta visualización en dispositivos de diferentes tamaños. | 3 | Diego | Done |
| US05 | Formulario de Contacto Comercial | TSK010 | Implement Contact Section | Implementar el formulario de contacto para permitir que los visitantes interesados proporcionen sus datos y soliciten información adicional sobre BodeGo. | 3 | Johan | Done |
| US05 | Formulario de Contacto Comercial | TSK011 | Implement Footer Section | Implementar el pie de página con información general de BodeGo, enlaces relevantes y datos de contacto. | 2 | Johan | Done |


---

#### 5.2.1.4. Development Evidence for Sprint Review
---

| Repository | Branch | Commit ID | Commit Message | Commit Message Body | Committed on |
|---|---|---|---|---|---|
| Danysss-cmd/Landing Page Repository | feature/hero-section | 371ee21 | feat: implement BodeGo value proposition section | Desarrollo de la sección principal de la Landing Page para presentar la propuesta de valor de BodeGo y comunicar su propósito a los visitantes. | 17/09/2026 |
| SirEthan04/Landing Page Repository | feature/value-proposition | fa49632 | feat: implement product benefits section | Implementación de la sección de beneficios de BodeGo, destacando el control de inventario, la reducción de pérdidas y la organización operativa del negocio. | 17/09/2026 |
| Bleim-154/Landing Page Repository | feature/solutions-section | 003f372 | feat: implement main product features section | Desarrollo de la sección de funcionalidades principales de BodeGo, presentando las capacidades de inventario, movimientos, alertas y reportes. | 17/09/2026 |
| SirEthan04//Landing Page Repository | feature/impact-section | 7182b63 | feat: implement BodeGo business impact section | Implementación de la sección de impacto para explicar cómo BodeGo contribuye a mejorar la gestión del minimarket y reducir las pérdidas operativas. | 17/09/2026 |
| yowuan/Landing Page Repository | feature/contact-form | e281064 | feat: implement commercial contact form | Desarrollo del formulario de contacto comercial para permitir que los visitantes interesados proporcionen sus datos y soliciten información adicional sobre BodeGo. | 17/09/2026 |
| Diego27-16/Landing Page Repository | feature/footer | dfb92c0 | feat: implement landing page footer section | Implementación del pie de página de BodeGo con información general del producto, enlaces relevantes y datos de contacto. | 17/09/2026 |

---
#### 5.2.1.5. Execution Evidence for Sprint Review
---

![Estructura / Captura 9](Recursos/images/nl1.jpg)

---
![Estructura / Captura 9](Recursos/images/nl2.jpeg)

---
![Estructura / Captura 9](Recursos/images/nl3.jpeg)

---
![Estructura / Captura 9](Recursos/images/nl4.jpeg)

---
![Estructura / Captura 9](Recursos/images/nl5.jpeg)

---
![Estructura / Captura 9](Recursos/images/nl6.jpeg)

---
![Estructura / Captura 9](Recursos/images/nl7.jpeg)

---
![Estructura / Captura 9](Recursos/images/nl8.jpeg)

---
![Estructura / Captura 9](Recursos/images/nl9.jpeg)

---
![Estructura / Captura 9](Recursos/images/nl10.jpeg)

---
![Estructura / Captura 9](Recursos/images/nl11.jpeg)

---

Landing Page Desplegada: https://sirethan04.github.io/Proxy_Open_Source_LandingPage/

---

#### 5.2.1.6. Services Documentation Evidence for Sprint Review
Se ha omitido la sección de la aplicación web debido a que solo se ha desarrollado la Landing Page. Se ofrecerá más información sobre la aplicación en
una etapa posterior del desarrollo.

#### 5.2.1.7. Software Deployment Evidence for Sprint Review
Se ha omitido la sección de la aplicación web debido a que solo se ha desarrollado la Landing Page. Se ofrecerá más información sobre la aplicación en
una etapa posterior del desarrollo.

#### 5.2.1.8. Team Collaboration Insights during Sprint
---

![Estructura / Captura 9](Recursos/images/gh8.png)

---
![Estructura / Captura 9](Recursos/images/ghe.png)

---

### 5.2.2. Sprint 2

## Sprint 2 - Desarrollo del Frontend Web de BodeGo

Durante el Sprint 2, el equipo se enfocó en desarrollar la primera versión funcional del Frontend Web de BodeGo.

El objetivo fue implementar las principales vistas de la aplicación, permitiendo la navegación entre módulos, consulta del inventario, visualización de productos, alertas, reportes y demás funcionalidades definidas para esta etapa.

#### 5.2.2.1. Sprint Planning 2

El Sprint Planning permitió organizar y definir las actividades que serían desarrolladas durante el Sprint 2 de BodeGo.

Durante esta reunión, el equipo estableció como objetivo principal desarrollar la primera versión funcional del Frontend Web de BodeGo, implementando las vistas de los principales módulos de la aplicación y preparando la integración inicial con los servicios REST del catálogo.

| **Sprint #** | **Sprint 2** |
|---|---|
| **Sprint Planning Background** | El Sprint tiene como objetivo desarrollar la primera versión funcional del Frontend Web de BodeGo, incluyendo las vistas principales del sistema, la navegación entre módulos, la visualización de información operativa y la consulta inicial del catálogo de productos mediante un servicio REST. |
| **Date** | 04-10-2026 |
| **Time** | 2:00 pm |
| **Location** | Discord |
| **Prepared By** | Equipo de desarrollo BodeGo |
| **Attendees (to planning meeting)** | Dany / Mateo / Yorch / Johan / Gior |
| **Sprint 1 Review Summary** | Durante el Sprint 1 se desarrolló la primera versión funcional de la Landing Page de BodeGo, incluyendo la propuesta de valor, los beneficios del producto, sus principales funcionalidades, la explicación de su funcionamiento y el formulario de contacto. Asimismo, se trabajó en la adaptación de sus secciones a diferentes tamaños de pantalla. |
| **Sprint 1 Retrospective Summary** | Se identificó la necesidad de mantener la consistencia visual, mejorar la adaptabilidad a diferentes dispositivos y organizar las responsabilidades del equipo para facilitar el desarrollo de los módulos internos. También se consideró importante establecer componentes reutilizables y una estructura de navegación clara para la aplicación web. |
| **Sprint Goal & User Stories** | **US06–US15 y TS01** |
| **Sprint 2 Goal** | Desarrollar la primera versión funcional del Frontend Web de BodeGo, implementando el Dashboard Administrativo, la navegación entre módulos y las vistas de inventario, productos, lotes, operaciones, alertas, reportes y negocios. Asimismo, preparar la integración inicial del Frontend con un servicio REST para consultar el catálogo de productos, estableciendo las bases para su posterior integración con los servicios del Backend. |
| **Sprint 2 Velocity** | 38 Story Points (estimación actualizada del trabajo comprometido para el Sprint 2). |
| **Sum of Story Points** | 38 Story Points. |

#### 5.2.2.2. Aspect Leaders and Collaborators

Durante el Sprint 2 se identificaron los principales aspectos de trabajo necesarios para implementar el Frontend Web de BodeGo.

| **Team Member (Last Name, First Name)** | **GitHub Username** | **Frontend Structure & Navigation** | **Dashboard & Business Views** | **Inventory, Products & Lots** | **Operations, Alerts & Reports** | **Responsive Design & UI Consistency** |
|---|---|---|---|---|---|---|
| Dany Chavez | Danysss-cmd | L | C | C | C | C |
| Mateo Caldas | Ethan.Matt | C | L | C | C | C |
| Yorch Blanco | Bleim-154 | C | C | L | C | C |
| Johan Saravia | yowuan | C | C | C | L | C |
| Giordano Trejo | igogriogriorgiori | C | C | C | C | L |

#### 5.2.2.3. Sprint Backlog 2

Durante el Sprint 2, las actividades estuvieron orientadas al desarrollo de la primera versión funcional del Frontend Web de BodeGo.

El objetivo principal fue implementar las principales vistas de la aplicación y permitir la navegación entre sus diferentes módulos.

![Evidencia Sprint Backlog N2](Recursos/images/sprintbacklogN2OP.jpg)

Enlace: [https://trello.com/invite/b/6aac64ebaf51e9bfb4c107de/ATTI7980c4d39c19509f8439a763ed2f3081F674FEDD/bodego](https://trello.com/invite/b/6aac64ebaf51e9bfb4c107de/ATTI7980c4d39c19509f8439a763ed2f3081F674FEDD/bodego)

---

| **User Story ID** | **Story Title** | **Task ID** | **Task Title** | **Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
|---|---|---|---|---|---:|---|---|
| US06 | Visualización del Dashboard Administrativo | TSK012 | Implement dashboard | Desarrollar el dashboard administrativo con indicadores de productos, lotes, stock bajo, alertas y movimientos recientes. | 2 | Mateo | Done |
| US06 | Visualización del Dashboard Administrativo | TSK013 | Validate dashboard indicators and empty states | Revisar la presentación de indicadores y movimientos recientes, verificando la visualización cuando no existen datos disponibles. | 2 | Mateo | Done |
| US07 | Navegación entre Módulos del Sistema | TSK014 | Implement application navigation | Implementar la navegación y configuración de rutas entre los principales módulos de la aplicación web. | 4 | Dany | Done |
| US07 | Navegación entre Módulos del Sistema | TSK015 | Validate application routes and navigation | Verificar que los enlaces y rutas permitan acceder a los módulos correspondientes, identificando posibles errores de navegación. | 4 | Dany | Done |
| US08 | Visualización del Inventario | TSK016 | Implement inventory view | Desarrollar la vista principal del inventario con el listado de productos y la información disponible. | 5 | Yorch | Done |
| US08 | Visualización del Inventario | TSK017 | Validate inventory listing and empty states | Verificar la presentación del listado de inventario y el comportamiento de la vista cuando no existen productos registrados. | 2 | Yorch | Done |
| US09 | Consulta de Información de Productos y Lotes | TSK018 | Implement product and lot details | Implementar la consulta visual de la información del producto seleccionado y de los datos asociados a sus lotes. | 4 | Johan | Done |
| US09 | Consulta de Información de Productos y Lotes | TSK019 | Validate product and lot detail states | Comprobar la visualización de los datos de productos y lotes, incluyendo los mensajes correspondientes cuando la información solicitada no está disponible. | 2 | Johan | Done |
| US10 | Visualización de Operaciones | TSK020 | Implement employee operations | Desarrollar la vista para consultar movimientos de inventario con tipo, cantidad, producto y fecha. | 4 | Johan | Done |
| US10 | Visualización de Operaciones | TSK021 | Validate operations listing | Revisar la presentación de movimientos de inventario y el comportamiento de la vista cuando no existen operaciones registradas. | 2 | Johan | Done |
| US11 | Búsqueda y Filtrado de Productos | TSK022 | Implement search and filters | Implementar la búsqueda y los filtros del inventario, contemplando resultados coincidentes y búsquedas sin resultados. | 5 | Yorch | Done |
| US11 | Búsqueda y Filtrado de Productos | TSK023 | Validate search and filter behavior | Verificar la combinación de criterios de búsqueda, los resultados sin coincidencias y la recuperación del listado al limpiar los filtros. | 2 | Yorch | Done |
| US12 | Visualización de Alertas | TSK024 | Implement alerts view | Desarrollar la vista para consultar las alertas del inventario y sus estados de atención. | 2 | Mateo | Done |
| US12 | Visualización de Alertas | TSK025 | Validate alert display states | Comprobar la presentación de alertas y sus estados, incluyendo el mensaje mostrado cuando no existen alertas disponibles. | 2 | Mateo | Done |
| US13 | Visualización de Reportes | TSK026 | Implement reports view | Desarrollar la vista para consultar los tipos de reportes disponibles de inventario y operaciones. | 3 | Gior | Done |
| US13 | Visualización de Reportes | TSK027 | Validate report selection and display | Verificar el cambio entre los tipos de reportes disponibles y la presentación de resultados o mensajes cuando no existen registros. | 2 | Gior | Done |
| US14 | Gestión Visual de Productos | TSK028 | Implement product management | Desarrollar las opciones visuales para consultar y administrar los productos registrados en el catálogo. | 4 | Dany | Done |
| US14 | Gestión Visual de Productos | TSK029 | Validate product management actions | Revisar el funcionamiento de las acciones visuales de administración de productos y la presentación de mensajes ante operaciones no disponibles. | 2 | Dany | Done |
| US15 | Gestión Visual de Negocios | TSK030 | Implement business management view | Preparar la vista de información del negocio y sus acciones visuales de administración. | 3 | Gior | Done |
| US15 | Gestión Visual de Negocios | TSK031 | Validate business view states | Comprobar la presentación de los datos del negocio y los estados visuales cuando no existen establecimientos disponibles para consultar. | 2 | Gior | Done |
| **TS01** | **Consulta REST Inicial del Catálogo** | **TSK032** | **Configure catalog REST queries** | Preparar el recurso REST inicial para responder a `GET /products` y `GET /products/{id}`, considerando respuestas exitosas, catálogo vacío y producto inexistente. | **2** | **Por asignar** | Done |
| **TS01** | **Consulta REST Inicial del Catálogo** | **TSK033** | **Integrate catalog REST service** | Preparar el consumo de las consultas REST desde el Frontend y controlar los estados de carga y error de las solicitudes. | **2** | **Por asignar** | Done |
| **TS01** | **Consulta REST Inicial del Catálogo** | **TSK034** | **Test catalog REST responses** | Comprobar mediante pruebas las respuestas del catálogo: `200` con productos, `200` con colección vacía y `404` para un producto inexistente; registrar resultados. | **4** | **Por asignar** | Done |


#### 5.2.2.4. Development Evidence for Sprint Review.
---

| Repository | Branch | Commit ID | Commit Message | Commit Message Body | Committed on |
|---|---|---|---|---|---|
| Danysss-cmd/Proxy_Open_Source_Front-end | develop | a4069a8 | feat: implement administrative dashboard view | Desarrollo de la vista del Dashboard Administrativo de BodeGo para visualizar indicadores generales del inventario y el estado operativo del negocio. | 05/10/2026 |
| SirEthan04/Proxy_Open_Source_Front-end | develop | 9e1b553 | feat: implement product lots management view | Desarrollo de la interfaz para consultar y gestionar lotes de productos, incluyendo información de cantidades y fechas de vencimiento. | 05/10/2026 |
| Bleim-154/Proxy_Open_Source_Front-end | develop | 5c41ea5 | feat: implement user access and permissions management | Desarrollo de funcionalidades del Frontend relacionadas con la gestión de accesos, roles y permisos de los usuarios de BodeGo. | 05/10/2026 |
| igogriogriorgiori/Proxy_Open_Source_Front-end | develop | 808803e | feat: implement physical inventory count view | Desarrollo de la interfaz para registrar y consultar conteos físicos, facilitando la comparación entre las existencias registradas y las cantidades verificadas. | 06/10/2026 |
| yowuan/Proxy_Open_Source_Front-end | develop | 4b74f3d | feat: implement inventory movements management view | Desarrollo de la interfaz para registrar y consultar movimientos de inventario, incluyendo entradas, salidas e información de las operaciones realizadas. | 06/10/2026 |

---
#### 5.2.2.5. Execution Evidence for Sprint Review
---

![Estructura / selecuser](Recursos/images/selecuser.jpg)

---
![Estructura / productos](Recursos/images/productosbodego_av3.jpg)

---
![Estructura / panel](Recursos/images/panel_bodego_av3.jpg)

---
![Estructura / categorias](Recursos/images/categorias_bodego_av3.jpg)

---
![Estructura / lotes](Recursos/images/lotes_bodego_av3.jpg)

---
![Estructura / movimientos](Recursos/images/movimientos_bodego_av3.jpg)

---
![Estructura / confis](Recursos/images/confis_bodego_av3.jpg)

---
![Estructura / ajusstock](Recursos/images/ajusstock_bodego_av3.jpg)

---
![Estructura / solicitudes](Recursos/images/solicitudes_bodego_av3.jpg)

---
![Estructura / mermas](Recursos/images/mermas_bodego_av3.jpg)

---

#### 5.2.2.6. Services Documentation Evidence for Sprint Review

Durante el Sprint 2 no se desarrollaron ni documentaron servicios web, debido a que el objetivo principal del sprint fue la implementación del Frontend Web de BodeGo.

La documentación de los servicios y endpoints correspondientes a la lógica del negocio será desarrollada durante el Sprint 3, cuando se inicie la implementación del Backend.

#### 5.2.2.7. Software Deployment Evidence for Sprint Review

Durante el Sprint 2 se realizó el despliegue de la primera versión del Frontend Web de BodeGo utilizando GitHub Pages.

El despliegue permitió publicar la aplicación web y verificar el correcto funcionamiento de las principales vistas desarrolladas durante el sprint.

Actividades realizadas:

1. Integración de los cambios desarrollados en el repositorio del Frontend.
2. Configuración del despliegue mediante GitHub Pages.
3. Publicación de la primera versión del Frontend Web.
4. Verificación de las principales vistas y rutas de la aplicación.
5. Validación del acceso a la aplicación desde el entorno publicado.

**Evidencias del despliegue:**

1. Configuración dentro del Github:
---
![Imagen de la entrevista](Recursos/images/efe3.jpeg)
---
3. Despliegue exitoso del Frontend (Firebase):
---
![Imagen de la entrevista](Recursos/images/efe1.jpeg)
---
5. Verificación y autorizacion en el IntellIdea:
 ---
![Imagen de la entrevista](Recursos/images/efe2.jpeg)
---
7. Aplicación Web publicada.
---
![Imagen de la entrevista](Recursos/images/efe4.jpeg)
---

**Enlace de la aplicación:**  
Enlace: https://proxy-open-source.web.app/dashboard

Únicamente funciona por ahora el enlace para iniciar sesión y muestra los datos de los productos  pero no permite cambiar por el momento porque requiere datos de categoría que no se pueden implementar categorías en mockapi.

#### 5.2.2.8. Team Collaboration Insights during Sprint
---

![Estructura / TeamColaborations](Recursos/images/TeamColaborationsSprint2.jpg)

---
## 5.2.3. Sprint 3

**Sprint 3 – Desarrollo de los servicios Backend de BodeGo**

Durante el Sprint 3 se planificó avanzar en el desarrollo de los servicios REST del Backend de BodeGo, con el propósito de implementar la lógica de negocio necesaria para gestionar el inventario y sus principales operaciones. Asimismo, se realizaron mejoras en la Landing Page y el Frontend Web, orientadas a fortalecer la presentación del producto, optimizar la experiencia de usuario y mejorar las funcionalidades existentes.

#### 5.2.3.1. Sprint Planning 3

El Sprint Planning permitió organizar y definir las actividades que serían desarrolladas durante el Sprint 3 de BodeGo.

Durante esta reunión, se estableció como objetivo principal implementar los servicios REST del Backend de BodeGo para la gestión de productos, categorías, lotes, inventario, movimientos, mermas, conteos físicos y solicitudes de corrección.

Asimismo, se planificaron mejoras en la Landing Page para presentar visualmente los módulos de BodeGo, facilitar el acceso a una demostración interactiva y proporcionar información sobre planes y precios. En el Frontend Web, se consideraron mejoras relacionadas con la selección de sesiones demostrativas, accesibilidad, gestión visual de categorías, visualización del stock por lote, prevención de registros duplicados, manejo de operaciones obsoletas y cambio de idioma.

Estas actividades corresponden a las **User Stories US16–US34 y US51–US60**, así como a las **Technical Stories TS02–TS09**.

| **Sprint #** | **Sprint 3** |
|---|---|
| **Sprint Planning Background** | El Sprint tiene como objetivo desarrollar los servicios principales del Backend de BodeGo mediante operaciones REST para productos, categorías, lotes, disponibilidad de inventario, movimientos, ajustes de stock, mermas, conteos físicos y solicitudes de corrección. Adicionalmente, contempla mejoras en la Landing Page y el Frontend Web para fortalecer la presentación comercial del producto, la experiencia de usuario, la accesibilidad y la interacción con los módulos de inventario. |
| **Date** | 29-10-2026 |
| **Time** | 2:00 pm |
| **Location** | Discord |
| **Prepared By** | Equipo de desarrollo BodeGo |
| **Attendees (to planning meeting)** | Dany / Mateo / Yorch / Johan / Gior |
| **Sprint 2 Review Summary** | Durante el Sprint 2 se desarrolló la primera versión funcional del Frontend Web de BodeGo, incluyendo Dashboard Administrativo, navegación, inventario, productos, lotes, operaciones, alertas, reportes y negocios. Asimismo, se completaron las tareas correspondientes a la Technical Story TS01, relacionadas con la consulta REST inicial del catálogo de productos. Todas las tareas del Sprint Backlog 2 quedaron registradas en estado Done, completando el alcance establecido para dicho sprint. |
| **Sprint 2 Retrospective Summary** | Se identificó la necesidad de continuar fortaleciendo la integración entre el Frontend y los servicios REST del Backend, mantener la coherencia entre los modelos de inventario y las rutas de la API, y mejorar las validaciones y el seguimiento de las operaciones. También se consideró importante perfeccionar la experiencia de usuario mediante mejoras de accesibilidad, formularios y manejo de sesiones demostrativas, aprovechando la estructura desarrollada en el Sprint 2. |
| **Sprint Goal & User Stories** | **US16–US34, US51–US60 y TS02–TS09** |
| **Sprint 3 Goal** | Desarrollar los principales servicios REST de BodeGo para registrar, consultar y actualizar productos, categorías y lotes; gestionar la disponibilidad y los movimientos de inventario; registrar mermas, ajustes y conteos físicos; y administrar solicitudes de corrección, aplicando validaciones y manteniendo la trazabilidad operativa. Complementariamente, mejorar la Landing Page mediante una galería visual de módulos, acceso a una demostración interactiva e información de planes y precios. En el Frontend Web, implementar mejoras de selección de sesiones demostrativas, accesibilidad en formularios y tablas, creación y edición visual de categorías, visualización del stock disponible por lote, prevención de envíos duplicados, invalidación de operaciones obsoletas al cambiar de sesión o negocio y cambio de idioma entre español e inglés. Estas actividades permitirán avanzar en la consolidación del Backend y mejorar la experiencia del usuario, preparando la integración completa de la plataforma para el Sprint 4. |
| **Sprint 3 Velocity** | 154 Story Points (estimación actualizada del trabajo comprometido para el Sprint 3). |
| **Sum of Story Points** | 154 Story Points (118 SP de User Stories y 36 SP de Technical Stories). |

#### 5.2.3.2. Aspect Leaders and Collaborators

Durante el Sprint 3 se identificaron los principales aspectos de trabajo necesarios para continuar el desarrollo de BodeGo, incluyendo la implementación del Backend mediante Java, Spring Boot y una arquitectura basada en Domain-Driven Design (DDD), así como mejoras en la Landing Page y el Frontend Web.

Las responsabilidades se distribuyeron considerando las **User Stories US16–US34 y US51–US60**, junto con las **Technical Stories TS02–TS09**.

En el Backend, las actividades comprendieron la implementación de servicios REST para productos, categorías, lotes, inventario, movimientos, mermas, conteos físicos, ajustes de stock y solicitudes de corrección.

En la Landing Page, se contemplaron mejoras relacionadas con la presentación visual de los módulos, el acceso a una demostración interactiva y la consulta de planes y precios. En el Frontend Web, se incluyeron mejoras de accesibilidad, sesiones demostrativas, formularios, visualización del stock por lote, prevención de registros duplicados, manejo de operaciones obsoletas y cambio de idioma.

| **Team Member (Last Name, First Name)** | **GitHub Username** | **Landing Page Improvements & Demo Access** | **Frontend Features & User Experience** | **Backend Architecture & Catalog Services** | **Inventory, Lots & Stock Management** | **Movements, Wastes & Stock Adjustments** | **Physical Counts & Corrections** | **API Testing & Documentation** |
|---|---|---|---|---|---|---|---|---|
| Dany Chavez | Danysss-cmd | L | C | C | C | C | C | L |
| Mateo Caldas | Ethan.Matt | C | C | C | C | L | C | C |
| Yorch Blanco | Bleim-154 | C | C | L | C | C | C | C |
| Johan Saravia | yowuan | C | C | C | L | C | C | C |
| Giordano Trejo | igogriogriorgiori | C | L | C | C | C | L | C |

---

#### 5.2.3.3. Sprint Backlog 3

Durante el Sprint 3, el equipo planificó el desarrollo de los principales servicios REST del Backend de BodeGo, orientados a la gestión del catálogo, inventario y operaciones del negocio. Asimismo, se incorporaron mejoras en la Landing Page, correspondientes a las **User Stories US51–US53**, y en el Frontend Web, correspondientes a las **US54–US60**, con el propósito de fortalecer la presentación del producto y mejorar la experiencia de usuario.

El sprint comprende **29 User Stories (US16–US34 y US51–US60)** y **8 Technical Stories (TS02–TS09)**, con un total de **154 Story Points planificados**.

![Evidencia Sprint Backlog N3](Recursos/images/sprintbacklogN3OP.jpg)

Enlace: [https://trello.com/invite/b/6aac64ebaf51e9bfb4c107de/ATTI7980c4d39c19509f8439a763ed2f3081F674FEDD/bodego](https://trello.com/invite/b/6aac64ebaf51e9bfb4c107de/ATTI7980c4d39c19509f8439a763ed2f3081F674FEDD/bodego)

---

| **User Story ID** | **Story Title** | **Task ID** | **Task Title** | **Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
|---|---|---|---|---|---:|---|---|
| US16 | Registro de Productos | TSK035 | Implement product registration | Implementar el registro de productos mediante `POST /api/v1/products`, verificando los campos requeridos y la categoría asociada. | 4 | Jhorch | Done |
| US16 | Registro de Productos | TSK036 | Validate product registration data | Definir y comprobar las reglas de los datos de entrada: nombre, precio, stock mínimo y campos requeridos. | 2 | Jhorch | Done |
| US16 | Registro de Productos | TSK037 | Validate product and category ownership | Verificar que la categoría exista y corresponda al mismo negocio antes de registrar el producto. | 2 | Jhorch | In Process |
| US16 | Registro de Productos | TSK038 | Verify product creation outcomes | Comprobar la respuesta de creación y los escenarios de nombre duplicado, categoría inválida y datos incorrectos. | 3 | Jhorch | In Process |
| US17 | Actualización de Productos | TSK039 | Implement product update | Actualizar la información del producto mediante `PUT /api/v1/products/{id}` y validar la existencia del recurso. | 4 | Jhorch | Done |
| US17 | Actualización de Productos | TSK040 | Validate product update fields | Comprobar las validaciones de los datos modificables y evitar cambios de campos que no forman parte del contrato de actualización. | 2 | Jhorch | Done |
| US17 | Actualización de Productos | TSK041 | Handle product update lookup and response | Verificar que la actualización recupere y devuelva el producto actualizado, y que un identificador inexistente no se trate como éxito. | 2 | Jhorch | Done |
| US17 | Actualización de Productos | TSK042 | Verify product update rules | Probar actualización válida, datos inválidos, producto inexistente y reglas de unicidad del nombre. | 3 | Jhorch | In Process |
| US18 | Desactivación de Productos | TSK043 | Implement product status | Implementar la activación y desactivación lógica del producto mediante `PATCH`, sin eliminar su historial. | 3 | Jhorch | Done |
| US18 | Desactivación de Productos | TSK044 | Implement product activation behavior | Verificar el comando y endpoint `PATCH /api/v1/products/{id}/activate` para cambiar el estado de un producto. | 2 | Jhorch | Done |
| US18 | Desactivación de Productos | TSK045 | Implement product deactivation behavior | Verificar el endpoint `PATCH /api/v1/products/{id}/deactivate` y confirmar que se conserva el registro del producto. | 2 | Jhorch | Done |
| US18 | Desactivación de Productos | TSK046 | Test product status changes | Probar activación, desactivación y respuesta para un identificador inexistente. | 2 | Jhorch | To Review |
| US19 | Clasificación de Productos por Categoría | TSK047 | Implement product category association | Asociar productos a categorías existentes y comprobar la relación con el mismo negocio y las validaciones del catálogo. | 5 | Jhorch | Done |
| US19 | Clasificación de Productos por Categoría | TSK048 | Validate category association | Validar existencia de la categoría y correspondencia entre la categoría y el negocio del producto. | 2 | Jhorch | Done |
| US19 | Clasificación de Productos por Categoría | TSK049 | Verify product queries by category | Comprobar que la consulta `GET /api/v1/products?categoryId={id}` retorne los productos asociados a la categoría indicada. | 2 | Jhorch | Done |
| US19 | Clasificación de Productos por Categoría | TSK050 | Test category association edge cases | Probar categoría inexistente, asociación a otro negocio y consultas sin productos asociados. | 3 | Jhorch | In Process |
| US20 | Registro de Lotes | TSK051 | Implement lot registration | Registrar lotes mediante `POST /api/v1/lots`, asociados a productos activos. Todo lote nuevo debe empezar con cantidad `0`; las existencias aumentan por movimientos posteriores. | 5 | Johan | Done |
| US20 | Registro de Lotes | TSK052 | Validate lot product ownership | Comprobar que el producto exista, esté activo y pertenezca al negocio indicado. | 2 | Johan | Done |
| US20 | Registro de Lotes | TSK053 | Enforce zero initial lot quantity | Verificar la regla de creación con cantidad inicial cero y el rechazo de cantidades iniciales distintas de cero. | 2 | Johan | Done |
| US20 | Registro de Lotes | TSK054 | Verify lot registration response | Comprobar que el lote creado pueda consultarse y que la respuesta incluya producto, negocio y fecha de vencimiento. | 2 | Johan | Done |
| US21 | Consulta de Lotes y Vencimientos | TSK055 | Implement lots search and expiration data | Consultar lotes y sus fechas de vencimiento mediante `GET /api/v1/lots?productId={id}`. | 3 | Johan | Done |
| US21 | Consulta de Lotes y Vencimientos | TSK056 | Implement lot query filters | Verificar los filtros opcionales `productId` y `businessId`, respetando que no se combinan en la misma petición. | 2 | Johan | Done |
| US21 | Consulta de Lotes y Vencimientos | TSK057 | Verify expiration information in lot resource | Comprobar que el recurso devuelto incluya `expirationDate` y los datos necesarios para identificar el lote y producto. | 2 | Johan | Done |
| US21 | Consulta de Lotes y Vencimientos | TSK058 | Test lot history and expiration queries | Probar consultas por producto y negocio, resultados vacíos e identificadores sin lotes asociados. | 3 | Johan | To review |
| US22 | Consulta de Disponibilidad de Inventario | TSK059 | Implement available stock calculation | Implementar o validar la consulta de disponibilidad a partir de la suma de las cantidades de los lotes del producto. La rama revisada no presenta un endpoint agregado específico de stock. | 5 | Johan | Done |
| US22 | Consulta de Disponibilidad de Inventario | TSK060 | Calculate available quantity from lots | Obtener la disponibilidad total sumando las cantidades de los lotes correspondientes a un producto. | 3 | Johan| Done |
| US22 | Consulta de Disponibilidad de Inventario | TSK061 | Validate business and product consistency for availability | Verificar que los lotes considerados pertenezcan al producto y negocio consultados, sin mezclar existencias de otros negocios. | 2 | Johan | Done |
| US22 | Consulta de Disponibilidad de Inventario | TSK062 | Define availability API contract | Confirmar si el frontend puede calcular la disponibilidad con la lista de lotes o requiere un endpoint agregado; documentar la limitación mientras no exista esa ruta. | 2 | Johan | In Process |
| US23 | Registro de Entradas de Inventario | TSK063 | Implement inventory entry movement | Registrar entradas mediante `POST /api/v1/inventory-movements` y comprobar la lógica que incrementa la cantidad del lote. | 4 | Jhorch | Done |
| US23 | Registro de Entradas de Inventario | TSK064 | Validate inventory entry request | Validar tipo de movimiento, cantidad positiva, identificador de lote y pertenencia al negocio. | 2 | Mateo | Done |
| US23 | Registro de Entradas de Inventario | TSK065 | Apply entry to lot stock | Verificar que una entrada incremente la cantidad del lote y persista el movimiento correspondiente dentro de la transacción. | 2 | Jhorch | Done |
| US23 | Registro de Entradas de Inventario | TSK066 | Test inventory entry scenarios | Probar una entrada válida y solicitudes inválidas, verificando el stock final y el registro de auditoría. | 3 | Jhorch | In Process |
| US24 | Registro de Salidas de Inventario | TSK067 | Implement inventory exit movement | Registrar salidas mediante `POST /api/v1/inventory-movements` y revisar la disminución de cantidad del lote y el manejo de errores. | 5 | Jhorch | To Review |
| US24 | Registro de Salidas de Inventario | TSK068 | Validate stock before inventory exit | Comprobar que el lote tenga disponibilidad suficiente antes de descontar unidades. | 2 | Mateo | Done |
| US24 | Registro de Salidas de Inventario | TSK069 | Apply inventory exit movement | Verificar que una salida válida disminuya la cantidad del lote y guarde el movimiento de salida. | 2 | Jhorch | Done |
| US24 | Registro de Salidas de Inventario | TSK070 | Test inventory exit and insufficient stock | Probar salidas válidas, cantidad superior al stock disponible y cantidades no válidas; confirmar que los errores no dejen cambios parciales. | 3 | Jhorch | In Process |
| US25 | Validación de Disponibilidad | TSK071 | Validate available quantity before exits | Verificar la regla que impide disminuir un lote por encima de su disponibilidad y su comportamiento ante cantidades inválidas. | 3 | Jhorch | Done |
| US25 | Validación de Disponibilidad | TSK072 | Reject exits above available quantity | Validar que la operación rechace una salida superior al stock existente. | 2 | Mateo | Done |
| US25 | Validación de Disponibilidad | TSK073 | Validate movement quantity boundaries | Comprobar que no se acepten cantidades no positivas y que el stock se mantenga sin cambios cuando falla la validación. | 2 | Jhorch | Done |
| US25 | Validación de Disponibilidad | TSK074 | Verify stock consistency under repeated operations | Revisar secuencias de salidas y documentar las pruebas pendientes de concurrencia para evitar que el stock resulte negativo. | 3 | Jhorch | In Process |
| US26 | Registro de Ajustes de Stock | TSK075 | Implement stock adjustments | Registrar ajustes a partir de un conteo físico mediante `/api/v1/stock-adjustments`, creando el movimiento correspondiente y evitando ajustes duplicados. | 5 | Jhorch | Done |
| US26 | Registro de Ajustes de Stock | TSK076 | Validate stock adjustment eligibility | Comprobar que el conteo tenga una diferencia distinta de cero y que no exista ya un ajuste para ese conteo. | 2 | Mateo | Done |
| US26 | Registro de Ajustes de Stock | TSK077 | Apply adjustment and compensating movement | Verificar el contraste entre el stock actual y el valor registrado en el conteo, y la creación del movimiento compensatorio. | 3 | Jhorch | Done |
| US26 | Registro de Ajustes de Stock | TSK078 | Test stock adjustment scenarios | Probar ajustes que incrementan o disminuyen el stock, conteos desactualizados y solicitudes de ajuste duplicadas. | 3 | Jhorch | In Process |
| US27 | Historial de Movimientos de Inventario | TSK079 | Implement inventory movement history | Consultar movimientos mediante `GET /api/v1/inventory-movements` y los filtros por `businessId` o `lotId`, que no son combinables. | 4 | Jhorch | To Review |
| US27 | Historial de Movimientos de Inventario | TSK080 | Implement movement history filters | Verificar el listado general y los filtros individuales por negocio o lote; rechazar la combinación de ambos filtros. | 2 | Jhorch | To Review |
| US27 | Historial de Movimientos de Inventario | TSK081 | Verify movement history data | Comprobar que cada resultado presente tipo, cantidad, motivo y referencias necesarias para reconocer el movimiento. | 2 | Mateo | Done |
| US27 | Historial de Movimientos de Inventario | TSK082 | Test movement history queries | Probar listado general, cada filtro por separado, combinación no permitida y consulta por ID inexistente. | 3 | Jhorch | In Process |
| US28 | Registro de Mermas | TSK083 | Implement waste registration | Registrar mermas mediante `POST /api/v1/wastes`, asociando lote y cantidad, y generando una salida de inventario. | 4 | Jhorch | Done |
| US28 | Registro de Mermas | TSK084 | Validate waste data | Validar cantidad positiva, motivo permitido y pertenencia del lote al negocio correspondiente. | 2 | Mateo | Done |
| US28 | Registro de Mermas | TSK085 | Register waste and inventory exit | Verificar que registrar una merma guarde el registro y genere la salida que reduce el stock, con su auditoría asociada. | 2 | Jhorch | Done |
| US28 | Registro de Mermas | TSK0986 | Test waste registration outcomes | Probar una merma válida, stock insuficiente, motivo inválido y consistencia del stock después de la operación. | 3 | Jhorch | In Process |
| US29 | Clasificación de Motivos de Merma | TSK087 | Implement waste reason classification | Verificar los motivos disponibles en el modelo: `EXPIRED`, `DAMAGED`, `DETERIORATED` y `OTHER`. | 2 | Jhorch | To Review |
| US29 | Clasificación de Motivos de Merma | TSK088 | Define allowed waste reasons | Confirmar y documentar los valores permitidos para clasificar una merma. | 1 | Jhorch | Done |
| US29 | Clasificación de Motivos de Merma | TSK089 | Validate waste reason in REST contract | Verificar que el motivo se reciba y devuelva en el recurso de merma, y que los valores desconocidos se rechacen. | 2 | Mateo | Done |
| US29 | Clasificación de Motivos de Merma | TSK090 | Test waste reason variants | Probar los cuatro motivos permitidos y un valor fuera del conjunto admitido. | 2 | Jhorch | In Process |
| US30 | Registro de Conteo Físico | TSK091 | Implement physical count registration | Registrar conteos mediante `POST /api/v1/physical-counts`, recuperando la cantidad actual del lote y conservando la cantidad contada y la observación. | 5 | Gior | Done |
| US30 | Registro de Conteo Físico | TSK092 | Capture system quantity for physical count | Recuperar y guardar la cantidad actual del lote como snapshot al crear el conteo físico. | 2 | Gior | Done |
| US30 | Registro de Conteo Físico | TSK093 | Validate physical count input | Comprobar cantidad contada, lote, negocio y observación de acuerdo con las validaciones definidas. | 2 | Gior | Done |
| US30 | Registro de Conteo Físico | TSK094 | Ensure physical count does not change stock | Verificar que el registro del conteo no modifique la cantidad existente del lote. | 2 | Gior | Done |
| US31 | Cálculo de Diferencia de Inventario | TSK095 | Implement inventory count difference | Calcular y almacenar la diferencia `countedQuantity - systemQuantity` en el registro de conteo físico. | 3 | Gior | Done |
| US31 | Cálculo de Diferencia de Inventario | TSK096 | Calculate count difference | Implementar o verificar el cálculo `countedQuantity - systemQuantity`. | 2 | Gior | Done |
| US31 | Cálculo de Diferencia de Inventario | TSK097 | Preserve positive negative and zero differences | Comprobar el sentido de la diferencia cuando el conteo es mayor, menor o igual al stock del sistema. | 2 | Gior | Done |
| US31 | Cálculo de Diferencia de Inventario | TSK098 | Test persisted count difference | Verificar que la diferencia calculada se conserve correctamente en la respuesta y en el registro persistido. | 2 | Gior | Done |
| US32 | Consulta del Historial de Conteos | TSK099 | Implement physical counts history | Consultar conteos físicos mediante `GET /api/v1/physical-counts` y filtros disponibles por negocio o lote. | 4 | Gior | Done |
| US32 | Consulta del Historial de Conteos | TSK100 | Implement physical count history filters | Verificar el listado general y las consultas filtradas por `businessId` o `lotId`, sin combinar ambos filtros. | 2 | Gior | To review |
| US32 | Consulta del Historial de Conteos | TSK101 | Verify physical count history fields | Comprobar que la respuesta muestre stock del sistema, cantidad contada, diferencia, observación y fecha del conteo. | 2 | Gior | Done |
| US32 | Consulta del Historial de Conteos | TSK102 | Test physical count history queries | Probar listados por filtro, resultados vacíos y consulta de un conteo inexistente. | 2 | Gior | Done |
| US33 | Registro de Solicitudes de Corrección | TSK103 | Implement correction request registration | Crear solicitudes mediante `POST /api/v1/correction-requests`, referenciando un conteo con diferencia y evitando solicitudes pendientes duplicadas. | 5 | Gior | Done |
| US33 | Registro de Solicitudes de Corrección | TSK104 | Validate correction request preconditions | Verificar que el conteo exista, corresponda al negocio, tenga una diferencia distinta de cero y no esté ya ajustado. | 2 | Gior | Done |
| US33 | Registro de Solicitudes de Corrección | TSK105 | Prevent duplicate pending correction requests | Comprobar la regla de una única solicitud pendiente por conteo y registrar la acción en la auditoría. | 2 | Gior | In Process |
| US33 | Registro de Solicitudes de Corrección | TSK106 | Test correction request creation | Probar creación válida, conteo inexistente, negocio incorrecto, diferencia cero y solicitud pendiente duplicada. | 3 | Gior | In Process |
| US34 | Revisión de Solicitudes de Corrección | TSK107 | Implement correction request review | Aprobar o rechazar solicitudes mediante `PATCH /api/v1/correction-requests/{id}/review`. La autorización por rol Administrador requiere integración con IAM. | 5 | Gior | Done |
| US34 | Revisión de Solicitudes de Corrección | TSK108 | Validate correction request review | Validar decisión `APPROVED` o `REJECTED`, estado pendiente, identificador de solicitud y correspondencia del negocio. | 2 | Gior | Done |
| US34 | Revisión de Solicitudes de Corrección | TSK109 | Apply approval or rejection behavior | Verificar que la aprobación aplique el ajuste y que el rechazo no modifique el stock. | 3 | Gior | Done |
| US34 | Revisión de Solicitudes de Corrección | TSK110 | Test review outcomes and audit records | Probar aprobación, rechazo, revisión repetida, comentario y registros de auditoría; documentar que la autorización por rol depende de IAM. | 3 | Gior | In Process |
| US51 | Galería Visual de Módulos de BodeGo en la Landing Page | TSK111 | Implement landing modules gallery | Crear galería de capturas representativas del Dashboard, inventario, operaciones, alertas y otros módulos con descripciones. | 4 | Dany (propuesto) | To Review |
| US51 | Galería Visual de Módulos de BodeGo en la Landing Page | TSK112 | Validate gallery on mobile devices | Revisar legibilidad de imágenes y textos, orden de visualización y ausencia de desbordamiento horizontal. | 3 | Dany (propuesto) | To Do |
| US52 | Acceso a una Demostración Interactiva desde la Landing Page | TSK113 | Implement landing demo access | Incorporar enlace o CTA de demostración desde la Landing Page hacia el selector de sesión del Frontend. | 3 | Dany (propuesto) | In Process |
| US52 | Acceso a una Demostración Interactiva desde la Landing Page | TSK114 | Validate demo navigation and profile selection | Comprobar apertura del selector y que los módulos internos requieran elegir un perfil demostrativo. | 3 | Dany (propuesto) | To Do |
| US53 | Consulta de Planes y Precios en la Landing Page | TSK115 | Implement pricing and plans section | Crear sección de planes, precios y condiciones comerciales solo con información aprobada para publicación. | 4 | Dany (propuesto) | To Do |
| US53 | Consulta de Planes y Precios en la Landing Page | TSK116 | Connect pricing CTA to contact | Vincular la solicitud de información del plan al formulario o canal comercial y revisar el diseño responsive. | 3 | Dany (propuesto) | To Do |
| US54 | Selección de Sesión Demostrativa por Usuario y Negocio | TSK117 | Implement demo profile selector | Presentar perfiles de muestra con nombre, rol y negocio asociado para elegir una sesión demostrativa. | 4 | Gior (propuesto) | To Review |
| US54 | Selección de Sesión Demostrativa por Usuario y Negocio | TSK118 | Validate demo business and user context | Verificar que la selección establezca y muestre el usuario y negocio correctos sin suplantar autenticación real. | 3 | Gior (propuesto) | To Do |
| US55 | Accesibilidad en Formularios y Tablas de la Aplicación | TSK119 | Improve form keyboard accessibility | Implementar etiquetas accesibles, foco visible y recorrido por teclado en formularios prioritarios. | 4 | Gior (propuesto) | To Do |
| US55 | Accesibilidad en Formularios y Tablas de la Aplicación | TSK120 | Improve table assistive semantics | Agregar encabezados semánticos y verificar lectura y navegación asistida en las tablas del inventario. | 4 | Gior (propuesto) | To Do |
| US56 | Registro y Edición Visual de Categorías con Validaciones | TSK121 | Implement category create and edit forms | Preparar formularios de creación y edición de categorías y su consumo de operaciones disponibles. | 4 | Gior (propuesto) | To Review |
| US56 | Registro y Edición Visual de Categorías con Validaciones | TSK122 | Validate category input and feedback | Comprobar campos obligatorios, validaciones previas al envío y mensajes de éxito o error. | 3 | Gior (propuesto) | To Do |
| US57 | Visualización del Stock Disponible al Seleccionar un Lote | TSK123 | Show available stock in lot options | Mostrar código y cantidad disponible para cada lote del selector de movimientos. | 3 | Gior (propuesto) | In Process |
| US57 | Visualización del Stock Disponible al Seleccionar un Lote | TSK124 | Verify selected lot identity and quantity | Comprobar que el formulario conserve el identificador elegido y actualice el stock mostrado al cambiar de lote. | 2 | Gior (propuesto) | To Do |
| US58 | Prevención de Registros Duplicados en Formularios | TSK125 | Prevent repeated form submissions | Deshabilitar el botón de guardar durante la solicitud para evitar envíos consecutivos desde el mismo formulario. | 3 | Gior (propuesto) | To Do |
| US58 | Prevención de Registros Duplicados en Formularios | TSK126 | Restore form state after request failure | Restablecer el botón ante error y verificar que el usuario pueda corregir o reintentar el registro. | 3 | Gior (propuesto) | To Do |
| US59 | Invalidación de Operaciones Obsoletas al Cambiar de Sesión o Negocio | TSK127 | Invalidate stale requests on session switch | Evitar que respuestas iniciadas por una sesión anterior sobrescriban los datos del perfil activo. | 4 | Gior (propuesto) | To Do |
| US59 | Invalidación de Operaciones Obsoletas al Cambiar de Sesión o Negocio | TSK128 | Validate business-switch asynchronous isolation | Comprobar cambios rápidos de negocio mientras hay consultas pendientes, ignorando resultados de contextos anteriores. | 4 | Gior (propuesto) | To Do |
| US60 | Cambio de Idioma Español/Inglés en el Frontend | TSK129 | Implement Spanish and English translations | Crear recursos de traducción y selector español/inglés para navegación, formularios y textos del Frontend. | 5 | Gior (propuesto) | To Do |
| US60 | Cambio de Idioma Español/Inglés en el Frontend | TSK130 | Persist language preference across navigation | Conservar el idioma al navegar o recargar y verificar que no se pierda la pantalla activa. | 4 | Gior (propuesto) | To Do |
| TS02 | Gestión REST de Productos | TSK131 | Review products REST contract | Revisar controladores, DTO, ensambladores y respuestas REST para productos (consulta, creación y actualización). | 5 | Yorch | To Review |
| TS02 | Gestión REST de Productos | TSK132 | Test products REST endpoints | Preparar y ejecutar pruebas de productos: registro, duplicados, datos inválidos y recursos inexistentes. | 4 | Por asignar | To Do |
| TS03 | Gestión REST de Categorías | TSK133 | Review categories REST contract | Revisar los endpoints de categorías `GET`, `POST`, `PUT` y `DELETE` y sus validaciones. | 4 | Yorch | To Review |
| TS03 | Gestión REST de Categorías | TSK134 | Test and document categories API | Probar consultas, creación, edición y eliminación de categorías; registrar respuestas y documentación OpenAPI. | 4 | Por asignar | To Do |
| TS04 | Gestión REST de Lotes | TSK135 | Review lots REST contract | Revisar `GET`, `POST` y `PUT` de `/api/v1/lots`, vínculo al producto, vencimientos y stock inicial cero. | 5 | Johan | To Review |
| TS04 | Gestión REST de Lotes | TSK136 | Test lots REST operations | Ampliar las pruebas de creación de lotes, consultas por producto, edición y solicitudes inválidas. | 4 | Por asignar | In Process |
| TS05 | Consulta REST de Disponibilidad de Inventario | TSK137 | Verify lot-based availability queries | Revisar `GET /api/v1/lots?productId={id}` como fuente de disponibilidad; documentar ausencia del endpoint agregado de stock. | 4 | Johan | In Process |
| TS05 | Consulta REST de Disponibilidad de Inventario | TSK138 | Test inventory availability scenarios | Probar consultas con lotes múltiples y sin registros; evaluar necesidad de un recurso agregado para el Frontend. | 4 | Por asignar | In Process |
| TS06 | Registro REST de Movimientos de Inventario | TSK139 | Review movements REST contract | Revisar `POST` y `GET` de `/api/v1/inventory-movements`, persistencia y trazabilidad de entradas y salidas. | 5 | Yorch | To Review |
| TS06 | Registro REST de Movimientos de Inventario | TSK140 | Test movement REST operations | Ampliar pruebas de entradas, salidas, consulta de historial y respuestas HTTP reales. | 5 | Por asignar | In Process |
| TS07 | Validación REST de Salidas y Ajustes | TSK141 | Review exits and stock adjustments | Revisar validaciones de salidas y ajustes, cantidades negativas y diferencias entre stock físico y registrado. | 5 | Yorch | To Review |
| TS07 | Validación REST de Salidas y Ajustes | TSK142 | Test stock validation and adjustments | Probar ausencia de stock, límites de cantidad, duplicidad de ajustes y consistencia del lote. | 5 | Por asignar | In Process |
| TS08 | Gestión REST de Mermas | TSK143 | Review wastes REST contract | Revisar `POST` y `GET` de `/api/v1/wastes`, DTO, ensambladores y motivos válidos. | 4 | Yorch | To Review |
| TS08 | Gestión REST de Mermas | TSK144 | Test waste REST scenarios | Completar pruebas de mermas válidas, motivo permitido, salida de inventario y errores de solicitud. | 4 | Por asignar | In Process |
| TS09 | Gestión REST de Conteos Físicos y Solicitudes de Corrección | TSK145 | Review counts and corrections REST contracts | Revisar conteos, solicitudes, aprobación, rechazo, errores de negocio y dependencias IAM. | 6 | Gior (por confirmar) | To Review |
| TS09 | Gestión REST de Conteos Físicos y Solicitudes de Corrección | TSK146 | Test counts and correction workflows | Completar pruebas de conteos, diferencias, solicitud pendiente, aprobación y rechazo; conservar respuestas reales. | 5 | Por asignar | In Process |

---

#### 5.2.3.4. Development Evidence for Sprint Review.

Durante el Sprint 3 se registraron avances en el desarrollo del Backend de BodeGo y en la mejora de la Landing Page y el Frontend Web. Las contribuciones se documentan mediante los historiales de commits de GitHub, respetando los identificadores, mensajes y fechas que aparecen en las capturas compartidas.

A continuación se presentan las evidencias organizadas por repositorio. La columna **Commit Message Body** contiene resúmenes explicativos elaborados para el informe, no los cuerpos originales de los commits, ya que estos no aparecen en las capturas.

**Backend — Servicios REST de BodeGo**

| Repository | Branch | Commit ID | Commit Message | Commit Message Body | Committed on |
|---|---|---|---|---|---|
| Bleim-154/bodego-platform-backend | master | `d59adbf` | Primer commit | Inicialización del repositorio del Backend y establecimiento de la estructura inicial del proyecto. | 08/11/2026 |
| Bleim-154/bodego-platform-backend | master | `0272e10` | Catalog | Primer avance del contexto de Catálogo, relacionado con productos y categorías. | 08/11/2026 |
| Bleim-154/bodego-platform-backend | master | `92a4a51` | Catalog | Continuación del desarrollo del contexto de Catálogo y sus componentes. | 10/11/2026 |
| Bleim-154/bodego-platform-backend | master | `c526cb9` | operations | Incorporación de cambios relacionados con el contexto de Operaciones del Backend. | 10/11/2026 |
| SirEthan04/bodego-platform-backend | master | `bfbb78c` | feature/monitoring | Avance en funcionalidades del módulo de monitoreo, previstas para continuar en el Sprint 4. | 10/11/2026 |
| Bleim-154/bodego-platform-backend | master | `9ad4570` | context | Cambios relacionados con la organización de contextos del Backend. | 10/11/2026 |
| Danysss-cmd/bodego-platform-backend | master | `304d1ff` | feat(strategic-offers): implement domain aggregates and value objects | Implementación de agregados y objetos de valor para recomendaciones y ofertas estratégicas. | 10/11/2026 |
| Danysss-cmd/bodego-platform-backend | master | `0f1c757` | feat(strategic-offers): define commands queries and domain service contracts | Definición de comandos, consultas y contratos de servicio de dominio para funcionalidades estratégicas. | 10/11/2026 |
| Danysss-cmd/bodego-platform-backend | master | `4bf7c3b` | feat(strategic-offers): implement JPA repositories and recommendation locking | Incorporación de repositorios JPA y manejo de bloqueo relacionado con recomendaciones. | 10/11/2026 |
| Danysss-cmd/bodego-platform-backend | master | `e394670` | feat(strategic-offers): integrate catalog and monitoring through ACL | Integración de los contextos de Catálogo y Monitoreo mediante una capa anticorrupción (ACL). | 10/11/2026 |
| Danysss-cmd/bodego-platform-backend | master | `5f9017c` | feat(strategic-offers): implement offer and recommendation application services | Implementación de servicios de aplicación para ofertas y recomendaciones. | 10/11/2026 |
| Danysss-cmd/bodego-platform-backend | master | `08f850b` | feat(strategic-offers): expose offers and recommendations REST endpoints | Exposición de endpoints REST para recomendaciones y ofertas estratégicas. | 10/11/2026 |
| Danysss-cmd/bodego-platform-backend | master | `01b124b` | test(strategic-offers): add automated tests and implementation documentation | Incorporación de pruebas automatizadas y documentación de implementación del módulo estratégico. | 10/11/2026 |
| yowuan/bodego-platform-backend | master | `e33db52` | separate invetory from catalog. | Separación del contexto de Inventario respecto del de Catálogo para diferenciar responsabilidades. | 10/11/2026 |

**EVIDENCIA:** 
![Estructura / Back Commits](Recursos/images/commitsBack.jpg)

---

**Landing Page — Mejoras de BodeGo**

| Repository | Branch | Commit ID | Commit Message | Commit Message Body | Committed on |
|---|---|---|---|---|---|
| yowuan/Proxy_Open_Source_LandingPage | main | `be88072` | Update index.html | Actualización del archivo principal de la Landing Page; el detalle de los cambios requiere revisar el diff. | 13/11/2026 |
| yowuan/Proxy_Open_Source_LandingPage | main | `3d8f936` | Update print statement from 'Hello' to 'Goodbye' | Cambio de una instrucción de texto, según el mensaje del commit; no acredita una funcionalidad de BodeGo. | 13/11/2026 |
| yowuan/Proxy_Open_Source_LandingPage | main | `85ea87d` | Change greeting from 'Hello' to 'Goodbye' | Cambio de texto de saludo; no se identifica una funcionalidad concreta en el mensaje. | 13/11/2026 |
| yowuan/Proxy_Open_Source_LandingPage | main | `3b2aa60` | Merge pull request #26 from SirEthan04/feature/videoadds | Integración de la rama de incorporación de secciones para videos. | 13/11/2026 |
| yowuan/Proxy_Open_Source_LandingPage | main | `a63a029` | Merge branch 'main' into feature/videoadds | Sincronización de la rama de videos con la rama principal. | 13/11/2026 |
| yowuan/Proxy_Open_Source_LandingPage | main | `f05196c` | Seecciones para videos agregadas | Incorporación de secciones para videos, de acuerdo con el mensaje del commit. | 13/11/2026 |
| SirEthan04/Proxy_Open_Source_LandingPage | main | `bf2f744` | Update index.html | Actualización del archivo index.html; la captura no permite detallar los cambios exactos. | 12/11/2026 |
| SirEthan04/Proxy_Open_Source_LandingPage | main | `8a0da28` | Update index.html | Ajustes en el archivo index.html de la Landing Page. | 12/11/2026 |
| SirEthan04/Proxy_Open_Source_LandingPage | main | `98fa3a8` | Update print statement from 'Hello' to 'Goodbye' | Actualización textual indicada en el mensaje, pendiente de contrastar con el diff. | 12/11/2026 |
| SirEthan04/Proxy_Open_Source_LandingPage | main | `79d1020` | Update index.html | Modificaciones del documento HTML principal de la Landing Page. | 12/11/2026 |
| yowuan/Proxy_Open_Source_LandingPage | main | `64dcb14` | Merge pull request #25 from SirEthan04/develop | Integración de los avances de la rama develop en main. | 12/11/2026 |
| yowuan/Proxy_Open_Source_LandingPage | main | `14a7766` | Merge pull request #24 from SirEthan04/feature/landing-changes | Integración de los cambios desarrollados en la rama feature/landing-changes. | 12/11/2026 |
| yowuan/Proxy_Open_Source_LandingPage | main | `bfadb57` | Fix some error with index.html | Corrección de un problema en el archivo index.html; detalle no especificado. | 12/11/2026 |
| yowuan/Proxy_Open_Source_LandingPage | main | `aa83c2d` | Cambios en la landing | Modificaciones generales de la Landing Page, de acuerdo con el mensaje del commit. | 12/11/2026 |

**EVIDENCIA:** 
![Estructura / Landing Commits](Recursos/images/commitsLan.jpg)

---

**Frontend Web — Mejoras Implementadas**

| Repository | Branch | Commit ID | Commit Message | Commit Message Body | Committed on |
|---|---|---|---|---|---|
| Bleim-154/Proxy_Open_Source_Front-end | main | `0accf5f` | Merge pull request #51 from SirEthan04/develop | Integración de cambios de develop en la rama principal. | 12/11/2026 |
| Bleim-154/Proxy_Open_Source_Front-end | main | `49e9943` | Merge pull request #50 from SirEthan04/hotfix/TMR | Integración del hotfix TMR. | 12/11/2026 |
| Bleim-154/Proxy_Open_Source_Front-end | main | `ae4955f` | hot:TMRTMRTMR | Cambio de corrección indicado por el autor; el mensaje no especifica su alcance. | 12/11/2026 |
| SirEthan04/Proxy_Open_Source_Front-end | main | `219db26` | Merge pull request #48 from SirEthan04/develop | Integración de cambios desde develop. | 12/11/2026 |
| SirEthan04/Proxy_Open_Source_Front-end | main | `7824785` | Merge pull request #47 from SirEthan04/main | Integración de la rama main, conforme al historial. | 12/11/2026 |
| SirEthan04/Proxy_Open_Source_Front-end | main | `a74f6fb` | Merge pull request #45 from SirEthan04/feature/New_Version | Integración de la rama feature/New_Version. | 12/11/2026 |
| SirEthan04/Proxy_Open_Source_Front-end | main | `c6c73bc` | feat: add New_version | Incorporación de una nueva versión de la aplicación, según el mensaje del commit. | 12/11/2026 |
| SirEthan04/Proxy_Open_Source_Front-end | main | `ef857c4` | Merge pull request #44 from SirEthan04/revert-43-develop | Integración de la reversión relacionada con develop. | 12/11/2026 |
| SirEthan04/Proxy_Open_Source_Front-end | main | `c3b018c` | Revert "Develop" | Reversión de cambios identificados como Develop. | 12/11/2026 |
| SirEthan04/Proxy_Open_Source_Front-end | main | `861f41a` | Merge pull request #43 from SirEthan04/develop | Integración de modificaciones de develop. | 12/11/2026 |
| Bleim-154/Proxy_Open_Source_Front-end | main | `1c7d5d3` | Merge pull request #42 from SirEthan04/feature/physical-count | Integración de la rama de conteos físicos. | 12/11/2026 |
| giorgiorgiorgior/Proxy_Open_Source_Front-end | main | `808803e` | feat: add physical count | Avance de la interfaz para conteos físicos. | 12/11/2026 |
| giorgiorgiorgior/Proxy_Open_Source_Front-end | main | `f56fc5c` | feat: add physical count | Continuación de la incorporación de conteos físicos. | 12/11/2026 |
| giorgiorgiorgior/Proxy_Open_Source_Front-end | main | `9d17168` | Merge pull request #40 from SirEthan04/feature/physical-count | Integración de una versión de la funcionalidad de conteos físicos. | 12/11/2026 |
| giorgiorgiorgior/Proxy_Open_Source_Front-end | main | `43cebc9` | Merge branch 'develop' into feature/physical-count | Sincronización de la rama de conteos físicos con develop. | 12/11/2026 |
| giorgiorgiorgior/Proxy_Open_Source_Front-end | main | `3d9d621` | feat: add physical count | Implementación de cambios relacionados con conteos físicos. | 12/11/2026 |
| SirEthan04/Proxy_Open_Source_Front-end | main | `5fae73a` | Merge pull request #39 from SirEthan04/develop | Integración de la rama develop. | 06/10/2026 |
| SirEthan04/Proxy_Open_Source_Front-end | main | `59f5d3f` | Merge pull request #38 from SirEthan04/feature/colors_interface | Integración de cambios de colores de la interfaz. | 12/11/2026 |
| yowuan/Proxy_Open_Source_Front-end | main | `eae4d27` | Merge pull request #37 from SirEthan04/feature/alerts | Integración de cambios del módulo visual de alertas. | 12/11/2026 |
| yowuan/Proxy_Open_Source_Front-end | main | `4f47fde` | feature: add alerts | Incorporación de componentes relacionados con las alertas. | 12/11/2026 |
| SirEthan04/Proxy_Open_Source_Front-end | main | `56a4838` | feat: add colors on the app | Modificaciones de los colores de la aplicación. | 12/11/2026 |
| SirEthan04/Proxy_Open_Source_Front-end | main | `efa5e4a` | Merge pull request #36 from SirEthan04/develop | Integración de cambios de develop. | 12/11/2026 |
| yowuan/Proxy_Open_Source_Front-end | main | `7993e1a` | Merge pull request #35 from SirEthan04/feature/movements | Integración de los cambios del módulo de movimientos. | 12/11/2026 |
| yowuan/Proxy_Open_Source_Front-end | main | `4b74f3d` | feature: add movementsV2 | Desarrollo de una versión de las vistas de movimientos. | 12/11/2026 |

**EVIDENCIA :** 
![Estructura / Front Commits](Recursos/images/commitsFron.jpg)

---

#### 5.2.3.5. Execution Evidence for Sprint Review

---

Durante el Sprint 3 se avanzó en la implementación de los servicios REST del Backend de BodeGo, orientados a la gestión del catálogo, inventario y operaciones del negocio. Asimismo, se realizaron mejoras en la Landing Page y el Frontend Web, con el propósito de fortalecer la presentación del producto, mejorar la experiencia de usuario y continuar con el desarrollo de las funcionalidades de la plataforma.

**Evidencias de la Landing Page**

Durante este sprint se incorporaron mejoras en la presentación visual de BodeGo, permitiendo mostrar de manera más clara las características de la plataforma y sus principales módulos.

![Mejoras en la presentación de la plataforma BodeGo](Recursos/images/landingUp1.jpg)

*Vista de la sección Nuestra Plataforma, donde se presentan las funcionalidades de historial de movimientos y recomendaciones estratégicas.*

![Presentación de la gestión de usuarios de BodeGo](Recursos/images/landingUp2.jpg)

*Vista de la sección de gestión de usuarios y la incorporación de contenido informativo sobre el producto.*

![Sección About the Product de BodeGo](Recursos/images/landingUp3.jpg)

*Sección About the Product, que incorpora un video demostrativo sobre el funcionamiento de la aplicación y sus principales características.*

![Sección About the Team de BodeGo](Recursos/images/landingUp4.jpg)

*Sección About the Team, destinada a presentar al equipo de desarrollo mediante un video informativo.*

---

**Evidencias del Frontend Web**

En el Frontend Web se continuó con la implementación y mejora de las interfaces del sistema, optimizando la interacción de los usuarios con las funcionalidades disponibles.

![Selección de usuario de BodeGo](Recursos/images/selecuser.jpg)

*Interfaz de selección de usuario que permite identificar el perfil con el que se accederá a la plataforma.*

![Gestión de categorías de BodeGo](Recursos/images/categorias_bodego_av3.jpg)

*Interfaz de gestión de categorías, donde se visualizan las categorías registradas y las opciones disponibles para su administración.*

![Historial de movimientos de BodeGo](Recursos/images/movimientos_bodego_av3.jpg)

*Interfaz de consulta del historial de movimientos de inventario, mostrando información sobre lotes, tipos de movimiento, cantidades y motivos registrados.*

---

**Evidencias del Backend**

En el Backend se desarrollaron servicios REST utilizando Java y Spring Boot para gestionar la información y las operaciones principales de BodeGo. La documentación de los endpoints se presenta mediante Swagger UI, permitiendo visualizar los métodos HTTP, parámetros, estructuras de solicitud y respuestas definidas para los servicios.

![Documentación del servicio de alertas en Swagger UI](Recursos/images/swagger1.jpg)

*Documentación del endpoint GET /api/v1/alerts, utilizado para consultar las alertas registradas, incluyendo sus parámetros de filtrado y el esquema de respuesta.*

![Documentación del servicio de recomendaciones en Swagger UI](Recursos/images/swagger2.jpg)

*Documentación del endpoint GET /api/v1/recommendations, que permite consultar recomendaciones estratégicas relacionadas con el estado del inventario.*

![Documentación del servicio de auditoría en Swagger UI](Recursos/images/swagger3.jpg)

*Documentación del endpoint GET /api/v1/audit-logs, destinado a consultar los registros de auditoría y mantener la trazabilidad de las acciones realizadas en el sistema.*

![Documentación de actualización de productos en Swagger UI](Recursos/images/swagger4.jpg)

*Documentación del endpoint PUT /api/v1/products/{id}, utilizado para actualizar la información de un producto existente mediante su identificador.*

![Documentación de ajustes de stock en Swagger UI](Recursos/images/swagger5.jpg)

*Documentación del endpoint GET /api/v1/stock-adjustments, utilizado para consultar los ajustes de existencias registrados y sus datos asociados.*

---

Las evidencias presentadas permiten visualizar los avances alcanzados durante el Sprint 3 en los tres productos de BodeGo, así como identificar las funcionalidades implementadas y los aspectos que continuarán desarrollándose en los siguientes sprints.

Video de demostración y ejecución del Sprint 3: https://www.youtube.com/watch?v=gbl2YDa-Ydg

---

#### 5.2.3.6. Services Documentation Evidence for Sprint Review

Durante el Sprint 3 se avanzó en la implementación y documentación de los servicios REST del Backend de BodeGo, desarrollado con **Java y Spring Boot** y organizado en módulos de catálogo, inventario y operaciones. Los servicios permiten gestionar productos, categorías, lotes, movimientos de inventario, ajustes de stock, mermas, conteos físicos y solicitudes de corrección. Su documentación interactiva se presenta mediante **OpenAPI y Swagger UI**.

A continuación, se enumeran los endpoints correspondientes al Sprint 3, indicando individualmente los métodos HTTP y las operaciones disponibles. Posteriormente, se describen sus parámetros y se presentan ejemplos de solicitudes y respuestas elaborados a partir de los contratos del Backend.

---

**Servicios REST correspondientes al Sprint 3**

| **Technical Story** | **Módulo** | **Método HTTP** | **Endpoint** | **Descripción** |
|---|---|---|---|---|
| TS02 | Productos | GET | `/api/v1/products` | Consultar el listado de productos registrados. |
| TS02 | Productos | POST | `/api/v1/products` | Registrar un nuevo producto en el catálogo. |
| TS02 | Productos | GET | `/api/v1/products/{id}` | Consultar la información de un producto mediante su identificador. |
| TS02 | Productos | PUT | `/api/v1/products/{id}` | Actualizar la información de un producto existente. |
| TS02 | Productos | PATCH | `/api/v1/products/{id}/activate` | Activar un producto previamente registrado. |
| TS02 | Productos | PATCH | `/api/v1/products/{id}/deactivate` | Desactivar un producto sin eliminar su historial. |
| TS03 | Categorías | GET | `/api/v1/categories` | Consultar el listado de categorías registradas. |
| TS03 | Categorías | POST | `/api/v1/categories` | Registrar una nueva categoría de productos. |
| TS03 | Categorías | GET | `/api/v1/categories/{id}` | Consultar los datos de una categoría mediante su identificador. |
| TS03 | Categorías | PUT | `/api/v1/categories/{id}` | Actualizar la información de una categoría existente. |
| TS03 | Categorías | DELETE | `/api/v1/categories/{id}` | Eliminar una categoría conforme a las reglas del catálogo. |
| TS04 | Lotes | GET | `/api/v1/lots` | Consultar los lotes registrados en el sistema. |
| TS04 | Lotes | POST | `/api/v1/lots` | Registrar un nuevo lote asociado a un producto. |
| TS04 | Lotes | GET | `/api/v1/lots/{id}` | Consultar los datos de un lote mediante su identificador. |
| TS04 | Lotes | PUT | `/api/v1/lots/{id}` | Actualizar la información de un lote existente. |
| TS05 | Disponibilidad de inventario | GET | `/api/v1/lots?productId={id}` | Consultar los lotes asociados a un producto y sus cantidades registradas para determinar la disponibilidad del inventario. |
| TS06 | Movimientos de inventario | GET | `/api/v1/inventory-movements` | Consultar el historial de movimientos de inventario. |
| TS06 | Movimientos de inventario | POST | `/api/v1/inventory-movements` | Registrar un movimiento de entrada o salida de inventario. |
| TS06 | Movimientos de inventario | GET | `/api/v1/inventory-movements/{id}` | Consultar la información de un movimiento mediante su identificador. |
| TS07 | Ajustes de stock | GET | `/api/v1/stock-adjustments` | Consultar los ajustes de stock registrados. |
| TS07 | Ajustes de stock | POST | `/api/v1/stock-adjustments` | Registrar un ajuste de stock para corregir diferencias de inventario. |
| TS07 | Ajustes de stock | GET | `/api/v1/stock-adjustments/{id}` | Consultar los detalles de un ajuste de stock mediante su identificador. |
| TS08 | Mermas | GET | `/api/v1/wastes` | Consultar las mermas registradas en el inventario. |
| TS08 | Mermas | POST | `/api/v1/wastes` | Registrar una merma asociada a un lote, indicando cantidad y motivo. |
| TS08 | Mermas | GET | `/api/v1/wastes/{id}` | Consultar los detalles de una merma mediante su identificador. |
| TS09 | Conteos físicos | GET | `/api/v1/physical-counts` | Consultar los conteos físicos registrados. |
| TS09 | Conteos físicos | POST | `/api/v1/physical-counts` | Registrar un conteo físico para comparar las existencias reales con las del sistema. |
| TS09 | Conteos físicos | GET | `/api/v1/physical-counts/{id}` | Consultar los detalles de un conteo físico mediante su identificador. |
| TS09 | Solicitudes de corrección | GET | `/api/v1/correction-requests` | Consultar las solicitudes de corrección registradas. |
| TS09 | Solicitudes de corrección | POST | `/api/v1/correction-requests` | Registrar una solicitud de corrección asociada a una diferencia de inventario. |
| TS09 | Solicitudes de corrección | GET | `/api/v1/correction-requests/{id}` | Consultar los detalles y el estado de una solicitud de corrección. |
| TS09 | Solicitudes de corrección | PATCH | `/api/v1/correction-requests/{id}/review` | Aprobar o rechazar una solicitud de corrección pendiente de revisión. |

La tabla contiene **32 filas de operaciones documentadas**. La consulta `/api/v1/lots?productId={id}` utiliza la misma operación HTTP que `GET /api/v1/lots`, incorporando el parámetro `productId` como filtro.

---

**Parámetros y respuestas de los servicios REST**

Los parámetros `id`, `businessId`, `categoryId`, `productId`, `lotId` y `physicalCountId` utilizan identificadores numéricos positivos, de acuerdo con los contratos del Backend.

Las operaciones GET permiten consultar registros mediante sus identificadores o aplicar filtros según el recurso. Las operaciones POST y PUT reciben información en formato JSON, mientras que PATCH permite realizar cambios específicos sobre el estado de determinados recursos.

| **Módulo** | **Parámetros principales** | **Respuesta esperada** |
|---|---|---|
| Productos | `businessId`, `categoryId`, `name`, `description`, `price`, `minimumStock` | `200 OK` o `201 Created`, con información del producto. |
| Categorías | `businessId`, `name`, `description` | `200 OK` o `201 Created`, con los datos de la categoría. |
| Lotes | `businessId`, `productId`, `batchNumber`, `quantity`, `expirationDate` | `200 OK` o `201 Created`, con información del lote. |
| Movimientos de inventario | `businessId`, `lotId`, `type`, `quantity`, `reason` | `200 OK` o `201 Created`, con el movimiento registrado. |
| Ajustes de stock | `businessId`, `physicalCountId`, `reason` | `200 OK` o `201 Created`, con las cantidades anteriores y nuevas. |
| Mermas | `businessId`, `lotId`, `quantity`, `reason`, `observation` | `200 OK` o `201 Created`, con la información de la merma. |
| Conteos físicos | `businessId`, `lotId`, `countedQuantity`, `observation` | `200 OK` o `201 Created`, con la diferencia entre existencias. |
| Solicitudes de corrección | `businessId`, `physicalCountId`, `reason`, `decision`, `reviewComment` | `200 OK` o `201 Created`, con el estado de la solicitud. |

Para los listados se admiten filtros opcionales dependiendo del módulo. En productos se utiliza `businessId` o `categoryId`; en categorías, `businessId`; y en lotes, movimientos, mermas y conteos físicos se utiliza `businessId` o `lotId`/`productId`, según corresponda.

En ajustes de stock se admite un filtro entre `businessId`, `lotId` y `physicalCountId`. Para solicitudes de corrección se puede consultar por `physicalCountId`, por `businessId` o por `businessId` junto con `status`.

---

**Ejemplos de solicitudes y respuestas de los servicios REST**

Los siguientes ejemplos utilizan información ficticia para representar las estructuras JSON definidas en el Backend. Permiten comprender los datos que deben enviarse a los endpoints y la información que puede obtenerse como respuesta.

**Ejemplo 1. TS03 — Registro de categorías**

**Solicitud:** `POST /api/v1/categories`

```json
{
  "businessId": 1,
  "name": "Abarrotes",
  "description": "Productos de consumo diario"
}
```

**Respuesta ilustrativa — `201 Created`:**

```json
{
  "id": 2,
  "businessId": 1,
  "name": "Abarrotes",
  "description": "Productos de consumo diario"
}
```

El servicio permite registrar categorías asociadas al negocio. El parámetro `businessId` identifica la bodega y `name` establece el nombre de la categoría que será utilizada para organizar los productos.

---

**Ejemplo 2. TS02 — Registro de productos**

**Solicitud:** `POST /api/v1/products`

```json
{
  "businessId": 1,
  "categoryId": 2,
  "name": "Arroz extra 1 kg",
  "description": "Bolsa de arroz de un kilogramo",
  "price": 3.80,
  "minimumStock": 5
}
```

**Respuesta ilustrativa — `201 Created`:**

```json
{
  "id": 10,
  "businessId": 1,
  "categoryId": 2,
  "name": "Arroz extra 1 kg",
  "description": "Bolsa de arroz de un kilogramo",
  "price": 3.80,
  "minimumStock": 5,
  "active": true
}
```

El endpoint permite registrar productos indicando su categoría, nombre, descripción, precio y stock mínimo. También se dispone de operaciones para consultar, actualizar, activar y desactivar productos.

---

**Ejemplo 3. TS04 y TS05 — Registro y consulta de lotes**

**Solicitud:** `POST /api/v1/lots`

```json
{
  "businessId": 1,
  "productId": 10,
  "batchNumber": "ARR-2026-01",
  "quantity": 20,
  "expirationDate": "2027-06-30"
}
```

**Respuesta ilustrativa — `201 Created`:**

```json
{
  "id": 20,
  "businessId": 1,
  "productId": 10,
  "batchNumber": "ARR-2026-01",
  "quantity": 20,
  "expirationDate": "2027-06-30"
}
```

Para consultar la disponibilidad de un producto se utiliza:

`GET /api/v1/lots?productId=10`

Esta operación devuelve una lista de lotes asociados al producto, permitiendo identificar sus cantidades registradas y fechas de vencimiento.

---

**Ejemplo 4. TS06 — Registro de movimientos de inventario**

**Solicitud:** `POST /api/v1/inventory-movements`

```json
{
  "businessId": 1,
  "lotId": 20,
  "type": "EXIT",
  "quantity": 3,
  "reason": "Salida por venta"
}
```

**Respuesta ilustrativa — `201 Created`:**

```json
{
  "id": 40,
  "businessId": 1,
  "lotId": 20,
  "type": "EXIT",
  "quantity": 3,
  "reason": "Salida por venta",
  "createdAt": "2026-11-13T14:00:00Z"
}
```

El servicio permite registrar entradas y salidas de mercadería. El campo `type` distingue entre movimientos de tipo `ENTRY` y `EXIT`, mientras que `quantity` y `reason` especifican la cantidad y el motivo de la operación.

---

**Ejemplo 5. TS08 — Registro de mermas**

**Solicitud:** `POST /api/v1/wastes`

```json
{
  "businessId": 1,
  "lotId": 20,
  "quantity": 2,
  "reason": "DAMAGED",
  "observation": "Dos bolsas dañadas durante el almacenamiento"
}
```

**Respuesta ilustrativa — `201 Created`:**

```json
{
  "id": 50,
  "businessId": 1,
  "lotId": 20,
  "quantity": 2,
  "reason": "DAMAGED",
  "observation": "Dos bolsas dañadas durante el almacenamiento",
  "registeredAt": "2026-11-13T14:10:00Z",
  "createdAt": "2026-11-13T14:10:00Z"
}
```

El registro de mermas permite documentar pérdidas de mercadería indicando la cantidad afectada, el lote y su motivo. Los valores admitidos para `reason` son `EXPIRED`, `DAMAGED`, `DETERIORATED` y `OTHER`.

---

**Ejemplo 6. TS09 — Registro de conteos físicos**

**Solicitud:** `POST /api/v1/physical-counts`

```json
{
  "businessId": 1,
  "lotId": 20,
  "countedQuantity": 15,
  "observation": "Conteo de cierre del día"
}
```

**Respuesta ilustrativa — `201 Created`:**

```json
{
  "id": 30,
  "businessId": 1,
  "lotId": 20,
  "systemQuantity": 17,
  "countedQuantity": 15,
  "difference": -2,
  "observation": "Conteo de cierre del día",
  "countedAt": "2026-11-13T14:15:00Z",
  "createdAt": "2026-11-13T14:15:00Z"
}
```

Este servicio permite registrar las unidades verificadas durante un conteo físico. El sistema conserva la cantidad registrada previamente y calcula la diferencia respecto a las existencias contadas.

---

**Ejemplo 7. TS07 — Registro de ajustes de stock**

**Solicitud:** `POST /api/v1/stock-adjustments`

```json
{
  "businessId": 1,
  "physicalCountId": 30,
  "reason": "Regularización por diferencia en conteo físico"
}
```

**Respuesta ilustrativa — `201 Created`:**

```json
{
  "id": 60,
  "businessId": 1,
  "physicalCountId": 30,
  "lotId": 20,
  "previousQuantity": 17,
  "newQuantity": 15,
  "difference": -2,
  "reason": "Regularización por diferencia en conteo físico",
  "adjustedAt": "2026-11-13T14:20:00Z",
  "createdAt": "2026-11-13T14:20:00Z"
}
```

El servicio permite aplicar ajustes sobre las existencias asociadas a un conteo físico con diferencias. La respuesta informa la cantidad anterior, la nueva cantidad y la diferencia registrada.

---

**Ejemplo 8. TS09 — Solicitudes de corrección y revisión**

**Solicitud:** `POST /api/v1/correction-requests`

```json
{
  "businessId": 1,
  "physicalCountId": 30,
  "reason": "Se requiere revisar la diferencia de dos unidades"
}
```

**Respuesta ilustrativa — `201 Created`:**

```json
{
  "id": 70,
  "businessId": 1,
  "physicalCountId": 30,
  "reason": "Se requiere revisar la diferencia de dos unidades",
  "status": "PENDING",
  "requestedAt": "2026-11-13T14:16:00Z",
  "reviewedAt": null,
  "reviewComment": null,
  "createdAt": "2026-11-13T14:16:00Z"
}
```

Para aprobar o rechazar la solicitud se utiliza:

`PATCH /api/v1/correction-requests/70/review`

**Ejemplo de solicitud de aprobación:**

```json
{
  "businessId": 1,
  "decision": "APPROVED",
  "reviewComment": "Diferencia validada mediante revisión física"
}
```

**Respuesta ilustrativa — `200 OK`:**

```json
{
  "id": 70,
  "businessId": 1,
  "physicalCountId": 30,
  "reason": "Se requiere revisar la diferencia de dos unidades",
  "status": "APPROVED",
  "requestedAt": "2026-11-13T14:16:00Z",
  "reviewedAt": "2026-11-13T14:22:00Z",
  "reviewComment": "Diferencia validada mediante revisión física",
  "createdAt": "2026-11-13T14:16:00Z"
}
```

Las solicitudes se crean inicialmente en estado `PENDING` y pueden ser aprobadas (`APPROVED`) o rechazadas (`REJECTED`).

La aprobación ejecuta el ajuste correspondiente del inventario, mientras que el rechazo registra la decisión sin aplicar la modificación de existencias.

Este ejemplo es independiente del ejemplo anterior de ajuste directo: el sistema evita realizar dos ajustes sobre un mismo conteo físico.

---

**Códigos HTTP utilizados por los servicios REST**

| **Código HTTP** | **Descripción** |
|---|---|
| `200 OK` | La consulta o modificación se procesó correctamente. |
| `201 Created` | Se registró satisfactoriamente un nuevo recurso. |
| `204 No Content` | Se eliminó correctamente una categoría sin devolver contenido. |
| `400 Bad Request` | La solicitud contiene parámetros incorrectos o datos que incumplen las validaciones. |
| `404 Not Found` | El recurso solicitado mediante su identificador no fue encontrado. |

Los códigos y formatos exactos de las respuestas de error deben verificarse mediante Swagger UI y pruebas de ejecución, ya que algunas reglas de negocio pueden depender del manejo de excepciones configurado en el Backend.

---

**Evidencias de documentación de servicios REST mediante Swagger UI**

La documentación interactiva permite visualizar los métodos HTTP, parámetros de entrada, esquemas de solicitud y respuestas disponibles para los recursos de BodeGo.

![Estructura / selecuser](Recursos/images/endpointsEv1.jpg)

*Vista general de Swagger UI con los grupos de servicios REST disponibles en BodeGo.*

![Estructura / selecuser](Recursos/images/endpointsEv2.jpg)

*Documentación de los endpoints de catálogo e inventario, incluyendo métodos HTTP y rutas de consulta y registro.*

![Estructura / selecuser](Recursos/images/endpointsEv3.jpg)

*Documentación de los servicios de operaciones de inventario, como movimientos, mermas y ajustes de stock.*

![Estructura / selecuser](Recursos/images/endpointsEv4.jpg)

---

Las evidencias presentadas permiten identificar los endpoints disponibles en el Backend de BodeGo, mientras que los ejemplos de solicitudes y respuestas facilitan comprender los parámetros y la información intercambiada mediante los servicios REST.

De esta manera, la documentación complementa las actividades realizadas durante el Sprint 3 y proporciona una referencia técnica para la integración y evaluación de las funcionalidades del sistema.

---

#### 5.2.3.7. Software Deployment Evidence for Sprint Review

Durante el Sprint 3 se realizaron actividades de configuración y despliegue de los productos digitales de BodeGo utilizando la plataforma Render. Se configuró una base de datos PostgreSQL y se publicó una primera versión del Backend desarrollado con Java y Spring Boot. Asimismo, se realizó el despliegue del Frontend Web para disponer de una versión accesible en línea.

A continuación, se describen los pasos realizados y se presentan las evidencias correspondientes del Deploy del Backend junto al Frontend.

**Paso 1. Configuración de la base de datos PostgreSQL**

Se configuró una base de datos PostgreSQL en Render para permitir el almacenamiento y la persistencia de la información utilizada por el Backend. En la sección *Connections* se muestran los parámetros necesarios para establecer la conexión, incluyendo el host, puerto, nombre de la base de datos y direcciones de conexión.

![Estructura / selecuser](Recursos/images/deployOP1.jpg)
*Configuración de la base de datos PostgreSQL en Render.*

**Paso 2. Configuración del servicio Backend en Render**

Se configuró el servicio web `bodego-platform-backend` en Render, estableciendo los parámetros generales necesarios para su ejecución. Se seleccionó la región Oregon (US West) y se preparó el servicio para alojar la API REST de BodeGo.

![Estructura / selecuser](Recursos/images/deployOP2.jpg)
*Configuración general del servicio Backend en Render.*

**Paso 3. Vinculación del repositorio y configuración de Docker**

Se vinculó el repositorio `Bleim-154/bodego-platform-backend` con Render, seleccionando la rama `master` como origen del despliegue. Asimismo, se configuró el uso de Docker mediante el archivo `Dockerfile`, permitiendo construir y ejecutar el Backend en el entorno de Render.

![Estructura / selecuser](Recursos/images/deployOP3.jpg)
*Configuración del repositorio de GitHub y del proceso de construcción mediante Docker.*

**Paso 4. Configuración de variables de entorno**

Se registraron las variables de entorno necesarias para el funcionamiento del Backend, incluyendo la conexión a PostgreSQL, la configuración de CORS y los parámetros generales de ejecución de Spring Boot. Esta configuración permite administrar los valores del entorno sin incorporarlos directamente en el código fuente.

![Estructura / selecuser](Recursos/images/deployOP4.jpg)
*Variables de entorno configuradas para el Backend de BodeGo.*

**Paso 5. Ejecución del despliegue del Backend**

Una vez configurado el servicio, se inició el proceso de despliegue en Render. Durante esta etapa se revisaron los registros de ejecución para verificar el inicio de Spring Boot, la inicialización de los componentes y el proceso de conexión con la base de datos.

![Estructura / selecuser](Recursos/images/deployOP5.jpg)
*Registros de ejecución durante el proceso de despliegue del Backend.*

**Paso 6. Verificación del despliegue exitoso del Backend**

Después de completar el proceso de despliegue, Render mostró el servicio Backend en estado **Deploy succeeded / Live**. Los registros permitieron confirmar el inicio de la aplicación y la disponibilidad del servicio en la plataforma.

![Estructura / selecuser](Recursos/images/deployOP6.jpg)
*Confirmación del despliegue exitoso del Backend de BodeGo en Render.*

**Paso 7. Despliegue del Frontend Web**

Adicionalmente, se realizó el despliegue del Frontend Web de BodeGo mediante Render. La plataforma ejecutó el proceso de construcción y publicación de la aplicación, mostrando posteriormente el estado **Deploy succeeded / Live**, que confirma la finalización exitosa del despliegue.

![Estructura / selecuser](Recursos/images/deployOP7.jpg)
*Confirmación del despliegue exitoso del Frontend Web de BodeGo en Render.*

Credenciales:
correo: shupapisteam@gmail.com
contra: HolaMundo123+
Link del deploy: https://bodego-frontend.onrender.com/session

---

#### 5.2.3.8. Team Collaboration Insights during Sprint

Durante el Sprint 3, los integrantes del equipo de BodeGo colaboraron en el desarrollo de los servicios REST del Backend y en la implementación de mejoras para la Landing Page y el Frontend Web. Las actividades se organizaron de acuerdo con las responsabilidades establecidas en el Sprint Planning y se gestionaron mediante los repositorios de GitHub del proyecto.

Para evidenciar el trabajo colaborativo, se presentan las estadísticas de contribuciones y los historiales de commits de los repositorios utilizados durante el sprint. Estas evidencias permiten identificar la participación de los integrantes y el avance realizado en cada uno de los productos desarrollados.

**Colaboración en la Landing Page**

Durante el Sprint 3 se realizaron mejoras en la Landing Page de BodeGo, orientadas a fortalecer la presentación de la plataforma y facilitar el acceso de los visitantes a sus funcionalidades.

Insights
![Estructura / Landing Insight](Recursos/images/insightsLan.jpg)

Contributors
![Estructura / Landing Contributors](Recursos/images/contributorsLan.jpg)

Commits
![Estructura / Landing Commits](Recursos/images/commitsLan.jpg)

---

**Colaboración en el Frontend Web**

En el Frontend Web, el equipo continuó con el desarrollo de la aplicación y la incorporación de mejoras orientadas a la experiencia de usuario y al funcionamiento de sus interfaces.

Insights
![Estructura / Front Insight](Recursos/images/insightsFron.jpg)

Contributors
![Estructura / Front Contributors](Recursos/images/contributorsFron.jpg)

Commits
![Estructura / Front Commits](Recursos/images/commitsFron.jpg)

---

**Colaboración en el Backend**

Durante el Sprint 3, el equipo trabajó en la implementación de los servicios REST del Backend de BodeGo, utilizando Java y Spring Boot. Estas actividades permitieron avanzar en el desarrollo de las funcionalidades relacionadas con el catálogo, inventario y operaciones del negocio.

![Estructura / Back Insight](Recursos/images/insightsBack.jpg)

![Estructura / Back Contributors](Recursos/images/contributorsBack.jpg)

![Estructura / Back Commits](Recursos/images/commitsBack.jpg)

---

## 5.2.4. Sprint 4

**Sprint 4 – Finalización de los servicios Backend e integración de BodeGo**

Durante el Sprint 4 se planificó continuar y finalizar el desarrollo de los servicios REST de BodeGo, con énfasis en el monitoreo del inventario, los reportes, las recomendaciones estratégicas y la seguridad de acceso. Asimismo, se contempló la revisión de la integración con el Frontend Web, la validación de las operaciones y la consolidación del despliegue de los productos digitales de la plataforma.

#### 5.2.4.1. Sprint Planning 4

El Sprint Planning 4 permitió organizar las actividades correspondientes a la etapa final de desarrollo de BodeGo, tomando como referencia los avances, observaciones y funcionalidades pendientes identificadas durante el Sprint 3.

Durante esta reunión se estableció como objetivo completar las funcionalidades restantes del Backend, reforzar la autenticación y el control de acceso, y verificar la comunicación entre los servicios REST y la aplicación web.

Estas actividades corresponden a las **User Stories US35–US50** y las **Technical Stories TS10–TS16**.

| **Sprint #** | **Sprint 4** |
|---|---|
| **Sprint Planning Background** | El Sprint tiene como objetivo completar los servicios Backend pendientes de BodeGo y consolidar la integración con el Frontend Web, considerando el monitoreo y la auditoría, las recomendaciones y ofertas estratégicas, los indicadores y reportes, así como la gestión de usuarios, autenticación y seguridad. |
| **Date** | 28-11-2026 |
| **Time** | 3:00 PM |
| **Location** | Discord |
| **Prepared By** | Equipo de desarrollo BodeGo |
| **Attendees (to planning meeting)** | Dany / Mateo / Yorch / Johan / Gior |
| **Sprint 3 Review Summary** | Durante el Sprint 3 se avanzó en los servicios REST del catálogo y las operaciones de inventario, y se incorporaron mejoras en la Landing Page y el Frontend Web. También se documentaron los servicios disponibles y se presentaron evidencias de configuración y despliegue. Quedaron actividades de validación y funcionalidades adicionales previstas para la etapa final. |
| **Sprint 3 Retrospective Summary** | Se identificó la necesidad de reforzar la validación de las funcionalidades implementadas, completar los módulos pendientes y verificar la seguridad y la integración entre los servicios REST y el Frontend. Asimismo, se consideró importante mantener evidencias verificables de pruebas, documentación y despliegue. |
| **Sprint Goal & User Stories** | **US35–US50 y TS10–TS16** |
| **Sprint 4 Goal** | Completar y verificar los servicios REST restantes de BodeGo para monitoreo, alertas, auditoría, recomendaciones y ofertas, indicadores, reportes y gestión de acceso; revisar su integración con las interfaces existentes y consolidar la documentación, pruebas y despliegue de la plataforma. |
| **Sprint 4 Velocity** | 99 Story Points (estimación del trabajo comprometido para el Sprint 4). |
| **Sum of Story Points** | 99 Story Points (68 SP de User Stories y 31 SP de Technical Stories). |

---

#### 5.2.4.2. Aspect Leaders and Collaborators

Durante el Sprint 4 se identificaron los principales aspectos de trabajo necesarios para completar el desarrollo del Backend de BodeGo y consolidar las funcionalidades de la plataforma, utilizando Java, Spring Boot y una arquitectura basada en Domain-Driven Design (DDD).

Las responsabilidades se distribuyeron considerando las **User Stories US35–US50** y las **Technical Stories TS10–TS16**, relacionadas con los servicios de monitoreo, alertas, auditoría, recomendaciones estratégicas, reportes, gestión de usuarios, autenticación y seguridad.

Asimismo, se contemplaron actividades de integración, validación y documentación de los servicios REST, con el propósito de consolidar el funcionamiento de la plataforma y preparar su versión final.

| **Team Member (Last Name, First Name)** | **GitHub Username** | **Monitoring, Alerts & Audit** | **Strategic Recommendations & Offers** | **Dashboard & Operational Reports** | **Business & User Management Services** | **Authentication, Roles & Security** | **API Testing, Integration & Documentation** |
|---|---|---|---|---|---|---|---|
| Dany Chavez | Danysss-cmd | C | L | C | C | C | L |
| Mateo Caldas | Ethan.Matt | L | C | C | C | C | C |
| Yorch Blanco | Bleim-154 | C | C | C | C | L | C |
| Johan Saravia | yowuan | C | C | C | L | C | C |
| Giordano Trejo | igogriogriorgiori | C | C | L | C | C | C |

---

#### 5.2.4.3. Sprint Backlog 4

Durante el Sprint 4, el equipo planificó completar las funcionalidades restantes del Backend de BodeGo, relacionadas con el monitoreo, alertas, auditoría, recomendaciones estratégicas, reportes, gestión de usuarios y seguridad. Asimismo, se contemplaron actividades de validación e integración con el Frontend Web, con el propósito de consolidar el funcionamiento de la plataforma.

El sprint comprende **16 User Stories (US35–US50)** y **7 Technical Stories (TS10–TS16)**, con un total de **99 Story Points planificados**. Las User Stories se presentan primero y posteriormente las Technical Stories, asignando dos tareas exclusivas a cada historia, con identificadores consecutivos desde **TSK147 hasta TSK192**.

**EVIDENCIA DEL SPRINT BACKLOG 4**

![Insertar captura del tablero de Trello correspondiente al Sprint 4](Recursos/images/sprint4trello.jpg)

**Enlace:** [https://trello.com/invite/b/6aac64ebaf51e9bfb4c107de/ATTI7980c4d39c19509f8439a763ed2f3081F674FEDD/bodego](https://trello.com/invite/b/6aac64ebaf51e9bfb4c107de/ATTI7980c4d39c19509f8439a763ed2f3081F674FEDD/bodego)

---

| **User Story ID** | **Story Title** | **Task ID** | **Task Title** | **Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
|---|---|---|---|---|---:|---|---|
| US35 | Generación de Alertas de Stock Bajo | TSK147 | Implement low-stock alert generation | Implementar la evaluación de stock mínimo y la generación de alertas de reposición mediante `POST /api/v1/alerts/generate`. | 4 | Mateo | Done |
| US35 | Generación de Alertas de Stock Bajo | TSK148 | Validate low-stock alert generation | Verificar la comparación de existencias con el stock mínimo y la prevención de alertas activas duplicadas. | 3 | Mateo | To Review |
| US36 | Generación de Alertas por Vencimiento | TSK149 | Implement expiration-based alerts | Generar alertas para lotes vencidos y próximos a vencer, considerando las fechas de vencimiento registradas. | 4 | Mateo | Done |
| US36 | Generación de Alertas por Vencimiento | TSK150 | Validate expiration alert scenarios | Revisar lotes vencidos, próximos a vencer y las solicitudes repetidas de generación de alertas. | 3 | Mateo | To Review |
| US37 | Consulta y Filtrado de Alertas | TSK151 | Implement alert listing and filters | Implementar `GET /api/v1/alerts` y `GET /api/v1/alerts/{id}`, con filtros por negocio, producto, lote y estado. | 4 | Mateo | Done |
| US37 | Consulta y Filtrado de Alertas | TSK152 | Verify alert filtering and empty results | Comprobar la combinación de filtros, los resultados vacíos y la consulta de alertas inexistentes. | 3 | Mateo | To Review |
| US38 | Atención de Alertas | TSK153 | Implement alert resolution | Implementar `PATCH /api/v1/alerts/{id}/resolve` para registrar la atención de una alerta. | 3 | Mateo | Done |
| US38 | Atención de Alertas | TSK154 | Validate alert resolution rules | Verificar la resolución de alertas, las solicitudes repetidas y los permisos del Administrador. | 3 | Mateo | To Review |
| US39 | Consulta de Registros de Auditoría | TSK155 | Implement audit log queries | Implementar consultas mediante `GET /api/v1/audit-logs` y `GET /api/v1/audit-logs/{id}`. | 4 | Mateo | Done |
| US39 | Consulta de Registros de Auditoría | TSK156 | Validate audit filters and access | Verificar filtros por negocio y entidad, así como las restricciones de acceso a los registros de auditoría. | 3 | Mateo | To Review |
| US40 | Dashboard de Indicadores del Negocio | TSK157 | Implement consolidated dashboard indicators | Desarrollar un recurso REST que consolide indicadores de inventario, movimientos y alertas para el Dashboard Administrativo. | 6 | Gior | Done |
| US40 | Dashboard de Indicadores del Negocio | TSK158 | Test dashboard metrics and frontend consumption | Validar el cálculo de indicadores y su consumo desde las vistas existentes del Frontend. | 4 | Gior | To Review |
| US41 | Reporte de Inventario | TSK159 | Implement inventory reporting API | Desarrollar una consulta REST de productos, categorías, precios, estados y existencias del inventario. | 6 | Gior | Done |
| US41 | Reporte de Inventario | TSK160 | Validate inventory report totals | Comprobar los totales de inventario, los filtros y la separación de información entre negocios. | 4 | Gior | Done |
| US42 | Reporte de Movimientos de Inventario | TSK161 | Implement inventory movements report | Desarrollar reportes de entradas y salidas con filtros por período, tipo de movimiento y negocio. | 5 | Gior | Done |
| US42 | Reporte de Movimientos de Inventario | TSK162 | Test movement report filters and totals | Verificar resultados por fecha, cantidades registradas y escenarios sin operaciones. | 4 | Gior | To Review |
| US43 | Consulta de Recomendaciones Estratégicas | TSK163 | Implement strategic recommendations queries | Implementar la generación y consulta mediante `POST /api/v1/recommendations/generate` y endpoints GET. | 5 | Dany | Done |
| US43 | Consulta de Recomendaciones Estratégicas | TSK164 | Validate recommendation results and scope | Revisar los tipos de recomendaciones, los filtros y la prevención de recomendaciones activas duplicadas. | 3 | Dany | To Review |
| US44 | Reporte de Mermas del Negocio | TSK165 | Implement waste reporting API | Desarrollar un recurso REST que consolide las cantidades y motivos de las mermas registradas. | 5 | Gior | To Review |
| US44 | Reporte de Mermas del Negocio | TSK166 | Validate waste reporting calculations | Comprobar totales por motivo, período y producto, además de reportes sin registros. | 4 | Gior | To Review |
| US45 | Gestión de Ofertas Estratégicas | TSK167 | Implement strategic offer REST management | Implementar la creación y consulta de ofertas mediante `POST /api/v1/offers` y endpoints GET. | 5 | Dany | Done |
| US45 | Gestión de Ofertas Estratégicas | TSK168 | Verify offer lifecycle and business rules | Revisar edición, activación, desactivación, descuentos permitidos y vigencia de las ofertas. | 4 | Dany | To Review |
| US46 | Gestión de Usuarios | TSK169 | Implement employee registration and listing | Implementar registro y consulta de usuarios mediante `/api/v1/iam/users`. | 5 | Johan | Done |
| US46 | Gestión de Usuarios | TSK170 | Validate user status and business isolation | Comprobar la activación y desactivación de usuarios, así como las restricciones por negocio y rol. | 3 | Johan | To Review |
| US47 | Gestión de Roles y Permisos | TSK171 | Configure administrator and employee access | Configurar restricciones de acceso para los roles Administrador y Empleado mediante Spring Security. | 5 | Yorch | Done |
| US47 | Gestión de Roles y Permisos | TSK172 | Implement role assignment administration | Completar el mecanismo para asignar o modificar los roles de usuarios desde una operación autorizada. | 5 | Yorch | Done |
| US48 | Inicio de Sesión Seguro con Credenciales | TSK173 | Implement JWT authentication endpoints | Implementar `POST /api/v1/auth/login` y `GET /api/v1/auth/me` para autenticar usuarios y consultar la identidad actual. | 5 | Yorch | Done |
| US48 | Inicio de Sesión Seguro con Credenciales | TSK174 | Validate login security and error responses | Verificar credenciales incorrectas, protección contra intentos repetidos y respuestas de autenticación. | 4 | Yorch | Done |
| US49 | Recuperación y Cambio de Contraseña | TSK175 | Implement authenticated password change | Desarrollar la actualización segura de contraseñas con verificación de identidad y validaciones. | 5 | Yorch | Done |
| US49 | Recuperación y Cambio de Contraseña | TSK176 | Implement password recovery flow and tests | Implementar la recuperación de contraseñas y verificar la seguridad del proceso de restablecimiento. | 6 | Yorch | Done |
| US50 | Cierre Seguro de Sesión Autenticada | TSK177 | Implement authenticated logout and token revocation | Desarrollar el cierre de sesión con invalidación de la credencial activa. | 5 | Yorch | Done |
| US50 | Cierre Seguro de Sesión Autenticada | TSK178 | Verify revoked token rejection | Comprobar que un token invalidado no pueda utilizarse nuevamente para acceder a recursos protegidos. | 4 | Yorch | Done |
| **TS10** | **Gestión REST de Alertas Operativas** | **TSK179** | Review REST alert generation and queries | Revisar los contratos de generación y consulta de alertas, sus parámetros y respuestas. | **4** | Mateo | To Review |
| **TS10** | **Gestión REST de Alertas Operativas** | **TSK180** | Test alerts API generation scenarios | Probar la generación de alertas, las consultas y los filtros disponibles; registrar respuestas HTTP. | **4** | Mateo | To Review |
| **TS11** | **Atención de Alertas y Consulta REST de Auditoría** | **TSK181** | Review alert resolution and audit contracts | Revisar la resolución de alertas y las consultas REST de auditoría. | **4** | Mateo | To Review |
| **TS11** | **Atención de Alertas y Consulta REST de Auditoría** | **TSK182** | Test resolution and audit authorization | Validar atención de alertas, filtros de auditoría y restricciones de autorización. | **4** | Mateo | To Review |
| **TS12** | **Gestión REST de Recomendaciones y Ofertas Estratégicas** | **TSK183** | Review recommendations and offers REST contracts | Revisar los métodos REST de recomendaciones y ofertas, sus DTO y respuestas. | **5** | Dany | To Review |
| **TS12** | **Gestión REST de Recomendaciones y Ofertas Estratégicas** | **TSK184** | Test recommendations and offer lifecycle | Probar generación, consulta, descarte de recomendaciones y gestión del estado de ofertas. | **5** | Dany | To Review |
| **TS13** | **Consulta REST de Indicadores y Reportes Operativos** | **TSK185** | Define operational reporting REST endpoints | Definir los contratos REST para Dashboard y reportes de inventario, movimientos y mermas. | **6** | Gior | To Review |
| **TS13** | **Consulta REST de Indicadores y Reportes Operativos** | **TSK186** | Implement and document operational reports API | Implementar los recursos de reportes y documentar sus consultas y respuestas mediante Swagger/OpenAPI. | **6** | Gior | To Do |
| **TS14** | **Gestión REST de Negocios y Usuarios** | **TSK187** | Review IAM user administration API | Revisar las operaciones REST de registro, consulta y cambio de estado de usuarios. | **4** | Johan | To Review |
| **TS14** | **Gestión REST de Negocios y Usuarios** | **TSK188** | Implement business management REST service | Desarrollar las operaciones REST necesarias para consultar y administrar negocios. | **6** | Johan | To Review |
| **TS15** | **Autenticación y Gestión de Sesiones** | **TSK189** | Review login and JWT validation REST contracts | Revisar los endpoints de autenticación y la validación de tokens JWT. | **5** | Yorch | To Review |
| **TS15** | **Autenticación y Gestión de Sesiones** | **TSK190** | Implement session revocation and related tests | Completar la revocación de tokens y verificar el comportamiento del cierre de sesión. | **5** | Yorch | Done |
| **TS16** | **Roles, Contraseñas y Protección de Acceso** | **TSK191** | Review RBAC and protected API behavior | Revisar las restricciones por roles, identidad del negocio y respuestas de acceso denegado. | **5** | Yorch | To Review |
| **TS16** | **Roles, Contraseñas y Protección de Acceso** | **TSK192** | Implement password management REST contracts | Completar las operaciones de cambio y recuperación de contraseñas y sus validaciones. | **5** | Yorch | Done |

---

#### 5.2.4.4. Development Evidence for Sprint Review

Durante el Sprint 4 se continuó con la revisión y consolidación del Backend de BodeGo, desarrollado con Java y Spring Boot. Las actividades se enfocaron en las funcionalidades restantes del sistema y en la revisión de los servicios REST, la autenticación y la seguridad de la plataforma.

A continuación, se presentan los commits identificados en el historial de GitHub, incluyendo los cambios registrados durante el Sprint 4 y contribuciones anteriores de los integrantes del equipo que forman parte de la evolución del proyecto.

---

**Backend — Historial de desarrollo y consolidación de servicios REST**

| Repository | Branch | Commit ID | Commit Message | Commit Message Body | Committed on |
|---|---|---|---|---|---|
| Bleim-154/bodego-platform-backend | master | `c657cfb` | back fix | Registro de correcciones y ajustes del Backend. El detalle de los componentes modificados debe verificarse en los cambios del commit. | 29/11/2026 |
| Bleim-154/bodego-platform-backend | master | `91e7d29` | back fix | Correcciones previas realizadas sobre el Backend de BodeGo para continuar con la consolidación de sus servicios. | 12/11/2026 |
| Bleim-154/bodego-platform-backend | master | `943f1b4` | context | Modificaciones relacionadas con la organización de los contextos del Backend. | 12/11/2026 |
| Danysss-cmd/bodego-platform-backend | master | `08f850b` | feat(strategic-offers): expose offers and recommendations REST endpoints | Implementación de endpoints REST para la gestión de ofertas y recomendaciones estratégicas de BodeGo. | 10/11/2026 |
| SirEthan04/bodego-platform-backend | master | `bfbb78c` | feature/monitoring | Desarrollo de funcionalidades relacionadas con el monitoreo del inventario y las alertas operativas. | 10/11/2026 |
| Bleim-154/bodego-platform-backend | master | `9ad4570` | context | Cambios en la organización de los contextos y componentes del Backend de BodeGo. | 10/11/2026 |
| yowuan/bodego-platform-backend | master | `e33db52` | separate invetory from catalog. | Separación del contexto de Inventario respecto al contexto de Catálogo, permitiendo diferenciar sus responsabilidades dentro de la arquitectura. | 10/11/2026 |

**EVIDENCIA DEL HISTORIAL DE COMMITS**

![Insertar captura del historial de commits del Backend](Recursos/images/sprint4commits.jpg)

*Historial de commits registrados en el repositorio del Backend de BodeGo.*

**Repositorio:** https://github.com/Bleim-154/bodego-platform-backend/commits/master/

---

#### 5.2.4.5. Execution Evidence for Sprint Review

---

Durante el Sprint 4 se continuó con la consolidación de los servicios REST del Backend de BodeGo, desarrollados mediante Java y Spring Boot. Las actividades se centraron en las funcionalidades de monitoreo del inventario, alertas, recomendaciones estratégicas, ofertas y gestión de acceso, así como en la revisión de los servicios correspondientes a la etapa final del proyecto.

A continuación, se presentan las evidencias visuales de las principales funcionalidades disponibles en el Backend, utilizando Swagger UI para mostrar sus operaciones REST.

**Evidencias del Backend**

**Gestión y consulta de alertas**

![Gestión de alertas del Backend](Recursos/images/sprint4alertas.jpg)

*Documentación y consulta de alertas de inventario mediante los endpoints REST de BodeGo.*

---

**Consulta de recomendaciones estratégicas**

![Recomendaciones estratégicas del Backend](Recursos/images/sprint4recomendaciones.jpg)

*Documentación del servicio REST para consultar recomendaciones estratégicas relacionadas con el inventario.*

---

**Gestión de ofertas estratégicas**

![Ofertas estratégicas del Backend](Recursos/images/sprint4ofertas.jpg)

*Documentación de los endpoints REST para registrar y administrar ofertas estratégicas de BodeGo.*

---

**Autenticación de usuarios**

![Autenticación del Backend](Recursos/images/sprint4autenticacion.jpg)

*Documentación del endpoint REST de autenticación para el inicio de sesión de usuarios.*

---

**Video demostrativo del Backend**

Para complementar las capturas presentadas, se incluye un video demostrativo que permite visualizar la ejecución de las principales operaciones REST disponibles en el Backend de BodeGo.

**Enlace al video:** https://youtu.be/gwrDIVL9nkg

---

Las evidencias presentadas permiten identificar los servicios REST disponibles en la versión final del Backend y los avances realizados en su consolidación durante el Sprint 4.

---

#### 5.2.4.6. Services Documentation Evidence for Sprint Review

Durante el Sprint 4 se continuó con la implementación y documentación de los servicios REST del Backend de BodeGo, desarrollado con **Java y Spring Boot**. Los servicios documentados comprenden alertas, auditoría, recomendaciones y ofertas estratégicas, gestión de usuarios y autenticación. Su documentación interactiva se presenta mediante **OpenAPI y Swagger UI**.

A continuación, se enumeran los endpoints correspondientes al Sprint 4, indicando individualmente los métodos HTTP y las operaciones disponibles. Posteriormente, se describen sus parámetros y se presentan ejemplos de solicitudes y respuestas elaborados a partir de los contratos del Backend.

---

**Servicios REST correspondientes al Sprint 4**

| **Technical Story** | **Módulo** | **Método HTTP** | **Endpoint** | **Descripción** |
|---|---|---|---|---|
| TS10 | Alertas | POST | `/api/v1/alerts/generate` | Generar alertas a partir de las condiciones del inventario. |
| TS10 | Alertas | GET | `/api/v1/alerts` | Consultar alertas. |
| TS10 | Alertas | GET | `/api/v1/alerts/{id}` | Consultar una alerta por su identificador `id`. |
| TS11 | Atención de alertas | PATCH | `/api/v1/alerts/{id}/resolve` | Registrar la atención de una alerta mediante su `id`, sin cuerpo de solicitud. |
| TS11 | Auditoría | GET | `/api/v1/audit-logs` | Consultar registros de auditoría. |
| TS11 | Auditoría | GET | `/api/v1/audit-logs/{id}` | Consultar un registro de auditoría por `id`. |
| TS12 | Recomendaciones | POST | `/api/v1/recommendations/generate` | Generar recomendaciones estratégicas. |
| TS12 | Recomendaciones | GET | `/api/v1/recommendations` | Consultar recomendaciones mediante filtros opcionales `businessId`, `productId`, `type` y `dismissed`. |
| TS12 | Recomendaciones | GET | `/api/v1/recommendations/{id}` | Consultar una recomendación mediante `id`. |
| TS12 | Recomendaciones | PATCH | `/api/v1/recommendations/{id}/dismiss` | Descartar una recomendación mediante `id`, sin cuerpo JSON. |
| TS12 | Ofertas estratégicas | POST | `/api/v1/offers` | Registrar una oferta. |
| TS12 | Ofertas estratégicas | GET | `/api/v1/offers` | Consultar ofertas mediante filtros opcionales `businessId`, `productId` y `active`. |
| TS12 | Ofertas estratégicas | GET | `/api/v1/offers/{id}` | Consultar una oferta por `id`. |
| TS12 | Ofertas estratégicas | PUT | `/api/v1/offers/{id}` | Actualizar título, descuento y período de vigencia de una oferta. |
| TS12 | Ofertas estratégicas | PATCH | `/api/v1/offers/{id}/activate` | Activar una oferta existente mediante `id`. |
| TS12 | Ofertas estratégicas | PATCH | `/api/v1/offers/{id}/deactivate` | Desactivar una oferta existente mediante `id`. |
| TS14 | Gestión de usuarios | POST | `/api/v1/iam/users` | Registrar un empleado del negocio autenticado. |
| TS14 | Gestión de usuarios | GET | `/api/v1/iam/users` | Consultar usuarios del negocio con paginación opcional `page` y `size` (valores predeterminados 0 y 20). |
| TS14 | Gestión de usuarios | GET | `/api/v1/iam/users/{userId}` | Consultar un usuario administrado por su identificador `userId`. |
| TS14 | Gestión de usuarios | PATCH | `/api/v1/iam/users/{userId}/status` | Activar o desactivar un empleado. |
| TS15 | Autenticación | POST | `/api/v1/auth/login` | Iniciar sesión con `email` y `password` en el cuerpo JSON. |
| TS15 | Autenticación | GET | `/api/v1/auth/me` | Consultar la identidad autenticada mediante el encabezado `Authorization: Bearer <token>`. |

La tabla contiene **22 operaciones REST declaradas** en la versión final del Backend. Se presenta cada combinación de método HTTP y ruta en una fila independiente. Las funcionalidades previstas para **TS13 (indicadores y reportes)** y parte de **TS16 (contraseñas)** no tienen controladores REST específicos en la versión revisada; la protección por roles sí existe como configuración de seguridad, pero no constituye un endpoint independiente.

---

**Parámetros y respuestas de los servicios REST**

Las operaciones GET permiten consultar información mediante identificadores y filtros opcionales. Las operaciones POST reciben solicitudes JSON y las operaciones PATCH o PUT realizan cambios de estado o actualizaciones. Las rutas protegidas utilizan autenticación JWT y los permisos correspondientes.

| **Módulo** | **Parámetros principales** | **Respuesta esperada** |
|---|---|---|
| Alertas | `businessId`, `productId`, `lotId`, `resolved`, `id` | `200 OK` con lista de alertas o alerta individual; `POST /generate` devuelve las nuevas alertas. |
| Auditoría | `businessId`, `entityType`, `entityId`, `id` | `200 OK` con los registros consultados. |
| Recomendaciones estratégicas | `businessId`, `productId`, `type`, `dismissed`, `id` | `200 OK` con recomendaciones o el registro modificado. |
| Ofertas estratégicas | `businessId`, `productId`, `title`, `discountPercentage`, `startDate`, `endDate`, `active`, `id` | `201 Created` al registrar o `200 OK` al consultar, editar o cambiar estado. |
| Gestión de usuarios | `fullName`, `email`, `password`, `page`, `size`, `userId`, `active` | `201 Created` al registrar un empleado o `200 OK` al consultar y modificar su estado. |
| Autenticación | `email`, `password`, encabezado `Authorization` | `200 OK` con el token de acceso o los datos de la identidad autenticada. |

Los filtros disponibles dependen del endpoint. Por ejemplo, las consultas de alertas permiten combinar filtros y las consultas de usuarios admiten paginación. La cuenta autenticada condiciona el alcance de negocio y los permisos aplicados por Spring Security.

---

**Ejemplos de solicitudes y respuestas de los servicios REST**

Los siguientes ejemplos utilizan **datos ficticios** y representan las estructuras de solicitud y respuesta definidas en el Backend. No sustituyen las respuestas reales que deben obtenerse en Swagger UI.

**Ejemplo 1. TS10 — Generación de alertas**

**Solicitud:** `POST /api/v1/alerts/generate`

```json
{
  "businessId": 1
}
```

**Respuesta ilustrativa — `200 OK`:**

```json
[]
```

El servicio evalúa las condiciones de stock y vencimiento del negocio. Cuando no se generan alertas nuevas, devuelve una colección vacía.

---

**Ejemplo 2. TS11 — Consulta de registros de auditoría**

**Solicitud:** `GET /api/v1/audit-logs?businessId=1&entityType=PRODUCT`

**Respuesta ilustrativa — `200 OK`:**

```json
[
  {
    "id": 5,
    "businessId": 1,
    "userId": 3,
    "action": "UPDATE",
    "entityType": "PRODUCT",
    "entityId": 10,
    "description": "Actualización de un producto",
    "occurredAt": "2026-11-29T15:00:00Z",
    "createdAt": "2026-11-29T15:00:00Z",
    "updatedAt": "2026-11-29T15:00:00Z"
  }
]
```

La respuesta permite identificar el tipo de acción, la entidad afectada y el usuario relacionado con el registro de auditoría.

---

**Ejemplo 3. TS12 — Consulta de recomendaciones estratégicas**

**Solicitud:** `GET /api/v1/recommendations?businessId=1&type=RESTOCK`

**Respuesta ilustrativa — `200 OK`:**

```json
[
  {
    "id": 8,
    "businessId": 1,
    "productId": 10,
    "lotId": null,
    "type": "RESTOCK",
    "message": "Evaluar reposición del producto",
    "generatedAt": "2026-11-29T16:00:00Z",
    "dismissed": false,
    "createdAt": "2026-11-29T16:00:00Z",
    "updatedAt": "2026-11-29T16:00:00Z"
  }
]
```

El endpoint permite consultar recomendaciones asociadas al inventario y aplicar filtros por negocio y tipo.

---

**Ejemplo 4. TS12 — Registro de ofertas estratégicas**

**Solicitud:** `POST /api/v1/offers`

```json
{
  "businessId": 1,
  "productId": 10,
  "title": "Descuento por rotación",
  "discountPercentage": 10,
  "startDate": "2026-12-01",
  "endDate": "2026-12-10"
}
```

**Respuesta ilustrativa — `201 Created`:**

```json
{
  "id": 12,
  "businessId": 1,
  "productId": 10,
  "title": "Descuento por rotación",
  "discountPercentage": 10,
  "startDate": "2026-12-01",
  "endDate": "2026-12-10",
  "active": true,
  "createdAt": "2026-11-29T17:00:00Z",
  "updatedAt": "2026-11-29T17:00:00Z"
}
```

El servicio registra una oferta para un producto del negocio, verificando los datos comerciales y la vigencia del descuento.

---

**Ejemplo 5. TS14 — Consulta paginada de usuarios**

**Solicitud:** `GET /api/v1/iam/users?page=0&size=20`

**Respuesta ilustrativa — `200 OK`:**

```json
{
  "items": [],
  "page": 0,
  "size": 20,
  "hasNext": false
}
```

El servicio permite consultar usuarios del negocio autenticado mediante paginación. La respuesta puede estar vacía cuando no existen registros en la página solicitada.

---

**Ejemplo 6. TS15 — Inicio de sesión con credenciales**

**Solicitud:** `POST /api/v1/auth/login`

```json
{
  "email": "empleado@example.com",
  "password": "[CONTRASEÑA_DE_PRUEBA]"
}
```

**Respuesta ilustrativa — `200 OK`:**

```json
{
  "accessToken": "[TOKEN_OCULTO]",
  "tokenType": "Bearer",
  "expiresIn": 3600
}
```

El servicio valida las credenciales y, cuando son correctas, devuelve un token JWT. El tiempo de expiración es configurado por el Backend; el valor mostrado es únicamente ilustrativo.

---

**Ejemplo 7. TS15 — Consulta de la identidad autenticada**

**Solicitud:** `GET /api/v1/auth/me`

Encabezado requerido: `Authorization: Bearer [TOKEN_DE_PRUEBA]`

**Respuesta ilustrativa — `200 OK`:**

```json
{
  "userId": 3,
  "businessId": 1,
  "role": "EMPLOYEE"
}
```

La operación permite identificar al usuario y al negocio asociados a la sesión autenticada, sin devolver la contraseña.

---

**Códigos HTTP utilizados por los servicios REST**

| **Código HTTP** | **Descripción** |
|---|---|
| `200 OK` | Consulta, actualización o generación procesada correctamente. |
| `201 Created` | Registro exitoso de un recurso nuevo, como una oferta o un empleado. |
| `400 Bad Request` | La solicitud contiene datos inválidos o no cumple una regla de validación. |
| `401 Unauthorized` | Falta autenticación o el token presentado no es válido. |
| `403 Forbidden` | El usuario autenticado no cuenta con autorización para la operación. |
| `404 Not Found` | El recurso solicitado no fue encontrado. |

Los códigos exactos de error y los casos de negocio deben confirmarse mediante solicitudes ejecutadas en Swagger UI y respuestas reales del servidor.

---

**Evidencias de documentación de servicios REST mediante Swagger UI**

La documentación interactiva permite revisar los métodos HTTP, las rutas, los parámetros, los esquemas de solicitud y las respuestas de los servicios correspondientes al Sprint 4.

![Documentación de alertas](Recursos/images/sprint4endpointsalertas.jpg)

*Documentación de los servicios de alertas y atención de alertas (TS10–TS11).*

![Documentación de auditoría](Recursos/images/sprint4endpointsauditoria.jpg)

*Documentación de los endpoints de consulta de auditoría (TS11).*

![Documentación de recomendaciones y ofertas](Recursos/images/sprint4endpointsestrategicos.jpg)

*Documentación de los servicios de recomendaciones y ofertas estratégicas (TS12).*

![Documentación de usuarios](Recursos/images/sprint4endpointsusuarios.jpg)

*Documentación de los servicios de gestión de usuarios (TS14).*

![Documentación de autenticación](Recursos/images/sprint4endpointsautenticacion.jpg)

*Documentación de los servicios de autenticación mediante JWT (TS15).*

---

**Documentación y repositorio del Backend**

**Swagger UI local:** `http://localhost:8091/swagger-ui/index.html`

**OpenAPI JSON local:** `http://localhost:8091/v3/api-docs`

**Repositorio:** https://github.com/Bleim-154/bodego-platform-backend

**Documentación desplegada:** https://bodego-platform-backend.onrender.com/swagger-ui/index.html?utm_source

La documentación reúne las operaciones REST disponibles en la versión revisada del Backend. Se mantienen como pendientes los servicios de reportes e indicadores (TS13) y las operaciones de cambio y recuperación de contraseñas previstas en TS16, que no cuentan con endpoints independientes en el código analizado.

Las evidencias presentadas permiten identificar los servicios disponibles y facilitan la comprensión de sus contratos, complementando la validación y evaluación de BodeGo durante el Sprint 4.

---

#### 5.2.4.7. Software Deployment Evidence for Sprint Review

Durante el Sprint 4 se continuó con la revisión y consolidación de la infraestructura utilizada para el Backend de BodeGo, desarrollado con Java y Spring Boot. Para esta etapa se tomó como referencia la configuración realizada durante el Sprint 3 mediante Render y PostgreSQL, con el propósito de verificar las condiciones necesarias para el funcionamiento de los servicios REST de la plataforma.

Debido a que el Sprint 4 se concentró en el Backend, las evidencias de configuración y despliegue anteriores se reutilizan como referencia de la infraestructura existente. Asimismo, se contempla la verificación de los servicios correspondientes a esta etapa mediante Swagger UI.

A continuación, se presentan los pasos y las evidencias relacionadas con el despliegue del Backend de BodeGo.

**Paso 1. Verificación de la base de datos PostgreSQL**

Se tomó como referencia la base de datos PostgreSQL configurada en Render durante el Sprint 3. Esta base de datos permite almacenar la información utilizada por los diferentes módulos del Backend, incluyendo los registros de inventario, monitoreo y gestión de usuarios.

![Configuración de PostgreSQL en Render](Recursos/images/deployOP1.jpg)

*Configuración de la base de datos PostgreSQL en Render.*

**Paso 2. Revisión de la configuración del servicio Backend en Render**

Se tomó como referencia el servicio web `bodego-platform-backend`, configurado previamente en Render. Esta configuración permite alojar la API REST de BodeGo y proporciona el entorno necesario para ejecutar la aplicación desarrollada con Spring Boot.

![Configuración del Backend en Render](Recursos/images/deployOP2.jpg)

*Configuración general del servicio Backend de BodeGo en Render.*

**Paso 3. Verificación del repositorio y la configuración de Docker**

El Backend de BodeGo se encuentra alojado en el repositorio `Bleim-154/bodego-platform-backend`, utilizando la rama `master`.

La configuración de Docker permite construir y ejecutar la aplicación en Render mediante el archivo `Dockerfile`, manteniendo el proceso de despliegue utilizado durante el Sprint anterior.

![Configuración del repositorio y Docker](Recursos/images/deployOP3.jpg)

*Vinculación del repositorio de GitHub y configuración de Docker para el Backend.*

**Paso 4. Revisión de las variables de entorno**

Se revisó la configuración de las variables de entorno necesarias para ejecutar el Backend, incluyendo los parámetros de conexión con PostgreSQL, la configuración de CORS y los valores relacionados con la autenticación JWT.

Estas variables permiten administrar la configuración del sistema sin incorporar credenciales y otros datos sensibles directamente en el código fuente.

![Variables de entorno del Backend](Recursos/images/deployOP4.jpg)

*Variables de entorno configuradas para el Backend de BodeGo en Render.*

**Paso 5. Revisión del proceso de despliegue del Backend**

Se tomó como referencia el proceso de despliegue documentado durante el Sprint 3. La captura permite observar los registros generados durante la ejecución del Backend en Render y el inicio de los componentes de Spring Boot.

Esta evidencia corresponde al despliegue anterior y permite documentar el procedimiento empleado para publicar el servicio.

![Registros de despliegue del Backend](Recursos/images/deployOP5.jpg)

*Registros de ejecución durante el despliegue del Backend en Render.*

**Paso 6. Verificación del estado del Backend**

Como antecedente, se presenta la evidencia del estado **Deploy succeeded / Live** obtenido durante el despliegue del Sprint 3.

Esta captura demuestra que el Backend fue publicado correctamente en aquella etapa. Para comprobar la disponibilidad de la versión final, se contempla revisar nuevamente su estado en Render y verificar las respuestas de los servicios de salud del Backend.

![Estado del Backend desplegado](Recursos/images/deployOP6.jpg)

*Confirmación del despliegue exitoso del Backend de BodeGo en Render.*

**Paso 7. Verificación de los servicios REST mediante Swagger UI**

Finalmente, se contempla la verificación de los servicios REST correspondientes al Sprint 4 mediante Swagger UI.

Esta herramienta permite visualizar y ejecutar las operaciones disponibles en los módulos de alertas, auditoría, recomendaciones, ofertas estratégicas, gestión de usuarios y autenticación.

![Verificacion de los Servicios REST](Recursos/images/deployOP7.jpg)

*Verificación de los servicios REST del Sprint 4 mediante Swagger UI.*

---

**Resultado de la revisión del despliegue**

Las evidencias presentadas permiten identificar la infraestructura previamente configurada para el Backend de BodeGo, incluyendo PostgreSQL, Render, Docker y las variables de entorno necesarias para su funcionamiento.

Las capturas reutilizadas corresponden al Sprint 3 y documentan la configuración y el despliegue anterior. Para verificar la versión final del Sprint 4, estas evidencias deberán complementarse con capturas actualizadas del estado del servicio y de la ejecución de los endpoints REST.

**Repositorio del Backend:** https://github.com/Bleim-154/bodego-platform-backend

**Documentación Swagger UI:** https://bodego-platform-backend.onrender.com/swagger-ui/index.html?utm_source=chatgpt.com

**Credenciales:** correo: shupapisteam@gmail.com / contraseña: HolaMundo123+

De esta manera, las evidencias de despliegue complementan las actividades de desarrollo, ejecución y documentación de los servicios REST realizadas durante la etapa final de BodeGo.

---

#### 5.2.4.8. Team Collaboration Insights during Sprint

Durante el Sprint 4, los integrantes del equipo de BodeGo continuaron colaborando en la revisión y consolidación de los servicios REST del Backend, desarrollado con Java y Spring Boot. Las actividades se organizaron de acuerdo con las responsabilidades establecidas en el Sprint Planning y se gestionaron mediante el repositorio de GitHub del proyecto.

Para evidenciar el trabajo colaborativo, se presentan las vistas de Insights, Contributors y Commits del repositorio Backend. Estas evidencias permiten identificar la participación de los integrantes y dar seguimiento a los cambios realizados en la plataforma.

**Colaboración en el Backend**

Durante el Sprint 4, el trabajo se centró en las funcionalidades de monitoreo, alertas, auditoría, recomendaciones y ofertas estratégicas, gestión de usuarios, autenticación y seguridad. Las actividades contribuyeron a la consolidación de la API REST de BodeGo y a la revisión de su funcionamiento.

Insights

![Estructura / Back Insight](Recursos/images/insightsBack.jpg)

Contributors

![Estructura / Back Contributors](Recursos/images/contributorsBack.jpg)

Commits

![Estructura / Back Commits](Recursos/images/commitsBack.jpg)

**Repositorio del Backend:** https://github.com/Bleim-154/bodego-platform-backend

---

## 5.3. Validation Interviews

### 5.3.1. Diseño de Entrevistas

#### Preguntas para el Segmento 1: Administradores o Dueños de Minimarkets

**Datos del entrevistado**

1. ¿Cuál es tu nombre completo?
2. ¿Qué edad tienes y en qué distrito resides?
3. ¿Cuál es tu función dentro del minimarket o negocio?

**Validación de la Landing Page**

1. Después de revisar la Landing Page, ¿qué entiendes que ofrece BodeGo y cuál crees que es su propósito?
2. ¿Qué beneficios o funcionalidades presentadas consideras más útiles para administrar tu negocio?

**Validación del Frontend**

3. **Dashboard:** Al observar los indicadores del panel principal, ¿qué tan fácil te resulta identificar el estado general del inventario?
4. **Productos y categorías:** Al buscar y revisar un producto, ¿qué tan sencillo te resulta encontrar su información y comprender cómo está organizado el catálogo?
5. **Lotes:** Al consultar los lotes de un producto, ¿qué tan clara te parece la información sobre cantidades y fechas de vencimiento?
6. **Alertas:** Al revisar las alertas de inventario, ¿puedes identificar fácilmente qué productos necesitan atención y por qué?
7. **Auditoría:** Al explorar los registros de auditoría, ¿consideras que la información presentada te permitiría realizar un seguimiento de las operaciones del negocio?
8. **Recomendaciones y ofertas:** Después de explorar estas secciones, ¿qué tan claras te resultan las opciones para consultar recomendaciones y crear ofertas para determinados productos?
9. **Gestión de negocios:** Al revisar las opciones para administrar la información del negocio, ¿qué tan fácil te resulta comprender las acciones disponibles?
10. **Evaluación general:** Después de utilizar BodeGo, ¿qué funcionalidad consideras más útil para administrar tu minimarket y qué mejorarías de la aplicación?

#### Preguntas para el Segmento 2: Empleados de Minimarkets

**Datos del entrevistado**

1. ¿Cuál es tu nombre completo?
2. ¿Qué edad tienes y en qué distrito resides?
3. ¿Cuál es tu función dentro del minimarket o negocio?

**Validación de la Landing Page**

1. Después de revisar la Landing Page, ¿qué entiendes que permite hacer BodeGo dentro de un minimarket?
2. ¿Qué funcionalidad presentada en la página consideras que podría facilitar más tus actividades diarias?

**Validación del Frontend**

3. **Navegación:** Al ingresar a la aplicación, ¿qué tan sencillo te resulta encontrar las diferentes secciones y comprender para qué sirven?
4. **Consulta de productos:** Al buscar un producto específico, ¿qué tan fácil te resulta encontrarlo y revisar su información?
5. **Lotes:** Al consultar los lotes de un producto, ¿puedes identificar claramente las cantidades disponibles y las fechas de vencimiento?
6. **Movimientos de inventario:** Al explorar el registro de entradas y salidas, ¿qué tan sencillo te resulta comprender el proceso para registrar un movimiento?
7. **Conteos físicos:** Al realizar un conteo físico de ejemplo, ¿qué tan claras te resultan las cantidades que debes ingresar y la información que muestra el sistema?
8. **Ajustes y solicitudes de corrección:** Al explorar estas opciones, ¿comprendes cuándo utilizarías una solicitud de corrección y qué información deberías proporcionar?
9. **Mermas:** Al intentar registrar una merma, ¿qué tan sencillo te resulta identificar el producto, indicar la cantidad y seleccionar el motivo de la pérdida?
10. **Evaluación general:** Después de utilizar BodeGo, ¿qué actividad te pareció más sencilla, cuál te generó dificultades y qué mejorarías para facilitar tu trabajo diario?

### 5.3.2. Registro de Entrevistas

#### Segmento Administradores

| |
|---|
| ![Entrevista de validación a Ian Figueroa](Recursos/images/ianvalidation.png) |
| **Nombres y apellidos:** Ian figueroa <br> **Edad:** 21 años <br> **Distrito:** Pueblo libre <br><br> **Resumen de la entrevista:** <br><br> El entrevistado, administrador de un minimarket, participó en la validación de la Landing Page y el Frontend de BodeGo. Consideró que ambas interfaces presentan un diseño agradable, organizado y fácil de comprender. Destacó especialmente la gestión de productos, el control de lotes y las alertas de vencimiento, ya que estas funcionalidades permitirían mantener el inventario ordenado y prevenir pérdidas. <br><br> Durante la exploración del Frontend, señaló que la navegación es sencilla y que la información de productos y lotes resulta clara. Sin embargo, presentó algunas dificultades iniciales para comprender los movimientos de inventario y los conteos físicos. Como mejoras, sugirió incorporar explicaciones breves en ciertas opciones, hacer más visible el botón de acceso a la aplicación y mostrar las alertas importantes directamente en el Dashboard. En general, expresó una opinión favorable de BodeGo y consideró que sería útil para administrar un minimarket. <br><br> **URL:** https://drive.google.com/file/d/1QDDfA513IN4V9-ISeddfb7UXCcF5LJZo/view?usp=sharing |

| |
|---|
| ![Entrevista de validación a Silvia Bravo](Recursos/images/silviavalidation.png) |
| **Nombres y apellidos:** Silvia Bravo <br> **Edad:** 49 años <br> **Distrito:** Independencia <br><br> **Resumen de la entrevista:** <br><br> Silvia Bravo, administradora de un minimarket, participó en la validación de la Landing Page y el Frontend de BodeGo. Comprendió que la plataforma permite administrar productos y analizar información del negocio. Destacó especialmente las alertas de vencimiento, ya que considera importante identificar los productos próximos a vencer para evitar pérdidas económicas. <br><br> Durante la exploración del Frontend, señaló que el Dashboard, los productos, categorías y lotes presentan información clara y ordenada, facilitando la identificación de cantidades y fechas de vencimiento. También consideró útiles las alertas de inventario para reconocer problemas de stock y encontró comprensible el proceso de creación de ofertas. Finalmente, expresó satisfacción con la aplicación y no propuso mejoras adicionales durante la entrevista. <br><br> **URL:** https://drive.google.com/file/d/1PbotiWeN0J_HhGiSwgg5suCbzT8MPkfL/view?usp=sharing |

#### Segmento Empleados

| |
|---|
| ![Entrevista de validación a Andres Marzano](Recursos/images/andrevalidation.png) |
| **Nombres y apellidos:** Andres Marzano <br> **Edad:** 20 años <br> **Distrito:** San Juan de Lurigancho <br><br> **Resumen de la entrevista:** <br><br> Andrés Marzano, empleado de un minimarket, participó en la validación de la Landing Page y el Frontend de BodeGo. Consideró que la plataforma permite organizar y controlar el inventario de manera sencilla, destacando especialmente la consulta de productos, el control de lotes y las fechas de vencimiento, ya que estas funcionalidades facilitarían las actividades diarias y ayudarían a prevenir pérdidas. <br><br> Durante la exploración del Frontend, señaló que la navegación es intuitiva y que los módulos de productos, movimientos de inventario, conteos físicos y mermas presentan procesos claros y ordenados. Sin embargo, mencionó que inicialmente necesitó explorar con mayor detenimiento la sección de ajustes y solicitudes de corrección. Como mejora, sugirió incorporar pequeñas indicaciones para orientar a los usuarios nuevos. En general, consideró que BodeGo es una aplicación organizada, fácil de utilizar y útil para mejorar el control del inventario. <br><br> **URL:** https://drive.google.com/file/d/1kbf-Qn4dSuX-iFd8flkezSBHotO6Bovf/view?usp=sharing |

| |
|---|
| ![Entrevista de validación a Joseph](Recursos/images/josephvalidation.png) |
| **Nombres y apellidos:** Joseph <br> **Edad:** 23 años <br> **Distrito:** Puente Piedra <br><br> **Resumen de la entrevista:** <br><br> Joseph, empleado de un minimarket, participó en la validación de la Landing Page y el Frontend de BodeGo. Consideró que la plataforma es fácil de utilizar y destacó la organización del menú, la consulta de productos y lotes, el registro de movimientos y las mermas. Valoró especialmente la posibilidad de controlar las cantidades disponibles y las fechas de vencimiento. <br><br> Sin embargo, mencionó algunas dificultades iniciales para comprender los conteos físicos, ajustes y solicitudes de corrección. Como mejoras, sugirió incorporar un buscador de productos, resaltar con colores los lotes próximos a vencer y agregar explicaciones breves en algunas funcionalidades. En general, consideró que BodeGo ayudaría a ahorrar tiempo, organizar el inventario y mejorar el control de la mercadería. <br><br> **URL:** https://drive.google.com/file/d/15XCPZ9IbjHR71gtagHLYNYeGB1Hx49IP/view?usp=sharing |

| |
|---|
| ![Entrevista de validación a Pablo Moreno](Recursos/images/pablovalidation.jpg) |
| **Nombres y apellidos:** Pablo Moreno <br> **Edad:** 20 años <br> **Distrito:** Callao <br><br> **Resumen de la entrevista:** <br><br> Pablo Moreno, trabajador de un minimarket, participó en la evaluación de la Landing Page y el Frontend de BodeGo. Durante la validación, señaló que la plataforma presenta una interfaz clara y organizada, lo que facilita el acceso a sus diferentes funcionalidades. Destacó principalmente el registro de entradas y salidas de mercadería, la consulta del stock y el control de lotes, ya que estas herramientas permitirían agilizar tareas que actualmente realiza de forma manual o mediante Excel. Asimismo, consideró útil el registro de mermas para mantener un mejor control de los productos dañados o vencidos. <br><br> Por otro lado, indicó que al principio tuvo algunas dudas al utilizar los conteos físicos y las solicitudes de corrección, aunque logró comprender su funcionamiento después de explorarlos. Entre sus sugerencias, mencionó la incorporación de un buscador de productos, avisos más visibles sobre fechas de vencimiento y pequeñas instrucciones para orientar a los nuevos usuarios. Finalmente, expresó una opinión favorable sobre BodeGo, considerando que su implementación podría simplificar las actividades diarias, disminuir las diferencias de inventario y mejorar la organización de los productos dentro del minimarket. <br><br> **URL:** https://drive.google.com/file/d/1kbf-Qn4dSuX-iFd8flkezSBHotO6Bovf/view?usp=sharing |

### 5.3.3. Evaluaciones según heurísticas

**BodeGo - Landing Page y Aplicación Web**

La evaluación se realizó tomando como referencia las entrevistas de validación de los segmentos Administradores y Empleados de minimarkets, considerando las opiniones de Ian Figueroa, Silvia Bravo, Andrés Marzano y Joseph.

#### TAREAS A EVALUAR

El alcance de esta evaluación incluye la revisión de la usabilidad de las siguientes tareas:

1. Explorar la Landing Page y comprender la propuesta de valor de BodeGo.
2. Navegar por el Dashboard y consultar los indicadores del inventario.
3. Buscar productos y revisar sus categorías.
4. Consultar lotes y fechas de vencimiento.
5. Revisar alertas y movimientos de inventario.
6. Realizar conteos físicos y gestionar solicitudes de corrección.
7. Registrar mermas.
8. Explorar recomendaciones y ofertas.

#### ESCALA DE SEVERIDAD

Los problemas identificados se clasifican utilizando la siguiente escala:

| Nivel | Descripción                                                                                                         |
| ----- | ------------------------------------------------------------------------------------------------------------------- |
| **1** | **Problema superficial:** No impide utilizar la aplicación y puede resolverse fácilmente.                           |
| **2** | **Problema menor:** Puede generar pequeñas dificultades de uso, pero permite continuar con las actividades.         |
| **3** | **Problema mayor:** Dificulta considerablemente completar una tarea y requiere una corrección prioritaria.          |
| **4** | **Problema muy grave:** Impide continuar utilizando una funcionalidad importante y requiere una corrección urgente. |

#### TABLA RESUMEN

| # | Problema                                                                                                      | Escala de severidad | Heurística / Principio violado     |
| - | ------------------------------------------------------------------------------------------------------------- | :-----------------: | ---------------------------------- |
| 1 | Algunas opciones de conteos físicos, ajustes y solicitudes de corrección requieren mayor orientación inicial. |          2          | Ayuda y documentación              |
| 2 | Las alertas importantes podrían destacarse mejor en el Dashboard.                                             |          2          | Visibilidad del estado del sistema |
| 3 | Los lotes próximos a vencer podrían identificarse más rápidamente mediante indicadores visuales.              |          1          | Reconocimiento antes que recuerdo  |
| 4 | El botón para ingresar a la aplicación desde la Landing Page podría ser más visible.                          |          1          | Reconocimiento antes que recuerdo  |

#### DESCRIPCIÓN DE PROBLEMAS

**PROBLEMA #1: Orientación inicial en conteos físicos y solicitudes de corrección**

**Severidad:** 2
**Heurística relacionada:** Ayuda y documentación.

**Problema:**

Durante las entrevistas, algunos participantes señalaron que inicialmente necesitaron explorar las opciones de conteos físicos, ajustes y solicitudes de corrección para comprender sus diferencias. Sin embargo, después de revisar las funcionalidades, lograron entender su propósito y continuar utilizando la plataforma.

**Recomendación:**

Incorporar pequeñas descripciones o mensajes de ayuda que expliquen cuándo utilizar cada funcionalidad, facilitando el aprendizaje de los usuarios nuevos.

**Captura de pantalla:**
<p align="center">
  <img src="Recursos/images/heuristica1.jpg" alt="Evidencia de conteos físicos y solicitudes de corrección" width="650">
</p>

---

**PROBLEMA #2: Visibilidad de alertas importantes en el Dashboard**

**Severidad:** 2
**Heurística relacionada:** Visibilidad del estado del sistema.

**Problema:**

Ian Figueroa sugirió que las alertas más importantes, como los productos con stock bajo o próximos a vencer, tengan mayor presencia en el Dashboard. Esto permitiría identificar rápidamente las situaciones que requieren atención.

**Recomendación:**

Destacar las alertas prioritarias mediante indicadores visuales o tarjetas informativas dentro del panel principal, facilitando su identificación.

**Captura de pantalla:**
<p align="center">
  <img src="Recursos/images/heuristica2.jpg" alt="Evidencia de conteos físicos y solicitudes de corrección" width="650">
</p>

---

**PROBLEMA #3: Identificación visual de lotes próximos a vencer**

**Severidad:** 1
**Heurística relacionada:** Reconocimiento antes que recuerdo.

**Problema:**

Joseph consideró que la información de los lotes es clara y fácil de comprender. No obstante, recomendó resaltar los lotes próximos a vencer para identificarlos más rápidamente, sin tener que revisar individualmente todas las fechas.

**Recomendación:**

Incorporar etiquetas o indicadores de color acompañados de texto que permitan diferenciar los lotes vigentes, próximos a vencer y vencidos.

**Captura de pantalla:**
<p align="center">
  <img src="Recursos/images/heuristica3.jpg" alt="Evidencia de conteos físicos y solicitudes de corrección" width="650">
</p>

---

**PROBLEMA #4: Visibilidad del acceso a la aplicación desde la Landing Page**

**Severidad:** 1
**Heurística relacionada:** Reconocimiento antes que recuerdo.

**Problema:**

Ian Figueroa destacó que la Landing Page presenta información organizada y un diseño agradable. Como oportunidad de mejora, comentó que el botón para ingresar a BodeGo podría ser más visible para los usuarios que visitan la página por primera vez.

**Recomendación:**

Destacar el botón **«Ingresar a BodeGo»** en una ubicación visible de la Landing Page, facilitando el acceso directo a la aplicación.

**Captura de pantalla:**
<p align="center">
  <img src="Recursos/images/heuristica4.jpg" alt="Evidencia de conteos físicos y solicitudes de corrección" width="650">
</p>

#### CONCLUSIONES DE LA EVALUACIÓN HEURÍSTICA

Las entrevistas de validación reflejaron una percepción positiva sobre la usabilidad de BodeGo. Los participantes destacaron la organización de la información, la facilidad de navegación y la utilidad de las funcionalidades relacionadas con productos, lotes, inventario y alertas de vencimiento.

Se identificaron únicamente **cuatro oportunidades de mejora**, clasificadas con severidades 1 y 2, relacionadas principalmente con la orientación inicial y la visibilidad de información importante.

En general, los entrevistados consideraron que BodeGo es una plataforma comprensible y útil para mejorar la gestión de inventarios en minimarkets. Las recomendaciones recopiladas permitirán perfeccionar la experiencia de usuario sin requerir cambios significativos en la estructura general de la aplicación.


## 5.4. Video About-the-Product

En esta sección se presenta el video de BodeGo, en el cual se comunica la problemática que aborda la plataforma, su propuesta de valor y las principales funcionalidades destinadas a mejorar la gestión de inventarios y las operaciones de los minimarkets.

**Video About-the-Product:** https://youtu.be/VCTRhL0PRmo

# Conclusiones

### Conclusiones de los Sprints

**Sprint 1:**

Durante el Sprint 1 se desarrolló la primera versión de la Landing Page de BodeGo, permitiendo presentar la propuesta de valor, los beneficios y las principales funcionalidades de la plataforma. Este avance permitió establecer la identidad visual del producto y proporcionar un medio de contacto para los potenciales usuarios. Asimismo, el equipo fortaleció sus capacidades de organización y colaboración mediante la distribución de responsabilidades y el seguimiento de las actividades planificadas.

**Sprint 2:**

Durante el Sprint 2 se avanzó en el desarrollo del Frontend Web de BodeGo utilizando Angular, implementando interfaces orientadas a la gestión de productos, categorías y operaciones de inventario. Se priorizó la organización de los módulos, la navegación entre las diferentes secciones y la experiencia de usuario. Este sprint permitió transformar los diseños iniciales en interfaces interactivas, estableciendo las bases necesarias para su posterior integración con los servicios del Backend.

**Sprint 3:**

Durante el Sprint 3 se avanzó en la implementación de los servicios REST del Backend utilizando Java y Spring Boot, desarrollando funcionalidades relacionadas con productos, categorías, lotes, movimientos de inventario, mermas, conteos físicos y solicitudes de corrección. Asimismo, se incorporaron mejoras en la Landing Page y el Frontend Web, complementadas con la documentación de endpoints mediante Swagger UI. Los avances permitieron fortalecer la arquitectura de la solución y continuar con la integración de sus componentes, además de mejorar la coordinación del equipo y la trazabilidad de las actividades realizadas.

**Sprint 4:**

Durante el Sprint 4 se continuó con la consolidación del Backend de BodeGo, utilizando Java y Spring Boot para fortalecer los servicios REST relacionados con alertas de inventario, auditoría, recomendaciones y ofertas estratégicas, gestión de usuarios y autenticación mediante JWT. Asimismo, se reforzó la documentación técnica de la API utilizando Swagger UI y se revisaron las configuraciones de seguridad, integración y despliegue mediante Render y PostgreSQL. Esta etapa permitió consolidar los componentes principales de la plataforma, organizar las evidencias de funcionamiento y fortalecer las capacidades del equipo en el desarrollo de servicios Backend, la comunicación técnica y el trabajo colaborativo.

**Conclusión general**

A lo largo de los cuatro sprints, el equipo desarrolló BodeGo como una solución tecnológica orientada a mejorar la gestión de inventarios de bodegas y minimarkets. El proyecto evolucionó desde la presentación de su propuesta de valor mediante una Landing Page hasta la construcción de una aplicación web con Angular y una API REST desarrollada con Java y Spring Boot.

La aplicación de metodologías ágiles, el uso de GitHub para el control de versiones y la documentación de servicios mediante Swagger UI contribuyeron a organizar el desarrollo y mantener la trazabilidad de los avances. Asimismo, el trabajo colaborativo permitió fortalecer las competencias del equipo en análisis de requisitos, diseño de interfaces, arquitectura de software, implementación de servicios REST y documentación técnica.

En conjunto, BodeGo representa la aplicación práctica de los conocimientos adquiridos durante el curso de Desarrollo de Aplicaciones Open Source, integrando herramientas y tecnologías modernas para construir una plataforma orientada a facilitar el control de productos, lotes y operaciones de inventario en pequeños negocios.

---

# Video About-the-Team

En esta sección se presenta el video **About-the-Team de BodeGo**, en el cual los integrantes del equipo comparten sus experiencias durante el desarrollo del proyecto, describiendo las actividades realizadas, las responsabilidades asumidas y los principales desafíos enfrentados a lo largo de los sprints. Asimismo, se destacan los logros alcanzados, el trabajo colaborativo y las competencias desarrolladas durante la implementación de la plataforma.

**Video About-the-Team:** [Agregar enlace de YouTube](https://youtu.be/cPALUICdu7U)

---

# Bibliografía

Angular. (s. f.). *What is Angular?* Angular Documentation. https://angular.dev/overview

Brown, S. (s. f.). *The C4 model for visualising software architecture*. https://c4model.com/

ESIC Business & Marketing School. (2023, mayo). *HTML5: qué es, características y cómo funciona*. ESIC. https://www.esic.edu/rethink/tecnologia/html5-que-es-caracteristicas-y-como-funciona-c

Evans, E. (2003). *Domain-driven design: Tackling complexity in the heart of software*. Addison-Wesley Professional. https://www.oreilly.com/library/view/domain-driven-design-tackling/0321125215/

GitHub. (s. f.). *About pull requests*. GitHub Docs. https://docs.github.com/en/pull-requests/get-started/about-pull-requests

Gothelf, J., & Seiden, J. (2021). *Lean UX: Designing great products with agile teams* (3.ª ed.). O'Reilly Media. https://www.oreilly.com/library/view/lean-ux-3rd/9781098116293/

JetBrains. (s. f.). *IntelliJ IDEA*. https://www.jetbrains.com/es-es/idea/download/

MDN Web Docs. (s. f.-a). *CSS*. Mozilla. https://developer.mozilla.org/es/docs/Web/CSS

MDN Web Docs. (s. f.-b). *JavaScript*. Mozilla. https://developer.mozilla.org/es/docs/Web/JavaScript

Microsoft. (s. f.). *TypeScript documentation*. https://www.typescriptlang.org/docs/

OpenAPI Initiative. (2025, 19 de septiembre). *OpenAPI Specification* (versión 3.1.2). https://spec.openapis.org/oas/v3.1

PostgreSQL Global Development Group. (s. f.). *PostgreSQL documentation*. https://www.postgresql.org/docs/

Schwaber, K., & Sutherland, J. (2020). *The Scrum Guide: The definitive guide to Scrum: The rules of the game*. https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-US.pdf

Spring. (s. f.). *Spring Boot reference documentation*. https://docs.spring.io/spring-boot/reference/

Universidad Peruana de Ciencias Aplicadas. (2026). *Enunciado del trabajo final: Desarrollo de Aplicaciones Open Source (1ASI0729), ciclo académico 2026-20* (versión 1.0) [Documento académico del curso].

---

# Anexos

## Anexo A. Videos de exposiciones

- **Video About-the-Product:** https://youtu.be/VCTRhL0PRmo
- **Video About-the-Team:** https://youtu.be/cPALUICdu7U

## Anexo B. Videos de entrevistas

### Entrevistas al segmento de Administradores

- **Entrevista 1 - Lucía, administradora de minimarket:** https://drive.google.com/file/d/1-8vfUZq2TVlsaK8B5TCyhvH-dXwfndUl/view?usp=drive_link
- **Entrevista 2 - Jimmy Ruiz, administrador de minimarket:** https://drive.google.com/file/d/1eAsgHwrdiH4P3uMjAwPBXgNagRQ5b_eY/view?usp=drive_link
- **Entrevista 3 - Silvia Bravo, administradora de minimarket:** https://drive.google.com/file/d/1pg_DvKHgaqZ3YP34jLtGyl6jV7oni1yI/view?usp=drive_link

### Entrevistas al segmento de Empleados

- **Entrevista 4 - Joseph, empleado de minimarket:** https://drive.google.com/file/d/1TD5vcQrjeOiQnoPlT7bziEpWkTBYGCBs/view?usp=drive_link
- **Entrevista 5 - Andrés Marzano, empleado de minimarket:** https://drive.google.com/file/d/1BCO2lHzXeeZyN7DED3hQVZv_ULh0Zdx2/view?usp=drive_link
- **Entrevista 6 - Pablo Moreno, empleado de minimarket:** https://drive.google.com/file/d/1_V2W7VMWYRneIBc2ZAb0kEKlw-TLDnwO/view?usp=drive_link

## Anexo D. Materiales de ideación y diseño

- **Big Picture EventStorming y Design-Level EventStorming:** https://miro.com/app/board/uXjVHm55KfI=/
- **Proyecto de diseño UX/UI de BodeGo en Figma:** https://www.figma.com/design/lkkyQ42TCu70ZypY4hiuMi/Figma-Proxy?node-id=4-2&t=ZKhGhyVBP4tT2C8g-1
- **Wireframes de la aplicación web:** https://www.figma.com/design/lkkyQ42TCu70ZypY4hiuMi/Figma-Proxy?node-id=4-2&t=ZKhGhyVBP4tT2C8g-1
- **Wireflow Diagrams de la aplicación web:** https://www.figma.com/design/lkkyQ42TCu70ZypY4hiuMi/Figma-Proxy?node-id=9-8766&t=ZKhGhyVBP4tT2C8g-1
- **Mock-ups de la aplicación web:** https://www.figma.com/design/lkkyQ42TCu70ZypY4hiuMi/Figma-Proxy?node-id=4-2&t=ZKhGhyVBP4tT2C8g-1
- **Diseños de la Landing Page:** https://www.figma.com/design/lkkyQ42TCu70ZypY4hiuMi/Figma-Proxy?node-id=4-2&t=ZKhGhyVBP4tT2C8g-1
- **Prototipado y diseños de navegación de BodeGo:** https://www.figma.com/design/lkkyQ42TCu70ZypY4hiuMi/Figma-Proxy?node-id=4-2&t=ZKhGhyVBP4tT2C8g-1
- **Sprint Backlog distribuido desde Trello:** https://trello.com/invite/b/6aac64ebaf51e9bfb4c107de/ATTI7980c4d39c19509f8439a763ed2f3081F674FEDD/bodego

## Anexo E. Repositorios y despliegues

### Repositorios de GitHub

- **Repositorio del informe del proyecto:** https://github.com/SirEthan04/Proxy_Open_Source
- **Archivo principal Report.md:** https://github.com/SirEthan04/Proxy_Open_Source/blob/main/Report.md
- **Repositorio de la Landing Page:** https://github.com/SirEthan04/Proxy_Open_Source_LandingPage
- **Repositorio del Frontend:** https://github.com/SirEthan04/Proxy_Open_Source_Front-end
- **Repositorio del Backend:** https://github.com/Bleim-154/bodego-platform-backend
- **Historial de commits del Backend:** https://github.com/Bleim-154/bodego-platform-backend/commits/master/

### Despliegues de la aplicación

- **Despliegue de la Landing Page:** https://sirethan04.github.io/Proxy_Open_Source_LandingPage/
- **Despliegue del Frontend Web de BodeGo:** https://bodego-frontend.onrender.com/session
- **Despliegue público del Backend REST:** correo: shupapisteam@gmail.com contra: HolaMundo123+ Link del deploy: https://bodego-frontend.onrender.com/session
- **Documentación Swagger/OpenAPI del Backend:** https://bodego-platform-backend.onrender.com/swagger-ui/index.html?utm_source

### Gestión del proyecto

- **Tablero de Sprint Backlogs de BodeGo:** https://trello.com/invite/b/6aac64ebaf51e9bfb4c107de/ATTI7980c4d39c19509f8439a763ed2f3081F674FEDD/bodego
- **Evidencia del Sprint Backlog 1:** https://github.com/SirEthan04/Proxy_Open_Source/blob/main/Recursos/images/EvidenciaSprintBacklog%20N1.jpg

## Anexo F. Herramientas utilizadas

- **Discord**, para la comunicación y coordinación de actividades del equipo: https://discord.com/
- **Trello**, para la gestión de los Sprint Backlogs y seguimiento de tareas: https://trello.com/
- **Miro**, para la elaboración de Big Picture EventStorming y Design-Level EventStorming: https://miro.com/
- **Figma**, para wireframes, wireflows, mock-ups y prototipos de la aplicación: https://www.figma.com/
- **UXPressia**, para el desarrollo de User Personas y User Journey Maps: https://uxpressia.com/
- **Lucidchart**, para la elaboración de diagramas de arquitectura y diseño: https://lucid.co/es/lucidchart
- **GitHub**, para el control de versiones y la colaboración del equipo: https://github.com/
- **GitHub Desktop**, para la gestión local de repositorios y commits: https://github.com/apps/desktop?locale=es-419
- **GitHub Pages**, para el despliegue de la Landing Page: https://pages.github.com/
- **IntelliJ IDEA**, como entorno de desarrollo para aplicaciones Java y Spring Boot: https://www.jetbrains.com/es-es/idea/download/?section=windows

## Anexo G. Referencias bibliográficas con enlace

### Recursos técnicos referenciados en el informe

- **Documentación sobre HTML5:** https://www.esic.edu/rethink/tecnologia/html5-que-es-caracteristicas-y-como-funciona-c
- **Documentación de CSS - MDN Web Docs:** https://developer.mozilla.org/es/docs/Web/CSS
- **Documentación de JavaScript - MDN Web Docs:** https://developer.mozilla.org/es/docs/Web/JavaScript
- **Documentación y herramientas de IntelliJ IDEA:** https://www.jetbrains.com/es-es/idea/download/?section=windows
