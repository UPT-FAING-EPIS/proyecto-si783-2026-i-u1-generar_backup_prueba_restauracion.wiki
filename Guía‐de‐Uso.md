# 🚀 Guía de Uso

## Flujo Paso a Paso

### 1. Iniciar Sesión
Ingresa servidor, usuario y contraseña. El sistema verifica permisos `sysadmin`.

### 2. Seleccionar Base de Datos
Elige la BD del dropdown.

### 3. Configurar Rutas
- Backups: `C:\Backups\`
- Sandbox: `C:\Sandbox\`

### 4. Ejecutar "Backup + Validación"
El sistema automáticamente:
1. Genera backup FULL
2. Restaura en sandbox
3. Ejecuta DBCC CHECKDB
4. Registra evidencias
5. Limpia sandbox

### 5. Revisar Consola
[14:30:01] ✅ Conexión establecida
[14:30:15] ✅ Backup: VentasDB_20260429_143000_FULL.bak (156 MB)
[14:30:22] ✅ Restauración completada
[14:30:45] ✅ CHECKDB: Sin errores
[14:30:47] ✅ Proceso completado (46 segundos)

### 6. Consultar Logs
En `logs/`: `.log` (cronológico) y `.json` (estructurado)

| Ícono | Significado |
|:-----:|------------|
| ✅ | Éxito |
| ❌ | Error |
| 🔄 | En progreso |