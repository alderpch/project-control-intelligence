# Principio General del Sistema

### Capa 0 — ADN conceptual

---

## 1. Propósito de este documento

Definir el fundamento conceptual sobre el cual se construye todo el sistema de Project Control Intelligence (PCI).

Este documento no describe lógica técnica ni métricas específicas.
Define **cómo se entiende la realidad del proyecto** dentro del sistema.

Todo lo que existe en Capa A, B y C debe ser coherente con este principio.

---

## 2. Problema de origen

El control tradicional de proyectos está basado en una premisa implícita:

> El estado actual de una actividad es suficiente para entender su situación.

Esto se traduce en:

* comparar fechas actuales vs baseline
* calcular indicadores como SPI o SV
* identificar desviaciones puntuales

Sin embargo, esta aproximación tiene una limitación estructural:

> Dos actividades con el mismo estado pueden tener comportamientos completamente distintos.

Ejemplo:

* Actividad A: retrasada 10 días, pero estable en los últimos 5 updates
* Actividad B: retrasada 10 días, pero empeorando en cada update

Ambas tienen el mismo “estado”.
Pero requieren decisiones completamente distintas.

---

## 3. Principio rector

> Una actividad no es un punto en el tiempo.
> Es una trayectoria.

El sistema reemplaza la unidad básica de análisis:

* ❌ Antes: registro individual
* ✅ Ahora: serie temporal con memoria

---

## 4. Definición de realidad en PCI

En este sistema, la realidad de una actividad se define como:

> La secuencia ordenada de sus estados a lo largo del tiempo, junto con los eventos que explican sus cambios.

Esto implica tres componentes inseparables:

---

### 4.1 Estado

El estado es la fotografía de la actividad en un corte de control:

* fechas planificadas
* avance
* duración restante
* criticidad
* holgura

El estado responde a la pregunta:

> ¿Dónde está la actividad?

---

### 4.2 Comportamiento

El comportamiento es la evolución del estado entre cortes:

* cambios de fechas
* ritmo de avance
* estabilidad o variabilidad
* aceleraciones o desaceleraciones

El comportamiento responde a:

> ¿Qué está haciendo la actividad?

---

### 4.3 Contexto

El contexto define la relevancia del comportamiento:

* fase del proyecto
* cercanía a hitos
* condición crítica
* calidad de datos

El contexto responde a:

> ¿Qué significa lo que está haciendo?

---

## 5. Separación fundamental: comportamiento vs desempeño

PCI establece una separación explícita:

---

### Comportamiento

* Independiente del baseline
* Describe la dinámica interna
* Ejemplo:

  * frecuencia de cambios
  * estabilidad
  * velocidad real de avance

---

### Desempeño

* Dependiente del baseline
* Describe cumplimiento de objetivos
* Ejemplo:

  * retraso acumulado
  * SPI
  * varianza contra BL

---

### Implicación clave

> No se puede evaluar desempeño correctamente sin entender comportamiento.

Porque:

* Un mal desempeño estable → es gestionable
* Un buen desempeño con deterioro → es una alerta temprana

---

## 6. Memoria como elemento estructural

El sistema introduce el concepto de memoria operativa:

> Cada actividad recuerda todo lo que le ocurrió.

Esto se materializa en:

* series temporales completas
* eventos registrados (no sobrescritos)
* trazabilidad de cada cambio

---

### Diferencia con sistemas tradicionales

| Enfoque                 | Resultado                  |
| ----------------------- | -------------------------- |
| Sobrescritura (P6)      | Se pierde historia         |
| Series temporales (PCI) | Se preserva comportamiento |

---

## 7. Datos imperfectos como realidad, no excepción

PCI no asume datos perfectos.

Asume:

* actividades que desaparecen (discontinuidades)
* cambios de ID
* datos incompletos
* inconsistencias entre campos

En lugar de limpiar agresivamente:

> El sistema modela la imperfección como parte de la realidad.

Ejemplos:

* puntos GHOST para ausencias
* GCI para incertidumbre de identidad
* modificadores para degradar confianza sin eliminar datos

---

## 8. No determinismo controlado

El sistema evita reglas binarias rígidas.

No funciona como:

```bash
SPI < 0.9 → problema
```

Funciona como:

* combinación de métricas
* evaluación contextual
* interpretación graduada

---

### Implicación

> El mismo valor puede significar cosas distintas en contextos distintos.

Ejemplo:

* FC = 0.6 en fase temprana → exploración
* FC = 0.6 en fase final → inestabilidad crítica

---

## 9. Trazabilidad como requisito, no como opción

Cada resultado del sistema debe poder responder:

* ¿Qué datos se usaron?
* ¿Qué puntos fueron excluidos?
* ¿Qué reglas aplicaron?
* ¿Qué eventos influyeron?

---

### Principio

> Ninguna conclusión sin trazabilidad completa.

---

## 10. Jerarquía de interpretación

El sistema no salta de datos a decisiones.

Sigue una jerarquía:

```
Datos → Serie → Métricas → Perfil → Patrón → Señal → Narrativa
```

Cada nivel:

* agrega contexto
* reduce ambigüedad
* aumenta valor operativo

---

## 11. Rol del sistema en la toma de decisiones

PCI no toma decisiones.

Hace algo más importante:

> Reduce la incertidumbre estructurada antes de decidir.

Entrega:

* diagnóstico claro
* implicación operativa
* dirección de acción

La decisión final sigue siendo humana.

---

## 12. Riesgos y límites del enfoque

---

### 12.1 Dependencia de calidad de datos

* Datos degradados → diagnósticos con menor confianza
* Datos pobres → no se debe diagnosticar

---

### 12.2 Sobreinterpretación

Existe riesgo de:

* ver patrones donde hay ruido
* forzar clasificación

Mitigación:

* perfiles con condiciones estrictas
* categoría "sin diagnóstico claro"

---

### 12.3 Complejidad percibida

El sistema es más complejo que el control tradicional.

Pero:

> La complejidad ya existe en la realidad.
> El sistema solo la hace visible.

---

## 13. Implicación operativa final

El cambio fundamental es este:

---

Antes:

> "Esta actividad está retrasada"

Ahora:

> "Esta actividad está retrasada, con comportamiento estable,
> sin aceleración, y con holgura suficiente — no requiere intervención inmediata"

---

## 14. Idea de cierre

> El control tradicional mide desviaciones.
> Este sistema interpreta comportamientos.

Y en proyectos complejos:

> Entender el comportamiento es lo único que permite anticipar el futuro.
