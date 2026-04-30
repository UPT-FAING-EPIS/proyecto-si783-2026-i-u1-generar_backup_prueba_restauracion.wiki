# 📖 Descripción del Proyecto

## 🎯 El Problema

Muchas organizaciones ejecutan backups manualmente en SSMS sin estandarización, sin pruebas de restauración y sin trazabilidad. Esto genera una **falsa sensación de seguridad**: existen archivos `.bak` pero nadie sabe si son restaurables.

## 💡 La Solución

**SQL-SafeBridge** automatiza el ciclo completo:
BACKUP FULL → RESTORE TEST (Sandbox) → DBCC CHECKDB → EVIDENCIA → LIMPIEZA

## 🎓 Objetivos

- Implementar **Clean Architecture** con 4 capas desacopladas
- Ejecutar **backups FULL** con nomenclatura automática (`BD_YYYYMMDD_HHMMSS_FULL.bak`)
- Realizar **restore test** en BD sandbox con `WITH MOVE`
- Validar integridad con **DBCC CHECKDB**
- Generar **evidencias** en formato `.log` y `.json`
- Implementar **limpieza automática** del entorno sandbox

## 🔧 Tecnologías

| Tecnología | Uso |
|------------|-----|
| **Python 3.12+** | Orquestación |
| **customtkinter** | GUI moderna |
| **pyodbc** | Conectividad SQL Server |
| **SQL Server 2022** | Motor de base de datos |
| **Terraform** | IaC para cloud de prueba |

## 📁 Alcance v1.0

**Incluido:** Backups FULL, Restore Test, DBCC CHECKDB, Logs .log/.json, GUI, Limpieza automática, Auto-instalador

**Fuera de alcance:** Diferenciales, multi-motor, interfaz web, notificaciones