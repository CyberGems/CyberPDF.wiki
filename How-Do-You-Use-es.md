[English](How-Do-You-Use) · **Español**

# Cómo se usa CyberPDF

CyberPDF arranca en una pestaña de inicio con tus archivos recientes. Puedes tener varios documentos abiertos y cambiar entre ellos sin salir de la ventana.

---

## Abrir un documento

- Pulsa `Ctrl+O` y elige un PDF.
- Arrastra un archivo `.pdf` desde el Explorador hasta la ventana.
- Pasa una ruta por línea de comandos: `CyberPDF.exe documento.pdf`.
- Los archivos protegidos piden contraseña en un diálogo temático.

---

## Leer y desplazarse

1. Elige **Continuo**, **Página única** o **Dos páginas** desde la barra de herramientas. En ventanas estrechas, las herramientas que no caben siguen accesibles desde el botón de desbordamiento (`»`) en el borde derecho de la barra.
2. Desplázate con la rueda, `Shift+Rueda` en horizontal o el botón central del ratón.
3. La herramienta **Mano** (`Alt+H`) viene activa por defecto para arrastrar la página; cambia al botón **Selección de texto** (`Alt+S`) que está al lado cuando quieras seleccionar palabras, líneas o párrafos. Al arrastrar cerca del borde superior o inferior se desplaza automáticamente y extiende la selección entre páginas consecutivas, y `Alt+L` resalta todo el rango.
4. Abre o cierra el panel lateral con `F4`, el botón de la barra de herramientas o el tirador flotante del borde izquierdo de la página para miniaturas, marcadores e índice. Arrastra cualquier miniatura hacia arriba o abajo para reordenar las páginas (la pestaña muestra un punto de sin guardar hasta guardar con `Ctrl+S`, y `Esc` cancela el arrastre).
5. Haz clic en el contador de la barra de estado o pulsa `Ctrl+G` para ir a una página.

---

## Buscar y anotar

- Pulsa `Ctrl+F` para abrir el buscador flotante. Usa `Aa` para mayúsculas y `ab` para palabra completa, y `Enter` o `Shift+Enter` para pasar de una coincidencia a otra.
- Selecciona texto y pulsa `Alt+L` para resaltarlo con el color activo. Haz clic o clic derecho en el botón de resaltar para cambiar ese color; se recordará.
- Pulsa `Ctrl+B` para marcar la página actual. Los marcadores aparecen en el panel lateral y como cintas en las miniaturas; haz doble clic o clic derecho sobre un marcador para renombrarlo en línea.
- Los resaltados y marcadores viven en `%LOCALAPPDATA%\CyberPDF\annotations.json` y acompañan al documento.

---

## Bandeja del sistema y Acerca de

- Haz clic derecho en el icono de la bandeja para mostrar u ocultar la ventana, abrir un PDF, ir a Configuración, reabrir archivos recientes o acceder a la ayuda.
- Al cerrar la ventana con `×` puedes elegir entre minimizar a la bandeja (`Enter`) o salir (`Espacio`), con opción para recordar tu elección. Puedes cambiarlo cuando quieras en Ajustes.
- Al pasar el puntero sobre el icono de la bandeja verás el nombre del documento activo (`CyberPDF · archivo.pdf`).
- Abre **Más -> Ayuda -> Acerca de...** (o haz clic en la etiqueta de versión dentro de Ajustes) para buscar actualizaciones en GitHub, copiar información de diagnóstico o explorar otras apps de CyberGems.

---

## Buscar en Ajustes

- Abre Ajustes con `Ctrl+,`; el buscador de la barra lateral recibe el foco al abrir el diálogo, y `Ctrl+F` vuelve a él desde cualquier punto de Ajustes.
- Escribe parte del nombre de un ajuste, su descripción, sección u opción. Se ignoran acentos y mayúsculas, y cada palabra debe coincidir con el mismo ajuste.
- Los resultados se agrupan por sección. Usa `Flecha arriba` / `Flecha abajo` y `Enter`, o haz clic en un resultado, para ir a esa sección y enfocar el control real.
- `Esc` limpia una búsqueda con texto y mantiene Ajustes abierto; pulsa `Esc` otra vez con el campo vacío para cerrar Ajustes.
- El botón de limpiar dentro del campo también restaura la vista completa y la sección que estaba activa antes de buscar.

---

## Terminar el trabajo

- Pulsa `Ctrl+S` (o usa **Guardar como...**) para guardar una copia del PDF activo, `Ctrl+P` para imprimir, `Ctrl+D` para propiedades y `Ctrl+T` para abrir otra pestaña de inicio.
- Combina dos o más PDF con **Combinar PDF...** desde la barra de herramientas o el menú **Más**. Haz clic en la píldora de rango de cualquier archivo para elegir páginas concretas (por ejemplo `1-3, 5`), déjala vacía para todas y arrastra las filas (o usa las flechas) para reordenarlas. También puedes hacer clic derecho sobre archivos PDF en el Explorador para usar las acciones agrupadas **Abrir con CyberPDF** y **Combinar con CyberPDF** (dentro de **Mostrar más opciones** en Windows 11); al combinar se abre un único documento con el panel lateral de miniaturas ya desplegado para revisar o reordenar páginas antes de guardar con `Ctrl+S`. Al cerrar una pestaña combinada o reordenada (o salir de la ventana) con cambios sin guardar, CyberPDF pregunta si deseas **Guardar...**, **Descartar** o **Cancelar**. El índice del documento (marcadores) y los resaltados locales de `annotations.json` no se transfieren al PDF combinado.
- Cambia el tema o el idioma desde Ajustes, o establece CyberPDF como lector de PDF predeterminado. Tema e idioma se aplican al instante.
- La última página, el zoom y la rotación vuelven al reabrir el documento.
- Con la restauración de sesión activada (por defecto), la app vuelve a abrirse con el mismo tamaño de ventana y las mismas pestañas. Desactívala en Ajustes para empezar siempre en la pestaña de inicio.

Consulta [Atajos de teclado](Keyboard-Shortcuts-es) para ver la lista completa.
