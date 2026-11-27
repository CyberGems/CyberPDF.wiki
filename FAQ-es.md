[English](FAQ) · **Español**

# Preguntas frecuentes

---

## ¿Por qué Windows avisa sobre el instalador?

CyberPDF aún no está firmado digitalmente, así que Windows no tiene reputación del archivo y SmartScreen puede avisar la primera vez. El código es público y puedes inspeccionarlo. Consulta la [política de firma de código](https://github.com/CyberGems/.github/blob/main/CODE_SIGNING.md) y la [guía de instalación](Installation-and-Setup-es).

---

## ¿Dónde se guardan mis resaltados y marcadores?

En `%LOCALAPPDATA%\CyberPDF\annotations.json`, por documento. Son archivos locales. No hay cuenta ni servicio en la nube.

---

## ¿Puedo usar CyberPDF como lector de PDF predeterminado?

Sí. Abre Ajustes y activa la opción de lector predeterminado. El instalador también ofrece asociar los archivos `.pdf`.

---

## ¿Mantiene varios documentos abiertos?

Sí. Cada PDF se abre en una pestaña. Usa `Ctrl+Tab` para cambiar, `Ctrl+W` para cerrar una pestaña y `Ctrl+T` para abrir una pestaña de inicio.

---

## ¿Hay una versión portátil?

Sí. Descarga el ZIP portátil desde [Versiones](https://github.com/CyberGems/CyberPDF/releases/latest), descomprímelo y ejecuta `CyberPDF.exe`. Los ajustes se quedan junto al ejecutable.

---

## ¿Por qué es tan pequeño y rápido?

Las páginas se generan en franjas horizontales directamente en el mapa de bits de la ventana, con un único hilo serializado para PDFium y descarte explícito de renders obsoletos. El razonamiento completo y las mediciones están en [docs/architecture.md](https://github.com/CyberGems/CyberPDF/blob/main/docs/architecture.md).
