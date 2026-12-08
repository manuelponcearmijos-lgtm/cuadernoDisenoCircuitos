<div align="center">

<sub>📓 CUADERNO DE APUNTES · DISEÑO DE CIRCUITOS · SEGUNDO CICLO</sub>

# 🔌 UNIDAD 2 🔌

## ⚡ Circuitos Combinacionales ⚡

![Unidad](https://img.shields.io/badge/UNIDAD-2-0078D4?style=for-the-badge)
![Semanas](https://img.shields.io/badge/SEMANAS-5-00BFFF?style=for-the-badge)
![Tema](https://img.shields.io/badge/ELECTRÓNICA-DIGITAL-7B2CBF?style=for-the-badge)

![MUX](https://img.shields.io/badge/Multiplexores-FF8C00?style=flat-square)
![DEMUX](https://img.shields.io/badge/Demultiplexores-0078D4?style=flat-square)
![Decodificadores](https://img.shields.io/badge/Decodificadores-7B2CBF?style=flat-square)
![Codificadores](https://img.shields.io/badge/Codificadores-2EA043?style=flat-square)
![Latches](https://img.shields.io/badge/Latches_SR_·_D-D73A49?style=flat-square)
![Reloj](https://img.shields.io/badge/Reloj_NE555-30363D?style=flat-square)

<sub>Manuel Alejandro Ponce Armijos · Universidad Nacional de Loja · Septiembre 2026 – marzo 2027</sub>

</div>

---

<a id="indice"></a>

## 📑 Índice

| Semana | Tema | Resumen | Ir |
|:---:|---|---|:---:|
| 1 | Multiplexores, demultiplexores, codificadores y decodificadores | Bloques combinacionales que seleccionan, reparten, activan y codifican señales. | [▶️ Semana 1](#semana-1) |
| 2 | Latches y señal de reloj | Realimentación como memoria, latches SR y D, reloj y generador NE555. | [▶️ Semana 2](#semana-2) |
| 3 | Próximamente | Se añadirá a medida que avance el ciclo. | — |
| 4 | Próximamente | Se añadirá a medida que avance el ciclo. | — |
| 5 | Próximamente | Se añadirá a medida que avance el ciclo. | — |
| — | Conclusión de la unidad | Se redactará al finalizar la unidad. | [▶️ Conclusión](#conclusion) |

### 🗺️ Ruta de la unidad

```mermaid
flowchart LR
    S1["🔀 Semana 1<br/>MUX, DEMUX,<br/>codificadores"] --> S2["⏱️ Semana 2<br/>Latches y reloj"]
    S2 --> S3["⏳ Semanas 3–5<br/>Próximamente"]
    classDef s1 fill:#FF8C00,stroke:#B35F00,color:#ffffff
    classDef s2 fill:#D73A49,stroke:#8E1F2A,color:#ffffff
    classDef pronto fill:#8B949E,stroke:#57606A,color:#ffffff
    class S1 s1
    class S2 s2
    class S3 pronto
```

> [!TIP]
> 💡 **Tip:** cada semana está plegada. Haz clic en **«Ver apuntes»** para desplegarla.

---

<a id="semana-1"></a>

## 🔀 Semana 1 · Multiplexores, demultiplexores, codificadores y decodificadores

<p align="center">
  <img src="https://img.shields.io/badge/SEMANA-1-FF8C00?style=for-the-badge" alt="Semana 1">
  <img src="https://img.shields.io/badge/TEMA-MUX_·_DEMUX_·_ENCODER_·_DECODER-30363D?style=for-the-badge" alt="Tema">
</p>

<details>
<summary><b>📖 Ver apuntes de la Semana 1</b></summary>

### 📌 Definición

Un **circuito combinacional** es aquel cuya salida depende **solo de los valores actuales de las entradas** (no tiene memoria). Los cuatro bloques de esta semana son circuitos combinacionales de mediana escala (MSI) que se usan constantemente en diseño digital:

| Bloque | Qué hace | Entradas → Salidas |
|---|---|---|
| **Multiplexor (MUX)** | **Elige** una de varias entradas de datos y la lleva a una única salida. | $2^n$ datos + $n$ selección → 1 |
| **Demultiplexor (DEMUX)** | **Reparte** un único dato hacia una de varias salidas. | 1 dato + $n$ selección → $2^n$ |
| **Decodificador** | **Activa una sola salida** según el código binario de la entrada. | $n$ → $2^n$ |
| **Codificador** | Entrega el **código binario** de la entrada que está activa. | $2^n$ → $n$ |

```mermaid
flowchart TD
    Q{"¿Qué necesito?"}
    Q --> A["Elegir 1 de 2ⁿ datos"] --> MUX["🔀 Multiplexor"]
    Q --> B["Enviar 1 dato a 1 de 2ⁿ destinos"] --> DEMUX["📤 Demultiplexor"]
    Q --> C["Activar 1 de 2ⁿ líneas según un código"] --> DEC["🔓 Decodificador"]
    Q --> D["Convertir la línea activa en un código"] --> ENC["🔢 Codificador"]
    classDef mux fill:#FF8C00,stroke:#B35F00,color:#ffffff
    classDef demux fill:#0078D4,stroke:#004E8C,color:#ffffff
    classDef dec fill:#7B2CBF,stroke:#4E1A7A,color:#ffffff
    classDef enc fill:#2EA043,stroke:#1A6B2B,color:#ffffff
    classDef pregunta fill:#FFF4E5,stroke:#FF8C00,color:#000000
    class MUX mux
    class DEMUX demux
    class DEC dec
    class ENC enc
    class Q pregunta
```

---

### 🔀 1. Multiplexor (MUX)

Un MUX de $2^n$ a 1 tiene $2^n$ **entradas de datos** ($D_0 \dots D_{2^n-1}$), $n$ **líneas de selección** ($S$) y una salida $Y$. El código binario de $S$ indica qué dato pasa a la salida. Es como un **selector de canales**.

```text
 MUX 2:1                       MUX 4:1

 D0 ──┐                        D0 ──┐
      ├─[ MUX ]── Y            D1 ──┤
 D1 ──┘     │                  D2 ──┼─[ MUX ]── Y
            S                  D3 ──┘    │ │
                                        S1 S0
```

**MUX 2:1:** $Y = \overline{S}\,D_0 + S\,D_1$

**MUX 4:1:** $Y = \overline{S_1}\,\overline{S_0}\,D_0 + \overline{S_1}\,S_0\,D_1 + S_1\,\overline{S_0}\,D_2 + S_1\,S_0\,D_3$

Forma general: cada dato se multiplica por el **minitérmino** de las líneas de selección:

$$Y = \sum_{i=0}^{2^n - 1} m_i(S) \cdot D_i$$

| $S_1$ | $S_0$ | $Y$ |
|:---:|:---:|:---:|
| 0 | 0 | $D_0$ |
| 0 | 1 | $D_1$ |
| 1 | 0 | $D_2$ |
| 1 | 1 | $D_3$ |

#### ✏️ Ejemplo 1 — Implementar una función con un MUX 4:1

Implementar $F(A,B,C) = \sum m(1, 2, 6, 7)$ con **un MUX 4:1**.

**Idea:** un MUX 4:1 tiene 2 líneas de selección, pero la función tiene 3 variables. Se usan **$A$ y $B$ como selección** ($S_1 = A$, $S_0 = B$) y la variable restante $C$ entra por los **datos**.

**Paso 1 — Tabla de verdad**, agrupada por cada combinación de $A B$:

| Fila | A | B | C | F | Con $AB$ fijo, $F$ en función de $C$ | Dato |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 | $F = C$ (0 con $C=0$, 1 con $C=1$) | $D_0 = C$ |
| 1 | 0 | 0 | 1 | 1 | | |
| 2 | 0 | 1 | 0 | 1 | $F = \overline{C}$ (1 con $C=0$, 0 con $C=1$) | $D_1 = \overline{C}$ |
| 3 | 0 | 1 | 1 | 0 | | |
| 4 | 1 | 0 | 0 | 0 | $F = 0$ siempre | $D_2 = 0$ |
| 5 | 1 | 0 | 1 | 0 | | |
| 6 | 1 | 1 | 0 | 1 | $F = 1$ siempre | $D_3 = 1$ |
| 7 | 1 | 1 | 1 | 1 | | |

**Paso 2 — Conexión:**

$$D_0 = C \qquad D_1 = \overline{C} \qquad D_2 = 0 \ (\text{GND}) \qquad D_3 = 1 \ (V_{CC})$$

```text
 C  ─────────────── D0 ──┐
 C  ─[NOT]─── C̄ ─── D1 ──┤
 GND ────────────── D2 ──┼─[ MUX 4:1 ]── F
 +5V ────────────── D3 ──┘     │   │
                               A   B
                              (S1) (S0)
```

**Paso 3 — Comprobación** con $A=1$, $B=1$, $C=0$ (fila 6): selecciona $D_3 = 1$ → $F = 1$ ✅. Con $A=0$, $B=1$, $C=1$ (fila 3): selecciona $D_1 = \overline{1} = 0$ → $F = 0$ ✅.

> 💡 **Tip:** un MUX de $2^n$ entradas de datos puede implementar **cualquier función de $n+1$ variables** con a lo sumo un inversor. Con un MUX 8:1 se implementa directamente una función de 3 variables conectando 0 o 1 a cada dato.

---

### 📤 2. Demultiplexor (DEMUX)

Hace lo **contrario** del MUX: recibe **una sola entrada de datos** $D$ y la envía a **una de las $2^n$ salidas**, la que indique el código de selección. Las demás salidas quedan en 0.

```text
            ┌───────────┐
            │           ├── Y0
 D ─────────┤ DEMUX 1:4 ├── Y1
            │           ├── Y2
            │           ├── Y3
            └──┬─────┬──┘
               S1    S0
```

**Ecuaciones del DEMUX 1:4:**

$$Y_0 = D\,\overline{S_1}\,\overline{S_0} \qquad Y_1 = D\,\overline{S_1}\,S_0 \qquad Y_2 = D\,S_1\,\overline{S_0} \qquad Y_3 = D\,S_1\,S_0$$

| $S_1$ | $S_0$ | $Y_0$ | $Y_1$ | $Y_2$ | $Y_3$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | $D$ | 0 | 0 | 0 |
| 0 | 1 | 0 | $D$ | 0 | 0 |
| 1 | 0 | 0 | 0 | $D$ | 0 |
| 1 | 1 | 0 | 0 | 0 | $D$ |

> 💡 **Tip:** MUX y DEMUX se usan en pareja para **transmitir varias señales por una sola línea**: el MUX junta en el emisor y el DEMUX separa en el receptor, con las mismas líneas de selección en ambos.

---

### 🔓 3. Decodificador

Un decodificador de $n$ a $2^n$ recibe un código binario y **activa exactamente una salida**: la que corresponde al valor de la entrada. Cada salida es un **minitérmino** de las entradas.

**Decodificador 2:4 con habilitación** $E$ (*enable*):

$$Y_0 = E\,\overline{A}\,\overline{B} \qquad Y_1 = E\,\overline{A}\,B \qquad Y_2 = E\,A\,\overline{B} \qquad Y_3 = E\,A\,B$$

| $E$ | $A$ | $B$ | $Y_0$ | $Y_1$ | $Y_2$ | $Y_3$ |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | X | X | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | **1** | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | **1** | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 | **1** | 0 |
| 1 | 1 | 1 | 0 | 0 | 0 | **1** |

**Salidas activas en alto o en bajo.** En un decodificador *activo en alto* la salida seleccionada vale 1. En uno *activo en bajo* la salida seleccionada vale **0** y las demás 1. El circuito integrado típico **74138** (3:8) tiene salidas activas en bajo y tres entradas de habilitación ($E_1$ activa en alto; $\overline{E_2}$ y $\overline{E_3}$ activas en bajo): solo funciona cuando $E_1 = 1$, $\overline{E_2} = 0$ y $\overline{E_3} = 0$.

#### ✏️ Ejemplo 2 — Implementar una función con un decodificador

Implementar de nuevo $F(A,B,C) = \sum m(1, 2, 6, 7)$, ahora con un **decodificador 3:8** y una compuerta.

**Idea:** como cada salida $Y_i$ del decodificador **es** el minitérmino $m_i$, basta con **sumar (OR)** las salidas de las filas donde $F = 1$.

- **Decodificador activo en alto:**

$$F = Y_1 + Y_2 + Y_6 + Y_7 \quad \Rightarrow \quad \text{una compuerta OR de 4 entradas}$$

- **Decodificador activo en bajo (como el 74138):** las salidas están negadas ($\overline{Y_i}$), así que se usa una **NAND**, por De Morgan:

$$F = \overline{\overline{Y_1}\cdot\overline{Y_2}\cdot\overline{Y_6}\cdot\overline{Y_7}} = Y_1 + Y_2 + Y_6 + Y_7 \quad \Rightarrow \quad \text{una compuerta NAND de 4 entradas}$$

```text
            ┌────────────┐
 A ─────────┤            ├─ Y1 ──┐
 B ─────────┤ DEC 3:8    ├─ Y2 ──┤
 C ─────────┤ (act. alto)├─ Y6 ──┼─[ OR ]── F
            │            ├─ Y7 ──┘
 E = 1 ─────┤            │   (Y0, Y3, Y4, Y5 sin conectar)
            └────────────┘
```

Con un decodificador se pueden implementar **varias funciones a la vez**: cada una necesita solo su propia compuerta OR (o NAND) conectada a las salidas que le corresponden.

---

### 🔢 4. Codificador

Hace lo **contrario** del decodificador: tiene $2^n$ entradas y entrega en $n$ salidas el **código binario** de la entrada que está activa.

**Codificador 4:2 simple** (solo debe haber **una** entrada activa a la vez):

| $D_3$ | $D_2$ | $D_1$ | $D_0$ | $Y_1$ | $Y_0$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 1 | 0 | 0 |
| 0 | 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 | 1 |

$$Y_1 = D_2 + D_3 \qquad Y_0 = D_1 + D_3$$

**Problema:** si se activan dos entradas a la vez (por ejemplo $D_1$ y $D_2$), la salida es $11$, que es incorrecta. Tampoco se distingue «ninguna entrada activa» de «$D_0$ activa», porque ambas dan $00$. La solución es el **codificador con prioridad**.

#### ✏️ Ejemplo 3 — Codificador de prioridad 4:2

Si hay varias entradas activas, **gana la de mayor índice**. Se agrega una salida $V$ (*válido*) que vale 1 si **al menos una** entrada está activa.

| $D_3$ | $D_2$ | $D_1$ | $D_0$ | $Y_1$ | $Y_0$ | $V$ |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | X | X | 0 |
| 0 | 0 | 0 | 1 | 0 | 0 | 1 |
| 0 | 0 | 1 | X | 0 | 1 | 1 |
| 0 | 1 | X | X | 1 | 0 | 1 |
| 1 | X | X | X | 1 | 1 | 1 |

Las X en las **entradas** significan «no importa»: la entrada de mayor prioridad ya decidió el resultado.

**Ecuaciones** (leídas de la tabla):

$$Y_1 = D_3 + D_2 \qquad Y_0 = D_3 + \overline{D_2}\,D_1 \qquad V = D_3 + D_2 + D_1 + D_0$$

**Comprobación** con $D_1 = 1$ y $D_2 = 1$ (los demás en 0): $Y_1 = 1$, $Y_0 = 0 + \overline{1}\cdot 1 = 0$ → salida $10 = 2$ ✅ (gana $D_2$, la de mayor prioridad). Con todas las entradas en 0: $V = 0$, y las salidas $Y$ no se deben tomar en cuenta.

> 💡 **Tip:** el codificador de prioridad se usa, por ejemplo, para decidir **qué dispositivo atiende primero** cuando varios piden servicio a la vez.

---

### 🧾 Resumen comparativo

| | MUX | DEMUX | Decodificador | Codificador |
|---|:---:|:---:|:---:|:---:|
| **Entradas** | $2^n$ datos + $n$ selección | 1 dato + $n$ selección | $n$ (código) | $2^n$ (líneas) |
| **Salidas** | 1 | $2^n$ | $2^n$ | $n$ (código) |
| **Ecuación base** | $Y=\sum m_i D_i$ | $Y_i = D\,m_i$ | $Y_i = m_i$ | $Y_k = \sum D_i$ (según el bit $k$) |
| **Uso típico** | Selector de datos, implementar funciones | Repartir una señal | Direccionar, implementar funciones | Teclados, interrupciones |

> ⚠️ **Cuidado:**
> - **Decodificador ≠ DEMUX.** Un DEMUX con $D = 1$ se comporta como un decodificador, y un decodificador con la habilitación $E$ usada como dato funciona como DEMUX. Pero el DEMUX *reparte un dato* y el decodificador *convierte un código*.
> - En un decodificador **activo en bajo** la salida seleccionada es **0**, no 1: no olvides la NAND (o un inversor) al implementar funciones.
> - El codificador simple **falla** si hay más de una entrada activa: usa el de prioridad.

> 📌 **Recuerda**
> - MUX: $2^n \to 1$ (elige). DEMUX: $1 \to 2^n$ (reparte).
> - Decodificador: $n \to 2^n$, cada salida es un minitérmino. Codificador: $2^n \to n$.
> - Un MUX de $2^n$ datos implementa funciones de $n+1$ variables; un decodificador más una OR (o NAND) implementa cualquier función.
> - Codificador con prioridad + salida $V$ para saber si hay alguna entrada activa.

</details>

<p align="center">
  <a href="./Portada.md"><img src="https://img.shields.io/badge/⬅️_PORTADA-0078D4?style=for-the-badge" alt="Portada"></a>
  <a href="#indice"><img src="https://img.shields.io/badge/⬆️_VOLVER_AL_ÍNDICE-30363D?style=for-the-badge" alt="Volver al índice"></a>
  <a href="#semana-2"><img src="https://img.shields.io/badge/SEMANA_SIGUIENTE_➡️-7B2CBF?style=for-the-badge" alt="Semana siguiente"></a>
</p>

---

<a id="semana-2"></a>

## ⏱️ Semana 2 · Latches y señal de reloj

<p align="center">
  <img src="https://img.shields.io/badge/SEMANA-2-D73A49?style=for-the-badge" alt="Semana 2">
  <img src="https://img.shields.io/badge/TEMA-LATCHES_SR_·_D_·_RELOJ_NE555-30363D?style=for-the-badge" alt="Tema">
</p>

<details>
<summary><b>📖 Ver apuntes de la Semana 2</b></summary>

### 📌 Definición

Un **circuito secuencial** es aquel cuya salida depende de las entradas actuales **y del estado guardado** (tiene memoria). Es el paso siguiente a los circuitos combinacionales de la Semana 1.

**¿Por qué hace falta memoria?** Un solo **pulsador** debe encender una lámpara con la primera pulsación y apagarla con la segunda. Cada vez que se suelta el botón la entrada vuelve a ser la misma (0), pero la salida tiene que ser distinta (1 la primera vez, 0 la segunda). Una compuerta combinacional no puede hacerlo, porque su salida solo depende de la entrada presente. El circuito necesita **recordar** en qué estado estaba.

| Característica | Lógica combinacional | Lógica secuencial |
|---|---|---|
| **Ecuación** | $Y = f(X)$ | $Y = f(X, \text{estado})$ |
| **La salida depende de** | Solo las entradas actuales | Las entradas actuales y el estado guardado |
| **Memoria** | No tiene | Sí (lazos de realimentación, latches, flip‑flops) |
| **En el tiempo** | Responde directamente a la entrada | Depende de la **secuencia** de entradas |

---

### 🔁 1. Realimentación: el lazo de inversores

La memoria más simple se obtiene conectando inversores **en lazo cerrado** (la salida del último vuelve a la entrada del primero). Lo que ocurre depende de cuántos inversores haya:

```text
 Lazo PAR (2 inversores) → BIESTABLE         Lazo IMPAR (3 inversores) → OSCILADOR

   ┌──[NOT]──[NOT]──┐                          ┌──[NOT]──[NOT]──[NOT]──┐
   │  Q        Q'   │                          │                       │
   └────────────────┘                          └───────────────────────┘
```

- **Número par → biestable (memoria).** Si se supone $Q = 1$, el primer inversor da $Q' = 0$ y el segundo regenera $Q = 1$: el valor vuelto coincide con el supuesto y los inversores se sostienen mutuamente. Tiene **dos estados estables** ($Q=1, Q'=0$ y $Q=0, Q'=1$) → guarda **1 bit**.
- **Número impar → oscilador de anillo.** Si se supone un 1, después de tres inversiones vuelve un 0, que contradice el supuesto y obliga a cambiar. El cambio se repite sin fin: el circuito **nunca se estabiliza** y oscila.

> 💡 **Tip:** la frecuencia de un oscilador de anillo depende del retardo de las compuertas: con $n$ inversores, $f = \dfrac{1}{2\,n\,t_{pd}}$.

---

### 🎛️ 2. Compuertas universales como inversores controlados

El lazo de inversores guarda un bit, pero **no se puede escribir**. Para poder cambiarlo se reemplaza cada inversor por una **NOR** o una **NAND**, que tienen una segunda entrada de control:

| Compuerta | Control en reposo | Control activo |
|---|---|---|
| **NOR** | Control $= 0$ → $\text{NOR}(A, 0) = \overline{A}$ (**inversor**) | Control $= 1$ → $\text{NOR}(A, 1) = 0$ (**fuerza 0**) |
| **NAND** | Control $= 1$ → $\text{NAND}(A, 1) = \overline{A}$ (**inversor**) | Control $= 0$ → $\text{NAND}(A, 0) = 1$ (**fuerza 1**) |

Por eso el latch con NOR se controla con **1** (activo en alto) y el latch con NAND con **0** (activo en bajo).

---

### 🔒 3. Latch SR con compuertas NOR

Dos NOR cruzadas: la salida de cada una entra en la otra. Entradas **activas en alto**: $S$ (*Set*) y $R$ (*Reset*).

```text
  R ──────┤‾‾‾‾‾‾╲
          │ NOR  ├──●────── Q
     ┌────┤______╱  │
     │              │
     └──────╲ ╱─────┘
             ╳
     ┌──────╱ ╲─────┐
     │              │
     └────┤‾‾‾‾‾‾╲  │
          │ NOR  ├──●────── Q'
  S ──────┤______╱
```

$$Q = \overline{R + Q'} \qquad Q' = \overline{S + Q}$$

| $S$ | $R$ | $Q^+$ | $Q'^+$ | Acción |
|:---:|:---:|:---:|:---:|---|
| 0 | 0 | $Q$ | $Q'$ | **Memoria:** conserva el estado |
| 1 | 0 | 1 | 0 | **Set:** pone $Q = 1$ |
| 0 | 1 | 0 | 1 | **Reset:** pone $Q = 0$ |
| 1 | 1 | 0 | 0 | ⛔ **Prohibido** |

**Ecuación característica** (estado siguiente $Q^+$ en función del estado actual $Q$):

$$\boxed{Q^+ = S + \overline{R}\,Q} \qquad \text{con la condición } S \cdot R = 0$$

**¿Por qué $S = R = 1$ está prohibido?**

1. **Se pierde la complementariedad:** un 1 en una NOR fuerza su salida a 0, así que quedan $Q = 0$ y $Q' = 0$ a la vez, y $Q'$ deja de ser el inverso de $Q$.
2. **Carrera:** si después $S$ y $R$ vuelven a 0 al mismo tiempo, las dos compuertas «compiten» y el estado final depende de cuál sea unos **nanosegundos** más rápida. El resultado es impredecible.

---

### 🔓 4. Latch $\overline{S}\,\overline{R}$ con compuertas NAND

Con dos NAND cruzadas la lógica se invierte: las entradas son **activas en bajo** y el reposo es $\overline{S} = \overline{R} = 1$.

$$Q = \overline{\overline{S} \cdot Q'} \qquad Q' = \overline{\overline{R} \cdot Q}$$

| $\overline{S}$ | $\overline{R}$ | $Q^+$ | $Q'^+$ | Acción |
|:---:|:---:|:---:|:---:|---|
| 1 | 1 | $Q$ | $Q'$ | **Memoria** |
| 0 | 1 | 1 | 0 | **Set** ($\overline{S}$ activa en 0) |
| 1 | 0 | 0 | 1 | **Reset** ($\overline{R}$ activa en 0) |
| 0 | 0 | 1 | 1 | ⛔ **Prohibido:** ambas salidas en 1 |

---

### 📥 5. Latch D (latch con habilitación)

El latch D elimina el estado prohibido. Tiene una entrada de dato $D$ y una de habilitación $EN$ (*enable*). Delante de un latch $\overline{S}\,\overline{R}$ (NAND 3 y 4) se colocan **dos NAND de control**:

$$\overline{S} = \overline{D \cdot EN} \qquad \overline{R} = \overline{\overline{S} \cdot EN}$$

```text
             ┌────────┐  S'
 D  ────────►│ NAND 1 ├──────┬───────────►┌─────────────┐
 EN ──┬─────►│        │      │            │             ├──► Q
      │      └────────┘      │            │ Latch S'R'  │
      │      ┌────────┐      │            │ (NAND 3 y 4)│
      │      │        │◄─────┘            │             ├──► Q'
      └─────►│ NAND 2 ├──────────────────►└─────────────┘
             └────────┘  R'
```

**Truco para no usar inversor:** la NAND 2 no recibe $\overline{D}$, sino la salida $\overline{S}$ de la NAND 1. Con $EN = 1$ se tiene $\overline{S} = \overline{D}$, y entonces $\overline{R} = \overline{\overline{D}} = D$: siempre una vale 0 y la otra 1, así que **nunca se activan las dos a la vez**. Todo el latch usa **4 NAND = un solo CI 74LS00**.

| $EN$ | $D$ | $\overline{S}$ | $\overline{R}$ | $Q^+$ | Acción |
|:---:|:---:|:---:|:---:|:---:|---|
| 0 | X | 1 | 1 | $Q$ | **Retiene:** ignora $D$ |
| 1 | 0 | 1 | 0 | 0 | **Transparente:** copia $D = 0$ |
| 1 | 1 | 0 | 1 | 1 | **Transparente:** copia $D = 1$ |

- **Modo transparente ($EN = 1$):** $Q$ sigue a $D$ (con el retardo del circuito).
- **Modo retención ($EN = 0$):** $Q$ guarda el último valor que tenía $D$ justo antes de que $EN$ bajara a 0.

---

### ⏰ 6. Señal de reloj y tiempos del latch

La **señal de reloj** ($CLK$) es una onda cuadrada periódica que marca el ritmo con el que cambian los circuitos secuenciales.

```text
          ┌────────┐        ┌────────┐        ┌──
   CLK    │  t_H   │  t_L   │        │        │
       ───┘        └────────┘        └────────┘
          ↑        ↓
      flanco de  flanco de
       subida     bajada
          ◄─────── T ──────►
```

| Parámetro | Fórmula | Significado |
|---|---|---|
| **Período** | $T = t_H + t_L$ | Duración de un ciclo completo (s) |
| **Frecuencia** | $f = \dfrac{1}{T}$ | Ciclos por segundo (Hz) |
| **Ciclo de trabajo** | $\delta = \dfrac{t_H}{T} \times 100\%$ | Porcentaje del período en nivel alto |

**Restricciones de tiempo del latch D.** Si no se respetan, el latch puede quedar en **metaestabilidad**: la salida queda un tiempo indefinido entre 0 y 1 antes de decidirse.

| Tiempo | Símbolo | Significado |
|---|:---:|---|
| **Retardo de propagación** | $t_{pd}$ | Lo que tarda un cambio en $D$ o $EN$ en verse estable en $Q$ |
| **Establecimiento** (*setup*) | $t_{su}$ | Tiempo mínimo que $D$ debe estar estable **antes** de que $EN$ baje |
| **Mantenimiento** (*hold*) | $t_h$ | Tiempo mínimo que $D$ debe seguir estable **después** de que $EN$ baje |

---

### ✏️ Ejemplo 1 — Reloj de ≈ 1 Hz con el NE555 en modo astable

**Conexiones** (alimentación de +5 V):

| Pin | Nombre | Conexión |
|:---:|---|---|
| 1 | GND | Tierra |
| 2 y 6 | TRG y THR | Unidos entre sí, a $R_2$ y al capacitor $C = 10\ \mu\text{F}$ (el otro extremo de $C$ a GND) |
| 3 | OUT | **Salida del reloj** |
| 4 | RESET | A +5 V (si queda al aire, el 555 se puede reiniciar solo) |
| 5 | CTRL | Capacitor de 10 nF a GND (filtra el ruido) |
| 7 | DIS | Entre $R_1 = 10$ kΩ (que va a +5 V) y $R_2 = 68$ kΩ |
| 8 | VCC | +5 V |

**Fórmulas.** El capacitor se **carga** a través de $R_1 + R_2$ (salida en alto) y se **descarga** solo a través de $R_2$ (salida en bajo):

$$t_H = 0{,}693\,(R_1 + R_2)\,C \qquad t_L = 0{,}693\,R_2\,C$$

$$T = 0{,}693\,(R_1 + 2R_2)\,C \qquad f = \frac{1}{T} \approx \frac{1{,}44}{(R_1 + 2R_2)\,C}$$

**Paso 1 — Tiempo en alto:**

$$t_H = 0{,}693 \times (10\,000 + 68\,000) \times 10 \times 10^{-6} = 0{,}693 \times 0{,}78 \approx 0{,}541\ \text{s}$$

**Paso 2 — Tiempo en bajo:**

$$t_L = 0{,}693 \times 68\,000 \times 10 \times 10^{-6} = 0{,}693 \times 0{,}68 \approx 0{,}471\ \text{s}$$

**Paso 3 — Período, frecuencia y ciclo de trabajo:**

$$T = 0{,}541 + 0{,}471 = 1{,}012\ \text{s} \qquad f = \frac{1}{1{,}012} \approx 0{,}99\ \text{Hz} \qquad \delta = \frac{0{,}541}{1{,}012} \times 100\% \approx 53{,}4\%$$

**Resultado:** un reloj de **≈ 1 Hz** con ciclo de trabajo de **≈ 53 %**, ideal para ver parpadear un LED una vez por segundo.

> 💡 **Tip:** en esta conexión $t_H > t_L$ siempre (la carga pasa por las dos resistencias), así que el ciclo de trabajo es **mayor que 50 %**. Para acercarse a 50 % se elige $R_2 \gg R_1$, como aquí.

---

### ✏️ Ejemplo 2 — Diagrama de tiempos de un latch $\overline{S}\,\overline{R}$ (NAND)

Analizar el latch en 8 intervalos consecutivos:

```text
 Intervalo   1     2     3     4     5     6     7     8
 S'        ‾‾‾‾‾‾______‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾____________‾‾‾‾‾‾
 R'        ‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾______‾‾‾‾‾‾‾‾‾‾‾‾____________
 Q         ??????‾‾‾‾‾‾‾‾‾‾‾‾____________‾‾‾‾‾‾‾‾‾‾‾‾______
 Q'        ??????____________‾‾‾‾‾‾‾‾‾‾‾‾______‾‾‾‾‾‾‾‾‾‾‾‾
```

| Intervalo | $\overline{S}$ | $\overline{R}$ | $Q$ | $Q'$ | Justificación |
|:---:|:---:|:---:|:---:|:---:|---|
| 1 | 1 | 1 | ? | ? | **Memoria** sin historial previo: el estado es desconocido |
| 2 | 0 | 1 | 1 | 0 | **Set:** $\overline{S} = 0$ fuerza $Q = 1$ |
| 3 | 1 | 1 | 1 | 0 | **Memoria:** conserva $Q = 1$ |
| 4 | 1 | 0 | 0 | 1 | **Reset:** $\overline{R} = 0$ fuerza $Q' = 1$ y $Q = 0$ |
| 5 | 1 | 1 | 0 | 1 | **Memoria:** conserva $Q = 0$ |
| 6 | 0 | 1 | 1 | 0 | **Set** de nuevo |
| 7 | 0 | 0 | 1 | 1 | ⛔ **Prohibido:** las dos salidas en 1 |
| 8 | 1 | 0 | 0 | 1 | **Reset:** $\overline{S}$ sube pero $\overline{R}$ sigue en 0, así que el resultado está definido |

> ⚠️ **Cuidado:** si en el paso del intervalo 7 al 8 las **dos** entradas hubieran subido a 1 a la vez, el estado final sería impredecible (carrera). Aquí no ocurre porque $\overline{R}$ se queda en 0.

---

### 🧪 Práctica de laboratorio (APE 06)

Montaje del **latch D** con un **74LS00** (cuatro NAND de 2 entradas) y del **generador de reloj de ≈ 1 Hz** con el **NE555** (Ejemplo 1).

**Materiales por grupo:** 1 × 74LS00, 1 × NE555, resistencias de 10 kΩ y 68 kΩ, capacitores de 10 µF y 10 nF, y protoboard.

---

> ⚠️ **Cuidado:**
> - Latch NOR: **prohibido $S = R = 1$**. Latch NAND: **prohibido $\overline{S} = \overline{R} = 0$**.
> - No confundas el **ciclo de trabajo** ($\delta$) con la entrada de **dato** $D$ del latch.
> - En el NE555 no dejes el pin 4 (RESET) al aire: conéctalo a +5 V.

> 📌 **Recuerda**
> - Lazo par de inversores = memoria de 1 bit; lazo impar = oscilador.
> - NOR → entradas activas en alto. NAND → entradas activas en bajo.
> - Latch SR: $Q^+ = S + \overline{R}\,Q$, con $S \cdot R = 0$.
> - Latch D: transparente con $EN = 1$, retiene con $EN = 0$; 4 NAND = un 74LS00.
> - Respeta $t_{su}$ y $t_h$ para evitar la metaestabilidad.
> - NE555 astable: $T = 0{,}693\,(R_1 + 2R_2)\,C$.

</details>

<p align="center">
  <a href="#semana-1"><img src="https://img.shields.io/badge/⬅️_SEMANA_ANTERIOR-0078D4?style=for-the-badge" alt="Semana anterior"></a>
  <a href="#indice"><img src="https://img.shields.io/badge/⬆️_VOLVER_AL_ÍNDICE-30363D?style=for-the-badge" alt="Volver al índice"></a>
  <a href="#conclusion"><img src="https://img.shields.io/badge/CONCLUSIÓN_➡️-7B2CBF?style=for-the-badge" alt="Conclusión"></a>
</p>

---

<a id="conclusion"></a>

## 🎯 Conclusión de la Unidad 2

*Se redactará al finalizar la unidad.*

<p align="center">
  <a href="#indice"><img src="https://img.shields.io/badge/⬆️_VOLVER_AL_ÍNDICE-30363D?style=for-the-badge" alt="Volver al índice"></a>
  <a href="./Unidad_1.md"><img src="https://img.shields.io/badge/⬅️_UNIDAD_1-7B2CBF?style=for-the-badge" alt="Unidad 1"></a>
</p>

---

<div align="center">

**⚡ MUX · DEMUX · DECODIFICADOR · CODIFICADOR · LATCH · RELOJ ⚡**

*Cuaderno de Apuntes — Diseño de Circuitos | Segundo Ciclo*

<a href="./README.md"><img src="https://img.shields.io/badge/🏠_INICIO-30363D?style=for-the-badge" alt="Inicio"></a>
<a href="./Portada.md"><img src="https://img.shields.io/badge/📓_PORTADA-0078D4?style=for-the-badge" alt="Portada"></a>

<sub>📍 Loja, Ecuador · Universidad Nacional de Loja</sub>

</div>
