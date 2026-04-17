# Log de Decisiones

### Evolución del sistema

---

## 1. Propósito

Registrar decisiones de diseño del sistema.

---

## 2. Principio rector

> Un sistema sin memoria repite errores.

---

## 3. Estructura de registro

---

### Entrada tipo

```bash
Fecha:
Decisión:
Contexto:
Alternativas evaluadas:
Razón:
Impacto:
```

---

## 4. Ejemplos

---

### 2026-04-16

**Decisión:**
Separar métricas de comportamiento de métricas de desempeño.

**Contexto:**
Necesidad de evitar confusión entre comportamiento y cumplimiento.

**Alternativas:**

* Unificar métricas → descartado
* Separar capas → elegido

**Razón:**
Permite diagnóstico antes de juicio.

**Impacto:**
Base conceptual del sistema.

---

### 2026-04-16

**Decisión:**
Introducir puntos GHOST en series temporales.

**Contexto:**
Actividades desaparecen entre updates.

**Alternativas:**

* Ignorar gaps
* Imputar valores
* Modelar ausencia explícita → elegido

**Razón:**
Preserva continuidad sin inventar datos.

**Impacto:**
Mejora robustez de métricas.

---

## 5. Uso

Este archivo debe actualizarse cuando:

* cambias lógica
* ajustas métricas
* redefinís perfiles

---

## 6. Idea de cierre

> Documentar decisiones no es burocracia.
> Es ingeniería del pensamiento.
