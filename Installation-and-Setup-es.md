[English](Installation-and-Setup) · **Español**

# Instalación y configuración

---

## Instalar

1. Descarga el último instalador desde [Versiones](https://github.com/CyberGems/CyberPDF/releases/latest).
2. Ejecuta `CyberPDF-Setup-{version}.exe`. No necesita permisos de administrador y ofrece establecer CyberPDF como lector de PDF predeterminado (marcado por defecto).
3. Inicia CyberPDF. La compilación publicada es autocontenida, así que no hace falta el runtime de .NET.

---

## Versión portátil

Descarga `CyberPDF-{version}-Portable-win-x64.zip`, descomprímela en cualquier carpeta y ejecuta `CyberPDF.exe`. La app es totalmente autocontenida; los ajustes y resaltados se guardan por usuario en `%LOCALAPPDATA%\CyberPDF`.

---

## Windows SmartScreen

Windows puede avisar la primera vez que ejecutes el instalador porque la app no está firmada digitalmente. Es habitual en una app sin certificado de pago. Verifica el checksum SHA-256 de las notas de la versión, inspecciona el código público si lo deseas y consulta la [política de firma de código](https://github.com/CyberGems/.github/blob/main/CODE_SIGNING.md). Cuando Smart App Control está activado, Windows rechaza programas sin firmar.

---

## Ajustes iniciales

- Elige el tema Predeterminado, Gris o Claro.
- Cambia entre español e inglés desde Ajustes.
- Configura CyberPDF como lector de PDF predeterminado desde Ajustes o el instalador.
- Abre un PDF con `Ctrl+O`, arrástralo a la ventana o pasa una ruta por línea de comandos.
