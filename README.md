# 📋 Página de Soporte Total – Especificación y Diagramación de Casos de Uso UML

### Servicio Nacional de Aprendizaje (SENA) | Regional Boyacá – Centro Minero

**Proyecto formativo:** Página de Soporte Total  
**Cliente:** Jesús Briceño – Propietario de Soporte Total  
**Programa de Formación:** Tecnólogo en Análisis y Desarrollo de Software (ADSO)  
**Ficha:** 3490984  
**Grupo:** 3  
**Competencia:** `220501093` - Evaluar requisitos de la solución de software de acuerdo con metodologías de análisis y estándares.  
**Resultado de Aprendizaje (RAP):** `RAP 02` - Modelar las funciones del software de acuerdo con el informe de requisitos técnicos.

---

## 📌 1. Propósito del Repositorio

Este repositorio organiza la documentación, las plantillas y los diagramas de casos de uso UML del proyecto formativo **Página de Soporte Total**, una plataforma web orientada a la gestión del inventario, la comercialización de componentes electrónicos y los servicios de reparación del establecimiento.

El objetivo es articular los **Requisitos Funcionales (RF)** establecidos en la Especificación de Requisitos de Software (ERS), elaborada bajo la plantilla IEEE 830 del proyecto, con las historias de usuario, las especificaciones formales y los diagramas de interacción entre los actores y el sistema.

### Alcance funcional de referencia

La siguiente agrupación organiza las funcionalidades identificadas en el IEEE y la matriz de requisitos. No sustituye la clasificación ni la codificación original de los requisitos.

| Área funcional | Funcionalidades contempladas |
| :--- | :--- |
| Usuarios y seguridad | Registro de usuarios, gestión de perfiles, autenticación, recuperación de credenciales y control de acceso. |
| Categorías | Crear, actualizar y consultar categorías de productos. |
| Productos | Registrar, actualizar, archivar y consultar productos y su información comercial. |
| Proveedores | Registrar, actualizar y consultar proveedores e historial de compras. |
| Compras | Registrar compras de insumos y productos, buscar y modificar compras registradas. |
| Inventario y alertas | Consultar existencias, registrar entradas y salidas, actualizar stock y gestionar alertas de inventario. |
| Ventas | Registrar, consultar y actualizar ventas, realizar cierres de caja y consultar información comercial. |
| Métodos de pago | Registrar, consultar, actualizar y deshabilitar métodos de pago para operaciones contra entrega. |
| Facturación y reportes | Generar facturas, consultar reportes y gestionar información de gastos, conforme a los requisitos aplicables. |
| Devoluciones | Registrar y consultar devoluciones, gestionar su estado y actualizar existencias cuando corresponda. |
| Soporte y reparación | Solicitar servicios de reparación y consultar el seguimiento de los dispositivos y sus estados. |
| Visualizador | Consultar representaciones interactivas de dispositivos en modalidades 2D y 3D, incluyendo los controles correspondientes a cada modalidad. |

Las copias de seguridad, la disponibilidad, la seguridad, el rendimiento y la compatibilidad deberán considerarse conforme a los requisitos no funcionales aplicables. Si una operación de respaldo requiere interacción con un actor, deberá verificarse su requisito funcional asociado antes de modelarla como caso de uso independiente.

---

## 📁 2. Estructura del Repositorio

Se propone la siguiente estructura para organizar los documentos del proyecto. Los nombres de archivo y directorios indican su destino previsto; deberán ajustarse a los archivos efectivamente incorporados al repositorio.

```text
├── docs/
│   ├── Formato_Plantilla_Casos_de_Uso_UML_SENA.pdf
│   ├── requisitos/
│   │   ├── IEEE830_GRUPO3_SOPORTE_TOTAL_PÁGINA.docx
│   │   └── matriz_requisitos_soporte_total.xlsx
│   ├── especificaciones_casos_de_uso/
│   └── diagramas/
│       ├── usuarios_seguridad/
│       ├── categorias/
│       ├── productos/
│       ├── proveedores/
│       ├── compras/
│       ├── inventario_alertas/
│       ├── ventas/
│       ├── metodos_pago/
│       ├── facturacion_reportes/
│       ├── devoluciones/
│       ├── soporte_reparacion/
│       └── visualizador/
├── templates/
│   ├── plantilla_caso_de_uso.md
│   └── plantilla_caso_de_uso.docx
└── README.md
```

Los diagramas podrán almacenarse en formato editable y exportarse como PNG o SVG. Las fichas de especificación deberán conservar la identificación de los requisitos funcionales correspondientes.

---

## 🚀 3. Instrucciones Paso a Paso para Aprendices

Para diligenciar correctamente la documentación de cada caso de uso de Página de Soporte Total, se seguirá este flujo de trabajo:

```text
[1. Identificar RF] → [2. Modelar diagrama UML] → [3. Exportar imagen/SVG] → [4. Diligenciar especificación] → [5. Validar y controlar versiones]
```

### Paso 1: Identificación y Alcance

* Revisar el apartado **3.1 Requerimientos Funcionales** del IEEE y la matriz de requisitos de Página de Soporte Total.
* Consultar el apartado **4 Historias de Usuario** y el apartado **5.1 Diagramas de Casos de Uso** para mantener coherencia con el modelado previo.
* Seleccionar un requisito funcional utilizando su código original, por ejemplo, `RF-CAT-01` (creación de categorías), `RFP-01` (creación de productos) o `VEN-RF-01` (registro de ventas).
* Identificar el actor que inicia la interacción y delimitar el objetivo que pretende alcanzar.
* Verificar las restricciones y requisitos no funcionales del apartado 3.2 que sean aplicables al caso de uso.

### Paso 2: Construcción del Diagrama UML

* Utilizar una herramienta CASE recomendada:
  * [Draw.io](https://app.diagrams.net/)
  * [StarUML](https://staruml.io/)
  * [PlantUML](https://plantuml.com/)
  * Astah / Enterprise Architect.
* **Reglas de Modelado UML:**
  * **Límite del Sistema (*Boundary*):** encierra los casos de uso de Página de Soporte Total o del área funcional que se esté representando.
  * **Actores (*Stickman*):** representan roles o sistemas externos al límite del software. Como convención visual, se podrán ubicar los actores primarios a la izquierda y los de apoyo a la derecha.
    * **Administrador:** gestiona las funciones administrativas autorizadas del establecimiento.
    * **Usuario o cliente:** interactúa con la plataforma según los permisos y requisitos definidos, incluyendo la consulta de productos, las solicitudes de reparación y el Visualizador.
    * **Técnico u otros roles del establecimiento:** participan cuando el requisito funcional correspondiente establece su interacción con el sistema.
    * Los servicios externos podrán representarse como actores secundarios cuando participen directamente en el caso de uso. MySQL, como base de datos interna de la solución, no se modelará como actor por el solo hecho de estar alojado remotamente.
  * **Asociación:** línea continua que relaciona un actor con un caso de uso.
  * **Relación `<<include>>`:** representa un comportamiento obligatorio incorporado al caso de uso base; la flecha discontinua apunta al caso incluido.
  * **Relación `<<extend>>`:** representa un comportamiento adicional que se incorpora al caso de uso base bajo determinadas condiciones; la flecha discontinua apunta al caso base. No todo error o flujo alternativo requiere un caso de uso independiente.
* Exportar el diagrama en PNG o SVG y guardar el archivo en el directorio del área correspondiente.

### Paso 3: Diligenciamiento de la Ficha Técnica

Completar los campos de la plantilla institucional con información concisa, técnica y verificable, conforme al IEEE y a la matriz de requisitos del proyecto. Describir las acciones del actor y las respuestas del sistema en su orden de ejecución, incluyendo los flujos alternativos y las postcondiciones.

### Paso 4: Validación y Control de Versiones

Verificar la correspondencia entre los requisitos funcionales, las historias de usuario, los diagramas y las fichas técnicas. Registrar los cambios mediante Git y GitHub, conservando las versiones y los responsables de las modificaciones.

---

## 📝 4. Plantilla de Especificación (Estructura Estándar)

A continuación se presenta la tabla en formato Markdown lista para ser copiada y completada por cada caso de uso de Página de Soporte Total. Los códigos de caso de uso son independientes de los códigos de requisito funcional.

```markdown
| Campo | Detalle / Especificación |
| :--- | :--- |
| **Código** | `CU0# - Nombre_del_caso_de_uso` |
| **Versión** | 1.0 (Borrador / Revisión / Aprobado) |
| **Fecha de Creación** | DD/MM/AAAA |
| **Autor(es)** | Nombres y apellidos de los aprendices responsables |
| **Requisito(s) Asociado(s)** | Código original y descripción del RF según el IEEE y la matriz (ej. `RF-CAT-01` - Gestionar la creación de categorías). |
| **Descripción** | Resumen conciso del objetivo y resultado del caso de uso. |
| **Actor(es)** | **Principal:** Rol que inicia la interacción.<br>**Secundario(s):** Roles o servicios externos que participan, cuando corresponda. |
| **Precondiciones** | Requisitos y estados previos necesarios antes de ejecutar el flujo (ej. sesión activa y permisos, cuando sean exigidos). |
| **Flujo Normal (Principal)** | **Ejemplo: Crear categoría (`RF-CAT-01`).**<br>1. El actor autorizado selecciona la opción de crear categoría.<br>2. El sistema presenta el formulario.<br>3. El actor ingresa el nombre, descripción y estado.<br>4. El sistema valida los datos y verifica que el nombre no esté duplicado.<br>5. El actor confirma la operación.<br>6. El sistema guarda la categoría y muestra la confirmación. |
| **Flujo Alternativo / Excepciones** | **4a. Datos inválidos:** el sistema informa los datos que deben corregirse y no registra la categoría.<br>**4b. Nombre duplicado:** el sistema notifica la duplicidad e impide el registro.<br>**6a. Error de almacenamiento:** el sistema informa el fallo sin confirmar un registro exitoso. |
| **Postcondiciones** | Estado del sistema después de finalizar el caso de uso (ej. categoría registrada y disponible para consulta). |
| **Prioridad** | Alta / Media / Baja, según el requisito asociado. |
| **Reglas de Negocio (RN)** | Restricciones y validaciones del dominio (ej. no duplicar nombres de categorías). |
| **Observaciones** | Dependencias técnicas, requisitos no funcionales aplicables o consideraciones adicionales. |
```

Los flujos de la tabla son ejemplos de especificación derivados del requisito de categorías; deberán validarse antes de considerarse aprobados.

---

## 💡 5. Ejemplos Orientadores del Proyecto

Los siguientes ejemplos se derivan de los requisitos de Página de Soporte Total. Son referencias para elaborar las fichas y diagramas; no constituyen una numeración definitiva de casos de uso ni archivos ya incorporados al repositorio.

| Caso de uso orientador | Requisito funcional de referencia | Descripción |
| :--- | :--- | :--- |
| Crear categoría | `RF-CAT-01` | Registrar nombre, descripción y estado de una categoría, evitando duplicidades. |
| Registrar producto | `RFP-01` | Incorporar productos electrónicos con su descripción, precio y categoría. |
| Registrar proveedor | `PV-RF-1` | Registrar la información básica de un proveedor. |
| Registrar compra | `RF1` (Gestionar compras) | Registrar la compra de insumos y productos del establecimiento. |
| Registrar venta | `VEN-RF-01` | Registrar las ventas realizadas y conservar su información en el sistema. |
| Consultar métodos de pago | `MDP-RF-02` | Mostrar los métodos de pago activos disponibles para la operación contra entrega. |
| Visualizar dispositivo | `V3D-RF-01` (hojas de Visualizador 2D y 3D) | Cargar y mostrar una representación del dispositivo en la modalidad correspondiente dentro del Visualizador. |
| Interactuar con el dispositivo | `V3D-RF-03` (hojas de Visualizador 2D y 3D) | Utilizar los controles de interacción disponibles según la modalidad seleccionada. |
| Consultar seguimiento de reparación | `RFC-5` (Compras, según la matriz) | Consultar el estado de una reparación: en reparación, finalizado o entregado. |

La decisión de representar comportamientos mediante `<<include>>` o `<<extend>>` dependerá de la obligatoriedad y las condiciones establecidas en el flujo de cada caso de uso. La autenticación podrá ser una precondición cuando el actor ya deba contar con una sesión activa.

### Consideraciones de trazabilidad documental

* La matriz de requisitos contiene códigos repetidos entre distintas áreas (por ejemplo, `V3D-RF-01` en ambas modalidades del Visualizador y `FAC-RF-01` en facturación y devolución). Mientras se unifica la codificación, se deberá indicar también el área u hoja de origen al citar un requisito ambiguo.
* Se conservará **Visualizador** como nombre general del módulo; las modalidades 2D y 3D serán capacidades de este.
* Las referencias heredadas a otros establecimientos o proyectos deberán revisarse en el IEEE y la matriz antes de aprobar sus especificaciones. No se considerarán nuevas funcionalidades por aparecer en una plantilla ajena al proyecto.
* Los requisitos y códigos originales no se modificarán desde este README. Cualquier corrección de la matriz deberá gestionarse mediante control de versiones y validación del equipo.

---

## ⚖️ 6. Criterios de Evaluación y Buenas Prácticas

| Aspecto | Criterio de Aceptación (SENA) |
| :--- | :--- |
| **Consistencia** | Los nombres de los casos de uso deben iniciar con un **verbo en infinitivo** (ej. Registrar, Consultar, Modificar, Visualizar, Emitir). |
| **Trazabilidad** | Todo caso de uso debe vincularse al menos a un requisito funcional de Página de Soporte Total, utilizando el código original y su módulo cuando sea necesario. |
| **Completitud de Flujos** | El flujo normal debe describir en orden las acciones del actor y las respuestas del sistema. |
| **Manejo de Errores** | Los flujos alternativos deben contemplar fallos de validación, cortes de red o denegaciones de permiso, según corresponda. |
| **Claridad de Actores** | No confundir los roles externos con componentes internos del software, botones, formularios o bases de datos internas. |

---

## 👥 Equipo de Trabajo y Créditos

* **Proyecto:** Página de Soporte Total.
* **Cliente:** Jesús Briceño – Soporte Total.
* **Equipo de desarrollo:** Grupo 3 – ADSO, ficha 3490984.
  * Felipe Daniel Vargas Castro.
  * William Andrés Popayán Cárdenas.
  * Gabriel José Tamayo Pérez.
* **Centro:** SENA Centro Minero – Regional Boyacá (Sogamoso, Colombia).
* **Coordinación:** Área de Teleinformática, Sistemas y Software (ADSO).
* **Vigencia:** Año 2026.

### Documentos de referencia

* `IEEE830_GRUPO3_SOPORTE_TOTAL_PÁGINA.docx` – versión consultada en Google Drive, modificada el 22/11/2026.
* `MATRIZ DE_REQUISITOS_GRUPO 3_  PÁGINA INTERACTIVA PARA VISUALIZACIÓN DE PROCESOS DE ARREGLO DESARME Y MODIFICACIÓN DE DISPOSITIVOS ELECTRÓNICOS.xlsx` – versión consultada en Google Drive, modificada el 20/11/2026.
* README institucional de Especificación y Diagramación de Casos de Uso UML – SENA.

---

**Página de Soporte Total | Grupo 3 – ADSO | SENA 2026**
