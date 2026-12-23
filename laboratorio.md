# Laboratorio de Terreta

[Inicio](README.md) · [Prácticas](practicas/README.md) · [Proyecto Terreta](https://github.com/anths3c/terreta)

Terreta es un supermercado ficticio. El diseño y el inventario se mantienen en el proyecto para evitar duplicar información. No hay despliegue verificado hasta ejecutar las prácticas.

## Configuración inicial

- Red interna TERRETA-LAB, 10.10.20.0/24, sin puerta de enlace inicialmente. No usar modo puente ni DHCP sobre la red física.
- DC01: 10.10.20.10; Windows Server 2019, futuro bosque ad.terreta.test. FS01: 10.10.20.20; PC01: 10.10.20.30. DNS de miembros: DC01.
- Sobremesa de 32 GB: asignación inicial de 4 GB por VM Windows; ampliar progresivamente. Firewall virtual y Wazuh opcionales; no es necesario encender todos.
- [Arquitectura y máquinas](https://github.com/anths3c/terreta/blob/main/docs/arquitectura.md) · [Direccionamiento y VLAN](https://github.com/anths3c/terreta/blob/main/docs/red.md) · [Identidad](https://github.com/anths3c/terreta/blob/main/docs/identidad.md)

## Orden de montaje

1. P01–P08: fundamentos y pruebas de puestos propios o diseño, sin modificar el PC físico para simular averías.
2. P09–P10: Windows Server aislado.
3. P11–P14: dominio, AD, DNS y plan DHCP.
4. P15–P16: FS01, permisos y PC01 unido al dominio.
5. P17–P30: identidades cloud, soporte, copias, Linux y seguridad. P31–P34: redes empresariales, en paralelo cuando estén disponibles las herramientas. Diseñar segmentación en simulador antes de trasladarla al laboratorio.

El [mapa completo de las 34 prácticas](https://github.com/anths3c/terreta/blob/main/practicas.md) indica dónde registrar cada prueba. Las evidencias se publican allí con datos inventados; las prácticas en papel, simulaciones y observaciones de ejecución se distinguen expresamente. No guardar claves, imágenes de máquinas ni archivos sensibles.
