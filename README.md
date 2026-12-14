# lpe — descargas

Aquí se publican los binarios de **lpe**, el programa de [localhost.pe](https://localhost.pe) para compartir tu localhost con una URL pública y segura.

Este repositorio solo tiene las descargas: el código de lpe no es público.

## Instalar

macOS y Linux:

```sh
curl -fsSL https://localhost.pe/instalar.sh | sh
```

Windows (PowerShell):

```powershell
irm https://localhost.pe/instalar.ps1 | iex
```

Desde la versión 0.5.2, lpe se actualiza solo. Para actualizar en el momento: `lpe update`.

Cada versión trae `checksums.txt` con la huella SHA-256 de cada archivo; el instalador y `lpe update` la comprueban antes de instalar.

Documentación: https://localhost.pe/docs

## Licencia

Copyright (c) 2026 Plataformas Digitales S.A.C. Todos los derechos reservados. Puedes descargar y usar lpe para conectarte a localhost.pe según sus [términos](https://localhost.pe/terminos). No está permitido modificarlo, descompilarlo ni redistribuirlo.
