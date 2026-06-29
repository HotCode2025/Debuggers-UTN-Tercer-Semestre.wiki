# Mi Turnero

## Descripción General

**Mi Turnero** es una aplicación web desarrollada para la gestión de turnos médicos. El sistema permite que los pacientes puedan registrarse, iniciar sesión, buscar establecimientos médicos, elegir una especialidad, seleccionar un profesional disponible y reservar un turno.

Además, el proyecto contempla un perfil específico para médicos, desde donde los profesionales pueden consultar su agenda, ver turnos activos, administrar sus disponibilidades horarias, cancelar turnos o marcarlos como atendidos.

El objetivo principal del proyecto fue construir una aplicación funcional que integre frontend, backend y base de datos, aplicando una lógica realista de turnos médicos y diferenciando permisos según el tipo de usuario.

---

## Herramientas y Tecnologías Utilizadas

Para el desarrollo del proyecto se utilizaron las siguientes tecnologías:

- **Python**: lenguaje principal utilizado para el backend.
- **Django**: framework backend utilizado para estructurar el proyecto.
- **Django REST Framework**: herramienta utilizada para crear las APIs del sistema.
- **PostgreSQL**: base de datos relacional utilizada para almacenar la información.
- **pgAdmin**: herramienta visual utilizada para administrar la base de datos.
- **Vue.js**: framework utilizado para desarrollar el frontend.
- **Vite**: herramienta utilizada para ejecutar y compilar el frontend.
- **Axios**: utilizado en el frontend para consumir las APIs del backend.
- **JWT**: sistema de autenticación basado en tokens.
- **GitHub**: utilizado para versionar y compartir el proyecto.

---

## Estructura General del Proyecto

El proyecto se divide principalmente en dos partes:

1. **Backend**
   - Desarrollado con Django.
   - Encargado de la lógica del sistema.
   - Administra la base de datos.
   - Expone APIs para que el frontend pueda consumir la información.

2. **Frontend**
   - Desarrollado con Vue.js.
   - Encargado de la interfaz visual.
   - Permite la interacción del usuario con el sistema.
   - Consume las APIs generadas por el backend.

---

## Desarrollo del Backend

El backend fue una de las partes centrales del proyecto. Se desarrolló utilizando Django y Django REST Framework, separando la lógica en distintos archivos para mantener una estructura ordenada.

### Modelos

En el archivo `models.py` se definieron las entidades principales del sistema. Cada modelo representa una tabla dentro de la base de datos.

Los modelos principales son:

- **PerfilUsuario**: permite diferenciar usuarios pacientes, médicos y administradores.
- **Ciudad**: representa las ciudades disponibles.
- **Establecimiento**: representa hospitales, clínicas o centros médicos.
- **Especialidad**: representa las áreas médicas disponibles.
- **EstablecimientoEspecialidad**: relaciona establecimientos con especialidades.
- **Profesional**: representa a los médicos del sistema.
- **ProfesionalEstablecimientoEspecialidad**: relaciona médicos, establecimientos y especialidades.
- **Disponibilidad**: representa los días y horarios de atención de cada profesional.
- **Turno**: representa la reserva realizada por un paciente.

Esta estructura permite organizar correctamente la información y validar que un turno pertenezca a un médico, establecimiento, especialidad, fecha y horario determinados.

---

## Base de Datos

Para la base de datos se utilizó **PostgreSQL**. Allí se almacenan todos los datos del sistema, incluyendo usuarios, médicos, pacientes, establecimientos, especialidades, disponibilidades y turnos.

La base de datos fue conectada al proyecto Django mediante la configuración del archivo `settings.py`, utilizando variables de entorno para proteger datos sensibles como el nombre de la base, el usuario y la contraseña.

También se generaron datos de prueba para simular un entorno más realista, incluyendo establecimientos, pacientes, médicos, especialidades y horarios disponibles.

---

## APIs y Serializers

El archivo `serializers.py` se utilizó para convertir los datos del backend en formato JSON, que es el formato consumido por el frontend.

Los serializers permiten enviar información como:

- Listado de ciudades.
- Listado de establecimientos.
- Especialidades disponibles.
- Profesionales disponibles.
- Horarios de atención.
- Turnos reservados.
- Datos del usuario autenticado.

Además, algunos serializers también se encargan de validar información antes de guardarla en la base de datos.

---

## Views y Rutas

Las vistas del backend se encuentran en `views.py`. Estas funciones reciben las solicitudes del frontend, ejecutan la lógica correspondiente y devuelven una respuesta.

Las rutas se organizaron en el archivo `urls.py` de la aplicación `turnos`, donde se definieron los endpoints principales del sistema.

Algunas de las funcionalidades expuestas por la API son:

- Listar ciudades.
- Listar establecimientos.
- Listar especialidades.
- Listar profesionales.
- Consultar horarios disponibles.
- Reservar turnos.
- Cancelar turnos.
- Ver turnos del paciente.
- Ver agenda del médico.
- Crear y administrar disponibilidades médicas.

---

## Lógica de Negocio

La lógica principal del sistema se desarrolló en `services.py`. Este archivo contiene funciones encargadas de aplicar las reglas del turnero.

Entre las validaciones implementadas se encuentran:

- No permitir turnos en fechas pasadas.
- No permitir reservas durante fines de semana.
- Validar que el médico atienda en el establecimiento seleccionado.
- Validar que el médico atienda la especialidad elegida.
- Evitar turnos duplicados.
- Calcular horarios disponibles según la disponibilidad del médico.
- Permitir cancelar turnos.
- Permitir marcar turnos como atendidos.
- Administrar turnos desde el perfil médico.

Esto permitió separar la lógica del sistema de las vistas, logrando un backend más ordenado y fácil de mantener.

---

## Autenticación y Permisos

El sistema utiliza autenticación mediante **JWT**. Cuando un usuario inicia sesión correctamente, el backend devuelve un token de acceso y un token de refresco.

El frontend utiliza estos tokens para realizar solicitudes protegidas al backend.

También se implementaron permisos según el rol del usuario:

- **Paciente**
  - Puede reservar turnos.
  - Puede ver sus turnos.
  - Puede cancelar sus turnos.

- **Médico**
  - Puede ver su agenda.
  - Puede ver sus turnos activos.
  - Puede administrar sus disponibilidades.
  - Puede cancelar turnos.
  - Puede marcar turnos como atendidos.

Esto permite que cada usuario acceda solamente a las funcionalidades que le corresponden.

---

## Desarrollo del Frontend

El frontend fue desarrollado con **Vue.js** y ejecutado mediante **Vite**.

La interfaz se organizó en distintas vistas, de acuerdo al flujo de uso de la aplicación.

### Funcionalidades del Paciente

El paciente puede:

- Registrarse.
- Iniciar sesión.
- Seleccionar ciudad.
- Seleccionar establecimiento médico.
- Seleccionar especialidad.
- Seleccionar profesional.
- Consultar horarios disponibles.
- Reservar un turno.
- Ver sus turnos.
- Cancelar turnos activos.

### Funcionalidades del Médico

El médico puede:

- Iniciar sesión.
- Acceder a su panel profesional.
- Ver todos sus turnos.
- Ver turnos activos.
- Buscar agenda por fecha.
- Crear disponibilidades.
- Editar disponibilidades.
- Eliminar disponibilidades.
- Cancelar turnos.
- Marcar turnos como atendidos.

---

## Comunicación Entre Frontend y Backend

La comunicación entre Vue y Django se realiza mediante peticiones HTTP a la API.

Para esto se utilizó Axios, centralizando las llamadas al backend en un archivo de servicios del frontend. Desde allí se configuran las solicitudes y se envía el token de autenticación cuando la ruta lo requiere.

El frontend se encarga de mostrar la información y recibir las acciones del usuario, mientras que el backend valida los datos, aplica la lógica del sistema y responde con la información correspondiente.

---

## Panel de Administración

También se utilizó el panel administrativo de Django. Desde allí se pueden gestionar los datos cargados en la base de datos.

El administrador permite revisar y modificar:

- Usuarios.
- Perfiles.
- Ciudades.
- Establecimientos.
- Especialidades.
- Médicos.
- Disponibilidades.
- Turnos.

Esto fue útil durante el desarrollo para verificar que los datos se estuvieran guardando correctamente.

---

## Pruebas

Se incorporaron pruebas automáticas en el archivo `tests.py`.

Estas pruebas permiten verificar que las partes principales del backend funcionen correctamente. Entre los casos probados se encuentran:

- Reserva de turnos válidos.
- Rechazo de turnos en fechas pasadas.
- Rechazo de turnos en fines de semana.
- Prevención de turnos duplicados.
- Validación de permisos.
- Funcionamiento de rutas protegidas.
- Acciones del perfil médico.

Las pruebas ayudan a detectar errores rápidamente cuando se realizan cambios en el código.

---

## Configuración del Proyecto

Para facilitar el uso del proyecto en distintas computadoras, se trabajó con archivos de configuración separados.

Se recomienda no compartir directamente:

- `.venv`
- `.env`
- `node_modules`

En su lugar, cada integrante debe crear su propio entorno virtual, instalar las dependencias desde `requirements.txt`, configurar su propio archivo `.env` y ejecutar el frontend instalando las dependencias de Node.

---

## Resultado Final

El resultado final es una aplicación funcional de turnos médicos con dos perfiles principales: paciente y médico.

El paciente puede recorrer el flujo completo de reserva de turnos, mientras que el médico puede administrar su agenda y sus horarios de atención.

El proyecto integra frontend, backend, base de datos, autenticación, permisos, APIs y pruebas, logrando una estructura completa y organizada para un sistema de gestión de turnos médicos.