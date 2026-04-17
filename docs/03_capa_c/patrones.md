# Capa C — Patrones de Situación

### Diagnóstico contextual de actividades

---

## 1. Propósito

Traducir los perfiles de comportamiento en diagnósticos situacionales, incorporando el contexto operativo del proyecto.

El patrón responde a la pregunta:

> ¿Qué significa este comportamiento en este contexto?

---

## 2. Principio rector

> El comportamiento sin contexto confunde.
> El comportamiento con contexto orienta.

Un mismo perfil puede significar cosas completamente distintas dependiendo de:

* criticidad
* fase del proyecto
* cercanía a hitos
* holgura disponible

---

## 3. Rol dentro del sistema

```bash
Métricas → Perfil → Patrón → Señal → Narrativa
```

El patrón es el primer nivel donde aparece el concepto de:

> **diagnóstico operativo**

---

## 4. Variables de contexto

---

### 4.1 Fase del proyecto

| Fase    | Definición       |
| ------- | ---------------- |
| EARLY   | < 20% del tiempo |
| MID     | 20% – 70%        |
| LATE    | 70% – 90%        |
| CLOSING | > 90%            |

---

### 4.2 Criticidad

```bash
IS_CRITICAL = TRUE / FALSE
```

---

### 4.3 Holgura

```bash
TOTAL_FLOAT
```

Comparada contra retraso acumulado.

---

### 4.4 Hitos cercanos

```bash
TIENE_HITO_CERCANO = TRUE si hito < 30 días
```

---

### 4.5 Retraso acumulado

```bash
TNF = tendencia neta de fecha
```

---

### 4.6 Calidad de serie

```bash
SERIES_OVERALL_QUALITY
```

---

## 5. Lógica de evaluación

---

### 5.1 Prioridad

Los patrones se evalúan en orden.

> El primero que aplica es el principal.

---

### 5.2 Combinación

* puede haber patrones secundarios
* el principal define la señal

---

### 5.3 Exclusión

Algunos patrones son mutuamente excluyentes.

---

## 6. Catálogo de patrones

---

### C-01 — Convergencia imposible

---

#### Condición

```bash
PERFIL = P-05
```

---

#### Diagnóstico

La actividad no puede alcanzar su objetivo bajo el comportamiento actual.

---

#### Implicación

* retraso crece más rápido que el tiempo
* no converge

---

#### Nivel

CRÍTICO absoluto

---

---

### C-02 — Deterioro en ruta crítica

---

#### Condición

* PERFIL ∈ {P-03, P-04}
* IS_CRITICAL = TRUE

---

#### Diagnóstico

El deterioro impacta directamente la fecha del proyecto.

---

#### Nivel

CRÍTICO

---

---

### C-03 — Deterioro con hito cercano

---

#### Condición

* PERFIL ∈ {P-03, P-04}
* TIENE_HITO_CERCANO = TRUE

---

#### Diagnóstico

El comportamiento amenaza cumplimiento inmediato.

---

#### Nivel

ALTO

---

---

### C-04 — Deterioro en fase final

---

#### Condición

* PERFIL ∈ {P-03, P-04}
* FASE ∈ {LATE, CLOSING}

---

#### Diagnóstico

No hay margen para absorber más deterioro.

---

#### Nivel

ALTO

---

---

### C-05 — Deterioro con holgura

---

#### Condición

* PERFIL ∈ {P-03, P-04}
* NO crítica
* holgura suficiente

---

#### Diagnóstico

El deterioro existe pero está contenido.

---

#### Nivel

MEDIO

---

---

### C-06 — Caos en actividad crítica

---

#### Condición

* PERFIL = P-06
* crítica o con hito

---

#### Diagnóstico

No se puede proyectar el comportamiento.

---

#### Nivel

ALTO

---

---

### C-07 — Caos con amortiguación

---

#### Condición

* PERFIL = P-06
* no crítica
* con holgura

---

#### Diagnóstico

El sistema absorbe el caos… por ahora.

---

#### Nivel

MEDIO

---

---

### C-08 — Retraso estable manejable

---

#### Condición

* PERFIL = P-02
* holgura ≥ retraso

---

#### Diagnóstico

Retraso controlado.

---

#### Nivel

BAJO–MEDIO

---

---

### C-09 — Retraso sin cobertura

---

#### Condición

* PERFIL = P-02
* holgura < retraso

---

#### Diagnóstico

Retraso supera capacidad de absorción.

---

#### Nivel

MEDIO

---

---

### C-10 — Recuperación confirmada

---

#### Condición

* PERFIL = P-07
* mejora consistente

---

#### Diagnóstico

Recuperación real.

---

#### Nivel

INFORMATIVO positivo

---

---

### C-11 — Recuperación incipiente

---

#### Condición

* PERFIL = P-07
* evidencia limitada

---

#### Diagnóstico

Posible recuperación.

---

#### Nivel

BAJO

---

---

### C-12 — Paralización en ejecución

---

#### Condición

* PERFIL = P-09

---

#### Diagnóstico

Actividad detenida o mal reportada.

---

#### Nivel

* crítica → ALTO
* no crítica → MEDIO

---

---

### C-13 — Inestabilidad post-revisión

---

#### Condición

* PERFIL = P-10

---

#### Diagnóstico

Revisión no efectiva.

---

#### Nivel

MEDIO–ALTO

---

---

### C-14 — Comportamiento saludable

---

#### Condición

* PERFIL = P-01
* sin retraso

---

#### Diagnóstico

Actividad bajo control.

---

#### Nivel

INFORMATIVO

---

---

### C-15 — Sin diagnóstico claro

---

#### Condición

No encaja en ningún patrón.

---

#### Diagnóstico

Ambigüedad.

---

#### Nivel

INFORMATIVO

---

## 7. Reglas de combinación

---

### Prioridad absoluta

C-01 domina todo.

---

### Jerarquía

Se reporta el patrón más crítico.

---

### Complementariedad

Ejemplo:

* recuperación + retraso → diagnóstico combinado

---

### Exclusión

Ejemplo:

* estable positivo vs deterioro → error de datos

---

## 8. Modulación por calidad

---

### Calidad alta

Diagnóstico directo

---

### Calidad degradada

Agregar advertencia

---

### Calidad pobre

* reducir nivel de urgencia
* recomendar validación

---

## 9. Persistencia

---

### Regla

Si patrón se repite sin cambio:

* escalar urgencia

---

### Ejemplo

* MEDIO → ALTO tras 3 ciclos
* ALTO → CRÍTICO tras 2 ciclos

---

## 10. Nivel de agregación

---

### Actividad individual

Diagnóstico base

---

### Nivel WBS

Si múltiples actividades comparten patrón:

* generar señal sistémica

---

## 11. Implicación operativa

El patrón permite:

* priorizar actividades
* enfocar reuniones de control
* evitar ruido

---

## 12. Idea de cierre

> El perfil dice cómo se comporta.
> El patrón dice por qué importa.

Y eso es lo que permite decidir.
