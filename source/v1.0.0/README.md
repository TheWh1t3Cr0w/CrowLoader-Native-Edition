# CrowLoader Native Edition — v1.0.0 source / código fuente

Copyright © 2026 Wh1t3Cr0w. Licensed under [GNU GPLv3 (GPL-3.0-only)](../../LICENSE.md).

**Built with Apple Shortcuts. Powered by curiosity.**

## Español

Esta carpeta contiene el flujo de trabajo de las 265 acciones de la versión publicada **v1.0.0**, extraído de su archivo firmado, sin alterar la lógica, los parámetros, los identificadores internos ni los scripts. No incluye el contenedor de firma de Apple.

- `CrowLoader.Native.Edition.v1.0.0.plist`: representación XML legible y editable del flujo completo, incluidos sus scripts JavaScript y expresiones regulares.
- `CrowLoader.Native.Edition.v1.0.0.unsigned.shortcut`: plist binario original, extraído byte por byte del contenedor firmado; no está firmado para distribución.
- La [descarga oficial firmada](https://github.com/TheWh1t3Cr0w/CrowLoader-Native-Edition/releases/tag/v1.0.0) permanece intacta. Es la opción recomendada para usuarios finales.

Para modificar el flujo con la interfaz gráfica, importa el atajo oficial en Atajos y trabaja sobre una copia. Para reconstruir el XML editado y firmarlo en macOS, desde esta carpeta:

```sh
plutil -lint CrowLoader.Native.Edition.v1.0.0.plist
plutil -convert binary1 -o CrowLoader.dev.unsigned.shortcut CrowLoader.Native.Edition.v1.0.0.plist
shortcuts sign --mode anyone --input CrowLoader.dev.unsigned.shortcut --output CrowLoader.dev.signed.shortcut
```

La firma requiere las herramientas de Apple en macOS. El comando de conversión conserva la estructura del plist, pero no necesariamente los bytes del archivo binario original. La firma de una nueva copia puede generar otra huella. No se ha ejecutado de nuevo el atajo ni probado una firma nueva en esta verificación.

El código original contiene la identificación visual de la edición publicada. Los UUID son identificadores internos de las acciones y sus referencias. No se encontraron credenciales, correos personales, claves ni rutas de archivos locales en la revisión estática. Respeta los derechos de terceros sobre los contenidos y los permisos aplicables. Esta recomendación no añade restricciones a la GPLv3.

## English

This directory contains the full 265-action workflow of published **v1.0.0**, extracted from its signed file without changing logic, parameters, internal identifiers or scripts. The Apple signing container is not included.

- `CrowLoader.Native.Edition.v1.0.0.plist`: human-readable, editable XML representation of the full workflow, including JavaScript and regular expressions.
- `CrowLoader.Native.Edition.v1.0.0.unsigned.shortcut`: original binary plist, extracted byte-for-byte from the signed container; not signed for distribution.
- The [official signed download](https://github.com/TheWh1t3Cr0w/CrowLoader-Native-Edition/releases/tag/v1.0.0) is unchanged and remains the recommended option for end users.

To edit the workflow graphically, import the official shortcut into Apple Shortcuts and work on a copy. To convert edited XML and sign it on macOS, use the commands in the Spanish section above from this directory. Signing requires Apple's tools on macOS. Conversion preserves the plist structure, not necessarily the original binary bytes; signing a new copy may produce a different hash. No new runtime or signing test was performed during this verification.

The original source retains the published edition's visual attribution. UUIDs are internal action and reference identifiers. Static review found no embedded credentials, personal email addresses, keys or local file paths. Respect third-party media rights and applicable permissions. This guidance does not add restrictions to GPLv3.

## Verification / Verificación

- 265 actions / acciones.
- Parsed XML equals parsed original binary plist / igualdad estructural completa entre XML y plist binario original.
- The signed package matches the SHA-256 published in the release / el paquete firmado coincide con SHA-256 del lanzamiento.

| File / Archivo | SHA-256 |
| --- | --- |
| Official signed shortcut | `b6002d82d5d230e347b27b35ea0a84831474e99fa5e90f33474f944ec853f05b` |
| Original unsigned payload | `1f0ad451cda7e9a2f48f02ee92d73a92cbbb023087795b9f3a9bcf95e24222b5` |
| Readable XML plist | `398304d5fa1ad334f95c5b58e55a09a6bd0ee34a807e996c1a0fdf37e01ea1f1` |

Wh1t3Cr0w · **STAY HACK!**
