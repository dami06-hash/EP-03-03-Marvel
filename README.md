# EP.03.03 Proyecto (Equipo 3) — Análisis de Grafos: La Red Social de Marvel

**José de Jesús Rodríguez Vargas — 125052284 — Equipo 3**
**Damian Vidales Hernandez - 125051960 - Equipo 3** 
**Manejo Masivo de Datos — EP.03.03 Proyecto (Equipo)**
**UPQ — Mtro. Jose Javier Moya Moya**

## Qué resuelve

Analizamos la red social de los personajes de Marvel con Apache Spark (RDD): cada personaje es un nodo y dos personajes están conectados si aparecieron juntos en al menos un cómic.

- **Actividad 1 — Héroe más popular:** Captain America (ID 859), con **1,933** conexiones distintas. Top 10 completo en el notebook.
- **Actividad 2 — Héroe menos popular:** 19 personajes con **0 conexiones** (p. ej. CLUMSY FOULUP, FENRIS, KULL); otros 53 tienen solo 1 conexión.
- **Actividad 3 (bonus) — Grados de separación Spider-Man → Iron Man:** distancia **1** (aparecieron juntos; camino directo 5306 → 2664), con BFS sobre el grafo RDD.

**Datos verificados por Spark:** 6,486 nodos, 336,534 pares dirigidos (168,267 aristas no dirigidas).
Nota: la guía del proyecto indica 427,486 aristas, pero el archivo real calcula 336,534 pares dirigidos; los números del notebook son los calculados sobre el archivo real.

## Datos

Del repositorio del maestro (github.com/josepgarcia/datos, rama main):

- `superhero/Marvel+Graph` — lista de adyacencia (`heroe vecino1 vecino2 ...`)
- `superhero/Marvel+Names` — `id "NOMBRE"` (19,428 nombres, latin-1)

El notebook descarga los datos solo a `DATOS/` si no existen. Los datasets **no** se suben al repo (ver `.gitignore`).

## Cómo correrlo

Requisitos: Python 3.12, Java 17, `pyspark==3.5.3`, `jupyter`, `nbconvert`.

```bash
export JAVA_HOME=<ruta a tu JRE 17>
export PATH="$JAVA_HOME/bin:$PATH"
export _JAVA_OPTIONS="-Djava.net.preferIPv4Stack=true"
export SPARK_LOCAL_IP=127.0.0.1
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=600 EP.03.03_Marvel.ipynb
```

El PDF con el notebook ejecutado es `EP.03.03_Marvel.pdf`.
