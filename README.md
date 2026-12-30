<p align="center">
  <img src="assets/logo_principal.png" width="400" alt="Logotipo de Mentis">
</p>

# Mentis: Sistema de Gestión Clínica Psicológica

**Desarrollo independiente | Agosto – octubre de 2026 | En uso desde agosto de 2026**

Mentis es una aplicación de escritorio desarrollada a medida para un profesional de la psicología, orientada a centralizar la gestión de fichas clínicas, sesiones, evaluaciones, citas e informes.

El sistema fue diseñado para funcionar de manera local, priorizando la privacidad y la protección de datos sensibles.

**Tecnologías principales:** C# · .NET Framework 4.8 · Windows Forms · SQLite

## Contexto del proyecto

Mentis surge a partir de la solicitud de un profesional de la psicología que necesitaba organizar y gestionar sus fichas clínicas.

Durante el desarrollo, el alcance inicial se amplió para incorporar la gestión de sesiones terapéuticas, evaluaciones, agenda, documentación clínica y generación de informes, centralizando distintas actividades de su práctica profesional en una misma aplicación.

El proyecto fue desarrollado de manera individual, integrando conocimientos adquiridos durante mi formación en programación, bases de datos, diseño de interfaces y desarrollo seguro de software.

## Funcionalidades principales

- **Gestión de pacientes:** registro, edición, búsqueda, activación y desactivación de pacientes.
- **Fichas clínicas:** administración de datos personales, antecedentes clínicos, diagnósticos, medicamentos y profesionales tratantes.
- **Seguimiento terapéutico:** registro de sesiones, asistencia, objetivos terapéuticos, tareas y control de boletas.
- **Evaluación psicológica:** registro de instrumentos de evaluación, resultados, observaciones y documentos asociados.
- **Agenda clínica:** planificación de citas mediante calendarios mensuales y semanales, con opciones de recurrencia.
- **Alta clínica:** registro del cierre del proceso terapéutico.
- **Panel de seguimiento:** visualización de sesiones, tareas pendientes, evaluaciones en curso y estadísticas.
- **Gestión documental:** almacenamiento de documentos asociados a las fichas clínicas.
- **Generación de informes:** exportación automática de informes clínicos en formato PDF.
- **Seguridad y respaldos:** autenticación, cifrado de información sensible, creación y restauración de copias de seguridad.

## Tecnologías utilizadas

| Tecnología | Aplicación en el proyecto |
|---|---|
| C# | Lenguaje principal de desarrollo. |
| .NET Framework 4.8 | Plataforma de desarrollo y ejecución. |
| Windows Forms | Diseño e implementación de interfaces gráficas. |
| SQLite | Almacenamiento local de información. |
| ADO.NET | Acceso y gestión de bases de datos. |
| Bouncy Castle | Implementación de mecanismos de cifrado. |
| iTextSharp | Generación de informes clínicos en PDF. |
| Visual Studio | Entorno de desarrollo integrado. |

## Arquitectura de la aplicación

Mentis fue desarrollado como una aplicación de escritorio con persistencia local de datos, utilizando una estructura modular que organiza las distintas responsabilidades del sistema.

- **Interfaz de usuario:** formularios y controles desarrollados con Windows Forms.
- **Lógica de aplicación:** gestión de operaciones, validaciones y reglas de negocio.
- **Persistencia de datos:** base de datos relacional SQLite, mediante ADO.NET, consultas parametrizadas y transacciones.
- **Seguridad:** componentes encargados de la autenticación, el cifrado y la gestión de respaldos.
- **Generación de documentos:** procesamiento y exportación de información clínica en formato PDF.

Esta estructura permite que la aplicación funcione de manera autónoma, sin depender de servidores externos ni de una conexión a Internet.

## Seguridad y privacidad

La protección de datos sensibles fue uno de los principales criterios de diseño de Mentis. Para ello, se incorporaron los siguientes mecanismos de seguridad:

- **Funcionamiento local:** almacenamiento y procesamiento de información sin depender de servicios externos ni de una conexión a Internet.
- **Cifrado AES-GCM:** protección de campos sensibles y documentos mediante cifrado autenticado.
- **PBKDF2 con SHA-256:** derivación segura de claves para la protección de contraseñas.
- **Windows DPAPI:** protección de claves criptográficas vinculada al usuario de Windows.
- **Control de acceso:** autenticación mediante contraseña y bloqueo temporal ante intentos fallidos.
- **Respaldos cifrados:** creación y restauración de copias de seguridad con mecanismos de verificación de integridad.
- **Consultas SQL parametrizadas:** prevención de vulnerabilidades asociadas a la inyección SQL.

Estas medidas fueron incorporadas con el propósito de reducir los riesgos de exposición, acceso no autorizado y pérdida de información clínica.


## Galería de capturas

### Acceso y autenticación

Pantalla de inicio de sesión para el acceso a la aplicación.

<p align="center">
  <img src="capturas/01-login.png" width="65%" alt="Inicio de sesión de Mentis">
</p>

### Agenda y planificación

Calendario de citas con vistas mensuales y semanales, edición de eventos y opciones de recurrencia.

![Calendario mensual](capturas/02-calendario.png)

![Edición de citas](capturas/03-edicion-cita.png)

### Panel de seguimiento

Visualización centralizada de sesiones, tareas pendientes y evaluaciones en curso.

![Panel de seguimiento](capturas/04-panel-seguimiento.png)

### Gestión de pacientes y fichas clínicas

Administración de pacientes, antecedentes clínicos y documentación asociada.

![Gestión de pacientes](capturas/05-pacientes.png)

![Antecedentes clínicos](capturas/06-antecedentes-clinicos.png)

### Seguimiento terapéutico y evaluación

Registro de sesiones, visualización de estadísticas e instrumentos de evaluación psicológica.

![Historial de sesiones](capturas/07-sesiones.png)

![Evaluación psicológica](capturas/08-evaluacion.png)

### Seguridad

Gestión de contraseñas, creación y restauración de respaldos cifrados y control de acceso a la aplicación.

<p align="center">
  <img src="capturas/09-seguridad.png" width="280" alt="Menú de seguridad">
</p>

### Generación de informes

Exportación de informes clínicos en formato PDF, integrando los datos del paciente, el proceso terapéutico, el historial de sesiones y las evaluaciones psicométricas.

<p align="center">
  <img src="capturas/10-informe-pdf.png" width="600" alt="Informe clínico psicológico">
</p>

## Estado del proyecto

Mentis se encuentra en uso desde agosto de 2026 por un profesional de la psicología. Su desarrollo permitió transformar una necesidad real en una aplicación funcional, integrando conocimientos de programación, bases de datos, diseño de interfaces y seguridad de software.

Este repositorio tiene fines de documentación y presentación profesional. El código fuente y la aplicación no se distribuyen públicamente.


## Autor

**Gonzalo Sebastián Céspedes Cuellar**

Estudiante de Técnico Universitario en Programación Computacional — Universidad Mayor.

- [GitHub](https://github.com/GonzaloCesp)
- [LinkedIn](https://www.linkedin.com/in/gonzalocesp/)

