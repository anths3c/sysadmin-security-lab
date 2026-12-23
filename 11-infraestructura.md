# 11 · Redes empresariales

[Desarrollo del bloque en 11 lecciones](temas/11/README.md) · [Índice general](README.md)

[Índice](README.md) · [Tema anterior](10-powershell.md)

Un portátil conectado al wifi de invitados puede navegar, pero no llega al servidor de archivos.

## Conceptos

Una VLAN separa redes locales lógicas sobre una infraestructura física compartida. Un puerto de acceso suele asociar un puesto a una VLAN. Un enlace troncal puede transportar tráfico de varias VLAN mediante etiquetas.

Para comunicar dos VLAN se necesita encaminamiento. Una ruta indica por dónde enviar el tráfico. Las reglas de un firewall determinan qué comunicaciones se permiten. Una VLAN por sí sola no define toda la política de acceso.

Una VPN crea un túnel entre equipos o redes. Aunque la conexión esté establecida, siguen importando las rutas, la resolución de nombres, las reglas de acceso y los permisos de la cuenta.

La operación diaria incluye revisar puertos y VLAN, comprobar rutas, verificar túneles, documentar cableado y monitorizar disponibilidad, pérdida y errores. Las lecciones [11.07–11.11](temas/11/README.md) desarrollan estas tareas con prácticas de simulación y diagnóstico.

## Ejercicio

Dibujar una oficina con VLAN 10 para puestos, 20 para servidores y 30 para invitados. Escribir qué comunicaciones necesita cada una, su finalidad y quién puede autorizarlas.

## Pregunta de repaso

¿Es una avería que un invitado no llegue a Contratos?

<details><summary>Ver respuesta razonada</summary>

Si la política prevé aislamiento, es el resultado esperado. Antes de cambiar la red hay que comprobar a qué red debía conectarse el usuario.

</details>

[Continuar →](12-copias.md)
