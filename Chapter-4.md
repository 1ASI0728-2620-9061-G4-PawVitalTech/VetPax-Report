<div style="page-break-after: always;"></div>

# Capítulo IV: Strategic-Level Software Design

## **4.1. Strategic-Level Attribute-Driven Design**

En esta sección se aplica el enfoque de **Attribute-Driven Design (ADD)** para orientar el diseño arquitectónico de VetPax a partir de los requisitos funcionales, atributos de calidad y restricciones identificados previamente.

El proceso permite reconocer aquellos elementos que poseen mayor influencia sobre la arquitectura de la solución y utilizarlos posteriormente como Architectural Drivers. A partir de estos drivers se evaluarán alternativas de diseño y se establecerán decisiones arquitectónicas que permitan responder a las necesidades de los segmentos objetivo y a los objetivos del negocio.

El análisis considera principalmente las funcionalidades relacionadas con el seguimiento clínico, tratamientos, citas veterinarias, planes de alimentación y gestión de pacientes, junto con atributos de calidad como seguridad, disponibilidad, rendimiento, escalabilidad, mantenibilidad e interoperabilidad.

De esta manera, el diseño arquitectónico se desarrolla progresivamente a partir de las necesidades previamente identificadas, evitando establecer decisiones tecnológicas antes de analizar los factores que condicionan la arquitectura.


### **4.1.1. Design Purpose**

El propósito del proceso de diseño arquitectónico de VetPax es definir una solución capaz de soportar el seguimiento continuo de mascotas geriátricas o con enfermedades crónicas, facilitando la interacción entre propietarios y profesionales veterinarios durante los periodos comprendidos entre consultas.

La solución debe permitir gestionar información clínica histórica, tratamientos de medicación, planes de alimentación, citas veterinarias y actividades de seguimiento, manteniendo disponible la información relevante para los usuarios autorizados.

Desde la perspectiva de los propietarios, el diseño debe permitir consultar información relacionada con la salud de sus mascotas, mantener organizadas las actividades asociadas con tratamientos y controles, y recibir apoyo para dar continuidad a las indicaciones establecidas por los profesionales veterinarios.

Desde la perspectiva del segmento veterinario, la solución debe facilitar el registro y consulta de información clínica, la gestión de pacientes y citas, el seguimiento de la evolución de las mascotas y la comunicación de indicaciones relacionadas con tratamientos y alimentación.

Asimismo, el diseño debe responder a los atributos de calidad identificados para VetPax, especialmente aquellos relacionados con seguridad, disponibilidad, rendimiento, escalabilidad, mantenibilidad e interoperabilidad.

El propósito del proceso ADD consiste, por tanto, en transformar estas necesidades funcionales y de calidad en drivers arquitectónicos que orienten posteriormente la evaluación de alternativas y la toma de decisiones de diseño.


#### Uso de tecnologías emergentes y enfoques tecnológicos aplicados

Como parte del propósito de diseño de VetPax, se incorporan tecnologías que permiten atender necesidades transversales de seguridad y automatización sin trasladar responsabilidades técnicas al núcleo del dominio. Se destacan dos integraciones: **Keycloak**, como proveedor centralizado de identidad, y **n8n**, como plataforma de automatización low-code para la recopilación de retroalimentación posterior a las citas veterinarias. Su selección responde a las necesidades de los segmentos objetivo y a los atributos de calidad definidos mediante ADD.

**Keycloak — Gestión centralizada de identidad y acceso**

VetPax utiliza Keycloak como proveedor de identidad especializado en Identity and Access Management (IAM). Su incorporación permite centralizar la autenticación de los usuarios, la administración de credenciales, la emisión de tokens y la gestión de roles mediante estándares como OAuth 2.0 y OpenID Connect. Las aplicaciones web y móvil utilizan este mecanismo para acceder a los servicios protegidos del backend según el perfil del usuario: propietario (`owner`), veterinario (`veterinarian`) o administrador de clínica (`clinic_administrator`).

La selección de Keycloak evita desarrollar un mecanismo propio de autenticación y reduce el acoplamiento de las funcionalidades clínicas con la administración de credenciales. El backend conserva la responsabilidad de validar los tokens y aplicar las reglas de autorización del negocio. En particular, un veterinario autenticado puede acceder a la información de los pacientes autorizados de su clínica utilizando su propia identidad, sin iniciar sesión como propietario. El acceso clínico continúa condicionado a la pertenencia activa del profesional a la clínica y a la vinculación activa de esta con la mascota.

Esta integración se relaciona con AD01 y AD22, así como con QAS04, QAS05 y QAS12. También contribuye al propósito de mantenibilidad e interoperabilidad de AD07 y AD17 al separar el proveedor de identidad de las reglas de negocio. La aplicación de estándares abiertos facilita la integración con distintos clientes sin exigir que las entidades del dominio dependan directamente de Keycloak.

**n8n — Automatización low-code del cuestionario posterior a la cita veterinaria**

VetPax incorpora n8n en el proceso de recopilación de retroalimentación del propietario después de una cita veterinaria. Una vez finalizada la cita, el propietario dispone de un cuestionario asociado a su experiencia de atención. La incorporación de este flujo permite obtener información que contribuya a identificar oportunidades de mejora en el servicio y en la experiencia del usuario, complementando las funcionalidades de seguimiento clínico de VetPax.

n8n es una plataforma de automatización de workflows que permite conectar formularios, servicios y operaciones mediante una configuración visual y componentes reutilizables. Su elección frente al desarrollo de un mecanismo de encuestas completamente integrado en el backend responde a la posibilidad de gestionar y evolucionar el cuestionario de manera desacoplada, evitando introducir en los agregados clínicos responsabilidades relativas a la recopilación de opiniones.

**Flujo funcional de la automatización.** El proceso parte de la finalización de una cita registrada en Appointment Management. Una vez que la aplicación presenta la cita finalizada al propietario, se habilita el acceso al cuestionario gestionado mediante n8n. El propietario responde voluntariamente las preguntas y envía su retroalimentación, que constituye información de evaluación del servicio, independiente de los diagnósticos, prescripciones e indicadores clínicos de la mascota. El siguiente cuadro presenta el flujo funcional y las responsabilidades arquitectónicas asociadas.

| Etapa | Participante o componente | Responsabilidad |
|---|---|---|
| 1. Finalización de la cita | Appointment Management | Mantener el estado de la cita conforme a las reglas de negocio y a la confirmación del profesional autorizado. |
| 2. Presentación del cuestionario | Mobile Application / propietario | Ofrecer el acceso al cuestionario posterior a la cita al propietario correspondiente. |
| 3. Recopilación de retroalimentación | n8n | Gestionar el flujo del cuestionario y la recepción de las respuestas del propietario. |
| 4. Evaluación del servicio | Equipo responsable de VetPax | Utilizar la retroalimentación para identificar oportunidades de mejora, respetando la privacidad de los participantes. |

**Integración y límites arquitectónicos.** n8n actúa como un componente complementario de automatización y no como un nuevo bounded context. El agregado `Appointment` mantiene la propiedad del estado de la cita; Pet & Clinical Care conserva la propiedad de la información clínica; e IAM continúa gestionando la identidad y el acceso. Las respuestas del cuestionario no deben modificar el estado de las citas, los diagnósticos, los tratamientos ni los niveles de adherencia. Para preservar el desacoplamiento, cualquier intercambio adicional de información con el backend deberá realizarse mediante contratos explícitos, sin acceso directo de n8n a las tablas de los módulos.

La integración debe limitar el intercambio de información a los datos estrictamente necesarios para la encuesta y evitar transmitir credenciales, tokens de acceso, diagnósticos o información clínica innecesaria. La participación del propietario debe ser voluntaria. Una indisponibilidad del cuestionario no debe impedir la finalización de una cita ni alterar los registros clínicos previamente confirmados.

**Relación con los atributos de calidad del diseño**

| Atributo de calidad | Driver / escenario asociado | Contribución esperada y criterio de verificación |
|---|---|---|
| Seguridad | AD01, AD22 / QAS04, QAS05, QAS12 | Keycloak proporciona la identidad autenticada y VetPax comprueba los permisos de negocio. El cuestionario debe respetar el acceso autorizado y la minimización de datos. |
| Mantenibilidad y modificabilidad | AD07 / QAS07, QAS15 | La modificación de las preguntas o del workflow de n8n, sin cambiar el contrato funcional, debe poder realizarse con 0 cambios en los agregados y reglas de `VetPax.Domain`. |
| Interoperabilidad | AD17 / QAS08 | Keycloak se integra mediante estándares de identidad abiertos; los intercambios adicionales con n8n deben utilizar contratos de integración definidos. |
| Confiabilidad y aislamiento de fallos | AD18 / QAS09 | Una falla del flujo de retroalimentación debe generar 0 pérdidas o modificaciones de citas previamente persistidas. |

La incorporación del cuestionario mediante n8n corresponde a una funcionalidad de retroalimentación posterior a la atención, mientras que los criterios de verificación anteriores establecen objetivos arquitectónicos para su evaluación. El mecanismo complementa la arquitectura principal de siete bounded contexts y no sustituye la integración de calendario prevista en TS15 ni el procesamiento de recordatorios mediante Firebase Cloud Messaging. Su descripción amplía el alcance tecnológico del Design Purpose sin redefinir los límites de los diagramas del diseño estratégico.

**Referencias técnicas:** [Documentación oficial de n8n](https://docs.n8n.io/), [Keycloak — Server Administration Guide](https://www.keycloak.org/docs/latest/server_admin/), [Keycloak — Securing applications and services with OpenID Connect](https://www.keycloak.org/securing-apps/oidc-layers).

### **4.1.2. Attribute-Driven Design Inputs**

El proceso de Attribute-Driven Design utiliza como entrada aquellos requisitos que poseen mayor influencia sobre la estructura y comportamiento de la arquitectura de VetPax.

Los inputs considerados se organizan en tres categorías principales:

- **Primary Functionality:** Epics o User Stories que representan funcionalidades críticas del sistema y cuya implementación genera un impacto relevante sobre la arquitectura.
- **Quality Attribute Scenarios:** escenarios asociados con atributos de calidad que establecen condiciones medibles relacionadas con seguridad, disponibilidad, rendimiento, escalabilidad, mantenibilidad e interoperabilidad.
- **Constraints:** restricciones no negociables que condicionan las alternativas tecnológicas o de diseño disponibles para la solución.

Estos elementos se derivan de los requisitos especificados previamente y constituyen la base para identificar y priorizar los Architectural Drivers utilizados durante las siguientes etapas del proceso de diseño.


#### **4.1.2.1. Primary Functionality (Primary User Stories)**

Las Primary User Stories corresponden a las funcionalidades de VetPax que presentan mayor relevancia arquitectónica. La selección no incluye todas las historias definidas en el capítulo de Requirements Specification, sino únicamente aquellas cuya implementación condiciona de manera significativa la estructura del sistema, la persistencia de información, la comunicación entre componentes o la integración entre los productos digitales.

Se consideran principalmente las funcionalidades relacionadas con la gestión clínica, tratamientos, citas, alimentación, gestión de pacientes e identidad de usuarios.

| **Epic / User Story ID** | **Título** | **Descripción** | **Criterios de Aceptación** | **Relacionado con (Epic ID)** |
|---|---|---|---|---|
| **US01** | Registrar mascota | Como propietario de mascota, quiero registrar a mi mascota, para mantener organizada su información básica y facilitar su seguimiento. | **E01: Registro válido.** Dado que el propietario se encuentra autenticado y proporciona los datos obligatorios, cuando registra la mascota, entonces el sistema crea el perfil y lo asocia con su cuenta.<br><br>**E02: Datos incompletos.** Dado que faltan datos obligatorios, cuando intenta registrar la mascota, entonces el sistema rechaza la operación e informa los campos pendientes. | EP01 |
| **US02** | Consultar historial clínico | Como propietario de mascota, quiero consultar el historial clínico de mi mascota, para conocer su evolución y los tratamientos registrados. | **E01: Historial disponible.** Dado que existen registros clínicos, cuando el propietario consulta el historial, entonces el sistema presenta las atenciones ordenadas cronológicamente.<br><br>**E02: Acceso no autorizado.** Dado que el usuario no posee autorización sobre la mascota, cuando intenta consultar su historial, entonces el sistema deniega el acceso. | EP01 |
| **US03** | Registrar atención clínica | Como profesional veterinario, quiero registrar una atención clínica de una mascota, para mantener actualizada su evolución y tratamiento. | **E01: Registro válido.** Dado que el profesional se encuentra autorizado y proporciona la información clínica requerida, cuando registra la atención, entonces el sistema la incorpora al historial clínico.<br><br>**E02: Información incompleta.** Dado que faltan datos obligatorios, cuando intenta registrar la atención, entonces el sistema rechaza la operación. | EP01 |
| **US04** | Agendar cita veterinaria | Como propietario de mascota, quiero agendar una cita veterinaria para mi mascota, para asegurar la continuidad de sus controles. | **E01: Horario disponible.** Dado que existe disponibilidad, cuando el propietario selecciona mascota, fecha, hora y motivo, entonces el sistema registra la cita.<br><br>**E02: Conflicto de horario.** Dado que el horario solicitado ya se encuentra ocupado, cuando intenta confirmar la cita, entonces el sistema rechaza la reserva. | EP02 |
| **US17** | Registrar tratamiento de medicación | Como profesional veterinario, quiero registrar un tratamiento de medicación, para que el propietario disponga de indicaciones claras sobre medicamentos, dosis y horarios. | **E01: Tratamiento válido.** Dado que el profesional se encuentra autorizado y proporciona medicamento, dosis, frecuencia y duración, cuando registra el tratamiento, entonces el sistema lo asocia con la mascota.<br><br>**E02: Datos incompletos.** Dado que faltan datos obligatorios, cuando intenta registrar el tratamiento, entonces el sistema rechaza la operación. | EP03 |
| **US07** | Configurar recordatorios de medicación | Como propietario de mascota, quiero activar recordatorios asociados al tratamiento prescrito, para recordar los horarios de medicación de mi mascota. | **E01: Activación válida.** Dado que existe un tratamiento activo con horarios definidos, cuando el propietario activa los recordatorios, entonces el sistema programa las notificaciones correspondientes.<br><br>**E02: Tratamiento sin horario.** Dado que no existen horarios definidos, cuando intenta activar recordatorios, entonces el sistema informa que no pueden ser programados. | EP03 |
| **US08** | Registrar plan de alimentación | Como profesional veterinario, quiero registrar un plan de alimentación para una mascota, para establecer indicaciones nutricionales acordes con su condición. | **E01: Registro válido.** Dado que el profesional establece alimento, cantidad y frecuencia, cuando registra el plan, entonces el sistema lo asocia con la mascota.<br><br>**E02: Actualización.** Dado que existe un plan vigente, cuando registra una modificación, entonces el sistema actualiza el plan conservando la trazabilidad necesaria. | EP03 |
| **US10** | Visualizar listado de pacientes | Como profesional veterinario, quiero consultar los pacientes vinculados con mi clínica, para identificar aquellos que requieren seguimiento. | **E01: Pacientes disponibles.** Dado que existen pacientes vinculados a la clínica, cuando el profesional consulta el listado, entonces el sistema presenta su información resumida.<br><br>**E02: Acceso restringido.** Dado que intenta consultar pacientes de otra clínica sin autorización, cuando realiza la solicitud, entonces el sistema deniega el acceso. | EP04 |
| **US11** | Consultar evolución clínica | Como profesional veterinario, quiero consultar la evolución clínica de un paciente, para evaluar cambios registrados durante su tratamiento. | **E01: Información disponible.** Dado que existen registros históricos comparables, cuando consulta la evolución, entonces el sistema presenta los datos de manera cronológica.<br><br>**E02: Información insuficiente.** Dado que no existen registros suficientes, cuando realiza la consulta, entonces el sistema informa que todavía no es posible establecer una evolución. | EP04 |
| **US20** | Registrarse en VetPax | Como usuario nuevo, quiero crear una cuenta en VetPax, para acceder a las funcionalidades correspondientes a mi perfil. | **E01: Registro válido.** Dado que el usuario proporciona los datos requeridos y un correo no registrado, cuando crea su cuenta, entonces el sistema registra al usuario.<br><br>**E02: Correo existente.** Dado que el correo ya pertenece a una cuenta, cuando intenta registrarse, entonces el sistema rechaza la operación. | EP07 |
| **US21** | Iniciar sesión | Como usuario registrado, quiero iniciar sesión de forma segura, para acceder a la información y funcionalidades correspondientes a mi perfil. | **E01: Credenciales válidas.** Dado que el usuario proporciona credenciales correctas, cuando inicia sesión, entonces el sistema autentica su identidad y permite el acceso.<br><br>**E02: Credenciales incorrectas.** Dado que proporciona credenciales inválidas, cuando intenta iniciar sesión, entonces el sistema rechaza el acceso sin revelar información sensible. | EP07 |

Las funcionalidades seleccionadas representan los principales flujos que condicionan el diseño de VetPax. La gestión del historial clínico requiere persistencia y trazabilidad de información longitudinal; la gestión de citas y tratamientos requiere coordinación entre diferentes procesos del dominio; los recordatorios requieren mecanismos de procesamiento de eventos; la gestión de pacientes exige control sobre las relaciones entre clínicas, profesionales y mascotas; y las funcionalidades de identidad requieren mecanismos de autenticación y autorización.

Estas necesidades funcionales serán consideradas posteriormente, junto con los escenarios de atributos de calidad y las restricciones del proyecto, para establecer los Architectural Drivers que orientarán las decisiones de diseño.

#### **4.1.2.2. Quality Attribute Scenarios**

Los Quality Attribute Scenarios representan las condiciones de calidad con mayor influencia sobre la arquitectura de VetPax. Estos escenarios se derivan de los requisitos no funcionales identificados previamente y permiten establecer respuestas y medidas verificables frente a estímulos relevantes para la operación de la solución.

Para esta primera versión se consideran principalmente escenarios relacionados con rendimiento, disponibilidad, seguridad, escalabilidad, mantenibilidad, interoperabilidad y confiabilidad de la información clínica.

| **ID** | **Atributo** | **Fuente** | **Estímulo** | **Artefacto** | **Entorno** | **Respuesta** | **Medida** |
|---|---|---|---|---|---|---|---|
| **QAS01** | Rendimiento | Propietario o profesional veterinario | Realiza una consulta o registro frecuente, como consultar el historial clínico, registrar una atención o revisar una cita. | Servicios backend y almacenamiento de datos | Operación normal | El sistema procesa la solicitud y retorna el resultado correspondiente. | Al menos el **95% de las solicitudes de consulta y registro** debe completarse en un tiempo menor o igual a **2 segundos**. |
| **QAS02** | Rendimiento | Profesional veterinario | Registra una actualización clínica que debe estar disponible para otros usuarios autorizados conectados. | Servicios backend y mecanismo de comunicación en tiempo real | Operación normal con clientes conectados | El sistema confirma la actualización y comunica el cambio a los clientes autorizados. | Al menos el **95% de las actualizaciones en tiempo real** debe reflejarse en los clientes conectados en un tiempo menor o igual a **3 segundos**. |
| **QAS03** | Disponibilidad | Propietario o profesional veterinario | Solicita acceder a funcionalidades principales como historial clínico, citas, tratamientos o pacientes. | Servicios backend y almacenamiento de información | Operación habitual del sistema | El sistema permanece disponible y procesa las solicitudes de los usuarios. | La solución debe mantener una disponibilidad mensual mínima de **99%**, excluyendo periodos de mantenimiento planificado. |
| **QAS04** | Seguridad | Usuario no autenticado | Intenta acceder a un recurso protegido de VetPax. | Mecanismo de autenticación y servicios backend | Operación normal | El sistema verifica la autenticación antes de permitir el acceso y rechaza la solicitud cuando el usuario no está autenticado. | El **100% de las solicitudes a recursos protegidos** debe validar autenticación. Las solicitudes no autenticadas deben ser rechazadas con una respuesta equivalente a **401 Unauthorized**. |
| **QAS05** | Seguridad | Usuario autenticado sin autorización | Intenta consultar o modificar información clínica de una mascota para la cual no posee permisos. | Servicios de autorización y módulo de gestión clínica | Operación normal | El sistema verifica los permisos del usuario y deniega el acceso al recurso solicitado. | El **100% de los intentos detectados como no autorizados** debe ser rechazado, sin exponer información clínica protegida. |
| **QAS06** | Escalabilidad | Incremento de usuarios y clínicas incorporadas a VetPax | Aumenta la cantidad de usuarios concurrentes y solicitudes realizadas al sistema. | Servicios backend, APIs y almacenamiento de datos | Periodo de alta carga | El sistema incrementa su capacidad manteniendo el funcionamiento de las funcionalidades principales. | En una prueba con al menos **500 usuarios concurrentes**, el **95% de las solicitudes** debe responder en un tiempo menor o igual a **3 segundos**. |
| **QAS07** | Mantenibilidad | Equipo de desarrollo | Se requiere sustituir una integración externa por otra que implemente el mismo contrato. | Componentes responsables de las integraciones externas y lógica de dominio | Evolución o mantenimiento del sistema | El equipo sustituye el componente de integración sin modificar las reglas de negocio del dominio. | En un cambio controlado del proveedor de notificaciones, **0 archivos de `VetPax.Domain` y 0 reglas de negocio** deben modificarse; los cambios se limitan al adaptador y su configuración. La batería de pruebas afectada debe conservar el mismo resultado después de sustituir el adaptador. |
| **QAS08** | Interoperabilidad | Aplicación móvil, aplicación web o servicio externo | Requiere intercambiar información con los servicios de VetPax. | APIs expuestas por el backend | Operación normal | El sistema recibe y entrega información utilizando interfaces y formatos estandarizados. | El **100% de los servicios HTTP expuestos a los clientes** debe utilizar interfaces RESTful y **JSON** como formato principal de intercambio de información. |
| **QAS09** | Confiabilidad | Firebase Cloud Messaging o proveedor de calendario externo | Presenta una indisponibilidad temporal o devuelve un error durante una operación. | Componente de integración con servicios externos | Falla de un proveedor externo | El sistema controla la falla, registra el incidente y evita que afecte funcionalidades que no dependan directamente del servicio externo. | Ante una falla controlada, deben producirse **0 pérdidas de datos previamente persistidos** y la falla no debe propagarse hacia módulos independientes de la integración afectada. |
| **QAS10** | Integridad / Trazabilidad | Profesional veterinario o propietario autorizado | Registra o modifica información clínica relacionada con una mascota. | Servicios de gestión clínica y almacenamiento de datos | Operación normal | El sistema persiste la modificación e identifica al usuario responsable y el momento de la operación. | El **100% de los registros y modificaciones clínicas** debe almacenar como mínimo el identificador del usuario responsable y la **fecha y hora** de la operación. |
| **QAS11** | Disponibilidad y recuperación | Fallo del motor MySQL, almacenamiento persistente o infraestructura de conexión | La base de datos principal queda temporalmente indisponible durante la operación del sistema. | Backend API y almacenamiento persistente | Operación en condición de falla | El sistema detecta la indisponibilidad, evita confirmar operaciones no persistidas y activa el procedimiento de recuperación definido. Cuando exista infraestructura redundante, podrá realizarse una conmutación a una instancia de respaldo. | El procedimiento debe evaluarse mediante pruebas de falla y restauración, registrando el tiempo de recuperación (RTO) y la pérdida potencial de datos (RPO). |
| **QAS12** | Seguridad y revocación | Administrador de clínica que desactiva la vinculación de un veterinario, o registro de desvinculación de paciente | Un veterinario intenta consultar el historial de una mascota después de perder la pertenencia activa o el vínculo clínica-paciente, aunque conserve un token no expirado. | `VeterinaryClinicalAccessPolicy`, servicio de autorización y relaciones clínicas | Operación normal con modificación de permisos | La operación vuelve a consultar las relaciones activas y deniega el acceso al recurso protegido. | El 100% de los intentos del escenario con vinculación inactiva debe rechazarse; la revocación se aplica a la **siguiente solicitud** verificada. |
| **QAS13** | Consistencia concurrente | Tres instancias del procesador de recordatorios | Tres workers intentan reclamar simultáneamente la misma notificación pendiente. | Estado persistido del recordatorio y procesadores de Medication Treatment | Ejecución simultánea | Se utiliza una actualización condicional de adquisición temporal; únicamente el worker que obtiene la reserva procesa el intento vigente. | Para un recordatorio y tres competidores debe haber como máximo una adquisición exitosa del lease en el mismo intervalo. |
| **QAS14** | Recuperación y continuidad | Interrupción de MySQL o PostgreSQL del proveedor de identidad | Se pierde temporalmente la persistencia o se necesita restaurar una copia válida. | Base de datos de negocio, base de Keycloak y procedimientos operativos | Simulación controlada de falla | Se rechazan escrituras no confirmadas, se restituye el componente afectado y se verifica la consistencia antes de reabrir el servicio. | Objetivos de diseño RTO ≤ 60 min y RPO ≤ 15 min; resultados reales obtenidos en ensayo de restauración. |
| **QAS15** | Modificabilidad y aislamiento modular | Equipo de desarrollo | Se modifica el adaptador de notificaciones de Medication Treatment o se incorpora una variante que satisface el mismo puerto de aplicación. | `VetPax.Domain`, `VetPax.Application`, `VetPax.Infrastructure` y pruebas automatizadas | Mantenimiento evolutivo con contrato estable | El adaptador se sustituye sin alterar agregados, invariantes ni funcionalidades de otros bounded contexts; se ejecutan pruebas del dominio y de aplicación. | **0 archivos de dominio modificados; 0 referencias de `VetPax.Domain` hacia `VetPax.Infrastructure`; 0 dependencias directas entre dominios de contextos diferentes** y sin regresiones en las pruebas seleccionadas. |


#### **4.1.2.3. Constraints**

Los Constraints representan condiciones no negociables que limitan las alternativas disponibles durante el diseño e implementación de VetPax. Estas restricciones provienen principalmente de las disposiciones tecnológicas y de desarrollo establecidas para el proyecto y, por tanto, deben ser consideradas independientemente de las decisiones arquitectónicas que posteriormente adopte el equipo.

Para su especificación, los Constraints se representan mediante Technical Stories, permitiendo establecer de manera verificable las condiciones que deben cumplirse durante la implementación de los productos digitales de VetPax.

| **Technical Story ID** | **Título** | **Descripción** | **Criterios de Aceptación** | **Relacionado con (Epic ID)** |
|---|---|---|---|---|
| **TS-C01** | Servicios web bajo estilo RESTful | Como desarrollador, quiero implementar los servicios web de VetPax utilizando el estilo arquitectónico RESTful y uno de los frameworks permitidos por el proyecto, para cumplir con las restricciones tecnológicas establecidas para el backend. | **E01: Estilo RESTful.** Dado que se implementa un servicio web de VetPax, cuando se expone una operación a los productos cliente, entonces debe utilizar recursos y operaciones HTTP siguiendo el estilo RESTful.<br><br>**E02: Framework permitido.** Dado que se implementa el backend, cuando se selecciona el framework de desarrollo, entonces debe utilizarse Spring Boot, ASP.NET Core o Nest Framework.<br><br>**E03: Documentación.** Dado que existe un servicio web expuesto, cuando se documenta su contrato, entonces debe utilizar OpenAPI Specification mediante Swagger. | Transversal (EP01–EP07) |
| **TS-C02** | Tecnologías de Landing Page | Como desarrollador, quiero implementar la Landing Page utilizando las tecnologías establecidas para el proyecto, para cumplir con las restricciones definidas para la presencia digital de VetPax. | **E01: Tecnologías permitidas.** Dado que se desarrolla la Landing Page, cuando se implementa su estructura, presentación y comportamiento, entonces deben utilizarse HTML5, CSS3 y JavaScript.<br><br>**E02: Lenguaje de diseño.** Dado que se diseñan los componentes visuales de la Landing Page, cuando se define su presentación, entonces debe utilizarse Material Design como referencia de diseño. | EP06 |
| **TS-C03** | Tecnologías de aplicación web | Como desarrollador, quiero implementar la aplicación web utilizando uno de los frameworks permitidos por el proyecto, para mantener el cumplimiento de las restricciones tecnológicas establecidas. | **E01: Framework permitido.** Dado que se implementa la aplicación web, cuando se selecciona el framework frontend, entonces debe utilizarse Angular o Vue.<br><br>**E02: Tecnologías web.** Dado que se desarrollan las vistas y funcionalidades de la aplicación, cuando se implementan sus componentes, entonces deben utilizarse HTML5, CSS3 y JavaScript o TypeScript según corresponda.<br><br>**E03: Componentes de interfaz.** Dado que se utiliza una biblioteca de componentes, cuando el proyecto utiliza Angular debe emplearse Angular Material o PrimeNG, y cuando utiliza Vue debe emplearse PrimeVue o Vuetify. | EP01 / EP02 / EP03 / EP04 / EP07 |
| **TS-C04** | Estrategia tecnológica de aplicación móvil | Como desarrollador, quiero implementar la aplicación móvil utilizando una estrategia tecnológica permitida por el proyecto, para cumplir con las restricciones establecidas para productos móviles. | **E01: Desarrollo nativo.** Dado que la aplicación se desarrolla de forma nativa para Android, cuando se implementan sus funcionalidades, entonces debe utilizarse Kotlin.<br><br>**E02: Desarrollo cross-platform.** Dado que el equipo justifique una estrategia cross-platform, cuando se implemente la aplicación, entonces debe utilizarse una de las tecnologías permitidas para dicha estrategia.<br><br>**E03: Tecnologías híbridas.** Dado que se selecciona la tecnología móvil, cuando se evalúan las alternativas disponibles, entonces no deben utilizarse tecnologías híbridas. | EP01 / EP02 / EP03 / EP05 / EP07 |
| **TS-C05** | Internacionalización de productos digitales | Como desarrollador, quiero incorporar capacidades de internacionalización en los productos digitales de VetPax, para cumplir con el enfoque inclusivo establecido para el proyecto. | **E01: Locales soportados.** Dado que se implementa contenido susceptible de internacionalización, cuando se configuran los recursos de idioma, entonces deben contemplarse como mínimo **English (en_US)** y **Latin American Spanish (es_419)**.<br><br>**E02: Idioma por defecto.** Dado que un usuario accede por primera vez a un producto de VetPax sin una preferencia configurada, cuando se determina el idioma inicial, entonces debe utilizarse inglés como idioma por defecto.<br><br>**E03: Productos aplicables.** Dado que se desarrollan la Landing Page, aplicación web y servicios web, cuando se incorporan mensajes o contenidos, entonces deben estar preparados para internacionalización. | Transversal (EP01–EP07) |
| **TS-C06** | Accesibilidad de experiencias web | Como desarrollador, quiero aplicar criterios de accesibilidad en las experiencias web de VetPax, para permitir una interacción inclusiva y cumplir con las disposiciones establecidas para el proyecto. | **E01: Atributos ARIA.** Dado que se desarrolla un componente interactivo en la Landing Page o aplicación web, cuando sea necesario describir su propósito o estado, entonces deben configurarse los atributos ARIA correspondientes.<br><br>**E02: Accesibilidad.** Dado que se desarrolla una experiencia web, cuando se implementan sus elementos de interacción, entonces deben considerarse prácticas de accesibilidad a11y. | EP01 / EP02 / EP03 / EP04 / EP06 / EP07 |
| **TS-C07** | Control de versiones y flujo de trabajo | Como desarrollador, quiero gestionar el código fuente de VetPax mediante las herramientas y prácticas de control de versiones establecidas, para mantener la trazabilidad y colaboración durante el desarrollo. | **E01: Repositorio.** Dado que se desarrolla código fuente de VetPax, cuando se almacena y versiona el proyecto, entonces debe utilizarse Git gestionado mediante GitHub.<br><br>**E02: Flujo de trabajo.** Dado que se desarrollan nuevas funcionalidades o correcciones, cuando se gestionan las ramas del repositorio, entonces debe aplicarse GitFlow Workflow. | Transversal (EP01–EP07) |
| **TS-C08** | Términos y condiciones de servicio | Como desarrollador, quiero proporcionar acceso a los términos y condiciones de servicio desde los productos digitales de VetPax, para cumplir con las responsabilidades éticas y profesionales establecidas para el proyecto. | **E01: Landing Page.** Dado que un visitante accede a la Landing Page, cuando consulta su footer, entonces debe existir un enlace hacia los términos y condiciones de servicio.<br><br>**E02: Aplicaciones.** Dado que un usuario utiliza alguno de los productos digitales de VetPax, cuando accede a la sección correspondiente del producto, entonces debe poder consultar los términos y condiciones de servicio.<br><br>**E03: Contenido.** Dado que se redactan los términos y condiciones, cuando son publicados, entonces deben considerar los principios de responsabilidad ética y profesional definidos para el proyecto. | Transversal (EP01–EP07) |

### **4.1.3. Architectural Drivers Backlog**

El Architectural Drivers Backlog consolida los factores que presentan mayor influencia sobre el diseño arquitectónico de VetPax. Para su elaboración se consideran como entradas las Primary User Stories, los Quality Attribute Scenarios y los Constraints identificados previamente durante el proceso de Attribute-Driven Design.

Para esta versión del backlog, los drivers fueron valorados considerando dos dimensiones: la **Importancia para Stakeholders**, que representa el nivel de relevancia del driver para los segmentos objetivo y los objetivos del producto, y el **Impacto en Architecture Technical Complexity**, que representa el grado en que el driver condiciona la estructura, componentes, integraciones o decisiones técnicas de la solución.

El backlog incluye los Functional Drivers seleccionados, los Quality Attribute Drivers de mayor relevancia arquitectónica y la totalidad de los Constraints definidos para el proyecto. Los drivers con importancia **High** para los stakeholders y complejidad técnica **High** se presentan primero debido a su mayor influencia sobre las decisiones arquitectónicas posteriores.

| **Driver ID** | **Título de Driver** | **Descripción** | **Importancia para Stakeholders** | **Impacto en Architecture Technical Complexity** |
|---|---|---|:---:|:---:|
| **AD01** | Gestión de identidad y control de acceso | VetPax debe permitir el registro y autenticación de usuarios, así como restringir el acceso a información y funcionalidades según los permisos correspondientes. Este driver se relaciona con las funcionalidades de registro e inicio de sesión y con los escenarios de seguridad definidos para los recursos protegidos. | High | High |
| **AD02** | Gestión y trazabilidad del historial clínico | La solución debe permitir registrar, consultar y mantener información clínica histórica de las mascotas, conservando la relación entre el paciente, el profesional responsable y el momento en que se realizaron las modificaciones. | High | High |
| **AD03** | Gestión de tratamientos y seguimiento de medicación | Los profesionales veterinarios deben poder registrar tratamientos de medicación y los propietarios deben disponer de mecanismos para consultar y dar seguimiento a las indicaciones y horarios establecidos. | High | High |
| **AD04** | Sincronización oportuna de actualizaciones | Los cambios clínicos relevantes deben estar disponibles oportunamente para los usuarios autorizados que utilizan la aplicación móvil y la aplicación web, evitando inconsistencias entre los productos digitales. | High | High |
| **AD05** | Rendimiento de operaciones frecuentes | Las operaciones habituales de consulta y registro deben procesarse con tiempos de respuesta que permitan una interacción fluida. Al menos el 95% de estas solicitudes debe completarse en un tiempo menor o igual a 2 segundos bajo condiciones normales. | High | High |
| **AD06** | Escalabilidad de la solución | VetPax debe soportar el crecimiento progresivo de usuarios, mascotas y clínicas sin degradar significativamente el rendimiento. La arquitectura debe soportar al menos 500 usuarios concurrentes manteniendo el 95% de las solicitudes en un tiempo menor o igual a 3 segundos durante las pruebas establecidas. | High | High |
| **AD07** | Mantenibilidad y desacoplamiento | Las facetas de persistencia, identidad, notificaciones y comunicación deben poder evolucionar mediante contratos de aplicación y adaptadores. Un cambio de proveedor, si respeta el contrato, no debe modificar los agregados, reglas de dominio ni los módulos funcionales consumidores. Su conformidad se contrasta mediante el número de archivos afectados, la dirección de referencias entre proyectos y pruebas de regresión (QAS07, QAS15). | High | High |
| **AD08** | Servicios web RESTful y tecnologías backend permitidas | Los servicios web de VetPax deben seguir el estilo RESTful y utilizar uno de los frameworks backend permitidos por el proyecto. Los contratos de los servicios deben documentarse mediante OpenAPI Specification utilizando Swagger. | High | High |
| **AD09** | Gestión de citas veterinarias | Los propietarios deben poder programar, cancelar y reprogramar citas, mientras que los profesionales veterinarios deben disponer de información actualizada para gestionar su agenda y mantener la continuidad de los controles. | High | Medium |
| **AD10** | Gestión de pacientes y evolución clínica | Los profesionales veterinarios deben poder consultar los pacientes vinculados con su clínica y analizar su evolución utilizando los registros clínicos históricos disponibles. | High | Medium |
| **AD11** | Disponibilidad de funcionalidades principales | VetPax debe mantener disponibles las funcionalidades principales de historial clínico, tratamientos, citas y pacientes. Debido a que la solución utiliza una base de datos centralizada, el diseño debe considerar la persistencia como una dependencia crítica y definir mecanismos de detección de fallos, redundancia, respaldo y recuperación. El objetivo de disponibilidad mensual del 99% deberá verificarse mediante monitoreo y pruebas, sin asumir que la centralización de la información garantiza continuidad operativa. | High | Medium |
| **AD12** | Programación y entrega de recordatorios | La solución debe permitir programar recordatorios relacionados con medicación, alimentación y citas, asegurando que los eventos correspondientes sean procesados según las fechas y horarios configurados. | High | Medium |
| **AD13** | Tecnologías de aplicación web | La aplicación web dirigida al segmento veterinario debe desarrollarse utilizando Angular o Vue, junto con las tecnologías y bibliotecas de componentes permitidas por las disposiciones del proyecto. | High | Medium |
| **AD14** | Estrategia tecnológica de aplicación móvil | La aplicación móvil dirigida a propietarios debe implementarse utilizando una estrategia de desarrollo permitida por el proyecto, considerando desarrollo nativo o una alternativa cross-platform autorizada y excluyendo tecnologías híbridas. | High | Medium |
| **AD15** | Internacionalización de productos digitales | Los productos digitales de VetPax deben contemplar internacionalización para English (en_US) y Latin American Spanish (es_419), utilizando inglés como idioma por defecto para los mensajes, interfaces y documentación correspondiente. | High | Medium |
| **AD16** | Accesibilidad de experiencias web | La Landing Page y la aplicación web deben incorporar criterios de accesibilidad a11y y atributos ARIA cuando corresponda, de acuerdo con las disposiciones establecidas para los productos web del proyecto. | High | Medium |
| **AD17** | Interoperabilidad entre productos y servicios | La aplicación móvil, aplicación web y servicios externos deben intercambiar información mediante interfaces y formatos estandarizados. Los servicios HTTP expuestos deben utilizar RESTful APIs y JSON como formato principal de intercambio. | Medium | High |
| **AD18** | Manejo de fallos de servicios externos | La indisponibilidad temporal de una integración externa debe ser controlada sin provocar pérdida de información previamente persistida ni afectar módulos que no dependan directamente del servicio que presenta la falla. | Medium | High |
| **AD19** | Tecnologías de Landing Page | La Landing Page debe desarrollarse utilizando HTML5, CSS3 y JavaScript, considerando Material Design como referencia para el diseño de la experiencia visual. | Medium | Low |
| **AD20** | Control de versiones y flujo de trabajo | El código fuente de los productos digitales de VetPax debe gestionarse mediante Git y GitHub, aplicando GitFlow Workflow para organizar el trabajo colaborativo y mantener la trazabilidad de los cambios. | Medium | Low |
| **AD21** | Términos y condiciones de servicio | Los productos digitales de VetPax deben proporcionar acceso a los términos y condiciones de servicio, incluyendo los enlaces correspondientes en la Landing Page y en las aplicaciones, de acuerdo con las responsabilidades éticas y profesionales definidas para el proyecto. | Medium | Low |
| **AD22** | Autorización clínica por relación activa | La API debe combinar la identidad autenticada con el vínculo activo del profesional con su clínica y el vínculo activo de la clínica con el paciente, revocando el acceso ante la desactivación de cualquiera de ellos. | High | High |
| **AD23** | Exclusión mutua e idempotencia en procesos | El sistema debe impedir que varios workers reclamen el mismo recordatorio de forma simultánea y controlar el efecto de reintentos sobre administraciones, eventos y notificaciones. | High | High |
| **AD24** | Recuperación verificable de persistencia e identidad | El diseño debe permitir respaldar y restaurar por separado MySQL y PostgreSQL, con objetivos RTO/RPO explícitos y comprobación de integridad. | High | High |

**Trazabilidad de drivers de calidad, facetas modificables y criterios de verificación**

La modificabilidad de VetPax se analiza por facetas técnicas. La separación hexagonal distingue los contratos de aplicación del mecanismo que los implementa y preserva las invariantes del dominio frente a cambios de infraestructura. Los indicadores siguientes son criterios de aceptación arquitectónica; las pruebas de ejecución y sus resultados se registran por separado en la documentación de implementación.

| Driver | Escenario de calidad | Faceta susceptible de cambio | Elemento que permanece estable | Evidencia y medición | 
|---|---|---|---|---|
| **AD07** | QAS07, QAS15 | Adaptador de notificaciones: Firebase Cloud Messaging o implementación de prueba | Agregados y reglas de `Medication Treatment`, `Nutrition Management` y `Adherence & Gamification` | Comparación de archivos modificados y pruebas: **0 cambios en `VetPax.Domain`** ante un reemplazo compatible. |
| **AD07** | QAS07, QAS15 | Adaptadores de persistencia sobre Entity Framework Core / MySQL | Contratos de repositorio y casos de uso consumidores | Revisión de dependencias `.csproj` y diff: **0 referencias Domain → Infrastructure** y **0 cambios en invariantes** al sustituir el adaptador sin modificar el contrato. |
| **AD01, AD22** | QAS04, QAS05, QAS12 | Proveedor de identidad y políticas de acceso a clínicas | Regla de autorización por pertenencia profesional y vínculo clínico activos | Casos de acceso permitido y denegado; **100 % de rechazos** ante relaciones revocadas dentro del escenario verificado. |
| **AD12, AD23** | QAS09, QAS13 | Procesador de recordatorios y proveedor de entrega | Estado persistido, elegibilidad y adquisición exclusiva de la tarea | Prueba con **3 workers** sobre el mismo recordatorio: máximo **1 lease vigente adquirido**. |
| **AD11, AD24** | QAS11, QAS14 | Infraestructura de almacenamiento MySQL y Keycloak/PostgreSQL | Consistencia de datos confirmados y contratos de acceso | Ensayo de restauración separado; medición de RTO y RPO frente a los objetivos arquitectónicos. |

**Dirección de dependencias entre proyectos.** `VetPax.Domain` no referencia a los proyectos de infraestructura ni de interfaz; `VetPax.Application` referencia `VetPax.Domain`; `VetPax.Infrastructure` referencia `VetPax.Application` y `VetPax.Domain`; y `VetPax.Api` referencia `VetPax.Application` y `VetPax.Infrastructure`. Esta distribución puede comprobarse en los archivos `.csproj` y materializa la inversión de dependencias a escala de proyectos. La distinción entre los bounded contexts ocurre dentro de esos proyectos y requiere controlar, además, el acceso entre sus módulos.

Los Architectural Drivers identificados representan las necesidades funcionales, atributos de calidad y restricciones que presentan mayor influencia sobre la arquitectura de VetPax. Estos drivers serán utilizados en las siguientes etapas del proceso ADD para evaluar tácticas, patrones y alternativas arquitectónicas antes de establecer las Architectural Design Decisions de la solución.

### **4.1.4. Architectural Design Decisions**

Las Architectural Design Decisions de VetPax se obtienen a partir de los Architectural Drivers identificados y priorizados previamente. Para establecer estas decisiones se sigue un proceso iterativo basado en el **Quality Attribute Workshop**, considerando en cada iteración los drivers relevantes, las tácticas arquitectónicas aplicables, los patrones o alternativas disponibles y los criterios utilizados para seleccionar la alternativa más adecuada.

Los Constraints definidos en la sección anterior se consideran condiciones obligatorias del proyecto y, por tanto, no son tratados como alternativas de diseño. Las iteraciones se concentran principalmente en aquellos drivers que presentan una importancia alta para los stakeholders y un impacto significativo sobre la complejidad técnica de la arquitectura.


#### **Iteración 1: Mantenibilidad y organización interna del backend**

**Drivers considerados:** AD02 - Gestión y trazabilidad del historial clínico, AD03 - Gestión de tratamientos y seguimiento de medicación y AD07 - Mantenibilidad y desacoplamiento.

Las funcionalidades relacionadas con información clínica y tratamientos requieren que las reglas principales del dominio puedan evolucionar sin depender directamente de frameworks, mecanismos de persistencia o integraciones externas.

Las principales tácticas consideradas fueron:

- **Separation of Concerns**, para distribuir responsabilidades entre componentes con funciones diferenciadas.
- **Dependency Inversion**, para evitar que las reglas del dominio dependan directamente de componentes de infraestructura.
- **Information Hiding**, para encapsular los detalles técnicos detrás de contratos definidos.

Se evaluaron como alternativas **Traditional Layered Architecture**, **Clean Architecture** y **Hexagonal Architecture**.

Traditional Layered Architecture presenta menor complejidad inicial y una estructura ampliamente conocida, pero puede generar dependencias entre la lógica de negocio, la persistencia y los frameworks utilizados. Clean Architecture proporciona una separación clara de responsabilidades mediante reglas de dependencia hacia el núcleo del sistema, aunque introduce una mayor cantidad de abstracciones.

Hexagonal Architecture permite representar explícitamente la interacción entre el dominio y los componentes externos mediante Ports and Adapters. Esta alternativa responde de manera directa al escenario de mantenibilidad definido para VetPax, en el cual la sustitución de una integración externa no debe requerir modificaciones en las reglas del dominio.

**Decisión resultante:** utilizar **Hexagonal Architecture** para organizar el backend de VetPax, manteniendo el dominio independiente de los componentes externos mediante Ports and Adapters.

**Aplicación de la decisión en VetPax:**

Para el registro de una atención clínica, el panel web del veterinario envía una solicitud a la API REST de VetPax. El controlador transforma la solicitud en un comando que es procesado por el caso de uso `RegistrarAtenciónClínica`.

El caso de uso verifica la autorización del profesional y coordina el registro mediante el agregado `ClinicalRecord`, que aplica las reglas del dominio relacionadas con la atención de la mascota.

La persistencia se realiza mediante el puerto `ClinicalRecordRepository`, cuya implementación concreta pertenece a la capa de infraestructura. De esta manera, las reglas de registro clínico no dependen directamente de la tecnología de base de datos.

Esta separación permite reemplazar el adaptador de persistencia o modificar el framework sin alterar las reglas principales del dominio, siempre que se mantengan los contratos establecidos.



**Comprobación estructural de la decisión de mantenibilidad.** La organización del backend en `VetPax.Domain`, `VetPax.Application`, `VetPax.Infrastructure` y `VetPax.Api` establece una dirección de referencias hacia el modelo de negocio. Los contratos `IClinicalAuthorizationPort`, `IAppointmentPatientPort`, `IAppointmentClinicPort` e `IClinicalUpdateNotifier` se declaran en la capa de aplicación; los adaptadores y la integración con proveedores se sitúan en infraestructura. Esta estructura permite introducir un adaptador alternativo manteniendo los mismos contratos y medir las modificaciones efectuadas. La conformidad con QAS07 requiere que dicho cambio no altere reglas de dominio, y QAS15 incorpora el aislamiento entre bounded contexts.

#### **Iteración 2: Autenticación, autorización y gestión de identidad**

**Drivers considerados:** AD01 - Gestión de identidad y control de acceso.

Los escenarios de seguridad requieren validar la identidad de los usuarios y controlar el acceso a la información clínica de acuerdo con los permisos correspondientes.

Las principales tácticas consideradas fueron:

- **Authenticate Users**, para verificar la identidad antes de permitir el acceso al sistema.
- **Authorize Users**, para restringir recursos y operaciones de acuerdo con los permisos asignados.
- **Centralized Identity Management**, para centralizar la administración de identidades, roles y credenciales.

Se evaluaron como alternativas una **autenticación implementada directamente en el backend**, la **gestión directa de tokens JWT por la aplicación** y un **Centralized Identity Provider**.

La autenticación implementada directamente en el backend proporciona control sobre todo el proceso, pero incrementa la responsabilidad del sistema respecto con almacenamiento de credenciales, recuperación de acceso, emisión de tokens y gestión de roles. La gestión directa de JWT reduce la necesidad de sesiones en el servidor, aunque mantiene dentro de la aplicación responsabilidades relacionadas con identidades y renovación de credenciales.

Un Centralized Identity Provider permite delegar estas responsabilidades a un componente especializado y centralizar los mecanismos de autenticación y autorización.

**Decisión resultante:** utilizar un **Centralized Identity Provider**, implementado mediante **Keycloak**, para gestionar autenticación, autorización, roles y recuperación de acceso.


**Aplicación de la decisión en VetPax:**

Cuando un profesional veterinario inicia sesión en el panel web, Keycloak autentica su identidad y proporciona los tokens correspondientes. La API valida el token antes de permitir el acceso a recursos protegidos.

Adicionalmente, los casos de uso verifican los permisos de negocio asociados con la mascota, la clínica y la operación solicitada. Por ejemplo, disponer del rol de veterinario no significa que un profesional pueda modificar automáticamente el historial de cualquier mascota registrada en la plataforma.

De esta manera, Keycloak proporciona los mecanismos de identidad y autenticación, mientras que VetPax mantiene las reglas de autorización específicas del dominio clínico.



#### **Iteración 3: Sincronización de actualizaciones entre productos digitales**

**Drivers considerados:** AD04 - Sincronización oportuna de actualizaciones, AD05 - Rendimiento de operaciones frecuentes y AD17 - Interoperabilidad entre productos y servicios.

VetPax requiere que determinados cambios clínicos puedan reflejarse oportunamente entre la aplicación móvil utilizada por los propietarios y la aplicación web utilizada por los profesionales veterinarios.

Las principales tácticas consideradas fueron:

- **Asynchronous Communication**, para evitar que todos los intercambios de información dependan de solicitudes síncronas.
- **Reduce Communication Latency**, para disminuir el tiempo entre una actualización y su disponibilidad para otros clientes conectados.
- **Persistent Connection**, para mantener un canal disponible para la distribución de determinados eventos.

Se evaluaron **Polling**, **Server-Sent Events** y **WebSockets**.

Polling tiene una implementación sencilla sobre HTTP, pero requiere realizar solicitudes repetitivas incluso cuando no existen actualizaciones. Server-Sent Events permite mantener un canal persistente desde el servidor hacia el cliente, aunque se encuentra orientado principalmente a comunicación unidireccional.


WebSockets permite establecer un canal persistente con capacidad de comunicación bidireccional entre el servidor y los clientes conectados. Sin embargo, en el alcance actual de VetPax, las operaciones que modifican información de negocio se ejecutan principalmente mediante APIs RESTful, mientras que el canal en tiempo real se utiliza para distribuir avisos de actualización desde el servidor hacia los clientes autorizados.

Cuando el veterinario registra una atención clínica mediante la API REST, el backend confirma y persiste la operación. La decisión de diseño contempla comunicar posteriormente, mediante un canal WebSocket autorizado, que el historial clínico fue actualizado, para que la aplicación móvil consulte la versión vigente. El puerto de notificación clínica desacopla este mecanismo de los agregados de dominio.

Por tanto, la elección de WebSockets no implica que todas las operaciones de VetPax sean bidireccionales. Las funcionalidades documentadas requieren principalmente difusión unidireccional de eventos, capacidad que también puede ser cubierta mediante Server-Sent Events (SSE). WebSockets se mantiene como alternativa de diseño por su capacidad de comunicación persistente, aunque su mayor complejidad operativa deberá ser evaluada frente a SSE.


**Decisión resultante:** utilizar **WebSockets** para las actualizaciones que requieran comunicación en tiempo real, mientras que las operaciones convencionales de consulta y registro continuarán utilizando las APIs RESTful establecidas como Constraint del proyecto.


#### **Iteración 4: Programación y entrega de recordatorios**

**Drivers considerados:** AD12 - Programación y entrega de recordatorios, AD18 - Manejo de fallos de servicios externos y AD11 - Disponibilidad de funcionalidades principales.

VetPax debe generar recordatorios relacionados con citas, medicación y alimentación sin acoplar las operaciones principales del negocio con la disponibilidad inmediata del mecanismo utilizado para entregar las notificaciones.

Las principales tácticas consideradas fueron:

- **Asynchronous Processing**, para separar la generación de un recordatorio de su entrega.
- **Fault Isolation**, para evitar que la indisponibilidad de un servicio externo afecte otras funcionalidades.
- **Retry**, para permitir nuevos intentos de procesamiento ante fallas temporales.
- **Scheduling**, para ejecutar recordatorios en las fechas y horarios correspondientes.

Se evaluaron el **envío síncrono desde el flujo principal**, los **Scheduled Jobs** y el **procesamiento desacoplado junto con un Push Notification Provider**.

El envío síncrono presenta menor complejidad inicial, pero establece una dependencia directa entre la operación principal y el proveedor externo. Los Scheduled Jobs permiten ejecutar actividades de acuerdo con una programación determinada, aunque requieren mecanismos adicionales para controlar estados, reintentos y fallas.

El procesamiento desacoplado permite mantener independientes la generación del evento y su posterior entrega al dispositivo del usuario.

**Decisión resultante:** utilizar un **servicio desacoplado para la programación y procesamiento de recordatorios** y emplear **Firebase Cloud Messaging** como proveedor para la entrega de notificaciones push.

**Aplicación de la decisión en VetPax:**

Cuando un profesional veterinario registra un tratamiento con horarios de medicación, Medication Treatment conserva la información del tratamiento y programa los recordatorios correspondientes.

Al llegar el horario de una dosis, el mecanismo de procesamiento de recordatorios genera una solicitud de envío que es atendida mediante el adaptador de Firebase Cloud Messaging.

Si Firebase Cloud Messaging presenta una indisponibilidad temporal, la falla no debe modificar el tratamiento registrado ni impedir su consulta. La solicitud de notificación pendiente debe conservarse en almacenamiento persistente para permitir su posterior reintento.

El procesamiento debe contemplar identificación única de notificaciones, control de reintentos y registro de los fallos para evitar pérdidas o envíos duplicados innecesarios.


#### **Iteración 5: Organización de las capacidades del dominio**

**Drivers considerados:** AD02 - Gestión y trazabilidad del historial clínico, AD03 - Gestión de tratamientos y seguimiento de medicación, AD09 - Gestión de citas veterinarias, AD10 - Gestión de pacientes y evolución clínica y AD07 - Mantenibilidad y desacoplamiento.

Las diferentes capacidades de VetPax representan conceptos del negocio que poseen responsabilidades y ciclos de evolución diferentes. Por ello, se requiere establecer una organización que reduzca el acoplamiento entre estas capacidades.

Las principales tácticas consideradas fueron:

- **Semantic Coherence**, para agrupar responsabilidades relacionadas con una misma capacidad del negocio.
- **Separation of Responsibilities**, para evitar que módulos diferentes compartan responsabilidades innecesariamente.
- **Reduce Coupling**, para limitar dependencias entre capacidades del dominio.

Se evaluaron una **organización por capas técnicas**, una **organización por features** y una **organización modular orientada al dominio**.

La organización por capas técnicas facilita inicialmente la ubicación de controllers, services y repositories, pero puede mezclar reglas pertenecientes a diferentes capacidades del negocio. La organización por features mejora la cohesión al agrupar componentes relacionados con una funcionalidad.

La organización modular orientada al dominio permite establecer límites explícitos entre las principales capacidades del negocio y proporciona una base para las actividades posteriores de Strategic-Level Domain-Driven Design.

**Decisión resultante:** organizar las capacidades principales de VetPax mediante **módulos orientados al dominio**, cuyos límites serán refinados posteriormente mediante EventStorming, Context Discovery y Bounded Context Mapping.


**Aplicación de la decisión en VetPax:**

VetPax propone un backend modular organizado de acuerdo con los siete bounded contexts identificados mediante Domain-Driven Design:

- Pet & Clinical Care.
- Appointment Management.
- Medication Treatment.
- Nutrition Management.
- Clinic Management.
- Adherence & Gamification.
- Identity & Access Management.

Cada módulo concentra reglas de negocio, casos de uso y puertos propios. Los agregados `Pet` y `ClinicalRecord` pertenecen a Pet & Clinical Care; `Appointment` a Appointment Management; `MedicationPlan` a Medication Treatment; `FeedingPlan` a Nutrition Management; `Clinic` a Clinic Management; `Adherence` a Adherence & Gamification; y `UserAccount` constituye el modelo conceptual de IAM, cuyas credenciales residen en Keycloak. Las colaboraciones entre contextos se realizan mediante contratos de aplicación y eventos, sin convertir un agregado en entidad propiedad de dos módulos.

Por ejemplo, Appointment Management administra las reservas y estados de las citas, mientras que Pet & Clinical Care es responsable de registrar las atenciones clínicas. Una cita atendida no crea automáticamente un diagnóstico ni sustituye el registro realizado por el veterinario.

En esta propuesta, los bounded contexts constituyen límites lógicos dentro de un backend desplegado como una unidad, por lo que no se consideran siete microservicios independientes.



#### **Iteración 6: Escalabilidad y rendimiento del backend**

**Drivers considerados:** AD05 - Rendimiento de operaciones frecuentes, AD06 - Escalabilidad de la solución y AD11 - Disponibilidad de funcionalidades principales.

VetPax debe soportar el crecimiento progresivo de usuarios y solicitudes manteniendo los niveles de rendimiento definidos en los Quality Attribute Scenarios.

Las principales tácticas consideradas fueron:

- **Stateless Processing**, para reducir dependencias de sesión entre solicitudes.
- **Horizontal Scaling**, para permitir aumentar la capacidad incorporando nuevas instancias.
- **Resource Replication**, para distribuir el procesamiento cuando la demanda se incremente.

Se evaluaron **escalamiento vertical de una única instancia**, **servicios stateless con escalamiento horizontal** y una **arquitectura basada en microservicios**.

El escalamiento vertical presenta menor complejidad operacional, pero se encuentra limitado por la capacidad máxima de una única instancia. Una arquitectura de microservicios proporciona independencia de despliegue y escalabilidad por servicio, aunque introduce complejidad adicional en comunicación, observabilidad, despliegue y consistencia distribuida.

Un backend modular y stateless permite conservar una complejidad operativa menor y, al mismo tiempo, habilitar el escalamiento horizontal cuando la demanda aumente.

**Decisión resultante:** mantener un **backend modular con procesamiento stateless y capacidad de escalamiento horizontal**, evitando introducir inicialmente la complejidad operacional de una arquitectura distribuida basada en microservicios.


**Aplicación de la decisión en VetPax:**

Cuando aumenta la cantidad de propietarios y veterinarios que consultan historiales clínicos o gestionan citas, una arquitectura backend stateless permite distribuir solicitudes entre instancias de la API mediante un balanceador, siempre que la infraestructura habilite múltiples réplicas.

Esta organización facilita ampliar la capacidad de procesamiento del backend sin modificar las reglas principales del dominio. Sin embargo, no garantiza por sí misma el cumplimiento de los objetivos de rendimiento ni de disponibilidad.

La base de datos compartida, las conexiones WebSocket y los servicios externos pueden convertirse en cuellos de botella. Por ello, el escalamiento deberá evaluarse mediante pruebas de carga, supervisión de recursos y análisis de las dependencias compartidas.

Asimismo, la existencia de varias instancias de la API no evita una interrupción global cuando falla la base de datos principal, por lo que es necesario definir una estrategia de redundancia y recuperación para la persistencia.


#### **Iteración 7: Disponibilidad y recuperación de la persistencia**

**Drivers considerados:** AD11 - Disponibilidad de funcionalidades principales, AD18 - Manejo de fallos de servicios externos y AD07 - Mantenibilidad y desacoplamiento.

La arquitectura de VetPax contempla una base de datos lógica centralizada utilizada por los siete bounded contexts. Aunque este enfoque facilita la administración inicial de la persistencia, también introduce una dependencia compartida cuya indisponibilidad puede afectar simultáneamente varias funcionalidades del sistema.

Las principales tácticas consideradas fueron:

- **Redundancy**, para disponer de capacidad alternativa ante fallos.
- **Failure Detection**, para detectar oportunamente la indisponibilidad de la persistencia.
- **Backup and Restore**, para recuperar información ante fallos o pérdida de datos.
- **Failover**, para permitir la conmutación a una instancia de respaldo cuando la infraestructura lo soporte.
- **Monitoring**, para supervisar el estado de los componentes críticos.

Se consideraron tres alternativas: una única instancia de base de datos sin redundancia, una base de datos administrada con respaldos periódicos y una base de datos administrada con redundancia, mecanismo de failover y respaldos recuperables.

La primera alternativa presenta menor complejidad y costo, pero mantiene un punto único de falla. La segunda permite recuperar información mediante restauración, aunque puede requerir una interrupción significativa. La tercera busca reducir el tiempo de interrupción mediante una instancia de respaldo, pero incrementa el costo y requiere configurar y verificar correctamente la conmutación y los mecanismos de recuperación.

**Decisión propuesta:** utilizar una base de datos lógica centralizada con separación de datos por bounded context, contemplando como arquitectura objetivo una solución administrada con redundancia, respaldos recuperables y supervisión de disponibilidad.

**Aplicación en VetPax:** ante una falla de la instancia principal, el mecanismo de supervisión detecta la indisponibilidad. Si el proveedor seleccionado ofrece failover y existe una réplica preparada, se realiza la conmutación correspondiente. Las instancias del backend restablecen sus conexiones y las aplicaciones recuperan el estado confirmado mediante la API REST.

Cuando la recuperación automática no se encuentre disponible, se ejecutará un procedimiento documentado de restauración desde respaldos. El tiempo de recuperación y la posible pérdida de datos se contrastarán con los objetivos RTO y RPO definidos.

Esta decisión constituye una propuesta de arquitectura objetivo y deberá ajustarse a las características y costos del proveedor de infraestructura que seleccione el equipo.



#### **Iteración 8: Autorización clínica contextual y vigencia de permisos**

**Drivers considerados:** AD01, AD02 y AD22. La autorización clínica se resuelve mediante dos verificaciones complementarias: autenticación en Keycloak y autorización de negocio en VetPax. La validez temporal de un token no representa por sí misma una autorización perpetua para consultar pacientes.

Se compararon tres alternativas: confiar exclusivamente en el rol del token, almacenar una lista estática de clínicas autorizadas en la sesión o consultar las asociaciones activas de profesional–clínica y clínica–paciente al realizar la operación. Las dos primeras pueden mantener accesos después de una revocación; la tercera permite responder a los cambios del dominio clínico.

**Decisión resultante:** comprobar en cada operación clínica protegida la pertenencia activa del profesional a la clínica y la vinculación activa de la clínica con la mascota, además de la identidad autenticada. **La autorización clínica dura mientras ambas relaciones continúen activas**; deja de ser aplicable para nuevas solicitudes cuando cualquiera se desactiva. El ciclo de vida de access tokens y refresh tokens se gestiona independientemente mediante la configuración de Keycloak. No se define una duración numérica de sesión sin una configuración de realm verificable.

#### **Iteración 9: Coordinación de workers y recuperación ante fallos**

**Drivers considerados:** AD11, AD12, AD18, AD23 y AD24. El diseño contempla tres instancias concurrentes que intentan procesar un mismo recordatorio. Se distingue entre *adquisición exclusiva de un trabajo* y *entrega exactamente una vez*, ya que una caída después de enviar la notificación y antes de confirmar su estado puede producir una retransmisión.

La alternativa adoptada para los recordatorios de medicación utiliza adquisición condicional persistida, token de lease y expiración de reserva. La operación se vuelve a comprobar antes de invocar al proveedor externo; ante errores se registra el intento y se calcula la siguiente oportunidad de procesamiento. La deduplicación estricta de una entrega externa requiere además soporte de idempotencia del proveedor o de la operación consumidora: el lease por sí solo no garantiza entrega exactamente una vez.

Para la persistencia se prioriza restauración desde respaldos verificables y se contempla failover únicamente si la infraestructura contratada incorpora réplica y conmutación. La API debe evitar confirmar operaciones de negocio cuando no se ha confirmado su almacenamiento. La recuperación de MySQL no sustituye la recuperación de PostgreSQL de Keycloak, pues resguardan datos diferentes.

#### **Candidate Pattern Evaluation Matrix**

La siguiente matriz resume las principales alternativas consideradas durante las iteraciones del proceso. Para cada grupo de Architectural Drivers se presentan como máximo los tres patrones o alternativas con mayor relevancia para la decisión.

<div style="page-break-after: always;"></div>

<table border="1" cellspacing="0" cellpadding="3"
       style="border-collapse: collapse; width: 100%; table-layout: fixed; font-size: 8px; line-height: 1.15;">
  <thead>
    <tr>
      <th style="width: 6%;">Driver ID</th>
      <th style="width: 10%;">Título de Driver</th>
      <th style="width: 9%;">Pattern / Alternative 1</th>
      <th style="width: 9%;">Pro</th>
      <th style="width: 9%;">Con</th>
      <th style="width: 9%;">Pattern / Alternative 2</th>
      <th style="width: 9%;">Pro</th>
      <th style="width: 9%;">Con</th>
      <th style="width: 9%;">Pattern / Alternative 3</th>
      <th style="width: 10%;">Pro</th>
      <th style="width: 11%;">Con</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td><strong>AD02, AD03, AD07</strong></td>
      <td>Gestión clínica y mantenibilidad</td>
      <td>Traditional Layered Architecture</td>
      <td>Menor complejidad inicial y estructura ampliamente conocida.</td>
      <td>Puede generar acoplamiento entre dominio, persistencia y frameworks.</td>
      <td>Clean Architecture</td>
      <td>Mantiene las reglas de negocio independientes de infraestructura mediante inversión de dependencias.</td>
      <td>Incrementa la cantidad de abstracciones y contratos.</td>
      <td><strong>Hexagonal Architecture</strong></td>
      <td>Aísla el dominio mediante Ports and Adapters y facilita sustituir componentes externos.</td>
      <td>Requiere definir y mantener correctamente puertos, adaptadores y responsabilidades.</td>
    </tr>
    <tr>
      <td><strong>AD01</strong></td>
      <td>Gestión de identidad y control de acceso</td>
      <td>Autenticación implementada en el backend</td>
      <td>Control completo sobre el proceso de autenticación.</td>
      <td>Incrementa la responsabilidad sobre credenciales, recuperación, tokens y seguridad.</td>
      <td>JWT gestionado directamente por la aplicación</td>
      <td>Permite autenticación stateless y facilita la comunicación con APIs.</td>
      <td>La aplicación mantiene responsabilidad sobre emisión, renovación y revocación de tokens.</td>
      <td><strong>Centralized Identity Provider</strong></td>
      <td>Centraliza autenticación, autorización, roles y recuperación de acceso.</td>
      <td>Introduce dependencia de un componente adicional de identidad.</td>
    </tr>
    <tr>
      <td><strong>AD04, AD05, AD17</strong></td>
      <td>Sincronización de actualizaciones</td>
      <td>Polling</td>
      <td>Implementación sencilla utilizando HTTP convencional.</td>
      <td>Genera solicitudes periódicas y puede incrementar la latencia y consumo de recursos.</td>
      <td>Server-Sent Events</td>
      <td>Mantiene comunicación persistente eficiente desde el servidor hacia el cliente.</td>
      <td>Se encuentra orientado principalmente a comunicación unidireccional.</td>
      <td><strong>WebSockets</strong></td>
      <td>Permite comunicación bidireccional persistente y actualizaciones con baja latencia.</td>
      <td>Requiere gestionar conexiones persistentes, reconexión y escalabilidad.</td>
    </tr>
    <tr>
      <td><strong>AD12, AD18, AD11</strong></td>
      <td>Programación y entrega de recordatorios</td>
      <td>Procesamiento síncrono</td>
      <td>Menor complejidad inicial.</td>
      <td>Acopla la operación principal con la disponibilidad del proveedor externo.</td>
      <td>Scheduled Jobs</td>
      <td>Permite ejecutar recordatorios según fechas y horarios definidos.</td>
      <td>Requiere administrar estados, concurrencia, reintentos y recuperación de fallos.</td>
      <td><strong>Procesamiento desacoplado + Push Notification Provider</strong></td>
      <td>Separa generación y entrega de eventos y permite controlar fallas externas.</td>
      <td>Incrementa la cantidad de componentes y estados gestionados.</td>
    </tr>
    <tr>
      <td><strong>AD02, AD03, AD09, AD10, AD07</strong></td>
      <td>Organización del dominio</td>
      <td>Organización por capas técnicas</td>
      <td>Estructura simple y conocida.</td>
      <td>Puede mezclar reglas pertenecientes a diferentes capacidades del negocio.</td>
      <td>Organización por features</td>
      <td>Mejora la cohesión agrupando componentes relacionados con una funcionalidad.</td>
      <td>Los límites entre conceptos del dominio pueden permanecer ambiguos.</td>
      <td><strong>Organización modular orientada al dominio</strong></td>
      <td>Define límites entre capacidades de negocio y favorece su evolución independiente.</td>
      <td>Requiere mayor análisis del dominio para identificar correctamente responsabilidades y relaciones.</td>
    </tr>
    <tr>
      <td><strong>AD05, AD06, AD11</strong></td>
      <td>Escalabilidad y rendimiento</td>
      <td>Escalamiento vertical</td>
      <td>Fácil de implementar y operar inicialmente.</td>
      <td>Posee límites de capacidad y genera dependencia de una única instancia.</td>
      <td><strong>Backend stateless con escalamiento horizontal</strong></td>
      <td>Permite incorporar nuevas instancias según la demanda sin introducir distribución completa del dominio.</td>
      <td>Requiere infraestructura capaz de distribuir solicitudes y gestionar instancias.</td>
      <td>Microservices Architecture</td>
      <td>Permite escalar y desplegar servicios de manera independiente.</td>
      <td>Introduce mayor complejidad en comunicación, despliegue, observabilidad y consistencia distribuida.</td>
    </tr>
    <tr>
      <td><strong>AD07 (QAS07, QAS15)</strong></td>
      <td>Modificabilidad y aislamiento de facetas</td>
      <td>Acceso directo a infraestructura</td>
      <td>Reduce abstracciones de corto plazo.</td>
      <td>Acopla las reglas del dominio al proveedor.</td>
      <td>Servicios de aplicación con interfaces genéricas</td>
      <td>Facilita sustituciones puntuales.</td>
      <td>Puede conservar dependencias transversales si los límites no son explícitos.</td>
      <td><strong>Ports and Adapters por capacidad</strong></td>
      <td>Permite cambiar adaptadores y medir cero cambios en invariantes de dominio.</td>
      <td>Exige contratos precisos y pruebas de regresión por faceta.</td>
    </tr>
    <tr>
      <td><strong>AD01, AD22</strong></td>
      <td>Autorización clínica contextual</td>
      <td>Rol global del JWT</td>
      <td>Validación simple.</td>
      <td>No representa la revocación de vínculos de negocio.</td>
      <td>Lista de permisos fijada en la sesión</td>
      <td>Reduce consultas de relación.</td>
      <td>Puede conservar permisos obsoletos.</td>
      <td><strong>Identidad + vínculos activos por recurso</strong></td>
      <td>Restringe la operación al veterinario y paciente autorizados en el momento de la solicitud.</td>
      <td>Requiere consultar asociaciones de negocio y responder a su indisponibilidad.</td>
    </tr>
    <tr>
      <td><strong>AD12, AD23</strong></td>
      <td>Concurrencia de recordatorios</td>
      <td>Procesamiento simultáneo sin exclusión</td>
      <td>Menor complejidad inicial.</td>
      <td>Permite reclamos duplicados.</td>
      <td>Bloqueo local del proceso</td>
      <td>Evita competencias en una sola instancia.</td>
      <td>No coordina workers en instancias distintas.</td>
      <td><strong>Lease persistido y actualización condicional</strong></td>
      <td>Coordina la adquisición exclusiva entre workers concurrentes.</td>
      <td>No garantiza por sí solo una entrega única del proveedor externo.</td>
    </tr>
    <tr>
      <td><strong>AD11, AD24</strong></td>
      <td>Respaldo y recuperación</td>
      <td>Instancia única sin respaldo</td>
      <td>Costo mínimo.</td>
      <td>Riesgo de pérdida irreversible.</td>
      <td>Backup y restauración verificada</td>
      <td>Permite recuperar datos y medir RTO/RPO.</td>
      <td>La recuperación puede requerir interrupción.</td>
      <td><strong>Backup + réplica / failover cuando esté disponible</strong></td>
      <td>Reduce potencialmente interrupciones con infraestructura compatible.</td>
      <td>Mayor costo y operación; su adopción depende del proveedor.</td>
    </tr>
  </tbody>
</table>

<div style="page-break-after: always;"></div>

Como resultado de las iteraciones realizadas, las principales decisiones arquitectónicas obtenidas corresponden al uso de Hexagonal Architecture para estructurar el backend, un proveedor centralizado de identidad para gestionar autenticación y autorización, WebSockets para los casos que requieren comunicación en tiempo real, procesamiento desacoplado para los recordatorios, una organización modular orientada al dominio y una estrategia de procesamiento stateless que permita escalamiento horizontal.

Estas decisiones responden a los Architectural Drivers priorizados y servirán como base para el refinamiento de los Quality Attribute Scenarios y para las actividades posteriores de Strategic-Level Domain-Driven Design.

### **4.1.5. Quality Attribute Scenario Refinements**

Luego de evaluar los Architectural Drivers, las tácticas y las alternativas de diseño durante el Quality Attribute Workshop, se refinan los Quality Attribute Scenarios definidos inicialmente para VetPax.

Las principales decisiones obtenidas durante el proceso incluyen el uso de un proveedor centralizado de identidad para autenticación y autorización, Hexagonal Architecture para desacoplar las reglas del dominio de los componentes externos, WebSockets para los escenarios que requieren sincronización en tiempo real, procesamiento desacoplado para recordatorios y notificaciones, y una estrategia stateless que permita el escalamiento horizontal del backend.

A partir de estas decisiones, los escenarios son refinados incorporando respuestas más concretas, medidas verificables y los principales aspectos pendientes que deben considerarse durante la implementación. Los escenarios se presentan en orden de prioridad, considerando su importancia para los stakeholders y su impacto sobre la arquitectura.


#### **Scenario Refinement for Scenario 1 — Seguridad y control de acceso**

| **Elemento** | **Descripción** |
|---|---|
| **Scenario(s)** | QAS04, QAS05 |
| **Business Goals** | Proteger la información clínica de las mascotas y mantener la confianza de propietarios y profesionales veterinarios mediante mecanismos de acceso seguro. |
| **Relevant Quality Attributes** | Seguridad, privacidad |
| **Stimulus** | Un usuario intenta acceder a un recurso protegido sin encontrarse autenticado o intenta consultar información clínica para la cual no posee autorización. |
| **Stimulus Source** | Usuario no autenticado o usuario autenticado sin los permisos correspondientes. |
| **Environment** | Operación normal de la aplicación móvil o aplicación web de VetPax. |
| **Artifact (if Known)** | Proveedor de identidad, servicios backend y recursos de información clínica. |
| **Response** | El sistema valida la identidad y los permisos del usuario antes de permitir el acceso. La autenticación y autorización se gestionan mediante un proveedor centralizado de identidad. Las solicitudes que no cumplen las condiciones de acceso son rechazadas sin exponer información clínica protegida. |
| **Response Measure** | El **100% de las solicitudes dirigidas a recursos protegidos** debe validar autenticación y autorización. Las solicitudes no autenticadas deben producir una respuesta equivalente a **401 Unauthorized**, mientras que las solicitudes autenticadas sin permisos suficientes deben producir una respuesta equivalente a **403 Forbidden**. |
| **Questions** | ¿Cómo se administrarán los roles y permisos de propietarios, profesionales veterinarios y administradores? ¿Cómo se gestionará la expiración y renovación de credenciales? ¿Qué información podrá consultar cada rol? |
| **Issues** | La indisponibilidad temporal del proveedor de identidad puede afectar los procesos de inicio de sesión y renovación de credenciales. Debe evitarse que los detalles internos de autorización sean expuestos en las respuestas de error. |


#### **Scenario Refinement for Scenario 2 — Rendimiento de operaciones frecuentes**

| **Elemento** | **Descripción** |
|---|---|
| **Scenario(s)** | QAS01 |
| **Business Goals** | Permitir que propietarios y profesionales veterinarios utilicen las funcionalidades principales de VetPax sin retrasos que dificulten el seguimiento clínico y las actividades de cuidado. |
| **Relevant Quality Attributes** | Rendimiento |
| **Stimulus** | Un usuario realiza una operación frecuente, como consultar el historial clínico, registrar una atención, revisar una cita o consultar información de un paciente. |
| **Stimulus Source** | Propietario o profesional veterinario. |
| **Environment** | Operación normal del sistema con una carga dentro de los valores previstos. |
| **Artifact (if Known)** | Aplicación móvil o web, APIs RESTful, servicios backend y almacenamiento de datos. |
| **Response** | El backend procesa la solicitud utilizando operaciones stateless y consulta únicamente los recursos necesarios para completar la operación solicitada. |
| **Response Measure** | Al menos el **95% de las solicitudes de consulta y registro** debe completarse en un tiempo menor o igual a **2 segundos** bajo condiciones normales de operación. |
| **Questions** | ¿Qué operaciones presentan mayor costo de procesamiento? ¿Qué consultas requieren índices específicos en la base de datos? ¿Será necesario aplicar mecanismos de caché en determinadas consultas? |
| **Issues** | Consultas que involucren grandes volúmenes de información histórica pueden incrementar el tiempo de respuesta si no se optimizan los mecanismos de persistencia y recuperación de datos. |


#### **Scenario Refinement for Scenario 3 — Sincronización en tiempo real**

| **Elemento** | **Descripción** |
|---|---|
| **Scenario(s)** | QAS02 |
| **Business Goals** | Mantener actualizada la información relevante entre propietarios y profesionales veterinarios, facilitando la continuidad del seguimiento entre consultas. |
| **Relevant Quality Attributes** | Rendimiento, interoperabilidad |
| **Stimulus** | Un profesional veterinario registra o actualiza información clínica que debe ser conocida por otros usuarios autorizados conectados. |
| **Stimulus Source** | Profesional veterinario o servicio interno que confirma una actualización relevante. |
| **Environment** | Operación normal con uno o más clientes autorizados conectados a VetPax. |
| **Artifact (if Known)** | Servicios backend, mecanismo de comunicación mediante WebSockets, aplicación móvil y aplicación web. |
| **Response** | Una vez confirmada y persistida la modificación, el sistema genera el evento correspondiente y lo comunica mediante WebSockets a los clientes autorizados que se encuentren conectados. |
| **Response Measure** | Al menos el **95% de las actualizaciones enviadas en tiempo real** debe reflejarse en los clientes conectados en un tiempo menor o igual a **3 segundos** después de confirmarse el cambio. |
| **Questions** | ¿Cómo se gestionará la reconexión de clientes después de una pérdida temporal de conexión? ¿Cómo se garantizará que únicamente usuarios autorizados reciban cada evento? |
| **Issues** | Las conexiones persistentes incrementan la cantidad de recursos administrados por el backend. Los clientes desconectados no pueden depender exclusivamente de WebSockets para recuperar información actualizada. |


#### **Scenario Refinement for Scenario 4 — Disponibilidad de las funcionalidades principales**

| **Elemento** | **Descripción** |
|---|---|
| **Scenario(s)** | QAS03 |
| **Business Goals** | Mantener disponibles las funciones necesarias para consultar información clínica, tratamientos, citas y pacientes durante las actividades de seguimiento de las mascotas. |
| **Relevant Quality Attributes** | Disponibilidad |
| **Stimulus** | Un propietario o profesional veterinario solicita utilizar una de las funcionalidades principales de VetPax. |
| **Stimulus Source** | Propietario o profesional veterinario. |
| **Environment** | Operación normal y condición de falla de la base de datos principal. |
| **Artifact (if Known)** | Servicios backend, APIs y almacenamiento persistente. |
| **Response** | El sistema detecta la indisponibilidad de la persistencia, evita confirmar escrituras no realizadas y ejecuta el procedimiento de recuperación. Cuando existe infraestructura redundante, se contempla la conmutación a una instancia de respaldo; de lo contrario, se requiere restauración desde un respaldo válido. |
| **Response Measure** | Disponibilidad mensual objetivo del 99%. Adicionalmente, se registrarán el RTO y RPO observados durante pruebas de recuperación y se contrastarán con las metas definidas para la solución. |
| **Questions** | ¿Qué proveedor de base de datos se utilizará? ¿Ofrecerá réplica y failover? ¿Con qué frecuencia se realizarán respaldos? ¿Cómo se verificará la restauración? |
| **Issues** | Una base de datos lógica centralizada puede convertirse en un punto único de falla si no dispone de redundancia. Los respaldos reducen el riesgo de pérdida permanente, pero no evitan por sí mismos la interrupción del servicio. |

#### **Scenario Refinement for Scenario 5 — Escalabilidad**

| **Elemento** | **Descripción** |
|---|---|
| **Scenario(s)** | QAS06 |
| **Business Goals** | Permitir que VetPax incremente progresivamente la cantidad de propietarios, profesionales veterinarios, mascotas y clínicas sin requerir rediseñar las reglas principales del negocio. |
| **Relevant Quality Attributes** | Escalabilidad, rendimiento |
| **Stimulus** | Se incrementa la cantidad de usuarios que realizan operaciones simultáneas sobre los servicios de VetPax. |
| **Stimulus Source** | Crecimiento de usuarios y clínicas incorporadas a la plataforma. |
| **Environment** | Periodo de alta carga con múltiples usuarios concurrentes. |
| **Artifact (if Known)** | Servicios backend stateless, APIs, infraestructura de despliegue y almacenamiento de datos. |
| **Response** | Las instancias del backend pueden distribuir las solicitudes sin depender de estado de sesión almacenado localmente, permitiendo aumentar horizontalmente la capacidad disponible. |
| **Response Measure** | En una prueba de carga con al menos **500 usuarios concurrentes**, el **95% de las solicitudes** debe completarse en un tiempo menor o igual a **3 segundos**. |
| **Questions** | ¿Cuál será el mecanismo utilizado para distribuir las solicitudes entre instancias? ¿Qué componentes deberán escalar de manera independiente? ¿Cuál será el comportamiento de la persistencia ante el incremento de carga? |
| **Issues** | El escalamiento horizontal del backend no elimina posibles cuellos de botella en la base de datos, integraciones externas o conexiones persistentes utilizadas para comunicación en tiempo real. |


#### **Scenario Refinement for Scenario 6 — Mantenibilidad y sustitución de integraciones**

| **Elemento** | **Descripción** |
|---|---|
| **Scenario(s)** | QAS07 |
| **Business Goals** | Facilitar la evolución de VetPax y reducir el impacto técnico y económico de modificaciones futuras en tecnologías o proveedores externos. |
| **Relevant Quality Attributes** | Mantenibilidad, modificabilidad |
| **Stimulus** | El equipo sustituye el adaptador de notificaciones de Medication Treatment por una implementación compatible de prueba, o cambia un adaptador de persistencia manteniendo su contrato. |
| **Stimulus Source** | Equipo de desarrollo. |
| **Environment** | Actividades de mantenimiento o evolución del sistema. |
| **Artifact (if Known)** | Agregados de `VetPax.Domain`; puertos de `VetPax.Application`; adaptadores de `VetPax.Infrastructure`; registro de dependencias en `VetPax.Api`. |
| **Response** | El equipo sustituye el adaptador y su registro de dependencias conservando los contratos de aplicación, las invariantes del dominio y las operaciones de los bounded contexts no relacionados. |
| **Response Measure** | **0 archivos de `VetPax.Domain` modificados**, **0 reglas del dominio modificadas**, **0 dependencias de `VetPax.Domain` hacia `VetPax.Infrastructure`** y **sin regresiones en las pruebas seleccionadas**. Se registra el conjunto de archivos modificados antes y después del reemplazo. |
| **Questions** | ¿Qué contratos de integración cuentan con dobles de prueba? ¿Cómo se documenta el alcance del cambio y la ejecución de las pruebas de regresión? |
| **Issues** | Un cambio de contrato puede requerir modificaciones legítimas en aplicación; por ello, la medición se refiere a sustituciones compatibles, no a alteraciones funcionales del dominio. |


#### **Scenario Refinement for Scenario 7 — Manejo de fallos en servicios externos**

| **Elemento** | **Descripción** |
|---|---|
| **Scenario(s)** | QAS09 |
| **Business Goals** | Evitar que fallas temporales de servicios externos provoquen pérdida de información clínica o interrumpan funcionalidades de VetPax que no dependan directamente del proveedor afectado. |
| **Relevant Quality Attributes** | Confiabilidad, disponibilidad |
| **Stimulus** | Un proveedor externo presenta un timeout, indisponibilidad temporal o respuesta de error durante una operación. |
| **Stimulus Source** | Servicio externo integrado, como proveedor de identidad o servicio de notificaciones. |
| **Environment** | Operación normal con una falla temporal de una dependencia externa. |
| **Artifact (if Known)** | Adapter de integración, servicio de aplicación y mecanismo de procesamiento de eventos. |
| **Response** | El Adapter detecta y controla la falla, registra el incidente y devuelve un resultado controlado al componente solicitante. Cuando corresponda, los eventos pendientes de procesamiento se conservan para permitir su posterior reintento. |
| **Response Measure** | Ante una falla controlada de un servicio externo deben producirse **0 pérdidas de información previamente persistida**, y la falla no debe interrumpir módulos que no dependan del proveedor afectado. |
| **Questions** | ¿Cuántos reintentos se permitirán? ¿Qué intervalo existirá entre reintentos? ¿Cuándo una operación debe considerarse definitivamente fallida? ¿Cómo se informará al usuario cuando una integración no esté disponible? |
| **Issues** | Una política de reintentos excesiva puede aumentar la carga del sistema o del proveedor externo. También debe evitarse el procesamiento duplicado de eventos después de una recuperación. |


#### **Scenario Refinement for Scenario 8 — Interoperabilidad**

| **Elemento** | **Descripción** |
|---|---|
| **Scenario(s)** | QAS08 |
| **Business Goals** | Permitir que los diferentes productos digitales de VetPax intercambien información mediante mecanismos estandarizados y facilitar futuras integraciones. |
| **Relevant Quality Attributes** | Interoperabilidad |
| **Stimulus** | La aplicación móvil, aplicación web o un componente autorizado requiere consultar, registrar o actualizar información administrada por VetPax. |
| **Stimulus Source** | Aplicación móvil, aplicación web o integración autorizada. |
| **Environment** | Operación normal de los productos digitales. |
| **Artifact (if Known)** | APIs RESTful expuestas por el backend. |
| **Response** | El backend procesa la solicitud utilizando recursos y operaciones HTTP definidos y responde mediante representaciones estructuradas de los recursos solicitados. |
| **Response Measure** | El **100% de los servicios HTTP expuestos a los clientes de VetPax** debe utilizar el estilo RESTful y **JSON** como formato principal para el intercambio de información. |
| **Questions** | ¿Cómo se versionarán las APIs? ¿Cómo se administrarán cambios incompatibles en los contratos? ¿Qué información debe incluir la documentación OpenAPI? |
| **Issues** | Cambios no controlados en los contratos de las APIs pueden generar incompatibilidades entre las versiones de la aplicación móvil, aplicación web y backend. |


#### **Scenario Refinement for Scenario 9 — Integridad y trazabilidad de información clínica**

| **Elemento** | **Descripción** |
|---|---|
| **Scenario(s)** | QAS10 |
| **Business Goals** | Mantener información clínica confiable que permita reconstruir la evolución de una mascota e identificar las acciones realizadas por los usuarios autorizados. |
| **Relevant Quality Attributes** | Integridad, trazabilidad |
| **Stimulus** | Un usuario autorizado registra o modifica información clínica relacionada con una mascota. |
| **Stimulus Source** | Profesional veterinario o propietario autorizado, según el tipo de información registrada. |
| **Environment** | Operación normal durante el registro o actualización de información. |
| **Artifact (if Known)** | Servicios del dominio clínico y almacenamiento persistente. |
| **Response** | El sistema valida la operación, persiste la información y registra los datos necesarios para identificar el usuario responsable y el momento en que se realizó el cambio. Si la operación no puede completarse correctamente, no se conserva un estado parcial. |
| **Response Measure** | El **100% de los registros y modificaciones clínicas** debe almacenar como mínimo el identificador del usuario responsable y la **fecha y hora** de la operación. Las operaciones transaccionales deben completarse íntegramente o revertirse ante una falla. |
| **Questions** | ¿Qué modificaciones clínicas deben conservar historial de versiones? ¿Durante cuánto tiempo deben mantenerse los registros de trazabilidad? ¿Qué roles pueden consultar esta información? |
| **Issues** | La modificación o eliminación de información clínica debe considerar reglas adicionales de auditoría para evitar la pérdida de trazabilidad histórica. |


#### **Scenario Refinement for Scenario 10 — Independencia entre módulos y cambios de facetas técnicas**

| **Elemento** | **Descripción** |
|---|---|
| **Scenario(s)** | QAS15 |
| **Business Goals** | Mantener un backend sostenible y permitir que cada bounded context evolucione sin introducir cambios no justificados en otros dominios. |
| **Relevant Quality Attributes** | Modificabilidad, mantenibilidad, cohesión |
| **Stimulus** | Una modificación de la integración de notificaciones o de persistencia se introduce manteniendo el mismo contrato de aplicación. |
| **Stimulus Source** | Equipo de desarrollo. |
| **Environment** | Evolución del backend modular con pruebas automatizadas. |
| **Artifact (if Known)** | Proyectos `VetPax.Domain`, `VetPax.Application`, `VetPax.Infrastructure` y sus módulos internos. |
| **Response** | La modificación se mantiene en los adaptadores y en su configuración; las reglas y los agregados de dominio permanecen estables, y los casos de uso continúan utilizando puertos de aplicación. |
| **Response Measure** | **0 cambios en clases de `VetPax.Domain`**, **0 referencias directas Domain → Infrastructure**, **0 referencias directas entre submódulos de dominio**, y sin regresiones en las pruebas funcionales seleccionadas. |
| **Questions** | ¿Qué adaptadores admiten sustitución mediante dobles de prueba y qué conjuntos de pruebas permiten registrar la línea base? |
| **Issues** | Compartir proceso y base de datos no equivale a despliegue independiente; la independencia medida es lógica y de código, y las integraciones requieren contratos explícitos. |

Los escenarios refinados permiten establecer una relación explícita entre las necesidades de calidad identificadas inicialmente y las decisiones arquitectónicas obtenidas durante el Quality Attribute Workshop. Asimismo, proporcionan medidas verificables que posteriormente pueden utilizarse para evaluar si la arquitectura implementada responde a los niveles de calidad esperados para VetPax.

Las Questions e Issues registradas en cada escenario representan aspectos que deberán continuar evaluándose durante el diseño detallado, implementación y validación de la solución.

## 4.2. Strategic-Level Domain-Driven Design
### 4.2.1. EventStorming

Con el objetivo de obtener una primera representación integral del dominio de VetPax, se aplicó la técnica de EventStorming mediante un proceso incremental de descubrimiento y refinamiento. El modelado permitió representar los hechos relevantes del negocio, comprender su secuencia temporal, identificar situaciones problemáticas, reconocer eventos que producen cambios significativos en los procesos y posteriormente incorporar actores, comandos, políticas, modelos de lectura, sistemas externos y aggregates.

El proceso se desarrolló de manera progresiva, manteniendo como elemento central los Domain Events y agregando información conforme aumentaba la comprensión del dominio. Esta aproximación permitió evitar una descomposición prematura del sistema y conservar la relación entre los diferentes procesos relacionados con el seguimiento de mascotas geriátricas o con enfermedades crónicas.

Como resultado del EventStorming se identificaron agrupaciones preliminares asociadas a **IAM, Pet & Clinical Care, Medication, Appointments, Nutrition, Gamification y Clinic**. Estas agrupaciones permiten organizar visualmente el EventStorm final, pero no representan todavía Bounded Contexts definitivos. Su evaluación y delimitación se realiza posteriormente durante el proceso de Candidate Context Discovery.

### 1. Unstructured Exploration

La primera actividad consistió en una exploración no estructurada del dominio. En esta etapa se identificaron libremente los principales hechos que pueden ocurrir durante la operación de VetPax, expresándolos como **Domain Events** en tiempo pasado.

Entre los eventos identificados se encontraron el registro de usuarios y mascotas, el registro de atenciones clínicas, la actualización del historial clínico, el registro y actualización de tratamientos de medicación, la administración de dosis, la creación y modificación de planes de alimentación, la programación y modificación de citas veterinarias, la gestión de recordatorios y los cambios relacionados con el nivel de constancia del propietario.

El propósito de esta etapa fue capturar los hechos relevantes del negocio sin introducir todavía decisiones acerca de actores, componentes tecnológicos o límites entre áreas del dominio. De esta manera se obtuvo una visión inicial de los procesos que posteriormente serían organizados y refinados.

![EventStorming - Unstructured Exploration](feature/Chapter-4/EventStorming_1.jpg)

### 2. Timeline

Luego de identificar los Domain Events, estos fueron organizados de acuerdo con su secuencia lógica y temporal. Esta actividad permitió representar los principales recorridos del dominio y reconocer relaciones de precedencia, alternativas y consecuencias entre eventos.

Por ejemplo, el registro de una mascota precede al registro de información clínica; una cita veterinaria puede ser programada, reprogramada, cancelada o atendida; y un tratamiento de medicación puede ser registrado, actualizado y posteriormente generar el registro de dosis administradas.

También se diferenciaron las rutas alternativas. Una cita cancelada no debe generar una atención clínica asociada a esa reserva. En cambio, cuando el profesional veterinario realiza una consulta, registra la información clínica correspondiente en Pet & Clinical Care. Posteriormente, el profesional autorizado puede confirmar la cita como atendida en Appointment Management, conservando la relación entre la reserva y la atención efectivamente registrada.

La construcción del Timeline permitió pasar de una colección de eventos independientes a una representación coherente de los principales flujos del dominio.

![EventStorming - Timeline](feature/Chapter-4/EventStorming_2.jpg)

### 3. Pain Points / Hotspots

Sobre el Timeline se incorporaron los **Pain Points o Hotspots**, representando situaciones que generan dificultad, incertidumbre o riesgo durante los procesos identificados.

En el seguimiento clínico se reconocieron problemas relacionados con la dispersión o desactualización de la información entre consultas. En medication se identificaron dificultades para recordar las indicaciones del tratamiento, mantener actualizados los horarios cuando el tratamiento cambia y registrar consistentemente la administración de las dosis.

En appointments se señalaron situaciones como el olvido de citas y la necesidad de actualizar los recordatorios después de una reprogramación. De manera similar, en nutrition se consideró el riesgo de mantener recordatorios desactualizados cuando cambia el plan de alimentación.

En gamification también se identificó que el cálculo de constancia puede verse afectado si las actividades de cuidado o cumplimiento no son registradas correctamente.

Los Hotspots no fueron considerados eventos adicionales dentro del Timeline; se utilizaron como anotaciones sobre los puntos del flujo que requieren especial atención durante el posterior diseño del dominio.

![EventStorming - Pain Points and Hotspots](feature/Chapter-4/EventStorming_3.jpg)

### 4. Pivotal Events

Posteriormente se identificaron los **Pivotal Events**, es decir, aquellos eventos que representan cambios importantes de estado o transiciones relevantes dentro de los procesos de negocio.

Entre los eventos considerados como puntos relevantes se encuentran el registro de una mascota, el registro de una atención clínica, el registro de un tratamiento de medicación, el registro de un plan de alimentación, la programación de una cita veterinaria, la atención de una cita y la administración de una dosis.

También se consideraron eventos asociados con gamification, como el cálculo y actualización del nivel de constancia, debido a que representan la transición desde actividades realizadas por el propietario hacia la evaluación de su nivel de adherencia.

La identificación de estos puntos permitió reconocer zonas naturales de transición dentro del EventStorm. Sin embargo, estos límites no fueron considerados todavía como Bounded Contexts, debido a que su análisis corresponde a la posterior actividad de Candidate Context Discovery.

![EventStorming - Pivotal Events](feature/Chapter-4/EventStorming_4.jpg)

### 5. Commands & Actors

Una vez establecidos los eventos principales, se identificaron los **Commands** que provocan cambios en el dominio y los **Actors** responsables de iniciarlos.

El **Propietario** participa en acciones como registrar una mascota, programar o modificar una cita, registrar la administración de una dosis y gestionar determinadas acciones de seguimiento. El **Profesional veterinario** interviene principalmente en el registro de atenciones clínicas, tratamientos de medicación, planes de alimentación y la confirmación de citas atendidas. El **Administrador de clínica** participa en la gestión de información correspondiente a la clínica.

Asimismo, en IAM se identificaron acciones como registrar usuario, iniciar sesión y recuperar el acceso a una cuenta. Estas operaciones interactúan posteriormente con el sistema externo utilizado para la gestión de identidad.

Los Commands fueron redactados como acciones, mientras que sus resultados se mantuvieron representados mediante Domain Events en tiempo pasado. Las acciones que no son iniciadas directamente por una persona, sino que ocurren como consecuencia de otros eventos, fueron posteriormente asociadas a Policies.

![EventStorming - Commands and Actors](feature/Chapter-4/EventStorming_5.jpg)

### 6. Policies

A continuación se incorporaron las **Policies**, utilizadas para representar reglas de negocio que reaccionan ante un Domain Event y provocan la ejecución de otro Command.

En Pet & Clinical Care se incorporó una política asociada a la actualización del historial clínico después del registro de una atención. De esta manera, una atención clínica registrada puede activar la regla correspondiente y producir el Command necesario para actualizar el historial.

En Appointments se identificaron políticas para programar o reprogramar los recordatorios cuando una cita es creada o modificada. De manera equivalente, Medication y Nutrition contienen reglas que permiten mantener sincronizados los recordatorios con los tratamientos o planes vigentes.

También se identificaron políticas relacionadas con la entrega de notificaciones, que producen Commands de envío cuando un recordatorio debe ser comunicado al propietario.

Finalmente, en Gamification se incorporaron reglas para recalcular la constancia después de actividades relevantes, actualizar el nivel correspondiente y generar reconocimientos cuando se cumplen las condiciones definidas.

Las Policies permitieron representar de forma explícita comportamientos automáticos del dominio sin asignarlos artificialmente a un actor humano.

![EventStorming - Policies](feature/Chapter-4/EventStorming_6.jpg)

### 7. Read Models

Posteriormente se incorporaron los **Read Models**, que representan información preparada para ser consultada por los actores antes de tomar una decisión o ejecutar determinadas acciones.

Dentro de Pet & Clinical Care se consideraron vistas como **Patient List**, **Clinical Record View** y **Patient Evolution View**, utilizadas por el profesional veterinario para consultar la información disponible sobre una mascota y su evolución antes o durante el seguimiento clínico.

En Medication se incluyeron **Active Medication Treatment** y **Medication Schedule**, permitiendo al propietario conocer el tratamiento vigente y las dosis programadas. En Nutrition se incorporó **Current Feeding Plan**, que presenta las indicaciones vigentes del plan de alimentación.

Para Appointments se identificaron modelos como **Available Appointment Slots**, **Appointment Details** y **Veterinary Agenda**, que proporcionan información necesaria para programar, modificar o gestionar citas.

En Gamification se añadió **Constancy Progress**, mediante el cual el propietario puede consultar su nivel y progreso de constancia.

Los Read Models no representan modificaciones del estado del dominio y, por lo tanto, no generan por sí mismos nuevos Domain Events.

![EventStorming - Read Models](feature/Chapter-4/EventStorming_7.jpg)

### 8. External Systems

Durante el refinamiento del EventStorm también se identificaron sistemas externos necesarios para completar determinados procesos.

Para IAM se identificó **Keycloak** como External System encargado de soportar los procesos relacionados con identidad y acceso, incluyendo registro de usuarios, autenticación y recuperación de acceso.

Asimismo, se identificó **Firebase Cloud Messaging (FCM)** como sistema externo encargado de realizar la entrega de notificaciones correspondientes a recordatorios de citas, medicación y alimentación.

La programación, activación o actualización de los recordatorios continúa siendo responsabilidad del dominio de VetPax, mientras que el acto de entregar la notificación al dispositivo se delega a Firebase Cloud Messaging.

Elementos como WebSockets no fueron representados como External Systems dentro del EventStorm, debido a que corresponden a mecanismos técnicos de comunicación y no a sistemas externos participantes del dominio.

![EventStorming - External Systems](feature/Chapter-4/EventStorming_8.jpg)

### 9. Aggregates

Luego de comprender los Commands, Events y reglas involucradas, se incorporaron los **Aggregates**, utilizados para representar las unidades del dominio responsables de mantener estado y asegurar las reglas de consistencia asociadas a cada operación.

El Aggregate **Pet** recibe las operaciones relacionadas con el registro de una mascota. **Clinical Record** concentra las operaciones asociadas con el registro de atenciones y actualización de información clínica.

**Medication Treatment** representa el estado del tratamiento de medicación y las operaciones relacionadas con su registro, actualización y administración de dosis. De manera equivalente, **Feeding Plan** representa las reglas y estado correspondientes al plan de alimentación.

El Aggregate **Appointment** concentra el ciclo de vida de una cita veterinaria, incluyendo su programación, reprogramación, cancelación y atención.

Para las operaciones de programación y mantenimiento de recordatorios se utilizó **Reminder**, permitiendo centralizar las acciones relacionadas con recordatorios originados desde appointments, medication y nutrition. La entrega efectiva de las notificaciones permanece delegada a Firebase Cloud Messaging.

En Gamification, **Adherence** representa el estado asociado con el progreso y nivel de constancia, incluyendo su cálculo, actualización y generación de reconocimientos. Finalmente, **Clinic** mantiene las operaciones relacionadas con los datos administrables de la clínica.

La identificación de estos Aggregates permitió precisar qué objeto del dominio recibe cada Command y qué Domain Event se produce como resultado, sin utilizar los Aggregates como límites definitivos de Bounded Contexts.

![EventStorming - Aggregates](feature/Chapter-4/EventStorming_9.jpg)

### 10. EventStorming

Finalmente, todos los elementos identificados durante las etapas anteriores fueron integrados en un único EventStorm. La representación final incluye Domain Events, Commands, Actors, Policies, Read Models, External Systems, Aggregates, Pain Points y Pivotal Events, conservando las relaciones causales identificadas durante el proceso.

Para facilitar su lectura, el EventStorm final quedó organizado visualmente en las siguientes áreas preliminares del dominio:

- **IAM**, relacionado con la identidad, autenticación y recuperación de acceso.
- **Pet & Clinical Care**, relacionado con la mascota, las atenciones veterinarias y el historial clínico.
- **Medication**, relacionado con tratamientos de medicación, administración de dosis y seguimiento asociado.
- **Appointments**, relacionado con la programación y ciclo de vida de citas veterinarias.
- **Nutrition**, relacionado con los planes de alimentación y su seguimiento.
- **Gamification**, relacionado con el cálculo de constancia, progreso y reconocimientos.
- **Clinic**, relacionado con la información y gestión básica de la clínica veterinaria.

Estas áreas mantienen relaciones entre sí. Por ejemplo, una cita veterinaria atendida puede continuar con el registro de una atención clínica y también aportar información para la evaluación de constancia. De la misma manera, la administración de una dosis puede producir una actualización en el seguimiento de adherencia.

Medication, Nutrition y Appointments también interactúan con la gestión de recordatorios. Los eventos producidos en estas áreas pueden activar Policies que generan Commands sobre Reminder y, cuando corresponde realizar la entrega de una notificación, se solicita el envío mediante Firebase Cloud Messaging.

IAM actúa como soporte para controlar la identidad y acceso de los usuarios que participan en los diferentes procesos del dominio, mientras que Pet & Clinical Care mantiene la información clínica central requerida para el seguimiento de las mascotas.

La integración de estos elementos permitió obtener una visión de nivel general suficientemente detallada del dominio de VetPax y evidenciar las dependencias existentes entre sus diferentes procesos. El EventStorm resultante constituye el punto de partida para la siguiente actividad de **Candidate Context Discovery**, en la que estas agrupaciones serán evaluadas para determinar los límites y responsabilidades de los posibles Bounded Contexts.

![EventStorming - Final](feature/Chapter-4/EventStorming_10.jpg)


### 4.2.2. Candidate Context Discovery

A partir del EventStorm obtenido en la sección anterior, se realizó el proceso de **Candidate Context Discovery** con el propósito de identificar agrupaciones del dominio que presentaran responsabilidades, reglas y lenguaje suficientemente cohesionados como para ser considerados candidatos a Bounded Contexts.

Para este proceso se aplicó principalmente la técnica **look-for-pivotal-events**, utilizando los Pivotal Events previamente identificados para reconocer cambios significativos entre distintas responsabilidades del negocio. Esta técnica se complementó con **start-with-value**, evaluando qué partes del dominio aportan una capacidad diferenciada para el seguimiento continuo de mascotas geriátricas o con enfermedades crónicas.

Durante la sesión se revisaron progresivamente los Domain Events, Commands, Policies, Read Models, Aggregates y External Systems presentes en el EventStorm. En cada iteración se agruparon aquellos elementos que compartían un mismo propósito de negocio y un vocabulario relacionado, evitando utilizar únicamente criterios tecnológicos para establecer los límites.

Como resultado del proceso se identificaron siete candidate bounded contexts: **IAM, Pet & Clinical Care, Medication, Appointments, Nutrition, Gamification y Clinic**. Estos candidatos representan una primera propuesta de descomposición del dominio y serán posteriormente refinados mediante Domain Message Flows Modeling, Bounded Context Canvases y Context Mapping.

### 1. IAM

La primera agrupación identificada corresponde a **IAM (Identity and Access Management)**. Este candidate context concentra las operaciones relacionadas con el ciclo de identidad y acceso de los usuarios de VetPax.

Dentro de esta agrupación se encuentran los Commands asociados con el registro de usuarios, inicio de sesión y recuperación de acceso, junto con los Domain Events producidos como resultado de dichas acciones.

Durante el análisis se observó que estas responsabilidades poseen un propósito claramente diferenciado de las operaciones clínicas y de seguimiento de mascotas. Asimismo, las acciones de autenticación y recuperación se apoyan en **Keycloak** como External System.

Por estas razones, IAM fue separado de las capacidades funcionales relacionadas directamente con el cuidado veterinario. Su responsabilidad se limita a proporcionar identidad y control de acceso a los actores que posteriormente interactúan con los demás candidate contexts.

![Candidate Context Discovery - IAM](feature/Chapter-4/1.jpg)

### 2. Pet & Clinical Care

La segunda agrupación corresponde a **Pet & Clinical Care**, donde se concentran las capacidades relacionadas con la mascota y su información clínica.

En esta área se identificaron elementos como el registro de una mascota, el registro de una atención clínica, la consulta de pacientes y evolución clínica, así como la actualización del historial clínico.

Los Aggregates **Pet** y **Clinical Record** se encuentran estrechamente relacionados debido a que la información clínica se encuentra asociada a una mascota determinada. Asimismo, Domain Events como `Mascota registrada`, `Atención clínica registrada` e `Historial clínico actualizado` presentan una continuidad natural dentro del proceso de seguimiento veterinario.

El análisis de Pivotal Events permitió reconocer que el registro de una atención clínica representa un cambio importante dentro del proceso, debido a que genera nueva información que debe incorporarse al historial clínico.

Por ello, estos elementos fueron agrupados inicialmente dentro del candidate context **Pet & Clinical Care**, encargado de mantener la información central utilizada durante el seguimiento clínico de la mascota.

![Candidate Context Discovery - Pet & Clinical Care](feature/Chapter-4/2.jpg)

### 3. Medication

El candidate context **Medication** surgió al identificar un conjunto cohesionado de operaciones relacionadas con los tratamientos de medicación indicados para una mascota.

Esta agrupación comprende el registro y actualización de tratamientos, la información correspondiente a medicamentos, dosis y frecuencia, así como el registro de la administración de dosis por parte del propietario.

El Aggregate **Medication Treatment** concentra el estado principal de esta capacidad del dominio. Domain Events como `Tratamiento de medicación registrado`, `Tratamiento de medicación actualizado` y `Dosis de medicación administrada` evidencian un ciclo de vida propio que puede evolucionar independientemente de otras capacidades como citas o alimentación.

También se identifican interacciones con la gestión de recordatorios. Sin embargo, dichas interacciones no fueron consideradas suficientes para crear un candidate context independiente de recordatorios en esta etapa. Los recordatorios se mantienen asociados a la capacidad que los origina, mientras que su entrega mediante Firebase Cloud Messaging constituye una integración externa.

Por lo tanto, **Medication** fue identificado como candidate context debido a que concentra reglas específicas sobre tratamientos y seguimiento de la administración de medicación.

![Candidate Context Discovery - Medication](feature/Chapter-4/3.jpg)

### 4. Appointments

La siguiente agrupación identificada corresponde a **Appointments**, responsable del ciclo de vida de las citas veterinarias.

Dentro de este candidate context se agruparon Commands como programar, reprogramar, cancelar y marcar una cita como atendida. Estos Commands producen Domain Events como `Cita veterinaria programada`, `Cita veterinaria reprogramada`, `Cita veterinaria cancelada` y `Cita veterinaria atendida`.

El Aggregate **Appointment** representa el estado principal de esta capacidad, debido a que una cita puede evolucionar entre diferentes estados y debe mantener reglas de consistencia asociadas con su fecha, horario y estado actual.

La programación o modificación de una cita también puede originar acciones asociadas con sus recordatorios. Estas acciones permanecen vinculadas al proceso de Appointments, mientras que la entrega de las notificaciones se realiza mediante Firebase Cloud Messaging.

Asimismo, `CitaVeterinariaAtendida` fue considerado un Pivotal Event relevante porque representa la confirmación de que una cita programada fue efectivamente atendida. Esta confirmación corresponde al profesional veterinario autorizado y debe relacionarse con la atención clínica registrada en Pet & Clinical Care.

El evento puede ser utilizado por Adherence & Gamification como evidencia para evaluar la constancia del propietario, sin permitir que el cálculo de adherencia modifique o genere información clínica.

Estas características justificaron la identificación de **Appointments** como candidate bounded context independiente.

![Candidate Context Discovery - Appointments](feature/Chapter-4/4.jpg)

### 5. Nutrition

El candidate context **Nutrition** concentra las responsabilidades relacionadas con el plan de alimentación de la mascota.

Durante el EventStorming se identificaron Commands para registrar y actualizar un plan de alimentación, así como Domain Events como `Plan de alimentación registrado` y `Plan de alimentación actualizado`.

El Aggregate **Feeding Plan** mantiene la información vigente correspondiente a las indicaciones de alimentación. Además, el Read Model **Current Feeding Plan** permite al propietario consultar las indicaciones actualmente aplicables.

De manera similar a Medication, los cambios en el plan pueden requerir la actualización de recordatorios asociados. Sin embargo, estas acciones continúan considerándose parte del proceso de seguimiento del plan y no justifican por sí mismas la creación de un candidate context independiente.

La existencia de reglas y conceptos específicos vinculados con alimentación permitió separar esta capacidad de Medication, ya que ambos procesos pueden modificarse independientemente y utilizan información del negocio diferente.

Por ello se identificó **Nutrition** como candidate bounded context.

![Candidate Context Discovery - Nutrition](feature/Chapter-4/5.jpg)

### 6. Gamification

La sexta agrupación corresponde a **Gamification**, responsable de las capacidades utilizadas para representar la constancia y participación del propietario en el seguimiento de los cuidados de su mascota.

Esta agrupación incluye eventos provenientes de otras partes del dominio, como la administración de una dosis, la asistencia a una cita veterinaria o el cumplimiento de una actividad de cuidado.

Estos eventos pueden activar Policies que provocan el cálculo y posterior actualización del nivel de constancia. El Aggregate **Adherence** mantiene el estado relacionado con el progreso del propietario y permite producir eventos como `Nivel de constancia calculado`, `Nivel de constancia actualizado`, `Nuevo nivel de constancia alcanzado` y `Reconocimiento por nivel generado`.

La necesidad de consumir información producida por Medication, Appointments y otras actividades de cuidado evidencia que Gamification depende de otros candidate contexts, pero no implica que deba formar parte de ellos. Su propósito de negocio es distinto: transformar determinadas actividades de seguimiento en indicadores de constancia y reconocimiento.

Por este motivo, **Gamification** se identificó como un candidate bounded context propio.

![Candidate Context Discovery - Gamification](feature/Chapter-4/6.jpg)

### 7. Clinic

Finalmente, se identificó el candidate context **Clinic**, relacionado con la información propia de la clínica veterinaria.

En esta agrupación se encuentran las operaciones para mantener y actualizar la información de la clínica, utilizando el Aggregate **Clinic** y produciendo Domain Events como `Información de clínica actualizada`.

Esta responsabilidad se distingue de Pet & Clinical Care debido a que el primero concentra información clínica asociada con la mascota y sus atenciones, mientras que Clinic representa información propia de la organización veterinaria.

Aunque Clinic mantiene relaciones con otras capacidades, especialmente Pet & Clinical Care y Appointments, su información presenta un ciclo de vida y responsabilidad propios.

Por estas razones se consideró **Clinic** como un candidate bounded context independiente.

![Candidate Context Discovery - Clinic](feature/Chapter-4/7.jpg)

### Resultado del Candidate Context Discovery

Al finalizar la sesión se obtuvo la siguiente propuesta preliminar de candidate bounded contexts:

| Candidate Context | Responsabilidad principal |
|---|---|
| **IAM** | Identidad, autenticación y control de acceso de los usuarios. |
| **Pet & Clinical Care** | Gestión de la mascota, atenciones veterinarias, historial y evolución clínica. |
| **Medication** | Gestión y seguimiento de tratamientos de medicación y administración de dosis. |
| **Appointments** | Gestión del ciclo de vida de las citas veterinarias. |
| **Nutrition** | Gestión y seguimiento de los planes de alimentación. |
| **Gamification** | Cálculo de constancia, progreso, niveles y reconocimientos. |
| **Clinic** | Gestión de la información correspondiente a la clínica veterinaria. |

El proceso también permitió identificar relaciones preliminares entre los candidate contexts. 
**Appointment Management** se relaciona con **Pet & Clinical Care** para verificar la información del paciente y mantener la referencia a la atención clínica registrada por el profesional veterinario. La confirmación del estado de una cita no crea automáticamente una atención clínica.
**Medication** y **Appointments** pueden producir eventos utilizados por **Gamification** para calcular la constancia del propietario. Por su parte, **IAM** proporciona soporte de identidad y acceso para los actores que participan en las distintas capacidades del dominio.

Asimismo, las funcionalidades relacionadas con recordatorios aparecen en Medication, Appointments y Nutrition. Durante esta etapa se decidió no promoverlas a un candidate bounded context independiente, debido a que su significado y ciclo de vida se encuentran asociados principalmente con la capacidad de negocio que origina cada recordatorio. La interacción con Firebase Cloud Messaging corresponde a la entrega externa de las notificaciones y será considerada posteriormente al analizar las relaciones entre contexts.

La propuesta obtenida no representa todavía la versión definitiva de los Bounded Contexts. Los límites y dependencias identificados serán revisados en las siguientes actividades de diseño estratégico, especialmente mediante **Domain Message Flows Modeling**, **Bounded Context Canvases** y **Context Mapping**.

### 4.2.3. Domain Message Flows Modeling

Para esta sección, el objetivo del equipo fue visualizar cómo colaboran los Bounded Contexts
identificados en el Candidate Context Discovery (Pet & Clinical Care, Appointments, Medication,
Nutrition, Clinic, Adherence & Gamification e IAM) mediante comandos, eventos de dominio y
solicitudes sincrónicas, para resolver los principales casos de uso de VetPax. Se aplicó la técnica
de **Domain Storytelling** para describir estas interacciones, tanto humanas (dueño, veterinario)
como de sistemas (contextos, sistemas externos).


#### Historia A — Registro de Atención Clínica, Confirmación de Cita y Cálculo de Adherencia

1. El propietario asiste con su mascota a la cita veterinaria programada.
2. El profesional veterinario consulta la cita y la información disponible del paciente desde el Panel Web.
3. Después de realizar la evaluación clínica, el veterinario autorizado ejecuta el comando `RegistrarAtenciónClínica` en **Pet & Clinical Care**.
4. Pet & Clinical Care verifica la autorización, registra la información clínica y publica el evento `AtenciónClínicaRegistrada`.
5. El profesional veterinario confirma la finalización de la cita mediante el comando `MarcarCitaComoAtendida` en **Appointment Management**, incluyendo la referencia a la atención registrada.
6. Appointment Management verifica la relación entre la cita y la atención clínica, actualiza el estado de la reserva y publica `CitaVeterinariaAtendida`.
7. **Adherence & Gamification** consume el evento `CitaVeterinariaAtendida` y actualiza la constancia del propietario conforme a las reglas de negocio. El procesamiento debe evitar contabilizar repetidamente el mismo evento.
8. El backend comunica las actualizaciones relevantes a los clientes autorizados conectados.
9. El propietario puede consultar desde la App Móvil la atención registrada por el veterinario y su progreso de constancia.


![Storytelling 1](feature/Chapter-4/Storytelling1.png)

#### Historia B — Registro de Dosis de Medicación y Actualización de Adherencia

1. El dueño administra la dosis de medicación indicada a su mascota y lo registra desde la App Móvil.
2. La App Móvil envía el command `RegistrarDosisAdministrada` al contexto **Medication**.
3. Medication persiste la dosis administrada y publica el evento de dominio `DosisDeMedicacionAdministrada`.
4. Adherence & Gamification consume el evento `DosisDeMedicaciónAdministrada`, recalcula la constancia del propietario y verifica si el progreso alcanza el umbral establecido para un nuevo nivel.
5. Solo si se produce un ascenso de nivel, Adherence & Gamification publica `PropietarioAscendióDeNivel` y solicita el envío de la notificación de reconocimiento mediante Firebase Cloud Messaging.
6. Firebase Cloud Messaging entrega la notificación push a la App Móvil.
7. La App Móvil muestra al dueño el nuevo nivel alcanzado.

![Storytelling 2](feature/Chapter-4/Storytelling2.png)

#### Historia C — Prescripción de Plan Nutricional con Recordatorio Automático

1. El veterinario revisa el diagnóstico de la mascota y prescribe un plan de alimentación personalizado desde el Panel Web.
2. El Panel Web envía el command `PrescribirPlanNutricional` al contexto **Nutrition**.
3. Nutrition crea el plan nutricional, lo persiste y publica el evento `PlanNutricionalRegistrado`.
4. Una policy interna del contexto evalúa continuamente los horarios de alimentación: al llegar el horario correspondiente, genera el evento `RecordatorioDeAlimentacionGenerado`.
5. Nutrition despacha la notificación correspondiente a través de **Firebase Cloud Messaging**.
6. Firebase Cloud Messaging entrega el recordatorio de alimentación a la App Móvil del dueño.

![Storytelling 3](feature/Chapter-4/Storytelling3.png)

#### Historia D — Registro de Mascota y Agendamiento de la Primera Cita

1. El dueño registra a su mascota geriátrica o con enfermedad crónica desde la App Móvil.
2. La App Móvil envía el command `RegistrarMascota` al contexto **Pet & Clinical Record**.
3. Pet & Clinical Record persiste el perfil de la mascota y publica el evento `MascotaRegistrada`.
4. Con la mascota ya registrada, la App Móvil envía el command `AgendarCitaVeterinaria` al contexto **Appointment**.
5. Appointment Management valida la disponibilidad, registra la cita en estado "Programada" y publica `CitaVeterinariaProgramada`.
6. El sistema solicita de manera desacoplada la sincronización de la cita con el servicio externo de calendario.
7. Si el calendario externo no está disponible, la reserva interna permanece registrada y se conserva la solicitud de sincronización pendiente para un reintento posterior.
8. La App Móvil confirma al propietario que la cita fue programada en VetPax, diferenciando ese resultado del estado de sincronización con el calendario externo.


![Storytelling 4](feature/Chapter-4/Storytelling4.png)

### 4.2.4. Bounded Context Canvases

La definición detallada de cada Bounded Context Canvas permitió consolidar el diseño de los contextos identificados a partir de los siete flujos del EventStorming de **VetPax**. En cada canvas se establecieron los criterios de diseño necesarios para garantizar que los bounded contexts generen valor, operen de forma independiente y contribuyan a reducir la complejidad general de la solución: su propósito, su clasificación estratégica, los roles que cumple dentro del dominio, los mensajes que recibe y emite, el lenguaje ubicuo que utiliza y las decisiones de negocio, supuestos, métricas y preguntas abiertas que lo rodean.

Se utilizó la plantilla *Bounded Context Canvas v5* de DDD Crew. En las secciones de comunicación de entrada y salida, los post-its **verdes** representan actores o contextos colaboradores, los **azules** comandos o consultas, los **naranjas** eventos de dominio y los **morados** decisiones de negocio.

La siguiente tabla resume la clasificación estratégica de los siete contextos:

| Bounded Context | Subdominio | Modelo de negocio | Evolución | Roles de dominio |
| --- | --- | --- | --- | --- |
| Pet & Clinical Care | Core | Revenue Generator / Engagement | Custom Built | Execution, Audit |
| Appointment Management | Supporting | Engagement Creator | Custom Built | Execution |
| Medication Treatment | Core | Engagement Creator | Custom Built | Execution |
| Nutrition Management | Core | Revenue Generator / Engagement | Custom Built | Specification, Execution |
| Clinic Management | Supporting | Cost Reduction | Custom Built | Specification |
| Adherence & Gamification | Core | Engagement Creator | Custom Built | Analysis |
| Identity & Access Management (IAM) | Generic | Compliance / Security | Commodity | Enforcer |


#### Pet & Clinical Care

![Canvas Pet & Clinical Care](./feature/Chapter-4/canvas-pet-clinical-care.png)


Este contexto tiene como propósito registrar el perfil de cada mascota y mantener su historial clínico longitudinal y trazable (atenciones, diagnósticos, tratamientos y evolución), de modo que el tratamiento tenga continuidad aunque el dueño cambie de veterinaria. Se clasifica como subdominio **core**, ya que la continuidad clínica es la base de la propuesta de valor de VetPax, y su rol es el de *Execution Context* y *Audit Context* por la trazabilidad que ofrece.

- **Comunicación de entrada:** los comandos `RegistrarMascota` y `RegistrarAtenciónClínica`, y las consultas `ConsultarHistorialClínico` y `ConsultarEvoluciónClínica`, iniciados por el dueño y el veterinario, con los permisos validados por IAM.
- **Comunicación de salida:** los eventos `MascotaRegistrada`, `AtenciónClínicaRegistrada` e `HistorialClínicoActualizado`, y el suministro del identificador de la mascota y de los pacientes a Appointment Management, Medication Treatment, Nutrition Management y Clinic Management.
- **Decisiones de negocio:** toda mascota debe estar asociada a la cuenta de un propietario; únicamente un profesional veterinario autorizado puede registrar y validar atenciones clínicas; el registro debe identificar al profesional responsable y la fecha de atención; los propietarios pueden consultar el historial de sus mascotas, pero no registrar diagnósticos ni modificar las atenciones profesionales.
- **Preguntas abiertas:** qué indicadores clínicos se comparan en la evolución, cómo se vincula una mascota con una clínica, si el dueño puede ver notas internas del veterinario y si el borrado de mascotas es lógico o físico.

#### Appointment Management

![Canvas Appointment Management](./feature/Chapter-4/canvas-appointment-management.png)

Su propósito es gestionar la programación, reprogramación, cancelación y atención de las citas de control veterinario, manteniendo la agenda de cada veterinario sin conflictos de horario. Es un subdominio de **soporte** con rol de *Execution Context*: no diferencia por sí mismo a VetPax, pero es necesario para sostener el seguimiento continuo y genera evidencia de cumplimiento para el sistema de gamificación.

- **Comunicación de entrada:** los comandos `AgendarCitaVeterinaria`, `ReprogramarCita`, `CancelarCita` y `MarcarCitaComoAtendida`, y la consulta `ConsultarAgenda`, iniciados por el dueño y el veterinario; además consume los horarios de atención publicados por Clinic Management.
- **Comunicación de salida:** los eventos `CitaVeterinariaProgramada`, `CitaVeterinariaReprogramada`, `CitaVeterinariaCancelada` y `CitaVeterinariaAtendida`; este último es consumido por Adherence & Gamification. También solicita la sincronización de citas confirmadas al servicio externo de calendario.
- **Decisiones de negocio:** una reserva no puede generar conflictos de horario; el propietario puede agendar, cancelar o reprogramar citas conforme a las reglas establecidas; únicamente un profesional veterinario autorizado puede confirmar que una cita fue atendida; dicha confirmación debe conservar la relación con la atención clínica efectivamente registrada; una cita atendida o cancelada no puede modificarse mediante las operaciones habituales de reprogramación.
- **Preguntas abiertas:** si la duración de la cita es fija o variable, si el dueño elige veterinario o solo clínica, qué contexto genera el recordatorio de cita y con cuánta anticipación puede cancelarse.

#### Medication Treatment

![Canvas Medication Treatment](./feature/Chapter-4/canvas-medication-treatment.png)

Este contexto gestiona los tratamientos de medicación activos de cada mascota, programa los recordatorios de dosis y registra la administración de cada dosis por parte del dueño. Es un subdominio **core** con rol de *Execution Context*, ya que la adherencia a la medicación es el núcleo del problema que VetPax busca resolver.

- **Comunicación de entrada:** los comandos `ActivarRecordatoriosDeMedicación`, `GenerarRecordatorioDeMedicación` (disparado por una policy al alcanzar el horario de una dosis pendiente) y `RegistrarDosisAdministrada`, y la consulta `ConsultarTratamientos`.
- **Comunicación de salida:** los eventos `RecordatoriosDeMedicaciónActivados`, `RecordatorioDeMedicaciónGenerado` y `DosisDeMedicaciónAdministrada`; este último es consumido por Adherence & Gamification. La entrega del recordatorio se realiza mediante Firebase Cloud Messaging.
- **Decisiones de negocio:** únicamente el profesional veterinario autorizado registra o modifica las indicaciones clínicas de un tratamiento de medicación; el propietario puede activar recordatorios y registrar la administración de dosis previamente prescritas; una dosis no puede registrarse dos veces; una dosis debe pertenecer a un tratamiento activo; el registro de cumplimiento realizado por el propietario no equivale a una nueva prescripción.
- **Preguntas abiertas:** quién crea el plan de medicación, qué ocurre si se omite una dosis, si el dueño puede ajustar horarios sin el veterinario y cuántos reintentos se realizan si falla la notificación.

#### Nutrition Management

![Canvas Nutrition Management](./feature/Chapter-4/canvas-nutrition-management.png)

Permite que el veterinario prescriba y actualice planes de alimentación personalizados según la condición de la mascota, y genera recordatorios de alimentación para el dueño. Es un subdominio **core** con roles de *Specification Context* (define el plan) y *Execution Context* (genera los recordatorios), y sustenta las funcionalidades premium de dietas avanzadas del modelo freemium.

- **Comunicación de entrada:** los comandos `PrescribirPlanNutricional`, `ActualizarPlanNutricional` y `GenerarRecordatorioDeAlimentación`, y la consulta `ConsultarPlanActivo`, con la mascota como referencia proveniente de Pet & Clinical Care.
- **Comunicación de salida:** los eventos `PlanNutricionalRegistrado`, `PlanNutricionalActualizado` y `RecordatorioDeAlimentaciónGenerado`, con entrega de notificaciones mediante Firebase Cloud Messaging.
- **Decisiones de negocio:** solo el veterinario prescribe planes nutricionales; cantidad y frecuencia deben ser valores válidos; un plan inactivo no genera notificaciones.
- **Preguntas abiertas:** si los planes avanzados serán exclusivos de la suscripción premium, si se registrará el cumplimiento de cada comida, si habrá un catálogo de alimentos y si se conservará el historial de planes anteriores.

#### Clinic Management

![Canvas Clinic Management](./feature/Chapter-4/canvas-clinic-management.png)

Administra la información institucional de cada veterinaria (datos generales y horarios de atención) y ofrece al veterinario el listado de los pacientes vinculados a su clínica. Es un subdominio de **soporte** con rol de *Specification Context*, porque define las condiciones (horarios) bajo las cuales otros contextos operan, y su modelo de negocio es la reducción de costos operativos de las veterinarias.

- **Comunicación de entrada:** los comandos `ActualizarPerfilDeClínica` y las consultas `ConsultarPacientesDeLaClínica` y `ConsultarPerfilDeClínica`, iniciados por el administrador de la veterinaria y el veterinario.
- **Comunicación de salida:** el evento `PerfilDeClínicaActualizado`, cuyos horarios de atención son utilizados por Appointment Management durante el agendamiento.
- **Decisiones de negocio:** solo el administrador modifica el perfil de la clínica; los horarios registrados deben ser consistentes; un veterinario solo ve los pacientes de su propia clínica.
- **Preguntas abiertas:** dónde se gestiona la suscripción de la clínica, si puede haber varios administradores, cómo se vincula un paciente a la clínica y si existen sedes con horarios distintos.

#### Adherence & Gamification

![Canvas Adherence & Gamification](./feature/Chapter-4/canvas-adherence-gamification.png)

Evalúa la constancia del dueño en los controles y tratamientos de su mascota, calcula su nivel (Bronce, Plata u Oro) y reconoce sus ascensos para incentivar la adherencia. Es un subdominio **core** con rol de *Analysis Context*, pues no ejecuta operaciones clínicas sino que analiza el cumplimiento generado en otros contextos; constituye el principal diferenciador de VetPax frente a un simple registro de historiales.

- **Comunicación de entrada:** los eventos `CitaVeterinariaAtendida` (de Appointment Management) y `DosisDeMedicaciónAdministrada` (de Medication Treatment), los comandos internos `CalcularAdherencia` y `ActualizarNivel`, y la consulta `ConsultarNivelDeConstancia` del dueño.
- **Comunicación de salida:** los eventos `AdherenciaCalculada`, `NivelDeConstanciaActualizado`, `PropietarioAscendióDeNivel` y `ReconocimientoEnviado`, con entrega de la notificación de ascenso mediante Firebase Cloud Messaging.
- **Decisiones de negocio:** el nivel se asigna según los umbrales vigentes; sin datos suficientes no existe un nivel definitivo; solo un ascenso genera notificación.
- **Preguntas abiertas:** cuáles son los umbrales de cada nivel, si un dueño puede descender de nivel, qué periodo se evalúa y si el cumplimiento de la alimentación cuenta como evidencia.

#### IAM (Identity & Access Management)

![Canvas IAM](./feature/Chapter-4/canvas-iam.png)

Gestiona el registro de cuentas, la autenticación y la autorización basada en roles (dueño de mascota, veterinario y administrador de veterinaria), delegando la gestión de identidad en Keycloak. Es un subdominio **genérico** de tipo *commodity* con rol de *Enforcer Context*: su funcionalidad es ajena a la operación clínica, por lo que se justifica separarlo para que las políticas de seguridad evolucionen de forma independiente.

- **Comunicación de entrada:** los comandos `RegistrarCuenta`, `AutenticarUsuario` y `ValidarPermisosSegúnRol`, iniciados por los tres tipos de usuario.
- **Comunicación de salida:** los eventos `CuentaDeUsuarioCreada` y `UsuarioAutenticado`, y la emisión de la identidad y los roles hacia todos los bounded contexts, apoyada en Keycloak.
- **Decisiones de negocio:** todo usuario debe autenticarse para operar; el acceso depende del rol asignado; los cambios de rol se aplican en la siguiente sesión.
- **Preguntas abiertas:** si un usuario puede tener varios roles, si se implementará autenticación multifactor, cómo se da de alta al veterinario en su clínica y cuál es el tiempo de expiración de la sesión.

---

### 4.2.5. Context Mapping

El proceso de Context Mapping permitió representar las relaciones estructurales y los contratos de integración entre los bounded contexts definidos en VetPax. Mientras que los Bounded Context Canvases detallan cada contexto de manera aislada, el Context Map ofrece una visión sistémica de cómo colaboran e intercambian información dentro de los límites de la solución, identificando qué contexto es *upstream* (proveedor) y cuál es *downstream* (consumidor) en cada relación.

Para su elaboración se aplicaron preguntas de exploración sugeridas en Domain-Driven Design, adaptadas al dominio de VetPax:

- ¿Qué contexto es dueño de la información de la mascota y cuáles dependen de ella para operar?
- ¿Qué eventos de un contexto constituyen evidencia para el cálculo de otro?
- ¿Qué integraciones con servicios de terceros deben aislarse para no contaminar el modelo de dominio?
- ¿Qué ocurre si un proveedor externo (identidad, notificaciones, calendario) debe ser reemplazado?

A partir de este análisis se identificaron y aplicaron los siguientes patrones de relación:

- **Customer/Supplier**, en la relación de **Pet & Clinical Care** con **Appointment Management, Medication Treatment, Nutrition Management y Clinic Management**, donde Pet & Clinical Care actúa como *supplier* al proveer el identificador y los datos de la mascota y de los pacientes vinculados. De igual forma, **Clinic Management** actúa como *supplier* de **Appointment Management** al proveer los horarios de atención de la clínica mediante el evento `PerfilDeClínicaActualizado`. Al pertenecer todos los contextos al mismo equipo, los contextos *customer* pueden negociar directamente los datos que necesitan.
- **Open Host Service (OHS) y Published Language**, en el contexto **IAM**, que expone un mecanismo estandarizado de autenticación y autorización basado en roles (dueño de mascota, veterinario y administrador de veterinaria), consumido por el resto de contextos para proteger sus operaciones. Los contextos consumidores adoptan el modelo de identidad y roles definido por IAM sin imponer el suyo (**Conformist**).
- **Event-Driven Consistency**, en la propagación de los eventos `CitaVeterinariaAtendida` (publicado por Appointment Management) y `DosisDeMedicaciónAdministrada` (publicado por Medication Treatment), ambos consumidos por **Adherence & Gamification** como evidencia de cumplimiento para recalcular la adherencia y el nivel de constancia del dueño. Adherence & Gamification se comporta como *conformist* frente al contrato de dichos eventos, lo que evita acoplar los contextos clínicos a la lógica de gamificación.
- **Anticorruption Layer (ACL)**, mediante adaptadores en la capa de infraestructura, en la integración de **IAM** con **Keycloak**, de **Medication Treatment, Nutrition Management y Adherence & Gamification** con **Firebase Cloud Messaging** para el envío de notificaciones push, y de **Appointment Management** con el **servicio externo de calendario**. Esto aísla el modelo de dominio de los contratos de cada proveedor y permite reemplazarlos sin afectar el núcleo del sistema, de acuerdo con las decisiones de Ports and Adapters y aislamiento de proveedores de las iteraciones 1 y 4 del ADD.

#### Límites de datos y contratos entre bounded contexts

Los siete bounded contexts de VetPax representan límites lógicos de responsabilidad dentro de un backend modular. Aunque sus datos de negocio puedan almacenarse en una misma base de datos física, cada contexto mantiene la propiedad de sus estructuras de persistencia y controla las operaciones que modifican su información.

La comunicación síncrona entre contextos se realiza mediante interfaces o contratos de aplicación definidos por el contexto proveedor. La comunicación asíncrona se contempla para propagar eventos de dominio relevantes que otros contextos necesitan consumir. El Context Map expresa los contratos del diseño; la implementación de cada canal se verifica independientemente en la capa de infraestructura.

Por ejemplo, Appointment Management puede verificar la existencia de una mascota utilizando un contrato provisto por Pet & Clinical Care, pero no debe insertar ni modificar directamente sus registros clínicos.

Asimismo, Adherence & Gamification consume eventos provenientes de Appointment Management y Medication Treatment para calcular la constancia, sin modificar las tablas ni las reglas de negocio de dichos contextos.

Las referencias entre contextos se mantienen mediante identificadores y contratos explícitos. Cada contexto es responsable de validar sus propias reglas de negocio y de mantener la consistencia de sus datos.

Esta separación lógica reduce el acoplamiento entre módulos, aunque no elimina la dependencia compartida sobre la disponibilidad y capacidad de la infraestructura de almacenamiento.

**Verificación de los límites mediante contratos.** En el backend de VetPax, los módulos están organizados dentro de un único despliegue ASP.NET Core. Las interfaces de aplicación permiten consultar datos de otro contexto sin incorporar sus agregados ni escribir directamente en sus tablas; los adaptadores se encargan de resolver las consultas. Entre los contratos identificados están `IAppointmentPatientPort`, `IAppointmentClinicPort`, `IAppointmentClinicalAttentionPort`, `IClinicalRelationshipPort`, `IClinicPatientsProvider`, `IPetClinicPatientReadPort`, `IMedicationPatientPort`, `IMedicationVeterinarianPort`, `INutritionPatientPort` y `INutritionVeterinarianPort`. Los eventos de dominio representan la colaboración asíncrona cuando un hecho del negocio interesa a otro contexto.

**Límites de propiedad de los agregados.** `ClinicalRecord` no pertenece a Appointment Management; este solo confirma el estado de la cita después de comprobar la referencia clínica. `MedicationPlan` no pertenece a Adherence & Gamification; este consume la evidencia de administración, sin modificar la dosis prescrita. `Clinic` conserva su horario institucional; Appointment Management consulta la disponibilidad bajo el contrato de aplicación, sin cambiar el perfil de la clínica. La identidad global proviene de IAM, pero la autorización de un paciente exige además relaciones de negocio activas.

La siguiente tabla detalla cada relación del Context Map:

| N.º | Upstream | Downstream | Patrón | Mensaje o contrato | Tipo |
| --- | --- | --- | --- | --- | --- |
| 1 | Keycloak (externo) | IAM | Anticorruption Layer | Identidad, credenciales y roles del usuario | Síncrona |
| 2 | IAM | Todos los contextos | Open Host Service, Published Language (downstream: Conformist) | Identidad autenticada y roles | Síncrona |
| 3 | Pet & Clinical Care | Appointment Management | Customer/Supplier | Identificador de la mascota | Síncrona |
| 4 | Pet & Clinical Care | Medication Treatment | Customer/Supplier | Identificador de la mascota | Síncrona |
| 5 | Pet & Clinical Care | Nutrition Management | Customer/Supplier | Identificador de la mascota | Síncrona |
| 6 | Pet & Clinical Care | Clinic Management | Customer/Supplier | Pacientes vinculados a la clínica | Síncrona |
| 7 | Clinic Management | Appointment Management | Customer/Supplier, Published Language | `PerfilDeClínicaActualizado` (horarios de atención) | Asíncrona |
| 8 | Appointment Management | Adherence & Gamification | Event-Driven Consistency (downstream: Conformist) | `CitaVeterinariaAtendida` | Asíncrona |
| 9 | Medication Treatment | Adherence & Gamification | Event-Driven Consistency (downstream: Conformist) | `DosisDeMedicaciónAdministrada` | Asíncrona |
| 10 | Medication Treatment, Nutrition Management, Adherence & Gamification | Firebase Cloud Messaging (externo) | Anticorruption Layer | Recordatorios de medicación y alimentación, notificación de ascenso | Síncrona |
| 11 | Appointment Management | Servicio de calendario (externo) | Anticorruption Layer | Sincronización de citas confirmadas | Síncrona |

**Correspondencia del Context Map con los contratos de aplicación**

| Contexto consumidor | Contexto propietario de los datos | Contrato de integración del backend | Información intercambiada | Límite de responsabilidad |
|---|---|---|---|---|
| Pet & Clinical Care | Clinic Management / IAM | `IClinicalAuthorizationPort`, `IClinicalRelationshipPort` | Vinculación activa profesional–clínica y clínica–paciente; identidad | No crea usuarios, clínicas ni autorizaciones permanentes con el rol JWT. |
| Pet & Clinical Care | Appointment Management | `IClinicalAppointmentLinkPort` | Relación por identificadores entre cita y atención | No marca citas como atendidas ni actualiza la agenda. |
| Appointment Management | Pet & Clinical Care | `IAppointmentPatientPort`, `IAppointmentClinicalAttentionPort` | Mascota, titularidad y existencia de atención clínica | No crea ni modifica registros clínicos. |
| Appointment Management | Clinic Management | `IAppointmentClinicPort` | Disponibilidad institucional y relación de profesionales | No modifica los horarios de la clínica. |
| Clinic Management | Pet & Clinical Care | `IClinicPatientsProvider`, `IPetClinicPatientReadPort` | Listado de pacientes vinculados | No escribe en los historiales clínicos. |
| Medication Treatment | Pet & Clinical Care / Clinic Management | `IMedicationPatientPort`, `IMedicationVeterinarianPort`, `IMedicationClinicalContextPort` | Titularidad, permisos y contexto clínico | No modifica mascotas, afiliaciones clínicas ni atenciones. |
| Nutrition Management | Pet & Clinical Care / Clinic Management | `INutritionPatientPort`, `INutritionVeterinarianPort` | Propietario y autorización de prescripción | No modifica tratamientos farmacológicos ni historial clínico. |
| Adherence & Gamification | Appointment Management / Medication Treatment | Eventos de cita atendida y dosis administrada; adaptación mediante `AdherenceSourceEventMapper` | Evidencias de cumplimiento | No modifica citas ni administraciones; evita contabilizar dos veces un mismo evento. |

La tabla distingue **contratos de consulta presentes en la capa de aplicación** de los **eventos que forman parte del lenguaje de integración**. Un contrato de lectura no otorga propiedad de datos al consumidor. La implementación de los adaptadores queda fuera de las entidades de dominio y no transforma a los bounded contexts en microservicios independientes.

![Context Map de VetPax](./feature/Chapter-4/4.2.5-context-map.png)

El Context Map resultante refleja a **Pet & Clinical Care** como el contexto central de VetPax, del cual dependen estructuralmente Appointment Management, Medication Treatment, Nutrition Management y Clinic Management para operar con datos fiables de la mascota. **Pet & Clinical Care, Medication Treatment, Nutrition Management y Adherence & Gamification** conforman los subdominios *core* que diferencian la propuesta de valor: el seguimiento clínico-nutricional continuo y la motivación de la constancia del dueño. **Appointment Management y Clinic Management** operan como subdominios de soporte que organizan la agenda y la información institucional de las veterinarias, mientras que **IAM** actúa como subdominio genérico transversal que provee seguridad a toda la solución.

Esta organización responde directamente a la decisión de organización modular orientada al dominio adoptada en la iteración 5 del ADD y refuerza los atributos de calidad de mantenibilidad e interoperabilidad, ya que cada contexto puede evolucionar de forma independiente y las integraciones externas quedan encapsuladas. Por último, WebSockets, al ser un mecanismo técnico de comunicación en tiempo real y no una capacidad del dominio, no se representa como relación entre contextos.

---

## 4.3. Software Architecture

La arquitectura de software de VetPax se documenta siguiendo el modelo C4, que describe el sistema en niveles sucesivos de detalle: el ecosistema completo (System Landscape), el sistema y su entorno (Context), las aplicaciones y almacenes de datos que lo componen (Container) y su despliegue en infraestructura (Deployment). Los diagramas emplean Structurizr DSL como medio de representación y recogen las decisiones del proceso ADD: separación hexagonal de las responsabilidades (iteración 1), autenticación con Keycloak (iteración 2), canal de actualización en tiempo real previsto (iteración 3), procesamiento desacoplado de recordatorios (iteración 4), monolito modular (iteración 5) y criterios de disponibilidad y recuperación (iteraciones 6 a 9).

### 4.3.1. Software Architecture System Landscape Diagram

*Expone el ecosistema completo donde nuestro sistema interactúa con múltiples sistemas externos, identificando dependencias y límites organizacionales.*

El System Landscape Diagram incluye todos los sistemas de la solución, las personas que interactúan con ellos y los sistemas externos de los que dependen. Además de la **plataforma VetPax** (aplicación móvil, panel web y API), el ecosistema contempla la **VetPax Landing Page**, un sitio informativo independiente donde el visitante conoce la propuesta de valor y registra su interés; la arquitectura contempla la captación de interesados mediante un contrato específico y la navegación hacia los productos correspondientes; el envío efectivo de los registros depende de la integración implementada en la Landing Page y su API.

**Personas**

| Persona | Descripción |
| --- | --- |
| Dueño de mascota | Dueño de una mascota geriátrica o con enfermedad crónica. Gestiona su historial, citas, medicación y dieta desde la aplicación móvil. |
| Veterinario | Registra atenciones clínicas, prescribe planes de dieta y gestiona su agenda de citas desde el panel web. |
| Administrador de veterinaria | Configura el perfil y los horarios de atención de la clínica desde el panel web. |
| Visitante | Persona interesada en conocer VetPax que registra su interés en la landing page. |

**Sistemas**

| Sistema | Tipo | Descripción |
| --- | --- | --- |
| VetPax | Sistema propio | Plataforma de seguimiento clínico-nutricional continuo para mascotas geriátricas o con enfermedades crónicas. |
| VetPax Landing Page | Sistema propio | Sitio informativo con propuesta de valor y acceso a los productos; la captación de interesados está prevista en TS11. |
| Keycloak | Sistema externo | Proveedor de identidad: registro, autenticación y control de acceso basado en roles. |
| Firebase Cloud Messaging | Sistema externo | Servicio de notificaciones push para recordatorios de medicación, alimentación, citas y reconocimientos. |
| Servicio de calendario | Sistema externo | Servicio donde se sincronizan las citas confirmadas del veterinario. |

![System Landscape Diagram](./feature/Chapter-4/4.3.1-system-landscape.png)

### 4.3.2. Software Architecture Context Level Diagrams

El System Context Diagram se enfoca únicamente en la **plataforma VetPax**, dejando fuera la landing page, y muestra cómo cada tipo de usuario se relaciona con ella y con qué sistemas externos se comunica. Este nivel permite comprender el alcance del sistema y sus dependencias sin entrar en detalles técnicos.

| Origen | Destino | Interacción |
| --- | --- | --- |
| Dueño de mascota | VetPax | Usa la plataforma desde la aplicación móvil. |
| Veterinario | VetPax | Usa la plataforma desde el panel web. |
| Administrador de veterinaria | VetPax | Usa la plataforma desde el panel web. |
| VetPax | Keycloak | Autentica usuarios y valida roles. |
| VetPax | Firebase Cloud Messaging | Envía notificaciones push de recordatorios y reconocimientos. |
| Firebase Cloud Messaging | Dispositivo del propietario | Entrega las notificaciones push solicitadas por VetPax. |
| VetPax | Servicio de calendario | Sincroniza las citas confirmadas. |

Las dependencias externas reflejan los atributos de calidad de seguridad (el control de acceso se delega en Keycloak, evitando gestionar credenciales dentro del dominio clínico) e interoperabilidad (las notificaciones y el calendario se consumen a través de interfaces desacopladas que pueden reemplazarse).

![System Context Diagram](./feature/Chapter-4/4.3.2-system-context.png)

### 4.3.3. Software Architecture Container Level Diagrams


El Container Diagram descompone VetPax en sus aplicaciones cliente, backend y almacenamiento persistente. La aplicación móvil y el panel veterinario consumen los casos de uso expuestos mediante una API compartida.

El backend está organizado como un monolito modular ASP.NET Core/.NET 10, con siete bounded contexts, cada uno con responsabilidades y reglas de negocio propias. La información se mantiene consistente mediante validaciones del dominio, operaciones transaccionales y contratos de comunicación entre módulos, no únicamente por utilizar una misma API.

En la arquitectura objetivo, la Landing Page registra el interés mediante una API específica asociada con TS11, separada de las siete capacidades clínicas. La publicación del contenido informativo no demuestra por sí misma la existencia de ese flujo de registro.

**Contenedores**

| Contenedor | Tecnología | Responsabilidad |
| --- | --- | --- |
| Mobile Application | Aplicación móvil | Permite al dueño gestionar el historial de su mascota, citas, recordatorios, dietas y su nivel de constancia. |
| Web Application | Aplicación web (SPA) | Panel de la veterinaria: pacientes, agenda, historial clínico, planes de dieta y perfil de la clínica. |
| Backend API | ASP.NET Core/.NET 10, REST API, arquitectura hexagonal | Expone los casos de uso de los siete bounded contexts; contempla un canal WebSocket de actualización definido en TS13. |
| Database | MySQL / Entity Framework Core | Almacena los datos de negocio de VetPax; las identidades de Keycloak se almacenan por separado en PostgreSQL. |

**Comunicación entre contenedores**

| Origen | Destino | Descripción | Protocolo |
| --- | --- | --- | --- |
| Mobile Application, Web Application | Backend API | Consumen los servicios de la plataforma | HTTPS/REST, JSON |
| Mobile Application, Web Application | Backend API | Reciben actualizaciones clínicas en tiempo real | WebSocket |
| Mobile Application, Web Application | Keycloak | Autentican al usuario | OpenID Connect/HTTPS |
| Backend API | Keycloak | Obtiene metadatos y material de validación del proveedor de identidad cuando corresponde; autoriza localmente las solicitudes según token y reglas clínicas | OpenID Connect / HTTPS |
| Backend API | Database | Lee y escribe datos | Acceso a datos |
| Backend API | Firebase Cloud Messaging | Envía notificaciones push | HTTPS |
| Firebase Cloud Messaging | Mobile Application | Entrega notificaciones push | Push |
| Backend API | Servicio de calendario | Sincroniza citas confirmadas | HTTPS |
| VetPax Landing Page | Backend API | Contrato previsto para registrar interés (TS11) | HTTPS/REST, JSON |

**Organización interna del Backend API.** El backend aplica arquitectura hexagonal: cada bounded context se organiza en capas de dominio, aplicación e infraestructura, y las integraciones externas (Keycloak, Firebase Cloud Messaging, calendario) se implementan como adaptadores en la capa de infraestructura, de modo que el dominio no depende de ningún proveedor. La siguiente tabla relaciona cada bounded context con los recursos que expone la API y sus adaptadores:

| Bounded Context | Recursos expuestos | Adaptadores de infraestructura |
| --- | --- | --- |
| Pet & Clinical Care | `/api/v1/pets`, `/api/v1/pets/{petId}/clinical-records`, `/api/v1/pets/{petId}/evolution` | Persistencia |
| Appointment Management | `/api/v1/appointments` | Persistencia; integración de calendario prevista en TS15 |
| Medication Treatment | `/api/v1/pets/{petId}/medication-plans`, `/api/v1/medication-doses/{doseId}/administrations` | Firebase Cloud Messaging (TS06), persistencia |
| Nutrition Management | `/api/v1/pets/{petId}/nutrition-plans` | Firebase Cloud Messaging (TS06), persistencia |
| Clinic Management | `/api/v1/clinics/{clinicId}`, `/api/v1/clinics/{clinicId}/patients` | Persistencia |
| Adherence & Gamification | Servicio de cálculo de adherencia (TS10) | Firebase Cloud Messaging (TS06), persistencia |
| IAM | Autenticación y autorización con roles (TS12) | Keycloak |
| Captación de interesados | API de registro de interés prevista en TS11 | Persistencia del registro cuando se implemente la integración |

TS13 establece un canal de comunicación mediante WebSockets para las actualizaciones clínicas y otros avisos pertinentes. Este es un mecanismo arquitectónico previsto; el contrato `IClinicalUpdateNotifier` y su adaptador de desarrollo permiten aislar la notificación del dominio clínico sin que ello acredite por sí mismo la entrega en tiempo real a clientes conectados.


#### Separación lógica y propiedad de datos

VetPax propone una única base de datos lógica para almacenar información de negocio correspondiente a sus siete bounded contexts, manteniendo límites explícitos de propiedad de datos.

La separación puede implementarse mediante esquemas diferenciados o conjuntos de tablas privadas para cada módulo, según las capacidades del sistema gestor de base de datos seleccionado.

| Bounded Context | Separación lógica propuesta | Información bajo su responsabilidad |
|---|---|---|
| Pet & Clinical Care | `pet_clinical` | Mascotas, historiales clínicos, atenciones e indicadores clínicos. |
| Appointment Management | `appointments` | Reservas, horarios asignados y estados de las citas. |
| Medication Treatment | `medication` | Tratamientos, dosis programadas y administraciones registradas. |
| Nutrition Management | `nutrition` | Planes alimentarios, indicaciones y horarios de alimentación. |
| Clinic Management | `clinics` | Información de clínicas, horarios institucionales y relaciones administrativas. |
| Adherence & Gamification | `gamification` | Progreso, niveles y registros utilizados para calcular la constancia. |
| Identity & Access Management | `iam` | Datos propios de perfiles y asociaciones de negocio que requiera VetPax. Las credenciales son gestionadas por Keycloak. |

Los nombres de esquemas representan límites lógicos del diseño. En la implementación actual, Entity Framework Core utiliza MySQL para los datos del negocio, y Keycloak conserva sus credenciales y sesiones en PostgreSQL. La separación de los siete contextos no implica siete bases físicas ni demuestra por sí misma la existencia de esquemas SQL independientes.

Cada módulo dispone de repositorios y adaptadores responsables de leer y modificar sus propios datos. Un contexto no debe realizar escrituras directas sobre las tablas de otro contexto.

Cuando un módulo necesita información perteneciente a otro, utiliza contratos internos de aplicación, modelos de consulta autorizados o eventos de dominio, según el tipo de interacción requerido.

Por ejemplo, Appointment Management utiliza el identificador de la mascota proporcionado por Pet & Clinical Care para registrar una reserva, pero no modifica directamente los datos clínicos. De manera similar, Adherence & Gamification recibe los eventos de citas atendidas y dosis administradas sin acceder directamente a las tablas operacionales de los contextos que los producen.

Esta propuesta establece independencia lógica y mantenibilidad de los módulos. No implica que los siete bounded contexts puedan escalar, desplegarse o recuperarse individualmente, porque comparten una misma API desplegada y una infraestructura de persistencia centralizada.


#### Justificación de la arquitectura de backend modular

VetPax adopta una arquitectura de monolito modular, en la cual los siete bounded contexts identificados mediante Domain-Driven Design se organizan como módulos dentro de un único Backend API.

Esta decisión responde al alcance inicial del proyecto, permitiendo centralizar el despliegue y la operación del backend, así como reducir la complejidad de infraestructura y comunicación que implicaría administrar múltiples servicios independientes.

La utilización de un único backend no significa que los bounded contexts compartan sus responsabilidades de negocio. Cada módulo mantiene sus propios casos de uso, entidades, reglas de dominio y contratos de comunicación, siguiendo los principios de la arquitectura hexagonal.

De manera similar, la base de datos centralizada puede organizarse mediante esquemas lógicos o tablas pertenecientes a cada contexto. Cada módulo administra sus propios datos mediante repositorios y adaptadores de persistencia, evitando que otros módulos modifiquen directamente las tablas bajo su responsabilidad.

Cuando un bounded context necesita información perteneciente a otro, utiliza contratos internos o eventos de dominio. Esto permite mantener una separación lógica del dominio aun cuando los módulos comparten una misma infraestructura de ejecución y persistencia.

La principal ventaja de esta propuesta es su menor complejidad operativa inicial. Como contrapartida, los módulos comparten recursos de procesamiento y almacenamiento, por lo que no pueden escalarse o desplegarse individualmente sin realizar cambios adicionales en la arquitectura.



**Verificación de límites y modificabilidad del backend.** La separación de los siete bounded contexts es lógica y se complementa con la dirección de referencias de los proyectos .NET: `Domain` no referencia `Application`, `Infrastructure` ni `Api`; `Application` depende de `Domain`; e `Infrastructure` materializa los puertos. Esta estructura permite medir el alcance de los cambios de las facetas de persistencia, notificaciones e identidad según QAS07 y QAS15. La presencia de un puerto y un adaptador constituye evidencia estructural; la confirmación del objetivo de cero regresiones requiere registrar el resultado de la prueba de sustitución del adaptador.

![Container Diagram](./feature/Chapter-4/4.3.3-container-diagram.png)

### 4.3.4. Software Architecture Deployment Diagrams


El Deployment Diagram representa la distribución de los componentes de VetPax sobre la infraestructura propuesta para su operación.

La arquitectura contempla un Backend API ASP.NET Core que agrupa los siete bounded contexts como módulos de un monolito modular, una base MySQL para información de negocio y un almacenamiento PostgreSQL separado para el proveedor Keycloak.

La separación del backend y la base de datos en nodos distintos facilita la administración de sus recursos y permite evaluar estrategias de escalamiento según el crecimiento de la plataforma. Sin embargo, no garantiza un escalamiento completamente independiente, debido a que los módulos comparten la misma unidad de despliegue y la infraestructura de persistencia.

Esta decisión prioriza una menor complejidad operativa durante las etapas iniciales de VetPax. Como contrapartida, requiere considerar las dependencias compartidas y definir mecanismos de recuperación ante posibles fallos.


| Nodo de despliegue | Elemento desplegado | Tecnología |
| --- | --- | --- |
| Dispositivo móvil del dueño | Mobile Application | Android / iOS |
| Navegador del veterinario | Web Application | Navegador web |
| Hosting de la landing page | VetPax Landing Page | Hosting web |
| Railway → Servicio de aplicaciones | Backend API | ASP.NET Core/.NET 10 |
| Persistencia del negocio | Database | MySQL; Entity Framework Core |
| Servicio de identidad | Keycloak | Keycloak con PostgreSQL propio |
| Google Cloud | Firebase Cloud Messaging | Firebase |
| Proveedor de calendario | Servicio de calendario | Servicio externo |

Las consideraciones principales del despliegue son las siguientes:

- **Seguridad:** toda la comunicación entre clientes, backend y servicios externos se realiza mediante HTTPS, y el acceso a los recursos protegidos se controla con la identidad y los roles gestionados por Keycloak.
- **Escalabilidad:** la separación del Backend API y la base de datos facilita administrar y ampliar sus recursos de acuerdo con las necesidades de la plataforma. El procesamiento stateless permite considerar el despliegue de múltiples instancias del backend cuando aumente la demanda. Sin embargo, los siete bounded contexts comparten recursos de ejecución y persistencia, por lo que esta arquitectura no garantiza un escalamiento independiente por módulo. Su capacidad deberá verificarse mediante pruebas de carga.
- **Disponibilidad:** la base de datos centralizada constituye una dependencia crítica de VetPax, debido a que almacena la información utilizada por sus distintos módulos. Por ello, se propone implementar mecanismos de monitoreo, respaldos periódicos y procedimientos de restauración para responder ante posibles fallos. Dependiendo de las capacidades de la infraestructura seleccionada, también podrá contemplarse redundancia mediante una instancia de respaldo. Estas medidas buscan reducir el impacto de las interrupciones, pero no garantizan disponibilidad absoluta.
- **Interoperabilidad:** Firebase Cloud Messaging y el servicio de calendario se consumen mediante adaptadores, por lo que pueden reemplazarse sin afectar los nodos propios de VetPax.


#### Estrategia de respuesta y recuperación ante fallos

Debido a que VetPax utiliza una base de datos centralizada, es necesario contemplar los escenarios en los que su indisponibilidad pueda afectar simultáneamente a los módulos del backend.

| Escenario | Respuesta propuesta |
|---|---|
| Falla de la instancia del backend | Detectar el fallo y restablecer el servicio. Como mejora de disponibilidad, se contempla utilizar instancias redundantes y balanceo de carga. |
| Falla de la base de datos principal | Detectar la indisponibilidad, rechazar de forma controlada las operaciones que no puedan confirmarse y ejecutar el procedimiento de recuperación. Si existe una réplica disponible, se contempla realizar failover. |
| Pérdida o corrupción de datos | Recuperar la información mediante respaldos y verificar la integridad de los datos restaurados. |
| Indisponibilidad de Firebase Cloud Messaging | Conservar los recordatorios pendientes para su posterior reintento, sin alterar los tratamientos registrados. |
| Falla del servicio de calendario | Mantener las citas confirmadas en VetPax y reintentar posteriormente la sincronización externa. |

Los mecanismos de redundancia y recuperación forman parte de la arquitectura objetivo propuesta. Su implementación dependerá de la infraestructura seleccionada.

Para evaluar su efectividad se utilizarán los indicadores RTO (Recovery Time Objective) y RPO (Recovery Point Objective), que permitirán establecer y verificar los objetivos de recuperación del sistema.


**Matriz operativa de contingencia y límites de garantía**

| Dependencia o escenario | Detección | Comportamiento esperado | Mecanismo de recuperación | Límite |
|---|---|---|---|---|
| API ASP.NET Core no disponible | Error de conexión o respuesta del servicio | El cliente no afirma que la operación fue registrada | Reinicio o redespliegue de `VetPax-Api` en Railway; nueva consulta del estado persistido | No equivale a alta disponibilidad sin réplicas desplegadas |
| MySQL no disponible | Excepción de conexión o transacción | Se rechaza una escritura sin confirmar y se preservan datos previamente confirmados | Restauración desde copia consistente; evaluación de failover si la infraestructura lo soporta | Requiere una copia válida y comprobación posterior |
| Keycloak o PostgreSQL indisponibles | Falla de autenticación, emisión o renovación de token | Se restringen las nuevas autenticaciones; la API mantiene su control de tokens y permisos | Recuperación del servicio de identidad y su almacenamiento | La vigencia de un token no sustituye los vínculos clínicos activos |
| Firebase Cloud Messaging indisponible | Timeout o error de envío | La prescripción y las dosis persistidas se mantienen; recordatorio registrable para reintento | Reprocesamiento con reserva temporal y backoff | Una caída entre envío y confirmación puede ocasionar entrega repetida |
| Tres workers de medicación | Competencia por el mismo recordatorio | Una única adquisición condicional válida por lease | Liberación o expiración de la reserva y nuevo intento | No garantiza por sí sola exactamente una entrega externa |
| Servicio de calendario indisponible | Error del adaptador | La cita persistida conserva su estado local | Reintento de sincronización externa como capacidad de TS15 | No se atribuye despliegue operativo de la integración sin evidencia |

La comprobación de recuperación debe medir el RTO y RPO sobre una restauración controlada de ambas bases de datos; los umbrales de 60 y 15 minutos son **objetivos arquitectónicos**, no resultados ya observados.

![Deployment Diagram](./feature/Chapter-4/4.3.4-deployment-diagram.png)
