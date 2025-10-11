# Script PowerShell: equivalente a `chmod 400` en Windows

> 📌 **Ejecuta PowerShell como Administradora** antes de correrlo.

Este script replica `chmod 400` (solo lectura para el propietario) usando ACL/NTFS en Windows.

```powershell
# Ruta de tu llave PEM
$path = "C:\RAMOS 4 SEMESTRE\labsuser.pem"

# Quitar herencia (para que no se hereden permisos del directorio)
icacls "$path" /inheritance:r

# Quitar todos los permisos existentes
icacls "$path" /remove:g "Usuarios" "Users" "Everyone" "Todos" 2>$null

# Otorgar solo permiso de lectura al usuario actual (tú)
icacls "$path" /grant:r "$($env:USERNAME):R"

# Verificar permisos aplicados
icacls "$path"
