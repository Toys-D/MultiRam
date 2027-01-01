# MultiRam History

[![Latest release](https://img.shields.io/github/v/release/Toys-D/MultiRam?label=release)](https://github.com/Toys-D/MultiRam/releases/latest)
![macOS 14+](https://img.shields.io/badge/macOS-14%2B-informational)
![Intel and Apple Silicon](https://img.shields.io/badge/Intel%20%26%20Apple%20Silicon-universal-informational)
[![Downloads](https://img.shields.io/github/downloads/Toys-D/MultiRam/total?color=informational)](https://github.com/Toys-D/MultiRam/releases)
[![License: freeware](https://img.shields.io/badge/license-freeware-green)](LICENSE)
[![Languages: 9](https://img.shields.io/badge/languages-9-informational)](#idiomas-disponibles)

[English](README.md) · [Русский](README.md#по-русски) · **Español** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt-BR.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md) · [Українська](README.uk.md)

Un gestor del historial del portapapeles para macOS. MultiRam guarda los textos, las imágenes y los archivos que copias, encuentra cualquiera de ellos en un segundo y lo vuelve a pegar donde estás trabajando.

**[Descargar MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg)** · macOS 14 o posterior · Intel y Apple Silicon · 9 idiomas · gratis · **[Guía del usuario](docs/es/HELP.md)**

<img src="images/es/banner.jpg" alt="MultiRam History: tu historial del portapapeles, siempre a mano">

<img src="images/en/popup.jpg" alt="La ventana del historial: los elementos anclados arriba; debajo, texto, enlaces, archivos e imágenes">

| | |
|:---:|:---:|
| <img src="images/en/images.jpg" alt="El filtro Imágenes muestra solo imágenes"> | <img src="images/en/preview.jpg" alt="El panel lateral muestra una imagen completa, con botones para abrirla en otras apps"> |
| **Filtros:** solo texto, solo imágenes o solo archivos | **Vista previa:** Espacio o ⌘Y muestra el elemento completo |
| <img src="images/en/note.jpg" alt="Una nota escrita debajo de una lista de tareas en el panel lateral"> | <img src="images/en/note-popover.jpg" alt="La ⓘ de una fila muestra la nota en una pequeña ventana emergente"> |
| **Notas:** escribe unas palabras sobre cualquier elemento | **ⓘ** muestra la nota sin abrir el panel |
| <img src="images/en/ocr.jpg" alt="El texto reconocido en una imagen se copia y aparece como un elemento nuevo"> | <img src="images/en/merge.jpg" alt="Tres elementos seleccionados, numerados en el orden en que se pegarán"> |
| **Texto de una imagen:** un clic, sin internet | **Pegar varios como uno:** Mayúsculas-clic, ⌘-clic o Mayúsculas+↑/↓ |

## Siempre a mano

Pulsa **Opción + V** y el historial se abre justo junto al cursor. Escribe para buscar, pulsa **Retorno** para pegar el elemento en la app en la que estabas trabajando o pulsa **Espacio** para verlo completo. En un campo de contraseña, donde macOS bloquea los atajos que solo usan Opción, **Control + Opción + V** lo abre igualmente.

¿Es la primera vez? La **[guía del usuario](docs/es/HELP.md)** lo explica todo paso a paso, con imágenes.

## Novedades de la 1.9.14

- **Se acabaron los saltos de memoria al copiar.** Cada vez que copiabas un texto, abrías el historial o escribías en la búsqueda, MultiRam ocupaba entre 250 y 280 MB de más durante uno o dos segundos. Ahora son entre 2 y 20 MB (medido en un Mac con M1 y macOS 27). En macOS 26 esta parte funciona como antes.
- **Una copia repetida ya no se queda en la memoria.** Antes, todo lo que volvías a copiar o pegabas desde el historial se quedaba en la memoria hasta salir de MultiRam. Una imagen que copias de nuevo ya no se vuelve a leer en busca de texto; una imagen nueva sigue ocupando unos 200 MB durante un instante, mientras MultiRam lee el texto que contiene.

En la 1.9.13:

- **La ventana de ajustes ya no se corta por la izquierda.** En una ventana estrecha, **Ajustes ▸ Exclusiones** en ruso empujaba la lista de secciones fuera de la ventana. Ahora caben todas las secciones.

En la 1.9.12:

- **MultiRam ocupa menos memoria.** Con un historial de 56 elementos: unos 40 MB en vez de 90 MB. La memoria liberada vuelve a macOS, los modelos de reconocimiento de texto se cargan solo cuando pulsas el botón de texto y la ventana de ajustes se descarga al cerrarla.
- **Ahorrar memoria.** Un nuevo interruptor en **Ajustes ▸ Almacenamiento** deja las imágenes y los textos solo en el disco y los lee cuando hacen falta. Ayuda sobre todo con un historial de cientos de elementos. Está desactivado de forma predeterminada.

En la 1.9.11:

- **Actualizar desde la barra de menús.** Haz clic en el icono de MultiRam de la barra de menús y elige **Buscar actualizaciones…**. Si hay una versión nueva, una ventana ofrece **Actualizar**; si no, te dice que tienes la última versión.
- **Se acabó la larga espera al reconocer texto.** macOS a veces borra el modelo de reconocimiento de texto ya preparado. Ahora MultiRam guarda una copia de reserva (unos 200 KB) y la restaura al instante, en vez de mostrar un reloj de arena durante medio minuto.

En la 1.9.10:

- **El botón de texto se recupera solo.** Mientras MultiRam está abierto, macOS a veces borra de la caché el modelo de reconocimiento de texto ya preparado. Entonces el botón respondía que no había texto en ninguna imagen hasta reiniciar MultiRam. Ahora MultiRam vuelve a cargar el modelo y lee el texto: el botón muestra un reloj de arena durante un minuto como mucho y después el reconocimiento vuelve a ser instantáneo.

En la 1.9.8 y la 1.9.9:

La 1.9.9 no cambia nada visible: es la primera versión que la 1.9.8 instala desde la app.

- **Las actualizaciones se instalan desde la app.** La nueva sección **Actualizaciones** de Ajustes muestra la versión instalada y cuándo comprobó MultiRam por última vez si hay una nueva. Cuando sale una versión nueva, **Actualizar** la descarga, la comprueba y la pone en su sitio, y MultiRam se reinicia ya con la nueva versión. El historial, las notas, los ajustes y el permiso para pegar se conservan.
- **Instalación automática.** Con **Instalar actualizaciones automáticamente** activado (lo está por defecto), MultiRam instala él solo la nueva versión después de la comprobación diaria, pero solo mientras la ventana del historial está cerrada, así que nunca se reinicia mientras lo estás usando.
- **Se comprueba antes de instalarse.** MultiRam descarga de GitHub el archivo de la versión y su suma de comprobación SHA-256, y las compara. Después, un pequeño asistente integrado instala la nueva app solo si está firmada con el mismo certificado, tiene el mismo identificador y un número de compilación mayor, y sustituye únicamente el MultiRam.app del que forma parte.
- **La 1.9.8 es la última que se instala a mano.** Las versiones 1.9.7 y anteriores no pueden actualizarse solas, así que descarga [MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg) una vez más. A partir de la 1.9.8, las versiones nuevas llegan desde la app.

En la 1.9.7:

- **Traducciones revisadas.** Las ocho traducciones se revisaron frente al texto en inglés: se corrigieron erratas, significados erróneos y términos mezclados, y los nombres siguen los de macOS en cada idioma.

En la 1.9.6:

- **La flecha ▸ en todas las filas.** Ahora todos los elementos del historial tienen la flecha que abre el panel lateral, así que incluso a un elemento corto de una sola línea se le puede añadir una nota con un clic.

La versión 1.9.5 trajo las notas:

- **Notas en los elementos.** En la parte inferior del panel lateral, cada elemento tiene un campo **Nota…**. Escribe por qué lo guardaste, de dónde salió o qué hacer con él. La nota se guarda sola; **Retorno** o **Esc** la terminan y **⇧Retorno** empieza una línea nueva.
- **ⓘ en la fila.** Un elemento con nota muestra **ⓘ** junto al botón de anclar. Haz clic en ella o deja el puntero encima y la nota aparece en una pequeña ventana emergente; el panel lateral sigue cerrado.
- **La búsqueda también encuentra las notas** (en todos los modos menos el aproximado). La nota nunca se pega con el elemento, se mantiene si vuelves a copiar el mismo texto y desaparece con el elemento.
- **Una vista previa más estable.** Cuando el panel lateral sigue a las flechas, la ventana conserva su anchura, así que la cabecera y los filtros no se mueven.

Antes, en la 1.9.x:

- **La vista previa sigue a la selección.** Con el panel lateral abierto, ↑/↓, Inicio/Fin y Mayúsculas+flechas muestran cada elemento al llegar a él; una búsqueda lo lleva a la primera coincidencia. Pasar el ratón por otras filas no lo cambia, así que puedes llegar al panel sin problemas.
- **La ventana ya no salta.** Un filtro ya no encoge ni estira la ventana mientras está abierta. Un filtro sin nada lo indica: *Aún no hay archivos en el historial* (y lo mismo para el texto y las imágenes).
- **Un reloj de arena la primera vez.** Durante hasta un minuto después de abrir la app, macOS todavía está cargando los modelos de reconocimiento de texto. El botón de texto muestra entonces un reloj de arena con un aviso y pasa al reconocimiento él solo en cuanto los modelos están listos.
- **Texto de imágenes estrechas.** Una sola línea copiada como imagen (de un terminal, por ejemplo, de 1200 × 62 píxeles) se amplía antes del reconocimiento, así que las letras pequeñas, también las cirílicas, salen bien.
- **Ayuda dentro de la app:** Ajustes ▸ Ayuda, o el icono de la barra de menús ▸ Ayuda (⌘?).

Todas las versiones y los cambios: [Releases](https://github.com/Toys-D/MultiRam/releases).

## Qué hace

- **Recuerda todo lo que copias:** texto, código, enlaces, imágenes y archivos, hasta el número de elementos que elijas. En Ajustes ▸ Almacenamiento eliges cuáles de ellos guardar y durante cuánto tiempo.
- **Pega por ti.** Elige un elemento y aparece en la app en la que estabas trabajando; si quieres, sin formato.
- **Búsqueda** en el texto completo de cada elemento y en su nota, sin distinguir mayúsculas de minúsculas; en ruso, «ё» y «е» cuentan como una sola letra. Cuatro modos de búsqueda: exacta, aproximada, con expresiones regulares y mixta; las coincidencias se resaltan.
- **Filtros** encima de la lista: Todo, Texto, Imágenes, Archivos. También se aplican a los elementos anclados y vuelven a Todo al cerrar la ventana.
- **Vista previa.** Espacio o ⌘Y abre el elemento en un panel lateral: el texto completo o la imagen a su tamaño real. El panel sigue a las flechas.
- **Notas.** Un campo debajo de la vista previa guarda tu nota sobre el elemento; **ⓘ** en la fila la muestra en una ventana emergente.
- **Abre imágenes en otras apps.** Debajo de la imagen, en el panel lateral, hay botones para los editores que haya en tu Mac: Vista Previa, Photoshop, Illustrator y otros, además de **Más**, con todas las apps adecuadas y Mostrar en el Finder.
- **Copia el texto de las imágenes.** El botón de texto junto al de anclar, en la fila de una imagen, reconoce el texto que contiene y lo copia. El reconocimiento se hace en tu Mac, sin internet, y detecta el idioma solo.
- **Anclas.** Ancla lo que pegas a menudo: las filas ancladas se quedan arriba, con un ligero tono del color que elijas. Cada elemento anclado tiene una letra: ⌘ + esa letra en la ventana del historial lo pega. La letra, el título y el texto se cambian en Ajustes ▸ Anclas.
- **Pega varios elementos como uno.** Selecciónalos con Mayúsculas-clic, ⌘-clic o Mayúsculas+↑/↓ (los números indican el orden) y pulsa Retorno: su texto se pega como un solo bloque, un elemento por línea.
- **Se ordena solo.** Los elementos de más de un día, una semana, un mes, tres meses o un año pueden eliminarse automáticamente; los anclados se quedan. El historial también puede borrarse al salir de MultiRam.
- **Exclusiones.** Ignora las apps, los tipos de datos o el texto que coincida con un patrón que elijas. ⌥-clic en el icono de la barra de menús pausa el registro; ⌥⇧-clic omite solo la siguiente copia.
- **Funciona en los campos de contraseña.** Allí macOS bloquea los atajos que solo usan Opción, así que el historial se abre con Control + Opción + V. Un aviso bajo el icono de la barra de menús indica qué app activó la entrada segura.
- **Se abre donde quieras:** junto al cursor, junto al icono de la barra de menús, en el centro de la ventana o de la pantalla, o donde lo dejaste. La ventana siempre se queda dentro de la pantalla.
- **A tu manera.** Orden por última copia, primera copia o número de copias; elementos anclados arriba o abajo; la última copia junto al icono de la barra de menús; iconos de las apps; tabulaciones, saltos de línea y espacios como símbolos; abrir al iniciar sesión.
- **Se actualiza solo.** Una vez al día, MultiRam consulta en GitHub cuál es la última versión. **Actualizar** en Ajustes ▸ Actualizaciones la instala y reinicia MultiRam, o MultiRam lo hace él solo mientras la ventana del historial está cerrada. Tu historial nunca sale de tu Mac.
- **Ayuda dentro de la app.** Ajustes ▸ Ayuda explica, en nueve temas breves, cómo abrir el historial, pegar, buscar y ver elementos, sacar el texto de una imagen, anclar elementos, pegar varios a la vez, pausar el registro y actualizar MultiRam.
- **En tu idioma:** inglés, español, francés, alemán, portugués, chino (simplificado y tradicional), ruso y ucraniano.

## Idiomas disponibles

MultiRam y esta página están traducidos por completo a nueve idiomas:

| Idioma | En español | Guía del usuario |
|---|---|---|
| [English](README.md) | Inglés | [Guide](docs/en/HELP.md) |
| Español | Español | [Guía](docs/es/HELP.md) |
| [Français](README.fr.md) | Francés | [Guide](docs/fr/HELP.md) |
| [Deutsch](README.de.md) | Alemán | [Anleitung](docs/de/HELP.md) |
| [Português (Brasil)](README.pt-BR.md) | Portugués (Brasil) | [Guia](docs/pt-BR/HELP.md) |
| [简体中文](README.zh-Hans.md) | Chino (simplificado) | [使用指南](docs/zh-Hans/HELP.md) |
| [繁體中文](README.zh-Hant.md) | Chino (tradicional) | [使用指南](docs/zh-Hant/HELP.md) |
| [Русский](README.md#по-русски) | Ruso | [Справка](docs/ru/HELP.md) |
| [Українська](README.uk.md) | Ucraniano | [Довідка](docs/uk/HELP.md) |

Usa el idioma de macOS o el que elijas en **Ajustes ▸ General ▸ Idioma**. Si tu Mac usa un idioma que no está en la lista, MultiRam aparece en inglés.

## Instalación

1. Descarga [MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg), ábrelo y arrastra **MultiRam** a Aplicaciones.
2. Abre MultiRam. La primera vez, macOS te pide permiso (lo explico más abajo). El icono aparece en la barra de menús.
3. Para que MultiRam pueda pegar por ti, actívalo en **Ajustes del Sistema ▸ Privacidad y seguridad ▸ Control de dispositivos y acceso a datos** (en macOS 14–26: **Accesibilidad**). MultiRam se reinicia solo en cuanto el acceso está activado.

### Por qué macOS pide permiso la primera vez

Mis apps no están en la Mac App Store y no pago la cuota anual de desarrollador de Apple (99 USD), así que Apple no las notariza. macOS bloquea cualquier app así la primera vez que se abre; eso no dice nada malo de la app en sí. Permítela una vez y, a partir de entonces, se abrirá como cualquier otra.

**macOS 15 y posterior:**

1. Haz doble clic en **MultiRam** en Aplicaciones. macOS dice que no puede verificar la app: pulsa **Aceptar**, no «Trasladar a la Papelera».
2. Abre **Ajustes del Sistema ▸ Privacidad y seguridad**.
3. Desplázate hasta **Seguridad**. Junto al mensaje de que MultiRam se ha bloqueado, pulsa **Abrir igualmente** (el botón sigue ahí durante una hora, más o menos, después del intento).
4. Confirma con tu contraseña o Touch ID y vuelve a pulsar **Abrir igualmente**.

macOS recuerda la elección. Las actualizaciones se firman de la misma manera, así que conservan tanto esta elección como el permiso para pegar.

**O en Terminal**, en cualquier versión: `xattr -dr com.apple.quarantine "/Applications/MultiRam.app"` quita la marca de «descargado de internet» y MultiRam se abre sin el aviso.

### Actualizar

Abre **Ajustes ▸ Actualizaciones** y pulsa **Actualizar**, o deja activado **Instalar actualizaciones automáticamente** y MultiRam se actualizará solo mientras la ventana del historial está cerrada. Si una actualización no se puede instalar, la sección explica por qué y ofrece **Abrir la página de la versión**: descarga allí MultiRam.dmg y arrastra MultiRam a Aplicaciones, sustituyendo el antiguo.

Las versiones 1.9.7 y anteriores no pueden actualizarse solas: instala la 1.9.8 desde el DMG una vez y, a partir de entonces, las actualizaciones llegarán desde la app.

## Cómo se usa

Aquí va la versión corta; la **[guía del usuario](docs/es/HELP.md)** tiene cada paso con imágenes, todos los ajustes y respuestas a las preguntas frecuentes.

- **Abrir:** Opción + V, o Control + Opción + V en los campos de contraseña, o el icono de MultiRam en la barra de menús ▸ Mostrar historial. Mantén pulsada Opción y vuelve a pulsar V para bajar por la lista; suelta Opción para pegar el elemento.
- **Pegar:** haz clic en un elemento o pulsa Retorno. ⌥ copia sin pegar; ⇧⌘ pega sin formato.
- **Buscar:** basta con escribir. Los filtros encima de la lista la reducen a texto, imágenes o archivos.
- **Ver:** Espacio (con la búsqueda vacía) o ⌘Y, o la flecha del borde derecho de una fila. ↑/↓ mueven la vista previa por la lista.
- **Nota:** abre la vista previa y escribe en el campo **Nota…** de la parte inferior. Retorno o Esc la terminan.
- **Anclar:** el botón de anclar de una fila o ⌥P. Para eliminar un elemento, ⌥⌫. ⌘ + la letra de un elemento anclado lo pega.
- **Varios a la vez:** Mayúsculas-clic en un elemento y luego Mayúsculas-clic en otro selecciona todo lo que hay entre ellos; o ⌘-clic, o Mayúsculas+↑/↓. Luego Retorno.
- **Texto de una imagen:** el botón de texto junto al de anclar, en la fila de la imagen. Una marca de verificación indica que el texto ya está en el portapapeles; un reloj de arena, que los modelos de reconocimiento aún se están cargando.
- **Pausar el registro:** ⌥-clic en el icono de la barra de menús; ⌥⇧-clic omite solo la siguiente copia.
- **Ayuda:** el icono de la barra de menús ▸ Ayuda (⌘?), o Ajustes ▸ Ayuda.
- **Ajustes:** ⌘, en la ventana del historial, o el icono de la barra de menús ▸ Ajustes. Secciones a la izquierda: General, Atajos, Ventana del historial, Barra de menús, Almacenamiento, Anclas, Exclusiones, Privacidad, Actualizaciones, Ayuda y Acerca de.

| | |
|:---:|:---:|
| <img src="images/en/settings.jpg" alt="Ajustes con barra lateral y búsqueda: la sección Ventana del historial"> | <img src="images/en/help.jpg" alt="La sección Ayuda en Ajustes: temas breves sobre cómo usar MultiRam"> |
| **Ajustes:** barra lateral con búsqueda, los cambios se aplican al instante | **Ayuda** dentro de la app, en nueve temas |

<img src="images/en/about.jpg" alt="La sección Acerca de en Ajustes: desarrollador, contacto y apoyo">

## Apoya el proyecto

MultiRam History es gratis. Lo hago yo solo, en mi tiempo libre, porque copiar y pegar en un Mac merece un historial como es debido. Si te resulta útil y puedes, apóyalo con la cantidad que quieras: eso me permite dedicarle más tiempo. Te lo agradeceré de verdad.

[![Apoyar con PayPal](https://img.shields.io/badge/Apoyar-PayPal-0070ba?logo=paypal&logoColor=white&style=for-the-badge)](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=pixmap1981%40gmail.com&item_name=MultiRam+History&currency_code=USD)

**[Apoyar con PayPal](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=pixmap1981%40gmail.com&item_name=MultiRam+History&currency_code=USD)** · pixmap1981@gmail.com · El apoyo es voluntario; nada en la app depende de él.

## Contacto

Errores, preguntas, ideas: **[pixmap1981@gmail.com](mailto:pixmap1981@gmail.com?subject=MultiRam%20History)**, o abre un [issue](https://github.com/Toys-D/MultiRam/issues). Estoy abierto a hablar y siempre me alegra saber cómo mejorar la app.

## Licencia

MultiRam History es gratis: úsalo en casa y en el trabajo, y comparte el DMG original. No está permitido modificarlo, aplicarle ingeniería inversa ni venderlo. Partes de la app se basan en [Maccy](https://github.com/p0deje/Maccy), de Alex Rodionov, y se usan bajo la licencia MIT. Consulta [LICENSE](LICENSE).

**Dmitry Kohan · Toys-D · Pixmap Labs**
