# Administración de sistemas desde cero

Apuntes de [Anthony Zamora · anths3c](https://github.com/anths3c) sobre sistemas y soporte con prácticas de seguridad. Terreta es un supermercado ficticio valenciano, sin relación con marcas reales. El [repositorio Terreta](https://github.com/anths3c/terreta) documenta la infraestructura. Los casos de laboratorio enlazan con las pruebas realizadas. Los ejercicios de papel son ficticios.

## Conceptos aplicados en Terreta

- [DC01 · De APIPA a una IP fija](temas/03/dc01-apipa.md) — DHCP, diagnóstico, elección de 10.10.20.10, máscara, red, broadcast y hosts.

## Curso por bloques

**[Empezar aquí · 01.01 · Anatomía de un puesto](temas/01/01.md)**

Para la primera sesión bastan diez minutos y un equipo Windows. Leer la lección, probar el selector de impresora sin enviar nada y contestar la pregunta antes de desplegar la explicación. El resto del bloque puede esperar a la sesión siguiente.

[Progreso](progreso.md) · [Laboratorio](laboratorio.md) · [34 prácticas](practicas/README.md) · [54 incidencias](casos/README.md) · [Plantilla](plantilla.md) · [Evaluación final](evaluacion.md)

## 15 bloques y 114 lecciones

Cada bloque reúne un resumen, lecciones breves, al menos dos prácticas, casos con pistas y una pregunta de entrevista. Para estudiar por orden, seguir el enlace al pie de cada lección. Para consultar una avería concreta, abrir el índice de incidencias.

| Bloque | Lecciones | Prácticas | Casos |
| --- | ---: | --- | --- |
| [01 · Fundamentos de sistemas](temas/01/README.md) | 7 | [01–02](practicas/README.md#p01) | [01–03](casos/README.md#c01) |
| [02 · Hardware y almacenamiento](temas/02/README.md) | 7 | [03–04](practicas/README.md#p02) | [04–06](casos/README.md#c02) |
| [03 · Redes desde cero](temas/03/README.md) | 9 | [05–06](practicas/README.md#p03) | [07–10](casos/README.md#c03) |
| [04 · Administración de Windows](temas/04/README.md) | 7 | [07–08](practicas/README.md#p04) | [11–14](casos/README.md#c04) |
| [05 · Windows Server](temas/05/README.md) | 6 | [09–10](practicas/README.md#p05) | [15–17](casos/README.md#c05) |
| [06 · Active Directory](temas/06/README.md) | 14 | [11–12](practicas/README.md#p06) | [18–22](casos/README.md#c06) |
| [07 · DNS y DHCP](temas/07/README.md) | 7 | [13–14](practicas/README.md#p07) | [23–26](casos/README.md#c07) |
| [08 · Permisos, SMB y GPO](temas/08/README.md) | 7 | [15–16](practicas/README.md#p08) | [27–29](casos/README.md#c08) |
| [09 · Entra ID y Microsoft 365](temas/09/README.md) | 7 | [17–18](practicas/README.md#p09) | [30–33](casos/README.md#c09) |
| [10 · PowerShell](temas/10/README.md) | 6 | [19–20](practicas/README.md#p10) | [34–35](casos/README.md#c10) |
| [11 · Redes empresariales](temas/11/README.md) | 11 | [21–22, 31–34](practicas/README.md#p11) | [36–39, 51–54](casos/README.md#c11) |
| [12 · Virtualización y copias](temas/12/README.md) | 6 | [23–24](practicas/README.md#p12) | [40–42](casos/README.md#c12) |
| [13 · Ubuntu Server](temas/13/README.md) | 6 | [25–26](practicas/README.md#p13) | [43–45](casos/README.md#c13) |
| [14 · Soporte técnico](temas/14/README.md) | 7 | [27–28](practicas/README.md#p14) | [46–47](casos/README.md#c14) |
| [15 · Seguridad aplicada](temas/15/README.md) | 7 | [29–30](practicas/README.md#p15) | [48–50](casos/README.md#c15) |

## Proyecto práctico · Terreta

Cada práctica P01–P34 está enlazada a una fase de [Terreta](https://github.com/anths3c/terreta); la teoría se mantiene en este repositorio y las evidencias reales o simuladas se registran en el proyecto. Consultar el [mapa de prácticas](https://github.com/anths3c/terreta/blob/main/practicas.md) y el [diseño del laboratorio](https://github.com/anths3c/terreta/blob/main/docs/arquitectura.md). Las comprobaciones breves de cada lección sirven para preparar las prácticas, no para declarar un despliegue realizado.

## Ruta por etapas

- **01–04 · Puesto de trabajo**. Reconocer componentes, seguir una petición por la red y recoger evidencias en Windows.
- **05–08 · Servicios internos**. Montar un dominio de pruebas, localizar sus servicios y comprobar qué puede hacer cada cuenta.
- **09–11 · Identidad y conectividad**. Separar licencias, permisos, configuración local y rutas entre sedes.
- **12–15 · Operación diaria**. Recuperar archivos, revisar servidores Linux, priorizar avisos y decidir cuándo escalar.

## Repaso para entrevista de sistemas

| Situación | Lecciones para preparar la respuesta |
| --- | --- |
| El equipo no conecta o resuelve una IP antigua | [Diagnóstico por capas](temas/03/07.md) · [DNS y caché](temas/07/03.md) · [Renovación DHCP](temas/07/05.md) |
| Me piden identificar un servicio en una conexión | [Puertos, protocolos y sentido del tráfico](temas/03/06.md) |
| Una cuenta nueva no tiene acceso a una carpeta | [Ámbitos de grupo](temas/06/06.md) · [Orden de los permisos NTFS](temas/08/03.md) · [Permisos en Linux](temas/13/02.md) |
| Una directiva no llega al puesto | [gpresult, gpupdate y reinicios](temas/08/07.md) |
| Windows falla después de un cambio | [DISM, SFC, modo seguro y WinRE](temas/04/06.md) |

## Ruta rápida de sistemas y redes

| Competencia | Lecciones y comprobaciones |
| --- | --- |
| Direccionamiento y protocolos | [03](temas/03/README.md), [07](temas/07/README.md) |
| Administración, configuración y gestión de redes | [11.01](temas/11/01.md), [11.08](temas/11/08.md), [11.11](temas/11/11.md) |
| Routing | [11.09](temas/11/09.md), [P31](practicas/p31.md) |
| Cableado | [11.07](temas/11/07.md), [P34](practicas/p34.md) |
| VPN | [11.10](temas/11/10.md), [P32](practicas/p32.md) |
| Monitorización | [11.11](temas/11/11.md), [P33](practicas/p33.md) |
| Windows Server, AD, Entra ID y seguridad | [05–09](temas/05/README.md), [15](temas/15/README.md) |

## Material de consulta

[Repaso de fundamentos](repaso.md) · [SOC Analyst Playbook](https://github.com/anths3c/soc-analyst-playbook/tree/main/01-networking) · [Anthwatch SOC Lab](https://github.com/anths3c/anthwatch-soc-lab)
