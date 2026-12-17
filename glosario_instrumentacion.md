# Glosario acumulativo — Instrumentación electrónica para sensores

| Término | Definición breve | Ecuación | Semana |
|---|---|---|---|
| Mensurando | Magnitud concreta que se quiere medir ($x$) | — | 01a |
| Sensor modulador | Necesita excitación externa para dar señal (RTD, galga, NTC) | — | 01a |
| Sensor generador | La energía de la señal sale del mensurando (termopar, piezoeléctrico) | — | 01a |
| Rango | Intervalo $[x_{min}, x_{max}]$ especificado | — | 01a |
| Alcance / FSO | Amplitud del rango; FSO = salida a fondo de escala − salida mínima | $\text{FSO} = y(x_{max}) - y(x_{min})$ | 01a |
| Sensibilidad | Cambio de salida por unidad de mensurando | $S = dy/dx$ | 01a |
| Offset | Salida no deseada cuando el mensurando vale el de referencia | — | 01a |
| No linealidad | Máx. desviación respecto a una recta de referencia declarada | $\max\|y - y_r\|/\text{FSO}$ | 01a |
| Histéresis | Diferencia de salida según el sentido de aproximación | $\max\|\bar y_{baja} - \bar y_{sube}\|$ | 01a |
| Repetibilidad | Dispersión en las mismas condiciones, corto plazo | $s$ (1σ) | 01a |
| Reproducibilidad | Dispersión al cambiar condiciones (operador, día, equipo) | — | 01a |
| Resolución | Menor cambio de $x$ que produce un cambio detectable en la lectura | — | 01a |
| Umbral | Resolución en torno a $x = 0$ | — | 01a |
| Deriva | Cambio de la salida en el tiempo o con otra magnitud a $x$ constante | ppm/°C, °C/año | 01a |
| Veracidad | Cercanía de la media al valor verdadero (errores sistemáticos) | — | 01a |
| Precisión | Cercanía entre medidas repetidas (errores aleatorios) | — | 01a |
| Exactitud | Cercanía de una medida al valor verdadero (veracidad + precisión) | — | 01a |
| Sistema de orden 0/1/2 | Número de formas de almacenar energía del sensor; fija la forma de su respuesta temporal | — | 01b |
| Constante de tiempo τ | Tiempo para recorrer el 63,2 % de un escalón (orden 1) | $\tau = mc/(hA)$ | 01b |
| Tiempo de establecimiento | Tiempo hasta que el error queda dentro de una banda ε | $t_\varepsilon = \tau\ln(\Delta x/\varepsilon)$ | 01b |
| Error dinámico | Diferencia entre la lectura y el valor que daría en régimen estático; decae con el tiempo | — | 01b |
| Frecuencia de corte | Frecuencia en la que la amplitud cae a $1/\sqrt2$ (−3 dB) y la fase es −45° (orden 1) | $f_c = 1/(2\pi\tau)$ | 01b |
| Frecuencia natural | Frecuencia de oscilación sin amortiguamiento (orden 2) | $\omega_n = \sqrt{k/m}$ | 01b |
| Coeficiente de amortiguamiento | Cuánto se frena la oscilación (orden 2) | $\zeta = b/(2\sqrt{km})$ | 01b |
| Sobreoscilación | Exceso máximo sobre el valor final tras un escalón | $M_p = e^{-\pi\zeta/\sqrt{1-\zeta^2}}$ | 01b |
