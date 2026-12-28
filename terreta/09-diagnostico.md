# 09. Casos de diagnóstico e entrevista

[Anterior](08-wazuh.md) · [Índice](README.md) · [Autoevaluación](repaso.md)

Los siguientes son escenarios ficticios de repaso. No son incidencias ya observadas.

## Caso 1. Un equipo recibe 169.254.20.8

El usuario no consigue entrar al dominio. Explicar primero qué indica la IP (posible falta de concesión DHCP). Verificar enlace y adaptador de PC01, estado del DHCP relay en FW01, ámbito y concesiones de DC01. Comparar con otros equipos, comprobar UDP 67/68 y registros. No cambiar DNS o reinstalar el sistema sin aislar el fallo.

## Caso 2. PC01 tiene IP, abre una web externa, pero no encuentra el dominio

Revisar DNS configurado y consultar SRV de ad.terreta.es. Si no obtiene respuesta, comprobar conectividad a DC01:53 TCP/UDP mediante herramientas adecuadas. Resolver el nombre de DC01, revisar el reloj y usar nltest. Una web externa accesible no acredita resolución del dominio. Si el gateway no comunica con servidores, comprobar forwarding y las reglas de FW01.

## Caso 3. Jesús no ve el acceso directo

Comprobar whoami y ubicación de la cuenta en AD. gpresult /scope user /r muestra si GPO_Lab_Recepcion se aplicó; revisar filtrado, SYSVOL, registros y configuración de la preferencia. Antes de concluir que perdió acceso, probar directamente C:\Terreta\ContratosLab. Separar problema de interfaz de problema de autorización.

## Caso 4. Marina consigue leer contratos

Confirmar identidad y token, obtener ACL y composición recursiva de DL_Contratos_Lectura. Revisar entradas heredadas u otras vías de acceso. Si MON01 ya estuviera validado, buscar eventos de alta relevantes y la revisión periódica. Autorizar cualquier cambio correctivo, cerrar y abrir sesión y repetir lectura con ambas cuentas. Si un 4732 muestra un grupo añadido, no necesariamente identifica todos sus miembros ni prueba lectura.

## Caso 5. Wazuh no recibe ninguna alerta

Comprobar que el evento existe primero en Security de DC01, la política de auditoría y el agente conectado. Revisar conectividad al manager, suscripción al canal y campo objetivo. Verificar decodificación, regla padre, condición y que se cargó la configuración. Separar el problema de envío de eventos del problema de regla o búsqueda en el panel.

## Explicar Terreta en una entrevista

Una respuesta breve debe cubrir problema, arquitectura, evidencia y límite:

"Terreta es un laboratorio de una tienda ficticia. He separado usuarios, servidores, invitados y gestión mediante un firewall Linux. PC01 recibe la dirección desde Windows Server a través de un agente DHCP y utiliza el DNS del dominio. En AD he organizado cuentas y grupos y comprobado una delegación de alta de equipos. El siguiente paso es validar permisos efectivos y una GPO, y monitorizar cambios de grupo con Wazuh."

Adaptar la respuesta al estado real en el momento de la entrevista. Evitar atribuirse resultados de MON01 o de la GPO que todavía no se han probado.

Practicar también: ¿qué comprobación harías primero y por qué? ¿Qué evidencia cambiaría tu hipótesis? ¿Cómo revertirías un cambio?
