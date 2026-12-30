# Ejercicio 2: Validaciones básicas de los datos y decisiones de eliminación

## 🎯 Objetivo

Asegurar que los datos cumplen unas condiciones mínimas de calidad y determinar qué filas pueden seguir siendo analizadas y cuáles se deben descartar.

En este ejercicio tendrás que validar aspectos clave del dataset que son críticos en cualquier contexto real de análisis de datos, tomando decisiones justificadas sobre la validez o eliminación de registros.

## Aspectos a validar

- ¿Existen identificadores únicos (DNI) para cada persona?
- ¿Qué harás con las filas duplicadas o registros repetidos?
- ¿Hay valores obligatorios que faltan o información incoherente?
- ¿Detectas formatos incorrectos, errores de codificación o valores imposibles?

## Concretamente, tendrás que

- Corregir posibles problemas de codificación y acentuación en los nombres de las columnas y en los valores de texto, si procede.
- Detectar y eliminar filas duplicadas exactas, indicando cuántos registros se han eliminado.
- Comprobar la unicidad del DNI. En caso de detectar DNIs duplicados, tendrás que analizar la coherencia de la información asociada y descartar o anular los registros que no sean fiables, justificando claramente la decisión tomada.
- Identificar los campos clave que no deberían contener valores nulos, detectar registros con información insuficiente y eliminar únicamente aquellas filas completamente vacías o con información irrecuperable o no sustituible, explicando por qué no es posible ni razonable imputarlas.

## ⚠️ Importante

En este ejercicio no se espera que imputes datos, sino que decidas qué registros pueden formar parte del análisis y cuáles no, argumentando siempre el criterio utilizado.

> 🧠 Si el texto "se entiende pero está mal escrito" → codificación
>
> Si el texto "está bien escrito pero no es útil para el análisis" → validación
