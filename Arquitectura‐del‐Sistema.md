# 🏛️ Arquitectura del Sistema

SQL-SafeBridge sigue **Clean Architecture** con 4 capas:

## Estructura Real
sql-safebridge/
├── main.py # Entrada + auto-instalador
├── presentation/ # UI Layer
│ ├── app_controller.py
│ ├── login_screen.py
│ ├── dashboard_screen.py
│ └── dialogs.py
├── application/ # Use Case Layer
│ ├── orchestrator.py
│ ├── backup_use_case.py
│ ├── restore_use_case.py
│ ├── restore_backup_use_case.py
│ └── validation_use_case.py
├── domain/ # Entity Layer
│ ├── entities.py
│ └── interfaces.py
├── infrastructure/ # Infrastructure Layer
│ └── sql_server_repository.py
├── shared/ # Shared Kernel
│ ├── config.py
│ └── logger.py
└── logs/ # Evidencias

## Flujo de Datos
Usuario → Dashboard → Orchestrator
├──→ BackupUseCase → SQL Server (BACKUP)
├──→ RestoreUseCase → SQL Server (RESTORE)
├──→ ValidationUseCase → SQL Server (CHECKDB)
└──→ Logger → logs/.log + logs/.json

## Patrones Utilizados

| Patrón | Aplicación |
|--------|-----------|
| **Repository** | `interfaces.py` → `sql_server_repository.py` |
| **Use Case** | Cada operación independiente |
| **Orchestrator** | `orchestrator.py` coordina el flujo |