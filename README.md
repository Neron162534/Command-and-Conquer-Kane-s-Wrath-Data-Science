# Kane's Wrath: Análisis de Balance y Machine Learning

Proyecto de Data Science sobre el juego de estrategia *Command & Conquer: Kane's Wrath*, usando un dataset construido manualmente por el autor (no existe uno público). El proyecto tiene dos etapas: análisis exploratorio del balance entre facciones, y modelado con Machine Learning para validar esos hallazgos con datos.

## El dataset
7 archivos CSV con ~190 entidades del juego (unidades, estructuras, defensas, poderes especiales), scrapeadas a mano de la wiki oficial y validadas por conteo contra conocimiento del juego. Ver carpeta `data/`.

## Los notebooks

**`01_analisis_exploratorio.ipynb`** — Limpieza de datos, análisis estadístico y simulación de combate (dinámica de Lanchester). Hallazgos principales:
- El balance del juego es un sistema piedra-papel-tijera: correlación de −0.90 entre vulnerabilidad a cañón y a francotirador.
- El costo compra supervivencia (HP), no poder ofensivo (DPS): correlación +0.88 vs +0.18.
- Simulación de guerra GDI vs Nod, validada contra partidas reales.

**`02_machine_learning.ipynb`** — Clasificación, clustering y simulación de duelos con Scikit-learn:
- Un árbol de decisión no logra distinguir facciones por poder de combate (43% de precisión) — las distingue por movilidad y capacidades especiales, confirmando que el balance es deliberado.
- Clustering K-means encuentra arquetipos universales (vehículos, infantería, épicos) y dos arquetipos exclusivos: infantería de élite (solo GDI) y soporte alienígena (solo Scrin).
- Un Random Forest predice el ganador de un duelo 1v1 con 81.5% de precisión a partir del costo — porque el costo compra HP, y el HP decide los duelos.

## Stack
`pandas` · `numpy` · `matplotlib` · `seaborn` · `scikit-learn`

## Cómo ejecutar
```bash
pip install -r requirements.txt
jupyter notebook
```
O subir ambos `.ipynb` y la carpeta `data/` a Google Colab.

---
*Dataset y análisis originales del autor.*
