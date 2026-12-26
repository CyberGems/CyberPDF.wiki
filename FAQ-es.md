[English](FAQ) · **Español**

# Preguntas frecuentes

---

## ¿Por qué Windows avisa sobre el instalador?

CyberPDF aún no está firmado digitalmente, así que Windows no tiene reputación del archivo y SmartScreen puede avisar la primera vez. El código es público y puedes inspeccionarlo. Consulta la [política de firma de código](https://github.com/CyberGems/.github/blob/main/CODE_SIGNING.md) y la [guía de instalación](Installation-and-Setup-es).

---

## ¿Dónde se guardan mis resaltados y marcadores?

En `%LOCALAPPDATA%\CyberPDF\annotations.json`, por documento. Son archivos locales. No hay cuenta ni servicio en la nube.

---

## ¿CyberPDF se conecta a internet?

Una vez, y solo si la comprobación automática de actualizaciones está activada: tres segundos después del arranque pregunta a GitHub por la última versión. La petición no lleva contenido de documentos ni ningún identificador tuyo, solo la versión de la app en su User-Agent. Desactívala en Ajustes y no se pedirá nada al arrancar. Todo lo demás —lectura, renderizado, resaltados, marcadores— ocurre en tu equipo. La [política de privacidad](https://github.com/CyberGems/CyberPDF/blob/main/PRIVACY.es.md) enumera cada archivo que escribe la app y la única petición que puede hacer.

---

## ¿Puedo usar CyberPDF como lector de PDF predeterminado?

Sí. Abre Ajustes y haz clic en **Establecer CyberPDF como lector predeterminado**; si Windows tiene fijado otro lector para `.pdf`, se abrirá Aplicaciones predeterminadas para confirmarlo en un clic. El instalador también mantiene marcada esta opción por defecto.

---

## ¿Cómo busco actualizaciones o copio información de diagnóstico?

Abre **Más -> Ayuda -> Acerca de...** (o haz clic en el logo de CyberPDF a la izquierda de la barra de título, o elige **Buscar actualizaciones...** en el menú de la bandeja). El diálogo Acerca de consulta GitHub Releases, permite copiar los datos de diagnóstico en un clic y enlaza con el resto de la suite CyberGems.

---

## Al cerrar la ventana, ¿minimiza a la bandeja o se cierra?

Al pulsar `×`, CyberPDF pregunta si deseas minimizar a la bandeja del sistema o salir por completo, con una casilla para recordar tu elección. Desde la bandeja siempre puedes elegir **Salir** para cerrar la aplicación o ajustar la preferencia en **Ajustes -> Al cerrar la ventana**.

---

## ¿Mantiene varios documentos abiertos?

Sí. Cada PDF se abre en una pestaña. Usa `Ctrl+Tab` para cambiar, `Ctrl+W` para cerrar una pestaña y `Ctrl+T` para abrir una pestaña de inicio.

---

## ¿Hay una versión portátil?

Sí. Descarga el ZIP portátil desde [Versiones](https://github.com/CyberGems/CyberPDF/releases/latest), descomprímelo y ejecuta `CyberPDF.exe`. Los ajustes se quedan junto al ejecutable.

---

## ¿Por qué es tan pequeño y rápido?

Las páginas se generan en franjas horizontales directamente en el mapa de bits de la ventana, con un único hilo serializado para PDFium y descarte explícito de renders obsoletos. El razonamiento completo y las mediciones están en [docs/architecture.md](https://github.com/CyberGems/CyberPDF/blob/main/docs/architecture.md).

---

## ¿Al combinar PDF se conservan los marcadores o resaltados?

No. La combinación usa `FPDF_ImportPages` de PDFium, que conserva contenido vectorial, fuentes, imágenes, tamaños y rotaciones sin añadir dependencias, pero no une el índice del documento (marcadores) ni los resaltados locales guardados en `%LOCALAPPDATA%\CyberPDF\annotations.json`.
