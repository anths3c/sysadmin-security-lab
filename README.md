# Apuntes de administración de sistemas

Apuntes de [Anthony Zamora](https://github.com/anths3c) organizados por conceptos. Las configuraciones y capturas del laboratorio están en [Terreta](https://github.com/anths3c/terreta).

## Ruta de estudio de Terreta

[Estudiar la teoría aplicada a Terreta](terreta/README.md) · Nueve temas de arquitectura, redes, AD, permisos, GPO, administración y detección; casos de entrevista y autoevaluación con soluciones. Lectura sin conexión.

## Práctica guiada

[P14 · Llevar DHCP a otra subred](practicas/p14.md) · Diagnóstico desde un puesto Windows, el router Linux y el servidor DHCP.

## PowerShell

- [Credenciales y comprobaciones de dominio](powershell/dominio.md) · Distinguir la sesión local, la cuenta usada por un comando y la pertenencia al dominio.

- [Cómo leer un comando y construir una consulta](powershell/consultas.md) · Cmdlets, parámetros, objetos, filtros y columnas calculadas.
- [Comandos de consulta y administración](powershell/comandos.md) · Equipo, memoria, servicios, discos y red.

## Redes

- [Ámbitos, reservas y retransmisión DHCP](redes/dhcp-relay.md) · Seguir la petición desde el cliente hasta el servidor.

- [Filtrado con nftables](redes/nftables.md) · Recorrido de paquetes, estados y comprobación de reglas.

- [DNS en Active Directory](redes/dns.md) · Zonas directas e inversas, integración y registros SRV, A y PTR.

- [DHCP y APIPA](redes/apipa.md) · Por qué aparece una IP 169.254.x.x y qué comprobar en Windows.
- [IPv4 y cálculo de subredes](redes/subredes.md) · Red, broadcast, primera y última IP, capacidad y ejercicios resueltos.

- [Rutas conectadas en Linux](redes/rutas-linux.md) · Cómo distinguir una ruta local del reenvío entre redes.

## Sistemas

- [Delegación en Active Directory](sistemas/delegacion.md) · UO, grupos, cuota de equipos y pruebas de permisos.
- [Diagnóstico de servicios con systemd](sistemas/systemd.md) · Interpretar 203/EXEC y comprobar el servicio desde el cliente.

- [Active Directory](sistemas/active-directory.md) · Rol AD DS, controlador, dominio, árbol y bosque.

- [Roles y características de Windows Server](sistemas/roles.md) · Cómo leer el inventario y establecer una línea base.

- [Hardware y virtualización](sistemas/virtualizacion.md) · CPU, SVM, almacenamiento, máquinas virtuales e instantáneas.

- [Almacenamiento LVM](sistemas/lvm.md) · Capacidad del disco, reserva y espacio útil.
