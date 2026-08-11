<div align="center">

<br/>

```
  ██████╗ ██████╗ ██████╗ ███████╗██╗   ██╗████████╗██╗██╗     ███████╗
 ██╔════╝██╔═══██╗██╔══██╗██╔════╝██║   ██║╚══██╔══╝██║██║     ██╔════╝
 ██║     ██║   ██║██║  ██║█████╗  ██║   ██║   ██║   ██║██║     ███████╗
 ██║     ██║   ██║██║  ██║██╔══╝  ██║   ██║   ██║   ██║██║     ╚════██║
 ╚██████╗╚██████╔╝██████╔╝███████╗╚██████╔╝   ██║   ██║███████╗███████║
  ╚═════╝ ╚═════╝ ╚═════╝ ╚══════╝ ╚═════╝    ╚═╝   ╚═╝╚══════╝╚══════╝
```

**Gaming PC Optimization Suite — Windows 11**

[![Release](https://img.shields.io/github/v/release/codeizanami/codeUtils?style=flat-square&color=6366f1&labelColor=0d0d0f&label=versión)](https://github.com/codeizanami/codeUtils/releases)
[![Platform](https://img.shields.io/badge/plataforma-Windows%2011%20Pro-6366f1?style=flat-square&labelColor=0d0d0f)](https://github.com/codeizanami/codeUtils)
[![License](https://img.shields.io/badge/licencia-Apache%202.0-6366f1?style=flat-square&labelColor=0d0d0f)](https://www.apache.org/licenses/LICENSE-2.0)
[![Made in Spain](https://img.shields.io/badge/hecho%20en-España%20🇪🇸-6366f1?style=flat-square&labelColor=0d0d0f)](https://codeizanami.es)

<br/>

> Tweaks de rendimiento, limpieza de bloatware e instalador de apps para Windows 11.<br/>
> **Una sola herramienta. Sin código expuesto. Sin instalador.**

<br/>

**[⬇ Descargar .exe](https://github.com/codeizanami/codeUtils/releases/latest)** · **[🌐 Web del proyecto](https://codeizanami.es)** · **[📦 codeOS](https://codeOS.codeizanami.es)**

<br/>

</div>

---

## ¿Qué es codeUtils W11?

**codeUtils W11** es la versión de codeUtils adaptada específicamente para **Windows 11**. Incluye todos los tweaks de la versión W10 más un conjunto de optimizaciones exclusivas de W11: VBS, HPET, Copilot, menú contextual clásico, Teams integrado y más.

Distribuida como un único `.exe` autocontenido, no requiere instalación, no expone su código fuente y se auto-eleva a administrador al ejecutarse.

```
  codeUtils_W11.exe  →  doble clic  →  listo
  ─────────────────────────────────────────────
  sin instalador · sin dependencias · sin código fuente
```

> ¿Usas Windows 10? Consulta **[codeUtils W10](https://github.com/codeizanami/codeUtils)**.

---

## Descarga

> **El código fuente no está disponible públicamente.**
> codeUtils W11 se distribuye exclusivamente como binario compilado.

```
  Última versión estable → Releases → codeUtils_W11.exe
```

[![Descargar](https://img.shields.io/badge/⬇%20%20Descargar%20codeUtils_W11.exe-6366f1?style=for-the-badge&labelColor=0d0d0f)](https://github.com/codeizanami/codeUtils/releases/latest)

---

## Módulos disponibles

codeUtils W11 está organizado en **pestañas** con módulos seleccionables individualmente, con 4 perfiles predefinidos: **Estándar**, **Mínimo**, **Limpio** y **Máximo**.

### ⚙️ Tweaks — Optimización del sistema

Los tweaks se clasifican por impacto con un sistema de colores:

| Color | Nivel | Tipo de cambio |
|:---:|:---:|:---|
| 🔴 | **ALTO** | Kernel, GPU priority, CPU scheduling, pagefile |
| 🟡 | **MEDIO** | Red, servicios, drivers, bloatware |
| 🟢 | **BAJO** | Privacidad, telemetría, limpieza visual |

**Rendimiento**
- `🔴` Prioridad CPU/GPU via MMCSS · Win32PrioritySeparation · Core Parking OFF
- `🔴` Plan de energía **Ultimate Performance** — óptimo para W11
- `🔴` SvcHostSplitThresholdInKB ajustado a la RAM del sistema
- `🔴` Memoria y paginación — DisablePagingExecutive, LargeSystemCache
- `🔴` SysMain / Superfetch — desactivado en SSDs rápidos
- `🔴` ⚠ **VBS (Virtualization Based Security)** — desactiva seguridad basada en virtualización, activa por defecto en W11. Hasta +15% en gaming. Solo para PCs gaming dedicados.
- `🔴` **HPET** — desactivado via bcdedit. Mayor impacto en W11 que en W10.
- `🟡` Fullscreen Optimizations (FSO) desactivado globalmente
- `🔴` ⚠ Mitigaciones Spectre/Meltdown — solo para uso personal estricto

**Red y Latencia**
- `🔴` TCP/IP Anti-Lag Suite — TcpAckFrequency, TCPNoDelay, CTCP, ECN, RSS
- `🟡` DNS Cloudflare 1.1.1.1 / 1.0.0.1 en todos los adaptadores
- `🟡` Teredo IPv6 desactivado · IPv4 preferido

**Privacidad y Telemetría**
- `🟡` Telemetría completa — AdvertisingInfo, DiagTrack, TIPC, InputPersonalization
- `🟢` **Copilot** — desactiva botón de taskbar y bloquea el servicio via GPO
- `🟢` Historial de actividad, rastreo de ubicación, Consumer Features
- `🟢` Debloat de Microsoft Edge via GPO · Telemetría de PowerShell 7

**Servicios**
- `🟡` DiagTrack, dmwappushservice, WSearch, XblAuthManager, MapsBroker → Disabled
- `🟡` Tareas programadas de diagnóstico — CEIP, DiskDiag, AppraiserReport
- `🟡` Apps en segundo plano, Storage Sense

**Bloatware W11**
- `🟡` Purga de apps W11 — Clipchamp, Teams Consumer, News, Solitaire, YourPhone, etc.
- `🟢` OneDrive — desinstalación completa + bloqueo GPO
- `🟢` **Widgets W11** — desactiva botón de taskbar via registro y política de grupo
- `🟢` **Teams Chat** — elimina el icono de chat integrado en la barra de tareas
- `🟡` ⚠ Componentes Xbox — **incompatible con Xbox Game Pass en PC.** Elimina XboxIdentityProvider, GamingApp y Xbox.TCUI. No actives este módulo si usas Game Pass.
- `🟢` ⚠ Windows AI / Recall — elimina Copilot app, CoreAI y deshabilita Recall

**Gaming — exclusivos W11**
- `🔴` Game DVR / Xbox Capture desactivado — elimina stuttering por captura en background
- `🟢` **Menú contextual clásico** — restaura el clic derecho completo de W10, sin el paso extra "Mostrar más opciones"
- `🟢` **Recomendaciones del menú inicio** — desactiva apps sugeridas del nuevo inicio de W11
- `🟢` **Snap Suggestions** — desactiva sugerencias de Snap Layout al pasar por maximizar
- `🟢` End Task directo desde la barra de tareas · Bloqueo de driver updates automáticos
- `🟢` WPBT desactivado

**Disco**
- `🟡` DisableLastAccess · EncryptPagingFile=0 · Limpieza de temporales y Prefetch
- `🟢` Limpieza de disco + DISM ResetBase

---

### 📦 Instalar Apps

Instalador integrado con catálogo de apps gaming via **winget**, agrupadas por categoría.

| Categoría | Apps destacadas |
|:---|:---|
| 🎮 Launchers | Steam, Epic Games, GOG, EA App, Ubisoft Connect, Battle.net |
| 🖥️ Rendimiento | MSI Afterburner, HWiNFO, GPU-Z, NVCleanstall, DDU, Process Lasso |
| 🎧 Comunicación | Discord, Vesktop, TeamSpeak 3 |
| 🕹️ Emuladores | Cemu, Dolphin, PCSX2, RPCS3, Prism Launcher |
| 🎬 Streaming | OBS Studio, Parsec |
| 🔒 Runtimes | VCRedist 2015+ x64/x86, DirectX, .NET 8 |

Incluye **buscador en tiempo real** y presets de selección rápida: `Gaming`, `Todo`, `Nada`.

---

### 🔄 Windows Update

Control total sobre Windows Update con advertencias claras sobre las implicaciones de desactivarlo.

> ⚠️ **Desactivar Windows Update expone el sistema a vulnerabilidades de seguridad.**
> Úsalo solo en PCs gaming dedicados que no sean tu máquina principal de trabajo.

- Desactivar — bloquea wuauserv, UsoSvc, WaaSMedicSvc via servicios y GPO
- Reactivar — revierte todos los cambios limpiamente
- Estado en tiempo real del servicio

### 🔑 Activación

Acceso directo al asistente de activación de Windows desde la propia app.

---

## Seguridad y uso

```
  ┌─────────────────────────────────────────────────────────────────┐
  │  codeUtils W11 se ejecuta con privilegios de Administrador.     │
  │  Crea un punto de restauración automáticamente antes de         │
  │  aplicar cualquier cambio (activado por defecto).               │
  │                                                                 │
  │  Los módulos marcados como ⚠ RIESGO muestran una advertencia    │
  │  de confirmación antes de ejecutarse.                           │
  │                                                                 │
  │  VBS y HPET requieren reinicio para aplicarse completamente.    │
  └─────────────────────────────────────────────────────────────────┘
```

**Requisitos**
- Windows 11 Pro
- No requiere instalación adicional
- Conexión a Internet para el instalador de apps (winget)

> **Aviso legal:** Este software se distribuye bajo la licencia [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0), que excluye expresamente cualquier garantía y limita la responsabilidad del autor. Úsalo bajo tu propia responsabilidad y criterio.

---

## Parte del proyecto codeOS

```
  codeOS
  ├── codeOS Gaming ISO    — Instalación desatendida de Windows 10 gaming
  ├── codeOS MAX           — Próximamente
  ├── codeUtils            — optimización para Windows 10
  └── codeUtils W11        — esta herramienta
```

**[🌐 codeizanami.es](https://codeizanami.es)** · **[📦 codeOS](https://codeOS.codeizanami.es)**

---

<div align="center">

*codeizanami · España · 2026*

</div>
