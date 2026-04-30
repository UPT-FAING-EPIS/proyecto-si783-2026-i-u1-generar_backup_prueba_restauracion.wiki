# 📊 Evidencias y Logs

Cada ejecución genera dos archivos en `logs/`.

## Formato .log
[2026-04-29 22:22:01] [INFO] === SQL-SafeBridge ===
[2026-04-29 22:22:15] [INFO] Backup completado (156 MB)
[2026-04-29 22:22:45] [INFO] CHECKDB: Sin errores
[2026-04-29 22:22:47] [INFO] === ÉXITO === (46 segundos)

## Formato .json
```json
{
  "database": "VentasDB",
  "steps": {
    "backup": {"status": "completed", "size_mb": 156},
    "restore": {"status": "completed"},
    "validation": {"checkdb_result": "clean"},
    "cleanup": {"status": "completed"}
  },
  "final_status": "success"
}
## Estados

| Estado            | Significado                              |
|-------------------|-------------------------------------------|
| success           | Backup válido y restaurable              |
| validation_failed | CHECKDB encontró errores                 |
| restore_failed    | No se pudo restaurar                     |
| backup_failed     | No se generó el backup                  |

---

## Wiki 9: Guía-de-Contribución

```markdown
# 🤝 Guía de Contribución

## Ramas
- `main` → Código estable
- `develop` → Integración
- `feature/*` → Nuevas funcionalidades
- `fix/*` → Correcciones

## Flujo
1. Crear rama desde `develop`
2. Desarrollar y commitear
3. Push y crear Pull Request
4. Revisión + CI → Merge

## Conventional Commits
<tipo>(<alcance>): <descripción>

| Tipo | Uso |
|------|-----|
| `feat` | Nueva funcionalidad |
| `fix` | Corrección |
| `docs` | Documentación |

**Ejemplo:** `feat(backup): implementar naming automático`