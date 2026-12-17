# Semana 01b — Características dinámicas: cuando el mensurando cambia
**Etapa:** 1. Metrología · **Módulo:** M1 · **Tiempo estimado:** 3–4 h (teoría 1,5 h · laboratorio 1 h · ejercicio 1–1,5 h) · **Prerrequisitos:** clase 01a; derivadas; $e^{-t/\tau}$; módulo de un número complejo

## Objetivos
Al terminar esta clase podrás:
- Clasificar un sensor como sistema de orden 0, 1 o 2 y justificarlo con su física.
- **Deducir** la ecuación de primer orden de un sensor térmico y su constante de tiempo $\tau = mc/(hA)$.
- Calcular cuánto esperar para una banda de error dada, $t_\varepsilon = \tau\ln(\Delta x/\varepsilon)$.
- Explicar por qué una calibración con rampa produce una histéresis que el sensor no tiene.
- Usar $|H(f)|$ y $f_c = 1/(2\pi\tau)$ para decidir si un sensor sigue una señal que cambia.
- Reconocer sobreoscilación y amortiguamiento en un sensor de segundo orden.

---

## 1. Teoría

### El problema
En 01a supusimos que el sensor ya había llegado al equilibrio. En la realidad, al ponerle un termómetro a un paciente con 38,5 °C, el sensor empieza a ~25 °C (temperatura ambiente) y tarda en calentarse. Si lees demasiado pronto, lees mal, aunque el sensor sea perfecto en régimen estático. Los termómetros digitales "rápidos" de farmacia resuelven esto con un truco: **no esperan**, sino que *predicen* el valor final a partir de los primeros segundos de la curva. Para entender ese truco (y sus riesgos) hay que entender la curva.

Igual de importante: algunas magnitudes **no se quedan quietas nunca**: la temperatura del aire en la nariz sube y baja con cada respiración, la aceleración de una prótesis cambia en milisegundos. Ahí la pregunta no es "¿cuánto espero?" sino "¿el sensor es lo bastante rápido para seguirla?".

### Intuición
Piensa en el sensor como una **taza que se llena de calor por un tubo estrecho**. El "nivel" (su temperatura) sube rápido al principio, cuando la diferencia con el baño es grande, y cada vez más despacio a medida que se acerca. Una taza más pequeña (menos masa) o un tubo más ancho (mejor contacto térmico) la llenan antes. Esa es toda la física del primer orden.

```
 escalón en la entrada            salida de orden 0          orden 1                     orden 2 (subamortiguado)
 x ┃      ┏━━━━━━━━            y ┃    ┏━━━━━━           y ┃       ╭───────          y ┃     ╭╮
   ┃      ┃                       ┃    ┃                    ┃     ╭─╯                    ┃    ╭╯╰╮╭──────
   ┃━━━━━━┛                       ┃━━━━┛                    ┃━━━━━╯                      ┃━━━━╯   ╰╯
           t                              t                          t                            t
                                  instantáneo           sin sobreoscilación          rebota antes de asentarse
```

### Formalización

| Orden | Ecuación | Parámetros | Física típica | Ejemplos |
|---|---|---|---|---|
| **0** | $y = K\,x$ | $K$ (= $S$) | Sin almacenamiento de energía | Potenciómetro, galga (a frecuencias bajas) |
| **1** | $\tau\,\dot y + y = K\,x$ | $K$, $\tau$ | Un almacenamiento (calor, carga) | Termómetros, termistores, RC |
| **2** | $\ddot y + 2\zeta\omega_n\dot y + \omega_n^2 y = K\omega_n^2 x$ | $K$, $\omega_n$, $\zeta$ | Dos almacenamientos (masa + resorte) | Acelerómetros, sensores de fuerza y presión |

- **Constante de tiempo $\tau$**: tiempo en que la salida recorre el 63,2 % del salto tras un escalón.
- **Tiempo de respuesta / de establecimiento $t_\varepsilon$**: tiempo hasta que el error queda dentro de una banda $\varepsilon$ (a veces se da como $t_{90}$ o $t_{95}$: 90 % o 95 % del salto).
- **Frecuencia natural $\omega_n$** y **coeficiente de amortiguamiento $\zeta$**: cuán rápido oscila y cuánto se frena.
- **Error dinámico**: diferencia entre la lectura y el valor que habría en régimen estático. Es distinto del error estático de 01a y **se suma** a él.

---

## 2. Derivación / análisis

### 2.1 Orden 0
Si el sensor no almacena energía, su salida depende solo de la entrada actual: $y(t) = K\,x(t)$. Ningún sensor real es de orden 0 a todas las frecuencias; lo es cuando la señal cambia mucho más despacio que su dinámica interna.

### 2.2 Orden 1: deducción para un sensor térmico
Sensor de masa $m$, calor específico $c$, área $A$, en un fluido a $T_f$ con coeficiente de convección $h$. **Balance de energía:** el calor que entra por la superficie es el que se almacena.

$$\underbrace{h\,A\,(T_f - T_s)}_{\text{potencia que entra (W)}} = \underbrace{m\,c\,\frac{dT_s}{dt}}_{\text{potencia que se almacena (W)}}$$

Dividiendo entre $hA$ y reordenando:

$$\boxed{\;\tau\,\frac{dT_s}{dt} + T_s = T_f,\qquad \tau = \frac{m\,c}{h\,A}\;}$$

Comprueba las unidades: $[m c] = \text{J/K}$, $[hA] = \text{W/K}$ → $\tau$ en J/W = **s**. Y la lectura eléctrica es $V_o = S\,T_s$ (orden 0 entre $T_s$ y $V_o$), así que la dinámica de la lectura es la del sensor.

Lo que dice $\tau = mc/(hA)$ para diseñar:
- **Menos masa** (termistor miniatura, termopar de hilo fino) → menor τ.
- **Más área por unidad de masa** → menor τ.
- **Mejor contacto** ($h$ alto: agua agitada ≫ agua quieta ≫ aire; piel con buena presión ≫ piel suelta) → menor τ. **τ no es una propiedad del sensor solo, sino del sensor en su medio.** Una hoja de datos que da τ "en aire quieto" no vale para agua, ni viceversa.

### 2.3 Respuesta al escalón
Entrada: $T_f$ pasa de $T_0$ a $T_1$ en $t = 0$. Prueba la solución $T_s(t) = T_1 + A\,e^{-t/\tau}$:

$$\tau\left(-\tfrac{A}{\tau}e^{-t/\tau}\right) + T_1 + A\,e^{-t/\tau} = T_1 \quad\checkmark$$

La condición inicial $T_s(0) = T_0$ da $A = T_0 - T_1$:

$$T_s(t) = T_1 + (T_0 - T_1)\,e^{-t/\tau}$$

En $t = \tau$ falta $e^{-1} = 36{,}8\,\%$ del salto: se ha recorrido el **63,2 %**. En $3\tau$ falta el 5 %; en $5\tau$, el 0,7 %.

**Tiempo para una banda de error $\varepsilon$.** El error dinámico es $e(t) = |T_1 - T_0|\,e^{-t/\tau}$. Imponiendo $e(t_\varepsilon) = \varepsilon$:

$$\boxed{\;t_\varepsilon = \tau\,\ln\frac{|T_1 - T_0|}{\varepsilon}\;}$$

Ejemplo: de 25 a 37 °C con ε = 0,1 °C → $t = \tau\ln 120 \approx 4{,}8\,\tau$. Cada factor 10 de exactitud cuesta $\tau\ln 10 \approx 2{,}3\,\tau$ más.

**Cómo medir τ en el laboratorio.** Tomando logaritmos: $\ln(T_1 - T_s) = \ln(T_1 - T_0) - t/\tau$, una **recta** de pendiente $-1/\tau$. Ajustarla con mínimos cuadrados (01a) usa todos los puntos; leer el 63,2 % usa uno solo.

### 2.4 Respuesta a una rampa: la histéresis falsa
Si $T_f = T_0 + r\,t$, tras el transitorio la solución es $T_s(t) = T_0 + r\,(t - \tau)$: **el sensor sigue la rampa con un retraso constante τ**, es decir, un error de $-\tau r$ al subir (verifícalo sustituyendo en la ecuación). Al bajar, el error es $+\tau r$.

Si calibras con un ciclo de rampa sin esperar, verás una diferencia entre ramas de **$2\tau r$** que parece histéresis, pero es dinámica. Con τ = 8 s y 1 °C/min: 0,27 °C de histéresis falsa.

### 2.5 Respuesta en frecuencia
Entrada sinusoidal $x = X\sin(\omega t)$. En régimen permanente, la salida de un sistema lineal es otra sinusoide de la misma frecuencia, con otra amplitud y otra fase. Con fasores ($\dot y \to j\omega\,Y$):

$$\tau\,j\omega\,Y + Y = K X \;\Rightarrow\; H(j\omega) = \frac{Y}{X} = \frac{K}{1 + j\omega\tau}$$

$$|H| = \frac{K}{\sqrt{1 + (\omega\tau)^2}},\qquad \varphi = -\arctan(\omega\tau),\qquad f_c = \frac{1}{2\pi\tau}\ \ (|H| = K/\sqrt 2,\ -3\ \text{dB},\ -45°)$$

Es el mismo resultado que el filtro RC (τ = RC): un sensor de primer orden **es** un filtro paso bajo. Lo retomarás en la etapa 5.

Ejemplo biomédico: un termistor en la nariz para medir respiración a 0,25 Hz. Con τ = 8 s, $|H| = 0{,}08$ (la señal llega al 8 %); con τ = 0,3 s, $|H| = 0{,}90$.

### 2.6 Orden 2 (panorama)
Masa $m$, resorte $k$, amortiguador $b$: $m\ddot y + b\dot y + k y = F$ → $\omega_n = \sqrt{k/m}$, $\zeta = b/(2\sqrt{km})$. Las raíces de $s^2 + 2\zeta\omega_n s + \omega_n^2 = 0$ son $s = -\zeta\omega_n \pm \omega_n\sqrt{\zeta^2 - 1}$:
- $\zeta < 1$: raíces complejas → oscila y se frena (**subamortiguado**). Sobreoscilación $M_p = e^{-\pi\zeta/\sqrt{1-\zeta^2}}$.
- $\zeta = 1$: crítico, el más rápido sin sobreoscilar.
- $\zeta > 1$: sobreamortiguado, lento.

Valores típicos de diseño: $\zeta \approx 0{,}6$–$0{,}7$ (≈ 5–10 % de sobreoscilación y la respuesta plana más ancha). Para que un acelerómetro mida bien, la señal debe estar muy por debajo de $\omega_n$. Se profundiza con los piezoeléctricos en la etapa 3.

**Supuestos usados:** sensor de temperatura uniforme por dentro (modelo "concentrado"); $h$ constante; sistema lineal; entrada que el sensor no perturba.
**Dejan de valer cuando:** el sensor es grande o mal conductor y tiene gradientes internos (número de Biot $hL/k \gtrsim 0{,}1$: aparecen varias constantes de tiempo); el sensor o su vaina extraen calor del medio y lo enfrían (**error de inserción**, semana 2); el medio cambia ($h$ cambia con el flujo de aire o con la presión sobre la piel).

---

## 3. Simulación / laboratorio
Archivo: `semana_01b_caracteristicas_dinamicas_lab.ipynb` (ya ejecutado). La app interactiva de 01a ya trae la gráfica "El sensor dentro del baño", que es la sección 1 de este laboratorio en vivo.

- **Qué hacemos:** (1) comprobamos la solución analítica del escalón contra una integración numérica; (2) estimamos τ de datos con ruido por dos métodos; (3) calculamos tiempos de espera; (4) simulamos una calibración con rampa y medimos su histéresis falsa; (5) Bode de un sensor de respiración con dos τ; (6) segundo orden con cuatro ζ.
- **Valores:** τ = 8 s (bead en agua agitada, orden de magnitud ilustrativo), escalón 25 → 37 °C, ruido 0,02 °C, muestreo 0,5 s; rampa de 1 °C/min; respiración 0,25 Hz; acelerómetro con $f_n$ = 50 Hz.
- **Qué deberías observar:**
  - τ por 63,2 % = 8,5 s frente a 8,04 s por ajuste: el método de un punto es peor;
  - ±0,1 °C exige 4,8 τ ≈ 38 s;
  - la rampa produce 0,27 °C de histéresis falsa;
  - con τ = 8 s la respiración llega atenuada a 0,08 y desfasada −85°;
  - las sobreoscilaciones simuladas coinciden con $M_p$ teórica (73, 37, 5 y 0 %).
- **Preguntas de análisis:** 5, al final del notebook.

---

## 4. Ejercicio / problema de diseño

### Parte A (básico) — Leer τ de una tabla
Un termistor se sumerge en agua a 37,0 °C desde 22,0 °C. Lecturas (sin ruido apreciable):

| $t$ (s) | 0 | 2 | 4 | 6 | 8 | 10 | 15 | 20 |
|---|---|---|---|---|---|---|---|---|
| $T$ (°C) | 22,0 | 28,4 | 32,1 | 34,3 | 35,5 | 36,2 | 36,8 | 36,96 |

1. Estima τ con el criterio del 63,2 % (interpolando entre puntos).
2. Estímala ajustando la recta de $\ln(37 - T)$ frente a $t$ (a mano con dos puntos bien elegidos, y luego con `np.polyfit` usando todos). ¿Coinciden? ¿Qué puntos excluirías y por qué?
3. ¿Cuánto hay que esperar para que la lectura esté a menos de 0,05 °C del valor final?

### Parte B (intermedio) — Termómetro clínico: ¿cuánto τ me puedo permitir?
**Especificación:** el termómetro debe mostrar la temperatura de un paciente de hasta 40 °C con un error dinámico menor de 0,05 °C a los **60 s** de colocarlo. El sensor parte de una temperatura ambiente de 18 °C (peor caso: un consultorio frío).
1. ¿Cuál es el τ máximo admisible?
2. En la boca, un sensor dado tiene τ ≈ 10 s; en la axila, con mal contacto, τ ≈ 45 s (valores ilustrativos). ¿Cumple en cada caso? Si no, ¿cuánto hay que esperar?
3. **Conecta con 01a:** si el sensor tiene además un error estático máximo de 0,08 °C, ¿qué parte del presupuesto de ±0,1 °C queda para el error dinámico? Recalcula el τ máximo con ese presupuesto. ¿Por qué no basta con "esperar más" para arreglar el error estático?

### Parte C (reto) — El termómetro predictivo
Un termómetro rápido toma tres lecturas equiespaciadas $y_1, y_2, y_3$ (separadas $\Delta t$) durante el transitorio y estima el valor final sin esperar.
1. Suponiendo $y(t) = y_\infty + A\,e^{-t/\tau}$ con $y_\infty$, $A$ y $\tau$ desconocidos, **demuestra** que
$$y_\infty = \frac{y_1 y_3 - y_2^2}{y_1 + y_3 - 2y_2}$$
   (Pista: forma los cocientes $(y_2 - y_\infty)/(y_1 - y_\infty)$ y $(y_3 - y_\infty)/(y_2 - y_\infty)$. ¿Qué tienen en común?)
2. Escribe un script que simule el escalón 25 → 38,5 °C con τ = 30 s, ruido σ = 0,02 °C, y aplique la fórmula con $\Delta t$ = 2, 5 y 10 s, a partir de $t$ = 5 s. Repite 2000 veces (semilla fija) y reporta la media y la desviación estándar del valor predicho.
3. ¿Qué $\Delta t$ elegirías? Explica el compromiso entre rapidez y propagación del ruido. Fíjate en el denominador: ¿qué le pasa cuando $\Delta t$ es pequeño?
4. ¿Qué supuesto de la fórmula falla si el sensor tiene dos constantes de tiempo (sensor grande, contacto con la piel que mejora con el tiempo)? ¿Qué error producirá: sistemático o aleatorio?

**Criterios de éxito:** ecuaciones con unidades; τ en s con 2 cifras; en C, la demostración completa y una conclusión cuantitativa (no "mejor con Δt grande", sino cuánto mejor y a qué coste en segundos).

---

## Resumen
- El orden del sensor sale de cuántas formas de almacenar energía tiene: ninguna (0), una (1), dos (2).
- Primer orden: $\tau = mc/(hA)$, depende del **sensor en su medio**. Tras un escalón, $t_\varepsilon = \tau\ln(\Delta x/\varepsilon)$.
- El error dinámico tiende a cero esperando; el **estático no**. Se presupuestan por separado y se suman.
- Una calibración con rampa sin esperar produce una histéresis falsa de $2\tau r$.
- Un sensor de primer orden es un paso bajo con $f_c = 1/(2\pi\tau)$: sirve para una señal solo si su frecuencia está muy por debajo de $f_c$.

## Tarjetas de repaso
| Pregunta | Respuesta |
|---|---|
| ¿De qué depende la τ de un sensor de temperatura? | $\tau = mc/(hA)$: de su masa y calor específico, de su área y del coeficiente de convección del medio (no solo del sensor). |
| ¿Cuántas τ hay que esperar para pasar de un error de 12 °C a 0,1 °C? | $\ln(120) \approx 4{,}8\,\tau$. |
| ¿Qué error ve un sensor de primer orden en una rampa de velocidad $r$? | Un retraso constante: $-\tau r$ al subir y $+\tau r$ al bajar (histéresis falsa de $2\tau r$). |
| ¿Cuál es la frecuencia de corte de un sensor de primer orden y qué pasa ahí? | $f_c = 1/(2\pi\tau)$: amplitud $1/\sqrt2$ (−3 dB) y fase −45°. |
| ¿Por qué se diseña un acelerómetro con ζ ≈ 0,7? | Compromiso: respuesta rápida con ~5 % de sobreoscilación y la banda plana más ancha. |

## Para la próxima clase (semana 2: errores e incertidumbre, GUM)
Por fin pondremos números serios a la pregunta "¿cuánto me puedo fiar?": incertidumbre tipo A y B, distribuciones normal y rectangular, propagación por derivadas y por Monte Carlo. **Repasa:** media y desviación estándar muestral, la idea de distribución normal y la derivada parcial. Y trae resuelta la pregunta "¿por qué no se pueden sumar sin más un error de 1σ y uno de peor caso?", porque es el punto de partida.
