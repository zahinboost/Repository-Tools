# ⚡ Zahin Boost — Repository Tools

Colección curada de utilidades portables, oficiales y de bajo nivel utilizadas por el ecosistema **Zahin Boost** para diagnóstico, ajuste de latencia, limpieza y optimización de hardware en Windows.

---

## 🛠️ Herramientas incluidas

### 🎮 GPU y Drivers

| Herramienta | Función principal | Nivel de riesgo |
| :--- | :--- | :---: |
| **`DDU.exe`** | Desinstalación limpia de drivers de video (NVIDIA / AMD / Intel) sin rastros en el registro. | 🟢 Bajo |
| **`NVCleanstall_1.19.0.exe`** | Instalación personalizada y sin telemetría de drivers NVIDIA. | 🟢 Bajo |
| **`MorePowerTool_Setup.exe`** | Ajuste avanzado de límites de potencia, frecuencias y voltajes en GPUs AMD. | 🔴 Avanzado |

### ⚡ Latencia, Interrupciones y CPU

| Herramienta | Función principal | Nivel de riesgo |
| :--- | :--- | :---: |
| **`MSI_Mode_Utility_V3.exe`** | Activación de *Message Signaled Interrupts (MSI)* y prioridad de interrupción en dispositivos PCIe. | 🟡 Medio |
| **`intPolicy_x64.exe`** | Asignación de afinidad de interrupciones (GPU / Red / USB) a núcleos físicos específicos. | 🟡 Medio |
| **`LatencyMon.exe`** | Diagnóstico en tiempo real de latencia DPC/ISR y detección de drivers problemáticos. | 🟢 Bajo |

### 🧹 Limpieza, Seguridad y Sistema

| Herramienta | Función principal | Nivel de riesgo |
| :--- | :--- | :---: |
| **`BleachBit_Portable.exe`** | Limpieza profunda de archivos temporales, cachés del sistema y rastros innecesarios. | 🟢 Bajo |
| **`WizTree64.exe`** | Escáner ultrarrápido de espacio en disco para localizar archivos pesados en segundos. | 🟢 Bajo |
| **`MBSetup.exe`** | Instalador oficial de Malwarebytes para detección y limpieza profunda de amenazas. | 🟢 Bajo |
| **`StartIsBack.exe`** | Reemplazo nativo y liviano para el menú Inicio y la barra de tareas de Windows. | 🟢 Bajo |
| **`Microsoft Store Installer.exe`** | Reinstalación rápida de Microsoft Store y dependencias UWP en sistemas recortados. | 🟢 Bajo |
| **`Office_ODT.zip`** | Herramienta oficial de implementación de Microsoft Office limpia y sin bloatware. | 🟢 Bajo |
| **`DefenderRemover.exe`** | Eliminación completa de Windows Defender y servicios asociados de seguridad. | 🔴 Avanzado |


### 🔍 Monitoreo y Diagnóstico (Hardware & Sysinternals)

| Herramienta | Función principal | Nivel de riesgo |
| :--- | :--- | :---: |
| **`HWiNFO64.exe`** | Monitoreo detallado en tiempo real de sensores, temperaturas, voltajes y *thermal throttling*. | 🟢 Bajo |
| **`Hard Disk Sentinel.exe`** | Diagnóstico S.M.A.R.T., estado de salud y temperatura de unidades SSD y NVMe. | 🟢 Bajo |
| **`Autoruns.exe`** | Control total de entradas de inicio automático, servicios, tareas programadas y drivers. | 🟡 Medio |
| **`Process Explorer.exe`** | Administrador de tareas avanzado para inspeccionar hilos, consumo de CPU y handles. | 🟢 Bajo |
| **`tcpview64.exe`** | Monitor en vivo de conexiones TCP/UDP activas y puertos abiertos por proceso. | 🟢 Bajo |
| **`Everything.exe`** | Indexador y buscador instantáneo de archivos en todo el sistema con consumo mínimo. | 🟢 Bajo |

---

## ⚠️ Aviso de uso
* **Punto de restauración:** Se recomienda crear un punto de restauración antes de modificar políticas de interrupción (`intPolicy`), modo MSI o componentes del sistema (`DefenderRemover`).
* **Integridad:** Todos los ejecutables están empaquetados desde sus fuentes oficiales para despliegue directo mediante CDN.
