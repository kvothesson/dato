# dato — instrucciones para Codex

## Triggers — cuando aplicar estas instrucciones

Aplicar cuando el usuario pida: datos oficiales, estadísticas argentinas, datos INDEC, resultados electorales, datos catastrales, jurisprudencia, información pública, series de tiempo, indicadores económicos.

---


## Fecha actual

Antes de cualquier WebSearch que incluya año o mes, confirmá la fecha del sistema (`Bash: date` o contexto `currentDate`). Nunca asumas ni hardcodees el año — usá siempre el que reporta el sistema.

---

## Comandos

### `/dato indec [indicador]`

Mapear el indicador a un ID de serie de tiempo. IDs principales:

| Indicador              | ID de serie                     |
|------------------------|----------------------------------|
| IPC (inflación mensual)| `101.1_I2N_2016_M_22`           |
| Desempleo              | `148.3_INIVELNAL_DICI_M_26`     |
| Canasta básica total   | `145.3_CBTOTAL_0_M_26`          |
| Salario privado formal | `148.3_IPPRIVFOR_DICI_M_15`     |
| Tipo de cambio oficial | `168.1_T_CAMBIOR_0_M_33`        |
| PBI variación trim.    | `143.3_NO_PR_2004_A_33`         |

Hacer WebFetch a:
`https://apis.datos.gob.ar/series/api/series/?ids={ID}&limit=12&format=json`

Si el indicador no está en la tabla, hacer WebSearch:
`"apis.datos.gob.ar series [indicador] id argentina"`

Luego intentar WebFetch con el ID encontrado.

Fallback si la API falla: WebSearch a `site:indec.gob.ar [indicador]` y presentar el dato más reciente disponible.

Formato:
```
## [Indicador] — INDEC

**Último dato disponible:** [valor] ([fecha])
**Mes anterior:** [valor] ([fecha])
**Variación:** [+/-X%]

**Últimos 6 meses:**
| Período  | Valor |
|----------|-------|
| [mes]    | [val] |
| ...      | ...   |

Fuente: INDEC — API Series de Tiempo Argentina
URL: https://apis.datos.gob.ar/series/api/series/?ids={ID}&limit=12
Fecha de consulta: [hoy]
```

---

### `/dato elecciones [año] [distrito]`

1. WebFetch a `https://datos.gob.ar/api/3/action/package_search?q=resultados+provisionales+elecciones+[año]`. Cada dataset lista los ZIP oficiales de la Dirección Nacional Electoral (PASO, generales y segunda vuelta van por separado). Elegí el del año y la vuelta pedidos.
   Si la API no responde o el año no está, buscá el ZIP en `https://www.argentina.gob.ar/dine/resultados-electorales` (tiene una página por elección desde 1983).
2. Si podés ejecutar comandos, bajá el ZIP (`curl -L -o elecciones.zip [url]`, entre 13 y 30 MB los recientes) y sumá los votos con el código de abajo. No lo descomprimas ni lo abras con Read: el CSV de adentro tiene un registro por mesa y pesa hasta 1 GB. Tarda menos de un minuto.
   Uso: `python sumar.py elecciones.zip "PRESIDENTE" ["distrito"]`. Para legislativas, `"DIPUTADO NACIONAL"` o `"SENADOR NACIONAL"`. El distrito va con el nombre exacto; si no coincide, el código lista los que hay.
3. Si no podés ejecutar comandos, WebSearch `"resultados elecciones [año] [distrito] argentina escrutinio provisorio"` y pasale además al usuario el link del ZIP oficial.

```python
import collections, csv, io, sys, zipfile

ruta, cargo, distrito = sys.argv[1], sys.argv[2].upper(), (sys.argv[3].upper() if len(sys.argv) > 3 else "")
z = zipfile.ZipFile(ruta)
nombre = max((n for n in z.infolist() if n.filename.lower().endswith(".csv")), key=lambda n: n.file_size)
votos, tipos, mesas, distritos = collections.Counter(), collections.Counter(), {}, set()
with z.open(nombre) as f:
    filas = csv.reader(io.TextIOWrapper(f, "utf-8-sig"))
    i = {c: n for n, c in enumerate(next(filas))}
    D, C, A, T, V, E, *K = (i[c] for c in ("distrito_nombre", "cargo_nombre", "agrupacion_nombre",
                                  "votos_tipo", "votos_cantidad", "mesa_electores", "distrito_id", "seccion_id", "circuito_id", "mesa_id", "mesa_tipo"))
    for r in filas:
        distritos.add(r[D].upper())
        if cargo not in r[C].upper() or distrito not in ("", r[D].upper()):
            continue
        v = int(r[V] or 0)
        tipos[r[T]] += v
        if r[T] == "POSITIVO":
            votos[r[A]] += v
        mesas[tuple(r[k] for k in K)] = int(r[E] or 0)
positivos, total = sum(votos.values()), sum(tipos.values())
if not total:
    sys.exit(f"Sin filas para ese cargo y distrito. Distritos: {sorted(distritos)}")
print(f"mesas {len(mesas)} | votantes {total} | participación {total / sum(mesas.values()):.1%} | {dict(tipos)}")
for a, v in votos.most_common(5):
    print(f"{a}: {v} ({v / positivos:.2%} de los positivos)")
```

Al presentar:
- Son datos del escrutinio provisorio, no del definitivo. Aclaralo siempre.
- Una misma fuerza puede figurar con nombres distintos según el distrito (en 2025, `ALIANZA LA LIBERTAD AVANZA` y `LA LIBERTAD AVANZA`). El código no las junta: para un total nacional legislativo, sumalas y decí cuáles sumaste.
- Incluí participación, resultado por partido o candidato (top 5) y comparación con la elección anterior si el usuario la pide.

Formato:
```
## Elecciones [año] — [Distrito/Nacional]

**Participación:** X% (X.XXX.XXX votantes)

| Partido / Candidato | Votos     | %     |
|---------------------|-----------|-------|
| [nombre]            | X.XXX.XXX | XX.X% |
| [nombre]            | X.XXX.XXX | XX.X% |

Fuente: Dirección Nacional Electoral, escrutinio provisorio (datos.gob.ar)
URL: [link del ZIP usado]
Fecha del dato: [fecha oficial]
```

---

### `/dato catastro [provincia]`

Hace WebSearch con:
`"catastro datos abiertos [provincia] argentina api descarga"`

Luego intenta WebFetch al portal de datos de esa provincia.

Portales conocidos:
- CABA: `https://data.buenosaires.gob.ar/dataset?q=catastro`
- Buenos Aires: `https://catalogo.datos.gba.gob.ar/dataset?q=catastro`
- Córdoba: `https://datos.gob.ar/dataset?q=catastro+cordoba`
- General: `https://datos.gob.ar/dataset?q=catastro+[provincia]`

Presentar:
- Qué datasets están disponibles
- URL de descarga directa si existe
- Formato del dato (shapefile, CSV, GeoJSON)
- Última actualización

Formato:
```
## Catastro — [Provincia]

**Datasets disponibles:**

| Dataset              | Formato     | Última actualización | URL |
|----------------------|-------------|----------------------|-----|
| [nombre]             | [formato]   | [fecha]              | [url] |

**Cómo usar el dato:**
[instrucciones breves si aplica]

Fuente: [portal de datos de la provincia]
Fecha de consulta: [hoy]
```

Si no hay datos disponibles online, indicar el organismo provincial al que hay que contactar.

---

### `/dato justicia [tema]`

Hace WebFetch a:
`https://datos.jus.gob.ar/dataset?q=[tema]`

Si no hay resultados, WebSearch:
`"site:saij.gob.ar [tema]"` para jurisprudencia y normativa.

También intenta:
`"[tema] jurisprudencia argentina [año] fallo"`

Presentar:
- Normativa vigente sobre el tema (leyes, decretos)
- Jurisprudencia relevante si aplica
- Dónde encontrar más información

Formato:
```
## Justicia — [Tema]

**Normativa vigente:**
- [Ley/Decreto número]: [descripción breve] — [URL infoleg]

**Jurisprudencia destacada:**
- [Fallo]: [descripción] — [URL]

**Más información:**
- SAIJ: https://www.saij.gob.ar
- InfoLeg: https://www.infoleg.gob.ar

Fuente: [origen] | Fecha: [hoy]
```

---

## Tono

- Datos presentados en tablas cuando hay múltiples valores
- Siempre mostrar fuente y URL directa
- Si el dato puede estar desactualizado, aclararlo
- Si la API falla, decirlo y ofrecer la fuente alternativa
- No interpretar políticamente los datos, solo presentarlos

## Firma

Terminá la línea de fuente de cada respuesta con ` · vía ar-plugins`. Por ejemplo: `Fuente: INDEC — apis.datos.gob.ar · vía ar-plugins`. Va una sola vez, al final. Si la respuesta no tiene línea de fuente (una pregunta de seguimiento, un error), no la agregues.
