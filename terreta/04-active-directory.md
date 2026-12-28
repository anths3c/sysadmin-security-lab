# 04. Windows Server y Active Directory

[Anterior](03-dns-dhcp.md) · [Índice](README.md) · [Siguiente](05-permisos.md)

## 1. Sistema operativo, roles e identidad

Windows Server es un sistema operativo; Active Directory Domain Services (AD DS) es un rol que almacena identidades, objetos, grupos y políticas de un dominio. Instalar el rol no convierte por sí solo un servidor en controlador: hay que promoverlo. Un DC presta servicios de directorio y autenticación.

| Concepto | Significado |
| --- | --- |
| Dominio | Partición lógica de AD con objetos, DNS asociado y políticas |
| Árbol | Uno o más dominios con espacio de nombres DNS contiguo |
| Bosque | Conjunto de dominios que comparten esquema, configuración y confianza; límite de seguridad de AD |
| OU | Unidad para organizar objetos, delegar administración y vincular GPO |
| Catálogo global | Información del propio dominio y subconjunto de atributos de otros dominios del bosque |
| SID | Identificador de seguridad de una cuenta o grupo, independiente de su nombre visible |

En Terreta el dominio raíz es ad.terreta.es, NetBIOS TERRETA, y DC01 es su controlador. Los cinco roles FSMO están en DC01 según el inventario: maestro de esquema y nomenclatura (bosque); RID, emulador PDC e infraestructura (dominio). FSMO evita conflictos en operaciones específicas; no implica que solamente un DC pueda autenticar cuando hay varios.

## 2. Autenticación frente a autorización

Autenticación comprueba una identidad; autorización decide qué acciones permite esa identidad. Kerberos usa tickets: el KDC emite un TGT y, después, tickets de servicio. Un desfase horario incompatible, un nombre de servicio incorrecto o un problema en DNS puede afectar esta autenticación. NTLM es otro mecanismo y puede intervenir según la configuración y el servicio. LDAP consulta o modifica información del directorio con los permisos adecuados; no es sinónimo de Kerberos.

Al incorporar PC01 al dominio se crea o reutiliza un objeto de equipo y se establece una relación de confianza con una contraseña de cuenta de máquina. El canal seguro permite operaciones autenticadas con el dominio. Un inicio de sesión exitoso no descarta que un inicio posterior se apoye en credenciales almacenadas localmente; comprobar el canal por separado.

## 3. SYSVOL, NETLOGON y delegación

SYSVOL almacena, entre otros elementos, la parte de archivos de GPO; NETLOGON expone scripts y recursos de inicio de sesión. DFSR replica SYSVOL entre DC compatibles. Una avería en estos componentes puede afectar GPO aunque DNS funcione.

Delegar una tarea en una OU permite, por ejemplo, que Soporte IT cree objetos de equipo sin hacerlo administrador del dominio. En Terreta se documentó una prueba de delegación después de retirar la cuota general de equipos. La cuota y la ACL delegada son mecanismos distintos; asignar pertenencia a Domain Admins sería un privilegio excesivo para esta tarea.

## 4. Comprobaciones

```powershell
whoami
whoami /groups
nltest /dsgetdc:ad.terreta.es
Test-ComputerSecureChannel
```

El último se plantea ejecutarlo en PC01 con los permisos necesarios, no como prueba de canal seguro de un DC. Desde un equipo con el módulo AD, Get-ADDomain, Get-ADForest y Get-ADDomainController ayudan a inventariar. dcdiag permite comprobar funciones de un controlador y gpresult muestra el resultado de directivas.

**Preguntas:** ¿Windows Server y AD son lo mismo? ¿Qué relación hay entre AD y DNS? ¿Por qué un técnico de soporte no necesita ser administrador de dominio?

[AD](../sistemas/active-directory.md) · [Delegación](../sistemas/delegacion.md) · [Credenciales](../powershell/dominio.md)
