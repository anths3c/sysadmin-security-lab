[Índice](../README.md) · [DHCP y APIPA](apipa.md)

# IPv4 · Cómo calcular una subred

Para calcular la red hacen falta **la dirección IP y la máscara o el prefijo**. Una misma IP puede pertenecer a bloques de distinto tamaño.

## Qué representa cada dirección

| Concepto | Cómo se obtiene | Ejemplo con 10.10.20.10/24 |
| --- | --- | --- |
| Dirección de red | Primer valor del bloque, bits de host a cero | 10.10.20.0 |
| Primera IP utilizable | Red + 1 | 10.10.20.1 |
| Última IP utilizable | Broadcast − 1 | 10.10.20.254 |
| Broadcast o difusión | Último valor del bloque, bits de host a uno | 10.10.20.255 |
| Hosts utilizables | Total de direcciones − 2 | 254 |

La dirección de red identifica la subred completa. El broadcast permite dirigir un paquete a todos los equipos de esa subred. En una subred IPv4 convencional ambos extremos quedan reservados.

**¿Y la puerta de enlace?** Es la dirección de un router que permite alcanzar otras redes. Se elige al diseñar la red. Puede ser la primera dirección utilizable, la última u otra libre. No se deduce de la máscara.

## Ejemplo 1 · 10.10.20.10/24

Una IPv4 tiene 32 bits repartidos en cuatro grupos de 8 llamados octetos. El prefijo /24 fija los tres primeros octetos. La máscara es 255.255.255.0.

1. Bits de host = 32 − 24 = **8**.
2. Direcciones totales = 2⁸ = **256**. Al contar desde cero, el último octeto va de 0 a 255.
3. El bloque empieza en 10.10.20.0 y termina en 10.10.20.255.
4. Al excluir los extremos quedan **254 hosts**, del .1 al .254.

### ¿Por qué se eligió 10.10.20.10 para DC01?

En Terreta se eligió 10.10.20.0/24 para servidores. El 20 ayuda a recordar el segmento. Se apartó la .1 para el futuro router y se eligió la .10 para localizar fácilmente el servidor de dominio y DNS. La .11 también habría sido válida si estuviera libre. Ninguna regla de IPv4 obliga al servidor a terminar en .10.

Una IP reservada en el plan sigue contando dentro de la capacidad. Con .1 y .10 apartadas hay **254 utilizables y 252 disponibles** para otras asignaciones si no hay más reservas.

## Método del salto para otras máscaras

1. Localizar de izquierda a derecha el primer octeto de la máscara distinto de 255.
2. Calcular el salto con **256 − valor de ese octeto**.
3. Buscar el múltiplo del salto más alto que no supere el octeto correspondiente de la IP. Ese es el inicio del bloque.
4. Copiar los octetos anteriores y rellenar los posteriores con ceros para obtener la red.
5. El broadcast está una dirección antes de la siguiente red. En el octeto del salto usar inicio + salto − 1 y rellenar los posteriores con 255.
6. Sumar uno a la red y restar uno al broadcast para obtener la primera y la última IP. La capacidad es **2 elevado a (32 − prefijo), menos 2**.

### Ejemplo 2 · 10.10.20.78/26

La máscara es 255.255.255.192. El salto es 256 − 192 = **64**. Los bloques del último octeto son 0–63, **64–127**, 128–191 y 192–255. El 78 cae en el segundo.

| Red | Primera IP | Última IP | Broadcast | Hosts |
| --- | --- | --- | --- | ---: |
| 10.10.20.64 | 10.10.20.65 | 10.10.20.126 | 10.10.20.127 | 2⁶ − 2 = 62 |

Aquí la red termina en .64 y el broadcast en .127. Memorizar .0 y .255 solo funciona para ciertos prefijos.

### Ejemplo 3 · 10.10.21.30/23

La máscara es 255.255.254.0. El salto de **2** se aplica al tercer octeto. El 21 cae en el bloque 20–21. El cuarto octeto recorre todos los valores de 0 a 255.

| Red | Primera IP | Última IP | Broadcast | Hosts |
| --- | --- | --- | --- | ---: |
| 10.10.20.0 | 10.10.20.1 | 10.10.21.254 | 10.10.21.255 | 2⁹ − 2 = 510 |

En esta /23, 10.10.20.255 y 10.10.21.0 están dentro del rango de hosts.

## Tabla de consulta

| Prefijo | Máscara | Bits de host | Direcciones | Hosts |
| --- | --- | ---: | ---: | ---: |
| /16 | 255.255.0.0 | 16 | 65536 | 65534 |
| /23 | 255.255.254.0 | 9 | 512 | 510 |
| /24 | 255.255.255.0 | 8 | 256 | 254 |
| /25 | 255.255.255.128 | 7 | 128 | 126 |
| /26 | 255.255.255.192 | 6 | 64 | 62 |
| /27 | 255.255.255.224 | 5 | 32 | 30 |
| /28 | 255.255.255.240 | 4 | 16 | 14 |
| /29 | 255.255.255.248 | 3 | 8 | 6 |
| /30 | 255.255.255.252 | 2 | 4 | 2 |

La resta de dos corresponde a subredes convencionales. Un enlace punto a punto /31 puede usar las dos direcciones. Un /32 identifica una sola dirección.

## Practicar sin mirar la solución

Calcular los cinco datos para 10.10.10.30/24 y 192.168.5.170/27.

<details>
<summary>Ver resultados y razonamiento</summary>

| IP | Red | Primera | Última | Broadcast | Hosts |
| --- | --- | --- | --- | --- | ---: |
| 10.10.10.30/24 | 10.10.10.0 | 10.10.10.1 | 10.10.10.254 | 10.10.10.255 | 254 |
| 192.168.5.170/27 | 192.168.5.160 | 192.168.5.161 | 192.168.5.190 | 192.168.5.191 | 30 |

En /24 varía todo el último octeto. En /27 la máscara termina en 224, el salto es 32 y 170 queda entre 160 y 191.

</details>
