# py-file-organizer

Organizador de archivos que mueve archivos a subdirectorios según su extensión. Versiones CLI y GUI disponibles.

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11%2B-blue)](https://python.org)

## Contenido

- [Características](#características)
- [Arquitectura](#arquitectura)
- [Stack](#stack)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Instalación](#instalación)
- [Uso](#uso)
- [Configuración](#configuración)
- [Tests / CI](#tests--ci)
- [Roadmap](#roadmap)
- [Licencia](#licencia)

## Características

- **Versión CLI** (`console/main.py`): organiza archivos desde terminal.
- **Versión GUI** (`gui/gui-version.py`): interfaz gráfica con Tkinter para seleccionar directorio.
- Agrupa archivos en carpetas nombradas según su extensión (`.pdf` → `pdf/`, `.jpg` → `jpg/`).
- Manejo seguro de duplicados (no sobrescribe archivos existentes).
- Reporte detallado de archivos movidos por extensión.
- Sin dependencias externas — solo standard library.

## Arquitectura

```mermaid
flowchart TD
  subgraph CLI
    A[console/main.py] --> B[organizar_por_extension]
    A --> C[imprimir_resumen]
  end
  subgraph GUI
    D[gui/gui-version.py] --> E[Selector de directorio Tkinter]
    E --> B
  end

  B --> F[os.scandir base_dir]
  F --> G{entry.is_file?}
  G -->|No| F
  G -->|Sí| H[Path.suffix]
  H --> I{Sin extensión?}
  I -->|Sí| F
  I -->|No| J[target_dir = base/extension]
  J --> K{archivo ya existe?}
  K -->|Sí| L[Aviso: no se mueve]
  K -->|No| M[shutil.move]
  M --> N[contador por extensión]
  L --> N
  N --> C
```

## Stack

- Python 3.11+ (standard library: `os`, `shutil`, `pathlib`, `tkinter`)
- GUI: Tkinter (incluido en Python)
- Linting: Ruff | Tests: pytest

## Estructura del repositorio

```
py-file-organizer/
├── console/
│   └── main.py             # Versión CLI
├── gui/
│   └── gui-version.py      # Versión con interfaz gráfica
├── tests/
│   └── test_smoke.py       # Tests de humo
├── pyproject.toml          # Configuración del proyecto
├── requirements.txt        # Sin dependencias de runtime (placeholder)
├── .env.example            # Variables de entorno placeholder
├── .github/workflows/ci.yml  # CI: Ruff + pytest
├── LICENSE
└── README.md
```

## Instalación

Requisitos: Python >= 3.11. Para la GUI, Tkinter (en Ubuntu/Debian: `sudo apt install python3-tk`).

```bash
git clone https://github.com/bi0punk/py-file-organizer.git
cd py-file-organizer
# Sin dependencias externas
```

## Uso

### CLI

Edita la variable `DIR_DESCARGAS` en `console/main.py` o pásala directamente:

```python
# console/main.py
DIR_DESCARGAS = "/ruta/al/directorio"  # <-- modifica aquí
```

```bash
python console/main.py
```

Ejemplo de ejecución:

```
[OK] Movido: 'documento.pdf' -> '/home/user/Descargas/pdf/'
[OK] Movido: 'foto.jpg' -> '/home/user/Descargas/jpg/'
[OK] Movido: 'script.py' -> '/home/user/Descargas/py/'

Archivos organizados con éxito.
Cantidad de archivos por extensión:
  jpg: 3 archivo(s)
  pdf: 1 archivo(s)
  py: 1 archivo(s)
```

### GUI

```bash
python gui/gui-version.py
```

Se abre una ventana. Haz clic en "Seleccionar Directorio", elige la carpeta y el programa organiza los archivos automáticamente.

## Configuración

No requiere variables de entorno. Modifica `DIR_DESCARGAS` en `console/main.py` para cambiar el directorio objetivo.

## Tests / CI

```bash
pip install pytest
python -m pytest tests/ -v
```

El workflow `.github/workflows/ci.yml` ejecuta Ruff linting y pytest en cada push y pull request:

```yaml
- name: Ruff check
  run: uv run ruff check .
- name: Pytest
  run: uv run pytest -q
```

## Roadmap

- [x] Versión CLI y versión GUI (Tkinter)
- [x] Agrupación por extensión y manejo seguro de duplicados
- [ ] No organiza archivos sin extensión
- [ ] CLI requiere editar el script para cambiar el directorio objetivo
- [ ] No soporta filtros por tipo de archivo ni expresiones regulares
- [ ] Argumento CLI `--path`, modo dry-run, deshacer operación, directorios anidados

## Licencia

MIT
