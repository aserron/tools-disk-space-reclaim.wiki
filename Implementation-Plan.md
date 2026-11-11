# Plan de Implementación: `space-reclaim` (Go 1.26.5 CLI/TUI)

## Objetivo
Construir **`space-reclaim`**, una utilidad nativa en **Go 1.26.5** alojada en `E:\aserron\tools\disk\space-reclaim` que consolida todos los diagnósticos, auditorías y etapas de recuperación de espacio en disco ejecutados en esta sesión (+ integración con Docker y VHDX compaction). La herramienta escanea concurrentemente el sistema y permite elegir interactivamente (o por flags CLI) qué etapas e ítems específicos ejecutar y cuáles omitir.

---

## Arquitectura y Flujo de Ejecución

```mermaid
flowchart TD
    CLI["cmd/space-reclaim & internal/cli\nFlags: --scan, --interactive, --stages, --risk, --dry-run, --yes"]
    REG["internal/stage/registry\nCatálogo de 6 Stages Modulares"]
    SCAN["internal/scanner (Worker Pool Concurrente)\nEscanea tamaños reales sin límite MAX_PATH 260"]
    TUI["internal/ui (TUI Selector Interactivo & Reportes ANSI)\nPermite marcar/desmarcar Stages e Ítems individuales"]
    EXEC["internal/runner (Command & Elevated PS1 Runner)\nSoporta Dry-Run, streaming y chequeo de Admin"]

    CLI --> REG
    REG --> SCAN
    SCAN --> TUI
    TUI --> EXEC
```

---

## Revisión Requerida del Usuario

> [!IMPORTANT]
> **Ejecución por Issues Secuenciales**
> El trabajo está dividido en **8 Issues independientes y verificables**, comenzando por el **Issue #1 (Ground-Up Architecture, File Layout & Conventions)**. Cada Issue deja el repositorio compilando y con tests pasando (`go test ./...`).
> - Confirma si estás de acuerdo con el desglose de los 8 Issues o si prefieres que ejecutemos primero únicamente el **Issue #1** para que lo revises antes de avanzar al Issue #2, o todos en secuencia verificada.

> [!CAUTION]
> **Restricciones de Seguridad Incorporadas por Diseño**
> 1. **Windows Reserved Storage (`DISM /Set-ReservedStorageState`)**: Excluido permanentemente de cualquier acción de limpieza; solo se informa en modo lectura dentro de la auditoría del sistema.
> 2. **Modo Seguro por Defecto**: Sin flags destructivos, `space-reclaim` escanea primero y muestra el selector interactivo con el tamaño exacto recuperable antes de tocar un solo byte.
> 3. **Compaction de VHDX (`Optimize-VHD` / `diskpart`)**: Siempre verifica que `wsl --shutdown` haya liberado los locks antes de compactar `ext4.vhdx` o `docker_data.vhdx`.

---

## Desglose del Trabajo en Issues

### Issue #1: Ground-Up Foundation — File Layout, Folder Structure, Conventions & Core Contracts
**Objetivo:** Establecer los cimientos del proyecto siguiendo las convenciones de [`E:\aserron\tools\video\re-compressor`](file:///E:/aserron/tools/video/re-compressor), inicializar Git, definir la estructura de paquetes y declarar las interfaces base (`Stage`, `TargetItem`, `ScanResult`, `ExecResult`, `RiskLevel`).

#### Estructura de Directorios (`E:\aserron\tools\disk\space-reclaim`)
```text
E:\aserron\tools\disk\space-reclaim\
├── .gitignore
├── go.mod                          # module spacereclaim (go 1.26.5)
├── main.go                         # Root entrypoint wrapper -> cmd/space-reclaim
├── README.md                       # Documentación de arquitectura, convenciones y uso
├── scripts\
│   └── build.ps1                   # Ejecuta `go test ./... -v` y compila `space-reclaim.exe` (-ldflags="-s -w")
├── cmd\
│   └── space-reclaim\
│       └── main.go                 # Invoca cli.Execute() y os.Exit()
└── internal\
    ├── app\
    │   └── app.go                  # Orquestador principal del ciclo Scan -> Select -> Execute -> Summary
    ├── cli\
    │   └── cli.go                  # Parsing de flags, ayuda y modos de operación
    ├── model\
    │   ├── types.go                # Contratos: Stage, TargetItem, RiskLevel, DriveStats, ActionFunc
    │   └── format.go               # Formateadores humanos (GB/MB, barras de progreso, colores ANSI)
    ├── fsutil\
    │   ├── walk.go                 # Cálculo ultrarrápido concurrente de directorios (long-path safe, sin seguir symlinks/junctions)
    │   ├── drive.go                # Espacio libre/usado en C:\ y E:\ vía Win32 GetDiskFreeSpaceExW
    │   └── walk_test.go            # Unit tests de escaneo de archivos y directorios
    ├── sys\
    │   ├── runner.go               # Ejecución de procesos (pwsh, wsl, docker, dism, diskpart) con DryRun y UTF-16LE decode para wsl.exe
    │   ├── admin.go                # Detección de privilegios de Administrador y auto-elevación opcional
    │   └── runner_test.go          # Tests con MockRunner para garantizar seguridad en DryRun
    ├── ui\
    │   ├── table.go                # Renderizado de tablas de diagnóstico y comparativa Antes/Después de discos
    │   └── selector.go             # Selector interactivo en terminal por categoría e ítem individual
    └── stages\
        ├── registry.go             # Registro central de todos los stages disponibles
        ├── wsl.go                  # Stage 1: WSL2 Distros (caches internas, fstrim, VHDX compact, move a E:\, unregister)
        ├── docker.go               # Stage 2: Docker Engine Prune (Invoke-DockerCleanup.ps1) + docker_data.vhdx compact
        ├── devcache.go             # Stage 3: Dev Caches (npm, pnpm, uv, pip, hatch, yarn) & Temp/Updaters (Squirrel, Ollama, Temp, RecycleBin)
        ├── installers.go           # Stage 4: OEM/Driver Unpack Folders (C:\SWSetup, C:\Drivers, HP Downloads) & Instaladores pesados en Downloads
        ├── toolchains.go           # Stage 5: Duplicados de IDEs/Toolchains (JetBrains antiguos, NVM viejos, Rubies duplicados, Chrome AI models)
        └── system.go               # Stage 6: Auditoría de Sistema (VSS, WinSxS DISM cleanup, Reserved Storage [Read-Only], SQL dumps & node_modules)
```

#### Convenciones de Ingeniería (Ground Rules)
1. **Zero-Bloat / Stdlib-First:** Igual que en [`re-compressor`](file:///E:/aserron/tools/video/re-compressor/go.mod), priorizamos la librería estándar de Go 1.26.5 (`os`, `path/filepath`, `sync`, `context`, `syscall`, `flag`) para lograr compilación instantánea, cero dependencias frágiles y un binario único ligero (`space-reclaim.exe`).
2. **Inyección de `sys.Runner`:** Ningún stage ejecuta `exec.Command` directamente; todos reciben una interfaz `sys.Runner`. Esto garantiza que `--dry-run` y los tests unitarios jamás borren archivos ni ejecuten comandos destructivos por accidente.
3. **Niveles de Riesgo Explícitos (`RiskLevel`):**
   - `RiskSafe` (Verde): Cachés regenerables (`npm`, `uv`, `pip`, `Temp`, `apt clean`, `fstrim`).
   - `RiskModerate` (Amarillo): Compactación de VHDX (`wsl --shutdown` + `Optimize-VHD`), desinstalación de versiones secundarias de NVM/JetBrains, `WinSxS` cleanup, instaladores `.exe`/`.msi` en `Downloads`.
   - `RiskDestructive` (Rojo — nunca seleccionado por defecto): `wsl --unregister`, volúmenes de Docker (`-IncludeVolumes`), traslado de distro WSL (`wsl --manage --move`), borrado de dumps `.sql` o `node_modules` de proyectos.
4. **Line Endings & Paths:** CRLF en archivos de repositorio y soporte nativo para rutas largas de Windows (`\\?\` / Go `os.Root` / `filepath.WalkDir` saltando `os.ModeSymlink` y ReparsePoints).

#### Archivos a Crear en Issue #1
- #### [NEW] [go.mod](file:///E:/aserron/tools/disk/space-reclaim/go.mod)
- #### [NEW] [.gitignore](file:///E:/aserron/tools/disk/space-reclaim/.gitignore)
- #### [NEW] [internal/model/types.go](file:///E:/aserron/tools/disk/space-reclaim/internal/model/types.go)
- #### [NEW] [internal/model/format.go](file:///E:/aserron/tools/disk/space-reclaim/internal/model/format.go)
- #### [NEW] [scripts/build.ps1](file:///E:/aserron/tools/disk/space-reclaim/scripts/build.ps1)

---

### Issue #2: Fast Concurrent Disk Scanner, Drive Telemetry & Safe Command Runner
**Objetivo:** Implementar el motor de medición rápida de espacio y el ejecutor de comandos del sistema (incluyendo decodificación UTF-16LE para `wsl.exe` y verificación de Administrador).

#### Archivos a Crear en Issue #2
- #### [NEW] [internal/fsutil/drive.go](file:///E:/aserron/tools/disk/space-reclaim/internal/fsutil/drive.go)
  Consulta instantánea de capacidad total, espacio usado y espacio libre en `C:\` y `E:\` mediante `kernel32.dll` (`GetDiskFreeSpaceExW`), permitiendo mostrar el delta exacto de GB recuperados antes y después de la ejecución.
- #### [NEW] [internal/fsutil/walk.go](file:///E:/aserron/tools/disk/space-reclaim/internal/fsutil/walk.go)
  Worker pool en Go con `filepath.WalkDir` concurrente que:
  - Ignora errores de permisos (`IgnoreInaccessible`).
  - Salta *Reparse Points* / Junctions / Symlinks (`d.Type()&os.ModeSymlink != 0` y atributos de reparse point de Windows) para no contar doble ni entrar en bucles.
  - No sufre el bug de 260 caracteres (`MAX_PATH`) de `Scripting.FileSystemObject`.
- #### [NEW] [internal/sys/runner.go](file:///E:/aserron/tools/disk/space-reclaim/internal/sys/runner.go)
  Interfaz `Runner` con implementaciones `OSRunner` y `DryRunRunner`:
  - Helper `RunPS(ctx, script)` para invocar `pwsh -NoProfile -NonInteractive -Command ...`
  - Helper `RunWSL(ctx, distro, user, bashCmd)` que ejecuta `wsl -d <distro> -u <user> -- bash -c "..."` sin colgarse por `sudo`.
  - Helper `RunWSLHost(ctx, args...)` que convierte automáticamente la salida UTF-16LE de `wsl.exe` a UTF-8 limpio.
- #### [NEW] [internal/sys/admin.go](file:///E:/aserron/tools/disk/space-reclaim/internal/sys/admin.go)
  Detecta si el proceso actual tiene token elevado de Administrador (requerido para `Optimize-VHD`, `vssadmin`, `Dism.exe` y `C:\Windows\Temp`) y marca qué ítems requieren elevación.
- #### [NEW] [internal/fsutil/walk_test.go](file:///E:/aserron/tools/disk/space-reclaim/internal/fsutil/walk_test.go) & [internal/sys/runner_test.go](file:///E:/aserron/tools/disk/space-reclaim/internal/sys/runner_test.go)

---

### Issue #3: Stage 1 (WSL2 Lifecycle) & Stage 2 (Docker Engine + VHDX Compaction)
**Objetivo:** Implementar los dos stages de virtualización que más espacio suelen retener en `C:\` y `E:\`.

#### Archivos a Crear en Issue #3
- #### [NEW] [internal/stages/wsl.go](file:///E:/aserron/tools/disk/space-reclaim/internal/stages/wsl.go)
  - Enumera todas las distros registradas en `HKCU:\Software\Microsoft\Windows\CurrentVersion\Lxss` (nombre, `BasePath`, ruta y tamaño en GB de `ext4.vhdx`).
  - **Ítems seleccionables generados dinámicamente por distro:**
    1. *Internal WSL Cache & Logs Cleanup* (`RiskSafe`): mide y limpia `/tmp/.trash`, `~/.cache` (`ms-playwright`, `uv`, `JetBrains`, `google-chrome`, `Homebrew`, `pnpm`, `node-gyp`, `typescript`, `prisma`), `.deb` locales en `/var/cuda-repo-*`, `apt-get clean`, `journalctl --vacuum-time=3d`, y binarios antiguos de `~/.vscode-remote-containers/bin` (conservando siempre el build más reciente).
    2. *Fstrim & VHDX Compaction* (`RiskModerate`, Admin): ejecuta `fstrim -v /`, corre `wsl --shutdown`, espera liberación del lock y compacta `ext4.vhdx` con `Optimize-VHD -Mode Full` (con fallback automático a `diskpart` siguiendo la lógica de [`wsl_compactor.ps1`](file:///E:/repos/tools/WSL-VHDX-Compact/wsl_compactor.ps1)).
    3. *Relocate Distro to `E:\Docker\<Distro>`* (`RiskDestructive`, opt-in): ofrece mover distros que aún estén en `C:\` hacia `E:\` usando `wsl --manage <Distro> --move`.
- #### [NEW] [internal/stages/docker.go](file:///E:/aserron/tools/disk/space-reclaim/internal/stages/docker.go)
  - Detecta el estado de Docker Desktop y mide el tamaño de `E:\Docker\DockerDesktopWSL\DockerDesktopWSL\disk\docker_data.vhdx` (o ruta en `C:\` si aplica).
  - **Ítems seleccionables:**
    1. *Docker Report & Safe Prune* (`RiskSafe`): invoca [`E:\aserron\tools\bcht\Invoke-DockerCleanup.ps1`](file:///E:/aserron/tools/bcht/Invoke-DockerCleanup.ps1) con `-Prune -Force` (contenedores detenidos, redes sin uso, imágenes dangling y BuildKit cache).
    2. *Docker Deep Prune* (`RiskDestructive`, opt-in): invoca `Invoke-DockerCleanup.ps1 -Full -IncludeVolumes -Force`.
    3. *Compact `docker_data.vhdx`* (`RiskModerate`, Admin): ejecuta `wsl --shutdown` y compacta `docker_data.vhdx` vía `Optimize-VHD` / `diskpart` siguiendo el runbook de [`DOCKER_VM_DISK_TROUBLESHOOTING.md`](file:///E:/Docker/DockerDesktopWSL/DockerDesktopWSL/disk/DOCKER_VM_DISK_TROUBLESHOOTING.md).

---

### Issue #4: Stage 3 (Dev Caches & Temp/Updaters) & Stage 4 (OEM Drivers & Stale Installers)
**Objetivo:** Implementar los limpiadores de cachés de desarrollo en Windows, carpetas temporales de actualizadores y paquetes de drivers/instaladores olvidados.

#### Archivos a Crear en Issue #4
- #### [NEW] [internal/stages/devcache.go](file:///E:/aserron/tools/disk/space-reclaim/internal/stages/devcache.go)
  Escanea en paralelo y permite elegir individualmente:
  - `npm-cache` (`AppData\Local\npm-cache`)
  - `pnpm-cache` & store (`AppData\Local\pnpm-cache` + `pnpm store prune`)
  - `uv-cache` (`AppData\Local\uv\cache`)
  - `hatch-cache` (`AppData\Local\hatch\cache`)
  - `yarn-cache` (`AppData\Local\Yarn\Cache`)
  - `pip-cache` (`AppData\Local\pip\cache`)
  - `SquirrelTemp` (`AppData\Local\SquirrelTemp`)
  - `Ollama Staged Updates` (`AppData\Local\Ollama\updates_v2`)
  - `Windows User Temp & C:\tmp & C:\OneDriveTemp` (`AppData\Local\Temp`, `C:\tmp`, `C:\OneDriveTemp`)
  - `Recycle Bin (C:\ & E:\)` (`Clear-RecycleBin`)
- #### [NEW] [internal/stages/installers.go](file:///E:/aserron/tools/disk/space-reclaim/internal/stages/installers.go)
  Escanea y permite elegir:
  - Carpetas OEM de desempaquetado de drivers: `C:\SWSetup`, `C:\Drivers`, `Downloads\HP Downloads`.
  - Instaladores huérfanos en `Downloads` (`*.exe`, `*.msi`, `*.iso`, `*.zip` mayores a un umbral configurable, por defecto `> 100 MB`), listando cada archivo con su tamaño y antigüedad para que el usuario decida cuáles borrar.

---

### Issue #5: Stage 5 (IDE/Toolchain Duplicates) & Stage 6 (System Audit, WinSxS & Project Bloat)
**Objetivo:** Detectar versiones duplicadas o antiguas de IDEs/lenguajes y auditar el almacenamiento oculto del sistema operativo y proyectos locales.

#### Archivos a Crear en Issue #5
- #### [NEW] [internal/stages/toolchains.go](file:///E:/aserron/tools/disk/space-reclaim/internal/stages/toolchains.go)
  - **JetBrains IDEs & Caches:** detecta instalaciones en `C:\Program Files Dev\JetBrains\*`, cachés en `AppData\Local\JetBrains\*`, `AppData\Roaming\JetBrains\*` y `acp-agents`. Identifica versiones antiguas o sin uso.
  - **NVM for Windows (`C:\nvm4w\nvm`):** detecta la versión activa (`node -v`) y lista las versiones secundarias instaladas con su tamaño para desinstalación opcional.
  - **Ruby Installations:** detecta instalaciones fuera del árbol activo de `rbenv` (`C:\ProgramData\rvm`, `C:\Ruby*`, versiones obsoletas en `C:\Ruby-on-Windows`).
  - **Browser On-Device Models & Snapshots:** detecta `Chrome\User Data\OptGuideOnDeviceModel` y `Snapshots`.
- #### [NEW] [internal/stages/system.go](file:///E:/aserron/tools/disk/space-reclaim/internal/stages/system.go)
  - **Diagnóstico de Sistema (Read-Only Telemetry):**
    - Volume Shadow Copies (`vssadmin list shadowstorage`)
    - Windows Reserved Storage (`Get-WindowsReservedStorageState` — **estrictamente solo lectura**, nunca se deshabilita)
    - `pagefile.sys`, `hiberfil.sys`, NTFS USN Journal y Windows Search Index (`Windows.edb`).
  - **Acciones Seleccionables:**
    - `WinSxS Component Store Cleanup` (`Dism.exe /Online /Cleanup-Image /StartComponentCleanup`, `RiskModerate`, Admin).
    - `VSS Shadow Copy Trim` (opcional si supera el 1%).
    - `Project Bloat Scanner` (`C:\projects`): localiza dumps `.sql`/`.bak` pesados y directorios `node_modules` antiguos (ordenados por tamaño y fecha de última modificación) como ítems `RiskDestructive` opt-in.

---

### Issue #6: Interactive TUI Selector & CLI Flags Interface
**Objetivo:** Construir la experiencia de usuario en terminal (modo reporte tabular y modo interactivo con selección granular por Stage o por Ítem) y la interfaz de línea de comandos.

#### Archivos a Crear en Issue #6
- #### [NEW] [internal/ui/table.go](file:///E:/aserron/tools/disk/space-reclaim/internal/ui/table.go)
  Renderiza:
  - Panel de estado de discos (`C:\` y `E:\` con barras de uso y GB libres).
  - Tabla de auditoría agrupada por Stage con código de color por `RiskLevel`, tamaño recuperable estimado y requisito de Admin.
  - Resumen final comparativo (**Espacio Antes vs. Después** y total de GB liberados).
- #### [NEW] [internal/ui/selector.go](file:///E:/aserron/tools/disk/space-reclaim/internal/ui/selector.go)
  Menú interactivo en consola que permite:
  - Seleccionar por **Presets rápidos**: `[1] Safe Only (Cachés y Temp)`, `[2] Safe + Moderate (Incluye VHDX compact & Driver unpacks)`, `[3] Selección personalizada Stage por Stage / Ítem por Ítem`, `[4] Solo Reporte (Salir sin cambios)`.
  - Dentro de la selección personalizada, activar/desactivar cada ítem individual (ej. elegir `npm-cache` pero omitir `uv-cache`, o elegir compactar `Ubuntu` pero no moverlo).
- #### [NEW] [internal/cli/cli.go](file:///E:/aserron/tools/disk/space-reclaim/internal/cli/cli.go) & [internal/app/app.go](file:///E:/aserron/tools/disk/space-reclaim/internal/app/app.go)
  Soporte completo de flags CLI:
  ```text
  space-reclaim [flags]

  Flags:
    --scan, -s           Solo escanear y mostrar el reporte detallado de espacio recuperable (no modifica nada)
    --interactive, -i    Modo interactivo para elegir qué stages/ítems ejecutar (default si no se pasan acciones)
    --stages string      Lista separada por comas de stages a incluir: wsl,docker,devcache,installers,toolchains,system,all
    --risk string        Nivel máximo de riesgo en modo automático: safe (default), moderate, destructive
    --dry-run, -n        Simular la ejecución mostrando los comandos exactos sin borrar ni modificar nada
    --yes, -y            Ejecutar sin pedir confirmación interactiva los stages filtrados por --stages y --risk
    --min-size int       Tamaño mínimo en MB para listar instaladores o carpetas en el reporte (default 50)
  ```

---

### Issue #7: Build Pipeline, Unit Tests & End-to-End Dry-Run Verification
**Objetivo:** Compilar `space-reclaim.exe`, ejecutar la suite de pruebas unitarias y verificar el escaneo real del sistema en modo `--scan` y `--dry-run`.

#### Archivos a Crear / Verificar en Issue #7
- #### [NEW] [cmd/space-reclaim/main.go](file:///E:/aserron/tools/disk/space-reclaim/cmd/space-reclaim/main.go) & [main.go](file:///E:/aserron/tools/disk/space-reclaim/main.go)
- #### [NEW] [internal/stages/registry_test.go](file:///E:/aserron/tools/disk/space-reclaim/internal/stages/registry_test.go)
- Ejecución de [`scripts\build.ps1`](file:///E:/aserron/tools/disk/space-reclaim/scripts/build.ps1) para generar `E:\aserron\tools\disk\space-reclaim\space-reclaim.exe`.

---

### Issue #8: Documentation (`README.md`), `$PROFILE` Alias & Git Commits
**Objetivo:** Documentar la herramienta, registrar el comando global en tu perfil de PowerShell y dejar el repositorio Git limpio con historial estructurado.

#### Archivos a Crear / Modificar en Issue #8
- #### [NEW] [README.md](file:///E:/aserron/tools/disk/space-reclaim/README.md)
  Documentación completa de uso, arquitectura, stages incluidos y ejemplos.
- #### [MODIFY] [Microsoft.PowerShell_profile.ps1](file:///C:/Users/andre/Documents/PowerShell/Microsoft.PowerShell_profile.ps1)
  Agregar función `Invoke-SpaceReclaim` y alias `space-reclaim` (y `sreclaim`) **antes** del bloque `# DO NOT MODIFY -- coreutils`:
  ```powershell
  # Disk Space Reclaim & Audit CLI (E:\aserron\tools\disk\space-reclaim)
  function Invoke-SpaceReclaim {
      & "E:\aserron\tools\disk\space-reclaim\space-reclaim.exe" @args
  }
  Set-Alias -Name space-reclaim -Value Invoke-SpaceReclaim
  Set-Alias -Name sreclaim -Value Invoke-SpaceReclaim
  ```

---

## Plan de Verificación

### Automated Tests
```powershell
Set-Location "E:\aserron\tools\disk\space-reclaim"
.\scripts\build.ps1
```
Verifica que:
1. Todos los tests unitarios (`internal/fsutil`, `internal/sys`, `internal/stages`) pasen (`PASS`).
2. El binario `E:\aserron\tools\disk\space-reclaim\space-reclaim.exe` se compile sin warnings.

### Manual & Dry-Run Verification
1. **Verificación de Ayuda (`--help`):**
   ```powershell
   E:\aserron\tools\disk\space-reclaim\space-reclaim.exe --help
   ```
2. **Verificación de Escaneo en Vivo (`--scan`):**
   ```powershell
   E:\aserron\tools\disk\space-reclaim\space-reclaim.exe --scan
   ```
   Comprobar que reporta correctamente el estado de `C:\` y `E:\`, las distros WSL (`Ubuntu` en `E:\Docker\Ubuntu`), el VHDX de Docker (`docker_data.vhdx`), las cachés de desarrollo y la auditoría de sistema.
3. **Verificación de Simulación (`--dry-run`):**
   ```powershell
   E:\aserron\tools\disk\space-reclaim\space-reclaim.exe --stages all --risk moderate --dry-run --yes
   ```
   Confirmar que imprime el plan de comandos sin modificar ningún archivo.
