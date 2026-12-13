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

La matriz de requisitos de Soporte Total entregada por el equipo el 12/12/2026 es la referencia funcional y no funcional vigente para este repositorio hasta que el equipo suministre una nueva versión. La Especificación de Requisitos de Software (ERS), elaborada con base en la plantilla IEEE 830, complementa la descripción general del proyecto; no sustituye los requisitos de la matriz vigente.

### Alcance funcional

| Área funcional | Descripción |
| :--- | :--- |
| Usuarios (M0) | Acceso, perfiles, consulta de información y seguimiento de reparación según los requisitos de la hoja. |
| Categorías (M1) | Crear, actualizar y consultar categorías de productos. |
| Productos (M2) | Registrar, actualizar, archivar y consultar productos, características y precios. |
| Proveedores (M3) | Registrar, actualizar y consultar proveedores e historial de compras. |
| Compras (M4) | Registrar, buscar y modificar compras de insumos y productos del establecimiento. |
| Inventario (M5) | Registrar y consultar existencias, entradas, salidas, actualizaciones e informes. |
| Alertas de inventario (M6) | Generar y consultar alertas de existencias bajas o agotadas, y gestionar su estado. |
| Ventas (POS, M7) | Registrar, consultar y actualizar ventas, realizar cierres de caja y consultar información comercial. |
| Métodos de pago (M8) | Registrar, consultar, actualizar y deshabilitar métodos de pago para operaciones contra entrega. |
| Facturación y reportes (M9) | Generar facturas, consultar reportes y gestionar información de gastos, según los requisitos aplicables. |
| Devoluciones (M10) | Registrar y consultar devoluciones, gestionar su estado y actualizar existencias cuando corresponda. |
| Soporte y reparación (funcionalidad transversal) | Consultar el seguimiento y estado de los dispositivos; solicitudes de reparación como alcance complementario de la ERS. |
| Visualizador (M11 y M12) | Consultar e interactuar con representaciones de dispositivos electrónicos mediante las modalidades disponibles. |
| Seguridad (M13) | Autenticación, recuperación de credenciales, bitácora de cambios y visualización sin anuncios intrusivos. |
| Copias de seguridad (requisito no funcional transversal) | Generar respaldos automáticos y atender el requisito de disponibilidad. |

Se mantienen las áreas identificadas por las hojas M0 a M13. Las hojas M11 y M12 se presentan como un único Visualizador; la hoja Especificación Requerimientos complementa Compras. Soporte y reparación y Copias de seguridad se documentan como áreas transversales, no como módulos nuevos numerados en la matriz. Se conservan los códigos originales. Las condiciones de rendimiento, seguridad, disponibilidad, usabilidad y compatibilidad deberán atenderse conforme a los requisitos no funcionales aplicables.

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

- Consultar primero los requisitos funcionales y no funcionales de la matriz vigente y utilizar la ERS como referencia complementaria.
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

## 5. Especificaciones funcionales consolidadas

La presente sección desarrolla la plantilla de 14 campos para los 13 módulos resultantes de consolidar las hojas M11 y M12 en un único Visualizador, y para dos áreas transversales. Cada ficha identifica las hojas de origen. Los códigos originales, incluidos los repetidos, se conservan.

**Fuente vigente:** archivo Excel suministrado el 12/12/2026. Las hojas M0–M13, Especificación Requerimientos y NoFuncionales constituyen la base documental de este README; la hoja oculta RNF pertenece a otro proyecto y no se incorpora. La ERS y el README anterior complementan únicamente la descripción y las decisiones técnicas.

**Estado documental:** versión 1.0, borrador. La fecha corresponde a la elaboración de las fichas, no a la creación de los requisitos. Los autores son el equipo del proyecto, sin atribuir autoría individual no acreditada. Las condiciones previas, tratamiento de errores y resultados se formulan como criterios de trabajo derivados, pendientes de validación. Las prioridades no diligenciadas no se completan por inferencia.

### 5.1. Usuarios

| Campo | Detalle / Especificación |
| :--- | :--- |
| **Código** | `RNF-01`, `RnF-U-02`, `RNF-03`, `RNF-04`, `RNF-05`. |
| **Versión** | 1.0 (Borrador). |
| **Fecha de creación** | 12/12/2026 (elaboración de esta ficha; no es la fecha original del requisito). |
| **Autor(es)** | Felipe Daniel Vargas Castro, William Andrés Popayán Cárdenas y Gabriel José Tamayo Pérez (equipo del proyecto; autor individual por confirmar). |
| **Área funcional** | Usuarios |
| **Descripción** | Facilitar el acceso y la consulta de información sobre repuestos, servicios, existencias y seguimiento de reparación. |
| **Usuarios y permisos** | Administrador y usuarios según M0. Los permisos individuales y la información de inventario visible al cliente requieren confirmación. |
| **Condiciones previas** | Cuenta y credenciales cuando se trate de autenticación; datos disponibles para las consultas correspondientes. |
| **Funcionamiento esperado** | `RNF-01`: autenticar usuarios (la descripción pide interfaz sencilla); `RnF-U-02`: gestionar perfiles (la descripción pide localizar repuestos y servicios); `RNF-03`: facilitar la consulta de stock e inventario; `RNF-04`: informar al cliente sobre la reparación; `RNF-05`: controlar acceso y permisos (la descripción pide visualizar cambios de partes). |
| **Validaciones y errores** | Contemplar credenciales inválidas, datos no disponibles y acceso no autorizado; reglas concretas pendientes de definición. |
| **Resultado esperado** | Información accesible a los usuarios que cuenten con los permisos correspondientes; seguimiento consultable. |
| **Prioridad** | Alta en `RNF-01`; las demás filas no indican prioridad individual. |
| **Reglas de negocio (RN)** | Los perfiles y permisos deberán concordar con Seguridad (M13); no se presume acceso irrestricto al inventario. |
| **Observaciones** | Fuente: M0 Usuarios. Los títulos de RNF-01, RnF-U-02 y RNF-05 no coinciden plenamente con sus descripciones; se documentan ambos sin resolver la discrepancia. Los códigos RNF se conservan aunque la hoja los clasifica como funcionales. |

### 5.2. Categorías

| Campo | Detalle / Especificación |
| :--- | :--- |
| **Código** | `RF-CAT-01`, `RF-CAT-02`, `RF-CAT-03`. |
| **Versión** | 1.0 (Borrador). |
| **Fecha de creación** | 12/12/2026 (elaboración de esta ficha; no es la fecha original del requisito). |
| **Autor(es)** | Felipe Daniel Vargas Castro, William Andrés Popayán Cárdenas y Gabriel José Tamayo Pérez (equipo del proyecto; autor individual por confirmar). |
| **Área funcional** | Categorías |
| **Descripción** | Organizar los productos por categorías y facilitar su consulta y mantenimiento. |
| **Usuarios y permisos** | Administrador y usuarios (matriz); permisos de escritura por precisar. |
| **Condiciones previas** | Datos de nombre, descripción y estado; categoría existente para editar. |
| **Funcionamiento esperado** | `RF-CAT-01`: recibir nombre, descripción y estado, validar nombre no duplicado y guardar; `RF-CAT-02`: modificar esos campos y confirmar cambios; `RF-CAT-03`: listar y filtrar por nombre, estado o fecha de creación. |
| **Validaciones y errores** | Rechazar nombres duplicados en la creación; contemplar campos inválidos, registro inexistente y fallo de almacenamiento. |
| **Resultado esperado** | Categorías registradas, actualizadas o listadas conforme a los filtros. |
| **Prioridad** | Alta en fila inicial; demás prioridades no diligenciadas. |
| **Reglas de negocio (RN)** | Estado activo o inactivo; no crear otra categoría con el mismo nombre. |
| **Observaciones** | Procedencia: M1 Categorias. Dependencia con Productos. La matriz no define eliminación de categorías ni reglas de longitud de campos. |

### 5.3. Productos

| Campo | Detalle / Especificación |
| :--- | :--- |
| **Código** | `RFP-01`, `RFP-02`, `RFP-03`, `RFP-04`. |
| **Versión** | 1.0 (Borrador). |
| **Fecha de creación** | 12/12/2026 (elaboración de esta ficha; no es la fecha original del requisito). |
| **Autor(es)** | Felipe Daniel Vargas Castro, William Andrés Popayán Cárdenas y Gabriel José Tamayo Pérez (equipo del proyecto; autor individual por confirmar). |
| **Área funcional** | Productos |
| **Descripción** | Gestionar el catálogo de componentes electrónicos y consultar su disponibilidad, precio y comportamiento comercial. |
| **Usuarios y permisos** | Administrador (fila inicial); la matriz menciona usuario para algunas consultas y operaciones, sin delimitar permisos. |
| **Condiciones previas** | Descripción, precio y categoría para alta; registro existente para actualizar, archivar o borrar; datos de ventas para estadísticas. |
| **Funcionamiento esperado** | `RFP-01`: crear productos con descripción, precio y categoría; `RFP-02`: mostrar cantidad restante tras ventas; `RFP-03`: consultar estadísticas de productos más y menos vendidos; `RFP-04`: actualizar, archivar y borrar productos. |
| **Validaciones y errores** | Validar datos y referencias; contemplar producto inexistente, fallo de consulta y operación no autorizada. Política de borrado por definir. |
| **Resultado esperado** | Catálogo actualizado, cantidades consultables y estadísticas disponibles cuando existan ventas. |
| **Prioridad** | Alta en fila inicial; demás prioridades no diligenciadas. |
| **Reglas de negocio (RN)** | El producto se relaciona con su categoría; se debe poder archivar o borrar conforme a las reglas que se aprueben. |
| **Observaciones** | Procedencia: M2 Productos. Consulta de precios integrada a esta área y al Inventario; no se crea un código adicional. Dependencias: Categorías, Inventario y Ventas. |

### 5.4. Proveedores

| Campo | Detalle / Especificación |
| :--- | :--- |
| **Código** | `PV-RF-1`, `PV-RF-2`, `PV-RF-3`, `PV-RF-4`, `PV-RF-5`, `PV-RF-6`. |
| **Versión** | 1.0 (Borrador). |
| **Fecha de creación** | 12/12/2026 (elaboración de esta ficha; no es la fecha original del requisito). |
| **Autor(es)** | Felipe Daniel Vargas Castro, William Andrés Popayán Cárdenas y Gabriel José Tamayo Pérez (equipo del proyecto; autor individual por confirmar). |
| **Área funcional** | Proveedores |
| **Descripción** | Mantener información de proveedores y facilitar el control y planificación de abastecimiento. |
| **Usuarios y permisos** | Administrador o empleado autorizado; solamente administrador para precio de costo y condiciones de pago según `RNF-0-04`. |
| **Condiciones previas** | Datos básicos del proveedor; proveedor existente para edición o eliminación; compras e inventario para consultas relacionadas. |
| **Funcionamiento esperado** | `PV-RF-1`: registrar nombre, NIT, teléfono, correo, dirección y tipo de insumos; `PV-RF-2`: editar datos; `PV-RF-3`: eliminar si no tiene compras asociadas; `PV-RF-4`: listar y filtrar por nombre, tipo o estado; `PV-RF-5`: consultar historial de compras; `PV-RF-6`: revisar stock y estadísticas de ventas al determinar cantidades a comprar. |
| **Validaciones y errores** | Impedir eliminación si existen compras asociadas; contemplar datos inválidos, inexistencia y restricciones de acceso. |
| **Resultado esperado** | Proveedores gestionados y su historial de compras disponible. |
| **Prioridad** | Alta en fila inicial; demás prioridades no diligenciadas. |
| **Reglas de negocio (RN)** | No eliminar proveedores con compras asociadas; proteger precio de costo y condiciones de pago. |
| **Observaciones** | Procedencia: M3 Proveedores. Dependencias: Compras, Inventario y Ventas. RNF aplicable: `RNF-0-04`. |

### 5.5. Compras

| Campo | Detalle / Especificación |
| :--- | :--- |
| **Código** | M4: `RFC-1`, `RFC-2`, `RFC-4`, `RFC-5`. Especificación Requerimientos: `RF1`, `RF2`, `RF3`. |
| **Versión** | 1.0 (Borrador). |
| **Fecha de creación** | 12/12/2026 (elaboración de esta ficha; no es la fecha original del requisito). |
| **Autor(es)** | Felipe Daniel Vargas Castro, William Andrés Popayán Cárdenas y Gabriel José Tamayo Pérez (equipo del proyecto; autor individual por confirmar). |
| **Área funcional** | Compras |
| **Descripción** | Registrar, consultar y mantener las compras de insumos y componentes del establecimiento, y facilitar pedidos de abastecimiento. |
| **Usuarios y permisos** | Administrador (ambas hojas). |
| **Condiciones previas** | Proveedor y productos identificables; cantidades, precios, fecha y número de factura del proveedor para registro según `RF1`. Para modificar, número de factura según `RF3`. |
| **Funcionamiento esperado** | `RFC-1`: generar ID automático para seguimiento del historial de compras; `RFC-2`: filtrar, editar, actualizar o eliminar compras; `RFC-4`: realizar pedidos según stock y estadísticas de ventas; `RF1`: registrar compra con NIT/RUT del proveedor, ID/nombre del producto, cantidad, precio, fecha y factura; `RF2`: buscar por identificación/nombre del proveedor, fecha o número de factura; `RF3`: buscar por factura y modificar producto, cantidad, fecha y precio. `RFC-5`: seguimiento de reparación con estados en reparación, finalizado y entregado; se desarrolla también en el área transversal de Soporte y reparación. |
| **Validaciones y errores** | Validar datos de compra, referencias y campos permitidos; contemplar factura no encontrada y fallo de almacenamiento. Las restricciones para eliminar compras no están especificadas. |
| **Resultado esperado** | Compra registrada o actualizada y localizable mediante los criterios establecidos; datos de abastecimiento consultables. |
| **Prioridad** | Media en `RFC-1` de M4; Alta en `RF1` de Especificación Requerimientos. Demás filas sin prioridad individual. |
| **Reglas de negocio (RN)** | Para modificar según `RF3`, usar el número de factura y los campos autorizados. La matriz no define `RFC-3`. |
| **Observaciones** | Fuente: M4 Compras y Especificación Requerimientos. RFC-5 se conserva en su hoja de origen y se referencia en Soporte y reparación. No existe RFC-3 en M4. Dependencias: Proveedores, Productos e Inventario. El título de RFC-1 habla de identificación de usuarios y su descripción de historial de compras; confirmar el objeto del ID. |

### 5.6. Inventario

| Campo | Detalle / Especificación |
| :--- | :--- |
| **Código** | `INV-RNF-01`, `INV-RNF-02`, `INV-RNF-03`, `INV-RNF-04`, `INV-RNF-05`, `INV-RNF-06`, `INV-RNF-07`. |
| **Versión** | 1.0 (Borrador). |
| **Fecha de creación** | 12/12/2026 (elaboración de esta ficha; no es la fecha original del requisito). |
| **Autor(es)** | Felipe Daniel Vargas Castro, William Andrés Popayán Cárdenas y Gabriel José Tamayo Pérez (equipo del proyecto; autor individual por confirmar). |
| **Área funcional** | Inventario |
| **Descripción** | Controlar existencias, características, entradas y salidas de componentes electrónicos, y consultar informes. |
| **Usuarios y permisos** | Administrador o encargado de inventario; solo usuarios autorizados modifican existencias según `INV-RNF-08` de RNF. |
| **Condiciones previas** | Producto identificable; marca, tipo, proveedor, precio y cantidad inicial según el registro; umbral mínimo para alertas. |
| **Funcionamiento esperado** | `INV-RNF-01`: registrar productos y datos básicos; `INV-RNF-02`: consultar cantidad, precio y características con filtros por marca, tipo o proveedor; `INV-RNF-03`: actualizar stock al agregar o vender unidades; `INV-RNF-04`: registrar entradas de proveedores o devoluciones; `INV-RNF-05`: registrar salidas por ventas, arreglos, muestras o daños; `INV-RNF-06`: generar alertas de stock bajo; `INV-RNF-07`: generar informes de cantidad, referencia y valor. |
| **Validaciones y errores** | Contemplar cantidades inválidas, producto no encontrado, fallos de actualización y permisos insuficientes. La matriz no especifica la política de stock negativo. |
| **Resultado esperado** | Existencias y movimientos actualizados, alertas disponibles e informes consultables. |
| **Prioridad** | Alta en `INV-RNF-01` de M5; demás filas sin prioridad individual. |
| **Reglas de negocio (RN)** | Actualizar existencias con los movimientos registrados y alertar cuando sean inferiores al mínimo establecido. |
| **Observaciones** | Fuente: M5 Inventario. Se omiten ejemplos de óptica y graduación ajenos al negocio, conservando los códigos y las funciones. RNF de NoFuncionales: `INV-RNF-01` (2–3 s), `INV-RNF-06` (disponibilidad y respaldo), `INV-RNF-08` (acceso y cifrado), `INV-RNF-13` (usabilidad), `INV-RNF-15` (compatibilidad). Los códigos coinciden con los de M6 y algunos RNF; distinguir por hoja. |

### 5.7. Alertas de inventario

| Campo | Detalle / Especificación |
| :--- | :--- |
| **Código** | `INV-RNF-01`, `INV-RNF-02`, `INV-RNF-03`, `INV-RNF-04`, `INV-RNF-07`. |
| **Versión** | 1.0 (Borrador). |
| **Fecha de creación** | 12/12/2026 (elaboración de esta ficha; no es la fecha original del requisito). |
| **Autor(es)** | Felipe Daniel Vargas Castro, William Andrés Popayán Cárdenas y Gabriel José Tamayo Pérez (equipo del proyecto; autor individual por confirmar). |
| **Área funcional** | Alertas de inventario |
| **Descripción** | Identificar necesidades de reposición mediante alertas de stock bajo o agotado, y gestionar su atención. |
| **Usuarios y permisos** | Administrador o encargado de inventario según M6; alcance de permisos individuales por definir. |
| **Condiciones previas** | Existencias registradas y mínimo definido para cada producto cuando corresponda. |
| **Funcionamiento esperado** | `INV-RNF-01`: generar alertas bajo el mínimo e identificar productos a reponer; `INV-RNF-02`: consultar producto, existencias y fecha de alerta; `INV-RNF-03`: notificar cuando el stock llegue a cero; `INV-RNF-04`: marcar alerta como atendida y conservar estado; `INV-RNF-07`: generar informes por cantidad, referencia y valor. |
| **Validaciones y errores** | Contemplar producto no encontrado, umbral sin definir, fallo de actualización o acceso no autorizado; política de alertas repetidas por definir. |
| **Resultado esperado** | Alertas de reposición o agotamiento consultables y estados de atención registrados, con informes disponibles. |
| **Prioridad** | Alta en `INV-RNF-01` de M6; demás filas sin prioridad individual. |
| **Reglas de negocio (RN)** | Generar alerta bajo el mínimo; notificar agotamiento al llegar a cero; mantener estado de atención. |
| **Observaciones** | Fuente: M6 Alertas de inventario. Dependencia de M5; INV-RNF-07 también se encuentra en M5. No se asignan códigos nuevos ni se confunden estos con los de NoFuncionales. |

### 5.8. Ventas (POS)

| Campo | Detalle / Especificación |
| :--- | :--- |
| **Código** | `VEN-RF-01` a `VEN-RF-06`. |
| **Versión** | 1.0 (Borrador). |
| **Fecha de creación** | 12/12/2026 (elaboración de esta ficha; no es la fecha original del requisito). |
| **Autor(es)** | Felipe Daniel Vargas Castro, William Andrés Popayán Cárdenas y Gabriel José Tamayo Pérez (equipo del proyecto; autor individual por confirmar). |
| **Área funcional** | Ventas (POS) |
| **Descripción** | Registrar las operaciones comerciales y facilitar la consulta de ventas e ingresos del establecimiento. |
| **Usuarios y permisos** | Usuario (matriz); RNF identifica vendedor y exige autenticación para el módulo. El alcance de cada permiso está por confirmar. |
| **Condiciones previas** | Usuario autenticado; información de la venta y, para modificación o consulta, registros existentes. |
| **Funcionamiento esperado** | `VEN-RF-01`: registrar ventas de productos y servicios; `VEN-RF-02`: consultar ventas mediante filtros diarios, mensuales o anuales; `VEN-RF-03`: actualizar o modificar ventas (la descripción menciona eliminar cuentas, alcance por aclarar); `VEN-RF-04`: realizar cierre de caja diario con registros del día; `VEN-RF-05`: calcular ventas e ingresos y permitir revisión diaria, semanal o mensual; `VEN-RF-06`: guardar la venta cerrada y permitir consulta posterior. |
| **Validaciones y errores** | Contemplar datos inválidos, permisos insuficientes y fallos de registro. Verificar que una venta confirmada quede registrada; reglas de anulación y modificación pendientes. |
| **Resultado esperado** | Ventas registradas, consultables y disponibles para cierres y revisión de ingresos. |
| **Prioridad** | Alta en fila inicial; demás prioridades no diligenciadas. |
| **Reglas de negocio (RN)** | Registrar la venta inmediatamente tras confirmación según RNF; acceso autenticado al módulo. |
| **Observaciones** | Procedencia: M7 VENTAS. Se excluyen ejemplos de óptica. RNF: `VEN-RNF-02` registro inmediato, `VEN-RNF-07` autenticación, `VEN-RNF-09` cifrado y acceso, `VEN-RNF-14` Chrome, Firefox y Edge. Dependencias: Productos, Inventario, Métodos de pago y Facturación. No se presume un sistema contable completo. |

### 5.9. Métodos de pago

| Campo | Detalle / Especificación |
| :--- | :--- |
| **Código** | `MDP-RF-01`, `MDP-RF-02`, `MDP-RF-03`, `MDP-RF-04`. |
| **Versión** | 1.0 (Borrador). |
| **Fecha de creación** | 12/12/2026 (elaboración de esta ficha; no es la fecha original del requisito). |
| **Autor(es)** | Felipe Daniel Vargas Castro, William Andrés Popayán Cárdenas y Gabriel José Tamayo Pérez (equipo del proyecto; autor individual por confirmar). |
| **Área funcional** | Métodos de pago |
| **Descripción** | Gestionar los medios de pago admitidos por el establecimiento en operaciones contra entrega. |
| **Usuarios y permisos** | Administrador o encargado de ventas; usuario para consultar medios activos, según la descripción de `MDP-RF-02`. |
| **Condiciones previas** | Información del medio de pago; registro existente para actualizar o deshabilitar. |
| **Funcionamiento esperado** | `MDP-RF-01`: agregar métodos como efectivo, tarjeta o transferencia; `MDP-RF-02`: mostrar los activos; `MDP-RF-03`: actualizar métodos (sin descripción específica en la matriz); `MDP-RF-04`: desactivar los que no estén disponibles o ya no se utilicen. |
| **Validaciones y errores** | Contemplar datos inválidos, método inexistente y acceso no autorizado; reglas de eliminación y duplicidad por definir. |
| **Resultado esperado** | Métodos de pago registrados y listado de medios activos disponible. |
| **Prioridad** | Alta en fila inicial; demás prioridades no diligenciadas. |
| **Reglas de negocio (RN)** | Operaciones contra entrega; solo mostrar medios activos. |
| **Observaciones** | Procedencia: M8 Metodo de Pago. No se infiere una pasarela de pagos en línea. El título de `MDP-RF-04` incluye eliminación, pero su descripción solo establece desactivación. Dependencia: Ventas. |

### 5.10. Facturación y reportes

| Campo | Detalle / Especificación |
| :--- | :--- |
| **Código** | Facturación: `FAC-RF-01`, `FAC-RF-02`, `FAC-RF-03`, `FAC-RF-04`; Crear factura (fila sin código). |
| **Versión** | 1.0 (Borrador). |
| **Fecha de creación** | 12/12/2026 (elaboración de esta ficha; no es la fecha original del requisito). |
| **Autor(es)** | Felipe Daniel Vargas Castro, William Andrés Popayán Cárdenas y Gabriel José Tamayo Pérez (equipo del proyecto; autor individual por confirmar). |
| **Área funcional** | Facturación y reportes |
| **Descripción** | Consolidar la información de clientes, productos y servicios para generar facturas y consultar reportes y gastos. |
| **Usuarios y permisos** | Administrador (fila inicial); la descripción de Crear factura menciona usuario. Acceso a información sensible por roles según RNF. |
| **Condiciones previas** | Datos del cliente, productos/servicios, precios, cantidades y valores; información de gastos y cartera para reportes según corresponda. |
| **Funcionamiento esperado** | `FAC-RF-01`: registrar clientes y productos/servicios con precios, cantidades y detalles; fila Crear factura: generar factura con datos personales, productos y valores; `FAC-RF-02`: consultar cartera e informes de ventas, gastos, impuestos y otros indicadores; `FAC-RF-03`: registrar y categorizar gastos y adjuntar documentos de soporte; `FAC-RF-04`: generar facturas físicas o digitales y contemplar envío por correo electrónico. |
| **Validaciones y errores** | Validar datos y permisos; contemplar fallos de generación, almacenamiento o envío. Reglas tributarias, cálculos y formato legal no están definidos en la matriz consultada. |
| **Resultado esperado** | Facturas generadas y datos de gastos, cartera y reportes consultables según alcance aprobado. |
| **Prioridad** | Alta en fila inicial; demás prioridades no diligenciadas. |
| **Reglas de negocio (RN)** | Restringir información sensible por roles; conservar los datos de clientes y operaciones que corresponda. |
| **Observaciones** | Procedencia: M9 Facturación. RNF: `FAC-RNF-10` roles, `FAC-RNF-11` usabilidad, `FAC-RNF-17` Chrome y Edge. Códigos compartidos con Devoluciones; la fila Crear factura no tiene código. No se presume integración DIAN ni proveedor de correo. Reportes de inventario y ventas también aparecen en sus áreas de origen. |

### 5.11. Devoluciones

| Campo | Detalle / Especificación |
| :--- | :--- |
| **Código** | Devolución: `FAC-RF-01`, `FAC-RF-02`, `FAC-RF-03`; Consultar devoluciones (fila sin código). |
| **Versión** | 1.0 (Borrador). |
| **Fecha de creación** | 12/12/2026 (elaboración de esta ficha; no es la fecha original del requisito). |
| **Autor(es)** | Felipe Daniel Vargas Castro, William Andrés Popayán Cárdenas y Gabriel José Tamayo Pérez (equipo del proyecto; autor individual por confirmar). |
| **Área funcional** | Devoluciones |
| **Descripción** | Registrar devoluciones y controlar su estado y efecto sobre las existencias. |
| **Usuarios y permisos** | Administrador (matriz). |
| **Condiciones previas** | Producto identificado; fecha, cantidad y motivo; devolución registrada para consultar o cambiar estado. |
| **Funcionamiento esperado** | `FAC-RF-01`: registrar devolución y guardar fecha, cantidad y motivo; fila Consultar devoluciones: mostrar producto, cantidad, fecha y motivo; `FAC-RF-02`: verificar estado del producto y actualizar inventario cuando se apruebe la devolución; `FAC-RF-03`: gestionar estado pendiente, aprobado o rechazado. |
| **Validaciones y errores** | Contemplar datos inválidos, devolución inexistente, cambios de estado no autorizados y fallos de actualización de existencias. |
| **Resultado esperado** | Devolución registrada y consultable, estado actualizado e inventario ajustado cuando corresponda. |
| **Prioridad** | Alta en fila inicial; demás prioridades no diligenciadas. |
| **Reglas de negocio (RN)** | Solo reincorporar existencias cuando la devolución sea aprobada y se verifique el estado del producto. |
| **Observaciones** | Procedencia: M10 DEVOLUCIONES. Los códigos coinciden con los de Facturación; distinguir por hoja. No se asigna código a Consultar devoluciones. Dependencia: Inventario. |

### 5.12. Visualizador

| Campo | Detalle / Especificación |
| :--- | :--- |
| **Código** | `V3D-RF-01`, `V3D-RF-02`, `V3D-RF-03`, `V3D-RF-04` en M11 y M12; las ocho filas se consolidan en un solo módulo. |
| **Versión** | 1.0 (Borrador). |
| **Fecha de creación** | 12/12/2026 (elaboración de esta ficha; no es la fecha original del requisito). |
| **Autor(es)** | Felipe Daniel Vargas Castro, William Andrés Popayán Cárdenas y Gabriel José Tamayo Pérez (equipo del proyecto; autor individual por confirmar). |
| **Área funcional** | Visualizador |
| **Descripción** | Permitir consultar representaciones interactivas de dispositivos y sus componentes, con acceso a modalidades 2D y 3D en un solo módulo. |
| **Usuarios y permisos** | Cliente y administrador (matriz); permisos de gestión de recursos por precisar. |
| **Condiciones previas** | Representación disponible del dispositivo y navegador compatible; comando escrito o selección según el requisito. |
| **Funcionamiento esperado** | `V3D-RF-01`: cargar y mostrar la representación disponible; `V3D-RF-02`: analizar comandos escritos y precargar una representación relacionada con el dispositivo solicitado; `V3D-RF-03`: permitir acercamiento y alejamiento (zoom), cambio de ángulo según modalidad y rotación de 360 grados en modelos tridimensionales; `V3D-RF-04`: detectar el requerimiento y cargar una representación precargada (título original Ajustar a Escala). |
| **Validaciones y errores** | Contemplar recursos inexistentes o inválidos, carga fallida y dispositivo sin representación. No se especifica el comportamiento exacto ante coincidencias aproximadas. |
| **Resultado esperado** | Representación del dispositivo cargada y consultable mediante los controles correspondientes a la modalidad. |
| **Prioridad** | Alta en la fila inicial de ambas hojas; demás prioridades no diligenciadas. |
| **Reglas de negocio (RN)** | Las modalidades son capacidades del Visualizador, no módulos independientes. La rotación de 360 grados aplica a modelos tridimensionales. |
| **Observaciones** | Procedencia: M11 y M12. Se conservan los prefijos históricos y se distingue la hoja de origen (M11 y M12). RNF: `V3D-RNF-04` inicio en menos de 3 clics (la matriz usa prueba virtual, término pendiente de revisión), `V3D-RNF-05` carga/renderizado inferior a 3 s en gama media, `V3D-RNF-12` fidelidad de color/textura del 90 % (métrica por definir), `V3D-RNF-16` Chrome y móviles recientes. Blender aporta recursos; no se presume integración de IA ni reconocimiento por cámara. El título Ajustar a Escala no especifica una operación medible de escala; debe aclararse con el equipo. |

### 5.13. Seguridad

| Campo | Detalle / Especificación |
| :--- | :--- |
| **Código** | `RF-01`, `RF-01-2`, `RF-2`, `RF-3`. |
| **Versión** | 1.0 (Borrador). |
| **Fecha de creación** | 12/12/2026 (elaboración de esta ficha; no es la fecha original del requisito). |
| **Autor(es)** | Felipe Daniel Vargas Castro, William Andrés Popayán Cárdenas y Gabriel José Tamayo Pérez (equipo del proyecto; autor individual por confirmar). |
| **Área funcional** | Seguridad |
| **Descripción** | Proteger el acceso, recuperar credenciales, consultar cambios administrativos y evitar anuncios intrusivos. |
| **Usuarios y permisos** | Administrador y usuarios según M13. Los permisos de bitácora y rectificación deben precisarse. |
| **Condiciones previas** | Credenciales y cuenta cuando corresponda; registros de cambios para consultar bitácora. |
| **Funcionamiento esperado** | `RF-01`: autenticar con credenciales; la matriz contempla registrar al cliente tras su primera compra. `RF-01-2`: recuperar contraseña o credenciales perdidas; `RF-2`: consultar bitácora de cambios administrativos para corregir errores; `RF-3`: evitar anuncios que interrumpan la visualización de la página. |
| **Validaciones y errores** | Contemplar credenciales inválidas, recuperación fallida y accesos no autorizados; mecanismo concreto de recuperación y auditoría por definir. |
| **Resultado esperado** | Acceso controlado, recuperación de credenciales disponible y cambios administrativos consultables; interfaz sin anuncios intrusivos. |
| **Prioridad** | Muy alta en `RF-01`; demás filas sin prioridad individual. |
| **Reglas de negocio (RN)** | La condición de registro tras primera compra está en RF-01; su alcance y el procedimiento requieren validación. Los permisos deben respetar las restricciones de NoFuncionales. |
| **Observaciones** | Fuente: M13 Seguridad. RNF aplicables: `VEN-RNF-07`, `INV-RNF-08`, `VEN-RNF-09`, `RNF-0-04`, `FAC-RNF-10`. No se define proveedor de identidad, mecanismo publicitario ni método de cifrado específico. |

### 5.14. Soporte y reparación (transversal)

| Campo | Detalle / Especificación |
| :--- | :--- |
| **Código** | `RFC-5` (M4 Compras) y `RNF-04` (M0 Usuarios). Solicitudes de reparación: alcance complementario de la ERS, sin código independiente en la matriz vigente. |
| **Versión** | 1.0 (Borrador). |
| **Fecha de creación** | 12/12/2026 (elaboración de esta ficha; no es la fecha original del requisito). |
| **Autor(es)** | Felipe Daniel Vargas Castro, William Andrés Popayán Cárdenas y Gabriel José Tamayo Pérez (equipo del proyecto; autor individual por confirmar). |
| **Área funcional** | Soporte y reparación |
| **Descripción** | Facilitar la solicitud de reparación y el seguimiento de dispositivos electrónicos. |
| **Usuarios y permisos** | Cliente/usuario para consulta; administrador para gestionar solicitudes según ERS. Técnicos beneficiarios según ERS; permisos específicos por confirmar. |
| **Condiciones previas** | Solicitud o dispositivo registrado para consultar seguimiento; campos de solicitud por definir. |
| **Funcionamiento esperado** | Según ERS: recibir y gestionar solicitudes de reparación. `RFC-5`: mostrar seguimiento con estados en reparación, finalizado y entregado. `RNF-04`: informar al cliente sobre el avance de la reparación. |
| **Validaciones y errores** | Contemplar consulta sin registro, falta de autorización y fallo de conexión. Reglas de transición y requisitos de solicitud no detallados en la matriz. |
| **Resultado esperado** | Cliente informado del estado de la reparación; solicitudes gestionables conforme a la ERS. |
| **Prioridad** | No especificada individualmente; `RFC-5` pertenece a hoja cuya fila inicial tiene Media, y `RNF-04` a hoja cuya fila inicial tiene Alta. |
| **Reglas de negocio (RN)** | Usar estados documentados; no se presume que cualquier usuario pueda modificar el estado. |
| **Observaciones** | Procedencia: M0 Usuarios; M4 Compras; ERS. Área transversal; no es una hoja independiente de la matriz. Se conserva la ubicación original de los requisitos. El registro de solicitudes es complementario según ERS, no un nuevo RF aprobado. |

### 5.15. Copias de seguridad (transversal)

| Campo | Detalle / Especificación |
| :--- | :--- |
| **Código** | `INV-RNF-06` (NoFuncionales, fila 11). No es un RF independiente. |
| **Versión** | 1.0 (Borrador). |
| **Fecha de creación** | 12/12/2026 (elaboración de esta ficha; no es la fecha original del requisito). |
| **Autor(es)** | Felipe Daniel Vargas Castro, William Andrés Popayán Cárdenas y Gabriel José Tamayo Pérez (equipo del proyecto; autor individual por confirmar). |
| **Área funcional** | Copias de seguridad |
| **Descripción** | Proteger la información del sistema y favorecer la disponibilidad y recuperación de datos. |
| **Usuarios y permisos** | Administrador (RNF); equipo autorizado de desarrollo/operación según la organización técnica del README. |
| **Condiciones previas** | Base de datos y almacenamiento de respaldo disponibles; acceso autorizado a los servicios seleccionados. |
| **Funcionamiento esperado** | `INV-RNF-06`: generar copias de seguridad automáticas y mantener disponibilidad mínima del 96 % del horario laboral. El README contempla almacenamiento en Backblaze B2 y recuperación conforme a las políticas del proyecto; no define un procedimiento detallado. |
| **Validaciones y errores** | Contemplar fallos de respaldo, conexión o almacenamiento; verificación y recuperación de copias como criterios propuestos de revisión. |
| **Resultado esperado** | Copias generadas conforme a la configuración y disponibles para recuperación; disponibilidad evaluable conforme al RNF. |
| **Prioridad** | Alta según la fila `INV-RNF-06` de requisitos no funcionales. |
| **Reglas de negocio (RN)** | Proteger respaldos y credenciales; no almacenar copias de producción dentro de GitHub según README. |
| **Observaciones** | Procedencia: NoFuncionales. Área transversal derivada de NoFuncionales. MySQL Community/Enzonic y Backblaze B2 son decisiones técnicas del proyecto según el README previo. Frecuencia, retención, procedimiento de recuperación y tiempos de recuperación no se especifican en esta matriz. |

### 5.16. Requisitos no funcionales transversales

Los siguientes requisitos corresponden a la hoja `NoFuncionales` de la matriz vigente. Se conservan sus códigos, prioridades y valores de aceptación. No se convierten en requisitos funcionales.

| Código | Condición documentada | Prioridad |
| :--- | :--- | :--- |
| `INV-RNF-01` | Tiempo de respuesta, El sistema debe mostrar consultas y actualizaciones de inventario en un máximo de 2–3 segundos. | Alta |
| `VEN-RNF-02` | Registro inmediato. La venta debe quedar registrada en la BD inmediatamente después de confirmar. | Alta |
| `V3D-RNF-04` | Flujo simple. La prueba virtual (término de la matriz; alcance por confirmar) debe iniciarse en menos de 3 clics. | Alta |
| `V3D-RNF-05` | Renderizado rápido. El modelo 3D debe cargar y renderizarse en menos de 3 segundos en dispositivos de gama media. | Alta |
| `INV-RNF-06` | Disponibilidad y Backups, El sistema debe estar disponible mínimo el 96% del horario laboral y generar copias de seguridad automáticas. | Alta |
| `VEN-RNF-07` | Control de acceso. El sistema debe requerir autenticación exclusiva para ingresar al módulo. | Alta |
| `INV-RNF-08` | Acceso restringido. Solo usuarios autorizados podrán modificar inventario; los datos deben almacenarse cifrados. | Alta |
| `VEN-RNF-09` | Protección del dato. Debe cifrar datos y evitar accesos no autorizados posteriores a la autenticación. | Alta |
| `RNF-0-04` | Solo el rol de Administrador tendrá acceso a los campos "Precio de Costo" y "Condiciones de Pago" del Proveedor | Alta |
| `FAC-RNF-10` | Manejo por roles. Debe haber roles de seguridad para controlar acceso a la información sensible. | Alta |
| `FAC-RNF-11` | Uso intuitivo. El módulo debe ser fácil de entender y operar. | Media |
| `V3D-RNF-12` | Fidelidad visual. Colores y texturas deben tener precisión mínima del 90% respecto al producto real. | Media |
| `INV-RNF-13` | Facilidad de uso. La interfaz debe ser clara y simple, permitiendo uso sin capacitación avanzada. | Media |
| `VEN-RNF-14` | Navegadores soportados. El módulo debe funcionar en Chrome, Firefox y Edge. | Media |
| `INV-RNF-15` | Multidispositivo. Debe funcionar en PC, portátiles y celulares utilizados en el establecimiento (referencia a la óptica en la fuente, pendiente de corrección). | Media |
| `V3D-RNF-16` | Compatible con navegadores. Debe funcionar correctamente al menos en Chrome y dispositivos móviles recientes. | Media |
| `FAC-RNF-17` | Navegadores. El sistema debe ser compatible con Chrome y Edge. | Alta |

### 5.17. Consideraciones de trazabilidad documental

- La matriz adjunta el 12/12/2026 será la fuente de referencia hasta que se suministre una nueva versión. La fecha de entrega no implica que todas las filas estén aprobadas.
- Los nombres M0–M13 identifican las hojas, no sustituyen los ID numéricos internos, que presentan inconsistencias. Se conserva la nomenclatura original de los requisitos.
- Los códigos INV-RNF aparecen tanto en M5 y M6 como en NoFuncionales; FAC-RF se repite entre M9 y M10. Los códigos V3D-RF se repiten en M11 y M12. La identificación inequívoca requiere código y hoja de origen.
- M9 contiene la fila Crear factura sin código; M10 contiene Consultar devoluciones sin código. MDP-RF-03 carece de descripción. M4 omite RFC-3. No se inventan identificadores ni datos faltantes.
- Algunos títulos de M0 y M4 no corresponden plenamente a sus descripciones; se mantienen las diferencias documentadas.
- La matriz aún contiene ejemplos de óptica en varias hojas y una hoja RNF oculta con datos de otro proyecto. Se excluyen del README los ejemplos ajenos y esa hoja, sin alterar el Excel suministrado.
- Las modalidades del Visualizador se consideran capacidades del mismo módulo. La fidelidad visual del 90 % y las condiciones de medición de tiempos requieren criterios de prueba definidos.
- Toda modificación futura del alcance deberá reflejarse primero en la matriz vigente y luego en esta documentación.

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
- `MATRIZ DE_REQUISITOS_GRUPO 3_  PÁGINA INTERACTIVA PARA VISUALIZACIÓN DE PROCESOS DE ARREGLO DESARME Y MODIFICACIÓN DE DISPOSITIVOS ELECTRÓNICOS(1).xlsx` – matriz vigente suministrada el 12/12/2026; referencia principal de los requisitos.

---

**Página de Soporte Total | Grupo 3 – ADSO | SENA 2026**
