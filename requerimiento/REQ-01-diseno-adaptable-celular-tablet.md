# REQ-01 · Diseño adaptable a celular y tablet

| | |
|---|---|
| **Proyecto** | Vauclair Immobilier · Mapa vivo y back-office |
| **Documento** | Propósito de la aplicación y especificación del requerimiento REQ-01 |
| **Versión** | 1.1 · implementado, pendiente de prueba en dispositivos reales (sección 4) |
| **Fecha** | 23 de diciembre de 2026 |
| **Base analizada** | commit `fd92ac5` (`index.html`, `i18n/`) y la aplicación en ejecución |

Los números de línea citados corresponden a esa versión y cambiarán con las próximas ediciones. Para ubicar el código, busca los selectores y los nombres de función.

---

## 1. Resumen

Vauclair Immobilier es una aplicación de demostración. Muestra cómo una agencia inmobiliaria suiza podría manejar toda su operación desde una sola herramienta: venta, alquiler, administración de propiedades, obras, facturación y documentos. Además, la actividad de la agencia se ve en vivo sobre un mapa 3D del pueblo.

Hoy la aplicación está diseñada solo para pantallas de computadora. No tiene ninguna regla de diseño por debajo de 1250 px de ancho. En un celular, el back-office deja 136 px útiles para el contenido y todos sus módulos se desbordan hacia los lados. En el mapa, los paneles tapan casi toda la escena 3D. El visor 3D sí responde al tacto, pero es pesado para equipos modestos.

REQ-01 pide adaptar el diseño a celulares y tablets, pensando primero en el celular, sin cambiar cómo se ve hoy en computadora. Este documento:

- describe la aplicación (sección 2);
- diagnostica el estado actual con mediciones (sección 3.3);
- define requerimientos verificables, criterios de aceptación, riesgos y las decisiones que faltan tomar (secciones 3.4 a 3.11).
- resume la implementación y su verificación (sección 4).

Durante el análisis apareció además un defecto que ya existe en escritorio: el tablero del módulo Intervenciones se dibuja encima de sus indicadores (sección 3.3.8).

---

## 2. Propósito y objetivo de la aplicación

### 2.1 Qué es

Es una aplicación web de una sola página para **Vauclair Immobilier SA**, una agencia inmobiliaria ficticia con sede en Montvigne, en la región de Lavaux (cantón de Vaud, Suiza). Tiene dos modos que comparten los mismos datos:

- **Mapa vivo:** un pueblo en 3D donde se ven los inmuebles de la agencia y a su personal a lo largo de la jornada. Incluye un reloj con velocidad ajustable (×1, ×60 y ×300), modos de luz (hora real, día, hora dorada y noche), una línea de tiempo del día, una visita guiada automática, el plano de arquitecto de cada inmueble en corte y una «sala de espera» con los expedientes pendientes de validar.
- **Back-office:** el CRM/ERP de la agencia, con 15 módulos (sección 2.5).

Cualquier cambio en un modo se refleja de inmediato en el otro. Por ejemplo, si se programa una visita en el back-office, el corredor sale a hacerla en el mapa. Las fotos de los inmuebles que muestra el back-office son renders del propio mapa 3D.

### 2.2 Propósito

Demostrar de forma tangible y navegable que **una sola herramienta puede cubrir el ciclo completo del negocio de una agencia inmobiliaria suiza**, desde la captación de un inmueble hasta la factura de la comisión y la administración posterior del edificio, y **hacer visible esa actividad en tiempo real** sobre un mapa.

Es un prototipo de demostración, no un sistema en producción. No tiene servidor, inicio de sesión ni datos compartidos entre usuarios. Cada navegador guarda su propia copia de los datos y la regenera una vez al día.

### 2.3 Objetivos

| Id | Objetivo |
|---|---|
| O-1 | Demostrar el ciclo comercial de venta: mandato → difusión en portales → solicitudes de búsqueda → matching → visitas → ofertas → expediente de venta ante notario → comisión y factura. |
| O-2 | Demostrar el ciclo de alquiler y la administración de propiedades según las normas suizas: candidaturas, contrato de alquiler, estados de entrada y salida, cobro de alquileres y recordatorios, gastos accesorios y condominios (PPE). |
| O-3 | Dar a la dirección una vista de pilotaje: panel con indicadores, alertas, comisiones por corredor, honorarios a 12 meses, deudores e IVA. |
| O-4 | Representar la agencia en el espacio y en el tiempo: quién está dónde, qué visita ocurre ahora y qué obra avanza, todo sincronizado con los datos del back-office. |
| O-5 | Funcionar sin instalación ni servidor, en francés, inglés y español, para presentarse desde cualquier navegador. Hoy está publicada en GitHub Pages. |

### 2.4 Usuarios y roles

**Personal de la agencia** (22 colaboradores en los datos de demostración): dirección, corretaje de venta, alquiler, administración de propiedades, contabilidad, recepción, promoción y obras, marketing e imagen, y aprendices. La sesión de demostración corresponde a Hélène Vauclair, directora y socia.

**Personas externas** que la agencia gestiona como contactos: propietarios, compradores, inquilinos, candidatos a alquiler, contratistas y notarios. Los contratistas también aparecen en el mapa cuando hacen intervenciones u obras.

La pantalla de Configuración incluye una tabla de usuarios y derechos, con columnas de doble factor (2FA) y última conexión, pero es simulada: no hay inicio de sesión y todos usan la aplicación como la misma persona.

### 2.5 Alcance funcional: módulos del back-office

| Módulo (nombre en español) | Id en código | Qué cubre |
|---|---|---|
| Panel | `dashboard` | Pilotaje: indicadores, alertas y actividad del día. |
| Inmuebles | `biens` | Catálogo (cuadrícula, lista o plano del pueblo); ficha con galería, planos, visitas, ofertas, documentos, difusión en portales y herramienta de estimación. |
| Mandatos | `mandats` | Mandatos de venta (exclusivo o simple), alquiler, administración y promoción; vencimientos, comisiones, firma, prórroga, rescisión y contrato de corretaje imprimible. |
| Contactos y solicitudes | `contacts` | Directorio por tipo de contacto; ficha completa; solicitudes de búsqueda activas con su mejor puntaje de matching. |
| Matching | `matching` | Cruce de solicitudes con inmuebles: puntaje, razones y faltantes; propuesta por correo prerredactado en un clic; programar una visita; vista inversa por inmueble y matriz de puntajes. |
| Visitas | `visites` | Agenda semanal por corredor (de 7 a 20 h), visitas de hoy y próximas, informe de visita, reprogramación, cancelación y estadísticas. |
| Ofertas y ventas | `offres` | Tablero kanban de oferta recibida a cierre, con arrastrar y soltar; aceptar, contraofertar o rechazar; expediente de venta con notario, lista de verificación notarial, impuesto de transferencia (lods) de Vaud y reparto de comisión. |
| Alquiler | `location` | Candidaturas comparadas, contratos de alquiler (condiciones, garantía, firma, rescisión) y estados de entrada y salida habitación por habitación. |
| Administración | `gerance` | Edificios y estado locativo, inquilinos, cobro de alquileres y recordatorios (CO art. 257d), liquidación de calefacción y gastos accesorios (OBLF), condominios PPE (fondo de renovación, copropietarios, asambleas y votaciones). |
| Intervenciones | `interventions` | Tablero y lista de intervenciones técnicas; ficha con cotización, orden de trabajo, bitácora, cierre e imputación; directorio de contratistas. |
| Desarrollos y obras | `promotion` | Proyectos de obra nueva y renovación: fases, presupuesto por código CFC, curva de compromiso, venta de lotes en plano, fotos, bitácora y sesiones de obra visibles en el mapa. |
| Facturación y contabilidad | `compta` | Facturas con QR-factura suiza, comisiones por operación y por corredor, honorarios de administración, liquidaciones a propietarios, síntesis de honorarios, deudores e IVA. |
| Agenda y equipo | `agenda` | Colaboradores en vivo (actividad tomada de la jornada del mapa), agenda semanal, línea de tiempo del día, citas, ausencias y socios. |
| Documentos | `documents` | Gestión documental por inmueble y categoría, búsqueda, vistas previas (extracto del registro de la propiedad, planos, CECB, contrato…), importación y firma electrónica simulada. |
| Configuración | `parametres` | Datos de la agencia, tarifas de honorarios, IVA, tasa hipotecaria de referencia, plantillas, usuarios y derechos, datos de demostración y atajos del mapa. |

Funciones transversales: búsqueda global (⌘K), alertas, selector de idioma FR · EN · ES, correos prerredactados, exportación CSV y documentos imprimibles.

### 2.6 Datos de demostración

La aplicación genera sus propios datos al abrirse. Entre ellos hay 22 colaboradores, 37 contactos, 8 inmuebles, 10 mandatos, 10 solicitudes de búsqueda, 18 visitas, 5 ofertas, 3 ventas, 5 contratos de alquiler, 30 alquileres por cobrar, 6 intervenciones, 2 proyectos de obra, 8 facturas y 25 documentos.

Las fechas son relativas al día actual. Los datos se regeneran una vez al día, así que lo que se modifica se pierde al día siguiente.

### 2.7 Restricciones técnicas y limitaciones conocidas

- **Archivo único:** todo está en `index.html` (unas 7.200 líneas, alrededor de 1 MB), salvo la traducción, que está en `i18n/`. No hay paso de build, dependencias instalables ni pruebas automáticas.
- **Requiere internet:** Three.js 0.165 se carga desde jsDelivr y las tipografías desde Google Fonts.
- **Mapa 3D minificado:** el mapa es código minificado de terceros y su código fuente no existe. Cambiar su comportamiento es costoso. Su interfaz, en cambio, sí se puede ajustar con CSS, porque usa clases `.mx-*`.
- **Idiomas:** el código y los datos están en francés y la traducción al inglés y al español se aplica al mostrar la pantalla. Todo texto nuevo necesita su entrada en `i18n/diccionario.js`.
- **Formatos suizos:** importes en CHF, IVA del 8,1 %, QR-factura y normas locales.
- **Impresión sin estilos:** los documentos impresos (facturas, contratos) salen sin los estilos de la aplicación. Es un problema conocido y queda fuera de este requerimiento. *Resuelto después de REQ-01; ver 4.6.*

### 2.8 Glosario breve

| Término | Significado |
|---|---|
| CO art. 257d | Artículo del Código de Obligaciones suizo sobre la mora del inquilino; regula los recordatorios de pago. |
| OBLF | Ordenanza suiza sobre el alquiler; regula los gastos accesorios y la calefacción. |
| PPE | Propiedad por pisos («propriété par étages»): el régimen suizo de condominio. |
| CECB | Certificado energético cantonal de edificios. |
| CFC | Código de costos de construcción usado en Suiza para estructurar presupuestos. |
| Lods | Impuesto de transferencia inmobiliaria del cantón de Vaud. |
| Gérance | Administración de propiedades por cuenta de los propietarios. |

---

## 3. Requerimiento REQ-01: diseño adaptable a celular y tablet

### 3.1 Solicitud original

> Revisar el diseño y ajustarlo para que se vea bien en un celular o tablet. Sin romper el diseño original.
> Debe serguir viendose bien en una pantalla de computadora, o portatil.
> Piensa en móvil primero. revisa que el visor 3D funcione bien ahí.

### 3.2 Interpretación y objetivo

**Objetivo:** que la aplicación completa, mapa vivo y back-office, se pueda usar con comodidad en celulares y tablets, en vertical y en horizontal, sin que cambie cómo se ve hoy en computadoras y portátiles.

La solicitud se descompone en cuatro condiciones:

1. **Celular y tablet:** todos los módulos y el mapa se pueden leer y operar con el dedo, sin desplazamiento horizontal de la página.
2. **Sin romper el original:** en pantallas de 1280 px o más, la apariencia actual se conserva. La única excepción es la corrección del defecto de la sección 3.3.7.
3. **Móvil primero:** cada pantalla se diseña empezando por el celular. Primero se decide qué ve el usuario, qué se pliega y cómo navega; después se amplía hacia tablet y escritorio. La sección 3.11 (D-01) trata cómo implementar esto sin poner en riesgo el escritorio.
4. **Visor 3D:** la escena se ve, responde a los gestos y tiene un rendimiento aceptable en celulares y tablets.

### 3.3 Diagnóstico del estado actual

#### 3.3.1 Lo que ya existe y se puede aprovechar

- La etiqueta `<meta name="viewport" content="width=device-width, initial-scale=1">` ya está y permite el zoom del usuario.
- Los modales (`min(700px, 100%)`), los modales anchos (`min(1060px, 100%)`) y el panel lateral (`min(560px, 96vw)`) ya se ajustan al ancho de la pantalla.
- Las tablas están dentro de `.tbl-wrap`, que se desplaza en horizontal, y los kanbans dentro de `.kanban`, que también lo hace.
- El visor 3D ya usa eventos `pointer`, que responden al toque. La cámara tiene controles táctiles: un dedo desplaza y dos dedos hacen zoom y giro. El lienzo 3D desactiva los gestos del navegador (`touch-action: none`), se redimensiona solo con `ResizeObserver` y deja de dibujar cuando la pestaña está oculta o se está en el back-office.
- La barra de navegación del mapa tiene botones para acercar, alejar, girar, recentrar y la visita guiada, así que los atajos de teclado de la cámara tienen equivalente táctil.

#### 3.3.2 Diseño general

- Solo hay 9 reglas `@media`. Dos son para impresión y las demás ajustan anchos entre 1250 y 1500 px. **No hay ninguna regla para tablet ni para celular.**
- No se usan `(hover: none)`, `(pointer: coarse)`, `dvh` ni zonas seguras (`env(safe-area-inset-*)`).
- Los campos de formulario usan letra de 13 px. iOS Safari hace zoom automático al enfocar campos con letra menor de 16 px.
- El alto de los modales y del panel de Matching se calcula con `100vh`. En los navegadores de celular, ese valor incluye el área que tapa la barra de direcciones.

#### 3.3.3 Barra superior

En 390 px, los elementos de la barra superior se extienden hasta 870 px. Quedan fuera de la pantalla la búsqueda, el selector de idioma, las alertas y el usuario, y casi todo el botón «Back-office». Las causas principales son el logotipo con ancho mínimo de 226 px, la separación fija de 26 px entre elementos y la ausencia de reglas para pantallas angostas.

#### 3.3.4 Back-office

El menú lateral mide siempre 244 px y el contenido tiene 40 px de margen a cada lado. Ancho útil del contenido según la pantalla:

| Pantalla | Ancho útil del contenido |
|---|---|
| Celular 390 px | **136 px** |
| Tablet vertical 820 px | 566 px |
| Tablet horizontal 1180 px | 926 px |
| Portátil 1440 px | 1186 px |

Desplazamiento horizontal de la página (en px) por módulo. Un 0 significa que el módulo cabe; el desplazamiento interno de tablas y kanbans no se cuenta:

| Módulo | 390 | 820 | 1180 | 1440 |
|---|---:|---:|---:|---:|
| Panel | 184 | 38 | 0 | 0 |
| Inmuebles | 364 | 0 | 0 | 0 |
| Mandatos | 538 | 108 | 0 | 0 |
| Contactos y solicitudes | 625 | 195 | 0 | 0 |
| Matching | 511 | 81 | 0 | 0 |
| Visitas | 324 | 0 | 0 | 0 |
| Ofertas y ventas | 184 | 0 | 0 | 0 |
| Alquiler | 237 | 0 | 0 | 0 |
| Administración | 325 | 0 | 0 | 0 |
| **Intervenciones** | **1270** | **830** | **470** | **210** |
| Desarrollos y obras | 206 | 0 | 0 | 0 |
| Facturación y contabilidad | 373 | 0 | 0 | 0 |
| Agenda y equipo | 272 | 0 | 0 | 0 |
| Documentos | 733 | 303 | 0 | 0 |
| Configuración | 206 | 32 | 0 | 0 |

En celular desbordan los 15 módulos; en tablet vertical, 7. Intervenciones desborda incluso en escritorio (sección 3.3.8).

Además, hay funciones que dependen del cursor o del mouse:

- **Arrastrar y soltar:** los kanbans de Ofertas y ventas y de Intervenciones mueven tarjetas con la API de arrastrar y soltar de HTML5 (`draggable`, `dragstart`, `drop`). Con el dedo funciona de forma desigual según el navegador y el sistema.
- **Acciones visibles solo con el cursor:** en Documentos, las acciones de cada fila solo aparecen al pasar el cursor (`.dc-row:hover .dc-act`). En una pantalla táctil no se ven.
- **Doble clic:** en Agenda y equipo, un evento se crea con doble clic sobre el calendario.
- **Atajo ⌘K:** la búsqueda tiene atajo de teclado. El campo de búsqueda existe, pero en celular queda fuera de la pantalla (sección 3.3.3).

#### 3.3.5 Mapa vivo: interfaz

La interfaz del mapa está formada por paneles flotantes de ancho fijo. En 390 px se observa lo siguiente:

| Elemento | Selector | Situación en 390 px |
|---|---|---|
| Lista lateral de lugares e inmuebles | `.mx-rail` | 252 px de ancho y todo el alto: cubre el lado izquierdo de la escena. |
| Panel «hoy en la agencia» | `.mx-today` | 290 px de ancho; se superpone a la lista lateral. |
| Barra de reloj, velocidad y luz | `.mx-top` | 542 px de ancho, centrada: se sale de la pantalla por ambos lados. |
| Línea de tiempo del día | `.mx-tl` | 48 % del ancho (187 px); queda debajo de los controles de navegación. |
| Controles de navegación | `.mx-nav` | 337 px; se superponen a la línea de tiempo. |
| Ficha del inmueble | `.mx-sheet` | 370 px fijos: cabe en 390 px, pero no en pantallas de 360 px. |
| Otras tarjetas | `.mx-pcard`, `.mx-tourcap`, `.mx-tip`, `.mx-help` | 330, 380, 290 y 300 px fijos. |

En la vista del pueblo, solo 1 de los 8 marcadores de inmuebles queda dentro de la pantalla, y ese queda debajo de la lista lateral. En la práctica, el usuario de celular casi no ve la escena 3D.

En tablet vertical (820 px), la barra del reloj tapa el título de la lista lateral y el encabezado del panel «hoy», y la línea de tiempo queda cortada por los controles de navegación.

#### 3.3.6 Visor 3D: interacción táctil

| Aspecto | Resultado |
|---|---|
| Tocar un marcador de inmueble | **Funciona.** Con los paneles ocultos, el toque abrió la ficha del inmueble, que se ve bien en 390 px. |
| Gestos de cámara | Definidos en el código: un dedo desplaza y dos dedos hacen zoom y giro. Falta probarlos en dispositivos reales. |
| Información al pasar el cursor | La tarjeta de información de inmuebles y personas (`.mx-tip`) y las ayudas de los botones (`data-tip`) solo aparecen con el cursor. Con el dedo no hay forma de verlas, salvo abriendo la ficha. |
| Ayuda de atajos | Solo se abre con la tecla `?`; no hay ningún botón que la muestre. |
| Tamaño de los marcadores | 27 × 36 px, por debajo de los 44 × 44 px que Apple recomienda para áreas táctiles. |
| Rotación de pantalla | El lienzo se redimensiona solo; los paneles no se reorganizan. |

#### 3.3.7 Visor 3D: rendimiento

Configuración actual del renderizado:

- **Lienzo:** antialiasing activo, densidad de píxeles de hasta 2 y modo de alto rendimiento.
- **Sombras:** suaves (`PCFSoftShadowMap`), con un mapa de 4096 × 4096 px.
- **Arranque:** el mapa genera fotos de los 8 inmuebles en 960 × 620 px, de forma síncrona, antes de quedar interactivo. Es la etapa que la pantalla de carga muestra como «Sesión fotográfica de los inmuebles…».

Mediciones orientativas, tomadas en una sola corrida por escenario. El método está en el anexo A.

| Escenario | Arranque hasta mapa interactivo | Cuadros por segundo | Resolución interna del lienzo |
|---|---:|---:|---:|
| Portátil 1440 × 900, densidad 1 | 20,9 s | 7 | 1440 × 836 |
| Celular 390 × 844, densidad 1 | 28,7 s | 18 | 390 × 780 |
| Celular 390 × 844, densidad 3 (limitada a 2) | 30,9 s | 13 | 780 × 1560 |
| Celular 390 × 844, densidad 3, CPU 4 veces más lenta | 148,7 s | 4 | 780 × 1560 |

Las cifras absolutas dependen del equipo de prueba, que tiene una GPU integrada antigua. Muestran que la escena es pesada y que la carga crece con la densidad de píxeles y con una CPU más lenta, como la de un celular de gama media. Los valores definitivos deben medirse en dispositivos reales (sección 3.9).

#### 3.3.8 Defecto existente en escritorio: tablero de Intervenciones

En el módulo Intervenciones, el tablero kanban, o la lista si se cambia de vista, se dibuja **dentro del botón «Tabla»** («Tableau» en francés) de la barra de herramientas. Por eso, en 1440 × 900 el tablero tapa los indicadores, la pestaña y el buscador, y la página se desplaza 210 px hacia los lados.

**Causa:** el módulo busca su contenedor con `body.querySelector('[data-v]')` (`index.html`, línea 5745). Los botones que genera `BO.seg` también tienen el atributo `data-v`, y el primero aparece antes que el contenedor `<div data-v>`. Ningún otro módulo usa ese selector.

La solicitud exige que la aplicación siga viéndose bien en computadora, así que este defecto se incluye en el requerimiento (RF-16).

### 3.4 Alcance

**Incluido:**

- Barra superior y cambio de modo.
- Diseño de los 15 módulos del back-office, sus modales, el panel lateral y el visor de fotos.
- Interfaz flotante del mapa vivo.
- Alternativas táctiles a las funciones que hoy dependen del cursor, del doble clic o del arrastre.
- Perfil de rendimiento del visor 3D para celulares y tablets.
- Corrección del defecto de Intervenciones.
- Traducción EN y ES de los textos nuevos.

**Excluido:**

- Rehacer el mapa 3D o recuperar su código fuente.
- Funciones nuevas de negocio.
- Servidor, inicio de sesión o datos compartidos entre dispositivos.
- Estilos de impresión (problema conocido, sección 2.7).
- Una aplicación nativa o instalable (PWA).

### 3.5 Clases de dispositivo y puntos de corte

Propuesta de puntos de corte, a confirmar en D-02:

| Clase | Ancho | Dispositivos de referencia | Comportamiento esperado |
|---|---|---|---|
| Celular | menos de 600 px | iPhone SE (375 × 667), iPhone 14/15 (390 × 844), Android de gama media (360 × 800 y 412 × 915) | Una columna; menús y paneles plegados; acciones principales al alcance del pulgar. |
| Tablet vertical | 600 a 1023 px | iPad mini (768 × 1024), iPad Air (820 × 1180) | Hasta dos columnas; menú del back-office plegado. |
| Tablet horizontal y portátil pequeña | 1024 a 1279 px | iPad Air horizontal (1180 × 820), iPad Pro (1024 × 1366) | Cerca del diseño de escritorio, con ajustes puntuales. |
| Computadora y portátil | 1280 px o más | 1280 × 800, 1366 × 768, 1440 × 900, 1920 × 1080 | **Sin cambios** respecto al diseño actual. |

El comportamiento táctil (acciones visibles sin cursor, áreas de toque más grandes) debe depender de la capacidad del dispositivo, con `(hover: none)` y `(pointer: coarse)`, y no solo del ancho. Así funcionan bien una tablet con teclado y trackpad y una portátil con pantalla táctil.

### 3.6 Requerimientos funcionales

Prioridad: **Debe** es obligatorio para aceptar el requerimiento; **Debería** es importante pero negociable; **Podría** es deseable.

#### Armazón y navegación

| Id | Prioridad | Requerimiento |
|---|---|---|
| RF-01 | Debe | En celular, la barra superior muestra el monograma del logotipo, el selector de modo y un acceso a búsqueda, idioma, alertas y usuario, ya sea como íconos o agrupados en un menú. En 360 px ningún control queda fuera de la pantalla. |
| RF-02 | Debe | El cambio entre Mapa vivo y Back-office está siempre visible y se puede tocar, en cualquier tamaño de pantalla. |
| RF-03 | Debe | En celular, la búsqueda global se abre desde un ícono y ocupa todo el ancho; sus resultados se pueden tocar. En pantallas táctiles se oculta la etiqueta ⌘K. |
| RF-04 | Debe | Por debajo de 1024 px, el menú del back-office se oculta tras un botón y se abre como panel superpuesto, con sus grupos y contadores. Se cierra al elegir un módulo. |

#### Back-office

| Id | Prioridad | Requerimiento |
|---|---|---|
| RF-05 | Debe | En celular, las cuadrículas de cada módulo (`.g2`, `.g3`, `.g4`, `.g-main`, `.g-main2` y las propias de cada módulo) pasan a una columna. En tablet vertical tienen como máximo dos columnas. |
| RF-06 | Debe | El encabezado de cada página apila título y acciones, y las acciones principales siguen visibles. |
| RF-07 | Debe | En celular, los indicadores (KPI) se muestran en dos columnas. |
| RF-08 | Debe | Las tablas se desplazan en horizontal dentro de su contenedor, nunca la página completa. (Debería: la primera columna queda fija durante el desplazamiento.) |
| RF-09 | Debe | En celular, cada columna de los kanbans de Ofertas y ventas y de Intervenciones mide cerca del 85 % del ancho, y el desplazamiento horizontal avanza columna por columna. |
| RF-10 | Debe | En pantallas táctiles, cada tarjeta de kanban se puede cambiar de columna sin arrastrar, con una acción «Mover a…» en la tarjeta o en su ficha. Si la ficha ya permite cambiar el estado, basta con verificarlo y hacerlo visible. |
| RF-11 | Debe | En celular, los calendarios de Visitas y de Agenda y equipo muestran un día a la vez, con un selector de día. Crear un evento o una visita no requiere doble clic: hay un botón visible. |
| RF-12 | Debe | Ninguna acción depende del cursor. Las acciones que hoy aparecen al pasarlo (por ejemplo, las acciones de fila en Documentos) están siempre visibles en pantallas táctiles. La información de las ayudas `data-tip` también se puede obtener de otra forma. |
| RF-13 | Debe | En celular, los modales y el panel lateral ocupan toda la pantalla, con encabezado y pie de acciones siempre visibles. Su alto se calcula con `dvh`. |
| RF-14 | Debe | En celular, los formularios tienen una columna, y en pantallas táctiles los campos usan letra de al menos 16 px. |
| RF-15 | Debe | En el visor de fotos, las flechas y el botón de cierre tienen áreas de toque de al menos 44 × 44 px y las miniaturas se pueden desplazar. (Podría: deslizar con el dedo para cambiar de foto.) |
| RF-16 | Debe | Corregir el defecto de Intervenciones (sección 3.3.8): el tablero y la lista se dibujan en su contenedor, debajo de la barra de herramientas, en todos los tamaños. |

#### Mapa vivo

| Id | Prioridad | Requerimiento |
|---|---|---|
| RF-17 | Debe | En celular, la lista lateral y el panel «hoy» empiezan plegados y se abren con botones. Al abrir uno se cierra el otro. La escena 3D queda despejada al entrar al mapa. |
| RF-18 | Debe | En celular, la barra del reloj se compacta: muestra la hora, la fecha corta y el botón de pausa. La velocidad y la luz se eligen en un menú desplegable. |
| RF-19 | Debe | La línea de tiempo y los controles de navegación no se superponen. En celular, la línea de tiempo ocupa todo el ancho y se puede arrastrar con el dedo. |
| RF-20 | Debe | En celular, la ficha del inmueble y las demás tarjetas del mapa (`.mx-sheet`, `.mx-pcard`, `.mx-tourcap`, `.mx-help`, `.mx-plan`) se muestran como hoja inferior o a pantalla completa, con un cierre visible, y nunca son más anchas que la pantalla. |
| RF-21 | Debe | Se conservan los gestos actuales (un dedo desplaza, pellizcar acerca o aleja, dos dedos giran, tocar selecciona) y los botones de la barra de navegación. |
| RF-22 | Debe | Toda información que hoy aparece al pasar el cursor por inmuebles, personas o botones del mapa se puede obtener con un toque. Se acepta que el toque abra la ficha que ya contiene esa información. |
| RF-23 | Debería | En pantallas táctiles hay un botón de ayuda visible que explica los gestos. Hoy la ayuda solo se abre con la tecla `?`. |
| RF-24 | Debería | Los marcadores de inmuebles y personas y la insignia de la sala de espera tienen un área de toque de al menos 44 × 44 px, sin cambiar su tamaño visual. |
| RF-25 | Debe | Al girar el dispositivo, la escena y los paneles se reorganizan sin recargar la página y sin deformar la imagen. |

### 3.7 Requerimientos no funcionales

| Id | Prioridad | Requerimiento |
|---|---|---|
| RNF-01 | Debe | **Sin regresión en escritorio.** Desde 1280 px, la apariencia de los 15 módulos y del mapa es idéntica a la actual. La única excepción es la corrección de RF-16. |
| RNF-02 | Debe | **Sin desplazamiento horizontal de la página** entre 360 y 1920 px, en todos los módulos y en el mapa. Se permite el desplazamiento interno de tablas y kanbans. |
| RNF-03 | Debe | **Áreas táctiles** de al menos 44 × 44 px en los controles principales de celular y tablet (recomendación de Apple). Ningún control táctil queda por debajo de 24 × 24 px (WCAG 2.2, criterio 2.5.8). |
| RNF-04 | Debe | **Perfil de rendimiento del mapa en celular y tablet.** Densidad de píxeles de 1,5 como máximo, sombras más livianas (mapa de 2048 px o sombras simples) y reportaje fotográfico diferido o a menor resolución. Metas propuestas, a validar en D-05: al menos 30 cuadros por segundo en el celular y la tablet de referencia, y mapa interactivo en 10 s o menos con red 4G y caché vacía. |
| RNF-05 | Debe | **Calidad del mapa en escritorio sin cambios:** densidad de hasta 2 y sombras de 4096 px. |
| RNF-06 | Debe | **Navegadores:** Safari en iOS y iPadOS 16 o posterior; Chrome en Android, últimas dos versiones; Chrome, Edge, Firefox y Safari de escritorio, versiones actuales. |
| RNF-07 | Debe | **Orientación:** todo funciona en vertical y en horizontal. |
| RNF-08 | Debería | **Zonas seguras:** se agrega `viewport-fit=cover` y se usa `env(safe-area-inset-*)`, para que la barra superior y los controles inferiores no queden bajo la muesca ni la barra de inicio. |
| RNF-09 | Debe | **Alto de pantalla:** los altos calculados sobre la pantalla usan `dvh` en lugar de `100vh`. |
| RNF-10 | Debe | **Zoom permitido:** no se agrega `user-scalable=no` ni `maximum-scale`. |
| RNF-11 | Debe | **Reglas del proyecto.** Todo sigue en un solo `index.html`, sin build. El CSS nuevo va en los bloques `<style>` existentes, con los tokens de diseño y los prefijos de clase de cada módulo. En el mapa 3D solo se hacen cambios puntuales al código minificado; se prefieren reglas CSS sobre `.mx-*` y scripts clásicos fuera del módulo. No se escribe `</body>` literal dentro de JavaScript. Todo texto nuevo lleva su entrada en `i18n/diccionario.js`, en inglés y en español latinoamericano. |
| RNF-12 | Debería | **Detección por capacidad:** los comportamientos táctiles se activan con `(hover: none)` y `(pointer: coarse)`, no solo según el ancho. |

### 3.8 Criterios de aceptación

| Id | Verifica | Criterio |
|---|---|---|
| CA-01 | RNF-02 | En 360 × 800 y 390 × 844, ningún módulo ni el mapa desplaza la página hacia los lados: el ancho desplazable de la página y de `#bo-content` es igual a su ancho visible. |
| CA-02 | RF-01, RF-02 | En 360 px, todos los controles de la barra superior están visibles o accesibles desde su menú, y responden al toque. |
| CA-03 | RF-04, RF-05 | En 360 px, el contenido del back-office ocupa al menos 320 px de ancho. |
| CA-04 | RF-17 | Al abrir el mapa en 390 × 844, al menos el 70 % del área bajo la barra superior muestra la escena sin paneles encima. |
| CA-05 | RF-20, RF-22 | En celular, tocar un marcador de inmueble abre su ficha, que cabe en la pantalla y se cierra con un toque. |
| CA-06 | RF-21 | En un iPhone y un Android reales, un dedo desplaza, pellizcar acerca y aleja, dos dedos giran y los botones de navegación funcionan. |
| CA-07 | RF-10 | En iOS Safari y Chrome Android, se puede mover una oferta y una intervención a otra columna con el dedo. |
| CA-08 | RF-11 | En celular, se puede crear una visita y un evento de agenda sin doble clic. |
| CA-09 | RF-14 | En un iPhone, enfocar cualquier campo de formulario no hace zoom en la página. |
| CA-10 | RNF-01 | Las capturas en 1366 × 768, 1440 × 900 y 1920 × 1080 de los 15 módulos y del mapa coinciden con las capturas tomadas antes del cambio, salvo Intervenciones. |
| CA-11 | RF-16 | En 1440 × 900, el tablero de Intervenciones aparece debajo de su barra de herramientas, sin tapar los indicadores y sin desplazamiento horizontal. |
| CA-12 | RF-25 | Al girar una tablet con el mapa abierto, la escena y los paneles se reajustan sin recargar la página. |
| CA-13 | RNF-04 | El mapa cumple las metas de rendimiento acordadas en los dispositivos de referencia. |
| CA-14 | RNF-11 | Con `?lang=en` y `?lang=es`, recorrer las pantallas modificadas y ejecutar `I18N.faltantes()` no muestra textos nuevos de la interfaz sin traducir. |

### 3.9 Plan de verificación

1. **Antes de empezar,** tomar capturas de referencia de los 15 módulos y del mapa en 1366 × 768, 1440 × 900 y 1920 × 1080. Sirven para CA-10.
2. **Durante el desarrollo,** usar la emulación de dispositivos del navegador en estos anchos: 360, 375, 390, 412, 768, 820, 1024, 1180, 1280, 1366, 1440 y 1920 px, en vertical y en horizontal.
3. **En dispositivos reales:** al menos un iPhone, un Android de gama media y un iPad. Son obligatorios para gestos, arrastre táctil, zoom de campos y rendimiento (CA-06, CA-07, CA-09 y CA-13), porque la emulación no los reproduce con fidelidad.
4. **En los tres idiomas,** porque el inglés y el español cambian el largo de los textos y pueden provocar desbordes que no aparecen en francés.

### 3.10 Riesgos y supuestos

| Id | Riesgo o supuesto | Mitigación |
|---|---|---|
| R-01 | El mapa 3D es código minificado sin fuente. Cambiar su comportamiento (cursor, gestos, rendimiento) es costoso y frágil. | Resolver la interfaz con CSS sobre `.mx-*`. Agregar los botones nuevos con scripts clásicos fuera del módulo. Limitar los parches del código minificado a valores puntuales (densidad de píxeles, tamaño de sombras, momento del reportaje fotográfico) y documentarlos. |
| R-02 | Memoria gráfica en celulares: un mapa de sombras de 4096 px, densidad 2 y la generación de fotos pueden hacer que el navegador pierda el contexto WebGL o recargue la pestaña en equipos modestos. No se observó en las pruebas, pero es un riesgo conocido de este tipo de escenas. | Perfil reducido de RNF-04 y prueba en un celular de gama media. |
| R-03 | Arrastrar y soltar HTML5 se comporta distinto según el navegador táctil. | Alternativa «Mover a…» (RF-10). |
| R-04 | Las reglas CSS nuevas pueden afectar al escritorio por accidente. | Escribir las reglas nuevas solo dentro de consultas para anchos menores de 1280 px o para dispositivos táctiles, y comparar capturas (CA-10). |
| R-05 | El esfuerzo no es parejo: Inmuebles, Matching, Visitas, Administración, Facturación y Documentos tienen las disposiciones más complejas. | Organizar el trabajo por módulo y empezar por el armazón (RF-01 a RF-04), que beneficia a todos. |
| S-01 | La aplicación sigue siendo una demostración sin servidor. Cada dispositivo tiene sus propios datos, así que un cambio hecho en el celular no aparece en la computadora. | Avisarlo en las presentaciones. |
| S-02 | La aplicación sigue necesitando internet para cargar Three.js y las tipografías. | Ninguna dentro de este alcance. |

### 3.11 Decisiones pendientes

| Id | Decisión | Opciones | Recomendación |
|---|---|---|---|
| D-01 | Cómo implementar «móvil primero» | (a) Diseñar cada pantalla empezando por el celular, pero implementarla como una capa de reglas para anchos menores de 1280 px, sin tocar las reglas de escritorio. (b) Reescribir el CSS con base móvil y reglas `min-width` hacia escritorio. | **(a).** Cumple «sin romper el diseño original» con mucho menos riesgo. La opción (b) obliga a reescribir unas 1.500 líneas de CSS que hoy funcionan en escritorio. |
| D-02 | Puntos de corte definitivos | Los de la sección 3.5 u otros. | Los de la sección 3.5. |
| D-03 | Menú del back-office entre 1024 y 1279 px | Fijo como hoy, o plegado a solo íconos. | Plegado a íconos en tablet horizontal; fijo desde 1280 px. |
| D-04 | Alcance del back-office en celular | Todo editable, o prioridad a la consulta (por ejemplo, el presupuesto CFC solo de lectura). | Todo accesible. Las tablas complejas pueden desplazarse dentro de su contenedor. |
| D-05 | Calidad del mapa y metas de rendimiento | Aceptar menos calidad visual (sombras, nitidez) a cambio de fluidez; elegir los dispositivos de referencia. | Aceptar sombras más simples en celular y fijar un iPhone, un Android de gama media y un iPad concretos. |
| D-06 | Defecto de Intervenciones | Corregirlo dentro de REQ-01 o por separado. | Dentro de REQ-01: la solicitud exige que el escritorio se vea bien y la corrección es de una línea. |

---

## 4. Implementación

Estado al 23 de diciembre de 2026. Los cambios están en `index.html` e `i18n/diccionario.js`, todavía sin commit.

### 4.1 Decisiones aplicadas

Se aplicaron las recomendaciones de la sección 3.11:

- **D-01:** opción (a), una capa aparte.
- **D-02:** los puntos de corte de la sección 3.5.
- **D-03:** menú de íconos entre 1024 y 1279 px.
- **D-04:** todo el back-office accesible en celular.
- **D-05:** sombras más simples en pantallas táctiles.
- **D-06:** la corrección de Intervenciones va dentro de REQ-01.

### 4.2 Qué se construyó

**Organización del código**

- Al final de cada uno de los seis bloques `<style>` hay una sección `ADAPTATIF (REQ-01)`. Sus reglas solo actúan por debajo de 1280 px o en pantallas táctiles.
- Hay un script nuevo después de `APP.boot()`, con la cabecera `VAUCLAIR — adaptatif : téléphone et tablette (REQ-01)`.
- Las clases nuevas llevan el prefijo `.ad-`.
- `CLAUDE.md` documenta esta organización en «Diseño adaptable».

**Armazón**

- Se agregó `viewport-fit=cover` y se usan zonas seguras.
- La barra superior se compacta por tramos. En celular, el selector de modo queda solo con íconos de 44 px.
- La búsqueda se abre desde un ícono y ocupa todo el ancho.
- En celular, el selector de idioma pasa al menú de usuario.
- En celular, los modales se muestran como hoja inferior con alto en `dvh`.
- En pantallas táctiles, los campos usan letra de 16 px. Los filtros de ancho fijo se ajustan a su texto para no recortarlo.

**Back-office**

- Entre 1024 y 1279 px, el menú queda como columna de íconos de 68 px. El botón de menú lo despliega con sus nombres.
- Por debajo de 1024 px, el menú es un cajón. Se cierra al elegir un módulo, con Escape o al cambiar de modo.
- Las cuadrículas pasan a dos columnas y, en celular, a una. Los KPI se muestran en dos columnas.
- Las tablas y los kanbans se desplazan dentro de su contenedor. En celular, cada columna de kanban mide 86 % del ancho y el desplazamiento avanza columna por columna.
- Los calendarios de Visitas y de Agenda y equipo muestran un día por pantalla y se abren en el día de hoy.
- Los kanbans de Ofertas y ventas y de Intervenciones tienen el selector «Mover a…» en pantallas táctiles. Usa el mismo flujo que el arrastre: por ejemplo, pasar una oferta a «En negociación» abre la contraoferta.
- Las acciones de fila de Documentos están siempre visibles en pantallas táctiles.
- Se agregaron ajustes de una columna en cada módulo.

**Mapa vivo**

- Por debajo de 1024 px, la lista de lugares y el panel «hoy» empiezan plegados y se abren con botones; al abrir uno se cierra el otro.
- En celular, la velocidad y la luz pasan a un menú.
- La línea de tiempo y la barra de navegación ya no se superponen en ningún tamaño.
- En celular, la ficha del inmueble es una hoja inferior. En tablet, mientras la ficha está abierta, se ocultan la barra del reloj y, en horizontal, la barra de navegación.
- Hay un botón «?» con la ayuda de gestos. Esa ayuda también explica los botones que en escritorio se describen al pasar el cursor.
- En pantallas táctiles, los marcadores tienen zonas de toque más grandes y no se muestra la información al pasar el cursor.
- **Perfil liviano** `APP.lite`, activo en pantallas táctiles:
  - densidad de píxeles de 1,5 como máximo;
  - sombras PCF con un mapa de 2048 px;
  - fotos de los inmuebles en 640 × 413.
  - El escritorio conserva densidad 2, sombras suaves de 4096 px y fotos de 960 × 620.

**Corrección de Intervenciones (RF-16).** El módulo ahora busca su contenedor con `div[data-v]`.

**Textos nuevos.** Tienen entrada en inglés y en español en el diccionario.

### 4.3 Verificación automática

Se usó Chromium con Playwright, en el mismo equipo del anexo A.

- **Celular** emulado con entrada táctil: 360 × 800 y 390 × 844.
- **Tablet:** 768 × 1024, 820 × 1180, 1024 × 768 y 1180 × 820.
- **Escritorio:** se comparó contra el commit `fd92ac5` servido en paralelo.

| Criterio | Resultado | Cómo se midió |
|---|---|---|
| CA-01, RNF-02 | Cumple | En los 6 tamaños de celular y tablet, ni la página ni `#bo-content` se desplazan hacia los lados. Se revisaron los 15 módulos y, en cada uno, la ficha del primer registro con todas sus pestañas. |
| CA-02, RF-01 a RF-03 | Cumple | En 360 px ningún control de la barra superior queda fuera de la pantalla. La búsqueda pasa de 38 a 370 px y sus resultados quedan dentro de la pantalla. El idioma se elige desde el menú de usuario. |
| CA-03 | Cumple | En 360 px, el contenido mide 322 px de ancho. |
| CA-04, RF-17 | Cumple | En 390 × 844, el 82 % del área bajo la barra superior muestra la escena al entrar al mapa. Se midió con una rejilla de puntos cada 10 px. |
| CA-05, RF-20, RF-22 | Cumple | Tocar el marcador de Villa Horizon abre la ficha como hoja inferior de 390 px de ancho. La ficha se cierra. Lo mismo funciona desde la lista de lugares. |
| CA-08, RF-11 | Cumple | «Nueva cita» y «Programar una visita» abren su formulario con un toque. Se muestra a pantalla completa, con encabezado y botones visibles. |
| CA-10, RNF-01 | Cumple | En 1280, 1366, 1440 y 1920 px, se comparó la posición, el tamaño y la visibilidad de cada elemento de la barra superior, el menú, el contenido y la interfaz del mapa. El mapa y 14 módulos son idénticos. Solo cambia Intervenciones, por RF-16. En escritorio no se ve ningún elemento `.ad-*`. |
| CA-11, RF-16 | Cumple | En 1440 × 900, el tablero de Intervenciones queda debajo de su barra de herramientas. |
| CA-12, RF-25 | Cumple en emulación | Al girar de 390 × 844 a 844 × 390 y volver, el lienzo se redimensiona sin recargar y los paneles no se superponen. |
| CA-14, RNF-11 | Cumple | Todos los textos nuevos tienen traducción en inglés y en español. `I18N.faltantes()` no muestra ninguno. |
| RF-10 | Cumple en emulación | «Mover a…» movió una intervención de «Abierto» a «Programado» y el cambio quedó en los datos. En Ofertas y ventas abre las mismas confirmaciones que el arrastre. |
| RF-15 | Cumple | Las flechas y el cierre del visor de fotos miden 44 × 44 px. |
| Mapa en tablet | Cumple | Con la lista, el panel «hoy» y la ficha abiertos, ningún panel se superpone a otro. |
| Errores de JavaScript | Ninguno | Durante todas las pruebas. |

### 4.4 Cumplimiento parcial

- **RNF-03, áreas táctiles.** Llegan a 44 px:
  - los botones de modo en celular;
  - los botones del mapa;
  - el visor de fotos;
  - el menú lateral.

  Quedan en 40 px, por encima del mínimo WCAG de 24 px pero por debajo de los 44 px de Apple:
  - los botones de la barra superior;
  - los botones `.btn`;
  - la barra de navegación del mapa.

  Subirlos a 44 px agranda bastante la interfaz en celular. Conviene decidirlo al probar en dispositivos reales.
- **RF-18.** En celular, la barra del reloj muestra la hora y el botón de pausa, pero no la fecha corta. La fecha se ocultó para que la barra quepa en 360 px.
- **RF-08, opción «Debería».** La primera columna de las tablas no queda fija durante el desplazamiento.
- **RNF-04 y CA-13, rendimiento del mapa.** Medición en celular 390 × 844 con densidad 3, en la misma sesión para las dos versiones:

  | Versión | Arranque | Cuadros por segundo | Densidad interna |
  |---|---:|---:|---:|
  | Original (`fd92ac5`) | 30,7 s | 7 | 2 |
  | Con REQ-01 | 31,2 s | 8 | 1,5 |

  En este equipo, el perfil liviano casi no cambia el resultado. El arranque y los cuadros por segundo parecen depender del procesador más que de la cantidad de píxeles. Las metas de RNF-04 (30 cuadros por segundo y 10 s de arranque) no se cumplen en emulación. Hay que medir en los dispositivos de referencia de D-05 antes de cerrar CA-13.

### 4.5 Pendiente de prueba en dispositivos reales

Estos criterios no se pueden cerrar con emulación:

| Criterio | Qué probar |
|---|---|
| CA-06, RF-21 | En un iPhone y un Android: un dedo desplaza, pellizcar acerca y aleja, dos dedos giran y los botones de navegación funcionan. |
| CA-07, RF-10 | En iOS Safari y Chrome Android: mover una oferta y una intervención con el dedo, arrastrando y con «Mover a…». |
| CA-09, RF-14 | En un iPhone: enfocar campos de formularios, buscadores y filtros no hace zoom en la página. |
| CA-13, RNF-04 | Arranque y cuadros por segundo en el iPhone, el Android de gama media y el iPad de referencia. |
| RNF-08 | Con muesca y barra de inicio, la barra superior, la línea de tiempo y la hoja inferior quedan dentro de la zona segura. |

### 4.6 Hallazgos fuera del alcance

Estos problemas ya existían en el original y no se corrigieron, para no cambiar el escritorio:

- **El mapa 3D bloqueaba la página al arrancar, aunque se abriera el back-office.** En celular, al abrir `#bo/dashboard`, el mapa tardaba entre 15 y 31 s en estar listo y la página dejaba de responder en tramos de hasta 7 s. Con Three.js bloqueado no había ningún bloqueo, así que la causa era el mapa.

  **Resuelto después de REQ-01.** El mapa se construye la primera vez que se entra al modo mapa. Al abrir directamente el back-office en celular, la página está lista en 1,3 s y el bloqueo más largo es de 0,02 s. Si la página abre sin hash o en `#map`, el comportamiento no cambia.

  Detalles:
  - Los enlaces «En el mapa» y la búsqueda global funcionan aunque el mapa no esté construido: cambian al mapa y centran el destino al terminar la carga.
  - Las fotos 3D de los inmuebles se guardan en IndexedDB. Así, el back-office muestra las de la última visita al mapa.
  - La primera vez que se abre la aplicación directamente en el back-office, las fotos son ilustraciones hasta que se entra al mapa.

- **Los documentos se imprimían sin estilos y sin traducir.** Las facturas, los contratos de alquiler y los demás documentos salían sin los estilos de la aplicación. En inglés o español salían además en francés.

  **Resuelto después de REQ-01.** La página de impresión recibe los estilos de la aplicación sin las reglas adaptables, que son para pantalla. Así, un contrato impreso desde el celular sale igual que desde el escritorio. El documento se traduce al idioma activo y se imprime cuando las fuentes ya cargaron.

- **Promoción › Venta en 1280 px.** La fila de etiquetas y el botón «Ofertas y ventas» se desbordan 30 px. Por debajo de 1280 px la capa adaptable ya la parte en dos líneas.
- **Barra de desplazamiento vertical en las pestañas.** Las pestañas (`.tabs`) miden 1 px más que su contenedor. En Windows y Linux se ve una barra de desplazamiento vertical a su derecha, en 8 módulos.

---

## Anexo A. Método de medición

- **Fecha y versión:** 23 de diciembre de 2026, commit `fd92ac5`, interfaz en español (`?lang=es`).
- **Entorno:** aplicación servida desde un servidor local y abierta en Chromium controlado con Playwright.
- **GPU del equipo de prueba:** Intel Iris Graphics 540 (ANGLE sobre OpenGL), es decir, renderizado por hardware.
- **Celular:** emulado con el ancho y la densidad de píxeles indicados y entrada táctil. En la última fila de la tabla de rendimiento, la CPU se ralentizó 4 veces para acercarse a un celular de gama media.
- **Desplazamiento horizontal:** diferencia entre el ancho desplazable y el ancho visible de `#bo-content`, medida en cada módulo después de abrirlo.
- **Arranque:** tiempo desde la navegación hasta que desaparece la pantalla de carga del mapa. Incluye la descarga de Three.js desde jsDelivr.
- **Cuadros por segundo:** cuadros dibujados durante 3 s, unos segundos después del arranque.
- **Repeticiones:** una corrida por escenario. Los valores son orientativos y sirven para comparar escenarios entre sí, no como medición definitiva.
