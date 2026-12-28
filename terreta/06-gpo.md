# 06. GPO: configuración centralizada

[Anterior](05-permisos.md) · [Índice](README.md) · [Siguiente](07-administracion.md)

Una Group Policy Object (GPO) es un objeto de directiva que centraliza ajustes de usuarios y equipos en un entorno AD. Se vincula normalmente a un sitio, dominio u OU. La parte de directorio (GPC) reside en AD; la parte de archivos (GPT) está en SYSVOL.

## 1. Ámbito y precedencia

- Configuración de equipo: se aplica según el objeto de equipo y el ámbito de directivas.
- Configuración de usuario: se aplica según el objeto del usuario, salvo mecanismos especiales como loopback.
- LSDOU: local, sitio, dominio, OU (de padre a hijo). En conflictos suelen prevalecer las directivas de mayor precedencia aplicadas después, con excepciones según ajustes, orden del vínculo, herencia bloqueada, vínculos forzados y filtrados.
- Filtrado de seguridad y WMI pueden limitar qué objetos reciben una política.

Vincular una GPO a una OU no garantiza que todos reciban cada ajuste. Importan el tipo de ajuste, ubicación del objeto, permisos de lectura/aplicación, filtros, estado del vínculo y conectividad con DC01.

Las preferencias permiten crear, modificar o eliminar elementos como accesos directos. Algunas pueden persistir cuando dejan de aplicarse si no se configura su retirada. Una directiva no es por sí misma una ACL.

## 2. Aplicación a Terreta

La GPO prevista GPO_Lab_Recepcion crea un acceso directo Contratos en el escritorio apuntando a la carpeta local. Se plantea vincularla a la OU de Recepción, como configuración de usuario. Jesús debe verlo; Marina no.

| Comprobación | Jesús | Marina |
| --- | --- | --- |
| Acceso directo de escritorio | Presente | Ausente |
| Lectura por ruta directa | Permitida | Denegada |
| Modificación del contenido | Denegada | Denegada |

Los tres resultados son **esperados**, no pruebas ya completadas. Un acceso directo oculto no protege el recurso; la ACL decide si la ruta directa se puede abrir. Si se permite la lectura indebida, corregir NTFS aunque la GPO se aplique correctamente.

## 3. Diagnóstico

- gpupdate /force solicita volver a aplicar directivas. Algunos cambios requieren cerrar sesión o reiniciar.
- gpresult /scope user /r muestra un resumen de directivas aplicadas y otras relevantes a la sesión.
- gpresult /h informe.html produce un informe HTML; puede necesitar elevación para acceder a la información de equipo.
- Revisar DNS, conectividad con el DC, ubicación del objeto y eventos de GroupPolicy/Operational si no llega la política.
- Comprobar la cuenta con whoami, confirmar que es la sesión que se quiere estudiar y probar el acceso directo y la ruta real por separado.

**Preguntas:** ¿Qué diferencia hay entre una GPO de usuario y una de equipo? Si Marina no ve Contratos pero puede leer la ruta, ¿qué ha fallado? ¿gpupdate /force actualiza automáticamente todos los tokens de seguridad?

[Plan R06/R07](https://github.com/anths3c/terreta/blob/main/docs/identidad.md)
