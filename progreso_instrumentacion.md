# Progreso — Plan de instrumentación electrónica para sensores

**Inicio:** 2026-11-28 · **Semana actual:** 1 (retomado 2026-12-13 tras 2 semanas sin sesión) · **Etapa actual:** 1. Metrología
**Ritmo:** 6–8 h/semana (por confirmar: coincide con cierre de semestre y con el plan de ML) · **Formato de laboratorio:** ipynb · **Hardware disponible:** por confirmar
**Interés de aplicación:** biomédico (Ing. Biomédica + Biología) → priorizar termometría clínica, ECG, PPG, fuerza en prótesis
**Carpeta del curso:** C:\Users\youma\Desktop\Instrumentación y Sensores (clases en "Semana XX", material base en )

## Diagnóstico inicial
Pendiente: enviado el 2026-11-28 (8 preguntas), sin respuesta aún.

| Bloque      | Resultado | Acción |
| ----------- | --------- | ------ |
| Circuitos   |           |        |
| Fasores     |           |        |
| Estadística |           |        |
| Cálculo     |           |        |
| Python      |           |        |

## Etapas
| Etapa | Semanas | Estado | Evaluación corta | Mini-proyecto |
|---|---|---|---|---|
| 1. Metrología | 1–2 | en curso | – | – |
| 2. Circuitos y sensores resistivos | 3–4 | pendiente | – | – |
| 3. Reactivos y generadores | 5–6 | pendiente | – | – |
| 4. Amplificación | 7–8 | pendiente | – | – |
| 5. Filtrado y ruido | 9–10 | pendiente | – | – |
| 6. Digitalización | 11–12 | pendiente | – | – |
| 7. Proyecto integrador | 13–14 | pendiente | – | – |

## Clases entregadas
| Fecha | Semana | Tema | Archivo | Ejercicio |
|---|---|---|---|---|
| 2026-11-28 | 01a | Sistema de medida y características estáticas | semana_01a_caracteristicas_estaticas.md + _lab.ipynb | Lab: 5 preguntas entregadas 2026-12-13 (observaciones bien, explicaciones mezclan sistemático/aleatorio; Q1, Q2, Q5 a rehacer). Ejercicio A, B, C pendiente |
| 2026-12-15 | 01a | Laboratorio interactivo (simulador con deslizadores, experimento sistemático vs aleatorio, verificación clínica bloqueada hasta responder Q2) | Semana 01/semana_01a_lab_interactivo.html + https://claude.ai/artifact/AiY9h1pzk61wnqrck6v5xt | Usar para rehacer Q1, Q2, Q5 |
| 2026-12-15 | 01b | Características dinámicas (orden 0/1/2, τ = mc/hA, t_ε, histéresis falsa por rampa, respuesta en frecuencia, 2.º orden) | Semana 01/semana_01b_caracteristicas_dinamicas.md + _lab.ipynb; pptx de repaso ampliado (20 diapositivas) | Partes A, B, C pendientes |
| 2026-11-28 | 01 | Diapositivas de repaso (tema Midnight Galaxy) — cubre 01a y 01b (completo) | Semana 01/semana_01_repaso.pptx | — |

## Confianza vs resultado
| Tema | Confianza (1–5) | Resultado | Nota |
|---|---|---|---|

## Repasos programados
| Concepto | Próximo repaso | Veces repasado |
|---|---|---|
| Veracidad vs precisión vs resolución | 2026-12-14 | 0 (vencido; reforzar: lo confundió en Q4) |
| NL depende de la recta de referencia | 2026-12-16 | 0 |
| Sistemático no baja con n; aleatorio baja como 1/√n | 2026-12-14 | 0 |
| Ajuste de recta absorbe offset y ganancia (no aparecen en NL) | 2026-12-16 | 0 |
| Reejecutar todo el notebook tras cambiar un parámetro | 2026-12-14 | 0 |
| t_ε = τ·ln(Δx/ε); esperar no quita error estático | 2026-12-16 | 0 |
| Histéresis falsa 2τr en calibración con rampa | 2026-12-18 | 0 |

## Bitácora de errores
- 2026-12-13 Lab 01a Q4: atribuyó la mejora con más ciclos a «menos ruido» y «más veracidad»; en realidad σ por lectura no cambia, mejora la precisión del *estimador* (σ/√n), no la veracidad del sensor.
- 2026-12-13 Lab 01a Q5: NL = 0,107 °C con c = 0 (real ≈ 0,021 °C) → probablemente no reejecutó la celda que genera los datos; y explicó el residuo con un error sistemático que ya se había eliminado.
- 2026-12-13 Lab 01a Q1/Q2: respuestas sin números en °C; no comparó las tres imperfecciones en la misma unidad.

## Dominado
- Lectura de tendencias en experimentos numéricos (Q4: vio bien que Hmax se acerca al real y que la dispersión de s se reduce).
- Intuición de que la histéresis máxima está contaminada por ruido (Q1).

## Dificultades a reforzar
- Distinguir error sistemático vs aleatorio y cómo responde cada uno al promediado (clave para la semana 2).
- Cuantificar: responder con el número en unidades del mensurando, no con «debería cumplir».
- Exactitud/veracidad/precisión en el propio lenguaje (usa «exacta» y «veracidad» para lo que es precisión).

## Próximo paso
- Responder diagnóstico (en chat) y confirmar hardware.
- Rehacer Q1, Q2 y Q5 del laboratorio 01a con las preguntas guía del 2026-12-13.
- Entregar ejercicio 01a (A, B, C) para corrección.
- Clase 01b entregada el 2026-12-15 (pidió avanzar con pendientes de 01a abiertos). Resolver ejercicio 01b (A, B, C) y preguntas del lab 01b.
- Antes de la semana 2: cerrar pendientes de 01a y 01b; la semana 2 (incertidumbre GUM) se apoya en sistemático vs aleatorio, su dificultad actual.
- Regla nueva (pedida por Isabella): cada semana lleva su .pptx de repaso con el tema Midnight Galaxy, guardado en "Semana XX".
