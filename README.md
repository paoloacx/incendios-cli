# incendios

Consulta desde el terminal las áreas quemadas por incendios forestales que
publica EFFIS, el sistema europeo de información sobre incendios forestales del
Centro Común de Investigación. Sin claves, sin registro y sin dependencias.

Sirve para ver qué ha ardido en los últimos días, para buscar un periodo
concreto y para saber cuántas hectáreas se han quemado en cada provincia.

## De dónde salen los datos

Del servidor WFS de EFFIS:

```
https://maps.effis.emergency.copernicus.eu/effis
```

Se consulta la capa `ms:modis.ba.poly`, la de áreas quemadas en polígonos, que
se cartografía con imágenes de satélite. Cada fila es un polígono quemado con
su fecha de primera detección, el país, la provincia, el municipio y la
superficie en hectáreas. El CLI pide los datos en CSV, de 500 en 500 registros, y
los va encadenando hasta terminar el periodo pedido.

Tres detalles que conviene saber antes de leer las cifras:

- La fecha es la de la primera detección por satélite, no la del origen del
  fuego.
- Los registros recientes llevan la clase `7DAYS` o `30DAYS`: son provisionales
  y su superficie todavía puede subir. Cuando la temporada se cierra, pasan a
  `FireSeason` con la superficie definitiva.
- Un mismo municipio y un mismo día pueden aparecer varias veces: son polígonos
  distintos, no filas repetidas.

## Requisitos

- Python 3.9 o superior. Usa solo la biblioteca estándar.
- Conexión a internet.

## Instalación

```sh
git clone https://github.com/paoloacx/incendios-cli.git
cd incendios-cli
./incendios --help
```

Para tenerlo en el PATH:

```sh
cp incendios ~/.local/bin/incendios
chmod +x ~/.local/bin/incendios
```

## Comandos

Los tres aceptan las mismas opciones comunes y las mismas salidas `--json` y
`--csv`.

### `incendios ultimos [--dias N]`

Lo que ha ardido en los últimos días. Por defecto mira 7 días atrás.

```sh
$ incendios ultimos --dias 30 --limite 5
38 incendios de ES desde el 2026-10-29 (548,0 ha en total)
     fecha  país  provincia  municipio        hectáreas  clase   id
2026-11-23  ES    Almería    Olula de Castro        7,0  7DAYS   871605
2026-11-23  ES    Granada    Guadix                 3,0  7DAYS   871534
2026-11-23  ES    Huelva     Almonte                1,0  7DAYS   871606
2026-11-23  ES    Teruel     Alcañiz                0,0  7DAYS   871589
2026-11-22  ES    Mallorca   Pollença             185,0  30DAYS  871503
```

### `incendios buscar --desde FECHA [--hasta FECHA]`

Los incendios de un periodo. `--desde` es obligatorio, `--hasta` por defecto es
hoy, y los dos extremos cuentan. La lista va del incendio más reciente al más
antiguo.

```sh
$ incendios buscar --desde 2025-08-01 --hasta 2025-08-31 --min-ha 1000 --limite 5
34 incendios de ES entre el 2025-08-01 y el 2025-08-31 (316.753,0 ha en total)
mostrando 5 de 34 incendios
     fecha  país  provincia  municipio          hectáreas  clase       id
2025-08-25  ES    Lugo       Quiroga              1.138,0  FireSeason  279346
2025-08-24  ES    León       Soto y Amío          1.546,0  FireSeason  279225
2025-08-21  ES    León       Murias de Paredes    7.070,0  FireSeason  277955
2025-08-16  ES    Palencia   Guardo               6.862,0  FireSeason  278483
2025-08-15  ES    Ourense    Veiga, A            25.953,0  FireSeason  278477
```

### `incendios resumen --desde FECHA [--hasta FECHA]`

Las hectáreas por provincia en un periodo, de mayor a menor, con el número de
incendios y el mayor de ellos.

```sh
$ incendios resumen --desde 2025-01-01 --hasta 2025-12-31 --limite 5
1359 incendios de ES entre el 2025-01-01 y el 2025-12-31: 49 provincias, 401.266,0 ha
provincia  país  incendios  hectáreas     mayor
Ourense    ES           86  140.601,0  37.179,0
León       ES           47   73.294,0  26.241,0
Zamora     ES           21   47.900,0  40.081,0
Cáceres    ES           70   38.975,0  17.317,0
Badajoz    ES           53   15.958,0   5.829,0
```

### Opciones comunes

| Opción | Para qué |
|---|---|
| `--pais CC` | código de país de dos letras; por defecto `ES`. Acepta también `España` |
| `--provincia TEXTO` | filtra por el nombre de la provincia, sin distinguir mayúsculas ni acentos |
| `--min-ha HA` | solo los incendios de al menos esas hectáreas |
| `--limite N` | corta la lista en N filas; sin esta opción se muestran todas |
| `--max N` | registros que se recorren como mucho, 5000 por defecto |

El nombre de la provincia es el que usa EFFIS: en España coincide con la
provincia, en Portugal son las regiones (`Beiras e Serra da Estrela`, `Douro`…).

## `--json` y `--csv`

Las dos valen para los tres comandos y escriben solo los datos, sin la línea de
resumen, que va aparte por la salida de error.

```sh
$ incendios buscar --desde 2025-08-01 --hasta 2025-08-31 --min-ha 2000 --json --limite 2
26 incendios de ES entre el 2025-08-01 y el 2025-08-31 (306.111,0 ha en total)
mostrando 2 de 26 incendios
[
  {
    "fecha": "2025-08-21",
    "pais": "ES",
    "provincia": "León",
    "municipio": "Murias de Paredes",
    "hectareas": 7070.0,
    "clase": "FireSeason",
    "id": "277955"
  },
  {
    "fecha": "2025-08-16",
    "pais": "ES",
    "provincia": "Palencia",
    "municipio": "Guardo",
    "hectareas": 6862.0,
    "clase": "FireSeason",
    "id": "278483"
  }
]
```

```sh
$ incendios resumen --desde 2025-01-01 --hasta 2025-12-31 --csv --limite 3
1359 incendios de ES entre el 2025-01-01 y el 2025-12-31: 49 provincias, 401.266,0 ha
provincia,pais,incendios,hectareas,mayor
Ourense,ES,86,140601.0,37179.0
León,ES,47,73294.0,26241.0
Zamora,ES,21,47900.0,40081.0
```

En las listas las columnas son `fecha, pais, provincia, municipio, hectareas,
clase, id`; en el resumen, `provincia, pais, incendios, hectareas, mayor`. El
CSV lleva la coma decimal en punto para que lo lean bien las hojas de cálculo y
los programas.

## Códigos de salida

| Código | Significado |
|---|---|
| 0 | hay datos |
| 1 | la consulta se hizo bien pero no hay ningún incendio que encaje |
| 2 | error de uso o de red |

## Ejemplos con otras herramientas

```sh
# los cinco incendios más grandes de 2025
incendios buscar --desde 2025-01-01 --hasta 2025-12-31 --json \
  | jq -r 'sort_by(.hectareas) | reverse | .[:5][] | "\(.hectareas) ha  \(.municipio) (\(.provincia))"'

# total de hectáreas de un año
incendios resumen --desde 2025-01-01 --hasta 2025-12-31 --json | jq '[.[].hectareas] | add'
```

## Licencia

MIT. Ver [LICENSE](LICENSE).
