# Capa C — Perfiles de Comportamiento

### Tipología dinámica de actividades

---

## 1. Propósito

Clasificar el comportamiento de cada actividad en un perfil reconocible, a partir de la combinación de métricas de Capa B.

El perfil responde a la pregunta:

> ¿Qué tipo de comportamiento está exhibiendo esta actividad?

---

## 2. Principio rector

> Una métrica informa. Un perfil interpreta.

Las métricas por sí solas:

* requieren lectura técnica
* pueden ser ambiguas
* no son directamente accionables

El perfil:

* sintetiza múltiples métricas
* reduce ambigüedad
* permite reconocimiento inmediato

---

## 3. Rol dentro del sistema

Los perfiles son el primer nivel de interpretación:

```bash
Métricas → Perfil → Patrón → Señal → Narrativa
```

---

## 4. Variables de entrada

Cada perfil se construye a partir de variables derivadas de métricas:

---

### Variabilidad

* FC (frecuencia de cambio)
* ACF (amplitud de cambio)
* ACF_DIR (dirección dominante)

---

### Estabilidad

* IEF (estabilidad de fechas)
* VCF_CV (variabilidad relativa)
* EA (estabilidad de avance)

---

### Velocidad

* VAR (velocidad de avance)
* VCambioF (velocidad de deslizamiento)
* ACC (aceleración)

---

### Consistencia

* ICA (consistencia de avance)
* CADR (coherencia interna)

---

### Contexto de serie

* TNF (tendencia neta de fecha)
* eventos relevantes (regresión, suspensión, revisión)
* cantidad de puntos disponibles

---

## 5. Reglas de asignación

---

### 5.1 Evaluación secuencial

Los perfiles se evalúan en orden de prioridad.

> El primer perfil cuya condición se cumple es el asignado.

---

### 5.2 Exclusividad

Una actividad tiene un único perfil principal.

Puede tener:

* perfil principal
* perfiles secundarios (opcional, para análisis avanzado)

---

### 5.3 Validación

Si no se cumplen condiciones mínimas:

```bash
PERFIL = P-00
```

---

## 6. Catálogo de perfiles

---

### P-00 — Datos insuficientes

---

#### Condición

* menos de 3 puntos
* métricas no disponibles
* calidad pobre

---

#### Significado

No se puede caracterizar comportamiento.

---

#### Implicación

* solo estado puntual
* sin diagnóstico

---

---

### P-01 — Comportamiento estable positivo

---

#### Condición

* IEF alto
* FC bajo
* dirección estable o hacia mejora
* avance consistente

---

#### Significado

Actividad controlada y predecible.

---

#### Lectura operativa

* no requiere intervención
* referencia de buen comportamiento

---

---

### P-02 — Comportamiento estable neutral

---

#### Condición

* IEF alto
* FC bajo
* retraso presente
* sin aceleración

---

#### Significado

Retraso controlado.

---

#### Lectura operativa

* monitorear
* no urgente

---

---

### P-03 — Deterioro activo

---

#### Condición

* FC alto
* ACF significativo
* dirección hacia retraso
* tendencia neta positiva

---

#### Significado

La actividad se está deteriorando.

---

#### Lectura operativa

* problema en curso
* requiere análisis

---

---

### P-04 — Deterioro acelerado

---

#### Condición

* VCambioF alto
* ACC positivo
* tendencia de empeoramiento

---

#### Significado

El deterioro no solo existe — está aumentando.

---

#### Lectura operativa

* alta urgencia
* tendencia peligrosa

---

---

### P-05 — Riesgo de no convergencia

---

#### Condición

```bash
VCambioF ≥ 1.0
```

---

#### Significado

La actividad no puede alcanzar su objetivo bajo el comportamiento actual.

---

#### Lectura operativa

* situación crítica
* requiere decisión inmediata

---

---

### P-06 — Comportamiento caótico

---

#### Condición

* alta variabilidad
* cambios en ambas direcciones
* sin tendencia dominante

---

#### Significado

No hay patrón reconocible.

---

#### Lectura operativa

* no se puede proyectar
* requiere análisis de causa raíz

---

---

### P-07 — Recuperación sostenida

---

#### Condición

* ACC negativo
* cambios hacia mejora
* consistencia en múltiples puntos

---

#### Significado

La actividad está revirtiendo deterioro.

---

#### Lectura operativa

* señal positiva
* confirmar persistencia

---

---

### P-08 — Avance sin movimiento de fecha

---

#### Condición

* FC bajo
* VAR positivo

---

#### Significado

La actividad avanza pero la fecha no cambia.

---

#### Lectura operativa

* puede ser positivo
* o señal de cronograma no actualizado

---

---

### P-09 — Avance paralizado

---

#### Condición

* sin avance real
* actividad en ejecución

---

#### Significado

Actividad detenida o mal reportada.

---

#### Lectura operativa

* intervención necesaria

---

---

### P-10 — Inestabilidad post-revisión

---

#### Condición

* revisión reciente
* baja estabilidad posterior

---

#### Significado

La revisión no resolvió el problema.

---

#### Lectura operativa

* problema estructural

---

## 7. Relaciones entre perfiles

---

### Jerarquía de severidad

```bash
P-05 > P-04 > P-03 > P-06 > P-02 > P-01
```

---

### Compatibilidad

* P-07 puede coexistir con P-02 o P-03 (recuperación desde deterioro)
* P-06 no combina con perfiles estables
* P-01 excluye perfiles de deterioro

---

## 8. Limitaciones

---

### Ambigüedad

Algunas actividades pueden no encajar claramente.

→ usar P-15 (sin diagnóstico claro en capa siguiente)

---

### Sensibilidad a datos

* datos pobres → perfil incorrecto
* mitigado con calidad de serie

---

## 9. Implicación operativa

El perfil permite:

* identificar rápidamente tipo de problema
* reducir dependencia de análisis manual
* habilitar clasificación masiva de actividades

---

## 10. Idea de cierre

> El perfil convierte números en significado.

Es el primer paso para que el sistema deje de medir…
y empiece a entender.
