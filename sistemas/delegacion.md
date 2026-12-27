# Delegar altas de equipos en Active Directory

La pregunta que define una delegación es quién puede hacer qué y dónde. Para dar de alta puestos, una respuesta concreta sería que el grupo GG_SoporteIT pueda crear objetos de tipo computer dentro de la unidad organizativa Equipos.

## Cuatro conceptos que suelen confundirse

| Elemento | Función |
| --- | --- |
| Cuenta | Identifica a la persona o al equipo |
| Grupo de seguridad | Agrupa identidades que necesitan un permiso |
| Unidad organizativa (UO) | Organiza objetos y delimita delegaciones o vínculos de directivas |
| Entrada de control de acceso | Describe qué acción se permite o deniega a una identidad y a qué objetos afecta |

El prefijo adm- es una convención de nombres. Para saber qué puede hacer alguien hay que revisar grupos, permisos y alcance.

## Leer la ruta de un objeto

En `CN=PC01,OU=Equipos,DC=ad,DC=terreta,DC=es`, PC01 es el objeto, Equipos es la UO y el resto identifica el dominio. La ruta se lee desde el objeto hacia la raíz.

El contenedor predeterminado Computers aparece como CN=Computers. Es posible que una unión gráfica deje allí el equipo. Si luego se mueve a Equipos, ese traslado demuestra su ubicación actual. No permite deducir con qué permiso se creó inicialmente.

## Cuota y delegación

El atributo ms-DS-MachineAccountQuota regula cuántas cuentas de equipo puede crear un usuario por la vía de la cuota. Ponerlo a cero conserva las autorizaciones explícitas de creación. Antes de cambiarlo en un entorno compartido hay que identificar procesos de aprovisionamiento que dependan del valor anterior.

Consultas de lectura desde una consola con el módulo ActiveDirectory.

```powershell
$dominio = Get-ADDomain
$dominio.ComputersContainer
Get-ADObject $dominio.DistinguishedName -Properties 'ms-DS-MachineAccountQuota' |
    Select-Object 'ms-DS-MachineAccountQuota'
Get-ADPrincipalGroupMembership adm-azamora | Select-Object Name,GroupScope
Get-ADComputer PC01 | Select-Object Name,DistinguishedName
```

En la salida de dsacls, CREATE CHILD para computer describe creación de objetos de equipo. Una línea cercana puede corresponder a otro grupo. Revisar la identidad de cada entrada y el ámbito de herencia.

## Cómo diseñar una prueba

| Prueba | Qué demuestra si sale como se espera |
| --- | --- |
| Soporte crea una cuenta nueva deshabilitada en Equipos | La identidad tiene permiso efectivo de creación allí |
| Usuario ordinario recibe acceso denegado intentando crear otro objeto nuevo en la misma UO | Esa identidad carece de permiso efectivo para esa operación |
| Consultar el grupo y la ubicación del objeto | Permite contrastar la configuración con el resultado |

Usar nombres distintos y confirmar antes que están libres. Un error por nombre duplicado, contraseña incorrecta o falta de conexión invalida la comparación. Retirar al final solo los objetos temporales identificados. Crear una cuenta tampoco demuestra que se pueda reutilizar una existente o eliminarla.

## Acceso a archivos

Para asignar lectura se puede seguir el modelo AGDLP. Las cuentas entran en un grupo global de departamento, ese grupo entra en un grupo local de dominio y el segundo recibe el permiso sobre la carpeta. Por ejemplo, Jesús → GG_Recepcion → DL_Contratos_Lectura → lectura NTFS.

Una GPO puede crear un acceso directo. La prueba decisiva consiste en abrir la ruta real y probar lectura y escritura con sesiones nuevas de ambos perfiles.

[Comprobaciones con PowerShell](../powershell/dominio.md) · [Prueba de Terreta](https://github.com/anths3c/terreta/blob/main/fases/04-active-directory/evidencias/PC01.md)
