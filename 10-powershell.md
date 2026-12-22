# 10 · PowerShell para administración

[Desarrollo del bloque en 6 lecciones](temas/10/README.md) · [Índice general](README.md)

[Índice](README.md) · [Tema anterior](09-nube.md)

Se necesita localizar los cinco procesos que más memoria física usan en un puesto.

## Conceptos

PowerShell trabaja con objetos. Una orden como `Get-Process` devuelve procesos con propiedades, entre ellas nombre, identificador y memoria. El operador `|` entrega cada resultado a la etapa siguiente.

`Get-Member` permite explorar las propiedades. `Where-Object` filtra elementos. `Sort-Object` los ordena. `Select-Object` escoge las propiedades o limita la cantidad de resultados.

Un listado corresponde a un instante. La propiedad CPU de Get-Process representa tiempo acumulado de procesador en segundos. Es distinta del porcentaje de uso que muestra el Administrador de tareas.

## Ejercicio

Ejecutar en PowerShell y repetir tras abrir una aplicación.

```powershell
Get-Process | Sort-Object WorkingSet64 -Descending |
    Select-Object -First 5 Id, ProcessName, @{Name='MiB';Expression={[math]::Round($_.WorkingSet64 / 1MB, 1)}}
```

`$_` representa el objeto actual. Dividir entre `1MB` expresa los bytes en MiB.

## Pregunta de repaso

¿Cómo se consultan únicamente los servicios en ejecución?

<details><summary>Ver respuesta razonada</summary>

`Get-Service | Where-Object { $_.Status -eq 'Running' }`. El filtro compara la propiedad Status de cada servicio.

</details>

[Continuar →](11-infraestructura.md)
