# 🗺️ Roadmap del Proyecto

## Visión General
MARZO 2026 ABRIL 2026 MAYO 2026 JUNIO 2026 JULIO 2026
│ │ │ │ │
▼ ▼ ▼ ▼ ▼
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│ FASE 1 │──▶│ FASE 2 │──▶│ FASE 3 │──▶│ FASE 4 │──▶│ CIERRE │
│Fundamentos│ │Core Engine│ │Validación│ │Integración│ │y Entrega │
│ ✅ │ │ 🔄 │ │ ⏳ │ │ ⏳ │ │ ⏳ │
└──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘


---

## Fase 1: Fundamentos ✅ COMPLETADO
**10/03/2026 – 04/04/2026**

| Hito | Estado |
|------|:------:|
| Estructura del repositorio (ramas main/develop) | ✅ |
| Clean Architecture (4 capas) | ✅ |
| Conexión SQL Server vía pyodbc | ✅ |
| Login Screen con customtkinter | ✅ |
| Dashboard Screen | ✅ |
| Sistema de Logging (.log + .json) | ✅ |
| Auto-instalador de dependencias | ✅ |
| Documentación inicial (FD01) | ✅ |

---

## Fase 2: Core Engine 🔄 EN PROGRESO
**07/04/2026 – 02/05/2026**

| Hito | Estado |
|------|:------:|
| Backup Use Case (`backup_use_case.py`) | ✅ |
| Restore Use Case (`restore_use_case.py`) | ✅ |
| Restore Backup Use Case (`restore_backup_use_case.py`) | ✅ |
| Validation Use Case (`validation_use_case.py`) | ✅ |
| Orchestrator (`orchestrator.py`) | ✅ |
| Diálogos UI (`dialogs.py`) | ✅ |
| Infraestructura Terraform (`main.tf`) | 🔄 |
| CI/CD con GitHub Actions | 🔄 |

---

## Fase 3: Validación y Evidencias ⏳ PENDIENTE
**05/05/2026 – 30/05/2026**

| Hito |
|------|
| DBCC CHECKDB integrado al flujo |
| Validaciones comparativas (conteos, tablas críticas) |
| Marcado "Validado" / "No Validado" |
| Historial de ejecuciones en dashboard |
| Terraform validado (apply/destroy) |

---

## Fase 4: Integración y Pulido ⏳ PENDIENTE
**02/06/2026 – 20/06/2026**

| Hito |
|------|
| Flujo end-to-end completo |
| Suite de pruebas unitarias |
| UI pulida |
| Wiki completa (11 páginas) |
| Empaquetado .exe |

---

## Cierre y Entrega ⏳ PENDIENTE
**23/06/2026 – 04/07/2026**

| Entregable |
|------------|
| Informes FD01-FD04 (MD + PDF) |
| Presentación + video |
| Código fuente final |
| Wiki actualizada |

---

## Milestones

| # | Milestone | Fecha | Estado |
|---|-----------|:-----:|:------:|
| M1 | Conexión y Backup funcionando | 02/04 | ✅ |
| M2 | Restore Sandbox funcionando | 02/05 | 🔄 |
| M3 | Validación DBCC + Evidencias | 30/05 | ⏳ |
| M4 | Flujo completo integrado | 20/06 | ⏳ |
| M5 | Entrega final | 04/07 | ⏳ |

---

## Versiones del Producto

| Versión | Nombre | Fecha | Características principales |
|---------|--------|:-----:|----------------------------|
| **v1.0** | Foundation | Jul 2026 | Backup FULL, Restore Test, DBCC CHECKDB, GUI, Logs .log/.json |
| **v1.1** | Enhanced | Sep 2026 | Backup Diferencial/Log, Compresión, Notificaciones |
| **v2.0** | Enterprise | Dic 2026 | Multi-servidor, Cifrado, Interfaz Web |

---

> 🔗 **Seguimiento en:** [GitHub Projects](https://github.com/UPT-FAING-EPIS/proyecto-si783-2026-i-u1-generar_backup_prueba_restauracion.git)
