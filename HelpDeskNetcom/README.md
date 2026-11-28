# NETCOM | Portal de Soporte TI y Control de Inventario de Hardware

Aplicación de escritorio desarrollada en **Java Swing** orientada a la gestión de mesa de ayuda (Help Desk) y auditoría automatizada de activos informáticos para la operación multi-sede de la **Clínica Girón** (Sede Principal, PAS Nuevo Girón y PAS Malpaso), bajo la identidad corporativa de **NETCOM Ingeniería S.A.S.**

---

## 1. Arquitectura del Proyecto

El sistema sigue el patrón arquitectónico **MVC (Modelo - Vista - Controlador)** combinado con una arquitectura visual de **marco único (`JFrame` + `CardLayout`)**, evitando la apertura de múltiples ventanas independientes y manteniendo bajo el consumo de memoria RAM en equipos de consultorio (`RNF-02` y `RNF-09`).

### Estructura de Paquetes (`src/`)

    HelpDeskNetcom/
    ├── README.md
    └── src/
        ├── module-info.java
        ├── com.netcom.conexion/        # (Próxima fase) Gestión de conexión JDBC hacia MySQL
        ├── com.netcom.controlador/     # (Próxima fase) Operaciones CRUD y consultas preparadas (DAO)
        ├── com.netcom.modelo/          # Clases entidad (espejo del futuro esquema relacional)
        │   ├── Comentario.java
        │   ├── Equipo.java
        │   ├── Ticket.java
        │   └── Usuario.java
        ├── com.netcom.recursos/        # Activos gráficos institucionales
        │   └── logo netcom.png
        ├── com.netcom.utilidades/      # Lógica transversal reutilizable
        │   ├── CatalogoClinica.java    # Catálogo unificado de 44 áreas/consultorios (3 sedes)
        │   ├── GestorImagenes.java     # Escalado centralizado de imágenes (SCALE_SMOOTH)
        │   ├── RecolectorInventario.java # Agente real de hardware vía PowerShell CIM/WMI
        │   └── ValidadorArchivos.java  # Validación de peso (5 MB) y firma binaria (Magic Bytes)
        └── com.netcom.vista/           # Interfaces gráficas (Swing / WindowBuilder)
            ├── ventanaPrincipal.java   # Contenedor maestro (CardLayout + memoria de navegación)
            ├── BarraSuperior.java      # Encabezado corporativo reutilizable con perfil y sesión
            ├── PanelLogin.java
            ├── PanelRecuperarAcceso.java
            ├── PanelSolicitudEnviada.java
            ├── PanelCreacionUsuario.java
            ├── PanelUsuarioCreado.java
            ├── PanelBandejaTickets.java
            ├── PanelRegistroTicket.java
            ├── PanelTicketCreado.java
            ├── PanelDetallesTicket.java
            ├── PanelPerfilUsuario.java
            ├── PanelBandejaGlobal.java
            ├── PanelTicketResuelto.java
            ├── PanelExportarTickets.java
            ├── PanelInformeExportado.java
            ├── PanelInventario.java
            ├── PanelDashboard.java
            ├── PanelAdministracionUsuarios.java
            ├── PanelEliminarUsuario.java
            └── PanelUsuarioEliminado.java

---

## 2. Stack Tecnológico y Requisitos de Entorno

* **Lenguaje:** Java SE 21
* **Interfaz Gráfica:** Java Swing + WindowBuilder (Eclipse IDE)
* **Sistema Operativo Objetivo:** Windows 10 Pro / Windows 11 Pro (64 bits) — `RNF-45`
* **Auditoría de Hardware:** `ProcessBuilder` + PowerShell `Get-CimInstance` / `Get-PhysicalDisk` + `java.net.NetworkInterface` (ejecución asíncrona con `SwingWorker`)
* **Persistencia (Fase Actual vs. Siguiente):** En memoria (prototipo funcional completo) -> **MySQL 8.x + Conector JDBC**

### Paleta Corporativa (`RNF-23`)
| Uso | Código Hex | Descripción |
| :--- | :--- | :--- |
| Fondo de lienzo | `#F4F9FB` | Blanco hielo institucional |
| Barra superior / Títulos | `#2B3990` | Azul índigo NETCOM |
| Botones principales / Acentos | `#0095D9` | Azul cyan NETCOM |
| Estados positivos / Resueltos | `#8BC53F` | Verde NETCOM |

---

## 3. Mapa de Módulos y Pantallas Implementadas

### Módulo 1: Autenticación y Recuperación de Acceso
* **`PanelLogin` (Pantalla 1):** Validación de campos vacíos, mensaje genérico de rechazo (`RF-01`), alternancia visible/oculto (`RF-03`) y bloqueo al 5.º intento fallido consecutivo (`RF-04`).
* **`PanelRecuperarAcceso` (Pantalla 4) y `PanelSolicitudEnviada` (Pantalla 5):** Validación de usuario, cédula y área clínica (`RF-09`), evitando solicitudes pendientes duplicadas y enviando el registro directo a la bandeja de TI.

### Módulo 2: Administración de Usuarios y Perfil
* **`PanelAdministracionUsuarios` (Pantalla 17):** Organizado en dos pestañas:
  1. *Directorio de Colaboradores:* Búsqueda en vivo (`RF-12`), creación, edición precargada (`RF-15`) e inhabilitación lógica (`RF-17`).
  2. *Solicitudes de Recuperación:* Aprobación por TI, generación de código temporal aleatorio de un solo uso válido por 30 minutos (`RF-10`) y simulación de correo institucional (`RF-11`).
* **`PanelCreacionUsuario` (Pantalla 2) y `PanelUsuarioCreado` (Pantalla 3):** Formulario completo de 10 campos (`RF-13`) con validación de cédula/usuario únicos (`RF-14`) y longitud mínima de contraseña (`RF-05`).
* **`PanelEliminarUsuario` (Pantalla 19) y `PanelUsuarioEliminado` (Pantalla 20):** Flujo de confirmación para baja lógica conservando el historial de tickets (`RF-17`).
* **`PanelPerfilUsuario` (Pantalla 10):** Datos laborales del colaborador y totalizadores en vivo de sus tickets propios (`RF-18`).

### Módulo 3 y 4: Mesa de Ayuda (Vista Solicitante)
* **`PanelBandejaTickets` (Pantalla 6):** Aislamiento estricto por solicitante conectado (`RF-24` y `RNF-32`), buscador en vivo y contadores automáticos.
* **`PanelRegistroTicket` (Pantalla 7) y `PanelTicketCreado` (Pantalla 8):** Autocompletado de datos del solicitante (`RF-19`), selector de las 44 áreas/consultorios (`CatalogoClinica`) y carga de evidencias `.jpg`, `.jpeg`, `.png` y `.pdf` hasta 5 MB con verificación de firma binaria (*Magic Bytes*, `RF-21` y `RNF-37`).
* **`PanelDetallesTicket` (Pantalla 9):** Expediente diferenciado por rol: el solicitante consulta notas públicas, abre evidencias adjuntas y puede **reabrir** un caso resuelto justificando el motivo (`RF-27`).

### Módulo 5: Operación TI y Exportación
* **`PanelBandejaGlobal` (Pantalla 11):** Vista unificada de las tres sedes (8 columnas), filtros avanzados, autoasignación (`RF-31`) y acceso a gestión completa.
* **`PanelDetallesTicket` (Vista TI) y `PanelTicketResuelto` (Pantalla 12):** Permite registrar **Notas Internas** invisibles para el solicitante (`RF-35`), vincular equipos del inventario (`RF-33`), ajustar prioridad con justificación (`RF-32`) y exigir solución documentada antes de resolver (`RF-36`).
* **`PanelExportarTickets` (Pantalla 13) y `PanelInformeExportado` (Pantalla 14):** Parametrización de reportes por rango de fechas, área clínica, estado y formato (`.xlsx` / `.pdf`) (`RF-52`).

### Módulo 7 y 8: Inventario Automatizado y Dashboard Gerencial
* **`PanelInventario` (Pantalla 15):** Dos pestañas integradas:
  1. *Escáner Local:* Ejecuta `RecolectorInventario` en segundo plano (`SwingWorker`) leyendo en tiempo real placa base, serial, UUID, CPU, RAM, discos SSD/HDD, SO, hostname e IP/MAC (`RF-44`, `RF-45`).
  2. *Directorio de Equipos:* Tabla filtrable por sede y los 5 estados de sincronización (`RF-47`, `RF-51`), con hoja de vida y sincronización automática sin duplicar activos (`RF-48`).
* **`PanelDashboard` (Pantalla 16):** Cálculo dinámico de tiempo promedio de resolución (`RF-54`), almacenamiento consumido por evidencias en MB (`RF-56`), **Ranking Top 5** de áreas con más fallos (`RF-57`) y gráfica comparativa quincenal (*Abiertos vs. Resueltos*) con rotación automática de meses.

---

## 4. Credenciales de Prueba (Prototipo en Memoria)

| Rol | Usuario | Contraseña | Vista Inicial |
| :--- | :--- | :--- | :--- |
| **Administrador de TI** | `admin` | `Admin123*` | Bandeja Global + Inventario + Dashboard + Usuarios |
| **Ingeniero de Soporte** | `ingeniero` | `Soporte123*` | Bandeja Global + Inventario + Dashboard |
| **Usuario Solicitante (Médico)** | `medico` | `Clinica123*` | Bandeja Personal (Fermin López) |
| **Usuario Solicitante (Médico)** | `karen` | `Clinica123*` | Bandeja Personal (Karen Rueda) |

---

## 5. Registro de Cambios (Changelog)

* **v0.1 — Base y Autenticación:** Configuración de `ventanaPrincipal` (`CardLayout`), `GestorImagenes`, `PanelLogin` y `BarraSuperior` reutilizable.
* **v0.2 — Flujo de Usuarios y Recuperación:** Implementación de creación, confirmación, recuperación de acceso y memoria de navegación (`pantallaAnterior` / `pantallaInicioRol`).
* **v0.3 — Mesa de Ayuda y Bandeja Global:** Creación de bandejas filtradas por rol, registro de incidencias, confirmación de ticket, expediente de detalles, perfil institucional y flujo de exportación con `CatalogoClinica`.
* **v0.4 — Inventario Real y Dashboard:** Desarrollo del agente `RecolectorInventario` (PowerShell CIM/WMI + `SwingWorker`), `PanelInventario` con consola de auditoría y `PanelDashboard` con gráfica quincenal y Top 5.
* **v0.5 — Validación de Evidencias, Modelo MVC y Mejoras Operativas:** Creación de `ValidadorArchivos` (*Magic Bytes* + 5 MB), paquete `com.netcom.modelo`, formulario `RF-13` completo, diferenciación por rol en `PanelDetallesTicket`, Directorio de Equipos en vivo y Bandeja de Solicitudes de Recuperación con códigos de 30 minutos.

---

## 6. Próxima Fase (Hoja de Ruta — Persistencia MySQL)

1. Diseño del Modelo Entidad-Relación (MER) y script DDL (`usuarios`, `sedes`, `areas`, `equipos`, `tickets`, `comentarios`, `evidencias`, `solicitudes_recuperacion`, `bitacora_auditoria`).
2. Implementación de `com.netcom.conexion.Conexion` (JDBC MySQL).
3. Implementación de los controladores DAO en `com.netcom.controlador` usando `PreparedStatement` (`RNF-30`) y cifrado de contraseñas con hash seguro (`RNF-33`).
4. Exportación real de reportes en `.xlsx` (Apache POI) y `.pdf` (OpenPDF / iText) y cierre de sesión automático por inactividad (`RF-02`).