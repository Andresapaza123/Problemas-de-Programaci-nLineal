# Calculadora y Solvador de Programación Lineal (LinearFlow)

Una moderna y potente aplicación web interactiva (Single Page Application) para formular, resolver y visualizar problemas de **Programación Lineal (PL)** tanto para **Maximización** como **Minimización**, utilizando el **Método Simplex de Dos Fases** y el **Método Gráfico 2D**.

---

## 🌟 Características Principales

1. **Dashboard UI/UX Moderno e Intuitivo**:
   - Construido con **Tailwind CSS**, tipografía moderna (*Inter* y *JetBrains Mono*) e iconos vectoriales (*Lucide Icons*).
   - Selector dinámico de **Maximizar / Minimizar**.
   - Gestión ágil de **Variables de Decisión** (agregar, eliminar, renombrar $x_1, x_2, \dots$).
   - Formulación interactiva de la **Función Objetivo ($Z$)**.
   - Lista dinámica de **Restricciones** con selección de operador ($\le, \ge, =$) y valor derecho ($RHS$).
   - Toggle para la condición de no negatividad ($x_i \ge 0$).

2. **Motor Matemático Simplex de Dos Fases**:
   - Conversión automática a forma estándar mediante variables de **holgura** ($s_i$), **exceso** ($e_i$) y **artificiales** ($a_i$).
   - **Fase 1**: Minimización de variables artificiales para encontrar una solución básica factible inicial.
   - **Fase 2**: Optimización de la función objetivo original.
   - Detección precisa de casos especiales:
     - ✅ **Solución Única Óptima**
     - ♾️ **Múltiples Soluciones (Infinitos Óptimos)**
     - ❌ **Problema Infactible (Infeasible)**
     - 🚀 **Problema No Acotado (Unbounded)**
   - Soporte para alternar entre formato de **Fracciones Exactas ($a/b$)** y **Decimales ($0.00$)**.

3. **Visualización Gráfica 2D Interactiva (Método Gráfico)**:
   - Renderizado en **Canvas de alta resolución**.
   - Región Factible sombreada con gradiente moderno.
   - Rectas de restricción con colores diferenciados y etiquetas.
   - Puntos esquina / Vértices calculados analíticamente con tabla de evaluación de $Z$.
   - Punto Óptimo ($Z^*$) destacado con halo pulsante.
   - Recta de Iso-Beneficio / Iso-Costo pasando por el punto óptimo.
   - Controles interactivos de **Zoom**, **Paneo (Arrastrar)** y **Restablecer Vista**.
   - Tooltips flotantes al pasar el cursor sobre cualquier vértice.

4. **Análisis Paso a Paso**:
   - Visualización de todas las tablas simplex (Tableaux) iteración por iteración.
   - Resaltado visual de la **columna pivote** (variable que entra), la **fila pivote** (variable que sale) y el **elemento pivote**.
   - Cálculo del Test de la Razón Mínima ($b_i / a_{ij}$).
   - Explicación pedagógica de cada transformación elemental de filas.

5. **Análisis de Holguras y Sensibilidad**:
   - Cálculo del uso real de recursos ($LHS$) vs disponibilidad ($RHS$).
   - Magnitud de holguras ($s$) o excesos ($e$).
   - Clasificación de restricciones en **Agotadas (Activas / Vinculantes)** y **Holgura Disponible (Inactivas)**.

6. **Sincronización en Tiempo Real y Compartición por URL**:
   - Cada cambio en el problema se codifica instantáneamente en el hash de la URL sin recargar la página.
   - Botón **"Compartir Problema"** para copiar el enlace directo al portapapeles con notificación Toast.
   - Permite enviar el enlace a compañeros o profesores y cargar de inmediato el problema exacto.

---

## 🚀 Cómo Ejecutar la Aplicación

No requiere instalaciones de Node ni dependencias complejas. La aplicación es 100% autocontenida:

1. Haz doble clic en el archivo `index.html` para abrirlo en cualquier navegador moderno (Chrome, Edge, Firefox, Safari).
2. O bien, puedes servirlo con cualquier servidor estático:
   ```bash
   npx serve .
   ```
   o
   ```bash
   python -m http.server 8000
   ```

---

## 📚 Ejemplos Predeterminados Incluidos

La aplicación incluye un menú desplegable con varios ejemplos listos para cargar:
- **Maximización Estándar (Producción 2D)**: $\text{Max } Z = 3x_1 + 5x_2$ sujeto a talleres y materias primas.
- **Minimización Dos Fases (Dieta / Costo 2D)**: $\text{Min } Z = 2x_1 + 3x_2$ con restricciones $\ge$ y $\le$.
- **Soluciones Múltiples**: Ejemplo con función objetivo paralela a una restricción activa.
- **Problema Infactible**: Restricciones mutuamente excluyentes ($x_1 + x_2 \le 3$ y $x_1 + x_2 \ge 6$).
- **Problema No Acotado**: Región factible abierta donde $Z$ puede crecer indefinidamente.
- **Modelo con 3 Variables (3D)**: Problema de producción industrial con 3 productos y 3 talleres.

---

## 🛠️ Tecnologías Utilizadas

- **React 18** (Renderizado reactivo e interactividad)
- **Tailwind CSS 3** (Diseño y estética moderna)
- **Lucide Icons** (Iconografía vectorial)
- **HTML5 Canvas API** (Motor gráfico 2D con soporte táctil y mouse)
- **Aritmética Racional de Fracciones** (Precisión exacta sin errores de redondeo)
