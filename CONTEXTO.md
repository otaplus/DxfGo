# CONTEXTO.md

## Estado de la documentación

Última revisión basada en el contenido de la rama `main` del repositorio.

## Qué es

DxfGo es una aplicación de escritorio multiplataforma CAD/CAM 2D / 2.5D para importar archivos DXF y generar código G seguro para CNC. Acepta una pieza DXF, permite configurar operaciones por capa y parámetros de mecanizado, previsualiza trayectorias, simula el recorrido y ejecuta una comprobación pre-vuelo antes de exportar el programa.

El nombre visible del producto es **CAD-CAM 2D CNC** y la versión declarada en `package.json` es **3.0.0**. La aplicación sustituyó una implementación anterior basada en Python + Tkinter y mantiene flujos y reglas equivalentes con un núcleo JavaScript sin dependencias nativas propias.

## Stack técnico

- **Lenguaje principal:** JavaScript.
- **Runtime:** Node.js 22.12 o superior con Electron.
- **Framework de escritorio:** Electron 45, con `contextIsolation`, `sandbox` y `nodeIntegration: false`.
- **Empaquetado:** electron-builder 26.
- **Renderer:** HTML, CSS y JavaScript sin framework de componentes.
- **Pruebas:** corredor propio sin framework externo, jsdom para el renderer y `npm test` como punto de entrada.
- **Geometría:** `dxf-parser` para leer DXF y `clipper-lib` para operaciones poligonales y offsets.
- **Idiomas:** archivos de texto propios en `locales/es.txt` y `locales/en.txt`.
- **Licencia:** MIT.

## Arquitectura

La aplicación sigue el modelo de procesos de Electron:

1. `src/main/main.js` es el proceso principal.
2. Mantiene el estado de la sesión: DXF cargado, configuración de capas, parámetros CAM, código generado y resultado de seguridad.
3. Ejecuta el núcleo CAD/CAM importado desde `src/shared`.
4. Expone operaciones mediante manejadores IPC con nombres `app:*`, `dxf:*`, `cam:*`, `file:*`, `clipboard:*`, `shell:*` y `language:*`.
5. `src/preload/preload.js` expone una API mínima llamada `window.api` al renderer mediante `contextBridge`.
6. `src/renderer` presenta la interfaz y no accede directamente al sistema de archivos ni al entorno Node.
7. El renderer solicita cargas DXF, previsualizaciones y generación al proceso principal; recibe datos normalizados y vuelve a pintar los lienzos.

### Flujo principal

```text
Usuario / menú nativo
        |
        v
Renderer (app.js)
        |
        | window.api.*
        v
Preload (contextBridge)
        |
        | IPC invoke / send
        v
Proceso principal (main.js)
        |
        +--> DxfLoader: DXF -> entidades normalizadas
        +--> GeometryProcessor: encadenado, anidado, offsets y pestañas
        +--> CAMEngine: trayectorias, pasadas Z y código G
        +--> PostProcessor: formato según el controlador
        +--> SafetyChecker: verificación pre-vuelo
        +--> Settings: persistencia de preferencias
```

## Organización del repositorio

```text
.github/workflows/   CI en Windows, macOS y Linux
build/               Recursos de iconos para electron-builder
docs/screenshots/    Capturas de la interfaz
examples/            DXF de ejemplo y programa G de referencia
locales/             Traducciones español e inglés
scripts/             Preparación de Electron, iconos y preview HTML
src/main/            Proceso principal de Electron y estado de sesión
src/preload/         Puente IPC seguro hacia el renderer
src/renderer/        Interfaz HTML/CSS/JS y lienzos de simulación
src/shared/          Núcleo CAD/CAM independiente del DOM
tests/               Pruebas del núcleo, proceso principal y renderer
package.json         Scripts, dependencias y configuración de distribución
package-lock.json    Dependencias reproducibles
```

## Archivos clave

### Entrada y empaquetado

- `package.json`: define la entrada `src/main/main.js`, los scripts npm, Electron, las dependencias y los objetivos de electron-builder para Windows, macOS y Linux.
- `package-lock.json`: bloquea las versiones exactas de las dependencias.
- `build/icon.png`: icono PNG usado por electron-builder.
- `build/icon.ico`: icono específico de Windows.
- `.github/workflows/ci.yml`: ejecuta `npm ci --ignore-scripts` y `npm test` sobre Node 22 en Ubuntu, Windows y macOS.

### Proceso principal

- `src/main/main.js`: crea la ventana, mantiene el estado, carga y valida parámetros, registra IPC, carga DXF, genera trayectorias y abre diálogos de guardar/exportar.
- `src/main/settings.js`: lee y escribe preferencias en `userData/settings.json`.
- `src/main/menu.js`: construye el menú nativo y emite acciones hacia el renderer.

### Preload

- `src/preload/preload.js`: única superficie de acceso disponible como `window.api`. Incluye carga DXF, previsualización, generación, guardado, portapapeles, carpetas de ejemplos y gestión de idioma.

### Núcleo compartido

- `src/shared/constants.js`: operaciones CAM, perfiles de postprocesador, modos de cero, parámetros y límites por defecto.
- `src/shared/dxf-loader.js`: lee DXF, normaliza entidades y expande bloques. Soporta `LINE`, `ARC`, `CIRCLE`, `LWPOLYLINE`, `POLYLINE`, `SPLINE`, `ELLIPSE` e `INSERT`, incluidos arreglos MINSERT.
- `src/shared/geometry.js`: encadena entidades en contornos, analiza anidado, ordena `Inside-First`, compensa radios y genera pestañas.
- `src/shared/polygon-ops.js`: operaciones poligonales usadas por la geometría, apoyadas en `clipper-lib`.
- `src/shared/cam-engine.js`: genera trayectorias, pasadas Z, estadísticas, simulación y código G completo.
- `src/shared/postprocessor.js`: aplica cabeceras y pies para GRBL/Candle, Mach3/Mach4, LinuxCNC, Marlin, láser/plasma y perfil ISO genérico.
- `src/shared/safety-check.js`: verifica movimientos rápidos seguros, husillo, avance de penetración, profundidad y retracción final.
- `src/shared/gcode-injector.js`: normaliza e inserta códigos modales alrededor de G00 y arcos sin alterar el análisis previo de seguridad.
- `src/shared/locales.js`: carga archivos `clave=valor`, aplica fallback español y resuelve traducciones.

### Renderer

- `src/renderer/index.html`: estructura completa de la interfaz.
- `src/renderer/styles.css`: tema oscuro y disposición de paneles, controles y lienzos.
- `src/renderer/app.js`: cableado de la interfaz, carga de DXF, formularios, generación, pestañas, menú, idioma y estados.
- `src/renderer/cad-view.js`: dibujo de piezas, cotas, cuadrícula, zoom, pan, cero pieza y trayectorias.
- `src/renderer/sim-view.js`: reproducción de movimientos, telemetría, barra de progreso, lista de bloques y controles de velocidad.
- `src/renderer/i18n.js`: aplica traducciones al DOM y gestiona atributos `data-i18n`.
- `src/renderer/util.js`: utilidades DOM, modales, debouncing y notificaciones.

### Localización y ejemplos

- `locales/es.txt`: español, idioma de referencia y fallback.
- `locales/en.txt`: traducción inglesa.
- `examples/ejemplo_pieza.dxf`: pieza cargada automáticamente al iniciar si está disponible.
- `examples/ejemplo.nc`: programa G generado de referencia.
- `docs/screenshots/`: capturas usadas en el README.

### Scripts

- `scripts/ensure-electron.js`: asegura o repara la instalación del binario de Electron.
- `scripts/build-preview.js`: genera una maqueta estática de la interfaz para abrir en navegador.
- `scripts/make-icon.py`: genera o prepara los iconos a partir de Pillow.

### Pruebas

- `tests/run-tests.js`: carga las tres suites y ejecuta el corredor.
- `tests/harness.js`: corredor mínimo con registro, comparaciones y resumen de errores.
- `tests/core.test.js`: cargador DXF, geometría, motor CAM, postprocesadores, seguridad, modo 2D y códigos modales.
- `tests/main.test.js`: ventana Electron, IPC, preload, sesión, diálogos, guardado, idioma y validación de parámetros con Electron simulado.
- `tests/renderer.test.js`: arranque, DXF, capas, generación, simulador, diálogos, parámetros, menú y cambio de idioma con jsdom.
- `tests/fixtures/dxf-builder.js`: constructor de DXF sintéticos para las pruebas del núcleo.

## Ejecución y desarrollo

Requisitos:

- Node.js 22.12 o superior.
- npm.
- Electron se descarga durante la instalación; no es necesario Python para ejecutar ni compilar la aplicación actual.

```bash
npm install
npm start
```

Comandos relevantes:

```bash
npm run dev          # Electron con herramientas de desarrollo
npm run preview:ui   # genera la maqueta estática en .cache/preview/
npm test             # ejecuta todas las pruebas
npm run pack         # paquete sin instalador en release/
npm run dist         # instalador para la plataforma actual
npm run dist:win     # NSIS y portable de Windows
npm run dist:mac     # DMG y ZIP de macOS
npm run dist:linux   # AppImage y deb de Linux
```

La aplicación carga automáticamente `examples/ejemplo_pieza.dxf` al iniciar si el archivo está disponible.

## Estado actual del trabajo

- La rama principal actual es `main` y contiene un proyecto funcional de escritorio Electron en versión 3.0.0.
- El núcleo ya implementa carga DXF, encadenado, anidado, compensación, cajeado, pestañas, pasadas Z, múltiples postprocesadores, simulación y comprobación de seguridad.
- Existe soporte explícito para modo 2D sin eje Z y para códigos modales antes/después de G00 y arcos.
- Español e inglés están completos y tienen paridad de claves verificable por pruebas.
- Hay una suite amplia con pruebas del cargador, geometría, motor CAM, postprocesador, seguridad, proceso principal, preload y renderer.
- GitHub Actions está configurado para probar cada push a `main` y cada pull request en Windows, macOS y Linux con Node 22.
- La última ejecución registrada de CI está marcada como exitosa.
- No hay issues ni pull requests abiertos registrados.
- La rama principal no está protegida según los metadatos disponibles, aunque CI ya existe.
- El historial reciente muestra que el trabajo reciente se centró en portar la aplicación de Python a Electron, añadir modo multilingüe y modo 2D/códigos modales, y añadir integración continua.

## Diagnóstico y riesgos conocidos

- Electron requiere una instalación correcta del binario nativo. El script `ensure-electron.js` y `npm run setup:electron` existen para recuperarse de instalaciones incompletas.
- `ELECTRON_RUN_AS_NODE` puede hacer que Electron arranque como Node y rompa el acceso a `requestSingleInstanceLock`; debe estar eliminado para ejecutar la aplicación.
- macOS y Linux deben empaquetarse idealmente en su propio sistema operativo para obtener binarios compatibles y firmados según sea posible.
- Electron 45 y el empaquetado requieren Node 22.12 o superior.
- Las pruebas usan mocks de Electron y jsdom; no sustituyen completamente la validación manual de una ventana real y de diálogos nativos.
- `DxfLoader` procesa el modelo 2D sobre XY y transforma las entidades en polilíneas; las splines racionales se tratan sin pesos.
- Las entidades DXF no soportadas se cuentan y se ignoran.
- Los valores recibidos por IPC se sanitizan en el proceso principal, pero la interfaz sigue dependiendo de que el renderer envíe la forma completa de la solicitud.

## Convenciones útiles para continuar

- Mantener la lógica CAD/CAM independiente del DOM dentro de `src/shared`.
- Mantener los diálogos nativos y el estado de sesión en `src/main`.
- Añadir cualquier operación nueva al flujo: `constants.js`, catálogos traducidos, validación en `main.js`, generación en `cam-engine.js` y pruebas.
- Añadir nuevas claves de traducción a ambos locales y mantener paridad exacta.
- Al cambiar parámetros o datos serializados, actualizar tanto las pruebas del proceso principal como las del renderer.
- Ejecutar `npm test` antes de cerrar cambios de núcleo o IPC.
- Usar `npm run preview:ui` para iterar rápidamente sobre la interfaz sin iniciar Electron.
