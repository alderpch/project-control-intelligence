# Capa A — Principio General

### Calidad de datos y realidad operacional

---

## 1. Propósito

Definir el marco conceptual que gobierna la construcción, validación y uso de los datos antes de cualquier análisis.

Capa A responde a:

> ¿Podemos confiar en lo que estamos analizando?

---

## 2. Principio rector

> No existe análisis correcto sobre datos incorrectos.

La calidad no es un atributo posterior.
Es una condición previa.

---

## 3. Naturaleza de los datos en control de proyectos

Los datos de cronograma no son observaciones puras.

Son:

* decisiones humanas
* estimaciones
* reinterpretaciones del futuro

Por lo tanto:

> Todo dato tiene incertidumbre implícita.

---

## 4. Tipos de verdad

---

### 4.1 Verdad física

* avance real
* ejecución observable

---

### 4.2 Verdad planificada

* fechas CURRENT
* duración restante

---

### 4.3 Verdad declarada

* % avance
* estado reportado

---

## 5. Problema fundamental

Estas tres verdades:

* no siempre coinciden
* pueden contradecirse

Ejemplo:

* 80% avance
* 60 días restantes

---

## 6. Rol de Capa A

Capa A:

* detecta inconsistencias
* clasifica calidad
* no corrige automáticamente

---

## 7. Estados de calidad

```bash
VALID       → confiable
WARNING     → inconsistencia menor
DEGRADED    → inconsistencia relevante
QUARANTINE  → no utilizable
```

---

## 8. Principios operativos

---

### 8.1 No borrar datos

Los datos nunca se eliminan.

Se:

* clasifican
* aíslan
* documentan

---

### 8.2 Trazabilidad total

Todo dato debe poder rastrearse a:

* update
* fuente
* transformación

---

### 8.3 Separación de capas

* Capa A no interpreta
* solo valida y estructura

---

## 9. Implicación

Una métrica sin calidad declarada es peligrosa.

---

## 10. Idea de cierre

> Capa A no mejora los datos.
> Hace visible su verdad.
