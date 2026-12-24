[Índice](../README.md) · [Roles y características](roles.md)

# Active Directory Domain Services

AD DS es el servicio de directorio de Windows Server. Almacena objetos como usuarios, grupos y equipos. Permite autenticar cuentas de dominio y administrar identidades de forma centralizada.

## Desde el equipo hasta el bosque

| Concepto | Qué representa | Ejemplo previsto |
| --- | --- | --- |
| Controlador de dominio | Servidor que mantiene una copia del directorio y atiende autenticaciones | DC01 |
| Dominio | Conjunto de objetos administrados bajo un nombre DNS y una base de datos de dominio común | ad.terreta.test |
| Árbol | Uno o más dominios con una jerarquía DNS continua | ad.terreta.test y un hipotético hijo tienda.ad.terreta.test |
| Bosque | Uno o más árboles que comparten esquema y configuración. Es el límite de seguridad de AD DS | El primer dominio da nombre al bosque de Terreta |

Un bosque puede empezar con un solo árbol y un único dominio. Añadir un segundo controlador al dominio existente permite replicar el directorio sin crear otro dominio. Un departamento como Recepción puede organizarse mediante una unidad organizativa dentro del mismo dominio.

## Instalar el rol y promocionar el servidor

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

El comando instala los componentes de AD DS y solicita las herramientas administrativas. La promoción configura el servidor como controlador de dominio. Para el primer controlador de un bosque nuevo, la promoción también crea su dominio raíz.

**Cómo interpretar el resultado.** `Success = True` y `Exit Code = Success` indican que la instalación terminó correctamente. `Restart Needed = No` solo se refiere a esa operación. El nombre DC01 y el rol instalado no prueban que el equipo ya pueda autenticar usuarios del dominio.

## Comprobación previa

`Test-ADDSForestInstallation` evalúa los requisitos antes de crear un bosque. Puede solicitar la contraseña del modo de restauración de servicios de directorio (DSRM). Es una credencial de recuperación que debe mantenerse fuera de capturas, scripts y repositorios.

[Referencia de Microsoft sobre la comprobación previa](https://learn.microsoft.com/en-us/powershell/module/addsdeployment/test-addsforestinstallation?view=windowsserver2025-ps)
