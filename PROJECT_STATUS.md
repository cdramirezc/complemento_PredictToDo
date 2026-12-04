# Estado del proyecto

**Repositorio original:** [EL-BID/PredictToDo](https://github.com/EL-BID/PredictToDo)

**Repositorio de trabajo (`origin`):** [cdramirezc/complemento_PredictToDo](https://github.com/cdramirezc/complemento_PredictToDo)

**Rama:** `trabajo/reproduccion`

**SHA base:** `986f0cccc35884c4f2b6273f4ebc862106932bae`

**Fecha de cierre del Hito 2A:** 2026-12-04

## Resumen de hitos

| Hito | Estado | Alcance |
|---|---|---|
| Hito 0 | Completado | Revisión inicial: estructura del repositorio, dependencias, datos y modelos, licencias y verificación general. |
| Hito 1 | Completado | Trazado estático de la predicción, semántica del transporte en el grafo, ventanas temporales, interpretación de MAE y de los 132 objetivos, y comprobaciones de reproducibilidad en CPU. |
| Hito 2A | Completado | Entorno local aislado para Windows/CPU, verificación de integridad de la muestra y prueba de `GConvGRU` desde un kernel de Jupyter. |
| Hito 2B | Pendiente | Ejecución de `notebooks/local_training_example.ipynb` y entrenamiento asociado. |

## Hito 2A — Entorno local Windows/CPU

### Plataforma

- Windows NT 10.0.26300, 64 bits.
- CPU Intel Core i5-1335U; sin GPU NVIDIA ni CUDA.
- Python 3.12.16 en un entorno virtual aislado `.venv` (`include-system-site-packages = false`).
- `uv` 0.13.12.
- `uv.lock` sin modificaciones; 280 paquetes resueltos.

### Comandos de instalación que funcionaron

```powershell
# uv, instalación de usuario y sin privilegios de administrador.
# Se usó una política de ejecución limitada al proceso; no se cambió la política persistente.
powershell -NoProfile -ExecutionPolicy Bypass -Command "Invoke-RestMethod https://astral.sh/uv/install.ps1 | Invoke-Expression"

# CPython 3.12 instalado por uv en el perfil del usuario.
uv python install 3.12

# PyTorch CPU y wheels precompilados de PyG para cp312-win_amd64.
uv pip install --python .venv\Scripts\python.exe torch==2.7.1
uv pip install --python .venv\Scripts\python.exe --no-build torch-scatter==2.1.2 torch-sparse==0.6.18 -f https://data.pyg.org/whl/torch-2.7.1+cpu.html

# Sincronización del resto del lock conservando los dos wheels de PyG.
uv sync --locked --all-groups --inexact `
  --no-build-package torch-scatter --no-build-package torch-sparse `
  --no-install-package torch-scatter --no-install-package torch-sparse

# Verificación de dependencias.
uv pip check --python .venv\Scripts\python.exe
```

El comando `uv sync --locked --all-groups` sin las opciones anteriores no es viable en este equipo: `uv.lock` registra únicamente `sdist` para `torch-scatter` y `torch-sparse`, por lo que intentaría compilarlos y fallaría al no haber compilador de C++ de MSVC. Por eso se instalan los wheels oficiales de PyG y se excluyen del sync. **No se debe volver a ejecutar un `uv sync` plano en esta `.venv`.**

### Excepción local: wheels de PyG

Los dos únicos paquetes que no coinciden con el binario exacto registrado en `uv.lock` son:

| Paquete | Versión instalada | Origen |
|---|---|---|
| `torch-scatter` | `2.1.2+pt27cpu` | Wheel oficial de PyG para `cp312-cp312-win_amd64`, serie PyTorch 2.7 CPU. |
| `torch-sparse` | `0.6.18+pt27cpu` | Wheel oficial de PyG para `cp312-cp312-win_amd64`, serie PyTorch 2.7 CPU. |

Índice utilizado: `https://data.pyg.org/whl/torch-2.7.1+cpu.html`.

### Versiones efectivas

| Componente | Versión |
|---|---|
| Python | 3.12.16 |
| torch | 2.7.1+cpu (`torch.version.cuda = None`, `cuda_available = False`) |
| torch-scatter | 2.1.2+pt27cpu |
| torch-sparse | 0.6.18+pt27cpu |
| torch-geometric | 2.6.1 |
| torch-geometric-temporal (distribución) | 0.56.1 |
| torch-geometric-temporal (`__version__` del módulo) | 0.54.0 (atributo desactualizado; la metadata de la distribución es 0.56.1) |
| numpy | 2.3.0 |
| h5py | 3.14.0 |

`uv pip check` informó que los 257 paquetes instalados son compatibles.

### Integridad de la muestra

Se recalcularon las huellas SHA-256 de los 21 archivos listados en `examples/bogota/manifest.json`:

| Métrica | Resultado |
|---|---|
| Entradas del manifiesto | 21 |
| Coincidencias | 21 |
| Discrepancias | 0 |
| Archivos faltantes | 0 |
| Archivos extra en `data/` | 0 |
| Suma de bytes | 45.746.325 (coincide con `package_bytes`) |

Los archivos se leyeron únicamente como bytes para el hash; no se deserializó ningún pickle ni se abrieron pesos.

### Prueba de `GConvGRU` desde Jupyter

Se registró un kernel dentro del propio entorno:

```powershell
.venv\Scripts\python.exe -m ipykernel install --prefix .venv --name predicttodo-venv --display-name "PredictToDo (.venv 3.12)"
```

El kernel se inició con el intérprete `.venv\Scripts\python.exe` y ejecutó un paso de `GConvGRU` sobre un grafo pequeño en CPU, sin entrenamiento:

- Grafo: 4 nodos y 8 aristas.
- Modelo: `GConvGRU(in_channels=3, out_channels=5, K=2)`, en modo `eval`.
- `sys.executable`: `.venv\Scripts\python.exe`.
- Forma de salida: `(4, 5)`.
- Dispositivo: `cpu`.
- Tipo de dato: `torch.float32`.
- Todos los valores finitos: `True`.

Jupyter quedó disponible en el mismo entorno con `ipykernel` 6.29.5, `notebook` 7.4.3 y `jupyterlab` 4.4.3.

## Hito 2B — Pendiente

- Ejecutar `notebooks/local_training_example.ipynb` con el kernel `predicttodo-venv`.
- Completar el entrenamiento y las comprobaciones asociadas.
- No se ejecutó el notebook ni se realizó entrenamiento durante el Hito 2A.

## Estado de Git al cierre del Hito 2A

- Rama: `trabajo/reproduccion`.
- HEAD: `986f0cccc35884c4f2b6273f4ebc862106932bae`.
- Árbol limpio; `.venv/` ignorado por `.gitignore`.
- `uv.lock` sin cambios.
- SHA-256 de `uv.lock`: `2E9E88BEFEF9E43DC478464693C5ECCAB6B0DE244643203D5A51D999F4384492`.
