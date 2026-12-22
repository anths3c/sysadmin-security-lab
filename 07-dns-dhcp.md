# 07 · DNS y DHCP

[Desarrollo del bloque en 7 lecciones](temas/07/README.md) · [Índice general](README.md)

[Índice](README.md) · [Tema anterior](06-directorio.md)

Un ordenador recién conectado no abre la aplicación de reservas. Antes de revisar la aplicación conviene comprobar la configuración de red.

## Conceptos

**DHCP** entrega parámetros de red durante un periodo llamado concesión. En la asignación inicial típica de IPv4, el cliente busca servidores (Discover), recibe una propuesta (Offer), solicita una configuración (Request) y recibe confirmación (ACK). Además de la IP puede obtener máscara, puerta de enlace y servidores DNS.

**DNS** traduce nombres en registros. A contiene una dirección IPv4, AAAA una IPv6 y CNAME referencia otro nombre. Un registro SRV ayuda a localizar servicios como los de un dominio. La caché permite reutilizar respuestas durante un tiempo.

Una IPv4 automática del rango `169.254.0.0/16` en un puesto que debería recibir una concesión sugiere que no se obtuvo una configuración utilizable por DHCP. Hay que comprobar enlace, adaptador y red antes de atribuirlo a una caída del servidor.

## Ejercicio

En Windows, consultar `ipconfig /all` y después `nslookup example.com`. Distinguir la dirección del servidor consultado de la respuesta obtenida. Un nombre público y uno interno pueden depender de zonas diferentes.

## Pregunta de repaso

¿Que responda una IP mientras falla un nombre demuestra que DNS está caído?

<details><summary>Ver respuesta razonada</summary>

Orienta hacia la resolución de nombres. Conviene verificar el nombre exacto, el servidor consultado, la respuesta y si ocurre también en otro puesto.

</details>

[Continuar →](08-permisos.md)
