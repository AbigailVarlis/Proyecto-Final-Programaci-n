# Proyecto Final: Mini-Pipeline de Análisis de Texto y Estadísticas (NLP Básico)
**Alumno:** Jessica Abigail Tovar Solis | **Materia:** Programación Aplicada | **Grupo:** A1

Programa que analiza un archivo de texto y calcula estadísticas básicas, métricas de vocabulario y el sentimiento global del texto.

## ¿Qué hace?

Al ejecutarlo, abre un explorador para elegir un archivo `.txt` y muestra:

1. **Estadísticas básicas:** total de palabras, caracteres (con y sin espacios), total de oraciones, y longitud promedio de palabra y de oración.
2. **Vocabulario:** TTR (Type-Token Ratio) y las 5 palabras más frecuentes, sin contar stopwords.
3. **Análisis de sentimiento básico:** usa un diccionario de polaridad para dar un sentimiento global (Positivo, Neutro o Negativo) junto con el puntaje acumulado.

## Estructura del proyecto

| Archivo | Descripción |
|---|---|
| `main.py` | Punto de entrada: selecciona el archivo y muestra los resultados |
| `auxiliar.py` | Selector de archivos con tkinter |
| `limpieza.py` | Limpieza de texto, stopwords, frecuencias, TTR y top 5 |
| `procesamiento.py` | Conteos de palabras, caracteres y oraciones, y promedios |
| `analisis.py` | Diccionario de polaridad y cálculo del sentimiento |
