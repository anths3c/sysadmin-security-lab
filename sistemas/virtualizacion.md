[Índice](../README.md) · [Consultar el hardware en PowerShell](../powershell/comandos.md)

# Hardware y virtualización

## Anfitrión, hipervisor e invitado

El anfitrión es el equipo físico con su sistema operativo. El hipervisor gestiona los recursos de las máquinas virtuales. El invitado es el sistema que se ejecuta en cada VM. Por ejemplo, VirtualBox permite ejecutar Windows Server 2025 sobre un anfitrión Windows 11.

El nombre y el perfil de la VM sirven para administrarla en VirtualBox. Dentro del invitado, `hostname` muestra el nombre real de Windows y `winver` permite comprobar la edición instalada.

## Núcleos, hilos y SVM

Un núcleo físico ejecuta instrucciones. Con SMT, dos hilos de hardware pueden compartir los recursos de un núcleo. Un Ryzen 9 3900 con 12 núcleos presenta 24 procesadores lógicos a Windows. Las vCPU son los procesadores virtuales que el hipervisor presenta al invitado.

SVM es la opción de firmware que habilita la virtualización AMD-V en el equipo de prueba. Para diagnosticarla se contrasta `VirtualizationFirmwareEnabled` con `HypervisorPresent` y `systeminfo`. Conviene distinguir la capacidad de la CPU, su habilitación en el firmware y la presencia de un hipervisor activo.

## Discos, volúmenes e instantáneas

- **USB** describe la conexión del disco externo.
- **MBR y GPT** describen cómo se organizan las particiones en un disco.
- **NTFS** es un sistema de archivos. Una letra como E: permite acceder a un volumen.
- **VDI** es un formato de disco virtual. Con asignación dinámica, el archivo crece con las escrituras hasta el límite configurado para el disco virtual.
- **Instantánea** guarda un punto al que se puede regresar antes de un cambio. Si la VM y sus instantáneas están en un mismo SSD, un fallo de ese disco puede hacer perder ambas. Una copia independiente protege frente a ese riesgo.

## Integración con el anfitrión

Guest Additions aporta controladores y servicios al invitado. El portapapeles compartido requiere además habilitar la dirección de intercambio en VirtualBox. El anfitrión intercepta Ctrl + Alt + Supr. Para enviarlo a la VM se utiliza el menú de teclado o la tecla anfitrión + Supr.

## Arranque seguro en una máquina virtual

El firmware inicia el equipo antes de que cargue Windows. En VirtualBox, el invitado ve un firmware virtual. Arranque seguro (Secure Boot) comprueba las firmas de los componentes de arranque para decidir si puede ejecutarlos.

1. Dentro de la máquina virtual, abrir **Inicio → Información del sistema**.
2. En **Resumen del sistema**, consultar **Modo de BIOS** y **Estado de arranque seguro**. El primer campo indica cómo arrancó Windows. El segundo indica si está activa la comprobación de firmas.
3. Para revisar una actualización de certificados, consultar **Visor de eventos → Registros de Windows → Sistema**. Contrastar el origen TPM-WMI, la hora y el mensaje.

Que la función esté activada no garantiza que los certificados estén al día. El [evento 1801](https://support.microsoft.com/es-es/servicing/os/windows/2022/06/secure-boot-db-and-dbx-variable-update-events) informa de una actualización pendiente en el momento del registro. Un aviso en el invitado no justifica modificar el firmware del anfitrión.

### Cómo interpretar «No compatible»

**Desactivado** indica que la función está disponible y apagada. **No compatible** significa que Windows no la reconoce como disponible en el entorno de arranque actual. Para distinguir las causas, leer la fila **Modo de BIOS** en la misma ventana.

- **Heredado** indica que Windows arrancó mediante BIOS clásica. Secure Boot requiere UEFI.
- **UEFI** indica que Windows arrancó con ese firmware. Si sigue figurando «No compatible», revisar qué funciones ofrece la configuración de la máquina virtual.

[VirtualBox permite configurar UEFI y Secure Boot por separado](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/working-with-vms.html). La lectura del invitado por sí sola no determina el estado del anfitrión ni el resultado de una actualización de certificados.

### ¿Basta con activar UEFI en una máquina ya instalada?

Windows prepara el arranque según el modo usado durante la instalación. Cambiar solo el firmware virtual puede dejar al sistema sin un cargador compatible. Antes de plantear una migración hay que comprobar el esquema de particiones del disco del invitado y preparar una vía de recuperación. El esquema del disco físico donde se guarda la máquina virtual es independiente.

Si Información del sistema muestra **Heredado** y **No compatible**, se puede explicar por qué falta Secure Boot en esa sesión. La lectura no demuestra que se hayan aplicado los certificados mencionados en un evento 1801.

[Microsoft Learn · Modos de arranque de Windows](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/boot-to-uefi-mode-or-legacy-bios-mode)

### Comprobar el disco antes de migrar a UEFI

Dentro de la máquina virtual, abrir **Administración de discos** desde el menú contextual de Inicio. En el panel inferior, localizar el disco que contiene Windows (C:). Pulsar con el botón derecho en la etiqueta de la izquierda, por ejemplo **Disco 0**, y abrir **Propiedades → Volúmenes → Estilo de partición**.

- **MBR**. Para el arranque UEFI de Windows hay que preparar la migración del disco de sistema a GPT y los archivos de arranque EFI.
- **GPT**. Comprobar también la partición de sistema EFI y el cargador de Windows. El estilo por sí solo no garantiza el arranque.

Esta inspección es de solo lectura. Evitar la conversión directa de Administración de discos en un sistema instalado, ya que requiere retirar los volúmenes. Antes de modificar un controlador de dominio, preparar una copia de seguridad recuperable y un plan de restauración. Verificar el arranque UEFI antes de evaluar Secure Boot por separado.

[Microsoft Learn · Estilos de partición y Administración de discos](https://learn.microsoft.com/en-us/windows-server/storage/disk-management/change-disk-partition-scheme)

### Identificar la partición de recuperación

Una partición pequeña al final del disco puede contener Windows RE, el entorno de recuperación de Windows. El tamaño y la letra por sí solos no confirman su función. En PowerShell como administrador dentro del invitado:

```powershell
Get-Partition -DriveLetter E | Select-Object DiskNumber, PartitionNumber
reagentc /info
```

Por ejemplo, si el primer comando indica disco 0 y partición 3, buscar `harddisk0\partition3` en la ubicación de Windows RE. Si está habilitado y coincide, E: aloja el entorno activo. Si la ubicación aparece vacía, hace falta investigar antes de modificar la partición. Las letras de unidad son independientes en el anfitrión y en cada invitado.

[Get-Partition](https://learn.microsoft.com/en-us/powershell/module/storage/get-partition?view=windowsserver2025-ps) · [REAgentC](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/reagentc-command-line-options?view=windows-11)

### Entorno de recuperación y copia del servidor

Windows RE contiene herramientas para reparar o restaurar Windows. El estado `Enabled` confirma que el entorno está habilitado. Si se pierde el disco virtual, también se pierde la partición de recuperación que contiene.

Para proteger un controlador de dominio antes de cambiar el arranque, conviene crear una copia completa del servidor en almacenamiento independiente y verificar que se puede recuperar. Una instantánea anterior a la promoción no contiene los datos del dominio creado después.

En **Administrador del servidor → Administrar → Agregar roles y características**, avanzar hasta **Características** y seleccionar **Copias de seguridad de Windows Server**. Instalar la herramienta y ejecutar una copia son dos pasos distintos.

[Guía de Microsoft para la copia completa de un controlador de dominio](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-backing-up-a-full-server)

### Dónde guardar una copia de una máquina virtual

Un segundo disco virtual permite separar el destino de la copia del disco de sistema. Si ambos archivos VDI están en el mismo SSD físico y falla ese SSD, se pierden los dos. Para cubrir ese riesgo, guardar el VDI de copias en otra unidad física y comprobar el espacio libre del anfitrión.

En VirtualBox, con la máquina apagada, abrir **Configuración → Almacenamiento** y seleccionar el controlador al que se añadirá el nuevo disco. Conservar conectado el disco de arranque. Antes de inicializar un disco en el invitado, comprobar su capacidad y distinguirlo de los volúmenes existentes.

[Guía de almacenamiento de VirtualBox](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/working-with-vms.html)

### Cómo reconocer el nuevo disco dentro de Windows

El **puerto SATA 2** identifica una conexión virtual. Windows asigna sus propios números de disco. Para identificar el destino, comparar la capacidad virtual con el tamaño que muestra Administración de discos y revisar las particiones existentes.

- **80 GB**. El disco de sistema contiene C: y la partición de recuperación E:.
- **100 GB**. Capacidad prevista del nuevo disco de copias. Un VDI dinámico recién creado puede ocupar solo 2 MB en el anfitrión.

La unidad E: del anfitrión es el SSD externo. La E: del invitado es un volumen dentro del disco virtual de sistema. Si el disco nuevo figura sin conexión o sin inicializar, confirmar primero que es el de 100 GB antes de modificarlo.

### Si el disco virtual no aparece

El panel superior de Administración de discos enumera volúmenes. El inferior muestra los discos, incluidos los que todavía no tienen volumen ni letra. Un disco detectado como «Sin inicializar» ya tiene su propia fila.

Si falta la fila, elegir **Acción → Volver a examinar discos**. Si sigue sin aparecer, comprobar en VirtualBox que el VDI figura en el controlador de la máquina correcta después de guardar los cambios. Crear el archivo VDI y conectarlo a la máquina son operaciones distintas.

### ¿Puedo usar GPT para datos si Windows arranca en modo heredado?

Sí. Cada disco tiene su propia tabla de particiones. Windows puede arrancar desde el disco 0 con MBR y usar el disco 1 con GPT para guardar copias. GPT conserva una segunda copia de la tabla de particiones. Esa redundancia protege la estructura del disco, pero no duplica los archivos.

En **Inicializar disco**, comprobar el número y la capacidad del disco nuevo antes de elegir GPT. Inicializar crea la tabla de particiones. Es normal que el espacio siga como **No asignado** hasta crear un volumen. Formatear ese volumen con NTFS es otra operación.

[Microsoft · Compatibilidad de MBR y GPT](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/windows-and-gpt-faq) · [Inicializar discos nuevos](https://learn.microsoft.com/es-es/windows-server/storage/disk-management/initialize-new-disks)

### Crear un volumen simple para copias

En Administración de discos, la barra negra indica espacio sin asignar. El espacio libre de un volumen existente, en cambio, ya pertenece a un sistema de archivos. Para usar todo el disco de datos nuevo como un único volumen:

1. Verificar el número de disco y la capacidad. Hacer clic derecho en el espacio **No asignado** y elegir **Nuevo volumen simple**.
2. Mantener el tamaño máximo y elegir una letra disponible, por ejemplo `F:`.
3. Elegir NTFS, tamaño de unidad de asignación predeterminado y una etiqueta reconocible como `BACKUP-DC01`. Para un VDI nuevo y vacío se puede usar formato rápido.
4. Revisar el resumen antes de finalizar. Comprobar la letra, el sistema de archivos y el estado del volumen en Administración de discos.

La letra sirve para acceder al volumen y la etiqueta ayuda a reconocerlo. Crear el volumen prepara el destino. Windows Server Backup debe ejecutar y verificar la copia por separado.

### ¿Qué relación hay entre MBR, UEFI y el evento 1801?

MBR y GPT describen cómo se organizan las particiones de cada disco. BIOS heredada y UEFI describen cómo arranca la máquina. Secure Boot es una función de UEFI. El evento 1801 informa de una actualización de certificados pendiente de aplicar al firmware. Por sí solo no demuestra un fallo en la tabla MBR ni garantiza que convertirla elimine el aviso.

En DC01, el disco 0 contiene Windows y el disco 1 aloja el destino F:. Preparar F: permite guardar una copia antes de intervenir en el arranque. Un volumen vacío en estado correcto solo confirma que el destino está preparado. Hay que ejecutar la copia y comprobar su recuperación antes de modificar el disco de sistema.

### ¿Por qué una copia puede mostrar 0 KB al empezar?

El [Servicio de instantáneas de volumen (VSS)](https://learn.microsoft.com/es-es/windows-server/storage/file-server/volume-shadow-copy-service) coordina con las aplicaciones una vista coherente de los datos en un momento determinado. Mientras Windows Server Backup prepara esa vista, el contador de datos enviados al destino puede seguir en cero.

La instantánea de VSS se crea dentro de Windows para facilitar la copia. Una instantánea de VirtualBox guarda el estado de la máquina virtual desde el hipervisor. Para comprobar el resultado de la copia, revisar el estado final, los elementos incluidos y la disponibilidad de la versión para recuperación.

Si el asistente incluye el volumen de destino entre los orígenes, excluirlo del conjunto que se va a copiar. Por ejemplo, F: recibe los datos de DC01 y queda fuera de los volúmenes respaldados.

### Cómo interpretar las comprobaciones previas al cambio de arranque

| Consulta | Qué permite comprobar |
| --- | --- |
| `wbadmin get versions -backupTarget:F:` | Versiones disponibles y tipos de recuperación. Copiar el identificador tal como aparece, aunque difiera de la hora local. |
| `wbadmin get items -version:12/26/2026-15:00 -backupTarget:F:` | Volúmenes y aplicaciones catalogados para esa versión concreta. |
| `Get-Command mbr2gpt.exe` | Disponibilidad y ubicación de la herramienta en el invitado. |
| `mbr2gpt.exe /validate /disk:0 /allowFullOS` | Compatibilidad del diseño del disco 0 con las comprobaciones de la herramienta desde Windows en ejecución. |

Una restauración de un archivo en otra carpeta prueba que ese archivo se puede recuperar. Para demostrar la recuperación del servidor completo hace falta una prueba de restauración y arranque en un entorno aislado.

La validación deja el disco en MBR. La [documentación de MBR2GPT](https://learn.microsoft.com/en-us/windows/deployment/mbr-to-gpt) enumera Windows 10 y 11. Que el ejecutable esté presente en Server 2025 y acepte la distribución de particiones no acredita soporte oficial para ese servidor.

### Verificar la migración de BIOS heredada a UEFI

En el laboratorio, `mbr2gpt.exe /convert /disk:0 /allowFullOS` modificó el disco de sistema de DC01 después de validar la distribución. El número de disco corresponde a esta máquina. Tras la conversión se apagó el invitado y se cambió el firmware a UEFI antes de volver a arrancarlo.

| Pregunta | Dónde comprobarla |
| --- | --- |
| ¿Terminó la conversión? | La salida de MBR2GPT indica `Conversion completed successfully`. |
| ¿Con qué firmware arrancó Windows? | En `msinfo32`, **Modo de BIOS** debe mostrar **UEFI**. |
| ¿Está activa la comprobación de firmas? | **Estado de arranque seguro** debe mostrar **Activado** o **Activada**. |
| ¿Sigue configurado el entorno de recuperación? | `reagentc /info` permite revisar su estado y ubicación tras el cambio de particiones. |

Pasar de «No compatible» a «Desactivada» indica que Windows reconoce la función, pero sigue apagada. La actualización de certificados se comprueba por separado. Los eventos antiguos permanecen en el historial incluso cuando la incidencia se resuelve.

### Secure Boot y la actualización de certificados

UEFI inicia el equipo. Secure Boot comprueba que las firmas del software de arranque sean de confianza y que los componentes no estén revocados. Así puede bloquear un cargador manipulado antes de que arranque Windows.

| Pregunta | Comprobación |
| --- | --- |
| ¿Está activa la verificación de firmas? | `Confirm-SecureBootUEFI` devuelve `True`. |
| ¿Se completó la actualización de 2023? | `UEFICA2023Status` muestra `Updated`. |
| ¿El evento pertenece al arranque actual? | Comparar su hora con `LastBootUpTime`. |

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\SecureBoot\Servicing' |
    Select-Object UEFICA2023Status, UEFICA2023Error
```

Un equipo puede tener Secure Boot activo y seguir en `InProgress`. En el caso de DC01, `'0x{0:X8}' -f 2147942750` devuelve `0x8007015E`. El código de Windows 350 indica reinicio pendiente. Después de reiniciar se comprueba de nuevo el estado. La columna de error vacía por sí sola no acredita el éxito. El indicador decisivo es `Updated`.

[Microsoft · Estados de actualización de Secure Boot](https://support.microsoft.com/en-us/servicing/os/secure-boot/2025/09/registry-key-updates-for-secure-boot-windows-devices-with-it-managed-updates)
