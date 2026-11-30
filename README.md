# Segmentación de clientes mayoristas – GDT2202 Semana 6

Proyecto del Caso 2 (Logística y Distribución). Corresponde a las fases *Data Understanding* y *Data Preparation* de CRISP-DM.

## Cómo ejecutar
1. Abrir `notebooks/GDT2202_S6_Wholesale_Preparacion_EDA.ipynb` en Google Colab.
2. Entorno de ejecución → Ejecutar todas. Si el CSV no está en `data/raw/`, el notebook pide subirlo o lo descarga desde UCI.
3. Se regeneran `data/processed/`, `reports/figures/` y `docs/`.

## Estructura
```
data/raw/            CSV original (inmutable)
data/processed/      wholesale_clean.csv (440) · wholesale_model_ready.csv (435)
notebooks/           notebook del proyecto
reports/figures/     figuras del informe (fig1–fig6)
docs/                diccionario_datos.csv · bitacora_cambios.csv · registro_evidencia.csv · informe técnico
```

## Fuente
Cardoso, M. (2014). Wholesale customers [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5030X (CC BY 4.0)
