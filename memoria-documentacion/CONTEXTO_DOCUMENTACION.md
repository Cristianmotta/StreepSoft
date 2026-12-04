# CONTEXTO_DOCUMENTACION: memoria persistente del trabajo de documentación

> Archivo vivo. Se actualiza al cerrar cada bloque de trabajo, al modificar un archivo o al tomar una decisión importante (ver la sección 7, *Registro de iteraciones*).
> Si el chat pierde el contexto, **lee este archivo primero** antes de continuar.

Última actualización: **2026-12-03 · iteración 60**

---

## 1. Objetivo general

**Proyecto:** StreepSoft, el sistema web de gestión de jugadores, pagos, deudas, documentos y reportes de la **Academia COP Colombia Internacional**. Es el proyecto formativo del SENA (Tecnólogo ADSO, ficha 3171693, Centro de Diseño y Metrología). El instructor evaluador es Luis Enrique Arias Chavarro.

**Equipo:**

| Integrante | Rol principal en los documentos |
|---|---|
| Cristian David Motta Garzón | Scrum Master, líder de proyecto, SQA |
| Angel David Olaya Bedoya | Backend, DBA, mantenimiento y respaldos |
| Karol Eliana Cortés López (**la usuaria de este chat**) | Líder de despliegue, QC y pruebas |
| Juan Pablo Lesmes Mora | QA |

**Qué estamos haciendo.** El trabajo va en dos frentes:
1. **Auditoría de la documentación inicial contra el código real** (etapa 1). Se compara lo que dicen los documentos con lo que hace el sistema terminado.
2. **Corrección editorial de la documentación del 7.º trimestre, dividida por integrante** (etapa 2). Solo se corrige la parte de **Eliana**; la usuaria pidió explícitamente no hacer la de los demás.

**Estándar de calidad que se aplica:**
- Formato SENA: documentos en español, normas **APA 7** (referencias en orden alfabético, fechas en español, citas en el texto, figuras con número en negrita y título en cursiva).
- Normas técnicas citadas en los documentos: ISO/IEC 25000 (SQuaRE), 25010:2011, 25040, SPICE, IEEE 730, 1012 y 829, WCAG 2.1 AA, RPO/RTO, regla 3-2-1, Ley 1581 de 2012 (Habeas Data).
- La guía de qué corregir en cada apartado es el PDF **Streepsoft análisis de documentación.pdf**, una matriz con apartado, responsable, estado y acción requerida.

**Fuentes (en `C:\Users\bermu\Downloads\`):**
- `Documentacion-20261203T161824Z-1-001.zip`: 15 documentos iniciales (RF/RNF, módulos, casos de uso, historias de usuario, clases, MER, manual de identidad, cronograma).
- `TRABAJO FINAL DEL PROYECTO FORMATIVO STREEPSOFT.docx`: plantilla SENA a medio llenar (RQF001–021, RQNF001–027, diccionario de datos desactualizado, secciones 9 a 13 sin completar).
- `Documentación 7 trimestre-20261203T161849Z-1-001.zip`: documentos del 7.º trimestre (Evaluación RNF, Cronograma y capacitación, Plan de mantenimiento, Despliegue, Pruebas de funcionalidad, Implantación, Calidad del software, Acta de aceptación, Plan de respaldo, entre otros).
- `Streepsoft analisis de documentación.pdf`: la matriz de qué corregir por apartado y responsable.
- Código real: este repositorio (`C:\xampp\htdocs\streepsoft`, rama `developer`).

---

## 2. Datos técnicos verificados en el código (para no repetir la auditoría)

- PHP 8 con MVC propio: Front Controller `public/index.php`, clases base Controller y Model, y PDO.
- MySQL/MariaDB y Composer: PHPMailer, PhpSpreadsheet 5.12.0, Dompdf 3.x y PHPWord. Los reportes se exportan con el patrón Strategy.
- **Producción:** InfinityFree, plan gratuito, en https://streepsoft.freedev.app/streepsoft/. No tiene cron, así que los respaldos de producción son manuales. PHP 8.4 en el hosting.
- **Desarrollo y staging:** XAMPP local con PHP 8.2.
- **Sesión:** se cierra por inactividad a los 10 minutos (`app/core/SessionTimeout.php`, TIMEOUT = 600). Según el caso AUTH-08, con la pestaña visible nunca vence, porque los avisos renuevan la actividad cada 2 minutos.
- **Documentos de jugadores:** `app/core/DocumentoStorage.php` admite el driver `local` (`storage/documentos_jugadores`) o `drive` (Google Drive por OAuth, referencias `drive:`; commit e52a792). No está confirmado cuál usa producción.
- **Eliminación de jugadores:** existe `DELETE FROM jugadores` en `app/models/Jugador.php:235` (ruta `POST /jugadores/eliminar/:id`) sin botón en la interfaz. Contradice RQNF005 ("no se eliminan").
- **Desajuste de nombres:** la clase `GeneradorDeudasController` está en el archivo `GenerarDeudasController.php`.

---

## 3. Estado actual y avance

### Terminado
| Entregable | Ubicación | Estado |
|---|---|---|
| Cápsula de Memoria (etapa 1): alcance, roles, módulos, BD real y 25 inconsistencias entre la documentación inicial y el código | Entregada en el chat (no hay archivo) | ✅ Entregada |
| Revisión editorial de los 29 apartados de Eliana (28 individuales y la *Demostración en vivo*, compartida con Juan Pablo) | `C:\Users\bermu\Downloads\Documentacion streepsoft\Revision editorial - Eliana.docx` (45 páginas, carta, Arial 11) | ✅ Entregada en Word |

**Apartados de Eliana incluidos en la revisión:**
- **Evaluación RNF:** Usabilidad y accesibilidad; Matriz RNF (ISO 25010).
- **Cronograma y capacitación:** Fase 3 (Reportes); Demostración en vivo (compartida); Práctica guiada.
- **Plan de mantenimiento:** Monitoreo APM; Soporte al usuario final; Manual de usuario final.
- **Despliegue:** solo las Normas APA.
- **Pruebas de funcionalidad:** Validaciones (VAL); Reportes (REP); Matriz de casos; Acta UAT.
- **Implantación:** Soporte operativo (directorio de contactos).
- **Calidad del software:** Fundamentos (apartados 1, 3 y 4); Control de calidad (2); ISO 25000 (5 y 6); ISO 25010 (7); ISO 25040 (8); Conclusiones.
- **Acta de aceptación:** Manual de funcionamiento; Firma del cliente.
- **Plan de respaldo:** Introducción; RPO/RTO; Estrategia; Automatización; Pruebas de restauración; Retención; Protocolo de recuperación.
- **Al final:** el resumen general de inconsistencias entre secciones (18 contradicciones de hechos, fechas de portada, terminología y nombres).

### Pendiente o sin resolver
- **Dudas abiertas.** Eliana tiene que resolverlas con su equipo; están marcadas en el Word como `[REVISAR CON EL AUTOR]`:
  - Descuentos: ¿porcentaje (0/20/100 %), becas (50/100 %) o monto en pesos? → **David**
  - Almacenamiento de PDF en producción: ¿`storage` o Google Drive? → **Cristian**
  - Responsable del respaldo de producción: ¿Cristian y Eliana, o Angel David?
  - Cierre de año: ¿conserva el historial? El Acta dice que no; el manual y la demostración dicen que sí.
  - Cifras de pruebas: 80 vs. 68 vs. 40 casos. Hay que volver a contar después de ajustar los estados.
  - El presentador y el apoyo de la Demostración en vivo.
  - Práctica guiada: 90 min declarados, pero los ejercicios suman 100.
  - Fecha de la capacitación ("27/11/2026, por confirmar").
  - Versión o commit probado en la UAT, y si se hizo en local o en producción.
- **Evidencias reales que faltan.** No se pueden redactar; hay que obtenerlas (`[PENDIENTE]`):
  - Registro de monitoreo APM en producción.
  - Registro de la práctica guiada.
  - Firmas del Acta UAT y de la aceptación del cliente.
  - Duración de la restauración (para comprobar el RTO).
  - Prueba de recuperación desde el almacenamiento externo (Drive o nube).
  - Reporte de validación QA.
- **No comparado todavía:** `Despligue Streepsoft.pdf` (02/12, 21:51) y `Plan de respaldo streepsoft.pdf` (02/12, 21:26), que están en la carpeta de listos. No se pudieron leer porque faltan pypdf y pdftoppm. Pueden ser versiones más nuevas, con correcciones ya hechas.
- **Archivo .md de la revisión:** `Revision editorial - Eliana.md` ya no está en la carpeta de listos (se borró o se descartó con el rewind del chat). La fuente vigente es el **.docx**.

---

## 4. Decisiones y reglas clave acordadas

### Reglas editoriales (pedidas por la usuaria, textuales en lo esencial)
1. **No inventar información.** Se corrige la ortografía, la gramática, la redacción, la claridad y el formato. No se alteran hechos, cifras, decisiones técnicas ni responsabilidades asignadas.
2. Lo ambiguo o sin contexto se marca como **`[REVISAR CON EL AUTOR]`**.
3. **Respetar la división por integrante.** No se fusiona el trabajo de distintas personas.
4. Criterios de corrección: ortografía, puntuación y concordancia; claridad y concisión; consistencia de tono, formato y terminología.
5. Formato de entrega por integrante: (1) la versión corregida de su sección; (2) los cambios clave y las observaciones en viñetas breves. Al final, un resumen de las inconsistencias entre secciones.
6. **Solo la parte de Eliana.** La usuaria dijo "solo necesito la mía". No hay que revisar a Cristian, David ni Juan Pablo salvo que lo pida.
7. **Entregar en Word (.docx)**, no en Markdown.

### Convenciones que adopté en la revisión (mantenerlas)
- `[PENDIENTE: …]` marca la evidencia real que falta: se consigue, no se redacta.
- **◆** marca un estado ajustado ("Cumple" → "Cumple parcialmente", "Aprobado" → "Pendiente", etc.), solo cuando el propio resultado del documento lo contradecía. Eliana debe confirmar cada uno. En el Word se ve en rojo.
- Escala de estados para RNF: **Cumple / Cumple parcialmente / No cumple / Pendiente de evidencia**.
- Casos de prueba: **Aprobado / Parcial / Pendiente**. Un caso "pendiente de registrar" nunca puede estar "Aprobado".
- Tablas largas: solo se muestran las columnas que cambian, y se aclara qué no cambia.
- Los scripts y el código se dejan sin cambios.

### Terminología recomendada (para unificar en todos los documentos)
| Se usa | Usar |
|---|---|
| club / academia / escuela | **club** en el texto; **Academia COP Colombia Internacional** como nombre oficial |
| jugador / alumno / deportista | **jugador** |
| PIN / código | **código** (de recuperación) |
| StreepSoft / Streepsoft | **StreepSoft** |
| coste | **costo** |
| SI | **Sí** |
| la campaña (notificaciones) | **la campana** |
| Nombres | Cristian David Motta **Garzón**, Angel (o Ángel, elegir una) David Olaya Bedoya, Karol Eliana **Cortés López**, Juan Pablo Lesmes Mora |

### Preferencias permanentes de la usuaria (de la memoria del asistente)
- **Modo tutor:** explicar todo paso a paso y **no cambiar el código sin autorización explícita**.
- **No corregir los fallos de pruebas pendientes** hasta que diga: *"ayudame a corregir los fallos uno por uno"*.
- Los documentos terminan respondiendo a la pregunta del profesor "¿Cómo se hizo…?".
- **No dar la cantidad de tablas** de la base de datos. Escribir "las tablas" sin número.
- Los documentos listos van a `C:\Users\bermu\Downloads\Documentacion streepsoft\`.

### Herramientas (decisión técnica del flujo)
- En este equipo no hay Node, pandoc, LibreOffice, pdftoppm ni python-docx.
- El Word se genera con **PHPWord del `vendor` del proyecto** mediante un script conversor de Markdown a .docx. El script está en el scratchpad de la sesión y se puede rehacer si se pierde.
- Para revisar el resultado: Word (COM) → `ExportAsFixedFormat` a PDF → render de páginas con `Windows.Data.Pdf` (PowerShell).

---

## 5. Inconsistencias principales detectadas (resumen para no volver a buscarlas)

1. **Cifras de pruebas:** el resumen dice 80 (48/9/9/14), la tabla tiene 68 filas (65 Aprobado y 3 Parcial), Calidad dice 40 (33/7), RQNF013 dice 17 de 20 y la UAT marca los 7 ítems conformes sin firma.
2. **Cierre de año:** el Acta dice que no conserva el historial; el manual y la demostración, que sí.
3. **Moras:** se actualizan al abrir "Pagos" (Acta) o "Deudas" (Despliegue y Trabajo Final).
4. **Descuentos:** 0/20/100 %, becas de 50/100 % o montos en pesos.
5. **Almacenamiento:** `storage` o Google Drive.
6. **Respaldo de producción:** Cristian y Eliana, o Angel David.
7. **RPO de 24 h** frente a una copia de producción mensual.
8. **Retención:** "diaria, 12 meses" frente a "diferencial, 30 días".
9. **RQNF016:** "acepta letras" frente a VAL-08/09 "corregido".
10. **Menú móvil:** 430–480 px, 480 px o 768 px.
11. **Sesión de 10 min** frente a AUTH-08 ("nunca vence").
12. **Tiempo de respuesta:** 3 s o 5 s.
13. **Compatibilidad:** con o sin Safari y móvil.
14. **RQNF027:** "varios años de datos" frente a "control de sesiones".
15. **RQNF026:** "AAAA-MM-DD" llamado "formato colombiano".
16. **Capacitación:** 90 o 100 minutos, "1 hora", fecha por confirmar.
17. **Pruebas unitarias:** se "proponen" aunque ya existen 6 en PHPUnit.
18. **PHP:** 8.2 (local), 8.4 (hosting) y "8.x".
19. **Fechas de portada anteriores al contenido:** Calidad 20/10, Acta 20/10, Despliegue 09/10 y Pruebas 18/11.

---

## 6. Próximos pasos inmediatos

**Punto exacto donde quedamos:** **Bloque nuevo: hacer que cumpla la Usabilidad y accesibilidad (1.1 de la Evaluación RNF)**, un criterio a la vez, paso a paso y en el chat.
- ✅ Resuelto: el marcador de la herramienta del *Método de evaluación*. La usuaria eligió la **Opción A** ("script de JavaScript propio ejecutado en el navegador…"), **sin mencionar la IA**. Ya está aplicado en el Word, y la observación se actualizó.
- **Paso actual:** *responsive* móvil (375 px), **módulo por módulo**. La usuaria autorizó cambiar el código bajo reglas estrictas: solo lo necesario para el desbordamiento y el menú, sin lógica de negocio, sin refactorizar y sin mejoras extra; explicación sencilla y esperar su visto bueno antes de cada módulo.
  - Módulo 1 = **barra superior y botón del menú** (compartida por las 11 pantallas internas): `app/views/navegacion/navegacion.php` y `public/css/hamburguesa/hamburguer.css` (`navegacion.css` no se usa).
  - Diagnóstico: la barra usa `flex-direction: row-reverse`. A 375 px, el nombre del usuario, la campana, la línea y el logo no caben, y lo que sobra se sale por la **izquierda**, que es donde está el botón del menú. Por eso queda fuera de la pantalla.
  - ✅ **Módulo 1 aprobado por la usuaria:** se agregaron reglas solo dentro de `@media (max-width: 480px)` en `public/css/hamburguesa/hamburguer.css`: menos espacio entre elementos, logo de 70 px sin el corrimiento a la izquierda, foto de 40 px y nombre y correo cortados con "…". Así el bloque del usuario se encoge y el grupo del menú no.
  - Verificado en el navegador integrado (`/jugadores/gestion`): a 375 px el botón ☰ pasó de −79 px (fuera de la pantalla) a 20–50 px, sin desbordamiento, y el menú abre y cierra. A 440, 768 y 1280 px no cambió nada.
  - Visto durante la prueba y **no corregido** (fuera del alcance): error de consola `toggleMenu` (`dashboard.js:9`, classList de null) al cerrar el menú en Jugadores, y la foto del administrador que no carga (se ve el texto alternativo "usuario").
  - ✅ **Módulo 2, pantalla Inicio (`/dashboard`), aprobada por la usuaria.** Ya no tenía desbordamiento horizontal de página. El problema real era "Pagos recientes": la celda del jugador (`td` con `display:flex`) quedaba de 12 px y el nombre se montaba sobre el valor y la fecha. Se agregó al final de `public/css/dashboard/dash.css` un bloque `@media (max-width: 480px)`: cada fila pasa a dos renglones (foto y nombre arriba; valor y fecha abajo), el nombre largo baja de línea y `.card-pagos` toma `height: auto` (antes 400 px fijos, y la lista se salía por abajo). Verificado: sin solapes, "Ver todos" dentro de la tarjeta y sin cambios a 768 y 1280 px.
  - ✅ **Caché:** la usuaria aprobó subir la versión. En `app/views/dashboard/index.php` quedó `dash.css?v=20261203-1` (antes `20261123-1`). Verificado: con una navegación normal ya carga el CSS nuevo. Nota: `hamburguer.css` (módulo 1) se carga **sin** `?v=`, así que un navegador con caché podría necesitar Ctrl + F5.
  - ✅ **Módulo 2, Perfil del jugador (`/perfil-jugador/:id`), aprobado por la usuaria.** A 375 px la página medía 580 px y el navegador la encogía. Causa: `public/css/perfil/perfil.css` (lo usa solo esta vista) no tenía reglas para celular; la cabecera ponía la foto y el documento lado a lado y los datos iban en 5 columnas fijas. Se agregó al final un `@media (max-width: 480px)`: la cabecera se acomoda en dos líneas (el documento debajo, alineado a la izquierda), los datos van en 2 columnas y los textos largos bajan de línea. Verificado: la página mide 375 px sin elementos fuera, y a 768 y 1280 px siguen las 5 columnas.
  - ✅ Caché: la usuaria aprobó la versión. En `app/views/perfilJugador/index.php` quedó `perfil.css?v=20261203-1`. Verificado con una navegación normal.
  - ✅ **Módulo 2, Historial de pagos (`/jugadores/deudas/historial/:id`), aprobado por la usuaria (con el ajuste del botón PDF).** La página medía 391 px (16 de más). Causa: la cabecera `.informacion-jugador` ponía la foto de 130 px y el nombre de 26 px siempre lado a lado. La tabla (min-width 1000 px) **no** era el problema, porque está dentro de `.table-responsive` con `overflow-x: auto` y se desliza por dentro. Se agregó al final de `public/css/jugadores/historial.css` (solo lo usa esta vista) un `@media (max-width: 480px)`: `flex-wrap` en la cabecera, `min-width: 0` y `overflow-wrap: anywhere` en el nombre. Verificado: 375 px sin elementos fuera; sin cambios a 768 y 1280 px.
  - ✅ Caché: la usuaria aprobó la versión. En `historial.php` quedó `historial.css?v=20261203-1`, y luego `-2` por el ajuste siguiente. Verificado con una navegación normal.
  - ✅ **Ajuste pedido por la usuaria (estético, solo en celular):** el botón "Descargar PDF" y el buscador de fecha quedan **centrados** y **separados** (antes estaban a 3 px: el botón a la izquierda y el buscador a la derecha). En el mismo `@media (max-width: 480px)` de `historial.css`: `.boton-pdf` a lo ancho, centrado y con `margin-top: 20px`; `.card-two` centrado y con `margin-top: 18px`. Verificado: separación de 21 px, ambos centrados y sin cambios a 768 y 1280 px.
  - ✅ **Módulo 2, Perfil del administrador (`/perfil/administrador`), aprobado con dos ajustes que pidió la usuaria.** La página medía 378 px. Causa: en "Configuración de pagos", la `.grid` (con `1fr`) tomaba el ancho mínimo del contenido (279 px de 237 disponibles), y `.card-resumen` reservaba 150 px fijos más el aviso de mora apretado al lado (texto cortado). La tabla de "Documentos y reportes" (min-width 500 px) **no** era el problema: está en `.tabla-documentos-wrapper` con desplazamiento propio. Se agregó **al final** de `public/css/perfilAdmin/perfilAdmin.css` un `@media (max-width: 480px)` (al final porque hay un bloque de 900 px más abajo que lo anularía): `.grid` y `.card-resumen` con `minmax(0, 1fr)`, `.fecha` y `.advertencia` con `height: auto` y la `.advertencia` sin borde izquierdo (queda debajo de los datos). Verificado: 375 px sin elementos fuera y sin cambios a 768 y 1280 px.
  - ✅ Caché: la usuaria aprobó la versión. En `perfil.php` (perfilAdmin) quedó `perfilAdmin.css?v=20261203-1`. Verificado con una navegación normal.
  - ✅ **Ajustes pedidos por la usuaria en el Perfil del administrador (solo en celular, en el mismo bloque final de `perfilAdmin.css`):**
    1. `.dato-linea { text-align: left }`: el número del documento estaba corrido a la derecha, porque el bloque `.datos-personales` se centra en celular y cada valor quedaba centrado bajo su etiqueta. Ahora el valor y la etiqueta están alineados (0 px de diferencia en las 4 líneas). El nombre y "Administrador" siguen centrados.
    2. `.card-configuracion-1 { top: 0; left: 0; padding: 0 10px; margin-bottom: 10px }`: el título "Configuración de pagos" tenía `position: relative; top: 20px; left: 18px` y quedaba encima de la primera tarjeta. Ahora hay 20 px de espacio.
    - Versión subida a `perfilAdmin.css?v=20261203-2`. Sin cambios a 768 y 1280 px.
  - ✅ **Nueva medición a 375 px (03/12/2026)**, con el mismo método del 27/11 (marco de 375 px; desbordamiento = `scrollWidth − innerWidth`; botón ☰ dentro de la pantalla). Página pública y las **11 internas** (Inicio, Jugadores, Instructores, Desactivar, Pagos, Historial, Documentos, Gestionar documentos, Perfil del jugador, Perfil del administrador y Cierre de año): **sin desbordamiento y con el menú visible en todas**. El **inicio de sesión no se pudo medir** porque, con la sesión abierta, redirige al Inicio (no se modificó en este bloque y el 27/11 no aparecía entre las que se desbordaban).
  - Observación fuera de alcance: a 768 px, el título "Configuración de pagos" conserva `top: 20px`; no se revisó si se monta en tableta.
  - ✅ **Módulo 2, modal "Registrar pago" (en `/jugadores/deudas`): la usuaria aprobó la versión.** El modal carga un iframe (`/deudas/:id/pago`, vista `create.php`) de unos 319 px de ancho. Su CSS `public/css/nuevo/nuevoPago.css` (solo lo usa esa vista) no tenía reglas para celular: "Detalle de pago" y el formulario iban lado a lado al 50 % (unos 131 px cada uno), y la etiqueta y el valor se montaban. Se agregó al final un `@media (max-width: 480px)`: el detalle va arriba y el formulario debajo, los dos a lo ancho; `.card-seleccion` con `height: auto` (antes 290 px fijos), y 10 px de separación entre la etiqueta y el valor. Verificado: a 317 px va en columna, sin desbordamiento ni solapes; a 700 y 1000 px sigue lado a lado (sin cambios). Caché: la usuaria aprobó la versión; en `create.php` quedó `nuevoPago.css?v=20261203-1`.
  - 🔶 **Botón "Registrar pago" de la tabla de Pagos, esperando el visto bueno** (la usuaria lo pidió con una captura). El texto se partía en dos líneas dentro de su caja de 30 px de alto, porque `.Registro-pago` mide el 70 % de una celda de 124 px. Se agregó al final de `public/css/jugadores/tablePagos.css` (solo lo usa `deudasJugadores/index.php`) un `@media (max-width: 480px)`: la caja toma el ancho del texto (`width: auto`) y el botón va en una línea (`white-space: nowrap`, `padding: 0 10px`). La tabla ya se desliza dentro de `.table-responsive`. Con el permiso de la usuaria para las versiones, en `index.php` quedó `tablePagos.css?v=20261203-1`. Verificado: a 375 px los 5 botones van en una línea y no hay desbordamiento; a 1280 px no cambia. ✅ **Ampliado a tableta por pedido de la usuaria:** el bloque pasó a `@media (max-width: 768px)`, con la versión `tablePagos.css?v=20261203-2`. Verificado: a 375 y 768 px los 5 botones van en una línea y no hay desbordamiento; a 1280 px no cambia. ✅ **Ampliado a 1024 px por pedido de la usuaria:** `@media (max-width: 1024px)`, con la versión `tablePagos.css?v=20261203-3`. Verificado a 375, 768, 900 y 1024 px: una línea y sin desbordamiento; a 1280 y 1440 px no cambia. ✅ **Aplicado en todos los tamaños por pedido de la usuaria:** se quitó el `@media` y las reglas quedaron sueltas al final de `tablePagos.css`, con la versión `?v=20261203-4`. Verificado a 375, 768, 1024, 1100, 1200, 1280, 1440 y 1920 px: los 5 botones en una línea, con la caja de 110 px, y sin desbordamiento. Único cambio visible en computador: la caja pasa de 96 a 110 px de ancho. ✅ **Aprobado por la usuaria.** (Después alguien acortó el comentario en el archivo; las reglas siguen iguales.)
  - ✅ **Cierre de sesión resuelto (sin cambiar código):** el formulario tiene su token CSRF (64 caracteres) y funciona. El problema era solo del navegador integrado, que responde "Cancelar" al `confirm()`. Con el permiso de la usuaria ("Visto bueno, sigue"), se envió el formulario con `form.submit()`, que no pasa por el `confirm()`, y la sesión se cerró: redirigió a `/streepsoft/`. La usuaria tendrá que volver a iniciar sesión ella misma.
  - 🔶 **Documentos (`/documentos`): barra de paginación, esperando el visto bueno** (la usuaria lo pidió con una captura). La barra "Mostrando 1 - 5 de 6 alumnos / Anterior 1 2 Siguiente / Mostrar 5 registros" (`.doc-paginacion`) está **dentro** de `.doc-tabla-contenedor`, que se desliza a los lados (880 px de contenido en 275 px de ancho). Al deslizar la tabla, la barra se iba con ella y quedaba cortada. Se agregó al final de `public/css/documentos/documentos.css` (solo lo usa `verificacion.php`) un `@media (max-width: 480px)`: `.doc-paginacion { position: sticky; left: 0; justify-content: center }`. Versión: `documentos.css?v=20261203-1` en `verificacion.php`. Verificado a 375 px: con la tabla deslizada al final, las 3 partes de la barra siguen dentro del recuadro y no hay desbordamiento; a 1280 px no cambia. ✅ **Ampliado a tableta por pedido de la usuaria:** el bloque pasó a `@media (max-width: 768px)`, con la versión `documentos.css?v=20261203-2`. Verificado a 375, 600 y 768 px: con la tabla deslizada al final, la barra se ve completa y no hay desbordamiento; a 1024 y 1280 px la tabla cabe y no cambia. ✅ **Aplicado en todos los tamaños por pedido de la usuaria:** `.doc-paginacion { position: sticky; left: 0 }` quedó sin `@media`; el centrado (`justify-content: center`) sigue solo hasta 768 px, para que en computador la barra conserve su distribución (`space-between`). Versión `documentos.css?v=20261203-3`. Verificado a 375, 768, 900, 1024, 1280 y 1440 px: la barra se ve completa con la tabla deslizada al final y no hay desbordamiento. ✅ **Aprobado por la usuaria.**
  - ✅ **Desactivación de jugadores (`/jugadores/desactivacion`), aprobada por la usuaria** (la usuaria lo pidió con capturas; "solo diseño").
    1. **Filtros en celular:** los botones rápidos ("Todos los jugadores", "1+/2+/3+ meses sin pago") iban en una columna angosta al lado del buscador y se veían amontonados. En un `@media (max-width: 480px)` al final de `public/css/jugadores/desactivacion.css`: `.panel-filtros` en columna; `.filtros-rapidos` centrado debajo (`margin-top: 12px`, `gap: 8px`); botones sin partir el texto.
    2. **Iniciales (en todos los tamaños):** se igualaron al diseño de Cierre y Apertura de Año (`cierreAnio.css`): círculo de 40 px, fondo `#4e4e4e69`, letras doradas de 0,95rem en mayúscula (`text-transform: uppercase`; "FAn" se ve "FAN") y `letter-spacing: -0.5px` para que quepan 3 letras. Antes eran de 32 px, con letra de 12 px y fondo gris sólido. El texto de cada jugador no cambia.
    - Versión `desactivacion.css?v=20261203-1` en las 4 vistas que lo usan (`desactivacion.php`, `confirmacion.php`, `desactivar.php` e `historial.php`). En `confirmacion.php` y `desactivar.php`, `modaldesactivacion.css` se carga después y conserva su propio diseño de iniciales (34 px, borde dorado).
    - Verificado: a 375, 768 y 1280 px todas las iniciales miden 40×40 y el texto cabe. A 375 px no hay desbordamiento y los filtros van debajo. **Nota:** a 768 px hay 3 px de desbordamiento de una tabla que **ya existía** antes del cambio (comprobado con el diseño anterior). No se tocó.
    - ✅ **Ajuste pedido por la usuaria:** los filtros rápidos pasan **a la izquierda** (antes centrados): `.filtros-rapidos { width: 100%; justify-content: flex-start }` en el mismo bloque de 480 px. Así, si caben, van uno al lado del otro y, si no, bajan uno por línea, alineados con el resto. Versión `desactivacion.css?v=20261203-2` en las 4 vistas. Verificado: a 375 y 414 px van uno por línea a la izquierda, porque el panel mide 198–237 px; a 480 px van dos por línea; no hay desbordamiento. **Nota:** a 320 px (menos que el objetivo de 375) el panel mide 143 px y los botones más largos se cortan. No se tocó.
  - ✅ **Inicio de sesión (`/login`) medido el 03/12/2026:** a 375 px no hay desbordamiento ni elementos fuera de la pantalla; los campos y el botón miden 283 px. A 768 y 1280 px tampoco hay desbordamiento. No necesitó cambios. **Con esto, las 13 pantallas cumplen a 375 px.**
  - ✅ **Página pública de inicio (`/streepsoft/`), aprobada por la usuaria.** Antes de pasar el Word a Cumple, la usuaria mandó capturas de dos solapes (no era desbordamiento horizontal). Todo se agregó al final de `public/css/homepanel/panel.css` (solo lo usa `app/views/home/index.php`, que quedó con `panel.css?v=20261203-1`):
    1. **Pie de página (hasta 1024 px):** `.footer-redes` estaba en `position: absolute; left: 53%` y quedaba encima de "© 2026 Streepsoft…". Ahora `.footer` va en columna, centrado y con `gap: 10px`, y `.footer-redes` en `position: static; transform: none`. En celular (480 px), además, `padding-bottom: 84px`, para que el botón flotante del chat (Botpress, esquina inferior derecha) no tape el texto.
    2. **Carrusel (hasta 768 px):** el bloque de 768 px existente deja `.overlay` con `padding: 20px`, y `.indicadores` está en `bottom: 20px`, así que las líneas se montaban sobre "para demostrar quién eres" (−7 px). Se puso `.overlay { padding-bottom: 50px }`; ahora hay 23 px de espacio.
    - Se corrigió hasta el ancho donde estaba cada problema (el pie se montaba hasta 1024 y el carrusel hasta 768), siguiendo el criterio que la usuaria aprobó en los módulos anteriores. Verificado a 375, 600, 768, 1024 y 1280 px: sin solapes y sin desbordamiento; a 1280 px el pie sigue igual (44 px, en una fila).
  - ✅ **Word actualizado (03/12/2026) con el permiso de la usuaria:** en `Revision editorial - Eliana.docx` (carpeta de listos), sección 1.1:
    1. Fila "Adaptación en móvil (375 px)": el resultado obtenido pasó a "Nueva medición del 03/12/2026, después de ajustar los estilos para celular: ninguna de las 13 pantallas se desborda y las 11 pantallas internas muestran el botón del menú", con la nota de lo que pasaba el 27/11. El estado pasó de "No cumple ◆" a **"Cumple ◆"**.
    2. "Resultado de la evaluación": dice que se adapta bien a "escritorio, tableta y móvil" y ya no menciona el menú y el desbordamiento en móvil entre los pendientes. La conclusión general sigue en **cumple parcialmente**, por los otros criterios.
    3. La observación sobre las tres descripciones distintas del menú se reemplazó por una que explica que la adaptación en móvil pasó a Cumple y que falta actualizar RQNF006 y RQNF023 en la matriz y la sección 10.
    - Respaldo previo: `C:/Users/bermu/AppData/Local/Temp/claude/s/588232294811/scratchpad/respaldo_Eliana_antes_movil_cumple.docx`. Verificado en Word → PDF: siguen siendo 45 páginas y las páginas 2 y 3 se ven bien.
    - ✅ **Menciones del menú en móvil actualizadas en todo el Word (iteración 32, con el permiso de la usuaria).** Respaldo previo: `C:/Users/bermu/AppData/Local/Temp/claude/s/588232294811/scratchpad/respaldo_Eliana_antes_menu_matriz.docx`.
      - 1.1, fila "Consistencia y navegación": "Menú superior y lateral común en las 11 pantallas internas, también en móvil (375 px) desde el 03/12/2026" (sigue en Cumple).
      - 1.1, observación del menú: ya dice que RQNF006, RQNF023 y la sección 10 se actualizaron.
      - RQNF006: "Medido en Chromium en escritorio, tableta y móvil: sin desbordamiento y con el menú visible (03/12/2026); sin evidencia en Firefox ni Safari". **Sigue en Cumple parcialmente ◆**, por los navegadores.
      - RQNF012: "Menú común en las 11 pantallas internas, también en móvil (375 px) desde el 03/12/2026" (sigue en Cumple).
      - RQNF020: "Correcto en escritorio, tableta y móvil (375 px) en Chromium (03/12/2026); sin pruebas en teléfonos físicos". **Sigue en Cumple parcialmente ◆**.
      - RQNF023: "Visible en las 11 pantallas internas a 1280, 768 y 375 px (medición del 03/12/2026)". Se quitó el [REVISAR CON EL AUTOR]. **Pasó de Cumple parcialmente ◆ a Cumple ◆.**
      - 7.4 ISO 25010, Compatibilidad: "Cumple parcialmente: medido en Chromium en escritorio, tableta y móvil; sin evidencia en otros navegadores".
      - Sección 10, punto 9: "Menú en móvil: resuelto…", con lo que decía antes y la medición del 03/12.
      - Verificado en Word → PDF: siguen siendo 45 páginas; se revisaron las páginas 4, 5, 6, 32 y 44. No quedan menciones de "menú falla", "oculto en móvil" ni "desde 768 px".
  - **Bloque nuevo (03/12/2026): pasar a "Cumple" los criterios de 1.1 que están en "Cumple parcialmente"**: contraste, tamaño de letra, campos identificados, botones identificados, idioma y ayuda. Las reglas de la usuaria: **no suponer nada y preguntar ante cualquier duda**, módulo por módulo, solo lo estrictamente necesario, sin lógica de negocio ni refactorización, explicación sencilla y esperar el visto bueno. Los criterios que ya están en "Cumple" no se tocan.
  - ✅ **Criterio 1: Idioma de la página, CUMPLE (aprobado por la usuaria y actualizado en el Word, iteración 36).** En `Revision editorial - Eliana.docx`, la fila dice "Nueva medición del 03/12/2026: las 13 pantallas declaran español (lang="es"). (El 27/11 la página pública, Jugadores e Instructores declaraban inglés.)" y el estado pasó de **Cumple parcialmente ◆ a Cumple ◆**. En "Resultado de la evaluación" se quitó "el idioma declarado en tres pantallas" de los pendientes. Respaldo: `C:/Users/bermu/AppData/Local/Temp/claude/s/588232294811/scratchpad/respaldo_Eliana_antes_idioma.docx`. Verificado en el PDF: 45 páginas y la página 3 se ve bien.
    - Observación (ya estaba así y no se tocó): "Resultado de la evaluación" no menciona el **contraste** (7 textos) entre los pendientes, aunque esa fila sigue en "Cumple parcialmente". Las 3 pantallas medidas el 27/11 declaraban inglés. Se cambió `<html lang="en">` por `<html lang="es">` en `app/views/home/index.php` (página pública), `app/views/jugadores/gestionJugadores/index.php` (Jugadores) y `app/views/instructores/index.php` (Instructores). Ningún JS ni CSS depende del atributo `lang`. Verificado: la página pública y el inicio de sesión ya dan `lang="es"`. **Falta medir Jugadores e Instructores**: sin sesión redirigen al inicio, así que la usuaria tiene que iniciar sesión.
    - ✅ **La usuaria aprobó cambiar también los otros 6 (iteración 34):** `lang="es"` en `beca/gestion.php`, `instructores/agregar.php`, `instructores/editar.php`, `jugadores/gestionJugadores/create.php`, `jugadores/gestionJugadores/edit.php` y `navegacion/navegacion.php`. Verificado con `grep`: ninguna vista de `app/views` dice `lang="en"` y todas las que tienen `<html>` declaran el idioma.
    - ✅ **Medición del 03/12/2026, con la sesión iniciada por la usuaria:** `document.documentElement.lang` = "es" en las 11 pantallas internas (Inicio, Jugadores, Instructores, Desactivación, Pagos, Historial, Documentos, Gestionar documentos, Perfil del jugador, Perfil del administrador, Cierre de año) y en `/nav-menu`. Antes se habían verificado la página pública y el inicio de sesión: **13 de 13 en español**.
    - Nota: al abrir `/login` hay 2 errores de consola que ya existían (`login-alert.css` responde text/html porque no existe; `login.js:41` hace addEventListener sobre null). No se tocaron.
    - (Antes era pregunta abierta) otros 6 archivos también dicen `lang="en"` pero no estaban entre las 13 pantallas medidas: `beca/gestion.php`, `instructores/agregar.php`, `instructores/editar.php`, `jugadores/gestionJugadores/create.php`, `jugadores/gestionJugadores/edit.php` y `navegacion/navegacion.php` (fragmento que `export.js` carga dentro de `#nav-card`).
  - ✅ **Criterio 2: Contraste de textos, CUMPLE (aprobado por la usuaria y actualizado en el Word, iteración 40).**
    - **Medición del 03/12/2026, antes del cambio** (mismo método: luminancia WCAG 2.1, solo sobre fondo sólido; 4,5:1 para texto normal y 3:1 para grande), en 12 pantallas con sesión (todas menos el inicio de sesión), a 1280 y 375 px. Ya no aparecían los 7 fallos del 27/11. El único fallo real: **el número de las páginas no activas de la paginación** (`.pagina-numero`), `#555` sobre `#222` = **2,13:1**, en Jugadores y Pagos. En Instructores e Historial existe la misma regla, pero hoy hay una sola página.
    - Falso positivo descartado: "Volver al listado" (Perfil del jugador) daba 1,14:1 solo a veces. Es el `:hover` a mitad de la transición: el texto pasa a negro antes de que el fondo pase a dorado. El estado final es negro sobre dorado.
    - **Color elegido por la usuaria: `#aaa`**, el mismo que ya usa Desactivación (6,8:1). Se cambió `color: #555` → `#aaa` solo en la regla `.pagina-numero` de `public/css/jugadores/tablejugadores.css`, `jugadores/tablePagos.css`, `Instructor/instructor.css` y `jugadores/historial.css`. El número activo no cambia (dorado o blanco). Versiones: `tablejugadores.css?v=20261203-1`, `instructor.css?v=20261203-1`, `tablePagos.css?v=20261203-5` e `historial.css?v=20261203-3`.
    - **Medición después del cambio:** 12 pantallas, **834 textos a 1280 px y 834 a 375 px, 0 fallos**. Las iniciales con fondo semitransparente (el método las omite) se calcularon aparte, componiendo los colores: Desactivación, dorado sobre `rgb(45,45,45)` = 5,63:1, y Pagos = 8,58:1. Cumplen.
    - ✅ **Inicio de sesión medido (iteración 38):** con el permiso de la usuaria se cerró la sesión (envío directo del formulario de salida) y se midió `/login` a 1280 y 375 px, normal y con el aviso de SweetAlert "Usuario o contraseña incorrectos." (`?error=credenciales_invalidas`): **0 fallos**. Hay 6 textos sobre la foto o la tarjeta semitransparente que el método omite, igual que el 27/11 ("solo en textos sobre fondo de color sólido"). Total: **13 de 13 pantallas sin fallos de contraste**. La sesión quedó cerrada en el navegador integrado.
    - ✅ **Word guardado (iteración 40):** la usuaria cerró Word. Antes de copiar se comprobó que el archivo no había cambiado (el `document.xml` era igual al del respaldo). Se copió `nuevo4.docx` a la carpeta de listos y se verificó en el PDF: 45 páginas; las páginas 3 (fila en **Cumple ◆**) y 5 (RQNF019) se ven bien. Detalle de lo preparado en la iteración 39: la usuaria aprobó pasar "Contraste de textos" a Cumple. Ya está armado `C:/Users/bermu/AppData/Local/Temp/claude/s/588232294811/scratchpad/w/nuevo4.docx`: la fila dice "Nueva medición del 03/12/2026: ningún texto con bajo contraste en las 13 pantallas, a 1280 y 375 px, incluido el aviso de error del inicio de sesión. (El 27/11 fallaban 7 de 791: avisos e iniciales.)"; el estado pasa de "Cumple parcialmente" a **"Cumple ◆"** (con el formato rojo de la fila Idioma); y RQNF019 dice "Contraste suficiente en las 13 pantallas (03/12/2026); hay textos de menos de 12 px", sin cambiar su estado (Cumple parcialmente ◆, por la letra pequeña). **No se pudo copiar a la carpeta de listos porque la usuaria tiene el documento abierto en Word** (proceso visible de ella; no se cerró). Respaldo: `respaldo_Eliana_antes_contraste.docx` en el scratchpad.
    - **Límites (para decidir el Word):** no se pudo rastrear cuáles eran exactamente los 7 textos del 27/11 ("avisos e iniciales"; los avisos pueden ser mensajes que solo salen en ciertos casos). El inicio de sesión no se midió ahora, porque hay que cerrar sesión.
  - 🔶 **Criterio 3: Tamaño de letra (textos de menos de 12 px), elegido por la usuaria, en curso.** Medición del 03/12/2026 sin sesión: la **página pública tiene 4 textos de 11 px** (las etiquetas de las estadísticas: "Alumnos activos", "Entrenadores certificados", "Países visitados" y "Años de trayectoria", `<p>` de la barra de estadísticas); el **inicio de sesión tiene 0**. Con la sesión iniciada por la usuaria se midieron las 11 internas a 1280 px: **89 textos de menos de 12 px** (Inicio 5, Jugadores 21, Instructores 1, Desactivación 1, Pagos 21, Historial 1, Documentos 1, Gestionar documentos 1, Perfil del jugador 18, Perfil del administrador 12, Cierre de año 7), más los 4 de la página pública. Grupos: contador de la campana (10 px, en las 11), nombres de "Pagos recientes" en Inicio (10 px), documento bajo el nombre "T.I …" (11 px; Jugadores, Pagos y Perfil admin), estados "Pendiente"/"Vigente" (11 px, Jugadores), "en periodo de gracia" (10 px) y `.advertencia` "Quedan X días de gracia…" (11 px) en Pagos, `.campo-label` (11 px, Perfil del jugador), `.dato-label`, "Cambiar foto", "Descargar" y `.fecha-actividad` (11 px, Perfil admin) y `.badge-ciclo` (11,2 px, Cierre de año).
    - **Decisiones de la usuaria:** subir todo a **12 px** (el mínimo del criterio); el contador de la campana también, **agrandando el círculo** si hace falta; empezar por el **módulo Menú (campana)**.
    - ✅ **Módulo Menú (campana), aprobado por la usuaria:** en `public/css/notificaciones/notificaciones.css`, `.ntf-bell-count` pasó de `font: 700 10px/15px` con un círculo de 17×17 a `font: 700 12px/17px` con 19×19 (`min-width` y `height` 19 px) y `top: 6px; right: 2px` (antes 7 y 3) para que siga centrado sobre la campana. Versión `notificaciones.css?v=20261203-1` en `navegacion/navegacion.php` (es el único que lo carga). Verificado en Inicio a 1280 y 375 px y en Cierre de año a 768 px: 12 px, 19×19 y el número "11" cabe. Así se corrigen 11 de los 89.
    - 🔶 **Módulo Jugadores y Pagos, esperando el visto bueno:** se subieron a 12 px tres reglas:
      - `public/css/jugadores/tablejugadores.css`: `.table-text p`, de 11 a 12 px. Es el documento, la fecha, el celular y también "Pendiente"/"Vigente", porque esta regla, más específica, anulaba los 12 px de `.table-text-estado`.
      - `public/css/jugadores/tablePagos.css`: `.table-text p`, de 11 a 12 px (categoría y beca, desglose del valor, "Quedan X días de gracia…") y `.estado p`, de 10 a 12 px ("en periodo de gracia").
      - Versiones: `tablejugadores.css?v=20261203-2` y `tablePagos.css?v=20261203-6`. Verificado: a **1280 y 768 px, 0 textos de menos de 12 px** en Jugadores y Pagos y sin desbordamiento (las tablas siguen dentro de su contenedor con desplazamiento).
      - **Hallazgo a consultar (fuera de la medición "en escritorio" del Word):** a 375 px aparecen textos que se encogen con `clamp()`: `.text-alumno p` (subtítulos de las tarjetas de resumen, `clamp(9px, 2vw, 12px)` → 9 px) en Jugadores y Pagos; `.navbar-user-info h1/p` en `hamburguer.css` (nombre y correo de la barra, 11,13 y 9 px; compartido por todas las internas); y "Mostrando 1 - 5 de 6 jugadores" (10 px, heredado). No se tocaron.
      - ✅ **La usuaria pidió corregir también el celular (iteración 44).** En `tablejugadores.css` y `tablePagos.css`, `.text-alumno p` pasó de `clamp(9px, 2vw, 12px)` a `12px` fijo; en `hamburguer.css`, `.navbar-user-info h1` de `clamp(10px, 3vw, 17px)` a `clamp(12px, 3vw, 17px)` y `.navbar-user-info p` de `clamp(9px, 2vw, 13px)` a `clamp(12px, 2vw, 13px)` (en computador no cambia el máximo). Versiones: `tablejugadores.css?v=20261203-3`, `tablePagos.css?v=20261203-7` y `hamburguer.css?v=20261203-1` (antes sin versión) en `navegacion.php`. **Falta medirlo:** la sesión venció por inactividad (`?timeout=1`) y la usuaria tiene que volver a entrar.
      - "Mostrando 1 - 5 de 6 …": `table.js` escribe el texto directamente en `#infoRegistros` (`textContent`), así se borra el `<p>` y deja de aplicar `.info-registros p {13px}`; el div hereda el tamaño. Con sesión se vio el origen: el mismo JS le pone un estilo en línea `infoRegistros.style.fontSize = "clamp(10px, 2vw, 12px)"`. ✅ **Corregido (iteración 45):** en `public/js/Jugadores/table.js` y `public/js/Jugadores/tapagos.js` esa línea ahora pone `"12px"` (solo el valor; la lógica no cambia). Versión `?v=20261203-1` en las etiquetas `<script>` de `gestionJugadores/index.php` y `deudasJugadores/index.php`. `public/js/instructor/tablainstructores.js:161` tiene la misma línea y queda para el módulo Instructores.
      - ✅ **Medición después (iteración 45):** Jugadores y Pagos a 375, 768 y 1280 px: **0 textos de menos de 12 px**, sin desbordamiento y con el botón del menú visible (20–50 px). Captura a 375: el correo de la barra se corta con "…" y los subtítulos de las tarjetas se leen. ✅ **Módulo Jugadores y Pagos, aprobado por la usuaria** ("Visto bueno, sigue").
      - Nota: la usuaria hizo un commit propio, "Responsive del proyecto en general" (179ab8c, 15:15), que incluye cambios anteriores (por ejemplo, el bloque del botón "Registrar pago" en `tablePagos.css`).
      - Hay otros `clamp()` con mínimo menor de 12 px en otros módulos (`dash.css`, `instructor.css`, `pagos.css`, `log.css`, formularios). Se revisarán en su módulo.
    - ✅ **Módulo Perfiles (iteración 46), aprobado por la usuaria** después de ver capturas en celular. Detalle visto y no corregido (la usuaria dio el visto bueno así): en la tarjeta Resumen, "Vista previa de la configuración" llega justo al borde derecho, porque la tarjeta no tiene margen interno a la derecha.
      - `public/css/perfil/perfil.css` (Perfil del jugador): `.campo-label` de 11 a 12 px. Versión `perfil.css?v=20261203-2` en `perfilJugador/index.php`.
      - `public/css/perfilAdmin/perfilAdmin.css` (Perfil del administrador): tamaños fijos de 10–11 px → 12 px en `.boton-cambiar-foto`, `.dato-label`, `.fecha-actividad` (también en el bloque de 480 px), `.badge-formato`, `.boton-descargar`, `.configuracion-texto p` (dos veces), `.quick-config summary small` y `.quick-help`. En "Configuración de pagos", los `clamp()` cuyo máximo era 12 px o menos quedaron en `12px` (`.text-limite p`, `input`, `.text-periodo p`, `select`, `.texto-resumen p`, `.fecha-gracia-texto p`; en celular bajaban hasta 7,4 px), y los que tenían máximo mayor solo subieron el mínimo a 12 px (`label`, `.texto-resumen h2`, `.fecha-gracia-texto h3`, `.text-advertencia h3` y `p`, `.text-recordar p`); en computador el tamaño máximo no cambia. Versión `perfilAdmin.css?v=20261203-3` en `perfilAdmin/perfil.php`.
      - Medición: los dos perfiles a 375, 768 y 1280 px: **0 textos de menos de 12 px**, sin desbordamiento y con el botón del menú visible.
    - ✅ **Módulo Inicio (`/dashboard`, iteración 47), aprobado por la usuaria.** Medición previa: a 1280 px, 4 nombres de "Pagos recientes" en 10 px (`.nombre`, `clamp(10px, 2vw, 9px)`); a 375 px, las notas de las tarjetas ("+ 0 este mes"…, `.info p`) y la lista de categorías (`.categoria`, `.instructor-categoria`, `.cantidad-categoria`) en 11 px.
      - En `public/css/dashboard/dash.css`: `.nombre` → `12px`; mínimos de `clamp()` de 11 → 12 px en `.info h3`, `.info p`, `.cantidad-categoria` (dos reglas), `.categoria` e `.item-categoria .instructor-categoria`. Los máximos no cambian.
      - **Consecuencia y decisión de la usuaria:** con 12 px, "Tiago Rodriguez Aguirre" se montaba sobre el valor ($85.000) a 1280 px y a unos 560 px (con 10 px ya se montaba a 481–520 px). La usuaria eligió **bajar el nombre largo a 2 renglones**. Se agregaron al final de `dash.css` dos bloques: desde 481 px, `.nombre { white-space: normal; width: max-content; max-width: 110px }` (en un renglón si cabe; si es largo, baja); y de 481 a 540 px, `max-width: 70px` (en ese rango bajan todos los nombres de dos palabras porque no hay espacio). Hasta 480 px sigue el diseño de dos renglones aprobado antes. La columna del jugador mide solo unos 24 px (la celda `td` tiene `display: flex`), así que el nombre siempre se ha salido de ella; no se cambió esa estructura.
      - Versión `dash.css?v=20261203-4` en `dashboard/index.php`.
      - Medición: a 375, 768 y 1280 px, **0 textos de menos de 12 px** y sin desbordamiento; en 481, 540, 541, 560, 768, 1024 y 1280 px ningún nombre se monta sobre el valor, y ningún instructor de la lista de categorías se corta.
  - ✅ **Iteración 48: los 4 criterios restantes, "todo de una vez" por pedido de la usuaria** ("haslo todo de una vez… no suponer ni inventar nada; si algo no lo sabes pregúntame"). Los textos se le preguntaron y ella aprobó todos los borradores.
    - **Letra (fin):** `cierreAnio.css` `.badge-ciclo` 0.7rem (11,2 px) → 12px (versión `?v=20261203-1`, antes sin versión); `Instructor/instructor.css` `.text-instructor h2` mínimo 9 → 12 px y `.text-instructor p` → 12px (`?v=20261203-2`); `instructor/tablainstructores.js` "Mostrando…" → "12px" (`?v=20261203-1` en la etiqueta script); `homepanel/panel.css` `.stat p` (etiquetas de las estadísticas de la página pública) 11 → 12 px (`?v=20261203-2`). Medición: **0 textos de menos de 12 px** en las 12 pantallas medibles con sesión, a 1280, 768 y 375 px (el login ya daba 0 y no se tocó). Nota: la dirección real de Instructores es `/instructores/listar` (`/instructores` da 404).
    - **Ayuda:** la única pantalla sin guía era Cierre de año. Se agregó su guía en `public/js/ayuda/ayuda.js` (ruta `/cierre-anio`), con el borrador aprobado, armado solo con lo que dice la pantalla: cerrar el año (3 pasos), consultar un año cerrado, generación automática y un consejo (solo los activos reciben el ciclo; historial en solo lectura; el cierre no se deshace desde esa pantalla). Por caché, se versionó el import en `nav/export.js` (`ayuda.js?v=20261203-1`) y `export.js?v=20261203-1` en las 12 vistas que lo cargan. Verificado: el "?" visible en las 11 internas y la guía abre en Cierre de año.
    - **Campos (26 sin etiqueta con el método de hoy):** `aria-label` con los nombres aprobados: buscador y filtros de Jugadores y Pagos ("Buscar alumno", "Filtrar por beca", "Filtrar por estado", "Filtrar por estado de pago"); Instructores ("Buscar instructor"; el texto visible "Buscar alumno" no se cambió; "Filtrar por estado"); Desactivación ("Buscar alumno"); Documentos ("Buscar por nombre o identificación", "Filtrar por categoría", "Filtrar por documentación"); Perfil admin ("Foto de perfil", 4 "Formato del Reporte …"; "Dia de Pago" y "Dias de Gracia" se unieron con `for` a su select); Cierre de año (interruptor "Generación automática al iniciar el año", "Año a consultar" y, en la ventana del historial, "Buscar alumno", "Filtrar por categoría", "Filtrar por estado").
    - **Botones (25 sin nombre, coincide con el Word):** `aria-label` "Buscar" en la lupa (Jugadores, Instructores, Desactivación, Pagos, Historial; sin cambiar `type`), "Ordenar" en el embudo (abre A-Z/Z-A) y "Acciones del jugador / del instructor / del pago" en los tres puntos.
    - Medición final: **0 campos sin etiqueta y 0 botones sin nombre** en las 12 pantallas con sesión; el login se revisó en el código (campos con `label for`, ojo con `aria-label`).
    - **Word (aprobado):** respaldo `C:/Users/bermu/AppData/Local/Temp/claude/s/588232294811/scratchpad/respaldo_Eliana_antes_4criterios.docx`. Filas Tamaño de letra, Campos, Botones y Ayuda → **Cumple ◆** con la medición del 03/12; RQNF019 → "Contraste suficiente y ningún texto de menos de 12 px en las 13 pantallas (03/12/2026)", **Cumple ◆**; "Resultado de la evaluación" → **cumple** (todos los criterios de la tabla), con las limitaciones del método; observación del móvil ampliada. Verificado en PDF: 45 páginas, páginas 3, 4 y 6 bien. **No se tocó** 7.4 Usabilidad ("Cumple parcialmente… la prueba con usuarios está pendiente") ni la frase de Calidad que dice que la Matriz RNF da Usabilidad como "Pendiente de evidencia" (RQNF001 sigue así por la prueba con usuarios).
    - Detalle visto: el título "Resultado de la evaluación" queda al pie de la página 3, separado de su texto (estilo del documento, no se tocó).
  - ~~Siguiente (criterios de 1.1 que faltan): ayuda, campos, botones y letra~~ → hechos en la iteración 48. La usuaria subió los cambios (commit propio 7bb6d98).
  - **Bloque nuevo (iteración 49): Matriz RNF (1.2), pasar los "No cumple" a "Cumple", módulo por módulo** (mismas reglas: no suponer, preguntar, solo lo necesario, esperar visto bueno). El único "No cumple" era **RQNF016** (tolera errores: "el servidor acepta letras en documento y celular y un descuento del 150 %").
    - Revisión del código: ya estaba corregido. `JugadorController::validarFormatoPersona()` (crear y actualizar) rechaza lo que no sea dígito en documento, identificación y celular del acudiente (máx. 10), desde el commit 2349337 (27/11). Descuento: `DeudaController::leerDescuento()` solo acepta un monto y el modelo `Deuda` rechaza un descuento mayor que el valor (commit 8ec1f79, 29/11). La usuaria lo probó en pantalla y lo confirmó. **No se cambió código.**
    - Visto y **no tocado** (no entra en RQNF016, no lo pidió): en Instructores el servidor no valida que el celular sea numérico ni su largo (`validarDatosInstructor` solo revisa vacío y nombres).
    - **Word (aprobado):** respaldo `C:/Users/bermu/AppData/Local/Temp/claude/s/588232294811/scratchpad/respaldo_Eliana_antes_rqnf016.docx`. RQNF016 → "El servidor rechaza letras en el documento y el celular y un descuento mayor que el valor de la deuda (revisión del código y prueba de la autora, 03/12/2026)", **Cumple ◆**, sin el [REVISAR]. La observación de la matriz y el punto 8 de la sección 10 quedan como resueltos. La usuaria dijo que repitió el envío completo: **VAL-08 y VAL-09 → Aprobado ◆** (también la fila de resumen "VAL-08, VAL-09" y su observación). Verificado en PDF: 45 páginas, páginas 5 y 19 bien. No se tocaron los conteos que describen el original ("65 Aprobado y 3 Parcial").
    - Ya no queda ningún requisito en "No cumple" en la matriz.
    - Nota: durante esta iteración la carpeta `memoria-documentacion/` desapareció del proyecto por un momento; la usuaria la restauró intacta (iteración 48).
  - **Iteración 50: los "Cumple parcialmente" de la matriz, uno por uno** (pedido de la usuaria, mismas reglas). Diagnóstico de los 10:
    - Ya corregido en el código, solo falta el Word: **RQNF015** (sin sesión: `logs/error.log`, `public/sql/streepsoft.sql`, una foto de `public/Image/jugadores/`, `storage/` y `composer.json` → 403; `/documentos/archivo/1` → 303 al inicio).
    - Necesitan código y reglas de la usuaria: RQNF005 (ruta POST `/jugadores/eliminar/:id` sin botón, borra de verdad), RQNF013 (sin control de documento ni camiseta duplicados), RQNF014 (no se registran todas las acciones), RQNF022 (sin confirmación al corregir un pago), RQNF026 (fechas día-mes-año en Inicio e historial de desactivación).
    - Dependen de pruebas, no de código: RQNF006 (Firefox/Safari), RQNF010 (prueba de interrupción), RQNF020 (teléfonos físicos), RQNF025 (el servidor cierra a los 600 s en `app/core/SessionTimeout.php`; falta comprobar el caso AUTH-08).
    - 🔶 **RQNF015 (aprobado por la usuaria):** texto nuevo "Sin sesión, los documentos no se entregan (redirigen al inicio) y las fotos, el registro de errores, el script SQL y las carpetas internas responden 403 (prueba local del 03/12/2026)", **Cumple ◆**. Se ajustó "documentos 403" del texto aprobado porque la prueba dio 303 (redirección). Preparado en `C:/Users/bermu/AppData/Local/Temp/claude/s/588232294811/scratchpad/w/e7/nuevo7.docx` (respaldo `respaldo_Eliana_antes_rqnf015.docx`). **Falta copiarlo: el Word está abierto en el equipo de la usuaria.**
    - 🔶 **RQNF022 (textos aprobados por la usuaria):** en `app/views/jugadores/deudasJugadores/Editar.php` (formulario "Editar pago registrado" del Historial) se agregó al final SweetAlert2 (mismo CDN que `create.php`) y una confirmación antes de enviar: "¿Guardar los cambios del pago?", "¿Desea corregir el pago de <mes> de <año> del jugador <nombre>?", botones "Cancelar" y "Sí, guardar cambios", con los mismos colores que "¿Confirmar pago?". Si cancela, no se envía. La lógica del guardado no cambió. **Falta probarlo:** la sesión venció y la usuaria tiene que entrar.
    - Orden elegido por la usuaria: RQNF015 → RQNF022 → (siguiente por decidir: RQNF026, RQNF005 o RQNF013).
    - ✅ **Iteración 51:** la usuaria cerró Word (se comprobó que el archivo no había cambiado desde el respaldo) y se guardó RQNF015 → **Cumple ◆**. Para no partir la fila de RQNF016 entre páginas, el texto quedó más corto: "Sin sesión, los documentos redirigen al inicio; fotos, registro de errores, script SQL y carpetas internas dan 403 (03/12/2026)". El Word queda en 45 páginas; la última línea de RQNF016 ("03/12/2026)") pasa a la página 6.
    - 🔶 **RQNF022 probado (espera el visto bueno):** en `/jugadores/deudas/historial/32`, "Editar" del pago 13 (Marzo 2027, Cristian Motta) → "Guardar" muestra "¿Guardar los cambios del pago?" con el texto y los botones aprobados; "Cancelar" cierra la ventana y no envía nada (la dirección del iframe no cambia). En una primera prueba la ventana se cerró por un clic en el panel del navegador (no del asistente); no se sabe qué botón se pulsó. Los valores del formulario no se habían cambiado. **Falta pasar RQNF022 a Cumple en el Word** (después del visto bueno).
    - ✅ **Iteración 52:** la usuaria lo probó y dio el visto bueno. Word (respaldo `respaldo_Eliana_antes_rqnf022.docx` en el scratchpad): RQNF022 → "Pide confirmación al desactivar, al registrar un pago y al corregirlo (03/12/2026)", **Cumple ◆** (antes "Cumple parcialmente" sin ◆). 45 páginas, página 6 revisada. `Editar.php` sigue sin commit.
  - **Reanálisis completo del proyecto (03/12/2026, pedido por la usuaria; solo lectura, sin cambios):**
    - Git: sin commits nuevos de otros integrantes; HEAD = 7bb6d98 = `origin/developer` = `origin/eliana04`. Sin commit: solo `Editar.php` (RQNF022) y `logs/error.log`.
    - BD viva (MariaDB, `streepsoft`) = `database/streepsoft.sql` (= `public/sql/streepsoft.sql`): mismas tablas, columnas y claves únicas.
    - Funciona: las 13 pantallas cargan (200); 59 rutas con controlador y método existentes; 0 errores de sintaxis PHP; ids inexistentes manejados (404 propio o redirección); sin sesión, las internas redirigen a `/?timeout=1` (303) y los archivos privados dan 403; validaciones de jugador, descuento y becas (0/25/50/100) en el servidor.
    - **Fallos encontrados (no corregidos, esperan instrucción):** (1) `public/js/dashboard/estadistica.js` crea dos veces la gráfica `ingresosChart` → "Canvas is already in use"; (2) sin validación CSRF: `/perfil/actualizar`, `/perfil/cambiar-foto`, `/instructores/subir-foto`, `/instructores/eliminar-foto`; (3) `/deudas/generar-proximas` y `/deudas/actualizar-moras` apuntan a `GeneradorDeudasController.php`, pero el archivo es `GenerarDeudasController.php` (ninguna pantalla las usa); (4) `/perfil-jugador` sin id → 500 (`perfil()` exige el id); (5) el administrador sin foto: `public/Image/admins/` → 403 en todas las internas y aviso "htmlspecialchars null" en `navegacion.php:27` en el registro; (6) el celular del instructor no se valida en el servidor.
    - Menores: título de pestaña "Alumno" en crear/editar instructor; buscador de Instructores dice "Buscar alumno"; 2 errores de consola previos en el login; el Word (RQNF004) dice que sin sesión las rutas "responden 404" y hoy redirigen al inicio; no hay pruebas PHPUnit en el repositorio aunque la documentación habla de 6.
    - Matriz RNF pendiente: código y reglas → RQNF005, RQNF013, RQNF014, RQNF026; pruebas → RQNF006, RQNF010, RQNF020, RQNF025.
    - ✅ **Iteración 53 (sin commit, falta el Word):**
      - **Página "Historial de Pagos" quitada** a pedido de la usuaria (`/pagos/historial`, diseño estático que nadie enlazaba): ruta en `public/index.php`, `app/views/pagos/matriz.php`, `app/controllers/PagosController.php`, `public/css/pagos/pagos.css`, `public/js/pagos/pagos.js` y las carpetas vacías. Ahora da 404. Respaldos en el scratchpad (`respaldo_matriz.php`, `respaldo_pagos/`).
      - **RQNF026 (fechas AAAA-MM-DD), todas las fechas visibles:** Inicio (hoy y "Pagos recientes"), desactivación, historial de cambios de estado (SQL), deudas (lista, historial y "Siguiente deuda"), Registrar pago (`create.php` y `pago.js`), Perfil del administrador, notificaciones (`Notificacion.php` y `notificaciones.js`), PDF del historial y "Generado el" de los PDF, y las 4 fechas fijas de Cierre de año (la usuaria confirmó 3 de enero → `AAAA-01-03`). Caché: `pago.js` y `notificaciones.js` con `?v=20261203-2`; el import de `notificaciones.js` en `public/js/nav/export.js` estaba sin versión (usaba la copia vieja), ahora con versión, y `export.js` subió a `?v=20261203-2` en las 11 vistas. `calendario.js` y `deuda.js` no se cambiaron (ninguna vista los carga). Verificado en 10 pantallas: no queda ninguna fecha en otro formato; el PDF se genera (200).
      - **RQNF005:** se quitó la ruta `POST /jugadores/eliminar/:id`, `JugadorController::eliminar()`, `Jugador::eliminar()` (modelo) y los mensajes `eliminado` / `eliminacion_fallida` de `gestionJugadores/index.php`. `eliminarFotoJugador()` se conserva (la usan crear y editar). Verificado: la ruta da 404 (probada con id 999999, inexistente) y las pantallas siguen en 200. Respaldo en `respaldo_rqnf005/`.
      - ✅ **Iteración 54:** visto bueno de la usuaria. Word actualizado (respaldo `respaldo_Eliana_antes_rqnf026_005.docx`): RQNF005 → Cumple ◆ "Solo se puede desactivar; se quitó la ruta de eliminación definitiva (03/12/2026)"; RQNF026 → Cumple ◆ "Pantallas, avisos y reportes usan AAAA-MM-DD (03/12/2026)". Sigue en 45 páginas; la fila RQNF005 ya se partía entre las páginas 4 y 5 en el original. La observación "Ajusté 17 estados (◆)" pasó a **19** (iteración 55, aprobado por la usuaria; respaldo `respaldo_Eliana_antes_19.docx`).
      - ~~Matriz RNF que sigue en "Cumple parcialmente": RQNF006, 010, 013, 014, 020, 025.~~ → todas en **Cumple ◆** (iteración 56).
    - ✅ **Iteración 56 (sin commit):** la matriz RNF ya no tiene "Cumple parcialmente".
      - RQNF013 (código, reglas de la usuaria): en `JugadorController` (`guardar` y `actualizar`) se rechaza documento repetido con **mismo número y tipo**, y camiseta repetida entre **activos de la misma categoría** (`documentoRepetido()`, `camisetaRepetida()`); mensajes en `gestionJugadores/edit.php`. Probado: Andres con tipo C.C → `documento_duplicado`; Andres a la categoría 6 → `camiseta_duplicada`; guardarlo sin cambios → éxito; datos sin cambios.
      - RQNF014 (código): `Controller::registrarActividad()` (si falla no detiene la acción). Registra jugadores (crear, editar, cambio de estado, reactivar), pagos (registrar, corregir), instructores (crear, editar, retirar), documentos (subir, aprobar, rechazar, devolver, eliminar), sesión (inicio, inicio rápido, cierre, contraseña por recuperación) y configuración (foto, pagos, inicio rápido, avisos). Probado en "Actividad reciente".
      - RQNF025: sin cambios de código. Prueba real 18:43–18:54 con la pestaña visible y sin tocar: la sesión se cerró (`/sesion/estado` → 401). AUTH-08 → Aprobado ◆.
      - RQNF010: prueba en una copia de la BD (ya borrada) con `scratchpad/prueba_interrupcion.php`: registro cortado con KILL y con fin abrupto del proceso → sin datos a medias.
      - RQNF006: probado aparte por la usuaria en Chrome, Firefox, Edge y Safari. RQNF020: probado por la usuaria en un Motorola X6s con Chrome en el hosting.
      - Word guardado (respaldo `respaldo_Eliana_antes_6rqnf.docx`): las 6 → Cumple ◆, AUTH-08 → Aprobado ◆, observación de RQNF025 actualizada; 45 páginas.
      - Siguen con texto viejo (esperan a la usuaria): limitaciones de 1.1, fila de Compatibilidad de los criterios de calidad, EXC-07 y "17 de 20 validaciones" en la tabla de cifras.
      - Visto y no corregido: `gestionJugadores/edit.php` carga `/public/css/hamburguesa/hamburguer.css` sin `/streepsoft` → 404 (ya existía).
    - ✅ **Iteración 57:** Word con las 4 partes viejas actualizadas (limitaciones de 1.1, Compatibilidad, EXC-07, "17 de 20"); 45 páginas.
    - ✅ **Iteración 58 (sin commit): "Pendiente de evidencia" de la matriz RNF.**
      - RQNF001 y RQNF011 → Cumple ◆: capacitación del 21/11/2026 (1 h 30 min, director, encuesta 20/20) según `Cronograma y capacitacion streepsoft.docx` del zip actualizado del 7.º trimestre. Ojo: ese mismo documento todavía dice "Capacitación: 27/11/2026 (por confirmar)" en la Fase 3 y fases del 1 al 18 de diciembre.
      - RQNF003 → Cumple ◆: la usuaria lo comprobó varios días a distintas horas en el hosting.
      - RQNF002 → Cumple parcialmente ◆: medido en local (XAMPP real): pantallas 0,06–0,38 s, Excel y Word 0,27–0,70 s, PDF del historial 2,1 s, PDF de reportes 10–13 s por el logo de 2,2 MB (sin logo 0,57 s). La usuaria decidió dejar el logo.
      - RQNF017: sigue en Pendiente de evidencia (en local < 0,4 s; falta medir en la nube; la usuaria pidió medir solo en local).
      - RQNF027 → Cumple ◆: copia de la BD con 5 años de datos inventados (+200 jugadores, 12.000 historial, 2.040 deudas; copia ya borrada). Cambios aprobados: `HistorialDeuda::obtenerTodos(?int $anio)` y `ReportePagos` solo con el año actual (antes fallaba a los 60 s, ahora ~10 s); `ExcelExportador` aplica estilos por rango y `setPreCalculateFormulas(false)` (mismo aspecto). Respaldos en `scratchpad/respaldo_rqnf027/`.
      - Decisión: las filas repetidas en `vista_jugadores` no son falla; el cliente las pidió así.
      - Word guardado (respaldo `respaldo_Eliana_antes_pendientes.docx`), 45 páginas.
      - ~~Quedan con texto viejo: criterios de calidad de Eficiencia, Usabilidad y Fiabilidad.~~ → actualizadas en la iteración 59.
    - ✅ **Iteración 59:** tabla 7.4 (ISO/IEC 25010) del Word, página 32 (respaldo `respaldo_Eliana_antes_criterios.docx`): Eficiencia → Cumple parcialmente ◆; Usabilidad → Cumple ◆ (evaluación del 03/12/2026 y encuesta 20/20); Fiabilidad → Cumple ◆. 45 páginas.
      - ~~Seguridad "Cumple parcialmente" y la observación de Eficiencia/Usabilidad~~ → actualizadas en la iteración 60.
    - ✅ **Iteración 60:** Word (respaldo `respaldo_Eliana_antes_seguridad.docx`): tabla 7.4 Seguridad → Cumple ◆ (RQNF004, 014, 015 y 025 cumplen); la observación de 7.3 ahora dice que solo la Eficiencia no se cumple del todo (RQNF002 parcial, RQNF017 pendiente), así que el producto aún no se declara aceptado por completo. 45 páginas.
  - ~~Siguiente: medir el inicio de sesión y actualizar la fila del Word~~ (hecho en las iteraciones 29 y 31).
- Criterios por corregir (en el código, **solo con su autorización**, en modo tutor): menú y desbordamiento en móvil (375 px), 24 campos sin etiqueta, 25 botones sin nombre, idioma declarado en inglés en 3 pantallas, textos de menos de 12 px, 7 textos con bajo contraste y la ayuda en Cierre y Apertura de Año.

Siguientes pasos posibles (esperan la indicación de la usuaria):
1. Si lo pide, preparar una versión corta del Word **solo con los textos corregidos**, sin las observaciones, lista para pegar en los documentos originales.
2. Aplicar las correcciones directamente en los .docx originales de Eliana, cuando ella resuelva las dudas `[REVISAR CON EL AUTOR]` con David y Cristian.
3. Comparar los PDF de la carpeta de listos (Despliegue y Respaldo del 02/12) con la revisión, si se instala un lector de PDF o se convierten con Word.
4. Retomar la etapa 1: construir las secciones de la Documentación Final (Trabajo Final SENA) que la usuaria elija.

---

## 7. Registro de iteraciones (historial de cambios)

| # | Fecha | Qué se hizo |
|---|---|---|
| 1 | 2026-12-03 | Auditoría inicial: se leyeron el zip de 15 documentos y el Trabajo Final, y se entregó la **Cápsula de Memoria** con 25 inconsistencias frente al código. Se creó el registro en la memoria del asistente. |
| 2 | 2026-12-03 | Etapa 2: se extrajeron el zip del 7.º trimestre y la matriz PDF. Se identificaron los 28 apartados más el compartido de Eliana y se contrastaron con el código. Se entregó `Revision editorial - Eliana.md` con la versión corregida, las observaciones y el resumen de inconsistencias. |
| 3 | 2026-12-03 | La usuaria pidió "solo la mía" y en Word. Se generó `Revision editorial - Eliana.docx` (PHPWord). Se corrigieron las viñetas y los anchos de columna, y se verificó el resultado en un PDF de 45 páginas. |
| 4 | 2026-12-03 | Se creó la carpeta `memoria-documentacion/` y este archivo `CONTEXTO_DOCUMENTACION.md`, con la regla de actualización continua. |
| 5 | 2026-12-03 | Empieza el bloque *1.1 Usabilidad: lograr que cumpla, criterio por criterio*. Se identificó la herramienta de medición del 27/11 (script JS propio en el navegador Chromium). |
| 6 | 2026-12-03 | Se aplicó la Opción A en el .docx de la revisión: se reemplazó la marca por la descripción del script y se actualizó la observación. Respaldo previo en el scratchpad: `respaldo_Eliana_antes_opcionA.docx`. Verificado en el PDF (página 2). |
| 7 | 2026-12-03 | Inicia el *responsive* móvil, módulo 1 (barra y menú): reglas de la usuaria registradas y diagnóstico hecho. Sin cambios de código todavía. |
| 8 | 2026-12-03 | Módulo 1 (barra y menú en celular) corregido en `hamburguer.css` y verificado a 375, 440, 768 y 1280 px. Pendiente: el visto bueno de la usuaria y el commit (no hecho). |
| 9 | 2026-12-03 | Módulo 1 aprobado. Módulo 2 (Inicio): "Pagos recientes" corregido en `dash.css` (solo celular), verificado a 375, 768 y 1280 px. Pendiente el visto bueno y la decisión de la versión de caché `?v=`. Sin commit. |
| 10 | 2026-12-03 | Versión de caché de Inicio subida a `dash.css?v=20261203-1` (aprobado por la usuaria) y verificada. Sin commit. |
| 11 | 2026-12-03 | Inicio aprobado. Perfil del jugador corregido en `perfil.css` (solo celular): de 580 a 375 px de ancho. Verificado a 375, 768 y 1280 px. Pendientes: el visto bueno y la decisión de `?v=`. Sin commit. |
| 12 | 2026-12-03 | Se agregó `perfil.css?v=20261203-1` en la vista del Perfil del jugador (aprobado) y se verificó. Sin commit. |
| 13 | 2026-12-03 | Perfil del jugador aprobado. Historial de pagos corregido en `historial.css` (solo celular): de 391 a 375 px. Verificado a 375, 768 y 1280 px. Pendientes: el visto bueno y la decisión de `?v=`. Sin commit. |
| 14 | 2026-12-03 | Se agregó `historial.css?v=20261203-1` en la vista del Historial (aprobado) y se verificó. Sin commit. |
| 15 | 2026-12-03 | Historial (celular): el botón Descargar PDF y el buscador quedan centrados y separados 21 px, a pedido de la usuaria. Versión subida a `historial.css?v=20261203-2`. Sin commit. |
| 16 | 2026-12-03 | Historial aprobado. Perfil del administrador corregido en `perfilAdmin.css` (solo celular): de 378 a 375 px, y el aviso del Resumen pasa debajo de los datos. Verificado a 375, 768 y 1280 px. Pendientes: el visto bueno y `?v=`. Sin commit. |
| 17 | 2026-12-03 | Se agregó `perfilAdmin.css?v=20261203-1` en la vista del Perfil del administrador (aprobado) y se verificó. Sin commit. |
| 18 | 2026-12-03 | Perfil del administrador: documento alineado y título de Configuración de pagos sin montarse (`perfilAdmin.css?v=20261203-2`). Nueva medición a 375 px: 12 de 13 pantallas sin desbordamiento y con el menú visible; falta el inicio de sesión (requiere cerrar sesión). Sin commit. |
| 19 | 2026-12-03 | Modal "Registrar pago" en celular: el detalle y el formulario van uno debajo del otro y sin solapes (`nuevoPago.css`, bloque de 480 px). Probado a 317, 700 y 1000 px. Espera el visto bueno y la decisión sobre `?v=`. Sin commit. |
| 20 | 2026-12-03 | `nuevoPago.css?v=20261203-1` en `create.php`. El botón "Registrar pago" de la tabla va en una línea en celular (`tablePagos.css`, bloque de 480 px, `?v=20261203-1`). A 768 px sigue partido (no se tocó). Espera el visto bueno. Sin commit. |
| 21 | 2026-12-03 | El botón "Registrar pago" va en una línea también en tableta: el bloque de `tablePagos.css` pasó de 480 a 768 px (`?v=20261203-2`). A 1024 px sigue partido (no se tocó). Sin commit. |
| 22 | 2026-12-03 | El botón "Registrar pago" va en una línea hasta 1024 px (`tablePagos.css`, `?v=20261203-3`). Entre unos 1100 y 1200 px sigue partido. Sin commit. |
| 23 | 2026-12-03 | El botón "Registrar pago" va en una línea en todos los tamaños: las reglas sin `@media` en `tablePagos.css` (`?v=20261203-4`). Probado de 375 a 1920 px. Sin commit. |
| 24 | 2026-12-03 | Visto bueno del botón "Registrar pago". Documentos: la barra de paginación queda fija cuando se desliza la tabla en celular (`documentos.css`, bloque de 480 px, `?v=20261203-1`). A 768 px sigue el problema (no se tocó). Sin commit. |
| 25 | 2026-12-03 | Documentos: la barra de paginación queda fija también en tableta (bloque de 768 px, `?v=20261203-2`). A 900 px sigue el problema (no se tocó). Sin commit. |
| 26 | 2026-12-03 | Documentos: la barra de paginación queda fija en todos los tamaños (centrada solo hasta 768 px), `?v=20261203-3`. Probado de 375 a 1440 px. Sin commit. |
| 27 | 2026-12-03 | Visto bueno de la barra de Documentos. Desactivación: filtros debajo del buscador en celular y las iniciales con el diseño de Cierre de año (40 px, dorado, mayúscula) en todos los tamaños; `desactivacion.css?v=20261203-1` en 4 vistas. Sin commit. |
| 28 | 2026-12-03 | Desactivación: filtros rápidos alineados a la izquierda (lado a lado si caben), `desactivacion.css?v=20261203-2`. Sin commit. |
| 29 | 2026-12-03 | Visto bueno de Desactivación. Se cerró la sesión en el navegador integrado (envío directo del formulario, sin tocar el código) y se midió `/login`: sin desbordamiento a 375, 768 y 1280 px. Las 13 pantallas cumplen a 375 px. Siguiente: la fila del Word "Adaptación en móvil" → Cumple. Sin commit. |
| 30 | 2026-12-03 | Inicio público: los íconos del pie ya no se montan en el texto (hasta 1024 px, con espacio para el botón del chat en celular) y las líneas del carrusel ya no se montan en el texto (hasta 768 px). `panel.css?v=20261203-1`. Espera el visto bueno antes de pasar el Word a Cumple. Sin commit. |
| 31 | 2026-12-03 | Visto bueno del inicio público. Word: "Adaptación en móvil (375 px)" → **Cumple ◆**, con la medición del 03/12; resultado de la evaluación y observación del menú actualizados. Respaldo en el scratchpad. Verificado en el PDF (45 páginas). Siguen desactualizados RQNF006, RQNF023 y la sección 10. |
| 32 | 2026-12-03 | Word: menciones del menú en móvil actualizadas en 1.1 (consistencia y observación), RQNF006, RQNF012, RQNF020, RQNF023 (→ **Cumple ◆**), 7.4 Compatibilidad y el punto 9 de la sección 10. Respaldo en el scratchpad. Verificado en el PDF (45 páginas). |
| 33 | 2026-12-03 | Nuevo bloque: criterios de 1.1 en "Cumple parcialmente" → "Cumple". Criterio Idioma: `lang="es"` en la página pública, Jugadores e Instructores. Verificada la pública; faltan las internas (hay que iniciar sesión). Pregunta abierta sobre otros 6 archivos con `lang="en"`. Sin commit. |
| 34 | 2026-12-03 | Idioma: `lang="es"` también en los otros 6 archivos (beca, alta y edición de instructores y de jugadores, navegación). Ninguna vista queda en inglés. Faltan medir Jugadores e Instructores con sesión. Sin commit. |
| 35 | 2026-12-03 | La usuaria inició sesión. Idioma medido: 13 de 13 pantallas con `lang="es"`. El criterio queda listo para pasar a Cumple en el Word (espera su visto bueno). Sin commit. |
| 36 | 2026-12-03 | Word: "Idioma de la página" → **Cumple ◆** (13 de 13 en español) y se quitó del resultado de la evaluación. Respaldo en el scratchpad. Verificado en el PDF. Quedan 5 criterios en Cumple parcialmente. |
| 37 | 2026-12-03 | Contraste: el único fallo real era el número de las páginas no activas (`#555` sobre `#222`, 2,13:1). La usuaria eligió `#aaa`; se aplicó en 4 CSS (con versión). Nueva medición: 0 fallos en 834 textos (12 pantallas, 1280 y 375 px). Falta el login y queda pendiente decidir el Word. Sin commit. |
| 38 | 2026-12-03 | Se cerró la sesión y se midió el contraste del inicio de sesión (normal y con aviso de error): 0 fallos. Contraste: 13 de 13 pantallas sin fallos. Espera el visto bueno y la decisión sobre el Word. Sin commit. |
| 39 | 2026-12-03 | Contraste → Cumple ◆ y RQNF019 actualizado, ya preparados en `nuevo4.docx` (scratchpad). Falta copiarlo: el Word está abierto en la computadora de la usuaria. Sin commit. |
| 40 | 2026-12-03 | Word guardado: "Contraste de textos" → **Cumple ◆** y RQNF019 con la medición nueva. Verificado en el PDF (45 páginas). Quedan 4 criterios en Cumple parcialmente: ayuda, campos, botones y letra pequeña. |
| 41 | 2026-12-03 | La usuaria eligió el criterio Tamaño de letra. Sin sesión: la página pública tiene 4 textos de 11 px y el login 0. Esperando que inicie sesión para medir las internas. Sin cambios en el código. |
| 42 | 2026-12-03 | Tamaño de letra: 89 textos de menos de 12 px en las internas y 4 en la pública. La usuaria eligió 12 px y empezar por la campana. Contador de la campana de 10 a 12 px, con el círculo de 17 a 19 px (`notificaciones.css?v=20261203-1`). Espera el visto bueno. Sin commit. |
| 43 | 2026-12-03 | Visto bueno de la campana. Jugadores y Pagos: `.table-text p` (11→12 px, en los dos CSS) y `.estado p` (10→12 px); 0 textos menores de 12 px a 1280 y 768 px. Hallazgo: en celular algunos textos con clamp() bajan a 9–11 px; se pregunta a la usuaria. Sin commit. |
| 44 | 2026-12-03 | Letra en celular (Jugadores, Pagos y barra superior): mínimos de clamp() subidos a 12 px en `tablejugadores.css`, `tablePagos.css` y `hamburguer.css`, con versión. Falta medir: la sesión venció. "Mostrando…" pendiente de investigar con sesión. Sin commit nuevo. |
| 45 | 2026-12-03 | "Mostrando…": el tamaño venía del JS (`clamp(10px…)` en línea); ahora es 12px en `table.js` y `tapagos.js`, con versión. Jugadores y Pagos: 0 textos menores de 12 px a 375, 768 y 1280 px. Espera el visto bueno. Sin commit. |
| 46 | 2026-12-03 | Visto bueno de Jugadores y Pagos. Perfiles: textos de 10–11 px y `clamp()` con mínimo bajo → 12 px en `perfil.css` (`?v=20261203-2`) y `perfilAdmin.css` (`?v=20261203-3`). Los dos perfiles: 0 textos menores de 12 px a 375, 768 y 1280 px, sin desbordamiento. Espera el visto bueno. Sin commit. |
| 47 | 2026-12-03 | Visto bueno de Perfiles (con capturas). Inicio: nombres de "Pagos recientes", notas de las tarjetas y lista de categorías a 12 px (`dash.css`). El nombre largo se montaba sobre el valor; la usuaria eligió bajarlo a 2 renglones (bloques desde 481 px). `dash.css?v=20261203-4`. 0 textos menores de 12 px y sin solapes. Espera el visto bueno. Sin commit. |
| 48 | 2026-12-03 | Visto bueno de Inicio. "Todo de una vez": letra en Cierre, Instructores y pública (0 textos < 12 px); guía de ayuda de Cierre de año; `aria-label`/`for` en 26 campos y 25 botones (nombres aprobados por la usuaria); `export.js` versionado en 12 vistas. Word: las 4 filas y RQNF019 → Cumple ◆; resultado → cumple. 45 páginas. Sin commit. |
| 49 | 2026-12-03 | Matriz RNF: RQNF016 (único "No cumple") ya estaba corregido en el código (letras y descuento rechazados en el servidor); la usuaria lo probó. Word: RQNF016 → Cumple ◆, VAL-08 y VAL-09 → Aprobado ◆, observación y sección 10 resueltas. Sin cambios de código. |
| 50 | 2026-12-03 | "Cumple parcialmente" de la matriz: diagnóstico de los 10. RQNF015 ya cumplía (403 sin sesión); Word preparado, sin copiar porque está abierto. RQNF022: confirmación SweetAlert antes de guardar la corrección de un pago (`Editar.php`), textos aprobados; falta probar (sesión vencida). Sin commit. |
| 51 | 2026-12-03 | Word guardado: RQNF015 → Cumple ◆ (texto acortado; 45 páginas). RQNF022 probado: la confirmación aparece y "Cancelar" no envía nada. Espera el visto bueno para pasar RQNF022 a Cumple en el Word. Sin commit. |
| 52 | 2026-12-03 | Reanálisis completo del proyecto (solo lectura): BD = SQL, 13 pantallas OK, 6 fallos nuevos anotados (gráfica de Inicio, CSRF en 4 rutas, controlador mal nombrado, `/perfil-jugador` 500, foto del admin, celular del instructor). Visto bueno de RQNF022 → Cumple ◆ en el Word (45 páginas). Sin commit. |
| 53 | 2026-12-03 | Quitada la página estática "Historial de Pagos" (ruta, vista, controlador, CSS y JS). RQNF026: todas las fechas visibles en AAAA-MM-DD (incluye notificaciones, PDF y Cierre de año); arreglado el import sin versión de `notificaciones.js` en `export.js`. RQNF005: quitada la ruta y los métodos de eliminar jugador. Probado en el navegador. Falta el Word. Sin commit. |
| 54 | 2026-12-03 | Word: RQNF005 y RQNF026 → Cumple ◆ (45 páginas, verificado en PDF). La observación "Ajusté 17 estados" no cuadra con los 19 ◆ (no se cambió). Sin commit. |
| 55 | 2026-12-03 | Word: la observación de la matriz RNF dice ahora "Ajusté 19 estados (◆)" (antes 17). 45 páginas, verificado en PDF. Sin commit. |
| 56 | 2026-12-03 | RQNF013 y RQNF014 en el código y probados; RQNF025 (prueba de 11 min) y RQNF010 (interrupción en copia de la BD) superadas; RQNF006 y RQNF020 probados por la usuaria. Word: las 6 → Cumple ◆ y AUTH-08 → Aprobado ◆ (45 páginas). Sin commit. |
| 57 | 2026-12-03 | Word: las 4 partes viejas actualizadas; 45 páginas. |
| 58 | 2026-12-03 | Pendientes de evidencia: RQNF001, 003, 011 y 027 → Cumple ◆; RQNF002 → Cumple parcialmente ◆ (PDF lentos por el logo); RQNF017 sigue pendiente. Reporte de pagos solo del año actual y Excel más rápido. Word en 45 páginas. Sin commit. |
| 59 | 2026-12-03 | Tabla 7.4 del Word: Eficiencia → Cumple parcialmente ◆, Usabilidad y Fiabilidad → Cumple ◆. 45 páginas. |
| 60 | 2026-12-03 | Word: Seguridad de la tabla 7.4 → Cumple ◆ y observación de 7.3 actualizada (solo falta Eficiencia). 45 páginas. |

---

## 8. Regla de actualización continua (activa)

Al terminar cada bloque de trabajo, modificar un archivo o tomar una decisión importante, **antes de dar por cerrada la tarea**:
1. Agregar una fila al *Registro de iteraciones* (número consecutivo, fecha y qué se hizo).
2. Actualizar las secciones 3 (*Estado*), 4 (*Decisiones*) y 6 (*Próximos pasos*) si cambiaron.
3. Cambiar la línea "Última actualización" del encabezado.
