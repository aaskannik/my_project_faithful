# Informe individual — Gestión de esperas en un parque natural

**Autor/a:** Anna Tkachenko 
**Fecha:** 08.12.2026 
**Versión de los datos:** `datos/datos.csv`

## 1. Problema de negocio

Tenemos que ver si los tiempos observados de las erupciones de geyser Old Faithful y de la espera dan información confiable para los visitantes para planificar sus visitas.

## 2. Unidad de observación y alcance

Una fila representa una observación que consta de la duración de erupción y del tiempo de espera. No permite hacer conclusiones sobre el tiempo de espera promedio ni la duración de erupciones promedia.

## 3. Calidad de datos

No hay datos ausentes ni sospechosos.

## 4. Clasificación NOIR

| rownames | nominal | no tiene orden ni significado de los números, solo identificación |
| eruption | razón   | tiene zero absoluto y lo doble de duración en minutos |
| waiting  | razón   | tiene zero absoluto y lo doble de duración en minutos |

## 5. EDA univariante

### Cualitativas

Hay distribución bastante ancha de valores en tanto de los tiempos de espera como de las duraciones de erupciones. Según los gráficos vemos que hay dos patrones de distribución con tiempos más cortos y correspondientes tiempos más largos en los dos grupos de tiempos observados.

### Cuantitativas

El centro mediano no coincide con el valor promedio en ambos grupos. Aunque hay variabilidad bastante significativa, no hay muchos valores extremos. Todos los unidades son minutos.

## 6. Gráficos

Los graficos son de tipo boxplot e histograma, para los dos grupos de erupciones y tiempos de espera.

## 7. Hallazgos principales

**Hallazgo 1:** Hay dos patrones de tiempos más frecuentes en duración de erupciones igual que los tiempos de espera. Vemos situación bimodal con concentración de tiempos más cortos y más largos. 
**Hallazgo 2:** Los tiempos promedios y medianos son distintos y no parecen confiables.   
**Hallazgo 3:** Puede que falten algunos datos que pudieran aclarar la distribución bimodal. Hay que pedir más datos y aclarar de dónde vienen las dos zonas de acumulación en cada grupo (de tiempos de espera y de duración de erupción)

## 8. Recomendación y límites

**Recomendación prudente:** De momento se podrían proponer visitas de alrededor de 1.5 horas para seguramente coger una erupción.
**Limitaciones y datos que faltan:** puede ser que falten datos de observación como estación en que se grabaron que pueden afectar las recomendaciones y la distribución bimodal.

## 9. Control de versiones

[Resume brevemente qué avances has registrado y qué cambiarías en la siguiente iteración.]
