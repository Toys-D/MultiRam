# MultiRam History: guía del usuario

[English](../en/HELP.md) · [Русский](../ru/HELP.md) · **Español** · [Français](../fr/HELP.md) · [Deutsch](../de/HELP.md) · [Português](../pt-BR/HELP.md) · [简体中文](../zh-Hans/HELP.md) · [繁體中文](../zh-Hant/HELP.md) · [Українська](../uk/HELP.md)

MultiRam History recuerda lo que copias en tu Mac: texto, enlaces, código, imágenes y archivos. Después abres el historial con un atajo, encuentras lo que necesitas y lo pegas donde estás trabajando. Esta guía corresponde a la versión 1.9.12. ← [Volver a la página principal](../../README.es.md)

## Contenido

1. [Instalación y primera apertura](#1-instalación-y-primera-apertura)
2. [Permite que MultiRam pegue](#2-permite-que-multiram-pegue)
3. [Abrir el historial](#3-abrir-el-historial)
4. [Pegar un elemento](#4-pegar-un-elemento)
5. [Búsqueda](#5-búsqueda)
6. [Filtros](#6-filtros)
7. [Ver un elemento en el panel lateral](#7-ver-un-elemento-en-el-panel-lateral)
8. [Notas](#8-notas)
9. [Texto de una imagen](#9-texto-de-una-imagen)
10. [Anclas](#10-anclas)
11. [Varios elementos a la vez](#11-varios-elementos-a-la-vez)
12. [Eliminar elementos y borrar el historial](#12-eliminar-elementos-y-borrar-el-historial)
13. [Pausar el registro y dejar cosas fuera del historial](#13-pausar-el-registro-y-dejar-cosas-fuera-del-historial)
14. [El icono de la barra de menús](#14-el-icono-de-la-barra-de-menús)
15. [Ajustes, sección por sección](#15-ajustes-sección-por-sección)
16. [Actualizaciones](#16-actualizaciones)
17. [Atajos de teclado](#17-atajos-de-teclado)
18. [Preguntas y respuestas](#18-preguntas-y-respuestas)

## 1. Instalación y primera apertura

1. Descarga [MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg).
2. Ábrelo y arrastra **MultiRam** a la carpeta **Aplicaciones**.
3. Abre MultiRam desde Aplicaciones. El icono de MultiRam aparece en la barra de menús, en la parte superior de la pantalla; no hay icono en el Dock ni ventana principal.

**Si macOS dice que no puede verificar la app.** MultiRam no está en la Mac App Store, así que Apple no la ha notarizado y macOS la detiene la primera vez que se abre. Eso no dice nada malo de la app. Permítela una vez:

1. En el aviso, pulsa **Aceptar** (no «Trasladar a la Papelera»).
2. Abre **Ajustes del Sistema ▸ Privacidad y seguridad** y desplázate hasta **Seguridad**.
3. Junto al mensaje sobre MultiRam, pulsa **Abrir igualmente**. El botón sigue ahí durante una hora, más o menos, después del intento.
4. Confirma con tu contraseña o Touch ID y vuelve a pulsar **Abrir igualmente**.

O bien, en Terminal, ejecuta `xattr -dr com.apple.quarantine "/Applications/MultiRam.app"`. macOS recuerda la elección y las actualizaciones la conservan.

**Para que MultiRam se abra al encender el Mac**, activa **Abrir al iniciar sesión** en Ajustes ▸ General.

## 2. Permite que MultiRam pegue

MultiRam pega pulsando ⌘V por ti en la app en la que estabas trabajando. macOS solo se lo permite a las apps que hayas añadido a una sección especial de privacidad. Sin el permiso, MultiRam sigue copiando el elemento y lo pegas tú con ⌘V.

1. Abre **Ajustes ▸ General** de MultiRam. La primera tarjeta, **Pegar en aplicaciones**, indica **Permitido** o **No permitido**.
2. Pulsa **Permitir…**. MultiRam abre el lugar adecuado de Ajustes del Sistema:
   - macOS 27: **Ajustes del Sistema ▸ Privacidad y seguridad ▸ Control de dispositivos y acceso a datos**;
   - macOS 14–26: **Ajustes del Sistema ▸ Privacidad y seguridad ▸ Accesibilidad**.
3. Activa el interruptor junto a **MultiRam**. Si no está en la lista, pulsa **+**, elige **MultiRam** en Aplicaciones y actívalo.
4. MultiRam se reinicia solo y empieza a pegar. Si la tarjeta indica **Hay que reiniciar**, pulsa **Reiniciar**.

<img src="../../images/en/settings-general.jpg" alt="Ajustes ▸ General: Pegar en aplicaciones, Abrir al iniciar sesión, Idioma, comportamiento y modo de búsqueda" width="800">

**¿Tras una actualización el interruptor está activado, pero no se pega nada?** Selecciona MultiRam en la lista, quítalo con **−**, vuelve a añadirlo con **+** y actívalo. Casi nunca hace falta: las actualizaciones se firman de la misma manera y conservan el permiso.

## 3. Abrir el historial

- Pulsa **Opción + V** (⌥V). La ventana del historial se abre junto al cursor.
- En un **campo de contraseña**, macOS bloquea los atajos que solo usan Opción. Allí pulsa **Control + Opción + V** (⌃⌥V). Mientras ⌥V está bloqueado, aparece un pequeño candado en el icono de la barra de menús y, durante unos segundos, un aviso debajo indica qué app activó la entrada segura.
- O haz clic en el **icono de MultiRam** en la barra de menús y elige **Mostrar historial**.
- **Selección rápida:** mantén pulsada Opción y pulsa V una y otra vez para bajar por la lista; suelta Opción para pegar el elemento seleccionado.

Ambos atajos se cambian en Ajustes ▸ Atajos. Dónde se abre la ventana (junto al cursor, junto al icono de la barra de menús, en el centro de la ventana o de la pantalla, o donde la dejaste) se elige en Ajustes ▸ Ventana del historial. La ventana siempre se queda dentro de la pantalla.

<img src="../../images/en/popup.jpg" alt="La ventana del historial: el campo de búsqueda y los filtros arriba, los elementos anclados y después las copias más recientes" width="700">

Lo que ves, de arriba abajo:

- el **campo de búsqueda** y el botón de la **papelera**, que borra el historial;
- los **filtros**: Todo, Texto, Imágenes, Archivos;
- los elementos **anclados**, con un ligero tono de color;
- todo lo demás, con la copia más reciente arriba. El texto muestra hasta cuatro líneas; las imágenes, una miniatura; los archivos, su ruta.

A la derecha de cada fila están sus botones: **texto de la imagen** (solo en imágenes), el de **anclar** y la **flecha ▸**, que abre el panel lateral. Un elemento con nota también tiene **ⓘ**.

Para cerrar la ventana, pulsa **Esc** o haz clic en cualquier sitio fuera de ella.

## 4. Pegar un elemento

1. Abre el historial.
2. Haz clic en el elemento, o selecciónalo con ↑/↓ y pulsa **Retorno**.
3. La ventana se cierra y el elemento se pega en la app en la que estabas trabajando.

Con teclas modificadoras:

- **⌥ + clic o ⌥Retorno** solo copia el elemento; lo pegas tú con ⌘V.
- **⇧⌘ + clic o ⇧⌘Retorno** lo pega **sin formato** (texto simple, sin tipos de letra ni colores).
- **⌘ + la letra de un elemento anclado** lo pega al momento (consulta [Anclas](#10-anclas)).

Puedes intercambiar estos papeles en Ajustes ▸ General ▸ Comportamiento: desactiva **Pegar automáticamente** para que un clic solo copie, o activa **Pegar sin formato** para pegar siempre texto simple.

Si no se pega nada, consulta [Permite que MultiRam pegue](#2-permite-que-multiram-pegue).

## 5. Búsqueda

Empieza a escribir en cuanto se abra la ventana: el texto va al campo de búsqueda y la lista se reduce a los elementos que coinciden.

<img src="../../images/en/search.jpg" alt="Búsqueda: las coincidencias se resaltan en los elementos encontrados" width="700">

- La búsqueda recorre el **texto completo** de cada elemento (hasta 100.000 caracteres), no solo las líneas visibles. Si la palabra está más abajo de lo que muestra la fila, el elemento aparece sin resaltado.
- También busca en las **notas**.
- No importan las mayúsculas y minúsculas, y en ruso «ё» y «е» cuentan como una sola letra.
- También se busca en el texto reconocido en las imágenes, así que puedes encontrar una captura de pantalla por las palabras que contiene.
- Para borrar la búsqueda, elimina su texto. **Esc** cierra la ventana.

**Modos de búsqueda** (Ajustes ▸ General ▸ Buscar):

| Modo | Qué encuentra |
|---|---|
| **Exacta** | el texto tal como lo escribes, en cualquier parte del elemento. Es el modo predeterminado. |
| **Aproximada** | coincidencias parecidas, aunque haya una errata o falten letras. En este modo no se busca en las notas. |
| **Expresiones regulares** | un patrón, por ejemplo `^https?://` para enlaces o `\d{4}` para cuatro cifras seguidas. |
| **Mixta** | primero la exacta, luego las expresiones regulares y después la aproximada, hasta que encuentra algo. |

Cómo se resaltan las coincidencias (negrita, color, cursiva o subrayado) se elige en Ajustes ▸ Ventana del historial.

## 6. Filtros

Los botones encima de la lista muestran solo un tipo de elemento:

- **Todo**: todo;
- **Texto**: texto, enlaces y código;
- **Imágenes**: imágenes y capturas de pantalla;
- **Archivos**: archivos copiados en el Finder.

<img src="../../images/en/images.jpg" alt="El filtro Imágenes: en la lista solo hay imágenes" width="700">

Los filtros también se aplican a los elementos anclados y funcionan junto con la búsqueda. Al cerrar la ventana, el filtro vuelve a Todo.

Si todavía no hay nada de ese tipo, el filtro lo indica, por ejemplo **Aún no hay archivos en el historial**. La ventana conserva su tamaño mientras cambias de filtro, así que la cabecera y los botones se quedan bajo el ratón.

<img src="../../images/en/empty-filter.jpg" alt="Un filtro vacío: Aún no hay archivos en el historial" width="700">

## 7. Ver un elemento en el panel lateral

En la lista, el texto largo se corta a cuatro líneas y las imágenes se ven pequeñas. Para ver el elemento completo:

- pulsa **Espacio** (con el campo de búsqueda vacío) o **⌘Y**, o
- haz clic en la **flecha ▸** del borde derecho de la fila.

El panel lateral se abre junto a la lista, con el texto completo o la imagen a su tamaño real. Vuelve a pulsar Espacio, ⌘Y o la flecha (ahora ◂) para cerrarlo.

<img src="../../images/en/preview.jpg" alt="El panel lateral con una imagen y los botones de las apps que pueden abrirla" width="900">

- **El panel sigue a la selección.** Muévete con ↑/↓, Inicio/Fin o Mayúsculas+flechas y mostrará cada elemento al que llegues. Si escribes una búsqueda, salta a la primera coincidencia.
- **El ratón no lo cambia.** Pasar el puntero por otras filas deja el panel como está, así que puedes llegar a él sin problemas.
- **La ventana no se mueve.** El panel conserva la anchura con la que se abrió; cada elemento se ajusta a ella.

**Abrir una imagen en otra app.** Debajo de una imagen hay botones para los editores y visores que haya en tu Mac: primero tu app predeterminada y luego las que has usado hace poco (Vista Previa, Photoshop, Illustrator y otras). El menú **Más** muestra el resto de editores, **Todas las aplicaciones** adecuadas, **Otra aplicación…** para elegir cualquier app y **Mostrar en el Finder**. La app recibe una copia de solo lectura de la imagen con sus bytes originales; la copia se elimina al cabo de un día y al borrar el historial.

## 8. Notas

Una nota es un texto tuyo unido a un elemento: por qué lo guardaste, de dónde salió, qué hacer con él. Resulta útil para contraseñas de redes Wi-Fi, comandos, direcciones y capturas de pantalla que luego cuesta distinguir.

**Escribir una nota**

1. Abre el elemento en el panel lateral (Espacio, ⌘Y o la flecha ▸). Todos los elementos tienen la flecha, incluso los cortos de una sola línea.
2. Haz clic en el campo **Nota…** de la parte inferior del panel.
3. Escribe. La nota se guarda sola mientras escribes.
4. Pulsa **Retorno** o **Esc** para terminar. La ventana sigue abierta y no se pega nada. Para empezar una línea nueva en la nota, pulsa **⇧Retorno**.

<img src="../../images/en/note.jpg" alt="Una nota escrita en el campo Nota… debajo de una lista de tareas" width="900">

**Leer una nota**

Un elemento con nota muestra **ⓘ** en su fila. Haz clic en ella o deja el puntero encima: la nota aparece en una pequeña ventana emergente, sin abrir el panel lateral. Aparta el puntero y se oculta.

<img src="../../images/en/note-popover.jpg" alt="La ⓘ de la fila muestra la nota en una ventana emergente" width="700">

**Conviene saber**

- La búsqueda encuentra los elementos por sus notas (en todos los modos menos el aproximado).
- La nota **no se pega** con el elemento: obtienes exactamente lo que copiaste.
- Si vuelves a copiar el mismo texto, el elemento conserva su nota.
- Para cambiar una nota, abre el panel y edítala; para quitarla, borra su texto. Cuando se elimina un elemento, su nota desaparece con él.

## 9. Texto de una imagen

MultiRam puede leer el texto de una imagen: una captura de un error, la foto de un documento, una línea de un terminal.

1. Busca la imagen en el historial (el filtro **Imágenes** ayuda).
2. Haz clic en el **botón de texto**, a la izquierda del de anclar, en su fila.
3. Cuando aparezca una **marca de verificación**, el texto estará en el portapapeles y en el historial como un elemento nuevo. Pégalo donde quieras con ⌘V.

<img src="../../images/en/ocr.jpg" alt="El texto reconocido se copia y aparece arriba como un elemento nuevo" width="700">

Lo que muestra el botón:

| Icono | Significado |
|---|---|
| un indicador que gira | se está reconociendo el texto |
| una marca de verificación | hecho: el texto está copiado |
| un icono de texto con una pequeña cruz | no se ha encontrado texto en la imagen |
| un **reloj de arena** | macOS aún está cargando los modelos de reconocimiento: ver más abajo |

**El reloj de arena.** Tras una actualización de MultiRam o de macOS, el sistema prepara una vez sus modelos de reconocimiento de texto; tarda hasta un minuto desde que se abre MultiRam. Si pulsas el botón en ese tiempo, muestra un reloj de arena con el aviso *Cargando los modelos de reconocimiento…* y espera; cuando los modelos están listos, reconoce el texto él solo. A partir de entonces, el reconocimiento tarda una fracción de segundo. Si macOS borra los modelos de la caché, MultiRam los restaura desde su propia copia, sin esperas.

Conviene saber:

- El reconocimiento se hace **en tu Mac**, sin internet. No se envía nada a ningún sitio.
- El idioma se detecta automáticamente: alfabeto latino, cirílico, chino y otras escrituras que admite macOS.
- Las líneas salen en orden de lectura, y símbolos como `@`, `/` o `_` se mantienen tal cual, así que el código y los comandos de terminal siguen sirviendo.
- Las imágenes pequeñas y **estrechas**, como una sola línea copiada de un terminal, se amplían antes del reconocimiento para leer mejor las letras pequeñas.
- Las combinaciones de letras sin sentido en un tipo de letra monoespaciado aún pueden leerse con errores: revisa una contraseña antes de usarla.

## 10. Anclas

Ancla lo que pegas a menudo: una dirección, una firma, una respuesta tipo. Los elementos anclados se quedan arriba (o abajo, si lo eliges), nunca se eliminan automáticamente y tienen un ligero tono de color.

- **Anclar o desanclar:** haz clic en el botón de **anclar** de la fila, o selecciona el elemento y pulsa **⌥P**.
- **Pegar al momento un elemento anclado:** cada elemento anclado tiene una letra; en la ventana del historial, pulsa **⌘ + esa letra**.
- **Cambiarle el nombre, la letra o el texto:** Ajustes ▸ Anclas. Haz doble clic en una celda, escribe el nuevo valor y pulsa Retorno. Solo se puede editar texto simple; en imágenes y archivos el contenido se queda como está.

<img src="../../images/en/settings-pins.jpg" alt="Ajustes ▸ Anclas: la tecla, el título y el contenido de cada elemento anclado" width="800">

Dónde se colocan los elementos anclados y su color se configuran en Ajustes ▸ Ventana del historial.

## 11. Varios elementos a la vez

Puedes pegar varios elementos de texto como un solo bloque, un elemento por línea: por ejemplo, un nombre, un teléfono y una dirección copiados por separado.

**Seleccionar un rango con Mayúsculas-clic**

1. Haz **Mayúsculas-clic** en el primer elemento. Solo se selecciona ese; es el punto de partida.
2. Haz **Mayúsculas-clic** en otro elemento más arriba o más abajo. Se selecciona todo lo que hay entre ellos, numerado de arriba abajo.
3. Pulsa **Retorno**: su texto se pega como un solo bloque.

<img src="../../images/en/merge.jpg" alt="Tres elementos seleccionados con Mayúsculas-clic, numerados 1, 2 y 3" width="700">

**Otras formas**

- **⌘-clic** añade o quita elementos sueltos, en cualquier orden; los números indican el orden en que se pegan.
- **Mayúsculas + ↑/↓** amplía la selección desde el elemento actual.
- Un rango empezado con ⌘-clic o Mayúsculas+flechas se puede continuar con Mayúsculas-clic.

Mayúsculas-clic no pega nada ni cierra la ventana. Al pegar, se omiten las imágenes y los archivos de la selección.

## 12. Eliminar elementos y borrar el historial

- **Eliminar un elemento:** selecciónalo y pulsa **⌥⌫** (Opción + Borrar).
- **Borrar el historial:** haz clic en el botón de la **papelera** junto al campo de búsqueda y confirma. Los elementos anclados se quedan. Mantén pulsada **⇧** al hacer clic para borrarlo todo, también los anclados.
- **Borrar automáticamente:** Ajustes ▸ Almacenamiento ▸ **Conservar elementos**: siempre, 1 día, 1 semana, 1 mes, 3 meses o 1 año. Los elementos no anclados más antiguos se eliminan al abrir la app, cada hora y cuando cambias este ajuste.
- **Borrar al salir:** Ajustes ▸ Privacidad ▸ **Borrar el historial al salir**. **Limpiar también el portapapeles del sistema** vacía además el portapapeles actual al borrar el historial.

Lo eliminado no se puede recuperar.

## 13. Pausar el registro y dejar cosas fuera del historial

**Pausa.** Haz **⌥-clic** (Opción-clic) en el icono de MultiRam de la barra de menús: el registro se detiene hasta que vuelvas a hacer ⌥-clic. **⌥⇧-clic** omite solo la siguiente copia, algo práctico antes de copiar una contraseña.

**Exclusiones** (Ajustes ▸ Exclusiones), para lo que nunca debe registrarse:

- **Aplicaciones:** se ignoran las copias de las apps de la lista. O activa **Excluir todas las aplicaciones excepto las añadidas**.
- **Tipos:** algunas apps, entre ellas los gestores de contraseñas, marcan sus copias con tipos especiales. Algunos ya vienen en la lista; puedes añadir los tuyos o pulsar **Restablecer**.
- **Expresiones regulares:** el texto que coincide con un patrón no se registra; por ejemplo, números de tarjeta.

**Elige qué guardar** en Ajustes ▸ Almacenamiento ▸ **Almacenar**: Archivos, Imágenes, Texto.

Tu historial se guarda solo en tu Mac y nunca se envía a ningún sitio.

## 14. El icono de la barra de menús

Haz clic en el icono de MultiRam de la barra de menús para ver su menú:

- **Mostrar historial**: abre la ventana del historial;
- **Ajustes…** (⌘,);
- **Ayuda** (⌘?): abre Ajustes ▸ Ayuda;
- **Buscar actualizaciones…**: pregunta a GitHub si hay una versión nueva. Si la hay, una ventana ofrece **Actualizar**; si no, te dice que tienes la última versión;
- **Acerca de**, **Salir**.

<img src="../../images/en/menu.jpg" alt="El menú del icono de MultiRam en la barra de menús" width="500">

⌥-clic pausa el registro (ver más arriba). Un pequeño candado en el icono indica que la entrada segura está activada y ⌥V está bloqueado; usa ⌃⌥V o haz clic en el icono. El aspecto del icono, o si se oculta, se configura en Ajustes ▸ Barra de menús.

## 15. Ajustes, sección por sección

Abre los Ajustes con **⌘,** en la ventana del historial, o desde el icono de la barra de menús ▸ **Ajustes…**. Las secciones están a la izquierda; el campo de **búsqueda** que hay encima encuentra una sección por el nombre de cualquiera de sus ajustes. Los cambios se aplican al instante.

### General

<img src="../../images/en/settings-general.jpg" alt="Ajustes ▸ General" width="800">

- **Pegar en aplicaciones:** si MultiRam puede pegar, con un botón para permitirlo ([detalles](#2-permite-que-multiram-pegue)).
- **Abrir al iniciar sesión.**
- **Idioma:** Igual que macOS, o uno de los nueve idiomas. El nuevo idioma se aplica tras reiniciar; pulsa **Reiniciar ahora**.
- **Comportamiento:** **Pegar automáticamente** y **Pegar sin formato**. La nota de debajo indica qué tecla modificadora copia, pega o pega sin formato.
- **Buscar:** Exacta, Aproximada, Expresiones regulares o Mixta ([Búsqueda](#5-búsqueda)).
- **Notificaciones y sonidos:** abre los ajustes de macOS para las notificaciones de MultiRam.

### Atajos

<img src="../../images/en/settings-shortcuts.jpg" alt="Ajustes ▸ Atajos" width="800">

- **Abrir:** abre el historial; ⌥V de forma predeterminada.
- **Alternativo:** un segundo atajo que también funciona en los campos de contraseña; ⌃⌥V de forma predeterminada.
- **Anclar:** ⌥P. **Borrar:** ⌥⌫.

Haz clic en un campo y pulsa la nueva combinación. Un atajo que solo usa ⌥ muestra un aviso, porque no funcionará en los campos de contraseña.

### Ventana del historial

<img src="../../images/en/settings.jpg" alt="Ajustes ▸ Ventana del historial" width="800">

- **Ventana emergente en:** Cursor, Icono de la barra de menús, Centro de la ventana, Centro de la pantalla o Última posición (con **Restablecer la posición**), y en qué pantalla.
- **Anclar a:** Arriba o Abajo.
- **Altura de imagen:** la altura de las miniaturas de las imágenes en la lista.
- **Resaltar coincidencias:** Negrita, Color, Cursiva o Subrayado.
- **Mostrar campo de búsqueda:** Siempre o solo Durante la búsqueda. **Mostrar título antes del campo de búsqueda.**
- **Mostrar iconos de aplicaciones:** el icono de la app de la que se copió cada elemento.
- **Mostrar símbolos especiales:** los saltos de línea, las tabulaciones y los espacios al principio y al final se muestran como ⏎, ⇥ y ·.
- **Resaltar elementos anclados:** el tono de las filas ancladas; el botón de la flecha recupera el color del logotipo.

### Barra de menús

<img src="../../images/en/settings-menu-bar.jpg" alt="Ajustes ▸ Barra de menús" width="800">

- **Mostrar icono en la barra de menús:** el aspecto del icono, o ningún icono. Con el icono oculto, abre el historial con el atajo y los Ajustes con ⌘, dentro de él.
- **Mostrar copia reciente junto al icono de la barra de menús.**

### Almacenamiento

<img src="../../images/en/settings-storage.jpg" alt="Ajustes ▸ Almacenamiento" width="800">

- **Almacenar:** Archivos, Imágenes, Texto: qué tipos de copias guardar.
- **Tamaño máximo:** cuántos elementos guardar y cuánto espacio ocupa ahora el historial.
- **Ordenar por:** Más nuevos, primero (última copia); Más antiguos, primero (primera copia) o Número de copias.
- **Conservar elementos:** Siempre o de 1 día … a 1 año; los elementos no anclados más antiguos se eliminan automáticamente.
- **Ahorrar memoria:** las imágenes y los textos permanecen en el disco y se leen cuando hacen falta, así MultiRam ocupa menos memoria. Es más útil con cientos de elementos. Desactivado de forma predeterminada.

### Anclas

Una tabla de los elementos anclados: **Tecla** (la letra para ⌘ + letra), **Título** y **Contenido**. Haz doble clic en una celda para editarla ([Anclas](#10-anclas)).

### Exclusiones

<img src="../../images/en/settings-ignore.jpg" alt="Ajustes ▸ Exclusiones" width="800">

Tres pestañas: **Aplicaciones**, **Tipos**, **Expresiones regulares** ([detalles](#13-pausar-el-registro-y-dejar-cosas-fuera-del-historial)).

### Privacidad

<img src="../../images/en/settings-privacy.jpg" alt="Ajustes ▸ Privacidad" width="800">

- **Desactivar:** pausa el registro. Los comandos de debajo hacen lo mismo desde un script: `defaults write local.multiram.MultiRam ignoreEvents true` pausa, `false` reanuda; `ignoreOnlyNextEvent true` omite una copia.
- **Borrar el historial al salir** y **Limpiar también el portapapeles del sistema.**

### Actualizaciones

<img src="../../images/en/settings-updates.jpg" alt="Ajustes ▸ Actualizaciones" width="800">

- La versión y la compilación instaladas, y **Última comprobación** con la hora de la última comprobación. **Comprobar ahora** consulta GitHub en el acto.
- Cuando sale una versión nueva: **MultiRam … está disponible**, con **Novedades** (la página de la versión) y **Actualizar**. Mientras trabaja, la sección muestra **Descargando… %**, **Comprobando la descarga…** e **Instalando…**; después, MultiRam se reinicia con la nueva versión.
- Si algo falla: **No se instaló la actualización**, el motivo y **Abrir la página de la versión**. Si la nueva versión ya está en su sitio pero MultiRam no pudo reiniciarse: **Reiniciar MultiRam**.
- **Buscar actualizaciones automáticamente:** una vez al día.
- **Instalar actualizaciones automáticamente** (activado por defecto): tras la comprobación diaria, MultiRam instala él solo la nueva versión, siempre mientras la ventana del historial está cerrada.

Más detalles en [Actualizaciones](#16-actualizaciones).

### Ayuda

Nueve temas breves sobre las tareas principales; el icono de la barra de menús ▸ Ayuda (⌘?) abre esta sección.

<img src="../../images/en/help.jpg" alt="Ajustes ▸ Ayuda" width="800">

### Acerca de

La versión, el desarrollador, la licencia, los enlaces al repositorio y a las versiones, el contacto y la tarjeta de apoyo.

<img src="../../images/en/about.jpg" alt="Ajustes ▸ Acerca de" width="800">

## 16. Actualizaciones

Una vez al día, MultiRam consulta en GitHub el número de la última versión. Solo se consulta el número de versión; tu historial nunca sale de tu Mac. Para comprobarlo ahora mismo, haz clic en el icono de MultiRam de la barra de menús y elige **Buscar actualizaciones…**, o abre Ajustes ▸ Actualizaciones y pulsa **Comprobar ahora**. Para dejar de comprobarlo cada día, desactiva **Buscar actualizaciones automáticamente**.

**Instalar una actualización.** Abre Ajustes ▸ Actualizaciones y pulsa **Actualizar**. Cuando la comprobación diaria encuentra una versión nueva, una ventana también ofrece **Actualizar**, **Más tarde** y **Omitir esta versión**; **Actualizar** abre Ajustes ▸ Actualizaciones, donde ves el progreso. MultiRam descarga la nueva versión, la comprueba, la pone en lugar de la anterior y se reinicia. El historial, las notas, los ajustes y el permiso para pegar se conservan.

**Automáticamente.** Con **Instalar actualizaciones automáticamente** activado (lo está por defecto), MultiRam hace todo esto él solo después de la comprobación diaria. Espera a que la ventana del historial esté cerrada, así que nunca se reinicia mientras lo estás usando. Un fallo que no haría más que repetirse (MultiRam no puede escribir en su carpeta, la nueva versión tiene otra firma, la compilación es la misma) se recuerda para esa versión, de modo que MultiRam no vuelve a descargarla cada día.

**Cómo comprueba MultiRam una actualización.** Descarga `MultiRam-<versión>.app.zip` y `SHA256SUMS.txt` de la versión en GitHub y compara la suma de comprobación SHA-256. Después, un pequeño asistente integrado en MultiRam, `MultiRamUpdater`, instala la nueva app solo si está firmada con el mismo certificado, tiene el mismo identificador y un número de compilación mayor. Sustituye únicamente el MultiRam.app del que forma parte.

**A mano.** Si una actualización no se puede instalar, Ajustes ▸ Actualizaciones explica por qué y ofrece **Abrir la página de la versión**. Descarga allí MultiRam.dmg, ábrelo y arrastra MultiRam a Aplicaciones, sustituyendo el antiguo.

**Desde la 1.9.7 o anteriores.** Estas versiones no pueden actualizarse solas: instala la 1.9.8 desde el DMG una vez. A partir de entonces, las actualizaciones llegan desde la app.

## 17. Atajos de teclado

**En cualquier parte del Mac**

| Teclas | Acción |
|---|---|
| ⌥V | abrir el historial (se puede cambiar) |
| ⌃⌥V | abrir el historial, también en los campos de contraseña (se puede cambiar) |
| ⌥V y luego V otra vez con ⌥ pulsada | bajar por la lista; suelta ⌥ para pegar |

**En la ventana del historial**

| Teclas | Acción |
|---|---|
| escribir | buscar |
| ↑ / ↓ | elemento anterior / siguiente |
| ⌘↑ / ⌘↓, Inicio / Fin | primer / último elemento |
| Retorno o clic | pegar |
| ⌥Retorno o ⌥-clic | solo copiar |
| ⇧⌘Retorno o ⇧⌘-clic | pegar sin formato |
| ⌘ + letra | pegar el elemento anclado con esa letra |
| Espacio (búsqueda vacía) o ⌘Y | abrir o cerrar el panel lateral |
| Mayúsculas + ↑ / ↓ | seleccionar varios elementos |
| Mayúsculas-clic, ⌘-clic | seleccionar un rango, añadir o quitar un elemento |
| ⌥P | anclar o desanclar |
| ⌥⌫ | eliminar el elemento |
| ⌘, | Ajustes |
| Esc | cerrar la ventana |

**En una nota:** Retorno o Esc la terminan, ⇧Retorno empieza una línea nueva.

**El icono de la barra de menús:** clic para ver el menú, ⌥-clic para pausar o reanudar el registro, ⌥⇧-clic para omitir la siguiente copia.

## 18. Preguntas y respuestas

**Opción + V no abre el historial.**
Si el cursor está en un campo de contraseña, macOS bloquea los atajos que solo usan Opción: usa ⌃⌥V o haz clic en el icono. Si no, comprueba que ninguna otra app use ⌥V y que el atajo esté definido en Ajustes ▸ Atajos.

**El elemento se selecciona, pero no se pega nada.**
MultiRam necesita el permiso para pegar ([sección 2](#2-permite-que-multiram-pegue)). Mientras tanto, el elemento se copia y ⌘V lo pega.

**¿Dónde se guarda mi historial? ¿Se envía a algún sitio?**
Solo en tu Mac, dentro del contenedor propio de MultiRam. La única petición por la red es la consulta diaria del número de la última versión en GitHub, y puedes desactivarla.

**¿Cómo dejo las contraseñas fuera del historial?**
La mayoría de los gestores de contraseñas marcan sus copias, y MultiRam las omite (Ajustes ▸ Exclusiones ▸ Tipos). También puedes añadir la app en Ajustes ▸ Exclusiones ▸ Aplicaciones, o hacer ⌥⇧-clic en el icono antes de copiar para omitir una copia.

**El botón de texto muestra un reloj de arena.**
macOS está preparando los modelos de reconocimiento; ocurre una vez tras actualizar MultiRam o macOS y tarda hasta un minuto. El reconocimiento continúa solo.

**El texto reconocido tiene errores.**
Si puedes, haz la imagen más grande o más nítida. Las combinaciones de letras al azar (contraseñas, claves) en un tipo de letra monoespaciado son las más difíciles; revísalas.

**¿Se puede pegar una nota junto con el elemento?**
No. La nota es solo para ti; el elemento se pega exactamente como se copió.

**¿Cómo cambio el idioma?**
Ajustes ▸ General ▸ Idioma y luego **Reiniciar ahora**.

**¿Cómo desinstalo MultiRam?**
Sal de la app (icono de la barra de menús ▸ Salir) y lleva MultiRam de Aplicaciones a la Papelera. Para eliminar también el historial, borra la carpeta `~/Library/Containers/local.multiram.MultiRam`.

**He encontrado un error o tengo una idea.**
Escribe a **[pixmap1981@gmail.com](mailto:pixmap1981@gmail.com?subject=MultiRam%20History)** o abre un [issue](https://github.com/Toys-D/MultiRam/issues).

---

MultiRam History es gratis. Si te resulta útil, puedes [apoyarlo con PayPal](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=pixmap1981%40gmail.com&item_name=MultiRam+History&currency_code=USD). ← [Volver a la página principal](../../README.es.md)
