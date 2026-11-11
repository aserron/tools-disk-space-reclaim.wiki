# Walkthrough: `space-reclaim` (Go 1.26.5 CLI/TUI)

## Resumen del Proyecto
Se construyó **`space-reclaim`** desde cero (*ground-up*) en [`E:\aserron\tools\disk\space-reclaim`](file:///E:/aserron/tools/disk/space-reclaim), siguiendo las convenciones de tus herramientas en Go 1.26.5 y consolidando todas las etapas de diagnóstico, limpieza y compactación ejecutadas en esta sesión (+ integración con Docker y VHDX compaction).

- **Repositorio Local:** [`E:\aserron\tools\disk\space-reclaim`](file:///E:/aserron/tools/disk/space-reclaim)
- **Repositorio Remoto:** `git@github.com:aserron/tools-disk-space-reclaim.git`
- **Binario Compilado:** [`E:\aserron\tools\disk\space-reclaim\space-reclaim.exe`](file:///E:/aserron/tools/disk/space-reclaim/space-reclaim.exe)
- **Comandos Globales en PowerShell (`$PROFILE`):** `space-reclaim` y `sreclaim`

---

## Historial de Commits Agrupados por Issue de GitHub

| Commit | GitHub Issue | Alcance | Archivos Incluidos |
| :--- | :--- | :--- | :--- |
| `4ea3e73` | **Closes #2** | Fundación del proyecto: estructura, convenciones y contratos centrales | [`.gitignore`](file:///E:/aserron/tools/disk/space-reclaim/.gitignore), [`go.mod`](file:///E:/aserron/tools/disk/space-reclaim/go.mod), [`types.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/model/types.go), [`format.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/model/format.go), [`model_test.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/model/model_test.go), [`build.ps1`](file:///E:/aserron/tools/disk/space-reclaim/scripts/build.ps1) |
| `e7d5c3b` | **Closes #1** | Escáner concurrente, telemetría de discos y ejecutor seguro de comandos | [`drive.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/fsutil/drive.go), [`walk.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/fsutil/walk.go), [`walk_test.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/fsutil/walk_test.go), [`admin.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/sys/admin.go), [`runner.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/sys/runner.go), [`runner_test.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/sys/runner_test.go) |
| `264382d` | **Closes #3** | Implementar stages de WSL2 y Docker con limpieza y compactación de VHDX | [`vhdx_helper.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/stages/vhdx_helper.go), [`wsl.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/stages/wsl.go), [`docker.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/stages/docker.go) |
| `cbf0687` | **Closes #9** | Implementar stages de cachés de desarrollo, temporales e instaladores | [`devcache.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/stages/devcache.go), [`installers.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/stages/installers.go) |
| `3fcf1fe` | **Closes #8** | Implementar auditoría de toolchains, sistema y proyectos | [`toolchains.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/stages/toolchains.go), [`system.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/stages/system.go), [`registry.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/stages/registry.go), [`registry_test.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/stages/registry_test.go) |
| `cb8ba27` | **Closes #6** | Crear selector TUI, tablas de diagnóstico y flags de CLI | [`table.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/ui/table.go), [`selector.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/ui/selector.go), [`selector_test.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/ui/selector_test.go), [`app.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/app/app.go), [`cli.go`](file:///E:/aserron/tools/disk/space-reclaim/internal/cli/cli.go) |
| `77e39cf` | **Closes #5** | Verificar pipeline de build, pruebas y ejecución DryRun end-to-end | [`cmd/space-reclaim/main.go`](file:///E:/aserron/tools/disk/space-reclaim/cmd/space-reclaim/main.go), [`main.go`](file:///E:/aserron/tools/disk/space-reclaim/main.go) |
| `bca496f` | **Closes #4, #7** | Documentar la herramienta y configurar alias de PowerShell | [`README.md`](file:///E:/aserron/tools/disk/space-reclaim/README.md), [`Microsoft.PowerShell_profile.ps1`](file:///C:/Users/andre/Documents/PowerShell/Microsoft.PowerShell_profile.ps1#L351-L356) |

---

## Cómo Usar `space-reclaim`

En cualquier terminal de PowerShell (o ejecutando `E:\aserron\tools\disk\space-reclaim\space-reclaim.exe`):

```powershell
# 1. Modo interactivo completo (escanea los 6 stages y abre el selector TUI)
space-reclaim
# o su alias corto:
sreclaim

# 2. Solo reporte de auditoría (no modifica nada)
space-reclaim --scan

# 3. Escaneo e interacción filtrando stages específicos
space-reclaim --stages wsl,docker,devcache

# 4. Simulación Dry-Run de todos los ítems Safe y Moderate
space-reclaim --stages all --risk moderate --dry-run --yes

# 5. Ejecución directa no interactiva de cachés seguras
space-reclaim --stages devcache --risk safe --yes
```

### Controles del Selector Interactivo TUI
Cuando ejecutas `space-reclaim` sin `--scan` ni `--yes`, tras mostrar la tabla numerada puedes escribir:
- **`1,3,5-8`**: Alterna (`[x]` / `[ ]`) ítems específicos o rangos de ítems por número.
- **`stage:wsl`** (o `stage:docker`, `stage:devcache`, `stage:installers`, `stage:toolchains`, `stage:system`): Alterna todos los ítems de un stage completo.
- **`s`**: Selecciona únicamente el preset **Safe** (cachés regenerables y temporales).
- **`m`**: Selecciona **Safe + Moderate** (incluye compactación de VHDX y limpieza de componentes).
- **`a`** / **`n`**: Seleccionar todo / Deseleccionar todo.
- **`d`**: Ejecutar los ítems marcados en modo **Dry-Run** (simulación).
- **`r`**: Ejecutar los ítems marcados y mostrar la comparativa **Antes vs. Después** de las unidades `C:\` y `E:\`.
- **`q`**: Salir sin realizar ningún cambio.
