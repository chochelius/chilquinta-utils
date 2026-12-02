# Generador de Glosas OSF (`v1.8.1`)

Herramienta web autocontenida desarrollada en **HTML5, Bootstrap 5 y JavaScript puro** para estandarizar, validar y agilizar la redacción de glosas operativas en **OpenSmartFlex (OSF)** para el Contact Center de Chilquinta y empresas filiales (*Litoral, LuzLinares, LuzParral y Energía de Casablanca*).

Funciona de manera **100 % local (`file://`)**, sin necesidad de servidor, backend ni instalación de dependencias, garantizando privacidad total de los datos del cliente durante la atención.

---

## Características principales

* **Salida estandarizada en mayúsculas:** Conversión automática mediante `.toLocaleUpperCase("es-CL")` tanto al digitar en los campos como al editar manualmente el área de texto o copiar al portapapeles.
* **Buscador rápido en tiempo real:** Filtro instantáneo por palabra clave, causal o tipo de trámite sobre todo el catálogo de glosas.
* **Persistencia inteligente en sesión (`datosSesion`):** Al cambiar entre distintos tipos de glosa sin presionar *Limpiar datos*, se conservan automáticamente los datos compartidos de la llamada (Nombre, RUT, Teléfono, ID de llamado, Correo, N° GI, Referencia, etc.).
* **Firma del ejecutivo persistente (`localStorage`):** El nombre o firma del ejecutivo queda guardado localmente en el navegador y se mantiene incluso después de limpiar el formulario entre llamadas.
* **Autoformato de RUT chileno:** Formateo automático con puntos y guion verificador (`12.345.678-9`) en tiempo real.
* **Corrector ortográfico selectivo:** Revisión ortográfica nativa (`spellcheck`) activada exclusivamente en campos descriptivos y desactivada en nombres propios, correos, RUT, identificadores numéricos y vista previa.
* **Fichas secundarias de derivación:** Generación automática bajo separador (`----------------------------------`) para **Reconexiones**, **Anular Financiación** y **Prioridades 1**, sincronizando campos comunes para evitar doble digitación.
* **Scripts de lectura obligatoria integrados:**
  * **Carta SEC:** Despliegue automático en Reclamos por Cargos, Quejas y Recursos de Reposición con interpolación del N° de registro y plazos normativos.
  * **Carta Electro (`Anexo 03-1`):** Despliegue automático en trámites de pacientes electrodependientes con sincronización en vivo de Solicitante, N° Solicitud, N° Cliente, Dirección, Comuna y Empresa Distribuidora, más copiado directo del script.

---

## Catálogo de glosas soportadas

1. **Gestión de Interacción (GI):**
   * GI Estándar (Atención General)
   * GI Abierta al Back Office (BO) — Genérica
   * Emisión de Cupones de Pago (Parcial, 3er Saldo, Saldo Total, Saldo Anterior, Cuota Convenio)
   * Ingreso de Lectura Aportada (PELAP)
   * Ingreso de Financiación / Convenio de Deuda (Plan 25 / Plan 138) y Anulación de Financiación
   * Reconexiones por Pago Vencidas (`>24 hrs`)
   * Cambio de Dirección, Titular y Trámites Administrativos
   * Protocolo completo de Pacientes Electrodependientes (Registro provisorio 30 días, Emergencia, Fallecido, Cambio de Domicilio, Alta Médica)
   * Desconexión Programada en Alta Tensión (AT — Paso 1 y Paso 2)
   * Regularización de Pago No Abonado (`>72 hrs`) y Pago Erróneo
2. **Daño Individual (DI / Emergencias):**
   * Daño Individual Estándar (con selector `NIS REF`, descripción opcional de la falla y dropdown de cobros AT/BT)
   * Emergencia Crítica / Escalamiento Prioridad 1 (vinculada a ficha secundaria Power On)
   * DI Electrodependiente Sin Asistencia (Causal 184), Con Asistencia (Causales 184 + 3769) y Recarga de Combustible/Gas/Batería
3. **Reclamos, Quejas y Recurso de Reposición (SEC):**
   * Reclamos por Cargos: Error de Lectura (`3502`), Estimación de Lectura (`3503`), Aumento Facturación / Cobro Excesivo (`3348`, `3500`, `3349`, `3619`, `3347`)
   * Registro de Quejas (Artefactos dañados, cortes reiterados, plazos de empalme, calidad de atención, pago no abonado conectado `3410`)
   * Recurso de Reposición (RR — Segunda Instancia)

---

## Uso y atajos de teclado

1. Descarga el archivo HTML del generador y ábrelo directamente en tu navegador (Chrome, Edge o Firefox).
2. Ingresa tu **Firma / Nombre de Ejecutivo** una sola vez (quedará guardada para futuras sesiones).
3. Selecciona o filtra la glosa correspondiente y completa los campos.

| Atajo | Acción |
| :--- | :--- |
| `Enter` | Avanza al siguiente campo; en el último campo copia la glosa al portapapeles |
| `Ctrl` + `Shift` + `C` | Copia la glosa resultante desde cualquier punto de la pantalla |

---

## Historial de versiones (Changelog)

* **`v1.8.1`**
  * Incorporación del campo **Descripción / Detalle de la falla (opcional)** en *Daño Individual Estándar* y *Prioridad 1* (se intercala antes del cobro solo cuando contiene texto).
* **`v1.8`**
  * Nuevo botón **Carta Electro** junto a **Carta SEC**, con despliegue automático en *Registro Electrodependiente* y glosas relacionadas.
  * Panel interactivo con el texto normativo obligatorio del **Anexo 03-1** (suspensión temporal de corte por 30 días), campos sincronizados en vivo y botón de copiado rápido del script.
  * Eliminación del campo *Dirección* en la ficha secundaria de *Anular Financiación*.
* **`v1.7` – `v1.7.1`**
  * Implementación de corrector ortográfico selectivo (`spellcheck`) solo en campos descriptivos.
  * Incorporación del selector `NIS REF` (`NO` / `SI`) en *Daño Individual*.
  * Corrección de la variable `NIS` en la ficha secundaria *Prioridades 1*.
* **`v1.6`**
  * Nueva plantilla **GI Abierta al Back Office (BO) — Genérica**.
  * Incorporación del bloque interactivo de lectura obligatoria **Carta SEC**.
  * Estandarización de trazabilidad (*Firma Ejecutivo* e *ID de llamado*) en el 100 % del catálogo.
* **`v1.4`**
  * Persistencia inteligente de datos compartidos en sesión al cambiar de tipo de glosa sin limpiar el formulario, manteniendo fija la firma del ejecutivo tras usar *Limpiar datos*.
* **`v1.3`**
  * Glosas secundarias de derivación separadas por guiones (`Reconexiones`, `Anular Financiación`, `Prioridades 1`) sin doble digitación.
  * Buscador rápido en tiempo real, autoformato de RUT chileno, validación visual de campos y atajos de teclado (`Enter` y `Ctrl + Shift + C`).
  * Nuevas plantillas normativas (Lectura aportada PELAP con fecha, CNR 3347, Demora de empalme 3508, Recurso de Reposición y Cupones).
* **`v1.2`**
  * Indicador de versión en cabecera, menú desplegable de cobros en *Daño Individual*, unificación de anexos en el campo telefónico y plantillas de Financiación, Trámites Administrativos y Emergencia Electrodependiente.
* **`v1.0` – `v1.1`**
  * Estructura inicial responsiva en Bootstrap 5, catálogo base de GI y DI, salida automática en mayúsculas y persistencia de firma en `localStorage`.

---

## Autor

* **Autor:** Jorge Cortés
* **GitHub:** [@Chochelius](https://github.com/Chochelius)
* **Contacto:** chochelius@gmail.com
* **Agradecimientos:** A Marlene Paola Servieri Daly y al equipo operativo por las sugerencias y validaciones de pauta de calidad incorporadas en las distintas versiones.