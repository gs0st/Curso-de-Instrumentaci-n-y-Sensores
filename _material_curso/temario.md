# Temario detallado — 14 semanas

Duración: 14 semanas · 6–8 h/semana · Nivel: intermedio-inicial · Ritmo ajustable.

## Índice
- Mapa etapas ↔ módulos
- Herramientas por etapa
- Componentes de referencia
- Etapa 1: Metrología y sistemas de medida (sem. 1–2)
- Etapa 2: Circuitos de medida y sensores resistivos (sem. 3–4)
- Etapa 3: Sensores reactivos y generadores (sem. 5–6)
- Etapa 4: Amplificación — op-amps y amplificador de instrumentación (sem. 7–8)
- Etapa 5: Filtrado, ruido e interferencias (sem. 9–10)
- Etapa 6: Conversión A/D, calibración y adquisición digital (sem. 11–12)
- Etapa 7: Proyecto integrador (sem. 13–14)
- Recursos sugeridos

## Mapa etapas ↔ módulos

| Etapa | Semanas | Módulos | Resultado de la etapa |
|---|---|---|---|
| 1. Metrología | 1–2 | M1 Sistema de medida, M2 Errores e incertidumbre | Caracteriza un sensor y reporta una medida con incertidumbre |
| 2. Circuitos y sensores resistivos | 3–4 | M3 Circuitos de medida, M4 Sensores resistivos | Diseña un divisor/puente para RTD, termistor o galga |
| 3. Reactivos y generadores | 5–6 | M5 Capacitivos e inductivos, M6 Generadores | Elige el sensor y el acondicionamiento según el principio físico |
| 4. Amplificación | 7–8 | M7 Op-amps reales, M8 Amplificador de instrumentación | Diseña una etapa de ganancia con INA y presupuesto de offset |
| 5. Filtrado y ruido | 9–10 | M9 Filtros analógicos, M10 Ruido e interferencias | Dimensiona un antialiasing y estima la SNR de la cadena |
| 6. Digitalización | 11–12 | M11 ADC, M12 Calibración y adquisición | Adapta la señal al ADC, calibra y adquiere con un microcontrolador |
| 7. Proyecto integrador | 13–14 | M13 Proyecto | Cadena de medida completa diseñada, simulada y documentada |

## Herramientas por etapa

Introduce cada herramienta solo al llegar a su etapa y después de resolver el problema a mano.

| Herramienta | Para qué sirve | Se introduce en |
|---|---|---|
| Papel, calculadora, NumPy | Cálculos, curvas características, propagación de errores | Etapa 1 |
| Matplotlib | Graficar curvas de calibración, errores, respuestas | Etapa 1 |
| Monte Carlo en NumPy | Propagar tolerancias e incertidumbres | Etapa 1 (sem. 2) |
| Falstad (simulador web) | Intuición rápida de circuitos de medida | Etapa 2 |
| LTspice | Simulación DC/AC/transitoria con modelos reales de op-amp/INA | Etapa 4 (tras analizar a mano el op-amp ideal y no ideal) |
| `scipy.signal` | Diseño y respuesta de filtros, FFT, PSD | Etapa 5 |
| Arduino / ESP32 (opcional) | ADC real, I2C/SPI, adquisición | Etapa 6 |
| Hojas de datos de fabricantes | Parámetros reales | Desde la etapa 2, en todas |

Si la estudiante no tiene hardware, toda la etapa 6 se puede hacer con señales simuladas en Python; dilo explícitamente.

## Componentes de referencia

Úsalos como ejemplos reales (con su hoja de datos) para que los números sean realistas:

| Tipo | Componentes |
|---|---|
| Sensores de temperatura | Pt100/Pt1000 (RTD), termistor NTC 10 kΩ (β≈3950), termopar tipo K, LM35, DS18B20 |
| Fuerza / deformación | Galga 350 Ω (GF≈2), celda de carga + HX711 |
| Luz | LDR, fotodiodo BPW34 |
| Movimiento / campo | LVDT, sensor Hall A1302, acelerómetro MEMS MPU6050 / ADXL345 |
| Op-amps | LM358 (genérico), TL072 (JFET), OPA2333 (cero deriva), MCP6002 (rail-to-rail) |
| Amp. de instrumentación | INA128 / INA333, AD620 / AD8237 |
| ADC | ADC interno de Arduino (10 bit) y ESP32 (12 bit), ADS1115 (16 bit, I2C), HX711 (24 bit) |
| Referencias de tensión | TL431, REF3030 |

---

## Etapa 1 — Metrología y sistemas de medida (semanas 1–2)
Qué significa medir bien y cómo cuantificarlo.

**Semana 1 (M1)**: estructura de un sistema de medida (sensor, acondicionamiento, conversión, procesamiento, presentación); sensor vs transductor; sensores activos/pasivos, analógicos/digitales. Características estáticas: rango, alcance, sensibilidad, resolución, umbral, linealidad (por extremos y por mínimos cuadrados), offset, histéresis, repetibilidad, deriva, exactitud vs precisión. Características dinámicas: sistemas de orden 0, 1 y 2, constante de tiempo, tiempo de respuesta, sobreoscilación, respuesta en frecuencia.
**Semana 2 (M2)**: tipos de error (sistemático, aleatorio, de carga, de inserción); estadística básica (media, desviación estándar, distribución normal y rectangular); incertidumbre según la GUM: tipo A, tipo B, coeficientes de sensibilidad, incertidumbre combinada, factor de cobertura y expandida; propagación por derivadas parciales y por Monte Carlo; cifras significativas.

Contexto aplicado: caracterizar un termómetro (curva de calibración, error por histéresis); respuesta de primer orden al sumergir un sensor de temperatura en agua; presupuesto de incertidumbre de una medida de resistencia con multímetro.

Prácticas: ajuste lineal por mínimos cuadrados y error de no linealidad en NumPy; simulación de la respuesta de 1.er orden; Monte Carlo vs propagación analítica.

**Evaluación corta**: distinguir exactitud/precisión/resolución en ejemplos; calcular la constante de tiempo a partir de una gráfica; incertidumbre combinada de $P = V^2/R$.
**Mini-proyecto**: dado un conjunto de datos de calibración (reales o sintéticos), obtener la curva del sensor, sensibilidad, no linealidad, histéresis e incertidumbre expandida, y escribir una ficha técnica de 1 página.

## Etapa 2 — Circuitos de medida y sensores resistivos (semanas 3–4)
De una resistencia que cambia a una tensión que se puede medir.

**Semana 3 (M3)**: repaso de Thévenin/Norton, impedancia de entrada y salida, efecto de carga; divisor de tensión como circuito de medida (sensibilidad, punto de máxima sensibilidad, no linealidad); excitación por corriente vs tensión; puente de Wheatstone: equilibrio, salida en desequilibrio, linealización, configuraciones de ¼, ½ y puente completo; medición a 2, 3 y 4 hilos.
**Semana 4 (M4)**: RTD (modelo $R = R_0(1+\alpha \Delta T)$, Callendar-Van Dusen, clases de tolerancia), termistores NTC/PTC (modelo β, Steinhart-Hart, linealización con resistencia en paralelo), autocalentamiento y constante de disipación; galgas extensiométricas (factor de galga, compensación de temperatura con galga pasiva); potenciómetros; LDR.

Contexto aplicado: termómetro con NTC; báscula con celda de carga; medición de temperatura corporal (exactitud de ±0,1 °C: ¿qué hace falta?).

Prácticas: curva de un NTC y su linealización en Python; puente de galgas en Falstad; cálculo de autocalentamiento en una Pt100.

**Evaluación corta**: salida de un puente de ¼ con galga; elegir la resistencia fija del divisor para máxima sensibilidad; error por resistencia de cables a 2 hilos.
**Mini-proyecto**: diseñar el circuito de medida (divisor o puente) para un NTC en el rango 20–45 °C, con resistencias E24, análisis de no linealidad, autocalentamiento y sensibilidad final en mV/°C.

## Etapa 3 — Sensores reactivos y generadores (semanas 5–6)
Cuando el sensor no es una resistencia.

**Semana 5 (M5)**: sensores capacitivos (placas paralelas, variación de distancia/área/dieléctrico, configuración diferencial, humedad y proximidad), medición de capacidad (puentes de alterna, oscilador, carga/descarga); sensores inductivos y de reluctancia variable; LVDT (principio, demodulación síncrona). Excitación en alterna y por qué se usa.
**Semana 6 (M6)**: termopares (efecto Seebeck, leyes de los termopares, compensación de unión fría, tipos K/J/T); piezoeléctricos (modelo eléctrico, respuesta en frecuencia, amplificador de carga); fotodiodos (modos fotovoltaico y fotoconductivo, amplificador de transimpedancia); sensores de efecto Hall; panorama de sensores MEMS.

Contexto aplicado: acelerómetro piezoeléctrico para vibraciones; fotodiodo en un pulsioxímetro/fotopletismógrafo; termopar en un horno; sensor capacitivo de humedad.

Prácticas: salida de un termopar con y sin compensación de unión fría (tablas NIST aproximadas en Python); respuesta en frecuencia del modelo piezoeléctrico; amplificador de transimpedancia en Falstad.

**Evaluación corta**: elegir sensor según magnitud, rango y ancho de banda; por qué un piezoeléctrico no mide fuerzas estáticas; error si se ignora la unión fría.
**Mini-proyecto**: tabla comparativa razonada de 3 sensores para una misma magnitud (p. ej. temperatura: RTD vs NTC vs termopar) con un caso de uso concreto y la elección justificada.

## Etapa 4 — Amplificación (semanas 7–8)
Hacer la señal grande sin hacerla peor.

**Semana 7 (M7)**: op-amp ideal y reglas de oro; inversor, no inversor, seguidor, sumador, diferencial, integrador; op-amp real: tensión de offset, corrientes de polarización, producto ganancia-ancho de banda, slew rate, rango de modo común y de salida (rail-to-rail), alimentación simple; cálculo del error de offset referido a la entrada.
**Semana 8 (M8)**: señales diferenciales y de modo común; amplificador diferencial de un op-amp y su CMRR limitado por tolerancias; amplificador de instrumentación de 3 op-amps (derivación completa de la ganancia); INA integrados; tensión de referencia y desplazamiento de nivel para alimentación simple; elección de ganancia para el rango del ADC.

Contexto aplicado: amplificar la salida de un puente de galgas (mV) a 0–3,3 V; front-end de ECG (señal de ~1 mV con modo común de 50 Hz, por qué el CMRR es crítico).

Prácticas: derivación y comprobación numérica del INA de 3 op-amps; LTspice con modelos de INA128/AD620: barrido DC, efecto del offset, CMRR con resistencias al 1 %; Monte Carlo de tolerancias.

**Evaluación corta**: ganancia de un INA para un rango dado; CMRR de un diferencial con resistencias al 1 %; ¿satura este diseño con alimentación de 3,3 V?
**Mini-proyecto**: etapa de amplificación completa para la celda de carga o el puente de la etapa 2, con INA real, alimentación simple, referencia, simulación en LTspice y presupuesto de error por offset y ganancia.

## Etapa 5 — Filtrado, ruido e interferencias (semanas 9–10)
Quitar lo que no es la señal.

**Semana 9 (M9)**: filtros pasivos RC; respuesta en frecuencia y diagrama de Bode; filtros activos de 1.º y 2.º orden (Sallen-Key, MFB); aproximaciones Butterworth, Bessel y Chebyshev (cuándo usar cada una); filtro antialiasing; filtro notch de 50/60 Hz y sus inconvenientes; diseño con `scipy.signal`.
**Semana 10 (M10)**: ruido intrínseco: térmico (Johnson, $v_n = \sqrt{4kTRB}$), de disparo, 1/f; densidad espectral, ancho de banda equivalente de ruido; ruido de un op-amp ($e_n$, $i_n$) y ruido total referido a la entrada; SNR; interferencias: acoplamiento capacitivo, inductivo, conductivo; blindaje, par trenzado, tierra en estrella, lazos de tierra, desacoplo de alimentación, modo común inducido por la red.

Contexto aplicado: interferencia de 50/60 Hz en biopotenciales y en cables largos de termopar; ruido que limita la resolución de una báscula.

Prácticas: diseñar un Butterworth de 2.º orden Sallen-Key, comparar respuesta teórica (`scipy.signal`) y simulada (LTspice); presupuesto de ruido de una cadena sensor + INA + filtro en Python.

**Evaluación corta**: frecuencia de corte y orden necesarios para una atenuación dada; ruido térmico de una resistencia; identificar el mecanismo de una interferencia descrita.
**Mini-proyecto**: añadir a la etapa de la etapa 4 un filtro antialiasing justificado y un presupuesto de ruido; concluir cuántos bits efectivos tiene sentido tener en el ADC.

## Etapa 6 — Conversión A/D, calibración y adquisición digital (semanas 11–12)
De la tensión al número fiable.

**Semana 11 (M11)**: muestreo y teorema de Nyquist, aliasing; cuantización, LSB, error y ruido de cuantización ($\text{LSB}/\sqrt{12}$), SNR ideal ($6{,}02N + 1{,}76$ dB), ENOB; arquitecturas SAR, sigma-delta, flash (ventajas y usos); referencia de tensión y su incertidumbre; impedancia de entrada del ADC y buffer; adaptación de rango (ganancia y offset).
**Semana 12 (M12)**: procesamiento digital básico (promediado, media móvil, sobremuestreo y diezmado, filtros IIR/FIR sencillos); calibración: de 1 punto, 2 puntos, polinómica por mínimos cuadrados; linealización por tabla o ecuación; compensación de temperatura; trazabilidad. Sensores digitales e interfaces: I2C, SPI, UART; lectura de un ADS1115 o HX711; estructura de un programa de adquisición en Arduino/ESP32.

Contexto aplicado: termómetro digital calibrado con NTC + ADC de 12 bits; báscula con HX711 calibrada con pesos conocidos.

Prácticas: simular en Python la cadena completa (señal → ruido → antialiasing → muestreo → cuantización) y medir el ENOB; calibración de 2 puntos y polinómica con su incertidumbre residual; (opcional) adquisición real con microcontrolador.

**Evaluación corta**: resolución en unidades físicas de un ADC de N bits con ganancia G; aliasing de una componente de 60 Hz muestreada a 100 Hz; ¿cuántas muestras promediar para ganar 2 bits?
**Mini-proyecto**: firmware o script de adquisición con calibración de 2 puntos y verificación con puntos nuevos; reportar el error residual y la incertidumbre.

## Etapa 7 — Proyecto integrador (semanas 13–14)
Diseño completo de una cadena de medida.

**Semana 13**: definir el problema (magnitud, rango, exactitud y ancho de banda requeridos, entorno, alimentación); elegir el sensor con tabla comparativa; diseñar el circuito de medida y la amplificación; filtro antialiasing; elección de ADC y frecuencia de muestreo; simulación en LTspice y en Python.
**Semana 14**: calibración (real o simulada); presupuesto de incertidumbre completo identificando la contribución dominante; verificación frente a especificaciones; lista de materiales; limitaciones y mejoras; informe técnico y presentación.

Ideas de proyecto: termómetro clínico (35–42 °C, ±0,1 °C); báscula de 0–5 kg (±1 g); luxómetro; medidor de vibraciones con acelerómetro; fotopletismógrafo para frecuencia cardíaca; front-end de biopotencial (ECG/EMG) de un canal.

Entregables: esquema, simulaciones, scripts/firmware reproducibles, informe (especificación, diseño justificado, resultados, presupuesto de incertidumbre, limitaciones, conclusión sobre si cumple la especificación) y presentación breve.

---

## Recursos sugeridos

| Tipo | Recurso | Notas |
|---|---|---|
| Libro base | Pallás Areny, *Sensores y acondicionadores de señal* | Referencia principal en español |
| Libro | Pallás Areny & Webster, *Sensors and Signal Conditioning* | Versión ampliada en inglés |
| Libro | Bentley, *Principles of Measurement Systems* | Metrología y sistemas de medida |
| Libro | Franco, *Diseño con amplificadores operacionales y circuitos integrados analógicos* | Op-amps reales, ruido, filtros |
| Libro | Webster, *Medical Instrumentation: Application and Design* | Si hay interés biomédico |
| Guía | JCGM 100 (GUM) — Evaluación de datos de medición | Incertidumbre (hay traducción del CEM) |
| Notas de aplicación | Analog Devices, Texas Instruments (p. ej. guías de INA y de acondicionamiento de puentes) | Diseño práctico |
| Simuladores | LTspice (gratuito), Falstad Circuit Simulator (web) | |

Si no hay acceso a un libro o a hardware, genera datos o ejemplos plausibles y dilo explícitamente. No inventes números de página ni valores de hojas de datos: si no estás seguro de un parámetro, indica el orden de magnitud típico y pide verificarlo en la hoja de datos.
