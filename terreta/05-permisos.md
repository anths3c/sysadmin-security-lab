# 05. Grupos, NTFS y permisos efectivos

[Anterior](04-active-directory.md) · [Índice](README.md) · [Siguiente](06-gpo.md)

## 1. Identidades y grupos

Una cuenta representa a un usuario, equipo o servicio. Los grupos de seguridad permiten asignar permisos por función. Un grupo de distribución se usa normalmente para listas de correo y no concede acceso mediante ACL. Los ámbitos de seguridad determinan qué miembros se admiten y dónde pueden usarse.

- **Global (GG):** agrupa normalmente cuentas o grupos globales del mismo dominio según su función; puede recibir permisos en dominios compatibles.
- **Local de dominio (DL):** agrupa identidades y grupos permitidos de dominios de confianza para conceder permisos a recursos de su propio dominio.
- **Universal:** útil para agrupar identidades de distintos dominios en un bosque; su pertenencia se replica en el catálogo global.

AGDLP es el patrón Accounts → Global groups → Domain Local groups → Permissions.

```text
Jesús → GG_Recepcion → DL_Contratos_Lectura → ACL NTFS de ContratosLab
Marina → GG_Administracion                   (sin concesión prevista)
```

No se asignan permisos individuales a Jesús: se concede acceso al grupo de recursos. Si cambia el puesto, se modifica la pertenencia adecuada en vez de editar cada carpeta.

## 2. ACL, herencia y acceso real

Una ACL es una lista de control de acceso. La DACL contiene entradas ACE que permiten o deniegan derechos a SID concretos. La SACL define, entre otros, qué accesos auditar si la política de auditoría correspondiente está habilitada. NTFS permite aplicar derechos como lectura, escritura, modificación y control total.

Los permisos permitidos pueden acumularse por distintos grupos. Una denegación explícita de un derecho normalmente prevalece frente a concesiones, teniendo en cuenta el orden de ACE, la herencia y los derechos concretos. No conviene añadir un deny a Marina si basta con no conceder acceso; podría complicar permisos legítimos futuros. Revisar la herencia y entradas amplias como Authenticated Users antes de concluir que la ACL restringe el recurso.

En el caso preparado, Jesús debería leer pero no modificar el contrato; Marina no debería leerlo. Es una carpeta local de PC01 (C:\Terreta\ContratosLab), no un recurso SMB desplegado. En una ampliación por red, se aplican los permisos de recurso compartido y los NTFS; ambos deben permitir el acceso correspondiente.

## 3. Token de acceso y pruebas

El token contiene SID y otros atributos de seguridad de la sesión. Cambiar una pertenencia en AD no garantiza actualizar inmediatamente tokens o tickets existentes. Para una prueba reproducible, cerrar y abrir sesión y comprobar identidad y grupos. Una consulta recursiva de miembros muestra pertenencia en AD, no la ACL efectiva ni que alguien haya leído una carpeta.

```powershell
Get-ADGroupMember DL_Contratos_Lectura -Recursive
whoami /groups
icacls C:\Terreta\ContratosLab
```

Probar el acceso directo con cada cuenta estándar, incluyendo lectura y creación de archivo por separado. Evitar ejecutar la prueba como administrador. Guardar resultado esperado vs observado, hora, identidad y ACL. Tras una corrección, renovar sesiones y repetir.

**Preguntas:** ¿Qué pasaría si una cuenta entra directamente en DL_Contratos_Lectura? ¿Por qué no basta con mirar GG_Recepcion? ¿Por qué se necesitan dos sesiones distintas?

[Diseño de identidad](https://github.com/anths3c/terreta/blob/main/docs/identidad.md)
