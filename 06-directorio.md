# 06 · Active Directory

[Desarrollo del bloque en 14 lecciones](temas/06/README.md) · [Índice general](README.md)

[Índice](README.md) · [Tema anterior](05-servidor.md)

Dos personas del mismo departamento necesitan acceder a contratos con permisos distintos.

## Conceptos

**Active Directory Domain Services** mantiene un directorio con objetos como usuarios, equipos y grupos. Un dominio establece un ámbito de administración e identidad. Un controlador de dominio guarda una copia del directorio y participa en la autenticación. Puede haber varios controladores que replican cambios.

Una cuenta local se gestiona en el propio equipo. Una cuenta de dominio puede utilizarse en varios equipos según las políticas aplicables. Una unidad organizativa (OU) sirve para ordenar objetos, delegar administración y vincular directivas. Un grupo de seguridad permite asignar permisos a sus miembros.

La autenticación comprueba una identidad. La autorización decide qué acciones puede realizar esa identidad. Un usuario puede iniciar sesión correctamente y carecer de acceso a Contratos.

## Ejercicio

Diseñar en papel el dominio ficticio `ad.anthcorp.example`, dos OU para usuarios y equipos, y dos grupos de lectura y edición. Asignar a recepción acceso de lectura y a administración capacidad de modificación.

## Pregunta de repaso

¿Mover una cuenta a la OU de Administración concede acceso a contratos?

<details><summary>Ver respuesta razonada</summary>

Moverla puede cambiar las directivas aplicables. Para determinar el acceso hay que comprobar grupos y permisos efectivos sobre el recurso.

</details>

[Continuar →](07-dns-dhcp.md)
