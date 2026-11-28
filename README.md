[![Open in MATLAB Online](https://www.mathworks.com/images/responsive/global/open-in-matlab-online.svg)](https://matlab.mathworks.com/open/github/v1?repo=l23212186-ops/Proyecto-Final-MSFP)

# Proyecto Final — Modelado Dinámico Electro-Hidráulico del Vaciamiento Gástrico y del Síndrome de Dumping

Repositorio académico del **Proyecto Final** de la asignatura **Modelado de Sistemas Fisiológicos (IBF-1020)**, correspondiente al programa de **Ingeniería Biomédica** del Tecnológico Nacional de México / Instituto Tecnológico de Tijuana. Este proyecto integra la caracterización fisiopatológica del vaciamiento gástrico rápido (**síndrome de dumping**), su analogía con una **red eléctrica escalera paso-bajos de tercer orden (**$R_1$**-**$L$**-**$C_1$**-**$R_2$**-**$C_2$**)**, el análisis temporal, de estabilidad y de error en estado estacionario, el diseño y sintonización de un **controlador PIDF** en lazo cerrado, la simulación computacional *in silico* en MATLAB/Simulink, Simscape Electrical y Python, así como la verificación cruzada de resultados.

**Docente:** Dr. Paul Antonio Valle Trujillo

**Correo:** paul.valle@tectijuana.edu.mx

**Departamento:** Ingeniería Eléctrica y Electrónica

**Institución:** Tecnológico Nacional de México / Instituto Tecnológico de Tijuana

**Asignatura:** Modelado de Sistemas Fisiológicos \[IBF-1020\]

**Programa:** Ingeniería Biomédica

### Integrantes del equipo

| Nombre | Número de control | Correo institucional | 
| ----- | ----- | ----- | 
| Andrade Arellano Gael Sebastian | 23212177 | l23212177@tectijuana.edu.mx | 
| Cid Pacheco Christian | 23212186 | l23212186@tectijuana.edu.mx | 
| Martinez Lozano Pedro Damian | 23212806 | l23212806@tectijuana.edu.mx | 

**Repositorio de la asignatura:** https://github.com/DrPaulValle/MSF-IBF1020

**Sede:** Blvd. Alberto Limón Padilla s/n, Tijuana, C. P. 22454, B. C., México.

## Contenido

 1. [Resumen](#resumen)

 2. [Objetivo del proyecto](#objetivos)

 3. [Relación con el temario](#temario)

 4. [Sistema fisiológico y fisiopatología del síndrome de dumping](#fisiologia)

 5. [Analogía electro-hidráulica y parámetros del modelo](#analogia)

 6. [Análisis matemático del circuito](#modelo)

 7. [Error en estado estacionario y estabilidad](#analisis)

 8. [Señal de entrada y condiciones de simulación](#senales)

 9. [Implementación en MATLAB, Simulink y Simscape](#matlab)

10. [Control en lazo cerrado y sintonización PID](#pid)

11. [Interpretación fisiológica del sistema de control](#interpretacion-control)

12. [Reproducción en Python](#python)

13. [Resultados y verificación cruzada](#resultados)

14. [Diagrama biológico](#diagrama-biologico)

15. [Flujo de trabajo](#flujo)

16. [Declaración del uso de LLM](#uso-llm)

17. [Limitaciones, discusión y conclusiones](#conclusiones)

18. [Estructura del repositorio](#estructura)

19. [Requisitos y reproducibilidad](#reproducibilidad)

20. [Referencias](#referencias)

## Resumen

El presente proyecto tiene como propósito **modelar, analizar, simular y controlar la dinámica de transferencia volumétrica y osmótica gastroduodenal** mediante una analogía electro-hidráulica y técnicas de control clásico. La ingesta de un bolo alimenticio ($V_e(t)$) atraviesa la resistencia mecánica inicial del cuerpo/antro gástrico ($R_1$) y la inertancia hidráulica de la columna de quimo ($L$), almacenándose en el reservorio gástrico distensible ($C_1$). Posteriormente, el esfínter pilórico ($R_2$) regula el vaciamiento hacia el compartimento receptor del duodeno-yeyuno proximal ($C_2$), donde se mide la carga osmótica/volumétrica intraluminal $V_s(t)$. Debido a la presencia de tres elementos independientes de almacenamiento de energía ($C_1$, $C_2$ y $L$), el sistema corresponde a un **modelo dinámico lineal de tercer orden**.

Se obtiene la función de transferencia $H(s) = V_s(s)/V_e(s)$ a partir de las leyes de Kirchhoff y la transformada de Laplace, contrastando dos escenarios: un **individuo sano (Control)** y un **paciente con síndrome de dumping postquirúrgico (Caso)**, caracterizado por una reducción drástica de las resistencias $R_1$ y $R_2$, de la capacitancia del reservorio $C_1$ y de la inertancia $L$. Posteriormente, se diseña un **controlador PIDF en lazo cerrado** que toma la respuesta fisiológica del control como referencia para regular la dinámica acelerada del caso. Los modelos se implementan y verifican de forma cruzada en MATLAB, Simulink, Simscape Electrical y Python.

> **Nota metodológica:** El modelo constituye una **analogía fenomenológica con fines estrictamente académicos y didácticos**. Los valores eléctricos utilizados ($\mathrm{k}\Omega$, $\mu\mathrm{F}$, $\mu\mathrm{H}$) operan en una escala temporal normalizada y no representan magnitudes fisiológicas absolutas ni constituyen una herramienta de diagnóstico o prescripción terapéutica.

**Palabras clave:** sistema gastrointestinal; vaciamiento gástrico; síndrome de dumping; analogía electro-hidráulica; circuito RLC de tercer orden; función de transferencia; controlador PID; MATLAB; Simulink; Simscape Electrical; Python.

[Volver al contenido](#contenido)

## Objetivo del proyecto

### Objetivo general

Formular el modelo matemático y el circuito eléctrico equivalente de tercer orden de la dinámica gastroduodenal, simular su respuesta temporal ante una entrada escalón desplazado en condiciones fisiológicas normales (**Control**) y de vaciamiento gástrico rápido por **síndrome de dumping (Caso)**, y diseñar un controlador PID en lazo cerrado que aproxime la dinámica del caso a la respuesta de referencia del individuo sano, verificando la consistencia entre plataformas computacionales.

### Objetivos específicos

* Establecer la correspondencia biofísica y fenomenológica entre las estructuras de la unidad gastroduodenal y los elementos pasivos de la red $R_1$-$L$-$C_1$-$R_2$-$C_2$.

* Formular el sistema de ecuaciones integro-diferenciales mediante las leyes de Kirchhoff y derivar las funciones de transferencia de tercer orden $H_{\mathrm{control}}(s)$ y $H_{\mathrm{caso}}(s)$.

* Determinar analíticamente la ganancia en estado estacionario, el error en estado estacionario ($e_{ss}$) y la ubicación de los polos en el plano complejo $s$ para evaluar la estabilidad en lazo abierto.

* Justificar la selección de la señal de entrada escalón desplazado $V_e(t) = u(t - 1)$ frente a otras señales estándar de excitación.

* Implementar y verificar de manera cruzada el modelo en Simulink (ecuaciones integro-diferenciales y función de transferencia), Simscape Electrical (circuito físico), MATLAB (`.mlx`) y Python (`.py`).

* Sintonizar un controlador PIDF mediante la herramienta `Tune` de Simulink para minimizar $e(t) = V_{s,\mathrm{control}}(t) - V_{s,\mathrm{caso}}(t)$ e interpretar fisiológicamente la acción de control.

* Documentar el desarrollo completo, el ensayo gráfico, las evidencias computacionales y la declaración de uso de LLM en un repositorio reproducible de GitHub.

[Volver al contenido](#contenido)

## Relación con el temario

El proyecto final integra las competencias de las cuatro unidades de la asignatura **Modelado de Sistemas Fisiológicos (IBF-1020)**:

| Unidad | Área | Contenidos aplicados en el proyecto | 
| ----- | ----- | ----- | 
| I | Sistemas de control retroalimentados | Diagramas de bloques, retroalimentación negativa, respuesta transitoria y estacionaria, análisis de error y ubicación de polos | 
| II | Modelado matemático | Analogía electro-hidráulica del sistema gastrointestinal, ecuaciones integro-diferenciales, transformada de Laplace y función de transferencia de tercer orden | 
| III | Controladores | Acciones P, I, D con filtro derivativo ($N$), diseño en lazo cerrado y sintonización mediante `PID Tuner` | 
| IV | Proyecto final | Integración de modelado fisiológico, simulación multiherramienta, interpretación clínica/terapéutica, ensayo gráfico y repositorio en GitHub | 

[Volver al contenido](#contenido)

## Sistema fisiológico y fisiopatología del síndrome de dumping

### Fisiología normal del vaciamiento gástrico (Control)

El sistema gastrointestinal (SGI) regula la ingestión, trituración mecánica, digestión enzimática y absorción de nutrientes. En condiciones fisiológicas normales:

* **Reservorio adaptativo (fundus y cuerpo gástrico):** Mediante la relajación receptiva mediada por reflejos vagales, el estómago proximal acomoda volúmenes significativos de alimento sin generar incrementos abruptos de presión intragástrica.

* **Bomba propulsiva y válvula pilórica (antro y píloro):** Las ondas peristálticas antrales trituran el quimo hasta partículas menores a $2\,\mathrm{mm}$ y lo propulsan contra el **esfínter pilórico**, que actúa como una válvula de alta resistencia hidrodinámica.

* **Regulación neurohumoral:** La tasa de vaciamiento está modulada por retroalimentación enterogástrica (colecistoquinina \[CCK\], GLP-1 y péptido YY) sensible a la osmolaridad, acidez y densidad calórica duodenal.

### Fisiopatología del síndrome de dumping (Caso)

El **síndrome de dumping** (vaciamiento gástrico rápido) es una complicación frecuente tras cirugías gástricas o bariátricas (gastrectomía parcial, piloroplastia, vagotomía o derivación gastroyeyunal) que destruyen, evaden o denervan el esfínter pilórico y reducen la capacidad de acomodación del fundus. Como resultado, el quimo hiperosmolar no digerido pasa de forma súbita y masiva hacia el intestino delgado proximal:

1. **Dumping temprano (10 a 30 min postprandial):** La llegada abrupta de solutos hiperosmolares al lumen duodenal-yeyunal genera un gradiente osmótico que secuestra fluido desde el espacio intravascular hacia la luz intestinal, provocando distensión luminal aguda, liberación de péptidos vasoactivos (neurotensina, VIP, serotonina), hipovolemia relativa, taquicardia, diaforesis y dolor abdominal.

2. **Dumping tardío (1 a 3 h postprandial):** La rápida absorción de carbohidratos simples induce hiperglucemia transitoria seguida de hiperinsulinemia reactiva, desencadenando hipoglucemia secundaria.

[Volver al contenido](#contenido)

## Analogía electro-hidráulica y parámetros del modelo

Bajo la analogía electro-hidráulica, el **voltaje (**$V$**)** equivale a la presión intraluminal o concentración osmótica, y la **corriente (**$I$**)** equivale al flujo volumétrico o tasa de transferencia del quimo.

### Topología del circuito equivalente

El circuito implementado en Simscape Electrical corresponde a una red escalera paso-bajos de tercer orden tipo $R_1$-$L$-$C_1$-$R_2$-$C_2$ excitada por una fuente de voltaje controlada $V_e(t)$, con salida $V_s(t)$ medida en los terminales del capacitor $C_2$:

```
          R1           L                 nodo Vc1         R2             nodo Vs(t)
 Ve(t) ──/\/\/───────UUUUUU─────────────────●───────────/\/\/────────────────●──────────┐
  (+)                                       │                                │          │
                                          ──┴──                            ──┴──       (V) Vs(t)
                                          ──┬── C1                         ──┬── C2     │
                                            │                                │          │
 ───────────────────────────────────────────┴────────────────────────────────┴──────────┴── GND (0 V)
```

*(Diagrama esquemático de referencia. El modelo físico completo se encuentra implementado en `sistema.slx`.)*

### Correspondencia biofísica y fenomenológica

| Componente | Función en el circuito | Proceso fisiológico asociado | Sustento de la analogía | 
| ----- | ----- | ----- | ----- | 
| **Fuente** $V_e(t)$ | Estímulo de entrada de voltaje dependiente del tiempo | Carga ingerida (precarga de presión/volumen o carga osmótica del bolo alimenticio) | **Fenomenológica:** Representa la perturbación externa que inicia el tránsito postprandial | 
| **Resistor** $R_1$ | Limita la corriente inicial que ingresa hacia la rama inductiva | Resistencia de entrada y trituración mecánica en el cuerpo/antro gástrico | **Didáctica:** Agrupa la oposición mecánica inicial al avance del bolo antes del píloro | 
| **Inductor** $L$ | Se opone a variaciones bruscas de corriente ($V_L = L\,dI/dt$) | Inertancia hidráulica de la columna de quimo ($L = \rho l / A$) y retardo peristáltico inicial | **Biofísica parcial:** En flujos viscosos con bajo número de Reynolds la inercia es mínima; aquí modela el retardo de fase inicial | 
| **Capacitor** $C_1$ | Almacena carga eléctrica en el nodo intermedio ($I_{C1} = C_1\,dV_{C1}/dt$) | Distensibilidad (*compliance*, $C = \Delta V / \Delta P$) y capacidad de reservorio del estómago | **Biofísica fundamentada:** La relajación receptiva gástrica almacena volumen amortiguando incrementos de presión | 
| **Resistor** $R_2$ | Controla la tasa de transferencia de carga entre $C_1$ y $C_2$ | Resistencia hidrodinámica del esfínter pilórico al vaciamiento | **Biofísica fundamentada:** Regula el gradiente de flujo entre el reservorio gástrico y el intestino proximal | 
| **Capacitor** $C_2$ | Almacena carga en el nodo de salida; determina $V_s(t)$ | Capacitancia luminal del duodeno-yeyuno proximal (distensión/carga osmótica) | **Biofísica/Fenomenológica:** $V_s(t)$ refleja la acumulación de volumen o carga osmótica en el intestino delgado | 

### Parámetros heurísticos para los escenarios Control y Caso

Los valores de los componentes fueron seleccionados de forma heurística para reproducir cualitativamente las diferencias dinámicas entre el sujeto sano y el paciente con síndrome de dumping:

| Componente | Control (Sano) | Caso (Dumping) | Variación | Interpretación fisiopatológica | 
| ----- | ----- | ----- | ----- | ----- | 
| $R_1$ | $15\,\mathrm{k}\Omega$ | $500\,\Omega$ | $-96.7\,\%$ | Pérdida de resistencia mecánica antral / tránsito acelerado | 
| $R_2$ | $20\,\mathrm{k}\Omega$ | $1\,\mathrm{k}\Omega$ | $-95.0\,\%$ | Abolición o evasión de la resistencia restrictiva del esfínter pilórico | 
| $C_1$ | $10\,\mu\mathrm{F}$ | $4.7\,\mu\mathrm{F}$ | $-53.0\,\%$ | Reducción del volumen del reservorio gástrico y pérdida de relajación receptiva (vagotomía/resección) | 
| $C_2$ | $10\,\mu\mathrm{F}$ | $10\,\mu\mathrm{F}$ | $0.0\,\%$ | Distensibilidad intrínseca basal de la pared duodenal-yeyunal receptora | 
| $L$ | $100\,\mu\mathrm{H}$ | $20\,\mu\mathrm{H}$ | $-80.0\,\%$ | Disminución de la inertancia del bolo, eliminando el retardo inercial en el arranque del vaciamiento | 

[Volver al contenido](#contenido)

## Análisis matemático del circuito

### 1. Ecuaciones integro-diferenciales (Leyes de Kirchhoff)

Definiendo $I_1(t)$ como la corriente de la malla de entrada (a través de $R_1$ y $L$), $I_2(t)$ como la corriente a través de $R_2$, $V_{C1}(t)$ como el voltaje en el capacitor $C_1$ y $V_s(t) = V_{C2}(t)$ como el voltaje de salida en $C_2$:

* **Ley de Voltajes de Kirchhoff (malla 1):**

$$
V_e(t) = R_1 I_1(t) + L \frac{dI_1(t)}{dt} + V_{C1}(t)
$$

* **Ley de Corrientes de Kirchhoff (nodo** $C_1$**):**

$$
I_1(t) = C_1 \frac{dV_{C1}(t)}{dt} + I_2(t), \qquad \text{donde } I_2(t) = \frac{V_{C1}(t) - V_s(t)}{R_2}
$$

* **Ley de Corrientes de Kirchhoff (nodo de salida** $C_2$**):**

$$
I_2(t) = C_2 \frac{dV_s(t)}{dt} \implies V_s(t) = \frac{1}{C_2} \int_0^t \frac{V_{C1}(\tau) - V_s(\tau)}{R_2}\,d\tau
$$

### 2. Función de transferencia general

Aplicando la transformada de Laplace con condiciones iniciales nulas y resolviendo el sistema algebraico de nodos/mallas se obtiene la función de transferencia de **tercer orden** (debido a los tres elementos almacenadores de energía $L$, $C_1$ y $C_2$):

$$
\boxed{H(s) = \frac{V_s(s)}{V_e(s)} = \frac{1}{a_3 s^3 + a_2 s^2 + a_1 s + a_0}}
$$

donde los coeficientes del polinomio característico son:

* $a_3 = L C_1 R_2 C_2$

* $a_2 = R_1 C_1 R_2 C_2 + L C_1 + L C_2$

* $a_1 = R_1 C_1 + R_1 C_2 + R_2 C_2$

* $a_0 = 1$

### 3. Funciones de transferencia particulares (Control y Caso)

Sustituyendo los valores numéricos de cada escenario:

* **Escenario Control (individuo sano):**

$$
H_{\mathrm{control}}(s) = \frac{1}{2\times 10^{-10}\,s^3 + 3\times 10^{-5}\,s^2 + 0.50\,s + 1}
$$

* **Escenario Caso (síndrome de dumping):**

$$
H_{\mathrm{caso}}(s) = \frac{1}{9.4\times 10^{-13}\,s^3 + 2.350294\times 10^{-7}\,s^2 + 0.01735\,s + 1}
$$

[Volver al contenido](#contenido)

## Error en estado estacionario y estabilidad

### Ganancia y error en estado estacionario

Para una entrada escalón unitario desplazado $V_e(t) = u(t - 1)$, cuya transformada de Laplace es $V_e(s) = \frac{e^{-s}}{s}$, la aplicación del teorema del valor final entrega:

$$
V_s(\infty) = \lim_{s \to 0} s \, H(s) \frac{e^{-s}}{s} = H(0) = 1
$$

$$
e_{ss} = 1 - H(0) = 0
$$

Ante una carga sostenida en estado estacionario, ambos sistemas convergen a $V_s(\infty) = 1\,\mathrm{V}$ (ganancia unitaria en DC), indicando que la totalidad de la carga ingerida eventualmente transita hacia el intestino delgado. Sin embargo, la **velocidad de transición** difiere en más de un orden de magnitud.

### Localización de polos, constantes de tiempo y estabilidad en lazo abierto

| Escenario | Polos del sistema ($\mathrm{rad/s}$) | Constante de tiempo dominante ($\tau_{\mathrm{dom}}$) | Tiempo de subida ($t_r$, 10–90 %) | Tiempo de establecimiento ($\Delta t_s$, criterio 2 %) | Régimen y estabilidad | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **Control** | $s_1 \approx -2.0002$<br>$s_2 \approx -1.4999 \times 10^5$<br>$s_3 \approx -1.5000 \times 10^8$ | $\approx 0.50\,\mathrm{s}$ | $\approx 1.10\,\mathrm{s}$ | $\approx 1.96\,\mathrm{s}$ ($t \approx 2.96\,\mathrm{s}$) | **Estable**, fuertemente sobreamortiguado ($\zeta > 1$), sin sobreimpulso |
| **Caso** | $s_1 \approx -57.638$<br>$s_2 \approx -2.500 \times 10^5$<br>$s_3 \approx -2.500 \times 10^8$ | $\approx 0.0174\,\mathrm{s}$ | $\approx 0.038\,\mathrm{s}$ | $\approx 0.068\,\mathrm{s}$ ($t \approx 1.07\,\mathrm{s}$) | **Estable**, fuertemente sobreamortiguado ($\zeta > 1$), vaciamiento abrupto |

* **Estabilidad BIBO:** Todos los polos de $H_{\mathrm{control}}(s)$ y $H_{\mathrm{caso}}(s)$ son **reales y estrictamente negativos** ($\mathrm{Re}(s_i) < 0$), por lo que ambos sistemas son estables en lazo abierto y satisfacen el criterio de Routh-Hurwitz ($a_3, a_2, a_1, a_0 > 0$ y $a_2 a_1 > a_3 a_0$).

* **Ausencia de oscilaciones:** Dado que los polos son reales distintos, ninguna respuesta presenta sobreimpulso ($M_p = 0\,\%$), lo cual es fisiológicamente coherente porque la presión intraluminal intestinal no oscila por encima de la presión impulsora gástrica durante el vaciamiento pasivo.

* **Efecto de la patología:** La reducción simultánea de $R_1$, $R_2$ y $C_1$ desplaza el polo dominante desde $s_1 \approx -2.0\,\mathrm{rad/s}$ hasta $s_1 \approx -57.64\,\mathrm{rad/s}$, reduciendo el tiempo de establecimiento en **más del 96 %** (de $\sim 1.96\,\mathrm{s}$ a $\sim 0.068\,\mathrm{s}$).

[Volver al contenido](#contenido)

## Señal de entrada y condiciones de simulación

### Evaluación comparativa de señales de excitación

| Señal de entrada | Ventajas analíticas y fisiológicas | Limitaciones en el modelo | 
| ----- | ----- | ----- | 
| **Escalón desplazado** *(Seleccionada)* | Permite evaluar directamente constantes de tiempo, tiempo de subida, establecimiento y estado estacionario sin efectos de corte prematuro | Asume un aporte continuo sostenido, sin representar el agotamiento finito de una ingesta | 
| **Pulso rectangular** | Representa fisiológicamente una comida de duración finita, mostrando llenado y vaciamiento posterior | Requiere ajustar la duración del pulso respecto a $\tau$ para observar el régimen estacionario | 
| **Sinusoidal** | Útil para respuesta en frecuencia y ondas peristálticas rítmicas ($\sim 3\,\mathrm{ciclos/min}$) | Una red pasiva no modela la actividad marcapasos de las células intersticiales de Cajal ni admite voltajes negativos | 
| **Rampa** | Modela infusión enteral lenta con incremento lineal de carga | No reproduce la llegada aguda del bolo alimenticio que desencadena el síndrome de dumping | 
| **Pseudoaleatoria** | Excita múltiples frecuencias para identificación de sistemas | Carece de interpretación fisiológica directa en la digestión postprandial | 

### Definición de la señal seleccionada

Se utiliza un **escalón unitario desplazado** en $t_0 = 1\,\mathrm{s}$:

$$
V_e(t) = A \cdot u(t - t_0) = \begin{cases} 0\,\mathrm{V}, & t < 1\,\mathrm{s} \\ 1\,\mathrm{V}, & t \ge 1\,\mathrm{s} \end{cases}
$$

* **Amplitud (**$A = 1\,\mathrm{V}$**):** Valor normalizado adimensional que representa el $100\,\%$ de la carga osmótica/volumétrica de una ingesta estándar.

* **Desplazamiento (**$t_0 = 1\,\mathrm{s}$**):** Permite verificar la línea base en reposo ($V_s(t) = 0\,\mathrm{V}$) antes de la ingesta.

* **Ventana temporal (**$0 \le t \le 10\,\mathrm{s}$**):** Tiempo normalizado de simulación equivalente fenomenológicamente a una ventana de observación postprandial de $0$ a $120\,\mathrm{min}$.

* **Solver numérico:** `ode15s` (solver rígido de paso variable en Simulink) debido a la separación de órdenes de magnitud entre los polos rápidos ($10^5$–$10^8\,\mathrm{rad/s}$) y el polo dominante ($2$–$57\,\mathrm{rad/s}$).

[Volver al contenido](#contenido)

## Implementación en MATLAB, Simulink y Simscape

El entorno computacional se articula mediante el modelo de Simulink `sistema.slx` y el script/cuaderno de MATLAB, evaluando tres representaciones equivalentes para cada escenario:

1. **Circuito físico en Simscape Electrical:** Implementación directa de los componentes $R_1$, $L$, $C_1$, $R_2$, $C_2$, referencia eléctrica (`Solver Configuration` con $f(x)=0$), fuente controlada de voltaje $V_e(t)$ y sensor de voltaje $V_s(t)$.

2. **Función de transferencia en Simulink:** Bloques `Transfer Fcn` con los coeficientes analíticos de $H_{\mathrm{control}}(s)$ y $H_{\mathrm{caso}}(s)$.

3. **Ecuaciones integro-diferenciales en Simulink:** Diagrama de bloques de suma, ganancia e integración que resuelve explícitamente las leyes de Kirchhoff.

El script de MATLAB ejecuta el modelo `sistema.slx`, extrae al *Workspace* las señales $V_e(t)$, $V_{s,\mathrm{control}}(t)$, $V_{s,\mathrm{caso}}(t)$ y $V_{s,\mathrm{PID}}(t)$, y exporta la gráfica comparativa en formato vectorial (`Caso_matlab.pdf`).

[Volver al contenido](#contenido)

## Control en lazo cerrado y sintonización PID

Para corregir el vaciamiento gástrico acelerado del escenario **Caso** y aproximar su curva de tránsito duodenal a la del individuo sano (**Control**), se implementa un lazo de retroalimentación negativa unitaria tomando $V_{s,\mathrm{control}}(t)$ como señal de referencia:

$$
e(t) = V_{s,\mathrm{control}}(t) - V_{s,\mathrm{caso}}(t)
$$

Se emplea un controlador **PID con filtro derivativo (PIDF)** en forma paralela:

$$
C(s) = k_P + \frac{k_I}{s} + k_D \frac{N}{1 + N/s}
$$

### Parámetros sintonizados mediante `PID Tuner` (Simulink)

| Parámetro / Métrica de desempeño | Valor sintonizado (`Tuned` / `Block`) | 
| ----- | ----- | 
| **Estructura del controlador** | `PIDF` (Paralelo, dominio continuo) | 
| **Ganancia Proporcional (**$k_P$**)** | `28.6875` | 
| **Ganancia Integral (**$k_I$**)** | `4540.9664` | 
| **Ganancia Derivativa (**$k_D$**)** | `0.040681` | 
| **Coeficiente de filtro derivativo (**$N$**)** | `192950.3519` | 
| **Tiempo de subida (Rise time)** | `0.00123 s` ($1.23\,\mathrm{ms}$) | 
| **Tiempo de establecimiento (Settling time)** | `0.0102 s` ($10.2\,\mathrm{ms}$) | 
| **Sobreimpulso (Overshoot)** | `4.18 %` | 
| **Valor pico (Peak)** | `1.04` | 
| **Margen de ganancia (Gain margin)** | `83.2 dB @ 2.2e+06 rad/s` | 
| **Margen de fase (Phase margin)** | `90 deg @ 1.69e+03 rad/s` | 
| **Estabilidad en lazo cerrado** | `Stable` | 

[Volver al contenido](#contenido)

## Interpretación fisiológica del sistema de control

En el contexto del proyecto, el lazo cerrado con el controlador PIDF representa conceptualmente una **estrategia de regulación terapéutica o moduladora del tránsito gastroduodenal**:

* **Variable fisiológica regulada:** La tasa de acumulación osmótica/volumétrica en el duodeno-yeyuno proximal ($V_s(t)$), modulando la presión efectiva de vaciamiento aplicada sobre la unión gastroduodenal alterada.

* **Analogía terapéutica:** La acción del controlador equivale fenomenológicamente a intervenciones clínicas empleadas en el manejo del síndrome de dumping, tales como:

  * **Modulación farmacológica:** Administración de análogos de somatostatina (octreótida) o inhibidores de $\alpha$-glucosidasa (acarbosa), que retardan el vaciamiento gástrico, reducen la liberación de péptidos vasoactivos y amortiguan el pico osmótico/glucémico.

  * **Intervención dietético-mecánica:** Incremento de la viscosidad del bolo alimenticio mediante fibra soluble (pectina, goma guar) y fraccionamiento de ingestas, lo que restaura artificialmente la resistencia hidrodinámica perdida tras la cirugía.

* **Diferencia frente a la fisiología real:** Mientras que el controlador PIDF calcula continuamente una señal de error instantánea y modula la entrada $u(t)$ de forma lineal, los fármacos y medidas dietéticas modifican de manera gradual y no lineal los parámetros intrínsecos del tracto (viscosidad y tono hormonal) sin retroalimentación instantánea de alta frecuencia.

[Volver al contenido](#contenido)

## Reproducción en Python

De forma independiente a MATLAB/Simulink, se implementa el modelo matemático en **Python** (utilizando `numpy`, `scipy.signal`, `control` y `matplotlib`):

1. Definición del vector temporal $t \in [0, 10]\,\mathrm{s}$ con alta resolución temporal para resolver los modos rápidos del sistema.

2. Construcción de las funciones de transferencia de tercer orden $H_{\mathrm{control}}(s)$ y $H_{\mathrm{caso}}(s)$.

3. Simulación de la respuesta forzada ante el escalón desplazado $V_e(t) = u(t - 1)$ en lazo abierto para ambos escenarios.

4. Implementación del controlador $C(s)$ con las ganancias $k_P = 28.6875$, $k_I = 4540.9664$, $k_D = 0.040681$ y $N = 192950.3519$, formando el sistema en lazo cerrado que sigue la trayectoria $V_{s,\mathrm{control}}(t)$.

5. Exportación de la figura comparativa en formato vectorial (`Caso_python.pdf`) bajo la misma convención visual que MATLAB.

[Volver al contenido](#contenido)

## Resultados y verificación cruzada

En las simulaciones generadas tanto en MATLAB/Simulink (`Caso_matlab.pdf`) como en Python (`Caso_python.pdf`) se observa:

* **Entrada** $V_e(t)$ **(línea negra discontinua):** Escalón unitario aplicado en $t = 1\,\mathrm{s}$.

* **Control** $V_{s,\mathrm{control}}(t)$ **(línea azul sólida):** Ascenso suave y gradual tras $t = 1\,\mathrm{s}$, alcanzando el $98\,\%$ de su valor estacionario alrededor de $t \approx 3.0\,\mathrm{s}$ ($\Delta t_s \approx 2.0\,\mathrm{s}$), reflejando un vaciamiento gástrico fisiológico dosificado.

* **Caso en lazo abierto** $V_{s,\mathrm{caso}}(t)$ **(línea azul claro discontinua):** Transición casi vertical en $t = 1\,\mathrm{s}$ que alcanza el estado estacionario en menos de $0.1\,\mathrm{s}$, reproduciendo el vertido súbito característico del síndrome de dumping.

* **Caso controlado** $PID(t)$ **(línea verde punteada):** Superposición exacta sobre la curva de referencia $V_{s,\mathrm{control}}(t)$ durante todo el intervalo $[0, 10]\,\mathrm{s}$, eliminando el salto abrupto del vaciamiento rápido y restaurando la dinámica amortiguada del individuo sano.

| Plataforma / Representación | $V_s(\infty)$ Control | $V_s(\infty)$ Caso | $\Delta t_s$ Control | $\Delta t_s$ Caso | Seguimiento $PID(t)$ vs. Control | Archivo de evidencia | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| **Analítico (Laplace)** | $1.00\,\mathrm{V}$ | $1.00\,\mathrm{V}$ | $1.96\,\mathrm{s}$ | $0.068\,\mathrm{s}$ | Error estacionario nulo ($e_{ss} = 0$) | `Avance 1 de proyecto MSF.pdf` | 
| **Simscape Electrical / Simulink** | $1.00\,\mathrm{V}$ | $1.00\,\mathrm{V}$ | $\approx 2.00\,\mathrm{s}$ | $< 0.10\,\mathrm{s}$ | Convergencia exacta sin sobreimpulso | `sistema.slx` | 
| **MATLAB (.mlx)** | $1.00\,\mathrm{V}$ | $1.00\,\mathrm{V}$ | $\approx 2.00\,\mathrm{s}$ | $< 0.10\,\mathrm{s}$ | Superposición total sobre $V_{s,\mathrm{control}}(t)$ | `Caso_matlab.pdf` | 
| **Python (.py)** | $1.00\,\mathrm{V}$ | $1.00\,\mathrm{V}$ | $\approx 2.00\,\mathrm{s}$ | $< 0.10\,\mathrm{s}$ | Concordancia numérica total con MATLAB | `Caso_python.pdf` | 

[Volver al contenido](#contenido)

## Diagrama biológico

El diagrama fisiológico elaborado en **BioRender.com** ilustra la correspondencia anatómica y funcional entre cada segmento del tracto gastroduodenal y los parámetros del circuito equivalente en los escenarios Control y Caso:

![Diagrama fisiológico del vaciamiento gástrico y síndrome de dumping](Diagrama%20fisiologico_2.jpg)

* **Ingesta / Bolo alimenticio —** $V_e(t)$**:** Carga ingerida (presión/volumen o carga osmótica inicial).

* **Esófago / Tránsito gástrico inicial —** $R_1$**:** Resistencia de entrada y trituración en el cuerpo/antro gástrico ($15\,\mathrm{k}\Omega$ Control vs. $500\,\Omega$ Caso).

* **Estómago (Reservorio) —** $C_1$**:** Distensibilidad (*compliance*) y capacidad de almacenamiento del fundus/cuerpo ($10\,\mu\mathrm{F}$ Control vs. $4.7\,\mu\mathrm{F}$ Caso).

* **Contenido gástrico en movimiento —** $L$**:** Inertancia hidráulica de la columna de quimo y retardo peristáltico ($100\,\mu\mathrm{H}$ Control vs. $20\,\mu\mathrm{H}$ Caso).

* **Esfínter pilórico —** $R_2$**:** Resistencia hidrodinámica al vaciamiento gastroduodenal ($20\,\mathrm{k}\Omega$ Control vs. $1\,\mathrm{k}\Omega$ Caso).

* **Duodeno-yeyuno proximal —** $C_2$ **y** $V_s(t)$**:** Capacitancia luminal ($10\,\mu\mathrm{F}$) y señal de salida de carga osmótica/volumétrica hacia el tránsito intestinal.

[Volver al contenido](#contenido)

## Flujo de trabajo

```mermaid
flowchart TD
    A[Seleccion del sistema gastrointestinal y sindrome de dumping] --> B[Revision fisiopatologica y uso guiado de LLM]
    B --> C[Analogia electro-hidraulica R1-L-C1-R2-C2]
    C --> D[Definicion heuristica de parametros: Control vs Caso]
    D --> E[Leyes de Kirchhoff y funcion de transferencia de 3er orden Hs]
    E --> F[Analisis de polos, estabilidad BIBO y error ess]
    F --> G[Implementacion en Simulink y Simscape Electrical]
    G --> H[Simulacion en lazo abierto ante escalon desplazado Ve]
    H --> I[Diseno en lazo cerrado y sintonizacion PIDF con Tune]
    I --> J[Ejecucion en MATLAB y exportacion Caso_matlab.pdf]
    I --> K[Reproduccion independiente en Python y Caso_python.pdf]
    J --> L[Verificacion cruzada de resultados e interpretacion fisiologica]
    K --> L
    L --> M[Ensayo grafico, CITATION.cff y documentacion en GitHub]
```

[Volver al contenido](#contenido)

## Declaración del uso de LLM

En cumplimiento con los lineamientos del Capítulo 6 del syllabus de la asignatura:

1. **Herramienta utilizada:** Modelo de lenguaje de gran escala (LLM) como asistente de apoyo conceptual en la etapa inicial del proyecto.

2. **Finalidad y actividades realizadas:**

   * Síntesis fisiopatológica del vaciamiento gástrico normal y de las fases temprana y tardía del síndrome de dumping postquirúrgico.

   * Estructuración de la correspondencia biofísica y fenomenológica entre la red eléctrica $R_1$-$L$-$C_1$-$R_2$-$C_2$ y la unidad gastroduodenal.

   * Análisis comparativo de señales estándar de excitación (escalón, pulso, rampa, sinusoidal y pseudoaleatoria) para justificar el uso del escalón desplazado $V_e(t) = u(t-1)$.

   * Sugerencia inicial de fuentes bibliográficas especializadas en gastroenterología y fisiología médica.

3. **Verificación bibliográfica:** Todas las referencias sugeridas fueron verificadas manualmente por los integrantes del equipo en bases de datos editoriales (DOI, autores, revista y año) antes de su incorporación.

4. **Autoría técnica:** La formulación de las ecuaciones integro-diferenciales, la derivación algebraica de la función de transferencia $H(s)$, el cálculo de polos y error en estado estacionario, la construcción de los diagramas en Simulink/Simscape Electrical (`sistema.slx`), la sintonización del controlador PIDF, la programación en MATLAB y Python, así como el análisis e interpretación final de resultados fueron realizados íntegramente por los integrantes del equipo.

[Volver al contenido](#contenido)

## Limitaciones, discusión y conclusiones

### Limitaciones del modelo

* **Linealidad e invarianza en el tiempo (LTI):** El circuito mantiene $R_2$ y $C_1$ constantes, omitiendo la retroalimentación neurohumoral no lineal mediada por CCK, GLP-1 y péptido YY que incrementa dinámicamente la resistencia pilórica ante nutrientes duodenales.

* **Ausencia de motilidad activa:** Una red puramente pasiva no modela las contracciones peristálticas fásicas activas de la bomba antral.

* **Alcance unicompartimental de salida:** El modelo describe la transferencia mecánica/osmótica inicial hacia el duodeno-yeyuno ($V_s(t)$), sin acoplar los compartimentos de desplazamiento hídrico intravascular (hipovolemia del dumping temprano) ni la dinámica glucosa-insulina (hipoglucemia reactiva del dumping tardío).

* **Escala temporal normalizada:** Las constantes de tiempo simuladas ($0.50\,\mathrm{s}$ vs. $0.017\,\mathrm{s}$) representan dinámicas relativas escaladas respecto a los tiempos fisiológicos reales (decenas de minutos).

### Discusión y conclusiones

El modelado mediante una red escalera electro-hidráulica de tercer orden ($R_1$-$L$-$C_1$-$R_2$-$C_2$) permite reproducir de manera clara y cuantitativa la pérdida de capacidad de reservorio gástrico ($C_1$) y de resistencia del esfínter pilórico ($R_1$, $R_2$) características del síndrome de dumping. La reducción simultánea de estos parámetros disminuye el tiempo de establecimiento en más del $96\,\%$, transformando un vaciamiento gradual y amortiguado (Control) en un vertido casi instantáneo (Caso).

La incorporación de un controlador **PIDF** en lazo cerrado ($k_P = 28.6875$, $k_I = 4540.9664$, $k_D = 0.040681$, $N = 192950.3519$) logra compensar la pérdida de resistencia pilórica y compliancia fúndica, obligando a la respuesta del paciente a seguir fielmente la trayectoria fisiológica de referencia sin presentar sobreimpulso ni inestabilidad. Finalmente, la concordancia exacta entre las simulaciones en MATLAB/Simulink, Simscape Electrical y Python valida la consistencia matemática y numérica del modelo desarrollado.

[Volver al contenido](#contenido)

## Estructura del repositorio

```
.
├── README.md                        # Reporte técnico principal del proyecto final
├── CITATION.cff                     # Metadatos de citación del equipo y repositorio
├── LICENSE                          # Licencia del repositorio
├── Avance 1 de proyecto MSF.pdf     # Bitácora, marco teórico, analogía y desarrollo analítico
├── Caso_matlab.pdf                  # Gráfica comparativa generada en MATLAB
├── Caso_python.pdf                  # Gráfica comparativa generada en Python
├── Controlador PID.jpg              # Evidencia de sintonización en PID Tuner (Simulink)
├── Diagrama fisiologico_2.jpg       # Diagrama anatómico-funcional elaborado en BioRender
├── Ensayo_grafico.pdf               # Ensayo gráfico de divulgación del proyecto
├── sistema.slx                      # Modelo en Simulink y Simscape Electrical
├── proyecto_msf.mlx                 # Cuaderno computacional en MATLAB
└── proyecto_msf.py                  # Script de simulación independiente en Python
```

*(Nota: Ajustar los nombres exactos de los archivos `.mlx`, `.py` y del ensayo gráfico si difieren en el repositorio final.)*

[Volver al contenido](#contenido)

## Requisitos y reproducibilidad

### Software y herramientas requeridas

* **MATLAB** con **Simulink**, **Control System Toolbox** y **Simscape Electrical**.

* **Python 3.x** (ejecutado en Visual Studio Code) con las bibliotecas `numpy`, `scipy`, `control` y `matplotlib`.

* **BioRender** para la edición del diagrama fisiológico.

* **Git / GitHub** para control de versiones y publicación.

### Instrucciones de ejecución

1. Clonar este repositorio o abrirlo directamente en **MATLAB Online**.

2. Abrir y ejecutar el cuaderno de MATLAB (`.mlx`), el cual carga automáticamente el modelo `sistema.slx`, simula los escenarios Control, Caso en lazo abierto y Caso controlado con PIDF en $t \in [0, 10]\,\mathrm{s}$ (solver `ode15s`), y exporta `Caso_matlab.pdf`.

3. Para reproducir los resultados de forma independiente en Python, instalar las dependencias (`pip install numpy scipy control matplotlib`) y ejecutar el script `.py` para generar `Caso_python.pdf`.

[Volver al contenido](#contenido)

## Referencias

1. Tack, J., Arts, J., Caenepeel, P., De Wulf, D., & Bisschops, R. (2009). Pathophysiology, diagnosis and management of postoperative dumping syndrome. *Nature Reviews Gastroenterology & Hepatology*, 6(10), 583–590. https://doi.org/10.1038/nrgastro.2009.148

2. van Beek, A. P., Emous, M., Laville, M., & Tack, J. (2017). Dumping syndrome after esophageal, gastric or bariatric surgery: pathophysiology, diagnosis, and management. *Obesity Reviews*, 18(1), 68–85. https://doi.org/10.1111/obr.12467

3. Hall, J. E., & Hall, M. E. (2021). *Guyton y Hall. Tratado de fisiología médica* (14.ª ed.). Elsevier Health Sciences.

4. Bronzino, J. D., & Peterson, D. R. (Eds.). (2014). *The Biomedical Engineering Handbook* (4th ed.). CRC Press. https://doi.org/10.1201/b15482

5. Camilleri, M. (2019). Gastrointestinal motility disorders in neurologic disease. *Journal of Clinical Investigation*, 129(8), 3026–3033. https://doi.org/10.1172/JCI127967

6. Khoo, M. C. K. (2018). *Physiological Control Systems: Analysis, Simulation, and Estimation* (2nd ed.). IEEE Press.

7. Ogata, K. (2010). *Ingeniería de Control Moderna* (5.ª ed.). Pearson Educación.

8. Valle, P. A. (2026). *Syllabus para Modelado de Sistemas Fisiológicos \[IBF-1020\]*. Tecnológico Nacional de México / Instituto Tecnológico de Tijuana, Tijuana, B. C., México.

## Uso académico

Este repositorio constituye evidencia académica del **Proyecto Final** de la asignatura **Modelado de Sistemas Fisiológicos (IBF-1020)** en el Tecnológico Nacional de México / Instituto Tecnológico de Tijuana. Todos los modelos, parámetros normalizados y simulaciones tienen fines exclusivamente educativos y de investigación formativa.
