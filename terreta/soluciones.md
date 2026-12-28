# Soluciones razonadas

[Preguntas](repaso.md) · [Índice](README.md)

1. Usuarios 10.10.10.0/24 PC01; servidores 10.10.20.0/24 DC01; invitados 10.10.30.0/24; gestión 10.10.99.0/24 MON01 previsto. FW01 tiene una interfaz .1 por segmento y NAT externo. No confundir red interna con troncal VLAN.
2. VDI es el archivo del disco virtual. Instantánea es un punto de reversión que puede depender del disco base; copia independiente reduce el riesgo de perder todo por fallo del host. Solo una restauración validada confirma recuperabilidad en el escenario ensayado.
3. IP destino 10.10.20.10; MAC destino la de FW01 en usuarios (ARP para 10.10.10.1). FW01 consulta sus rutas, filtra y envía al segmento servidor con nueva cabecera de enlace. Solo una prueba del flujo concreto confirma comunicación.
4. input es tráfico local a FW01; forward, tráfico de tránsito. Un ping desde FW01 prueba una comunicación originada en el router, no la política entre redes.
5. Discover, Offer, Request, ACK. Relay retransmite tráfico cuando servidor y cliente están separados y aporta el segmento de origen mediante giaddr; DC01 escoge el ámbito correspondiente. ipconfig /all muestra la concesión y opciones, no todas las decisiones internas del relay.
6. SRV anuncia controladores o servicios; A resuelve nombre a IPv4; PTR resuelve la consulta inversa. Un DNS público no tiene normalmente la zona interna del dominio. Comprobar el SRV y su destino.
7. Windows Server es SO; AD DS es rol; el DC es un servidor promovido. El bosque agrupa dominios con esquema y configuración; el dominio contiene objetos; la OU permite organización, delegación y GPO.
8. Autenticación establece identidad, autorización decide acceso. Test-ComputerSecureChannel comprueba en un miembro la relación de confianza de la cuenta del equipo; no demuestra que todas las cuentas y servicios funcionan.
9. Jesús → GG_Recepcion → DL_Contratos_Lectura → permiso de lectura. Marina añadida directamente al grupo DL puede obtener acceso aunque nunca ingrese en GG_Recepcion. Comprobar grupo recursivo, token y ACL.
10. Recoger ACL con icacls, probar cuenta estándar de Jesús y Marina en sesiones nuevas; lectura y escritura por ruta directa con resultados esperados. Renovar sesión para evitar tokens antiguos.
11. Configuración de usuario, vinculada a Recepción según el plan. Revisar OU, filtrado y gpresult; comparar ambas sesiones. El acceso directo es una preferencia, no un permiso.
12. La ausencia del acceso directo puede ser correcta, pero la autorización es incorrecta si Marina puede leer. Revisar permisos acumulados, herencia y grupos, no solo GPO.
13. No. Una unidad oneshot puede finalizar correctamente y seguir figurando active (exited). Revisar código de salida, journal y resultado funcional, por ejemplo reglas de nftables en kernel.
14. RTO: tiempo objetivo de recuperación. RPO: antigüedad/pérdida temporal de datos tolerable. La copia de DC01 está documentada; falta restaurar de forma aislada y medir/validar resultados.
15. Evento: registro; alerta: señal; incidente: situación evaluada. SIEM centraliza/correlaciona, EDR detecta y responde en endpoints, XDR integra distintos dominios y SOAR orquesta automatizaciones.
16. 110902: alta 4728 en GG_Recepcion; 110903: alta 4732 en DL_Contratos_Lectura; 110901: miembro final inesperado en revisión recursiva. No acreditan lectura del contrato, ni cubren por sí solas ACL modificadas. El despliegue y pruebas reales están pendientes.
17. Confirmar evento original y auditoría; agente y conectividad; suscripción al canal; decodificación y campos; regla cargada y búsqueda temporal. Registrar control negativo y positivo, además de evidencias.
18. Mencionar tienda ficticia, redes separadas, firewall Linux, dominio y DHCP relay; aportar pruebas de unión, concesión y delegación. Dejar claro que permisos, GPO, despliegue Wazuh y otras pruebas pendientes se presentan como siguientes pasos, no como logros.

Para ampliar, explicar cada respuesta con los equipos y una comprobación concreta del laboratorio. No se considera superado un tema únicamente por memorizar comandos.
