# Plataforma de Evaluación e Inteligencia de Proveedores Agrícolas (MVP - Papa)

## 📌 Descripción del Proyecto
Esta aplicación web conecta a cadenas de supermercados con productores agrícolas (enfocándose en el producto **papa**) para hacer la selección y evaluación de proveedores un proceso transparente, claro y basado en datos reales.

La plataforma permite registrar las entregas de cada proveedor, evaluarlos mediante un sistema de calificación ponderado basado en KPIs (calidad, puntualidad, volumen y precio) y generar un **ranking en tiempo real**, además de brindar retroalimentación específica para que los productores sepan exactamente qué áreas deben mejorar.

---

## 🛠️ Stack Tecnológico Utilizado

* **Next.js (React):** Framework para la estructura general de la aplicación y maquetado por componentes modulares.
* **Tailwind CSS:** Para los estilos, colores y diseño limpio, ligero y responsivo sin saturar la aplicación de recursos.
* **GitHub:** Para el control de versiones y el registro de cambios iterativos (commits).
* **Vercel:** Hosting en la nube integrado con GitHub para el despliegue automático de la aplicación web.
* **Gemini / IA:** Copiloto de inteligencia artificial utilizado para asistir en la estructuración de la lógica algorítmica y la resolución de dudas en el código.

---

## ⚙️ Lógica Algorítmica y KPIs Evaluados

El programa procesa las entregas de los proveedores calculando un **score de 0 a 100** distribuido de la siguiente manera:

1. **Calidad del producto (35%):** Porcentaje de papa en buen estado y con el calibre/tamaño adecuado.
2. **Puntualidad en la entrega (25%):** Cumplimiento en los tiempos de llegada pactados.
3. **Cumplimiento de volumen (25%):** Proporción de la cantidad entregada vs. la cantidad solicitada.
4. **Estabilidad de precio (15%):** Relación entre el precio pactado y el precio cobrado.

### Clasificación y Diagnóstico Automático:
* **Score ≥ 85 (Proveedor Preferente):** Muestra estatus verde. Asignación de máximo volumen de compra.
* **Score entre 70 y 84 (Proveedor en Observación):** Muestra estatus amarillo. Genera una recomendación puntual según la falla detectada (calidad, tiempo o costo).
* **Score < 70 (Proveedor Crítico):** Muestra estatus rojo de alerta. Sugiere revisar el contrato o pausar pedidos por riesgo de incumplimiento.

---

## 📝 Prompts Principales Utilizados con la IA

Durante el desarrollo de la aplicación, utilicé Inteligencia Artificial como copiloto técnico. Algunos de los prompts clave fueron:

1. **Diseño de la Lógica de Scoring:**
   > *"Ayúdame a estructurar una función en Javascript/React que tome 4 métricas (calidad, puntualidad, volumen y precio), les aplique un porcentaje de peso (35%, 25%, 25%, 15%) y devuelva un promedio ponderado de 0 a 100, contemplando que si no hay datos de entregas devuelva un estado neutro sin romper la pantalla."*

2. **Generación de Diagnósticos Dinámicos:**
   > *"Necesito una estructura condicional (if/elif/else) que evalúe el score final de un proveedor de papas y devuelva un mensaje de retroalimentación personalizado. Si la calidad es baja, debe sugerir mejorar la selección en campo; si la puntualidad es baja, debe alertar sobre la logística de transporte."*

3. **Manejo de Casos Borde y Validaciones:**
   > *"¿Cómo puedo validar en mi formulario que el usuario no ingrese valores negativos o campos vacíos en el porcentaje de calidad o volumen entregado, para evitar errores de cálculo en el dashboard?"*

---

## 🙋‍♂️ Autoevaluación del Proyecto

* **Fortalezas del Desarrollo:**
  * La interfaz es sumamente clara e intuitiva; cualquier encargado de compras puede entender en segundos qué proveedor es más competitivo y por qué.
  * La separación por componentes facilita que el ranking se actualice inmediatamente al ingresar o modificar una entrega.
  * Cumple con el objetivo de promover un mercado agrícola transparente basado en méritos y desempeño medible.

* **Áreas de Oportunidad / Futuras Versiones:**
  * Incluir bases de datos persistentes (como Supabase o PostgreSQL) para guardar el historial sin depender del estado temporal de la sesión.
  * Ampliar el catálogo de productos hacia otras verduras o granos (tomate, cebolla, maíz).
