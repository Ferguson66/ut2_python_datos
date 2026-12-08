# UT2 — Gestión y análisis de datos con Python

El objetivo de esta unidad es aprender a trabajar con datos durante todo su ciclo de vida: guardarlos, recuperarlos, limpiarlos, transformarlos y analizarlos con Python.

En las prácticas se trabajará con archivos y bibliotecas como **pandas** y **NumPy** para explorar datos, prepararlos para su uso y obtener información útil. El archivo CSV incluido sirve como conjunto de datos de ejemplo.

## Estructura del proyecto

```text
ut2/
├── .github/
│   └── copilot-instructions.md  # Reglas para Copilot
├── .vscode/
│   └── settings.json            # Intérprete Python del proyecto
├── datos/
│   └── equipos.csv       # Datos de ejemplo para las prácticas
├── ejercicios/
│   └── ejercicio00_hola.py # Comprueba el intérprete activo
├── entorno_uv/           # Proyecto independiente gestionado con uv
├── resultados/           # Carpeta para guardar resultados generados
├── .venv/                # Entorno virtual local (se crea al configurar el proyecto)
├── .gitignore            # Archivos y carpetas que Git debe ignorar
├── README.md             # Guía del proyecto
└── requirements.txt      # Dependencias de Python
```

La carpeta `.venv/` se crea en la puesta en marcha y no se comparte con el repositorio. La carpeta `resultados/` está destinada a los archivos generados durante las prácticas.

## Requisitos

- Python 3 instalado y disponible desde la terminal.
- `pip`, incluido normalmente con Python.
- Git, si vas a clonar el repositorio.

## Puesta en marcha

Ejecuta estos pasos desde la carpeta raíz del proyecto (`ut2`).

### 1. Crear el entorno virtual

```bash
python -m venv .venv
```

El entorno virtual mantiene las dependencias del proyecto separadas de las del resto del sistema.

### 2. Activar el entorno virtual

**Windows — PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

**Windows — Símbolo del sistema:**

```bat
.venv\Scripts\activate.bat
```

**macOS o Linux:**

```bash
source .venv/bin/activate
```

Al activarlo, el nombre `.venv` suele aparecer al principio de la línea de comandos.

### 3. Instalar las dependencias

Con el entorno virtual activado, instala los paquetes indicados en [`requirements.txt`](requirements.txt):

```bash
python -m pip install -r requirements.txt
```

### 4. Comprobar la instalación

```bash
python -c "import numpy, pandas; print('Entorno preparado')"
```

Para comprobar qué intérprete ejecuta un script:

```powershell
.\.venv\Scripts\python.exe ejercicios\ejercicio00_hola.py
```

La ruta que imprime debe terminar en `.venv\Scripts\python.exe`. VS Code también
usa este intérprete como opción predeterminada para el espacio de trabajo.

Para salir del entorno virtual cuando termines, ejecuta:

```bash
deactivate
```

## Datos y prácticas

El archivo [`datos/equipos.csv`](datos/equipos.csv) se puede utilizar para practicar la carga, inspección, limpieza, transformación y análisis de datos con pandas.

Los scripts de Python se pueden ejecutar desde la raíz del proyecto con:

```bash
python nombre_del_script.py
```

Guarda los archivos de salida o los resultados generados en `resultados/`.

## Dependencias y `pip freeze`

`pip freeze` muestra las versiones exactas de los paquetes instalados en el
entorno activo, incluidas sus dependencias. Se puede guardar esa lista con
`python -m pip freeze > requirements.txt` y reproducirla después con
`python -m pip install -r requirements.txt`.

## Prueba con uv

La carpeta `entorno_uv/` contiene un proyecto separado creado con `uv init` y
`uv add pandas`. uv crea un entorno virtual para ese proyecto y registra sus
dependencias directas en `pyproject.toml`; además, guarda las versiones
resueltas en `uv.lock`.

La diferencia es que `venv` solo crea un entorno virtual y `pip` instala
paquetes dentro de él. Con ese flujo, hay que gestionar por separado la lista
de dependencias (por ejemplo, con `requirements.txt`). uv reúne la creación del
entorno, la instalación y la resolución reproducible de dependencias en una
sola herramienta; no reemplaza el aislamiento del entorno, sino que lo
automatiza junto con la gestión de paquetes.