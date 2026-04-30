# 🗄️ Módulos del Sistema

| Módulo | Archivo | Función |
|--------|---------|---------|
| **Autenticación** | `login_screen.py` | Conexión y verificación sysadmin |
| **Backup** | `backup_use_case.py` | BACKUP DATABASE con naming automático |
| **Restore** | `restore_backup_use_case.py` | RESTORE con WITH MOVE a sandbox |
| **Validación** | `validation_use_case.py` | DBCC CHECKDB |
| **Orquestador** | `orchestrator.py` | Coordina flujo completo |
| **Dashboard** | `dashboard_screen.py` | GUI con consola de eventos |
| **Diálogos** | `dialogs.py` | Modales de configuración |
| **Logging** | `logger.py` | Evidencias .log + .json |
| **Repositorio** | `sql_server_repository.py` | Implementación pyodbc |
| **Entidades** | `entities.py`, `interfaces.py` | Modelos y contratos |