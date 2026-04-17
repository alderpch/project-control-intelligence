# Capa C — Narrativa de Diagnóstico

### Traducción de análisis en decisiones

---

## 1. Propósito

Convertir el diagnóstico técnico (perfil + patrón) en una salida estructurada, clara y accionable para la toma de decisiones.

La narrativa responde a la pregunta:

> ¿Qué está pasando, qué significa y qué hacemos ahora?

---

## 2. Principio rector

> Un buen análisis que no se puede comunicar… no sirve.

El objetivo no es describir métricas.

Es:

* sintetizar
* explicar
* orientar acción

---

## 3. Rol dentro del sistema

```bash id="cazxrn"
Métricas → Perfil → Patrón → Señal → Narrativa
```

La narrativa es la **salida final del sistema**.

---

## 4. Estructura de la narrativa

Toda narrativa tiene cinco componentes obligatorios:

---

### 4.1 Cabecera

Define el contexto del diagnóstico:

* actividad
* perfil
* patrón
* nivel de urgencia
* calidad de serie

---

### 4.2 Métricas determinantes

No se listan todas las métricas.

Solo las que explican el diagnóstico.

---

#### Tipos

* principal → explica el fenómeno
* secundaria → refuerza
* soporte → contexto

---

### 4.3 Diagnóstico

Describe qué está ocurriendo.

Debe ser:

* claro
* específico
* basado en evidencia

---

### 4.4 Implicación operativa

Responde:

> ¿Por qué importa esto?

Incluye:

* impacto en proyecto
* riesgo
* tendencia

---

### 4.5 Recomendación

Responde:

> ¿Qué se debe hacer?

Debe ser:

* concreta
* priorizada
* accionable

---

## 5. Principios de redacción

---

### 5.1 Precisión sobre extensión

* frases directas
* sin ambigüedad

---

### 5.2 Lenguaje operativo

Evitar:

* lenguaje académico
* términos abstractos

Usar:

* impacto real
* tiempo
* acción

---

### 5.3 Evidencia explícita

Toda afirmación debe poder trazarse a una métrica.

Ejemplo:

```bash id="kcgx8t"
Incorrecto:
"La actividad está empeorando"

Correcto:
"La fecha de fin se desplaza 0.8 días por día real y ese ritmo está aumentando"
```

---

### 5.4 No repetir métricas

Las métricas se interpretan, no se copian.

---

## 6. Plantillas narrativas

---

### 6.1 Diagnóstico

```bash id="u6yd4s"
"[ACTIVIDAD] muestra [PERFIL] en contexto de [PATRÓN].
La fecha de fin se ha movido [X] veces en los últimos [N] cortes,
con una velocidad de [VCambioF] días por día real."
```

---

### 6.2 Implicación

```bash id="4v0pq9"
"Esto implica que [IMPACTO].
Al ritmo actual, [PROYECCIÓN].
La holgura disponible es [HOLGURA]."
```

---

### 6.3 Recomendación

```bash id="l2x1lq"
"Se recomienda [ACCIÓN 1], [ACCIÓN 2] y [ACCIÓN 3].
El tiempo disponible para actuar es [VENTANA]."
```

---

## 7. Niveles de narrativa

---

### 7.1 Técnica (interna)

* incluye métricas
* alta precisión

---

### 7.2 Ejecutiva (HDO)

* síntesis
* foco en decisión

---

### 7.3 Comparativa (portafolio)

* múltiples actividades
* priorización

---

## 8. Modulación por urgencia

---

### CRÍTICO

* lenguaje directo
* sin suavizar

Ejemplo:

```bash id="s3e4f1"
"Intervención inmediata requerida. El comportamiento actual no permite convergencia."
```

---

### ALTO

* foco en acción próxima

---

### MEDIO

* foco en monitoreo

---

### BAJO

* seguimiento

---

### INFORMATIVO

* sin acción requerida

---

## 9. Modulación por calidad

---

### Calidad alta

Narrativa directa

---

### Calidad degradada

Agregar:

```bash id="d7e93z"
"Diagnóstico basado en datos incompletos. Validar antes de actuar."
```

---

### Calidad pobre

Reducir certeza:

```bash id="0v9u3w"
"No es posible emitir diagnóstico confiable."
```

---

## 10. Reglas de consistencia

---

### 10.1 No contradicción

Diagnóstico, implicación y recomendación deben ser coherentes.

---

### 10.2 No sobreinterpretación

Si los datos no alcanzan:

* declarar incertidumbre

---

### 10.3 No ruido

Evitar:

* repetir lo obvio
* listar datos sin interpretación

---

## 11. Integración con HDO

La narrativa alimenta directamente:

* sección "Interpretación"
* sección "Decisión"

---

### Conversión

| Narrativa     | HDO                  |
| ------------- | -------------------- |
| Diagnóstico   | Interpretación       |
| Implicación   | Contexto de decisión |
| Recomendación | Decisión             |

---

## 12. Ejemplo completo

---

### Entrada

* Perfil: P-04
* Patrón: C-02
* VCambioF: 0.82
* ACC: 0.41

---

### Salida

---

#### Diagnóstico

La actividad muestra deterioro acelerado en ruta crítica.
La fecha de fin se ha desplazado en 7 de los últimos 9 cortes, con una velocidad de 0.82 días por día real, y ese ritmo está aumentando.

---

#### Implicación

Cada día de deslizamiento impacta directamente la fecha del proyecto.
De mantenerse esta tendencia, la actividad entrará en no convergencia en los próximos cortes.
La holgura es nula.

---

#### Recomendación

Intervención inmediata.
Identificar causa raíz del deterioro y evaluar compresión de cronograma antes del siguiente update.

---

## 13. Implicación operativa

La narrativa permite:

* tomar decisiones rápidas
* alinear equipos
* comunicar sin ambigüedad

---

## 14. Idea de cierre

> El análisis encuentra patrones.
> La narrativa los convierte en decisiones.

Sin narrativa, el sistema se queda en diagnóstico.
Con narrativa, se convierte en gestión real.
