[English](Installation-and-Setup) · **Español**

# Instalación y configuración

## Requisitos del sistema

| Requisito | Mínimo |
|---|---|
| **Sistema operativo** | Windows 10 de 64 bits o posterior |
| **Arquitectura** | x64 |
| **Procesador** | Doble núcleo a 2 GHz o equivalente |
| **Memoria** | 2 GB |
| **Espacio en disco** | ~150 MB |
| **Entorno de ejecución** | Ninguno (compilación autocontenida) |
| **Privilegios** | Usuario estándar |

---

## Instalar

1. Descarga el último instalador desde [Versiones](https://github.com/CyberGems/CyberPDF/releases/latest).
2. Ejecuta `CyberPDF-Setup-{version}.exe`. No necesita permisos de administrador y ofrece establecer CyberPDF como lector de PDF predeterminado (marcado por defecto).
3. Inicia CyberPDF. La compilación publicada es autocontenida, así que no hace falta el runtime de .NET.

---

## Versión portátil

Descarga `CyberPDF-v{version}-Portable-win-x64.zip`, descomprímela en cualquier carpeta y ejecuta `CyberPDF.exe`. La publicación incluye un archivo vacío `portable.marker`: los ajustes, resaltados y logs se guardan junto al ejecutable, así que la carpeta puede viajar en un USB. Borra ese archivo (o usa el instalador) para una instalación por usuario, donde los datos viven en `%LOCALAPPDATA%\CyberPDF`.

---

## Windows SmartScreen

Windows puede avisar la primera vez que ejecutes el instalador porque la app no está firmada digitalmente. Es habitual en una app sin certificado de pago. Verifica el checksum SHA-256 de las notas de la versión, inspecciona el código público si lo deseas y consulta la [política de firma de código](https://github.com/CyberGems/.github/blob/main/CODE_SIGNING.md). Cuando Smart App Control está activado, Windows rechaza programas sin firmar.

---

## Ajustes iniciales

- Elige el tema Predeterminado, Gris o Claro.
- Cambia entre inglés, español, alemán, francés, italiano y portugués de Brasil desde Ajustes.
- Configura CyberPDF como lector de PDF predeterminado desde Ajustes o el instalador.
- Abre Ajustes (`Ctrl+,`) y usa el buscador de la cabecera (`Ctrl+F`) para encontrar opciones por nombre, descripción, sección u opción.
- Abre un PDF con `Ctrl+O`, arrástralo a la ventana o pasa una ruta por línea de comandos.
