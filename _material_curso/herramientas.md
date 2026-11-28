# Herramientas de aprendizaje

Banco de recursos que el tutor usa junto con las clases. Elige según el momento: diagnóstico al inicio, práctica durante la etapa, consolidación al cerrarla.

## Índice
- A. Evaluación diagnóstica
- B. Evaluaciones cortas de etapa
- C. Tipos de ejercicio
- D. Problemas de diseño
- E. Rúbricas
- F. Consolidación y memoria
- G. Metacognición
- H. Glosario acumulativo

---

## A. Evaluación diagnóstica (al empezar el curso)

Ofrécela si no existe el archivo de progreso. 8 preguntas, sin nota, para ajustar el ritmo:

1. ¿Qué tensión hay en la salida de un divisor con $R_1 = 10\,\text{k}\Omega$ y $R_2 = 4{,}7\,\text{k}\Omega$ alimentado con 5 V?
2. Thévenin equivalente de ese divisor visto desde la salida.
3. Un RC con $R = 1\,\text{k}\Omega$, $C = 1\,\mu\text{F}$: ¿frecuencia de corte?
4. Módulo y fase de $1/(1 + j)$.
5. Si mido 5 veces 2,01 / 1,98 / 2,02 / 2,00 / 1,99 V: media y desviación estándar.
6. ¿Qué hace un amplificador operacional en configuración no inversora con $R_f = 9\,\text{k}\Omega$, $R_g = 1\,\text{k}\Omega$?
7. Derivada de $V = I R_0 (1 + \alpha T)$ respecto a $T$.
8. En Python: crea un vector de 0 a 1 s con 1000 muestras y grafica $\sin(2\pi 5 t)$.

Interpretación: 1–3 y 6 → circuitos; 4 → fasores; 5 → estadística; 7 → cálculo; 8 → Python. Anota en el progreso los bloques flojos y repásalos justo antes de la etapa donde se necesitan (fasores antes de la etapa 3, estadística antes de la semana 2, Python antes del primer laboratorio).

## B. Evaluaciones cortas de etapa

Usa `assets/plantilla_evaluacion.md`. 5–8 preguntas, ~45 min, con esta mezcla:

| Tipo | Qué mide | Ejemplo |
|---|---|---|
| Concepto | Entender, no recitar | "¿Por qué una medida a 4 hilos elimina el error de los cables?" |
| Cálculo breve | Aplicar una ecuación con unidades | "Salida de un puente de ¼ con galga de 350 Ω, GF = 2, ε = 500 µε, $V_{exc}$ = 5 V" |
| Lectura | Extraer datos de una gráfica u hoja de datos | "Según esta tabla, ¿cuál es el offset máximo del INA a 25 °C?" |
| Decisión de diseño | Elegir y justificar | "¿NTC o Pt100 para medir 37 ± 0,1 °C con bajo presupuesto?" |
| Detección de error | Encontrar el fallo | "Este diseño satura con 3,3 V: ¿por qué?" |

La corrección se entrega aparte, explicando cada respuesta y el error típico asociado.

## C. Tipos de ejercicio

Gradúa siempre: **básico** (aplicar la ecuación) → **intermedio** (combinar dos ideas, p. ej. sensibilidad + carga) → **reto** (abierto o con condiciones reales de hoja de datos).

- **Cálculo dirigido**: datos completos, una respuesta.
- **Inverso**: dada la especificación, hallar el componente ("¿qué $R_G$ da G = 200?").
- **Análisis de error**: "el resultado medido difiere 3 % del teórico; propone y cuantifica 3 causas".
- **Lectura de hoja de datos**: localizar y usar parámetros reales.
- **Simulación guiada**: montar en Falstad/LTspice y contrastar con el cálculo a mano.
- **Intercalado**: problema que exige una herramienta de una etapa anterior (p. ej. incertidumbre en el diseño de un filtro).

## D. Problemas de diseño

Formato fijo para que la estudiante practique pensar como diseñadora:

```
Especificación: magnitud, rango, exactitud, ancho de banda, alimentación, coste/entorno.
Restricciones: componentes disponibles, resistencias E24, ADC de N bits, etc.
Entrega: esquema + cálculos + elección justificada + alternativa descartada y por qué
         + verificación (simulación o cálculo) + presupuesto de error.
```

Varias soluciones son válidas: se evalúa la justificación, no la coincidencia con la del tutor.

## E. Rúbricas

Rúbrica genérica de mini-proyecto (adáptala a cada etapa):

| Criterio (peso) | Excelente | Suficiente | Insuficiente |
|---|---|---|---|
| Corrección técnica (30 %) | Cálculos y circuito correctos, unidades coherentes | Errores menores que no cambian la conclusión | Errores que invalidan el diseño |
| Justificación (25 %) | Cada decisión explicada y comparada con alternativas | Decisiones explicadas sin comparar | Valores sin justificar |
| Incertidumbre / errores (25 %) | Presupuesto completo, identifica la contribución dominante | Considera las fuentes principales | No cuantifica errores |
| Verificación (10 %) | Simulación o medida que confirma el cálculo | Verificación parcial | Sin verificación |
| Comunicación (10 %) | Informe claro, figuras con unidades | Comprensible con lagunas | Desordenado o incompleto |

## F. Consolidación y memoria

- **Tarjetas de repaso**: 3–5 por clase, en la sección final de la clase. Una idea por tarjeta, pregunta que obligue a recordar (no a reconocer). Exportables a Anki como CSV `pregunta;respuesta`.
  - Ej.: "¿Qué parámetro del INA limita el rechazo de los 50 Hz?" ; "El CMRR (y el desequilibrio de impedancias de la fuente)".
- **Repaso espaciado**: programa cada concepto difícil a los 1, 3, 7 y 21 días en la tabla de repasos del progreso; al inicio de una sesión, haz 2–3 preguntas de los repasos vencidos.
- **Hoja resumen de etapa**: 1 página con ecuaciones clave, criterios de diseño ("elige $f_c$ entre…"), valores típicos y errores frecuentes.
- **Mapa de la cadena de medida**: diagrama de bloques que se va completando etapa a etapa (sensor → circuito de medida → amplificación → filtro → ADC → calibración), anotando en cada bloque qué errores introduce.

## G. Metacognición

- **Técnica Feynman**: "explícame con tus palabras por qué un puente de Wheatstone es más sensible que un divisor a pequeños cambios".
- **Confianza vs resultado**: antes de cada evaluación, la estudiante puntúa su confianza (1–5) por tema; compárala con el resultado y anótalo en el progreso.
- **Bitácora de errores**: lista acumulada de errores propios (unidades, carga, saturación…), revisada antes de cada mini-proyecto.
- **Pregunta de cierre**: "¿qué fue lo más difícil hoy y por qué?" — su respuesta va al progreso.

## H. Glosario acumulativo

Mantén un `glosario_instrumentacion.md` en la carpeta del curso; añade cada término nuevo la primera vez que aparece (término, definición breve, ecuación si aplica, semana). Términos núcleo: mensurando, sensibilidad, resolución, exactitud, precisión, repetibilidad, histéresis, deriva, offset, incertidumbre tipo A/B, efecto de carga, puente de Wheatstone, factor de galga, autocalentamiento, unión fría, transimpedancia, amplificador de carga, modo común, CMRR, GBW, slew rate, rail-to-rail, antialiasing, densidad espectral de ruido, SNR, LSB, ENOB, calibración, trazabilidad.
