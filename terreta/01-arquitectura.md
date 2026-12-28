# 01. Arquitectura, virtualización y almacenamiento

[Índice](README.md) · [Siguiente](02-redes-firewall.md)

## 1. Qué hace cada máquina

| Máquina | Sistema o función | IP de laboratorio |
| --- | --- | --- |
| PC01 | Windows 11; puesto de trabajo de Recepción | 10.10.10.30 |
| FW01 | Ubuntu Server; router, firewall y agente DHCP relay | .1 en cada segmento |
| DC01 | Windows Server; AD DS, DNS y DHCP | 10.10.20.10 |
| MON01 | Wazuh; monitorización prevista | 10.10.99.10 |

```text
Usuarios 10.10.10.0/24 ----+
   PC01                    |
Servidores 10.10.20.0/24 --+-- FW01 -- adaptador NAT hacia exterior
   DC01                    |
Invitados 10.10.30.0/24 ---+
Gestión 10.10.99.0/24 -----+
   MON01 (previsto)
```

FW01 conecta cuatro redes internas de VirtualBox. La red de invitados no debe tener acceso al dominio ni a gestión. La separación reduce el alcance de errores o incidentes; el firewall decide qué comunicación entre redes se permite. MON01 aún no está desplegado según el estado de referencia.

## 2. Host, invitado e hipervisor

El host es el ordenador físico. VirtualBox es un hipervisor alojado: asigna CPU virtual, RAM, discos y adaptadores a sistemas invitados. Cada VM ejecuta su propio sistema. Un contenedor comparte el kernel del sistema anfitrión, por lo que no equivale a una VM.

- **vCPU:** unidad de CPU virtual programada sobre procesadores físicos. Más no siempre significa mejor rendimiento.
- **RAM:** reservar demasiada para las VM puede provocar presión de memoria en el host.
- **VDI:** archivo que representa un disco virtual. Su capacidad virtual y espacio ocupado en el host pueden diferir.
- **Red interna:** comunicación entre VM conectadas a la misma red virtual. No equivale por sí misma a una VLAN 802.1Q.
- **NAT:** permite salida del invitado por traducción de direcciones. En Terreta solo FW01 tiene ese adaptador.
- **Puente:** conecta la VM a la red física como otro equipo; no se usa para los puestos del laboratorio.

## 3. Arranque y discos

BIOS heredada y UEFI son mecanismos de firmware para iniciar un sistema. MBR y GPT son formatos de tabla de particiones; UEFI suele trabajar con GPT. Secure Boot verifica componentes de arranque firmados según las claves de confianza del firmware: no cifra el disco ni sustituye el antivirus. BitLocker es una tecnología de cifrado de volúmenes.

En DC01 está documentado el paso de MBR/BIOS a GPT/UEFI, precedido de una copia. En Ubuntu, LVM separa el disco físico o partición (PV), el grupo de volúmenes (VG) y los volúmenes lógicos (LV); reservar espacio en el VG permite futuras ampliaciones. El sistema de archivos (p. ej., ext4 o NTFS) es otra capa.

Una instantánea facilita volver a un estado anterior durante pruebas, pero puede depender del disco base y residir en el mismo host. Una copia independiente y una restauración probada son necesarias para continuidad real. En un dominio, revertir un DC sin un procedimiento compatible de recuperación puede tener consecuencias en AD.

## 4. Diagnóstico

Si una VM no detecta red, comprobar primero adaptador conectado, nombre de red interna, interfaz del invitado y configuración IP. Si no arranca, comprobar firmware, orden de arranque, disco y mensajes; no cambiar BIOS a UEFI a ciegas.

**Preguntas:** ¿Por qué no están PC01 y DC01 en NAT individual? ¿Qué diferencia hay entre una instantánea y una copia? ¿Qué protege Secure Boot y qué no?

[Apuntes ampliados sobre virtualización](../sistemas/virtualizacion.md) · [LVM](../sistemas/lvm.md)
