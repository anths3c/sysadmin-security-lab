# Sesión, dominio y credenciales en PowerShell

## Qué identidad estoy usando

```powershell
whoami
Get-CimInstance Win32_ComputerSystem | Select-Object Name,Domain,PartOfDomain
```

La primera consulta identifica la sesión. La segunda indica si el equipo pertenece a un dominio. Es posible iniciar sesión con una cuenta local en un PC unido al dominio.

## Qué puede comprobar cada herramienta

| Consulta | Qué se puede concluir |
| --- | --- |
| Resolve-DnsName dc01.ad.terreta.es | El nombre se resuelve desde ese cliente |
| nltest /dsgetdc:ad.terreta.es | El cliente localiza un controlador |
| Test-NetConnection 10.10.20.10 -Port 389 | Se puede establecer una conexión TCP al puerto LDAP |
| Test-ComputerSecureChannel | Comprueba el canal seguro desde un equipo miembro |
| Get-ADComputer PC01 | Consulta el objeto en el directorio desde un equipo con el módulo adecuado |

Si PowerShell no reconoce Get-ADComputer, comprobar `Get-Module -ListAvailable ActiveDirectory`. En el laboratorio se puede consultar desde DC01. Un cmdlet ausente no indica un fallo de la unión.

## Pasar una cuenta distinta a un comando

```powershell
$clave = Read-Host 'Contraseña de la cuenta de soporte' -AsSecureString
$cred = [PSCredential]::new('TERRETA\adm-azamora', $clave)
$cred.UserName
Get-ADComputer -Identity PC01 -Credential $cred | Select-Object Name,Enabled
Remove-Variable clave,cred
```

Mostrar UserName solo comprueba el nombre del objeto local. El servidor valida las credenciales al recibir la consulta. Pasar -Credential a un comando no cambia la sesión de Windows.

**Caso práctico** · Si Get-Credential falla y el comando siguiente indica que Credential es nulo, resolver primero la creación de la variable. La operación no ha llegado a comprobar permisos. Si el servidor devuelve acceso denegado con una cuenta autenticada, revisar la operación concreta y la UO de destino.

[Delegación de equipos](../sistemas/delegacion.md)
