# Semana 01a — El sistema de medida y sus características estáticas
**Etapa:** 1. Metrología · **Módulo:** M1 · **Tiempo estimado:** 3–4 h (teoría 1,5 h · laboratorio 1 h · ejercicio 1–1,5 h) · **Prerrequisitos:** recta y derivadas, media y desviación estándar, Python básico

> La semana 1 se divide en dos clases: **01a** (esta) — estructura del sistema de medida y características estáticas; **01b** — características dinámicas (orden 0, 1 y 2, constante de tiempo, respuesta en frecuencia).

## Objetivos
Al terminar esta clase podrás:
- Dibujar la cadena de medida de cualquier instrumento e indicar qué errores entra en cada bloque.
- Definir con precisión rango, alcance, sensibilidad, resolución, umbral, offset, no linealidad, histéresis, repetibilidad y deriva, y **expresarlos en unidades del mensurando** (°C, no solo mV o %).
- Distinguir exactitud, veracidad, precisión y resolución sin confundirlas.
- Derivar la recta de mínimos cuadrados y calcular la no linealidad por extremos y por mínimos cuadrados.
- Leer una especificación del tipo "no linealidad 0,5 % FSO" y saber qué le falta.

---

## 1. Teoría

### El problema
Quieres medir la temperatura corporal de un paciente. La diferencia entre 37,5 °C (normal) y 38,0 °C (febrícula) es medio grado. Un termómetro clínico debe tener un error máximo del orden de **±0,1 °C** en 35–42 °C. Compras un sensor que da 10 mV/°C: entre 37,5 y 38,0 °C su salida cambia solo **5 mV**. Cualquier cosa que mueva la salida 1 mV —un offset, una curvatura, el cable, el ruido, el voltímetro— ya es un error de 0,1 °C, *todo tu margen*.

Por eso la pregunta de este curso no es "¿cuánto mide?" sino **"¿cuánto puedo confiar en lo que mide?"**.

### La cadena de medida (intuición)

```
 mensurando x      señal eléctrica      señal adecuada      número          resultado
 (T, F, luz…)  →   (R, V, I, q…)    →   (0–3,3 V, filtrada) →  (código) →   x ± U
 ┌────────┐    ┌──────────────┐    ┌───────────────┐   ┌──────┐   ┌───────────────┐
 │ SENSOR │ →  │ CIRCUITO DE  │ →  │ AMPLIFICACIÓN │ → │ ADC  │ → │ PROCESAMIENTO │ → presentación
 │        │    │ MEDIDA       │    │ + FILTRADO    │   │      │   │ + CALIBRACIÓN │
 └────────┘    └──────────────┘    └───────────────┘   └──────┘   └───────────────┘
 no linealidad  carga, autocal.     offset, ruido,      cuantización, error de modelo,
 histéresis,    cables, excitación  CMRR, saturación    aliasing, V_ref  residuo de calibr.
 deriva
```

Este diagrama es el mapa del curso: cada etapa abre uno de estos bloques. Cada bloque **añade error**; ninguno lo quita gratis (la calibración corrige errores sistemáticos, pero deja su propia incertidumbre).

**Sensor vs transductor.** Un *transductor* convierte energía de un dominio a otro (térmico → eléctrico, mecánico → eléctrico; un altavoz también lo es). Un *sensor* es el elemento en contacto con el mensurando que responde a él. En la práctica se usan casi como sinónimos; lo importante es que en una cadena puede haber varios transductores (p. ej., un diafragma convierte presión en deformación y una galga convierte deformación en resistencia).

**Clasificaciones útiles** (sirven para elegir el acondicionamiento, no para memorizar):

| Criterio | Tipos | Ejemplo | Consecuencia práctica |
|---|---|---|---|
| Fuente de energía | **Moduladores** (necesitan excitación externa) / **Generadores** (la energía sale del mensurando) | RTD, NTC, galga / termopar, piezoeléctrico, fotodiodo fotovoltaico | Los moduladores necesitan fuente de excitación (y su estabilidad entra en el error); los generadores pueden cargar al mensurando |
| Señal de salida | Analógicos / digitales | NTC, LM35 / DS18B20, MPU6050 | Los digitales traen ADC y calibración internos: el presupuesto de error está en la hoja de datos |
| Magnitud eléctrica | Resistivos, capacitivos, inductivos, generadores de V/I/q | — | Define el circuito de medida (etapas 2 y 3) |

⚠ **Punto ciego frecuente:** "activo/pasivo" se usa con significados **opuestos** según el libro (unos llaman activo al que necesita alimentación; otros, al que genera energía). Por eso este curso usa *modulador / generador*, que no es ambiguo. Si lees "sensor pasivo", comprueba la definición del autor.

### Formalización: características estáticas
Describen la relación entrada–salida **cuando el mensurando ya no cambia** (régimen permanente). Notación: $x$ = mensurando, $y$ = salida (aquí $V_o$).

| Característica | Definición | Unidades | Ejemplo (LM35, orden de magnitud; verificar en hoja de datos) |
|---|---|---|---|
| **Rango** (de medida) | Intervalo $[x_{min}, x_{max}]$ en el que el sensor está especificado | °C | −55 a 150 °C |
| **Alcance** (*span*) | $x_{max} - x_{min}$; en salida, **FSO** $= y(x_{max}) - y(x_{min})$ | °C / mV | 205 °C / 2,05 V |
| **Curva de calibración** | Relación $y = f(x)$ obtenida aplicando valores conocidos de $x$ | — | $V_o \approx 10\ \text{mV/°C} \cdot T$ |
| **Sensibilidad** $S$ | $S = dy/dx$ (local). Si $f$ es recta, constante | mV/°C | 10 mV/°C |
| **Offset** | Salida cuando $x$ = valor de referencia (normalmente 0), menos la ideal | mV o °C | — |
| **No linealidad** | Máxima desviación de la curva respecto a una recta de referencia (¿cuál? ver §2) | % FSO o °C | ±¼ °C típico |
| **Histéresis** | Diferencia de salida para el mismo $x$ según se llegue subiendo o bajando | % FSO o °C | — |
| **Repetibilidad** | Dispersión de lecturas repetidas en las **mismas condiciones** a corto plazo | 1σ, en °C | — |
| **Reproducibilidad** | Dispersión cuando cambian condiciones (operador, día, equipo) | °C | — |
| **Resolución** | Menor cambio de $x$ que produce un cambio *detectable* en $y$ (o en la lectura) | °C | 0,1 °C si lees con un voltímetro de 1 mV |
| **Umbral** | Resolución en el entorno de $x = 0$ (mínima entrada detectable desde cero) | °C | — |
| **Deriva** | Cambio de la salida con el tiempo o con otra magnitud (temperatura ambiente) a $x$ constante | °C/año, ppm/°C | — |

**Exactitud, veracidad y precisión (VIM).** Aquí está la confusión más común de toda la metrología:

- **Veracidad** (*trueness*): cuán cerca está la **media** de muchas medidas del valor verdadero. La degradan los errores **sistemáticos** (offset, error de ganancia, curvatura).
- **Precisión**: cuán cerca están las medidas **entre sí**. La degradan los errores **aleatorios** (ruido). Repetibilidad y reproducibilidad son formas de precisión.
- **Exactitud** (*accuracy*): cercanía de **una** medida al valor verdadero. Necesita veracidad **y** precisión.
- **Resolución**: cuántos dígitos te muestra el instrumento. **No dice nada** sobre exactitud.

Analogía: una báscula de baño que muestra 70,0 kg (resolución 0,1 kg), da siempre 70,0 si te subes diez veces (muy precisa), pero tú pesas 72 kg (poco veraz → poco exacta). Ver muchos decimales estables produce una falsa sensación de exactitud. Esa es la trampa del ejercicio de esta semana.

---

## 2. Derivación / análisis

### 2.1 Sensibilidad local vs nominal
Si la curva real es $y = f(x)$, la sensibilidad en un punto es $S(x) = f'(x)$. Para el modelo del laboratorio,

$$V_o(T) = V_{off} + S_0\,T + c\,(T - T_m)^2 \quad\Rightarrow\quad S(T) = S_0 + 2c\,(T - T_m)$$

Con $S_0 = 10$ mV/°C, $c = -30\ \mu$V/°C² y $T_m = 37{,}5$ °C, en $T = 45$ °C: $S = 10 - 2(0{,}03)(7{,}5) = 9{,}55$ mV/°C. La sensibilidad **no es constante** si hay curvatura; cuando una hoja de datos da "la" sensibilidad, da un valor nominal (una pendiente media). Usar la sensibilidad local o la nominal para convertir mV en °C es en sí una fuente de error.

### 2.2 Recta por extremos
Recta que pasa por $(x_1, y_1)$ y $(x_n, y_n)$:

$$b_e = \frac{y_n - y_1}{x_n - x_1},\qquad a_e = y_1 - b_e\,x_1$$

Ventaja: sencilla, y por construcción el error es cero en los extremos (útil si el instrumento se ajusta en dos puntos: es lo que hace una **calibración de 2 puntos**, semana 12). Desventaja: todo el error de curvatura queda de un lado.

### 2.3 Recta de mínimos cuadrados (derivación)
Buscamos $a, b$ que minimicen la suma de residuos al cuadrado:

$$J(a,b) = \sum_{i=1}^{n} \big(y_i - a - b\,x_i\big)^2$$

Condición de mínimo: derivadas parciales nulas.

$$\frac{\partial J}{\partial a} = -2\sum (y_i - a - b x_i) = 0 \;\Rightarrow\; \sum y_i = n\,a + b\sum x_i \;\Rightarrow\; a = \bar y - b\,\bar x$$

Es decir, **la recta pasa por el centroide** $(\bar x, \bar y)$. Sustituyendo $a$:

$$\frac{\partial J}{\partial b} = -2\sum x_i\,(y_i - \bar y - b(x_i - \bar x)) = 0$$

Como $\sum \bar x\,(y_i - \bar y - b(x_i-\bar x)) = 0$ (suma de desviaciones respecto a la media), podemos restar $\bar x$ dentro del paréntesis externo sin cambiar nada:

$$\sum (x_i-\bar x)(y_i-\bar y) = b \sum (x_i - \bar x)^2 \quad\Rightarrow\quad \boxed{\,b = \frac{\sum (x_i-\bar x)(y_i-\bar y)}{\sum (x_i-\bar x)^2} = \frac{S_{xy}}{S_{xx}}\,}$$

(Es un mínimo y no un máximo porque $J$ es una suma de cuadrados, convexa en $a$ y $b$.)

### 2.4 No linealidad
Con la recta elegida $y_r(x)$:

$$\text{NL} = \frac{\max_i\,|y_i - y_r(x_i)|}{\text{FSO}} \times 100\ \%\ \text{FSO} \qquad\text{y en unidades del mensurando:}\quad \text{NL}_x = \frac{\max_i |y_i - y_r(x_i)|}{S}$$

**Resultado útil:** para una curvatura puramente cuadrática, la desviación máxima respecto a la recta por extremos es $|c|\,(\text{alcance}/2)^2$ (en el centro). La recta de mínimos cuadrados lo reduce a unos **dos tercios** ($\tfrac{2}{3}|c|(\text{alcance}/2)^2$, en los extremos, si los puntos cubren el rango de forma uniforme), repartiéndolo con signos opuestos entre el centro y los extremos. Existe una tercera convención, la recta **minimax** (*best fit straight line* de algunos fabricantes), que minimiza el error máximo y lo deja exactamente en la mitad. **El sensor es el mismo; el número cambia según la convención.** Por eso "NL = 0,5 % FSO" sin especificar la recta es un dato incompleto (y los fabricantes tienden a usar la que les da el número más bonito).

### 2.5 Histéresis y repetibilidad
Con $m$ ciclos, en cada punto $i$:

$$H = \frac{\max_i |\bar y_{baja,i} - \bar y_{sube,i}|}{\text{FSO}} \times 100\,\%,\qquad s_i = \sqrt{\frac{1}{m-1}\sum_{k=1}^{m}(y_{ik} - \bar y_i)^2}$$

Atención: si $m$ es pequeño, cada $\bar y$ lleva ruido, y el **máximo** de 16 diferencias ruidosas sobreestima la histéresis real. Lo verás en el laboratorio.

### 2.6 Siempre a unidades del mensurando
Un error en mV no le dice nada al médico. Regla del curso: **todo error se convierte a unidades de $x$** dividiendo por $S$: $e_x = e_y / S$. Así se pueden comparar errores de bloques distintos (sensor, amplificador, ADC) en la misma moneda.

**Supuestos usados:** régimen estacionario (el sensor llegó al equilibrio térmico); valores de referencia sin error (el baño termostático "sabe" la temperatura); errores independientes de la dirección salvo la histéresis; ruido con la misma σ en todo el rango.
**Dejan de valer cuando:** se mide más rápido que la constante de tiempo del sensor (→ clase 01b: el error dinámico se confundiría con histéresis); la referencia tiene una incertidumbre comparable a la del sensor (→ semana 2); el ruido crece con la señal.

---

## 3. Simulación / laboratorio
Archivo: `semana_01a_caracteristicas_estaticas_lab.ipynb` (ya ejecutado; puedes verlo sin correrlo).

- **Qué hacemos:** generamos datos sintéticos de calibración de un sensor tipo LM35 (30–45 °C, 3 ciclos subida/bajada) con offset, curvatura, histéresis y ruido conocidos, y los "descubrimos" a partir de los datos.
- **Valores elegidos:** $S$ = 10 mV/°C (como el LM35), $c$ = −30 µV/°C², $h$ = 0,6 mV, σ = 0,3 mV. Son exagerados a propósito para que se vean; el LM35 real tiene otras cifras (consulta su hoja de datos de TI).
- **Qué deberías observar:** la curva parece una recta perfecta; los residuos revelan una parábola; NL por mínimos cuadrados ≈ 0,67 % FSO contra ≈ 1,1 % por extremos; la histéresis *máxima* (≈1,0 mV) sobreestima la real (0,6 mV) y la *media* la recupera; las $s$ por punto varían mucho con solo 3 ciclos.
- **Resultado:** NL ≈ 0,10 °C, histéresis ≈ 0,10 °C, repetibilidad ≈ 0,03 °C (1σ). Ya sin contar offset, ganancia ni voltímetro, **este sensor gasta todo el margen de ±0,1 °C**.
- **Preguntas de análisis:** están al final del notebook (5 preguntas, incluidos dos experimentos cambiando `n_ciclos` y `c`). Respóndelas antes del ejercicio.

---

## 4. Ejercicio / problema de diseño

### Parte A (básico) — Exactitud, veracidad, precisión, resolución
Un baño termostático está a 37,00 °C (valor de referencia). Cuatro termómetros dan 5 lecturas cada uno:

| Termómetro | Lecturas (°C) |
|---|---|
| A | 37,4 · 37,4 · 37,4 · 37,4 · 37,4 |
| B | 36,6 · 37,5 · 36,8 · 37,3 · 36,9 |
| C | 37,02 · 36,98 · 37,01 · 36,99 · 37,00 |
| D | 37,312 · 37,305 · 37,309 · 37,311 · 37,308 |

Para cada uno, di si es veraz, si es preciso, cuál es su resolución aparente y si sería útil como termómetro clínico. ¿Qué termómetro "parece" mejor a primera vista y por qué es una trampa?

### Parte B (intermedio) — No linealidad a mano
Datos de calibración (media de varios ciclos):

| $T$ (°C) | 30 | 35 | 40 | 45 |
|---|---|---|---|---|
| $V_o$ (mV) | 300,0 | 351,0 | 401,5 | 450,0 |

1. Calcula a mano (calculadora permitida, Python no) la recta por extremos y la de mínimos cuadrados (usa las fórmulas de §2.3).
2. Calcula la NL en % FSO y en °C con cada recta.
3. Comprueba con `np.polyfit` y explica en dos frases por qué los resultados difieren.

### Parte C (reto) — ¿Sirve este sensor para un termómetro clínico?
**Especificación:** termómetro clínico, rango 35–42 °C, error máximo admisible ±0,1 °C.
**Datos del sensor** (hoja de datos ficticia "TX-37", salida referida a 0 °C, como el LM35):

| Parámetro | Valor |
|---|---|
| Sensibilidad nominal | 10,0 mV/°C |
| Error de ganancia | ±0,5 % de la lectura |
| Offset | ±1,5 mV |
| No linealidad (mín. cuadrados, 35–42 °C) | ±0,1 % FSO |
| Histéresis | 0,4 mV |
| Repetibilidad (1σ) | 0,3 mV |

**Restricciones:** lees la salida con un multímetro de 3½ dígitos en la escala de 2 V (resolución 1 mV); suponlo ideal salvo por su resolución.

**Entrega:**
1. FSO del sensor en el rango de la especificación, en mV.
2. Cada fuente de error convertida a **°C** a 37 °C (cuidado: el error de ganancia es "de la lectura", y la lectura a 37 °C no es el FSO).
3. Error en el peor caso (suma de valores absolutos). ¿Cumple ±0,1 °C?
4. ¿Qué fuente domina? ¿Es sistemática o aleatoria? ¿Cuáles de estos errores eliminaría una calibración de 2 puntos y cuáles quedarían?
5. Con el multímetro dado, ¿la resolución de la lectura basta para ±0,1 °C? Argumenta con números (pista: piensa qué significa realmente "resolución 1 mV" cuando la especificación son ±0,1 °C = ±1 mV).
6. Una frase de conclusión como la escribiría una ingeniera en un informe: qué cumple, qué no y qué harías.

**Criterios de éxito:** todos los errores en °C con unidades y 1–2 cifras significativas; identificar la fuente dominante; separar correctamente sistemático/aleatorio; no confundir resolución con exactitud.

*(La suma de peor caso es pesimista; en la semana 2 aprenderás a combinarlos en cuadratura y cuándo es legítimo hacerlo.)*

---

## Resumen
- Una medida pasa por una **cadena** de bloques y cada uno añade error; el curso consiste en cuantificarlos y compararlos en unidades del mensurando.
- **Resolución ≠ precisión ≠ exactitud.** Muchos dígitos estables no prueban nada sobre el valor verdadero.
- Errores **sistemáticos** (offset, ganancia, curvatura, histéresis) → se pueden calibrar. **Aleatorios** (ruido, repetibilidad) → solo se reducen promediando.
- La no linealidad **depende de la recta de referencia**; un dato sin esa información está incompleto.
- Con pocos datos, los estimadores "máximo" y "desviación estándar" son poco fiables: el protocolo de medida es parte del resultado.

## Tarjetas de repaso
| Pregunta | Respuesta |
|---|---|
| ¿Qué diferencia hay entre veracidad y precisión, y qué tipo de error degrada a cada una? | Veracidad: cercanía de la media al valor verdadero (la degradan errores sistemáticos). Precisión: cercanía entre medidas repetidas (la degradan errores aleatorios). |
| Un sensor de 10 mV/°C tiene un offset de 2 mV. ¿Cuánto vale en °C? | 0,2 °C ($e_x = e_y/S$). |
| ¿Por qué la NL por mínimos cuadrados suele salir menor que por extremos? | Porque la recta de MC reparte las desviaciones a ambos lados (≈ 2/3 del máximo por extremos para una curvatura cuadrática); por extremos fija error cero en los extremos y lo acumula en el centro. |
| ¿Por qué la recta de mínimos cuadrados pasa por $(\bar x, \bar y)$? | Porque $\partial J/\partial a = 0$ obliga a $\sum$ residuos $= 0$, es decir $a = \bar y - b\bar x$. |
| ¿Qué es un sensor modulador y qué implica para el error? | Necesita excitación externa (RTD, galga); la estabilidad e incertidumbre de esa excitación entran en el error de la medida. |

## Para la próxima clase (01b — características dinámicas)
Veremos qué pasa cuando el mensurando cambia: sistemas de orden 0, 1 y 2, la constante de tiempo de un termómetro, por qué hay que esperar antes de leer, y cómo un error dinámico se puede confundir con histéresis. **Repasa:** solución de la ecuación diferencial $\tau\,\dot y + y = K x$ ante un escalón (la construimos en clase, pero llega sabiendo qué es $e^{-t/\tau}$) y módulo/fase de $1/(1 + j\omega\tau)$.
