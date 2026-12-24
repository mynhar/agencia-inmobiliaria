# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es esto

Casi todo el proyecto es un único archivo HTML autocontenido, `index.html` (~7.200 líneas, ~1 MB). Las únicas excepciones son la carpeta `i18n/`, con la traducción al inglés y al español (ver «Idiomas»), y `apple-touch-icon.png`, el ícono de 180 × 180 px para la pantalla de inicio del celular. El favicon es el logo en SVG, incrustado en el `<head>`. Es una aplicación de demostración para una agencia inmobiliaria suiza ficticia, Vauclair Immobilier SA, con sede en Lavaux (cantón de Vaud). La aplicación tiene dos modos que comparten un único almacén de datos:

- **Carte vivante**: un mapa 3D en vivo del pueblo, hecho con Three.js, que muestra los inmuebles y al personal a lo largo de su jornada.
- **Back-office**: el CRM/ERP de la agencia. Cubre inmuebles, mandatos, contactos, matching, visitas, ofertas y ventas, alquileres, administración de fincas (gérance), intervenciones técnicas, promociones y obras, facturación, agenda, gestión documental (GED) y configuración.

Los textos de la interfaz, los valores de los datos y los comentarios del código están en francés (`fr-CH`). El francés es el idioma de origen; el inglés y el español se aplican al mostrar la página. La aplicación sigue formatos y normas suizos:

- importes en CHF, con `’` como separador de miles
- IVA al 8,1 % y QR-facturas
- referencias legales y de construcción suizas: CO art. 257d, OBLF, CECB, PPE y códigos CFC

## Ejecución y herramientas

No hay paso de build, gestor de paquetes, tests ni linter. Abre `index.html` en un navegador o sirve el directorio con cualquier servidor estático. La aplicación necesita acceso a internet para Google Fonts y para `three@0.165.0`, que se carga desde jsDelivr mediante un `importmap`.

**Publicación:** el repositorio es `github.com/mynhar/agencia-inmobiliaria` (rama `main`) y se publica con GitHub Pages en https://mynhar.github.io/agencia-inmobiliaria/. Cada push a `main` actualiza la web en uno o dos minutos. GitHub Pages sirve `index.html` en la raíz, así que no cambies el nombre del archivo.

**Live Server** (extensión de VS Code) funciona con una condición: no escribas nunca `</body>` literal dentro de JavaScript; usa `<\/body>`, igual que ya se hace con `<\/script>`. Live Server inserta su script de recarga delante de *cada* `</body>` del archivo, pero solo ajusta `Content-Length` para una inserción. Con más de una, rompe los scripts afectados y el navegador recibe el archivo recortado por el final, justo donde está el mapa 3D, que entonces sale en blanco.

Útiles en la consola del navegador:

- `VX.S`: el estado completo
- `VX.reset()`: vuelve a generar los datos de demostración
- `APP.setMode('map'|'bo')`: cambia de modo
- `I18N.set('fr'|'en'|'es')`: cambia de idioma (recarga la página)
- `I18N.faltantes()`: textos franceses mostrados que no tienen traducción (ver «Idiomas»)
- `APP.open('<moduleId>', { id, tab })`: abre un módulo del back-office

## Ciclo de vida de los datos

- El estado se guarda en `localStorage['vauclair-demo-v1']`.
- `VX.load()` regenera los datos siempre que `S.v !== 1` o `S.created !== today()`. Por tanto, todas las modificaciones se pierden una vez al día.
- Las fechas de los datos semilla son relativas a hoy (`rel(days)`).
- Un cambio en `seed()` solo aparece tras un reinicio: Paramètres → Données → Réinitialiser, `VX.reset()`, o borrando la clave de localStorage.
- Los valores generados son deterministas por id, mediante `hash()` y `rng()` (mulberry32). Usa estas funciones en lugar de `Math.random()` para que la semilla siga siendo estable.
- Los planos (`plans()`, `apt()`) están en metros, con x hacia el este y z hacia el lago. Tanto el mapa 3D como los planos SVG del back-office (`BO.planSvg`) se dibujan a partir de ellos.

## Arquitectura

Los scripts se ejecutan en el orden del documento. Cada `<script>` clásico es una IIFE que publica una variable global.

0. **`window.I18N`**: la traducción. Se carga antes que todo lo demás desde `i18n/diccionario.js` e `i18n/i18n.js`. Si esos archivos no cargan, un stub en línea deja la aplicación en francés.
1. **`window.VX`**: la capa de datos compartida.
   - `VX.util`: utilidades de fechas, `chf`/`chfK`, `esc`, `uid`, `norm` y similares.
   - Tablas de referencia: `ROLES`, `STATUS`, `ROOM_TYPES`, `PORTALS`.
   - La semilla, el estado y el bus de eventos (`on`/`emit`).
   - Las acciones de negocio.
   - Indicadores: `occupancy`, `rentStats`, `pipeline`, `matchScore`/`matches`, `alerts`.
   - `dayPlan(e)`: construye la jornada de cada empleado como segmentos en minutos, que alimentan el mapa en vivo.
2. **`window.UI`**: iconos (`UI.icon(name, size)`, con la tabla de trazados en `UI.P`), logotipo, toasts, `UI.modal`, avatares, etiquetas de estado y visor de fotos.
3. **`window.APP`**: el armazón de la aplicación.
   - Cambio de modo, reflejado en el hash de la URL (`#map` o `#bo/<module>`).
   - El registro de módulos.
   - La búsqueda global ⌘K y la campana de alertas.
   - `APP.focus(target)`: consulta primero cada función de `APP.focusHandlers` (el mapa registra una). Si ninguna se encarga del objetivo, abre el módulo correspondiente del back-office.
   - La fototeca. El mapa aporta renders 3D mediante `setPhotos`; si no los hay, se dibuja un marcador de posición en canvas. Los renders se guardan en IndexedDB (base `vauclair-photos`), así que al abrir directamente el back-office se muestran los de la última visita al mapa.
4. **`window.BO`**: el kit de herramientas del back-office.
   - Refresco en vivo y navegación delegada.
   - `BO.table`: tabla ordenable. La forma de su `cfg` está documentada en el comentario `TABLEAU TRIABLE`.
   - `BO.formHtml`, `BO.formRead`, `BO.formModal`: formularios. La especificación de `field` está documentada en el comentario `FORMULAIRES`.
   - También `BO.drawer`, `BO.confirm`, `BO.compose` (correos prerredactados), `BO.signature`, `BO.planSvg` y utilidades de CSV, descarga y formato.
   - La impresión de documentos: `BO.printPage`, `BO.lgPrint` y `BO.printWindow` (ver «Impresión»).
5. **Módulos del back-office**: un script por módulo, entre `<!-- BO-MODULES:START -->` y `<!-- BO-MODULES:END -->`. Cada script termina con `APP.register({ id, label, icon, group, order, render(el, params), badge() })`.
6. **`<script>APP.boot();</script>`**
7. **La capa adaptable** (cabecera `VAUCLAIR — adaptatif : téléphone et tablette (REQ-01)`): define `APP.lite` y agrega los controles para celular y tablet. Ver «Diseño adaptable».
8. **`<script type="module">`**: el mapa 3D. Es la salida minificada de un bundler: una línea de ~140 KB más líneas de continuación de template literals. Su código fuente no existe en ningún lugar: el HTML viene de un pack de demos de terceros que solo incluye la salida de esbuild, sin fuentes ni source map. No lo busques; ahí solo conviene hacer correcciones pequeñas y puntuales. Se comunica con el resto de la aplicación únicamente a través de `VX` (lee `VX.S`, llama a acciones y escucha eventos) y de `APP` (`focusHandlers`, `onMode`, `open`, `setPhotos`).
   - **Se construye la primera vez que se entra al modo mapa**, no al cargar la página: al final del módulo, `__mxGo()` llama a `vi()` (la construcción de la escena y la sesión de fotos). Si la página abre en `#bo/…`, el back-office no espera al mapa.
   - Mientras el mapa no está listo (`be` es falso), su `focusHandler` acepta los destinos `property`, `employee`, `visit`, `village` y `room`: cambia al modo mapa y guarda el destino en `__mxPend`, que se centra al terminar la carga. Los atajos de teclado se ignoran hasta entonces.
   - Para saber si ya se construyó: `Object.keys(VXMAP.G.props).length > 0`.

Cada script empieza con un comentario de cabecera (`VAUCLAIR — …`; el de `VX` es `VAUCLAIR IMMOBILIER SA — …`) que indica qué cubre. Busca `VAUCLAIR` para orientarte; los números de línea cambian.

### Cambios que afectan a ambos modos

- **Modifica los datos solo a través de una acción `VX.*`**, como `upsert`, `remove`, `addVisit`, `setOfferStatus`, `signLease`, `payRent` o `validateQuote`. Cada acción llama a `save()` y a `emit(evt)`.
  - `emit` dispara además `'change'` para cada evento. Esto es lo que mantiene sincronizados el mapa 3D y el back-office.
  - Si escribes directamente en `VX.S`, llama tú mismo a `VX.save()` y a `VX.emit(...)`. Si no, el otro modo queda desactualizado.
  - Registra el historial visible para el usuario con `VX.log(text, kind)`.
- Con cada `'change'`, el back-office vuelve a renderizar el módulo actual completo mediante `BO.schedule` → `APP.refresh`.
  - El refresco tiene debounce. También se pospone mientras un campo tiene el foco, hay un modal abierto o hay un arrastre en curso (`BO.busy`).
  - Por eso el `render` de un módulo debe ser idempotente y reconstruirse a partir de `VX.S` y `params`.
  - Guarda el estado de la interfaz (filtros, orden, pestaña activa) en variables del módulo, no en el DOM.
- La navegación usa atributos data, gestionados por un listener de clic en fase de captura dentro de `BO`:
  - `data-open="module:id:tab"`
  - `data-open-emp="empId"`
  - `data-map="type:id[:view]"`: cambia al mapa 3D y centra el objetivo.
- Los números de documento salen de `VX.nextNo(coll, prefix, padN = 3)` y tienen la forma `PREFIX-YYYY-NNN`. Las facturas usan 4 dígitos (`FA-YYYY-NNNN`).

## Idiomas (i18n)

La interfaz se muestra en francés, inglés o español. El español es **latinoamericano neutro**: departamento, auto, cotización, tasa, condominio, asamblea, administración de propiedades, programar, cancelar, comillas “ ”. Mantén ese vocabulario en las entradas nuevas y evita los términos de España (piso, coche, presupuesto por «devis», tipo por «taux», propiedad horizontal, junta, fincas, planificar, anular). El selector FR · EN · ES está en la barra superior. El idioma se elige así, por orden: `?lang=` en la URL, después `localStorage['vauclair-lang']`, después el idioma del navegador y, por último, el francés.

**El código sigue escribiendo en francés.** No hay llamadas a una función de traducción repartidas por el código. `i18n/i18n.js` traduce lo que se *muestra*:

- Un `MutationObserver` traduce nodos de texto y los atributos `title`, `placeholder`, `aria-label`, `alt`, `data-tip` y `label`.
- Se interceptan los textos de canvas (`fillText`/`strokeText`/`measureText`), usados por los letreros y planos del mapa 3D; `document.write` del documento principal; y `alert`/`confirm`/`prompt`. Las páginas de impresión no pasan por ese `document.write`: las traduce `BO.printPage` (ver «Impresión»).
- Los nodos dentro de `script`, `style`, `textarea`, `code`, `pre` y `kbd` se ignoran, igual que cualquier elemento con `translate="no"` o `.notranslate`.

Consecuencias al tocar el código:

- Los estados en francés (`'À vendre'`, `'Acceptée'`…) son a la vez claves de la lógica. No los traduzcas en el código: se traducen solos al mostrarse.
- Si el código *recorta* o *transforma* un texto antes de mostrarlo (por ejemplo `.slice(0, 7)`), tradúcelo primero con `I18N.tr(texto)`. Si no, el recorte ya no coincide con ninguna clave.
- El texto que pone el CSS con `content:` no se traduce, porque el traductor solo ve el DOM. Ponlo en un elemento HTML, como la etiqueta `.qr-prev-l` («Aperçu») de las QR-facturas.
- Las fechas usan `I18N.locale` (`fr-CH`, `en-GB` o `es-419`, el código de español latinoamericano). Los importes y números siguen en `fr-CH` a propósito, con el formato suizo `CHF 1’234,50`.
- Las variables de las plantillas de documentos (`{bien.nom}`, `{montant}`…) no se traducen.

**Diccionario** (`i18n/diccionario.js`): un objeto `"texto francés": ["English", "Español"]`. Los huecos `{0}`, `{1}`… se rellenan con el valor real (números, nombres, fechas), que a su vez se intenta traducir. Para cada texto, el motor prueba por orden:

1. la coincidencia exacta
2. los números convertidos en `{n}`
3. los patrones largos con huecos
4. los trozos separados por ` · `, ` — ` o ` – `
5. los demás patrones
6. «fecha à 16:00»
7. un texto conocido pegado a un valor («brut CHF 389 k»)
8. sin signos de puntuación alrededor
9. sin distinguir mayúsculas
10. las listas separadas por comas

Las claves que empiezan o terminan con `·`, `:` o `—` también se registran sin ellos.

**Añadir o corregir traducciones:** edita `i18n/diccionario.js` directamente; la sección final reúne las entradas añadidas a mano. Para encontrar lo que falta, abre la aplicación con `?lang=en` o `?lang=es`, recorre las pantallas y ejecuta `I18N.faltantes()` en la consola. La lista incluye nombres propios (personas, calles, inmuebles), que se dejan en francés a propósito, y trozos intermedios que el motor probó antes de dar con la traducción completa. Lo que importa es el texto francés que sigue *visible*. Un texto nuevo en el código sin entrada en el diccionario simplemente se muestra en francés.

Al escribir una clave, ten en cuenta cómo corta el motor:

- **Cada nodo de texto se traduce por separado.** Un `<b>` o un `<span>` parte la frase en trozos, y cada trozo necesita su propia clave. Si un valor variable queda pegado al texto (por ejemplo, el piso dentro de «Lot A1, rez-de-chaussée, Route…»), sepáralo en un `<span>` para que se traduzca solo.
- **Un hueco `{n}` necesita al menos un carácter.** Si la frase tiene una parte opcional (`…à sa charge{0}.`), registra también la variante sin ella.
- **Las cifras del trozo forman parte de la clave.** «2,5 % du prix de vente…» se busca como `{0} % du prix de vente…`; la clave sin `{0}` no coincide.
- **El navegador guarda `diccionario.js` en caché.** Al probar un cambio, recarga sin caché: el parámetro `?v=` solo afecta a `index.html`.

## Estilos

- El CSS está en línea, en seis bloques `<style>`, en este orden:
  1. tokens y componentes base
  2. back-office
  3. módulos comerciales
  4. alquiler y administración de fincas
  5. promoción, facturación, agenda, documentos y configuración
  6. el mapa en vivo
- Los tokens de diseño son variables CSS en `:root`: una paleta crema, lino, arena, roble y bronce, `--serif` (Cormorant Garamond) para los títulos y `--font` (Manrope) para la interfaz. Usa los tokens en lugar de colores literales.
- Los estilos de cada módulo llevan un prefijo de clase: `.mand-`, `.ct-`, `.mt-`, `.vis-`, `.off-`, `.loc-`, `.ger-`, `.int-`, `.pr-` (promoción), `.cp-` (facturación), `.ag-` (agenda), `.dc-` (documentos), `.pm-` (configuración), `.lg-doc` (documentos imprimibles) y `.mx-` (mapa en vivo).

## Diseño adaptable (celular y tablet)

Especificado en `requerimiento/REQ-01-diseno-adaptable-celular-tablet.md`. La regla principal: **a partir de 1280 px y con ratón, la aplicación se ve exactamente igual que el diseño original.** Todo lo adaptable vive en una capa aparte:

- Al final de cada uno de los seis bloques `<style>` hay una sección `ADAPTATIF (REQ-01)`. Sus reglas solo actúan dentro de `@media (max-width:1279px)`, `(max-width:1023px)`, `(max-width:599px)`, `(hover:none)` o `(pointer:coarse)`. Fuera de esas consultas solo está el `display:none` por defecto de los elementos `.ad-*`.
- Los elementos que agrega la capa llevan el prefijo `.ad-`. El script de la capa los crea en tiempo de ejecución; no están en el HTML de los módulos.
- Puntos de corte:
  - 1024–1279 px: el menú del back-office queda como columna de íconos de 68 px.
  - ≤1023 px: el menú se vuelve un cajón (botón `.ad-menu`, clase `html.ad-nav-open`). En el mapa, la lista de lugares y el panel «hoy» se ocultan y se abren con botones (`#map-root.ad-rail` / `.ad-today`).
  - ≤599 px (celular): una columna, modales y ficha del mapa como hoja inferior, calendario de un día por pantalla, idioma dentro del menú de usuario (`.ad-pop`).
- Pantallas táctiles: los campos usan 16 px (evita el zoom de iOS), las zonas táctiles son más grandes y los kanban muestran el selector «Déplacer vers…» como alternativa al arrastre. En un kanban nuevo, agrégalo con `BO.kMove(cols, actual)` en cada tarjeta y `BO.bindKMove(raíz, fn)` después de renderizar.
- `APP.lite` es `true` en pantallas táctiles (`pointer: coarse`) y baja la carga del mapa 3D: resolución máxima 1,5, sombras PCF de 2048 y fotos de 640 × 413. Esos ajustes son parches en el código minificado; búscalos con `APP.lite`.
- Cuidado con la especificidad: reglas originales como `.mx-nav button{display:grid}` ganan a una clase sola, así que el `display:none` por defecto necesita un selector más específico (`.mx-nav .ad-mx-help`).
- Para comprobar que el escritorio no cambió, compara los rectángulos de los elementos de `.topbar`, `.bo-nav`, `#bo-content` y `.mx-ui` contra la versión anterior en 1280, 1366, 1440 y 1920 px.

## Impresión

Los documentos se imprimen en una página aparte, con las funciones del kit `BO`. Son las facturas, las liquidaciones, los contratos de alquiler, los avisos de fijación del alquiler, las actas de estado del inmueble, las convocatorias, las actas de asamblea y el folleto de un inmueble.

- `BO.printPage(título, html, css)` arma el documento completo:
  - copia los bloques `<style>` en línea sin sus secciones `ADAPTATIF (REQ-01)`, que son para pantalla: el ancho de una hoja A4 activaría las reglas de tablet;
  - enlaza Google Fonts;
  - traduce el resultado con `I18N.html`. Hace falta porque un iframe o una ventana nueva tienen su propio `document.write`, que el interceptor de i18n no alcanza.
- `BO.lgPrint(título, html, css)` imprime en un iframe oculto. Lo usan alquiler, gérance y el folleto de un inmueble (`biens`). El iframe queda en la página hasta la impresión siguiente, porque quitarlo enseguida cortaría la impresión en el celular.
- `BO.printWindow(título, html, css)` imprime en una ventana nueva. Lo usa facturación (`printDoc`) para las facturas y las liquidaciones a propietarios. Si el navegador bloquea la ventana, muestra un aviso.
- Las dos esperan a que carguen la página y las fuentes, 3 s como máximo, antes de llamar a `print()`.
- El mandato de corretaje (`mandats`) es la excepción: imprime la página principal con `window.print()` y oculta el resto con la clase `body.mand-printing` y sus reglas `@media print`.

Para probar la impresión con Playwright, reemplaza `print` en la ventana o el iframe antes de que se llame. El diálogo real de impresión bloquea la página.
