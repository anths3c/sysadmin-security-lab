# 07. Administración, diagnóstico y recuperación

[Anterior](06-gpo.md) · [Índice](README.md) · [Siguiente](08-wazuh.md)

## 1. PowerShell y Bash

PowerShell trabaja principalmente con objetos: un cmdlet puede producir propiedades y métodos; la pipeline pasa objetos al siguiente comando. Where-Object filtra registros y Select-Object escoge propiedades. Evitar convertir una salida en texto demasiado pronto si interesa manipularla como objeto. Bash interpreta órdenes y encadena normalmente flujos de texto mediante pipes; grep selecciona líneas y awk procesa campos.

| Comando | Finalidad |
| --- | --- |
| Get-Service | Consultar servicios de Windows |
| Get-Process | Listar procesos y consumo |
| Get-WinEvent | Consultar eventos y proveedor |
| Get-ADGroupMember | Consultar pertenencias directas o recursivas con módulo AD |
| Get-NetIPConfiguration | Revisar configuración IP |
| systemctl status nombre | Estado de una unidad systemd |
| journalctl -u nombre | Eventos de esa unidad |
| ss -lntup | Sockets en escucha (detalles sujetos a permisos) |
| df -h; lsblk | Uso de sistemas de archivos y dispositivos de bloque |

Un proceso en ejecución no demuestra que un servicio responda al cliente. Un servicio systemd de tipo oneshot puede estar active (exited) correctamente si conserva su estado; por ejemplo, cargar reglas del firewall y terminar. Contrastar estado con función real.

## 2. Registros y horarios

El Visor de eventos de Windows organiza eventos por canales como System, Application y Security. Un ID se interpreta junto a proveedor, canal, datos y versión. Security depende de las políticas de auditoría. En Linux, journald recoge eventos estructurados y puede coexistir con rsyslog. Normalizar horas a UTC y comprobar sincronización evita mezclar el orden de hechos.

Registrar incidente: síntoma, equipo, hora, origen, comprobación, hipótesis, acción, resultado y limitaciones. Diferenciar una observación (un comando devuelve false) de una conclusión (causa confirmada mediante pruebas). Empezar por consultas no destructivas y cambiar una variable cada vez.

## 3. Copias y continuidad

RPO estima la pérdida de datos tolerable en tiempo; RTO el tiempo objetivo de recuperación del servicio. Una copia finalizada no acredita restauración. Mantener copias separadas del host y comprobar recuperabilidad con un procedimiento compatible. En DC01 se documenta una copia puntual antes de modificar el arranque; la restauración aislada sigue pendiente.

En soporte Windows: sfc /scannow verifica y puede reparar archivos protegidos; DISM /Online /Cleanup-Image /RestoreHealth puede reparar el almacén de componentes. No son las primeras herramientas ante cualquier fallo de DNS o GPO. El modo seguro y Windows RE sirven para diagnosticar arranque y recuperación; elegir según el síntoma y prever copia y reversión.

## 4. Método

1. Confirmar alcance e impacto.
2. Verificar identidad, IP, servicio y reloj.
3. Recoger eventos pertinentes.
4. Formular hipótesis y comparar origen autorizado con el afectado.
5. Aplicar el cambio mínimo con plan de reversión.
6. Repetir la prueba inicial y documentar.

**Preguntas:** ¿Qué diferencia hay entre enabled y active en systemd? ¿Por qué no basta con un backup exitoso? ¿Qué comprobarías si SSH figura activo pero no se conecta desde gestión?

[PowerShell](../powershell/consultas.md) · [systemd](../sistemas/systemd.md)
