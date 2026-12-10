# Página de Soporte Total

### Servicio Nacional de Aprendizaje (SENA) | Regional Boyacá – Centro Minero

**Proyecto formativo:** Página de Soporte Total  
**Cliente:** Jesús Briceño – Propietario de Soporte Total  
**Programa de formación:** Tecnólogo en Análisis y Desarrollo de Software (ADSO)  
**Ficha:** 3490984  
**Grupo:** 3  
**Competencia:** `220501093` – Evaluar requisitos de la solución de software de acuerdo con metodologías de análisis y estándares.  
**Resultado de aprendizaje (RAP):** `RAP 02` – Modelar las funciones del software de acuerdo con el informe de requisitos técnicos.

---

## 1. Descripción del proyecto y propósito del repositorio

### Descripción del proyecto

Página de Soporte Total es un proyecto de desarrollo de software orientado a la gestión de inventario, la comercialización de componentes electrónicos y la prestación de servicios de reparación de dispositivos electrónicos para el establecimiento Soporte Total.

La solución consiste en una plataforma web interactiva que permitirá al administrador gestionar productos, categorías, proveedores, compras, ventas, existencias y demás información relacionada con las operaciones del establecimiento. Los clientes podrán consultar productos y precios, acceder a los servicios de soporte, solicitar reparaciones y consultar el estado de sus dispositivos, de acuerdo con los requisitos y permisos establecidos.

El proyecto incorpora un **Visualizador** que permitirá consultar representaciones de dispositivos electrónicos en modalidades 2D y 3D, facilitando la identificación de sus componentes y la comprensión de los procedimientos de reparación.

### Objetivo general

Desarrollar una plataforma web interactiva que centralice la información del establecimiento, optimice sus procesos comerciales y administrativos y facilite la interacción de los clientes con los servicios de reparación y comercialización de componentes electrónicos.

### Propósito del repositorio

Este repositorio está destinado a centralizar el código fuente, la documentación técnica, los recursos del proyecto y las especificaciones de requisitos de Página de Soporte Total.

La Especificación de Requisitos de Software (ERS), elaborada con base en la plantilla IEEE 830 del proyecto, y la matriz de requisitos constituyen las referencias documentales para delimitar el alcance, orientar el desarrollo y verificar el cumplimiento de las funcionalidades.

### Alcance funcional

| Área funcional | Descripción |
| :--- | :--- |
| Usuarios y seguridad | Registro de usuarios, gestión de perfiles, autenticación, recuperación de credenciales y control de acceso. |
| Categorías | Crear, actualizar y consultar categorías de productos. |
| Productos | Registrar, actualizar, archivar y consultar productos, características y precios. |
| Proveedores | Registrar, actualizar y consultar proveedores e historial de compras. |
| Compras | Registrar, buscar y modificar compras de insumos y productos del establecimiento. |
| Inventario y alertas | Consultar existencias, registrar entradas y salidas, actualizar stock y gestionar alertas de inventario. |
| Ventas (POS) | Registrar, consultar y actualizar ventas, realizar cierres de caja y consultar información comercial. |
| Métodos de pago | Registrar, consultar, actualizar y deshabilitar métodos de pago para operaciones contra entrega. |
| Facturación y reportes | Generar facturas, consultar reportes y gestionar información de gastos, según los requisitos aplicables. |
| Devoluciones | Registrar y consultar devoluciones, gestionar su estado y actualizar existencias cuando corresponda. |
| Soporte y reparación | Solicitar servicios de reparación y consultar el seguimiento y estado de los dispositivos. |
| Visualizador | Consultar e interactuar con representaciones de dispositivos electrónicos mediante las modalidades disponibles. |
| Copias de seguridad | Proteger la información mediante respaldos y contemplar su recuperación conforme a los requisitos de disponibilidad y las políticas del proyecto. |

Esta agrupación facilita la organización del proyecto y no modifica los códigos ni la clasificación de la matriz de requisitos. Las condiciones de rendimiento, seguridad, disponibilidad, usabilidad y compatibilidad deberán atenderse conforme a los requisitos no funcionales aplicables.

---

## 2. Estructura del repositorio

La siguiente estructura propuesta organiza el código fuente, la documentación y los recursos de la plataforma. Los nombres de archivos y directorios deberán ajustarse a la implementación efectiva del proyecto.

```text
Soporte-Total/
├── docs/
│   ├── requisitos/
│   │   ├── IEEE830_GRUPO3_SOPORTE_TOTAL_PÁGINA.docx
│   │   └── matriz_requisitos_soporte_total.xlsx
│   ├── historias_usuario/
│   ├── especificaciones_funcionales/
│   ├── manuales/
│   └── pruebas/
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── services/
│       └── modules/
│           └── visualizador/
├── backend/
│   └── src/
│       ├── routes/
│       ├── controllers/
│       ├── services/
│       └── models/
├── database/
│   └── scripts/
├── resources/
│   └── visualizador/
├── templates/
│   └── plantilla_especificacion_funcional.md
├── .gitignore
└── README.md
```

El directorio `database/` estará destinado a scripts de estructura y mantenimiento, no a credenciales ni a copias de información real de clientes. Los respaldos de producción se almacenarán fuera del repositorio, en el servicio de almacenamiento seleccionado.

### Tecnologías y herramientas del proyecto

| Tecnología o herramienta | Función |
| :--- | :--- |
| React | Desarrollo de la interfaz de usuario (frontend). |
| Node.js | Entorno de ejecución para la lógica del servidor (backend). |
| MySQL Community | Gestión y almacenamiento de información mediante una base de datos relacional. |
| Enzonic | Proveedor seleccionado para el alojamiento remoto de la base de datos. |
| Backblaze B2 | Almacenamiento en la nube de copias de seguridad. |
| Blender | Creación y preparación de recursos tridimensionales para el Visualizador. |
| Visual Studio Code | Edición y desarrollo de código fuente. |
| Git | Control de versiones del proyecto. |
| GitHub | Alojamiento del repositorio y colaboración del equipo de desarrollo. |

La selección tecnológica corresponde a las decisiones técnicas del proyecto. La estructura de implementación podrá ajustarse conforme avance el desarrollo.

---

## 3. Metodología de trabajo

Para mantener la correspondencia entre las necesidades del cliente, los requisitos y la implementación de la plataforma, se propone el siguiente flujo de trabajo:

```text
[1. Identificar requisitos] -> [2. Planificar funcionalidades] -> [3. Desarrollar] -> [4. Validar y documentar] -> [5. Controlar versiones]
```

### Paso 1: Identificación y alcance

- Consultar los requisitos funcionales y no funcionales de la ERS y la matriz de requisitos del proyecto.
- Revisar las historias de usuario y las necesidades identificadas del establecimiento.
- Seleccionar los requisitos que serán atendidos, conservando sus códigos originales.
- Identificar las restricciones, prioridades y perfiles de usuario correspondientes.

### Paso 2: Planificación de funcionalidades

- Organizar las funcionalidades por área del sistema.
- Definir los datos de entrada, resultados esperados, validaciones y reglas de negocio.
- Identificar las dependencias entre la interfaz, el servidor y la base de datos.
- Distribuir las actividades entre los integrantes del equipo de desarrollo.

### Paso 3: Desarrollo e integración

- Implementar las funcionalidades de la interfaz de usuario mediante React.
- Desarrollar la lógica del servidor mediante Node.js e integrar la persistencia de datos con MySQL.
- Incorporar los recursos del Visualizador y los servicios externos que correspondan.
- Aplicar las restricciones de acceso y las validaciones definidas en los requisitos.

### Paso 4: Validación y documentación

- Verificar el cumplimiento de los requisitos funcionales y no funcionales aplicables.
- Comprobar los resultados esperados y el manejo de datos inválidos, fallos de conexión y restricciones de acceso.
- Registrar los resultados de las pruebas, las incidencias y las correcciones efectuadas.
- Actualizar la documentación técnica cuando se aprueben cambios en las funcionalidades.

### Paso 5: Control de versiones

- Registrar las modificaciones mediante Git.
- Mantener el repositorio de GitHub actualizado y utilizar descripciones claras en los commits.
- Revisar los cambios antes de integrarlos a la rama principal.
- Mantener la trazabilidad entre los cambios implementados y los requisitos correspondientes.

---

## 4. Plantilla de especificación funcional

La siguiente plantilla en Markdown conserva una estructura de 14 campos para documentar funcionalidades del proyecto. Es una propuesta de trabajo y no reemplaza la ERS ni la matriz original.

```markdown
| Campo | Detalle / Especificación |
| :--- | :--- |
| **Código** | Código original del requisito en la matriz. |
| **Versión** | 1.0 (Borrador / Revisión / Aprobado). |
| **Fecha de creación** | DD/MM/AAAA. |
| **Autor(es)** | Nombres y apellidos de los aprendices responsables. |
| **Área funcional** | Área del sistema a la que pertenece el requisito. |
| **Descripción** | Necesidad que atiende la funcionalidad y resultado esperado. |
| **Usuarios y permisos** | Perfiles autorizados para acceder a la funcionalidad. |
| **Condiciones previas** | Datos, permisos o estados necesarios para su funcionamiento. |
| **Funcionamiento esperado** | Ejemplo: para crear una categoría (RF-CAT-01), el sistema recibe nombre, descripción y estado, valida que el nombre no esté duplicado y almacena el registro. |
| **Validaciones y errores** | Tratamiento de datos inválidos, duplicidades, fallos de conexión o almacenamiento y accesos no autorizados, cuando corresponda. |
| **Resultado esperado** | Estado de la información después de ejecutar correctamente la funcionalidad. |
| **Prioridad** | Alta / Media / Baja, según la matriz. |
| **Reglas de negocio (RN)** | Restricciones y condiciones aplicables a la funcionalidad. |
| **Observaciones** | Dependencias técnicas, requisitos no funcionales y consideraciones adicionales. |
```

Las especificaciones deberán validarse con la documentación de requisitos y el equipo de desarrollo antes de considerarse aprobadas.

---

## 5. Funcionalidades de referencia del proyecto

Los siguientes ejemplos corresponden a requisitos identificados en la matriz de Página de Soporte Total. Se conservan sus códigos originales para facilitar la trazabilidad.

| Funcionalidad | Código de referencia | Descripción |
| :--- | :--- | :--- |
| Crear categoría | `RF-CAT-01` | Registrar nombre, descripción y estado de una categoría, evitando duplicidades. |
| Registrar producto | `RFP-01` | Incorporar productos electrónicos con su descripción, precio y categoría. |
| Registrar proveedor | `PV-RF-1` | Registrar la información básica de un proveedor. |
| Registrar compra | `RF1` (Gestionar compras) | Registrar compras de insumos y productos del establecimiento. |
| Registrar venta | `VEN-RF-01` | Registrar las ventas realizadas y conservar su información en el sistema. |
| Consultar métodos de pago | `MDP-RF-02` | Mostrar los métodos de pago activos para operaciones contra entrega. |
| Visualizar dispositivo | `V3D-RF-01` (Visualizador, hojas de ambas modalidades) | Cargar y mostrar una representación del dispositivo. |
| Interactuar con el dispositivo | `V3D-RF-03` (Visualizador, hojas de ambas modalidades) | Utilizar los controles disponibles según la modalidad seleccionada. |
| Consultar seguimiento de reparación | `RFC-5` (Compras, según la matriz) | Consultar el estado de la reparación: en reparación, finalizado o entregado. |

### Consideraciones de trazabilidad documental

- Los códigos de requisitos se conservarán tal como aparecen en la matriz, incluyendo los prefijos históricos del Visualizador.
- Cuando existan códigos repetidos, se identificará también el área u hoja de origen hasta que el equipo apruebe una codificación unificada.
- Las referencias heredadas a otros proyectos deberán revisarse en los documentos de requisitos. No se incorporarán funcionalidades ajenas al alcance de Soporte Total sin validación.
- Los cambios en los requisitos deberán documentarse y aprobarse mediante el procedimiento de trabajo del equipo.

---

## 6. Criterios de calidad y buenas prácticas

| Aspecto | Criterio |
| :--- | :--- |
| **Consistencia** | Mantener una nomenclatura uniforme para funcionalidades, archivos, directorios y documentación. |
| **Trazabilidad** | Relacionar las funcionalidades implementadas con los requisitos originales del proyecto. |
| **Completitud funcional** | Verificar que las funcionalidades cumplan los resultados y condiciones definidos. |
| **Manejo de errores** | Contemplar fallos de validación, conexión, almacenamiento y permisos cuando corresponda. |
| **Claridad de responsabilidades** | Diferenciar los perfiles de usuario y las responsabilidades de cada componente de la aplicación. |
| **Seguridad** | Restringir el acceso a información sensible y mantener las credenciales fuera del repositorio. |
| **Mantenibilidad** | Organizar el código de manera coherente y conservar documentación técnica actualizada. |
| **Control de versiones** | Registrar los cambios realizados y revisar su integración mediante Git y GitHub. |
| **Validación** | Comprobar el cumplimiento de los requisitos y documentar los resultados de las pruebas. |

Estos criterios orientan el desarrollo y mantenimiento del proyecto; no constituyen una ampliación oficial de los criterios de evaluación del instructor.

---

## Equipo de trabajo y créditos

- **Proyecto:** Página de Soporte Total.
- **Cliente:** Jesús Briceño – Soporte Total.
- **Equipo de desarrollo:** Grupo 3 – ADSO, ficha 3490984.
  - Felipe Daniel Vargas Castro.
  - William Andrés Popayán Cárdenas.
  - Gabriel José Tamayo Pérez.
- **Centro:** SENA Centro Minero – Regional Boyacá (Sogamoso, Colombia).
- **Coordinación:** Área de Teleinformática, Sistemas y Software (ADSO).
- **Vigencia:** Año 2026.

### Documentos de referencia

- `IEEE830_GRUPO3_SOPORTE_TOTAL_PÁGINA.docx` – Especificación de Requisitos de Software, versión consultada del 22/11/2026.
- `MATRIZ DE_REQUISITOS_GRUPO 3_  PÁGINA INTERACTIVA PARA VISUALIZACIÓN DE PROCESOS DE ARREGLO DESARME Y MODIFICACIÓN DE DISPOSITIVOS ELECTRÓNICOS.xlsx` – Matriz de requisitos, versión consultada del 20/11/2026.

---

**Página de Soporte Total | Grupo 3 – ADSO | SENA 2026**
