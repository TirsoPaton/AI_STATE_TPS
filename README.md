# Cockpit de estados para decisiones (Streamlit)

App de la asignatura de IA para Business Analytics (UNIE Universidad) que muestra cómo **formular un problema de decisión** antes de automatizarlo, aplicada a tres casos de negocio: logística, fraude y reposición de inventario.

> **Origen y créditos.** El código, los datos sintéticos y la metodología son material del profesor **José Fernández Tamames** ([jftmames/ai-state-cockpit](https://github.com/jftmames/ai-state-cockpit)), trabajado en clase. Este repositorio es mi copia de trabajo de la práctica.

## Qué hace
La app aplica el marco **S, A, T, G, C, R** a cada caso:
- **S (estado):** la información mínima pero suficiente para decidir.
- **A (acción):** la decisión que puede tomar el sistema.
- **T (transición):** cómo cambia el estado tras cada acción.
- **G (validez):** qué cuenta como solución válida.
- **C (coste):** cómo se comparan las soluciones válidas.
- **R (restricciones):** duras (si se incumplen, la solución no vale) y blandas (se pueden incumplir con penalización).

### Casos
- **A · Logística:** orden de entregas con ventanas horarias y penalización por retraso.
- **B · Fraude:** aprobar, revisar o bloquear una transacción usando resúmenes del historial reciente (por ejemplo, operaciones en la última hora) en lugar del historial completo.
- **C · Reposición:** cuánto pedir respetando el pedido mínimo y los múltiplos del proveedor, comparando el coste esperado.

Los datos son pequeños y sintéticos, y las puntuaciones de riesgo y previsiones son funciones de demostración, no modelos entrenados.

## Qué aprendí
- A definir qué información necesita una decisión antes de pensar en el modelo.
- A separar las restricciones que no se pueden incumplir de las preferencias con coste.
- A resumir el historial en variables útiles (contadores por ventana de tiempo) en lugar de usar los datos en bruto.

## Estructura
```
├── app.py                 # app Streamlit
├── src/                   # lógica de cada caso y explicaciones
├── data/                  # datos sintéticos de los tres casos
├── docs/methodology.md    # el marco S, A, T, G, C, R
└── requirements.txt
```

## Cómo ejecutarlo
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

Tirso Patón Suárez · [GitHub](https://github.com/TirsoPaton) · [LinkedIn](https://www.linkedin.com/in/tirsopaton)
