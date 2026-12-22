# Laboratorio de AnthCorp

[Inicio](README.md) · [Prácticas](practicas/README.md)

Las primeras ocho prácticas se pueden hacer en papel o en Windows sin servidores. El dominio se monta a partir de P09. Para practicar sin máquinas virtuales se puede completar el diseño y dejar la ejecución pendiente.

## Esquema propuesto

```mermaid
flowchart TD
    PC["PC01 · cliente Windows"] -->|Identidad y DNS| DC["DC01 · Windows Server"]
    PC -->|Contratos por SMB| FS["FS01 · archivos opcional"]
    FS -->|Identidad| DC
    PC -->|Documento de prueba| PR["Impresora simulada"]
```

| Equipo | IPv4 de ejemplo | Función |
| --- | --- | --- |
| DC01 | 192.168.56.10/24 | AD DS y DNS del bosque ad.anthcorp.example |
| PC01 | 192.168.56.30/24 | Windows Pro o Enterprise de prueba |
| FS01 | 192.168.56.20/24 | Servidor de archivos opcional para ampliar el ejercicio |

El rango es ilustrativo. Aunque Anthwatch puede utilizar direcciones del mismo rango, ANTH-LAB debe permanecer como **red interna independiente**. Sin adaptadores adicionales ni enlace con otras redes. Si hay que interconectar laboratorios en el futuro, planificar prefijos distintos. El dominio aislado no necesita salida a Internet.

## Orden de montaje

1. [P09](practicas/p09.md) y [P10](practicas/p10.md) preparan un Windows Server vacío e inspeccionan los roles.
2. [P11](practicas/p11.md) crea el bosque. [P12](practicas/p12.md) define identidades. [P13](practicas/p13.md) comprueba DNS.
3. [P14](practicas/p14.md) diseña DHCP en papel. Los equipos de las demás prácticas utilizan IP estática.
4. [P15](practicas/p15.md) comprueba NTFS en una carpeta temporal sin publicar archivos en el controlador. [P16](practicas/p16.md) añade PC01 y aplica una GPO.
5. [P25](practicas/p25.md) y [P26](practicas/p26.md) se realizan por separado en Ubuntu.

En un portátil con 16 GiB, revisar el consumo del anfitrión antes de encender dos VM. [P23](practicas/p23.md) permite hacer el cálculo. No es necesario mantener encendido Wazuh durante las prácticas de dominio.

## Evidencias

Usar nombres y datos inventados. Conservar credenciales y material de recuperación fuera del repositorio. Antes de publicar una práctica, anotar fecha, entorno, resultado observado y limitaciones. Si una prueba falla, documentar el fallo y qué se comprobará después.
