# 🧪 Pruebas y Validación

## Tipos

| Tipo | Alcance |
|------|---------|
| Unitarias | Cada Use Case y Repository |
| Integración | Flujo completo contra SQL Server |
| Sistema | Ejecución end-to-end desde GUI |

## Criterios de Aceptación

- [x] Backup genera `.bak` con naming correcto
- [x] Restore test crea sandbox sin conflictos
- [x] DBCC CHECKDB se ejecuta correctamente
- [x] Logs se generan en ambos formatos
- [x] Sandbox se elimina al finalizar

## Evidencias Reales (`logs/`)

| Fecha | Resultado |
|-------|:---------:|
| 24/04/2026 | ✅ |
| 28/04/2026 | ✅ |
| 29/04/2026 | ✅ |