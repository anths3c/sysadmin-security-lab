[Índice](../README.md) · [Roles y características](roles.md)

# Active Directory Domain Services

AD DS es el servicio de directorio de Windows Server. Almacena objetos como usuarios, grupos y equipos. Permite autenticar cuentas de dominio y administrar identidades de forma centralizada.

## Desde el equipo hasta el bosque

| Concepto | Qué representa | Ejemplo previsto |
| --- | --- | --- |
| Controlador de dominio | Servidor que mantiene una copia del directorio y atiende autenticaciones | DC01 |
| Dominio | Conjunto de objetos administrados bajo un nombre DNS y una base de datos de dominio común | ad.terreta.es |
| Árbol | Uno o más dominios con una jerarquía DNS continua | ad.terreta.es y un hipotético hijo tienda.ad.terreta.es |
| Bosque | Uno o más árboles que comparten esquema y configuración. Es el límite de seguridad de AD DS | El primer dominio da nombre al bosque de Terreta |

Un bosque puede empezar con un solo árbol y un único dominio. Añadir un segundo controlador al dominio existente permite replicar el directorio sin crear otro dominio. Un departamento como Recepción puede organizarse mediante una unidad organizativa dentro del mismo dominio.

## ¿Por qué coinciden el nombre del bosque y el del dominio raíz?

Al crear un bosque con `Install-ADDSForest`, el parámetro `-DomainName` establece el nombre DNS del primer dominio. Ese dominio se convierte en la raíz y da nombre al bosque automáticamente. `-DomainNetbiosName` establece el nombre corto del dominio.

En Terreta, `ad.terreta.es` es el nombre de ambos. Aunque sea un subdominio DNS de `terreta.es`, no hace falta crear un dominio de Active Directory llamado `terreta.es`. La raíz se determina dentro del bosque.

Si se añadiese el dominio hijo `tienda.ad.terreta.es`, el bosque seguiría llamándose `ad.terreta.es` y contendría dos dominios. Tras crear el bosque, se pueden comparar sus propiedades con esta consulta de solo lectura:

```powershell
Get-ADForest | Select-Object Name, RootDomain, Domains
```

## ¿Se puede usar .es en una red interna?

Sí. El alcance de la red depende de la conectividad y del DNS que consultan los equipos. Elegir un nombre terminado en .es no publica el dominio en Internet ni exige una conexión externa para resolver registros locales.

En una red aislada, DC01 podría alojar la zona `ad.terreta.es`. Si más adelante se habilita acceso a Internet y otra organización usa ese mismo nombre, los clientes que consulten a DC01 recibirán la respuesta de la zona interna. Si falta allí un registro público como `portal.ad.terreta.es`, el servidor autoritativo puede responder que no existe en vez de buscarlo fuera. La zona `ad.terreta.es` no abarca `www.terreta.es`.

Para una empresa que controla `terreta.es`, reservar el subdominio `ad.terreta.es` permite coordinar los nombres internos y públicos. En Terreta se ha elegido `ad.terreta.es` solo en la red aislada. El sufijo `.test` sigue siendo una alternativa reservada para pruebas. Antes de interconectar redes se debe revisar el riesgo de colisión con nombres públicos.

[Planificación DNS de Microsoft](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/dns-namespace-design) · [RFC 2606](https://www.rfc-editor.org/rfc/rfc2606.html)

## ¿Por qué aparece TERRETA en mayúsculas?

En el formato `DOMINIO\usuario`, Windows muestra el nombre corto NetBIOS del dominio. En `TERRETA\Administrador`, el prefijo identifica al dominio y la parte derecha a la cuenta. Windows normaliza el nombre corto a mayúsculas. Al escribirlo para iniciar sesión, `terreta\Administrador` identifica la misma cuenta. La contraseña sí distingue mayúsculas y minúsculas.

El nombre DNS del dominio es `ad.terreta.es`. Se puede consultar junto con el nombre corto mediante `Get-ADDomain | Select-Object DNSRoot, NetBIOSName`.

## Instalar el rol y promocionar el servidor

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

El comando instala los componentes de AD DS y solicita las herramientas administrativas. La promoción configura el servidor como controlador de dominio. Para el primer controlador de un bosque nuevo, la promoción también crea su dominio raíz.

**Cómo interpretar el resultado.** `Success = True` y `Exit Code = Success` indican que la instalación terminó correctamente. `Restart Needed = No` solo se refiere a esa operación. El nombre DC01 y el rol instalado no prueban que el equipo ya pueda autenticar usuarios del dominio.

## Comprobación previa

`Test-ADDSForestInstallation` evalúa los requisitos antes de crear un bosque. Puede solicitar la contraseña del modo de restauración de servicios de directorio (DSRM). Es una credencial de recuperación que debe mantenerse fuera de capturas, scripts y repositorios.

[Referencia de Microsoft sobre la comprobación previa](https://learn.microsoft.com/en-us/powershell/module/addsdeployment/test-addsforestinstallation?view=windowsserver2025-ps)

## ¿Qué es una delegación DNS?

Una delegación permite que la zona superior indique mediante registros NS qué servidores tienen autoridad sobre una zona hija. Por ejemplo, el servidor de `terreta.es` podría dirigir las consultas de `ad.terreta.es` al DNS de DC01.

| Situación | Decisión |
| --- | --- |
| Bosque nuevo y aislado, clientes configurados para consultar directamente a DC01 | No se necesita una delegación en la zona superior. |
| Existe una zona superior que debe dirigir consultas a la zona hija | Revisar en el DNS superior los registros NS de delegación y las direcciones asociadas cuando proceda. |

El aviso de delegación y el resultado de la comprobación son datos distintos. Un resultado `Success` permite continuar con la promoción. La resolución de nombres se comprueba después. La relación entre zonas DNS tampoco implica que ambas sean dominios de Active Directory.

## Niveles funcionales de dominio y bosque

El nivel funcional determina qué capacidades de Active Directory se pueden usar y qué versiones de Windows Server pueden actuar como controladores. El alcance es distinto para cada propiedad.

| Propiedad | Alcance | Ejemplo |
| --- | --- | --- |
| DomainMode | Controladores y funciones de un dominio | Windows2025Domain |
| ForestMode | Funciones comunes y nivel mínimo de los dominios del bosque | Windows2025Forest |

Un dominio puede tener un nivel superior al del bosque, pero no inferior. La versión de Windows instalada por sí sola no permite deducir el nivel funcional. Se consulta con PowerShell:

```powershell
Get-ADDomain | Select-Object DNSRoot, NetBIOSName, DomainMode
Get-ADForest | Select-Object Name, RootDomain, ForestMode, Domains
```

**Caso de entrevista.** ¿Se podría añadir un DC02 con Windows Server 2022 a un dominio con nivel funcional 2025? No, ese nivel exige controladores compatibles con 2025. Un equipo con Windows 11 Pro sí puede unirse como cliente. Los requisitos del nivel funcional se aplican a los controladores.

`Domains` enumera dominios, no servidores. Podrían existir dos controladores, DC01 y DC02, y seguir apareciendo un único dominio.

[Tabla de compatibilidad de Microsoft](https://learn.microsoft.com/es-es/windows-server/identity/ad-ds/active-directory-functional-levels)

## Catálogo global y controladores de escritura

Un controlador de dominio guarda una réplica de su dominio. Si `IsReadOnly` vale `False`, puede aceptar cambios de usuarios, grupos y otros objetos según los permisos de la cuenta que los solicita. Un RODC es un controlador de solo lectura.

El **catálogo global** permite buscar objetos de todo el bosque sin saber en qué dominio están. Un controlador que lo aloja conserva, además de su dominio, una réplica parcial de los demás dominios con una selección de atributos de cada objeto. En un bosque con un único dominio no hay otros dominios que replicar. `IsGlobalCatalog = True` identifica esta función.

## Los cinco roles FSMO

La mayoría de los cambios se pueden hacer en cualquier controlador de escritura del dominio. Algunas operaciones necesitan un responsable único para evitar conflictos. Los roles FSMO (*Flexible Single Master Operations*) reparten esas responsabilidades.

| Ámbito | Rol | Responsabilidad |
| --- | --- | --- |
| Bosque | SchemaMaster | Autoriza cambios en la definición de clases de objetos y atributos del directorio. |
| Bosque | DomainNamingMaster | Coordina el alta y la eliminación de dominios del bosque. |
| Dominio | PDCEmulator | Recibe con prioridad los cambios de contraseña y participa en la sincronización de hora y el bloqueo de cuentas. |
| Dominio | RIDMaster | Reparte bloques de identificadores relativos entre controladores para que las cuentas nuevas tengan SID distintos. |
| Dominio | InfrastructureMaster | Mantiene referencias a objetos de otros dominios, por ejemplo un usuario externo al dominio que pertenece a un grupo local de dominio. |

**Ejemplo.** Un bosque con un dominio tiene 2 + 3 = 5 responsabilidades FSMO. Con dos dominios tendría 2 + 3 × 2 = 8. Añadir otro controlador al mismo dominio no cambia esa cifra. El catálogo global puede existir en varios controladores y no es un sexto rol FSMO.

[Microsoft · Roles FSMO](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/fsmo-roles) · [Catálogo global](https://learn.microsoft.com/en-us/windows/win32/ad/binding-to-the-global-catalog)

## SYSVOL y NETLOGON

**SYSVOL** comparte los archivos de las directivas de grupo y los scripts del dominio. **NETLOGON** ofrece una ruta más corta hasta la carpeta de scripts. En DC01 estas dos rutas de red llevan al mismo directorio.

- `\\DC01\NETLOGON`
- `\\DC01\SYSVOL\ad.terreta.es\SCRIPTS`

Si un script de inicio de sesión falla, conviene separar dos preguntas. ¿El servidor publica el recurso? ¿La cuenta que lo necesita puede leerlo? Una carpeta vacía puede ser normal si todavía no se han añadido scripts.

[Comandos de comprobación](../powershell/comandos.md#consultar-sysvol-y-netlogon)

## Diagnóstico gráfico de DFSR

**¿Hace falta intervenir?** El Visor de eventos y `Get-WinEvent` consultan el mismo historial. Si los eventos más recientes aparecen arriba, buscar por encima del aviso un evento que confirme el éxito de la misma operación. Que el último icono sea azul solo indica que ese evento es informativo. Por ejemplo, el 1210 indica que DFSR escucha solicitudes RPC. Para saber si consiguió actualizar su configuración en AD tras el 6016, interesa el 6018. Si el aviso se repite después, hay que revisar la nueva secuencia.

DFSR mantiene sincronizados los archivos de SYSVOL entre controladores. Con un solo controlador se puede comprobar la inicialización local y la comunicación del servicio con Active Directory.

1. Abrir **Administrador del servidor → Herramientas → Visor de eventos**.
2. En **Registros de aplicaciones y servicios**, seleccionar **DFS Replication**.
3. Pulsar **Filtrar registro actual…**. Para este caso, usar `1202,1206,6016,4602,6018` en los identificadores. Mantener todos los niveles y un intervalo que incluya el inicio del incidente.
4. Ordenar por fecha y hora y leer la pestaña **General**. Pulsar **Borrar filtro** para volver a ver el registro completo.

**Cómo leer el recuento.** El identificador describe un tipo de evento del proveedor. Cada aparición tiene su propia fecha y hora. Por ejemplo, al buscar cinco identificadores de DFSR pueden aparecer seis filas si el 1206 se registró en dos arranques distintos. El total del encabezado incluye también las filas ocultas por el filtro.

| Pregunta | Fallo | Evidencia posterior |
| --- | --- | --- |
| ¿Pudo DFSR contactar con AD? | 1202 | 1206 indica contacto correcto. |
| ¿Pudo actualizar la configuración en AD? | 6016 | 6018 indica actualización correcta. |

El evento 4602 confirma la inicialización de SYSVOL en el miembro principal. Por sí solo no demuestra que se haya completado la actualización que falló en el 6016. Filtrar solo errores ocultaría los tres eventos informativos que permiten reconstruir la recuperación.

[Consulta equivalente por tiempo en PowerShell](../powershell/comandos.md#investigar-un-fallo-de-dfsrevent)

### Cómo elegir los identificadores del filtro

Primero se identifica el registro que señala el diagnóstico. Después se eligen los eventos según la pregunta que se quiere responder.

- **DFSREvent** señala un registro y un intervalo. Tras leer los mensajes de Replicación DFS, se eligieron `1202,1206,6016,4602,6018` para relacionar los fallos con el contacto recuperado, la inicialización de SYSVOL y la actualización posterior. La lista depende del caso.
- **SystemLog** mostró un identificador concreto en hexadecimal. En PowerShell, `[int]0x00000709` devuelve `1801`. También se puede usar la Calculadora de Windows en modo Programador, seleccionar HEX, introducir 709 y leer DEC. En Sistema, comprobar que el origen sea TPM-WMI y que la hora coincida con la del diagnóstico.

El identificador describe un tipo de evento dentro de un proveedor. Para reconocer una aparición concreta se contrastan también la hora, el equipo y el mensaje. Un filtro por un único identificador puede ocultar eventos posteriores de recuperación.

## OU, cuentas y grupos de seguridad

Una unidad organizativa (OU) sitúa un objeto en el directorio y permite delegar su administración o vincular una GPO. Un grupo de seguridad reúne identidades para asignar permisos. Mover una cuenta de OU no cambia por sí solo sus grupos.

| Atributo | Ejemplo | Uso |
| --- | --- | --- |
| sAMAccountName | jesus.verdejo | Nombre corto en `TERRETA\jesus.verdejo` |
| UserPrincipalName | jesus.verdejo@ad.terreta.es | Inicio con sufijo de dominio |
| DistinguishedName | CN=Jesús Verdejo Rubio,OU=Recepcion,DC=ad,DC=terreta,DC=es | Nombre y ubicación en el directorio |
| SID | Identificador de seguridad | Mantiene la identidad de la cuenta al cambiar su nombre de inicio de sesión |

En **Propiedades → Cuenta** se editan por separado el UPN y el nombre anterior a Windows 2000. Si un filtro exacto no devuelve filas, comparar los dos atributos antes de recrear la cuenta.

### Ámbito y tipo

- **Global**. Agrupa cuentas y grupos globales del mismo dominio por función o departamento.
- **Dominio local**. Permite asignar permisos sobre recursos de su dominio a miembros de distintos grupos admitidos.
- **Universal**. Permite reunir cuentas y grupos globales o universales de distintos dominios del bosque.

El tipo **Seguridad** permite asignar permisos. Los grupos de distribución se usan para correo y no sirven para conceder permisos en una ACL.

### AGDLP en un dominio

En el diseño de Terreta, la cuenta (A) pertenece al grupo global (G) de Recepción. Este se añade como miembro de un grupo local de dominio (DL) al que se conceden permisos (P) de lectura. El nombre del grupo por sí solo no da acceso a archivos.

Para anidar desde la consola, abrir el **grupo que recibe** al otro y elegir **Miembros → Agregar**. En este ejemplo, abrir DL_Contratos_Lectura y agregar GG_Recepcion. La pestaña **Miembro de** muestra la relación en sentido inverso.

[Comprobar cuentas y grupos en PowerShell](../powershell/comandos.md#consultar-cuentas-y-grupos)
