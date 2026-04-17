# Capa B — Series Temporales

### Estructura de memoria de las actividades

---

## 1. Propósito

Definir la construcción, estructura y reglas de las series temporales que representan la evolución de cada actividad en el tiempo.

La serie temporal es la unidad fundamental de análisis en PCI.
Todas las métricas de comportamiento y diagnósticos dependen de su correcta construcción.

---

## 2. Principio rector

> Una serie temporal no es una lista ordenada de registros.
> Es un objeto con identidad, memoria y calidad declarada.

Si la serie está mal construida:

* las métricas serán incorrectas
* los diagnósticos serán engañosos

---

## 3. Unidad de construcción

Existe:

> **Una serie temporal por actividad por proyecto**

---

### Implicaciones

* No existe una serie por update
* No existe una serie por versión de cronograma
* La serie atraviesa todos los updates disponibles

---

### Ciclo de vida

* Se crea en la primera aparición de la actividad
* Se extiende con cada nuevo update
* No se reconstruye desde cero

---

## 4. Construcción de la serie

---

### 4.1 Agrupación por identidad

```
Paso 1:
  Tomar todos los registros normalizados del proyecto

Paso 2:
  Excluir registros con SYS_QUALITY_STATUS = QUARANTINE

Paso 3:
  Agrupar por ACT_ID_CANONICAL
```

Cada grupo representa una actividad.

---

### 4.2 Manejo de identidad incierta

```
IDENTITY_LABEL ∈ {UNCERTAIN, UNRESOLVED}
```

Acción:

* Incluir en la serie más probable (mayor GCI)
* Marcar como PENDING_RESOLUTION
* Propagar incertidumbre a la serie

---

### 4.3 Colisiones de identidad

Caso:

* mismo ACT_ID_CANONICAL en múltiples grupos

Acción:

* usar ACT_ID_ORIGINAL como desempate
* registrar evento: QA_CANONICAL_COLLISION
* no eliminar información

---

## 5. Ordenamiento temporal

---

### 5.1 Regla principal

```
Ordenar por SYS_UPDATE_SEQ ascendente
```

---

### 5.2 Regla crítica

> SYS_UPDATE_DATE no es confiable para ordenar

Porque:

* múltiples updates pueden tener la misma fecha
* el orden lógico lo define el sistema, no el calendario

---

### 5.3 Duplicados

```
Si dos registros tienen el mismo SYS_UPDATE_SEQ:
```

Acción:

* conservar el de mayor SYS_INGESTION_TS
* registrar evento: QA_DUPLICATE_UPDATE

---

### 5.4 Discontinuidad de secuencia

Ejemplo:

```bash
1, 2, 4
```

→ falta el update 3

Esto no se corrige — se modela (ver sección de discontinuidades)

---

### 5.5 Índice interno de la serie

```
SERIES_POSITION = 1, 2, 3, ...
```

Independiente de UPDATE_SEQ

Ejemplo:

| UPDATE_SEQ | SERIES_POSITION |
| ---------- | --------------- |
| 1          | 1               |
| 2          | 2               |
| 5          | 3               |
| 6          | 4               |

---

## 6. Separación CURRENT vs BASELINE

---

### 6.1 Serie principal

Solo existe una serie:

> Serie CURRENT

Contiene:

* estado planificado en cada update
* evolución real

---

### 6.2 Baseline como referencia

No es serie.

Se adjunta como:

* BL0 (inmutable)
* BL_CURRENT (puede cambiar con revisiones)

---

### 6.3 Evento de revisión

Cuando cambia baseline:

```
Evento: SCH_REVISION
```

No se reescribe la serie.

---

## 7. Discontinuidades

---

### 7.1 Definición

Una actividad desaparece en un update.

---

### 7.2 Detección

```
Presente en N
Ausente en N+1
```

---

### 7.3 Caso normal (actividad terminada)

Si:

```
EXECUTION_STATUS = COMPLETED
```

→ cierre normal de serie

---

### 7.4 Caso anómalo (desaparición)

Se crea:

> Punto GHOST

---

### 7.5 Estructura de GHOST

* SERIES_POSITION asignada
* SYS_UPDATE_SEQ presente
* estado = NULL
* tipo = GHOST
* calidad = WARNING

Evento:

```
ID_DISCONTINUED
```

---

### 7.6 Persistencia de ausencia

| Ausencias consecutivas | Estado                    |
| ---------------------- | ------------------------- |
| 1                      | GHOST temporal            |
| 2                      | GHOST confirmado          |
| 3+                     | SERIES_STATUS = SUSPENDED |

---

## 8. Reactivaciones

---

### 8.1 Definición

Actividad reaparece después de ausencia.

---

### 8.2 Validación

Comparar:

* ID original
* nombre
* WBS
* tipo

---

### 8.3 Resultado

| Caso                  | Acción             |
| --------------------- | ------------------ |
| Identidad consistente | continuar serie    |
| Identidad dudosa      | continuar con flag |
| Identidad diferente   | nueva serie        |

Evento:

```
ID_REACTIVATED
```

---

### 8.4 Tratamiento de GHOST

Se actualizan:

```
GHOST_REASON = REACTIVATED_LATER
```

---

## 9. Calidad de la serie

---

### 9.1 Longitud

| Estado   | Puntos |
| -------- | ------ |
| MINIMAL  | 1      |
| SHORT    | 2-3    |
| ADEQUATE | 4-6    |
| RICH     | 7-12   |
| EXTENDED | 13+    |

---

### 9.2 Calidad de identidad

Basado en GCI:

* CERTAIN
* HIGH
* PROBABLE
* UNCERTAIN
* DISPUTED

---

### 9.3 Calidad de datos

Basado en:

* completitud
* proporción de warnings

---

### 9.4 Regla global

> La calidad total es el peor de los tres componentes

---

## 10. Estructura del objeto serie

---

### 10.1 Componentes

```
Serie =
  Cabecera
  Referencia baseline
  Línea de tiempo
  Resumen de eventos
```

---

### 10.2 Cabecera

Contiene:

* identidad
* estado
* calidad
* métricas agregadas

---

### 10.3 Línea de tiempo

Lista ordenada de puntos:

---

#### Punto REAL

* estado completo
* fechas
* avance
* eventos

---

#### Punto GHOST

* sin estado
* representa ausencia
* contiene eventos

---

## 11. Eventos en la serie

---

### 11.1 Tipos

---

#### ANNOTATION

* no afecta cálculos
* solo contexto

Ejemplos:

* inicio
* completitud

---

#### MODIFIER

* afecta cálculos

Ejemplos:

* excluir puntos
* reducir peso
* reiniciar ventana

---

### 11.2 Principio clave

> Los eventos no cambian datos. Cambian la forma de interpretarlos.

---

## 12. Ventanas de análisis

---

### FULL_SERIES

Toda la historia

---

### ROLLING_N

Últimos N puntos

---

### POST_EVENT

Después de un evento

---

### EXECUTION_WINDOW

Solo puntos en ejecución

---

## 13. Regla estructural final

> La serie nunca tiene huecos.

Si falta información:

* se representa (GHOST)
* no se ignora

---

## 14. Implicación operativa

Sin esta estructura:

* no hay comportamiento
* no hay métricas válidas
* no hay diagnóstico confiable

---

## 15. Idea de cierre

> La serie temporal es la memoria del proyecto.
> Sin memoria, no existe comportamiento.
