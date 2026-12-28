# Imputación múltiple (MICE) y regresión logística: mortalidad tras cirugía cardíaca

**Autora:** Lina Sogamoso · Estadística, Universidad Santo Tomás · Datos Faltantes (2026-II)
**Herramientas:** R · `mice` · regresión logística · reglas de Rubin · R Markdown

---

## 🎯 Problema
Estimar qué características demográficas, clínicas y quirúrgicas se asocian con la **mortalidad intrahospitalaria** después de una cirugía cardíaca, cuando **muchos datos están incompletos**.

- **Datos:** 1.486 cirugías cardíacas del Hospital Universitario Mayor-Méderi (Bogotá, 2.600 m s. n. m.), publicados como *MederiScore Public Dataset v2*.
- El reto: el **61,6 % de los pacientes tiene al menos un dato faltante**, y la PAPS falta en el 60,3 % de los casos.

## 🛠️ Qué hice
1. **Diagnóstico de los faltantes:** patrones, porcentajes y modelos para la ausencia. La falta de PAPS depende del tipo de cirugía y de la mortalidad, así que **se descartó MCAR** y se trabajó bajo **MAR**.
2. **Imputación múltiple con MICE:** método PMM, **m = 70 bases imputadas** y 20 iteraciones, con la respuesta y variables auxiliares como predictoras. Revisé la convergencia y la plausibilidad de las imputaciones.
3. **Regresión logística** en cada base imputada y combinación con las **reglas de Rubin**.
4. **Selección de variables** hacia atrás con el contraste D₁ para datos imputados.
5. Comparación con el análisis de **casos completos** y cuantificación de la información perdida (λ, r y γ).

## 📊 Resultados
- Modelo final: **edad, sexo, creatinina, choque, urgencia y tipo de cirugía** como factores asociados a la mortalidad.
- La imputación múltiple **aprovecha toda la muestra** y **reduce la incertidumbre** frente a usar solo los casos completos, que habría descartado más de la mitad de los pacientes.
- **Lección:** borrar filas con datos faltantes no es neutral; diagnosticar el mecanismo e imputar bien cambia las conclusiones.

## 📁 Estructura
```
R/informe_mortalidad_mice.Rmd       análisis completo en R Markdown
docs/informe_mortalidad_mice.pdf    informe final (25 páginas)
```

## 📥 Datos
Datos públicos: *MederiScore Public Dataset v2* — https://doi.org/10.5281/zenodo.19220755
Artículo de referencia: https://doi.org/10.3389/fcvm.2026.1840998
Descargar `MederiScore_Dataset_v2.csv` y ubicarlo junto al `.Rmd` para ejecutarlo.

📄 Informe completo: [`docs/informe_mortalidad_mice.pdf`](docs/informe_mortalidad_mice.pdf)
