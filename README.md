# 🛒 Proyecto Gran Tienda Online – Priorización de Hipótesis y Test A/B

Este proyecto analiza **hipótesis orientadas a incrementar los ingresos de una gran tienda online**, priorizando las ideas con frameworks ICE y RICE y evaluando el impacto de la hipótesis más prometedora mediante un test A/B controlado.

---

## 🌐 Objetivo del proyecto

* Priorizar hipótesis de mejoras en conversión, valor promedio de pedido y experiencia del usuario usando frameworks ICE y RICE.
* Analizar los resultados de un test A/B para determinar el impacto de la hipótesis seleccionada sobre métricas clave: ingresos, tamaño promedio de pedidos y tasa de conversión.
* Tomar decisiones basadas en datos para implementar mejoras efectivas en la tienda online.

---

## 🧰 Herramientas y tecnologías utilizadas

**Lenguaje y entornos:**

* Python 🐍
* Jupyter Notebook / VS Code

**Bibliotecas de análisis de datos:**

* **pandas** y **NumPy** → Limpieza, manipulación y análisis estadístico.
* **matplotlib** y **seaborn** → Visualización de métricas y comportamiento de usuarios.
* **scipy.stats** → Pruebas estadísticas y análisis de significancia entre grupos.

**SQL:**

* Consultas para consolidar datos de pedidos y visitas.

---

## 📊 Proceso de análisis

1. **Priorización de hipótesis:**

   * Aplicación de frameworks ICE y RICE para nueve hipótesis sobre incremento de ingresos.
   * Comparación de resultados entre ambos enfoques para identificar diferencias en prioridades.

2. **Preparación de datos de prueba A/B:**

   * Validación de consistencia y limpieza de datos.
   * Identificación y filtrado de valores atípicos (percentil 99) para no sesgar los resultados.

3. **Análisis de desempeño de grupos A y B:**

   * Evaluación de ingresos acumulados, tamaño promedio de pedidos y tasa de conversión diaria.
   * Visualización de métricas clave y diferencias relativas entre grupos.
   * Pruebas estadísticas para determinar significancia de resultados.

4. **Interpretación y toma de decisiones:**

   * Determinación de si existen diferencias significativas entre grupos.
   * Recomendación sobre la continuidad o finalización de la prueba A/B.

---

## 💡 Principales hallazgos

* La priorización con RICE destacó hipótesis con mayor alcance, mostrando diferencias frente a ICE.
* Test A/B: el grupo B presentó **mayor tasa de conversión** que el grupo A, tanto con datos brutos (p = 0.023) como filtrados (p = 0.006).
* No hubo diferencias significativas en tamaño promedio de pedido entre grupos (p > 0.69), indicando que ambos grupos gastaron aproximadamente lo mismo por compra.
* El grupo B acumuló más ingresos totales debido a una mayor conversión de visitas en compras, no por pedidos más grandes.
* Valores atípicos identificados (un pedido de 22,064.9) afectaron temporalmente la interpretación, pero el efecto se mantuvo tras filtrarlos.
* Conclusión: la prueba puede **darse por finalizada** y el grupo B debe considerarse líder, logrando una mejora real en conversión sin comprometer el valor promedio de las transacciones.

---

## 📦 Estructura del repositorio

```
📦 Gran_Tienda_Online/
 ┣ 📜 data/                  # Datasets de pedidos, visitas y métricas A/B
 ┣ 📜 notebooks/             # Análisis de priorización y test A/B
 ┣ 📜 images/                # Gráficos de ingresos, tamaño de pedidos y tasa de conversión
 ┣ 📜 README.md
 ┗ 📜 requirements.txt
```

---

## ⚙️ Requisitos

* Python 3.7 o superior
* Dependencias:

```bash
pip install pandas numpy matplotlib seaborn scipy
```

* SQL para consultas de visitas, pedidos y métricas A/B.

---

## 👨‍💻 Autor

**Desarrollado por:** Carlos Ortiz
**Rol:** Data Analyst
💬 *Proyecto académico/profesional para priorización de hipótesis, análisis de conversión y toma de decisiones basadas en datos.*
