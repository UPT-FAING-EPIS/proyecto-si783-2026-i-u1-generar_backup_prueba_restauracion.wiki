# ⚙️ Instalación y Configuración

## Prerrequisitos

| Componente | Versión |
|------------|:-------:|
| Python | 3.12+ |
| SQL Server | 2022 Developer |
| ODBC Driver | 18 |
| Git | 2.40+ |
| SO | Windows 10/11 |

## Instalación

git clone https://github.com/UPT-FAING-EPIS/proyecto-si783-2026-i-u1-generar_backup_prueba_restauracion.git
cd sql-safebridge
python main.py

## Login
* Servidor: localhost\SQLEXPRESS

* Usuario: Usuario SQL Server (rol sysadmin)

* Contraseña: Tu contraseña

* Clic en "Conectar"

## Solución de Problemas
Error
pyodbc.InterfaceError
Login failed
Permission denied

Solución
Instalar ODBC Driver 18
Verificar credenciales en SSMS
Otorgar rol sysadmin