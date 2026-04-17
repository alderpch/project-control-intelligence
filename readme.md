# Project Control Intelligence

### Behavioral System for Schedule Analysis

---

## 1. Propósito del sistema

Project Control Intelligence (PCI) es un sistema estructurado para analizar el comportamiento dinámico de actividades de cronograma a partir de datos históricos de actualizaciones (updates), con el objetivo de transformar datos operativos en diagnósticos accionables para la toma de decisiones.

El sistema no busca reemplazar herramientas como Primavera P6, sino extender su capacidad analítica:

* P6 describe el estado
* PCI interpreta el comportamiento

---

## 2. Problema que resuelve

En el control tradicional de proyectos:

* Las métricas (SPI, SV, fechas) son estáticas
* No capturan cómo evoluciona una actividad en el tiempo
* No distinguen entre:

  * retraso estable
  * deterioro acelerado
  * comportamiento caótico

Resultado:
Se toman decisiones sobre síntomas, no sobre dinámicas.

PCI introduce una capa de análisis basada en comportamiento para responder:

> ¿Qué está haciendo realmente esta actividad a lo largo del tiempo?

---

## 3. Principio fundamental

> Una actividad no es un registro. Es una serie temporal con memoria.

Las métricas no se calculan directamente sobre registros aislados, sino sobre la historia completa de cada actividad.

---

## 4. Arquitectura del sistema

PCI está compuesto por tres capas secuenciales:

---

### Capa A — Normalización y estructura de datos

Define:

* Identidad de actividades (ACT_ID_CANONICAL)
* Calidad de datos (SYS_QUALITY_STATUS)
* Resolución de identidad (GCI)
* Estructura uniforme de registros

Resultado:

→ Datos consistentes, comparables y trazables

---

### Capa B — Series temporales y métricas de comportamiento

Construye:

* Una serie temporal por actividad
* Manejo de discontinuidades (GHOST points)
* Eventos estructurados (modificadores y anotaciones)

Calcula métricas como:

* Variabilidad de fechas (ΔFinish, FC, ACF)
* Estabilidad (IEF, VCF)
* Ritmo de avance (VAR)
* Consistencia (ICA, CADR)

Resultado:

→ Caracterización completa del comportamiento dinámico

---

### Capa C — Interpretación y diagnóstico

Traduce métricas en:

1. Perfiles de comportamiento (ej. deterioro acelerado)
2. Patrones de situación (ej. deterioro en ruta crítica)
3. Señales graduadas (crítico, alto, medio…)
4. Narrativa operativa (diagnóstico + recomendación)

Resultado:

→ Información accionable para toma de decisiones

---

## 5. Diferenciador clave

PCI introduce tres conceptos que no existen en herramientas tradicionales:

---

### 5.1 Comportamiento vs desempeño

* Desempeño: comparación contra baseline
* Comportamiento: evolución interna independiente del plan

Una actividad puede estar retrasada pero ser estable (controlable),
o estar “a tiempo” pero deteriorándose rápidamente (riesgo oculto).

---

### 5.2 Métricas con contexto

Las métricas no son absolutas:

* Se interpretan en conjunto
* Se modulan por contexto (criticidad, fase, holgura)
* Se degradan según calidad de datos

---

### 5.3 No determinismo controlado

El sistema no usa reglas rígidas tipo:

```
SPI < 0.9 → ALERTA
```

En su lugar:

* Combina señales
* Evalúa contexto
* Produce diagnósticos graduados

---

## 6. Estructura del repositorio

```
project-control-intelligence/
│
├── README.md
│
├── docs/
│   ├── 00_vision/
│   ├── 01_capa_a/
│   ├── 02_capa_b/
│   ├── 03_capa_c/
│   ├── 04_ejemplos/
│   └── 05_decisiones/
│
├── data/
│   └── ejemplos_csv/
│
└── src/
```

---

## 7. Filosofía de uso

PCI no es solo una herramienta.

Es un sistema de pensamiento aplicado al control de proyectos:

* Prioriza comprensión sobre automatización
* Prioriza trazabilidad sobre velocidad
* Prioriza diagnóstico sobre visualización

---

## 8. Estado actual

* Capa A: Definida conceptualmente
* Capa B: Definida (series + métricas de comportamiento)
* Capa C: Definida (perfiles, patrones, narrativa)
* Implementación: En diseño

---

## 9. Próximos pasos

1. Documentación detallada por capa (en carpeta /docs)
2. Casos de prueba con datos reales
3. Implementación modular en Python
4. Integración con visualización ejecutiva (HTML / Dash)

---

## 10. Autoría conceptual

Este sistema ha sido desarrollado como una evolución del control de proyectos tradicional hacia un enfoque basado en comportamiento, con énfasis en:

* dinámica temporal
* interpretación contextual
* toma de decisiones informada

---

## 11. Idea central de cierre

> No controlas un proyecto midiendo dónde está.
> Lo controlas entendiendo cómo se está comportando.
