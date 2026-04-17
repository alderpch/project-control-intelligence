# Capa B — Métricas de Comportamiento

### Caracterización dinámica de actividades

---

## 1. Propósito

Definir el conjunto de métricas que describen el comportamiento de una actividad a lo largo del tiempo, utilizando su serie temporal como base.

Estas métricas no evalúan cumplimiento contra un plan.

> Evalúan cómo se comporta la actividad por sí misma.

---

## 2. Principio rector

> Antes de juzgar una actividad, hay que entender su comportamiento.

Una actividad puede:

* estar retrasada pero ser estable → controlable
* estar “en fecha” pero deteriorándose → riesgosa

Las métricas de comportamiento hacen visible esa diferencia.

---

## 3. Marco general de cálculo

---

### 3.1 Notación base

```bash
S     = serie temporal
P     = puntos REAL de la serie
P[i]  = punto en posición i

Δf(i) = diferencia entre P[i] y P[i-1]

W(i)  = peso del punto (1.0 normal, 0.5 si imputado)
```

---

### 3.2 Reglas globales

---

#### Regla 1 — Solo puntos REAL

* Los puntos GHOST no participan en cálculos
* Si hay GHOST entre dos REAL → intervalo excluido

---

#### Regla 2 — Aplicación de modificadores

Antes de calcular:

* construir conjunto efectivo de puntos
* excluir o ponderar según eventos

---

#### Regla 3 — Validez explícita

Si no se cumplen condiciones:

```bash
METRIC_UNAVAILABLE
```

No se devuelve cero.

---

#### Regla 4 — Trazabilidad obligatoria

Cada métrica declara:

* puntos usados
* puntos excluidos
* ventana aplicada
* modificadores

---

## 4. Grupo 1 — Variabilidad de fechas

---

### M-01 — ΔFinish

Cambio de fecha de fin entre updates.

---

#### Interpretación

* positivo → retraso
* negativo → recuperación
* cero → estabilidad

---

#### Uso

Base de todas las métricas de fechas.

---

### M-02 — ΔStart

Cambio de fecha de inicio.

---

#### Consideración clave

Después de inicio real:

* pierde relevancia
* si cambia → problema de calidad

---

### M-03 — FC (Frecuencia de cambio)

```bash
FC = intervalos con cambio / total intervalos
```

---

#### Interpretación

| FC  | Lectura               |
| --- | --------------------- |
| 0.0 | completamente estable |
| 0.5 | cambio frecuente      |
| 1.0 | cambia siempre        |

---

### M-04 — ACF (Amplitud de cambio)

Promedio de magnitud de cambios.

---

#### Interpretación

* bajo → micro-ajustes
* alto → reprogramaciones fuertes

---

#### Dimensiones

* promedio
* máximo
* dirección dominante

---

## 5. Grupo 2 — Estabilidad

---

### M-05 — IEF

```bash
IEF = estabilidad global de fecha
```

---

#### Combina:

* FC
* ACF

---

#### Interpretación

| IEF       | Lectura   |
| --------- | --------- |
| ≥0.85     | estable   |
| 0.60–0.84 | variable  |
| <0.60     | inestable |

---

### M-06 — VCF

Varianza de cambios de fecha.

---

#### Diferencia clave

* ACF → cuánto cambia
* VCF → qué tan irregular es

---

### M-07 — EA

Estabilidad del avance.

---

#### Detecta

* avance continuo
* avance irregular
* regresiones

---

## 6. Grupo 3 — Velocidad y ritmo

---

### M-08 — VAR

Velocidad real de avance.

```bash
VAR = ΔPCT / ΔTIEMPO
```

---

#### Uso clave

Permite proyectar fin sin baseline.

---

### M-09 — VCambioF

Velocidad de cambio de fecha.

---

#### Interpretación crítica

| Valor | Significado        |
| ----- | ------------------ |
| 0.0   | estable            |
| 0.5   | deterioro moderado |
| 1.0   | no converge        |
| >1.0  | diverge            |

---

### M-10 — ACC

Aceleración del cambio.

---

#### Interpretación

* positivo → empeora
* negativo → mejora

---

## 7. Grupo 4 — Consistencia

---

### M-11 — ICA

Consistencia del avance.

---

#### Detecta

* avance acumulado
* saltos artificiales
* reporte inconsistente

---

### M-12 — CADR

Consistencia entre:

* avance (%)
* duración restante

---

#### Interpretación

* alto → coherente
* bajo → inconsistencia estructural

---

## 8. Relación entre métricas

```bash
ΔFinish → FC → ACF → IEF
         → VCF
         → VCambioF → ACC

VAR → EA → ICA

CADR independiente
```

---

## 9. Ventanas de análisis

---

### FULL_SERIES

Historia completa

---

### ROLLING_N

Comportamiento reciente

---

### POST_EVENT

Después de revisión o cambio

---

### EXECUTION_WINDOW

Solo ejecución activa

---

## 10. Uso conjunto

Ninguna métrica se interpreta sola.

Ejemplo:

* FC alto + ACF bajo → micro-ajustes frecuentes
* FC bajo + ACF alto → pocos cambios pero grandes
* VCambioF alto + ACC positivo → deterioro acelerado

---

## 11. Limitaciones

---

### Datos insuficientes

→ métricas no disponibles

---

### Datos degradados

→ métricas con menor confianza

---

### Sensibilidad a anomalías

→ mitigado con modificadores

---

## 12. Implicación operativa

Estas métricas permiten:

* detectar deterioro antes de que sea visible en SPI
* distinguir ruido de patrón
* entender dinámica real de ejecución

---

## 13. Idea de cierre

> Las métricas no dicen si estás bien o mal.
> Dicen cómo te estás comportando.

Y eso es lo que permite anticipar lo que viene.
