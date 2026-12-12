# La serie de Selmer al variar el cuerpo y el corte

**Nota de investigación · 12 de diciembre de 2026 · Lectura posterior a H9.80**

[Seguimiento](Seguimiento-Riemann.md) · [Los primos que faltaban y la suma ponderada](Primos-y-suma-ponderada.md) · [Nota 8](tex/capitulos/08-cohomologia-y-denominadores.tex) · [Nota 9](tex/capitulos/09-parametros-y-ventanas-comunes.tex) · [Nota 14](tex/capitulos/14-finitud-y-control-uniforme.tex) · [Nota 25](tex/capitulos/25-comparacion-integral-theta-y-defecto-aritmetico.tex)

En la suma del paso $j$ dejamos un término sin estimar. Si $s_{p,a}(E)$ es la longitud sobre $\mathbb Z_p$ del grupo de Selmer de la Nota 8, con torcido $-a$, ese término es

$$
\mathcal V(E,t)=\sum_{p\ {\rm primo}}\log p\sum_{a=1}^{t-1}s_{p,a}(E).
$$

La Nota 14 explica por qué, una vez fijados $E$ y $t$, quedan solo finitos sumandos no nulos. Ahora cambiamos simultáneamente el cuerpo y el corte. ¿Puede el precio de esos sumandos alcanzar el de las filas de la Nota 25?

**Resultado.** Fijemos $0<\varepsilon<1/52$ y escribamos $L=x^\varepsilon$, $b=\exp L$. En las ventanas que se construyen en los §§2–4, con las entradas allí citadas, se obtiene

$$
\boxed{\mathcal V(E,t)\le\sqrt b=\exp(L/2).}
$$

El §5 muestra que esta cantidad es de orden menor que **cada uno** de los dos términos $fmbL^2$ y $(\log x)^2N_c$ bajo las condiciones de tamaño indicadas. El §6 determina qué ocurre al sumar en $j$. La uniformidad consiste en poder elegir umbrales antes de elegir el miembro de la familia. El lado derecho sigue creciendo con $x$.

## 1. De las sumas finitas a la serie

[`VVle E t B`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/CharacterBoxes/ExistsPageN.lean#L12-L17) cuantifica sobre toda clausura algebraica de $E$ y toda elección compatible de datos locales. Exige que cada longitud sea finita para todo primo $p$ y todo $1\le a<t$. Exige además, para cada conjunto finito $S$ de primos,

$$
\sum_{p\in S}\log p\sum_{a=1}^{t-1}s_{p,a}(E)\le B .
$$

La primera exigencia justifica convertir la longitud extendida en un natural. El [paso `vvRecord`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/CharacterBoxes/DivinNOfHypV.lean#L17-L57) se especializa a los datos de la familia, identifica las longitudes mediante `sha_eq` y extiende el sumando por cero a los naturales que no son primos. Todo sumando es no negativo. El supremo de las sumas finitas es, pues, la suma de la serie y no excede $B$. Así se obtienen a la vez `ShaFinOdd`, la sumabilidad de `vvTerm` y la cota de su suma. Pese al nombre, `ShaFinOdd` incluye al 2.

Hay una comprobación adicional. Cada primo del soporte cuesta al menos $\log 2$, pues alguna longitud es un entero positivo. En consecuencia,

$$
\#\{p:\textstyle\sum_{a<t,\ a\ge1}s_{p,a}(E)>0\}
\le\left\lfloor\frac B{\log 2}\right\rfloor .
$$

El conjunto de primos puede cambiar al variar el cuerpo. Esta cuenta tampoco sustituye la cota de las longitudes dentro de ese conjunto.

## 2. Dos controles para una misma torre

En esta sección $p$ es un primo de la torre, $a$ es el índice del torcido y $h$ la altura de la capa. Una [capa de altura $h$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/StmtFields.lean#L47-L48) es una extensión ciclotómica de la base $F$ por raíces de orden potencia de $p$, de grado relativo $p^h$. Escribimos $s_h(a)$ para la longitud `shaInv` en esa capa.

La entrada [`IsTower`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/NumberFieldTowers/XTwApplyApply.lean#L118-L124) incluye un límite $R\ge1$ para el número de generadores del módulo de la torre. Usaremos como resultados citados el paso a [`ABound`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LayeredIsomorphisms/SecondBound.lean#L11-L31) y la [elección de cotas para las torres auxiliares](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LayeredIsomorphisms/ThmBabOfLemmaK.lean#L9-L12). Esta última usa dualidad de Poitou–Tate, finitud local, dualidad local de Tate, Ferrero–Washington y la entrada de capa fija `LemmaK`. La Nota 8 desarrolla el modelo algebraico y señala las comparaciones recibidas.

### Fuera de los centros

Sea $Z\ge1$ entero y $k_p=\lfloor\log_p Z\rfloor$. Hay a lo sumo $R$ centros $z_i$ en un espacio de coeficientes ultramétrico. Se apartan los $a\in[1,Z]\cap\mathbb Z$ que satisfacen $\lVert z_i-a\rVert<p^{-k_p}$ para algún $i$.

**Cada centro aparta a lo sumo un entero.** Si dos enteros distintos $a,a'$ estuvieran en la misma bola, la desigualdad ultramétrica daría $p^{k_p+1}\mid a-a'$. Pero $0<|a-a'|<Z<p^{k_p+1}$. La desigualdad estricta en el radio es decisiva. Para $p=3$ y $Z=8$, la bola cerrada de centro 1 y radio $1/3$ contendría tanto a 1 como a 4. De [`near1`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LayeredIsomorphisms/Near1.lean#L6-L19) y [la unión de las bolas](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LayeredIsomorphisms/Exc.lean#L7-L40) resulta un conjunto $\mathcal A_p$ de a lo sumo $R$ índices.

Sea $h_0=\lfloor\log_p R\rfloor+3$ y sea $c$ el parámetro de raíces de unidad de `ABound`. Para $a\notin\mathcal A_p$, $1\le a\le Z$, se obtiene

$$
s_h(a)\le R\bigl(\max(h,h_0)+c+k_p\bigr).
$$

### En un centro excepcional

La segunda estimación vale para todo $a\ge1$. Al aplicarla a uno de los índices apartados se obtiene

$$
s_h(a)\le V_{h_0}(a)+R\max(h-h_0,0).
$$

Aquí $V_{h_0}(a)$ es la longitud `VLen` en una capa de referencia de altura $h_0$. Esa altura queda fijada por $p,R$. El cuerpo de referencia aún puede depender de los primos auxiliares $q,d$. Por eso se necesita controlar también su discriminante.

En la [rama diádica](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LayeredIsomorphisms/SecondBound.lean#L36-L44), para cada dato abeliano auxiliar $M$ se elige $R$ **antes** de $q,d$. La base puede variar con la pareja. El paso del cuerpo estudiado a la capa diádica cuesta a lo sumo una unidad adicional por torcido. Para los [primos impares auxiliares](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LayeredIsomorphisms/SecondBound.lean#L32-L34) se fija una torre por primo. Se toma la unión de los conjuntos de índices excepcionales. En adelante $R_{\rm tot}$ denota la suma de las cotas $R$ de todas las torres, incluida la diádica.

Esta lista contiene **índices de torcidos**. La lista excepcional de la nota anterior contenía **primos que dividían enteros de ciertas ventanas de pesos**. Las dos operaciones de selección tienen objetos y fines diferentes.

## 3. Una ventana común

Fijemos [$C_K\ge1$ para la entrada de capa fija](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LayeredIsomorphisms/ThmBabOf.lean#L12-L22) y un exponente de corte $C_t\ge1$. Sean

$$
\alpha=\frac{\varepsilon}{2C_K},\qquad
B_*=\frac{C_t}{\alpha},\qquad
J=2^{R_{\rm tot}+2}B_*^{R_{\rm tot}} .
$$

Partimos de una escala exterior $X>1$. Formamos los conjuntos excepcionales hasta $Z=\lfloor X^{C_t}\rfloor$ y denotamos su unión por $\mathcal A$. La [selección común](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LayeredIsomorphisms/ThmBabOf.lean#L75-L103) produce $Y$ tal que

$$
X^{1/J}\le Y,\qquad Y^2\le X,\qquad
\forall x\in[Y,Y^2]\ \forall a\in\mathcal A,\quad
a\le x^{C_t}\ \Longrightarrow\ a\le x^\alpha .
$$

Una excepción por encima del corte no entra en la suma. Si entra, se ha vuelto suficientemente pequeña para aplicar la estimación de capa fija.

**Demostración de la selección.** Pongamos $U=\log X$, $u=\log x$ y $v_a=(\log a)/C_t$. Para $u$ en un intervalo $[y,2y]$ necesitamos que $v_a\le u$ implique $B_*v_a\le u$. Se procede como en [`window1`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LayeredIsomorphisms/Window1.lean#L6-L58).

1. Si no hay puntos $v_a$ en $(U/(2B_*),U]$, tomamos $y=U/2$. Todo punto que pueda entrar satisface $B_*v_a\le U/2$.
2. Si hay uno, lo retiramos y reemplazamos $U$ por $U/(2B_*)$. El punto retirado queda estrictamente por encima del nuevo extremo superior y no podrá entrar.

Después de a lo sumo $R_{\rm tot}$ reducciones, el intervalo elegido cumple $2y\le\log X$ e incluso $y\ge(\log X)/(2(2B_*)^{R_{\rm tot}})$. Esto basta para la constante $J$ de la fuente. [Al tomar $Y=e^y$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LayeredIsomorphisms/Window.lean#L7-L43) obtenemos la ventana buscada.

**Ejemplo en coordenadas logarítmicas.** Tomemos $U=256$, $B_*=2$ y los puntos $80,24,4$. El 80 obliga a bajar el extremo superior a 64. El 24 obliga a bajarlo a 16. Ahora el intervalo de exclusión es $(4,16]$. El punto 4 se admite porque $2\cdot4=8$. En todo $[8,16]$ se cumple la condición. Es un ejemplo del algoritmo, sin pretender que esos parámetros procedan de un cuerpo de números.

### Qué se gana en la capa fija

El grado y el discriminante requieren controles distintos. En la rama diádica el grado de la base tiene una cota fija $n_1$, aunque la base se sumerja en un cuerpo ciclotómico de orden $N_0qd$ con $N_0$ fijo y $q,d$ variables. La capa de referencia tiene grado a lo sumo $n_1\,2^{h_0}$. Para el discriminante usamos [`layerdisc`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LayeredIsomorphisms/Layerdisc.lean#L8-L16). Sus constantes se eligen antes de $q,d$. En la [aplicación diádica](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LayeredIsomorphisms/PartA.lean#L24-L59) la condición $\log(qd)\le X^{\varepsilon/(4J)}$ y la desigualdad $X^{1/J}\le x$ permiten tomar $x^{\varepsilon/4}$ como cota de $\log(qd)$. En las torres impares auxiliares tanto la base como la altura de referencia están fijadas salvo isomorfismo.

[`LemmaK`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/GeneratorCountTuples/LemmaK.lean#L9-L17) acota el logaritmo del cardinal de $H^2$ para el torcido $a+1$ en un cuerpo totalmente complejo con las raíces de unidad requeridas. Si la capa fija tiene grado $n'\le n_*$ y discriminante absoluto $\Delta$ con $\log(2\Delta)\le c_0x^{\varepsilon/4}$, el [paso a longitudes](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LayeredIsomorphisms/Klen.lean#L23-L26) y la selección anterior dan, para los índices excepcionales que entran,

$$
\begin{aligned}
V_{h_0}(a)&\le 2\exp\bigl((2an')^{C_K}\log(2\Delta)\bigr)\\
&\le 2\exp\bigl((2n_*)^{C_K}c_0x^{3\varepsilon/4}\bigr).
\end{aligned}
$$

En efecto, $a^{C_K}\le x^{\varepsilon/2}$. Al multiplicar por $x^{\varepsilon/4}$ aparece [el exponente $3\varepsilon/4$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LayeredIsomorphisms/Kexp.lean#L6-L10). La [comparación entre las capas](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LayeredIsomorphisms/ImportsAlt.lean#L9-L45) conserva la finitud antes de pasar a longitudes ordinarias.

Las estimaciones de [la rama diádica](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LayeredIsomorphisms/PartA.lean#L39-L78) y [las torres impares auxiliares](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LayeredIsomorphisms/PartB.lean#L62-L95) permiten aplicar [`point2`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LayeredIsomorphisms/Point2.lean#L8-L18) con $h\le A(1+\log x)$ y $X^{1/J}\le x$. El término $k_p$ también es $O(1+\log x)$ porque $\log X\le J\log x$. Tomando constantes comunes para la colección finita, cada coste queda acotado por

$$
P(x)=C_0(1+\log x)+2\exp(C_0x^{3\varepsilon/4}).
$$

Hay a lo sumo $x^{C_t}$ torcidos. Como $4\varepsilon/5-3\varepsilon/4=\varepsilon/20>0$, [la suma de sus cotas](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LayeredIsomorphisms/Final.lean#L6-L16) satisface para $x$ suficientemente grande

$$
x^{C_t}P(x)\le\exp(x^{4\varepsilon/5}).
$$

El umbral depende de las constantes fijadas. El argumento exige que $C_t$ sea fijo, aunque su valor sea grande.

## 4. Cómo se reúnen todos los primos

### Tres cantidades en la misma ventana

Para $p$ impar, la conjugación compleja $\iota$ actúa en el grupo de Selmer. Como 2 es invertible en $\mathbb Z_p$, los proyectores

$$
\frac{1+(-1)^a\iota}{2},\qquad \frac{1-(-1)^a\iota}{2}
$$

dan una [descomposición en suma directa](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LengthEqAddEigen.lean#L88-L103). La [convención de signos](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LengthEqAddEigen.lean#L66-L76) depende del torcido. La parte positiva tiene autovalor $(-1)^a$ y la negativa, $(-1)^{a+1}$. Para $p=2$ conservamos el grupo entero.

Sean $B_2$ una cota de la suma de longitudes en 2 y $B_-,B_+$ cotas de las sumas ponderadas respectivas sobre cualquier conjunto finito de primos impares. Con la finitud de las longitudes en las tres partes, [la aditividad](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LengthEqAddEigen.lean#L107-L128) da

$$
\mathcal V(E,t)\le(\log 2)B_2+B_-+B_+.
$$

El factor $\log 2$ aparece una sola vez. Pongamos $N=\operatorname{condF}(E)$ y $u=Nt$. En lo que sigue, los parámetros de la torre y el carácter primitivo $\psi$ están fijados. Aumentamos, si hace falta, las constantes $K,C_+$ hasta que sean al menos 1.

- **En 2**, [`BaAt`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PrimeSetBoundDataOfPrimitiveChar.lean#L32-L41) da $B_2=\exp(L^{4/5})$. En la misma ventana, `BbAt` da una cota en capas de referencia para [un conjunto finito de primos impares auxiliares](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/StmtFields.lean#L66-L67). Falta aún pasar a todos los impares y al cuerpo $E$.
- **En la parte positiva**, [`ThmHV`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PrimeSetBoundDataOfPrimitiveChar.lean#L75-L86) da $B_+=u^{C_+}+C_+\exp(L^{4/5})$ para las parejas de primos que satisfacen sus condiciones de tamaño. La clave es el cuantificador sobre la ventana. El teorema admite **cualquier** ventana que cumpla `IsBWindow` para esos datos. [`jointWin_of`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PrimeSetBoundDataOfPrimitiveChar.lean#L145-L156) le entrega la que ya eligieron las torres. Dos ventanas elegidas por separado podrían ser disjuntas.
- **En la parte negativa**, [`ThmBc`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PrimeSetBoundDataOfPrimitiveChar.lean#L59-L67) da una [cota en términos del grado, el conductor y el corte](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/StmtFields.lean#L69-L71). Con $[E:\mathbb Q]\le N$, $t\ge1$ y $\log u\le2L^{1/4}$, [la estimación de esa expresión](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CMFieldExponentialBounds/minusle.lean#L6-L10) permite tomar $B_-=K\exp(8L^{1/4})$.

Para comprobar la condición sobre $\log u$, escribamos $M$ para el módulo de $\psi$. La [cota del conductor](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CMFieldExponentialBounds/ConductorBoundsOfIsChiField.lean#L77-L81) da $N\le 2^{e+2}Mqd$. Con $2^e\le 2x^{2+8\varepsilon}$ y $t\le x^{401}$, la [estimación de $\log u$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CMFieldExponentialBounds/LogConductorMulHeightLeOfPageN.lean#L6-L9) parte de la desigualdad

$$
\log u\le\log(qd)+\log(8M)+(403+8\varepsilon)\log x .
$$

[La admisibilidad de los parámetros](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CMFieldExponentialBounds/AdmissibleOfPageN.lean#L91-L133) asegura $\log(qd)\le x^{\varepsilon/4}$. Los demás términos caben juntos en otro $x^{\varepsilon/4}$ desde un umbral independiente de la pareja. Por tanto,

$$
\begin{aligned}
\mathcal V(E,t)
&\le(\log 2+C_+)\exp(L^{4/5})\\
&\quad+K\exp(8L^{1/4})+\exp(2C_+L^{1/4})\\
&\le\exp(L/2)=\sqrt b .
\end{aligned}
$$

En el [último paso](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CMFieldExponentialBounds/ErrorTermsLeSqrtExpRpow.lean#L6-L13), cada exponente es $o(L)$, de modo que cada sumando cabe finalmente en un tercio de $\exp(L/2)$. Antes de simplificar hemos obtenido incluso $\log(1+\mathcal V)=O(L^{4/5})$ en estas ventanas. Quien reciba solamente la cota $\sqrt b$ ya no podrá recuperar de ella ese exponente.

**Entradas citadas.** El [ensamblaje por conteos](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeightAndVanishing/JointWinOfCounts.lean#L16-L33) recibe las dualidades, la finitud local, `LemmaK`, las cotas de las torres, `ThmBcFree` y los conteos I, II, III, V y Z. Otra [formulación de la conclusión `VWin`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/WindowBoundOfLiteratureLevel.lean#L25-L34) toma como hipótesis `LiteratureRankNHypothesis`. Aquí se explica el uso de esas entradas. Quedan fuera de esta deducción las demostraciones de los conteos y del resultado de automorfía.

### A qué cuerpos y a qué escalas se aplica

La condición [`IsChiField`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/CharacterBoxes/ExistsPageN.lean#L19-L25) especifica una inmersión de $E$ en un cuerpo ciclotómico. Un automorfismo que eleva la raíz primitiva a la potencia $r$ fija la imagen de $E$ punto por punto si y solo si $r\equiv\pm1\bmod 2^{e+2}$, $\psi(r)=1$ y ambos símbolos cuadráticos en $q,d$ valen 1.

Fijemos una función $e(y)$ con $y^{2+8\varepsilon}\le2^{e(y)}\le2y^{2+8\varepsilon}$ para $y\ge1$. [`VWinAt` con corte 401](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/CharacterBoxes/ExistsPageN.lean#L27-L49) proporciona $J'\ge1$ y $X_0$ para esta elección. Para **cada** $X\ge X_0$ y **cada** pareja que cumpla `WinPair` a escala $X^{1/J'}$, existe $W$ con

$$
X^{1/J'}\le W,\qquad W^2\le X.
$$

Para todo $y\in[W,W^2]$ y todo $E$ de la forma prescrita por $\psi,e(y),q,d$, vale $\mathcal V(E,\lfloor y^{401}\rfloor)\le\exp(y^\varepsilon/2)$, con las garantías de finitud del §1. Se elige $W$ después de la pareja y antes de $y,E$.

`WinPair` fija intervalos para $\log q,\log d$, exige primos $q\equiv3\bmod 8$, $d\equiv7\bmod16$ y pide que $d+1$ sea divisible por $q$ y por los primos impares pequeños allí especificados. La existencia de una pareja con las condiciones analíticas adicionales, entre ellas las cajas libres de ceros, entra por [`PairEx` y `PairGood`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/CharacterBoxes/PairGood.lean#L18-L31).

### Por qué se pasa de 401 a 400

La familia necesita situar $c\,2^e$ entre $x^{2+8\varepsilon}$ y $2x^{2+8\varepsilon}$ con $c\ge1$ fijo. [`winPairs`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/CharacterBoxes/WinPairs.lean#L5-L25) pone $\lambda=c^{1/(2+8\varepsilon)}$ y toma $x=\lambda y$. Multiplicar por $c$ las dos cotas de $2^{e(y)}$ da exactamente el intervalo pedido.

Hay dos comprobaciones. [Elijamos $W$ suficientemente grande](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/CharacterBoxes/WinPairs.lean#L34-L55) para que $W\ge\lambda^3$ y $W\ge\lambda^{400}$. Con $Z'=\lambda W$, para todo $x\in[Z',(Z')^{3/2}]$ se tiene

$$
W\le y=x/\lambda\le x\le(\lambda W)^{3/2}\le W^2,
\qquad
x^{400}=\lambda^{400}y^{400}\le y^{401}.
$$

La primera cadena mantiene el argumento dentro de la ventana. La segunda paga el cambio de escala con una potencia de $y$. Como $\exp(y^\varepsilon/2)\le\exp(x^\varepsilon/2)$, [la monotonía de `VVle`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/CharacterBoxes/ExistsPageN.lean#L51-L65) permite [bajar el corte](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/CharacterBoxes/WinPairs.lean#L58-L81) a $\lfloor x^{400}\rfloor$ y [obtener el dato requerido](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/CharacterBoxes/TwistForm.lean#L19-L26). Finalmente, [la construcción del cuerpo](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ShortNorms/supplyOfAdmOf.lean#L129-L135) comprueba `IsChiField` y usa la cota del corte efectivo $t\le\lfloor x^{400}\rfloor$.

Así se consiguen intervalos $[Z',(Z')^{3/2}]$ con $Z'$ arbitrariamente grande. Para una familia que satisface [la condición de `GChi`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/CharacterBoxes/Supply.lean#L42-L43), [`hypV_of_cls`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/CharacterBoxes/ZeroFreeAllOfTopG.lean#L16-L17) extrae [`HypV`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/CharacterBoxes/DivinNOfHypV.lean#L10-L11). Su orden de cuantificadores es

$$
\exists x_0\ \forall x\ge x_0\ \forall i\in I(x),\qquad
\mathcal V(E_i,t_i)\le\sqrt{b(x)}
$$

junto con la finitud exigida por `VVle`. El conjunto $I(x)$ enumera los miembros disponibles a escala $x$. Si está vacío, la afirmación se cumple vacíamente. La existencia de miembros para cada real grande y una cota para cuerpos arbitrarios serían afirmaciones adicionales.

## 5. Comparación con los dos términos de la Nota 25

Volvamos a las [definiciones de los parámetros](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/DataArith.lean#L198-L205) y a [su especialización a la familia](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/DataParams₂.lean#L228-L230). Escribimos [$f=2n$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/Params.lean#L28-L30) y $v_2=\#T_2$. Este subíndice designa el conjunto $T_2$ de la construcción, sin relación con la longitud en el primo 2. Tenemos

$$
B_0=fmbL,\qquad N_c=\frac{v_2kbL}{n(n/L)}=\frac{v_2kbL^2}{n^2}.
$$

Llamemos $X_1=LB_0=fmbL^2$ y $X_2=(\log x)^2N_c$ a los dos términos. El primero cuenta con el factor $b$ desde el comienzo. Para afirmar lo mismo del segundo hay que controlar el cociente $v_2k/n^2$.

**Hipótesis de tamaño.** Fijemos [$\theta=\varepsilon/100$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/ElevenLe.lean#L11-L12). Suponemos que, desde un umbral común, se cumplen [las cotas de $n,k$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/ElevenLe.lean#L24-L33), [las de $m$ y la proporción mínima de $T_2$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/QuadraticLogDerivCongr.lean#L231-L244) y [la cota superior de su cardinal](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/RamificationTwoAndConjugationAtQAndD.lean#L602-L606). En concreto,

$$
\begin{aligned}
x^{2+8\varepsilon-\theta}&\le n\le x^{2+8\varepsilon+\theta},\\
x^{9/2+10\varepsilon-\theta}&\le k\le x^{9/2+10\varepsilon+\theta},\\
x^{1/2-\varepsilon}&\le m\le x^{1/2+\varepsilon/2},\\
n/L&\le v_2\le n .
\end{aligned}
$$

Estas condiciones se añaden a `HypV`. En particular, sin una hipótesis que excluya $v_2=0$ sería ilegítimo dividir por $X_2$.

**Proposición 1.** Bajo estas hipótesis, uniformemente en los miembros de la familia cuando $x\to\infty$,

$$
\mathcal V=o(X_2),\qquad X_2=o(X_1),\qquad LN_c=o(X_1).
$$

**Demostración.** Por una parte, $X_1\ge 2b\,x^{5/2+9\varepsilon-\theta}$. Por otra, $v_2\ge n/L$ permite cancelar un factor $n$ y una potencia de $L$ en $N_c$. Así,

$$
N_c\ge b\,\frac{kL}{n}\ge b\,x^{5/2+3\varepsilon-2\theta}.
$$

Para $x>1$, dividimos la cota $\mathcal V\le\sqrt b$ por cada escala y obtenemos

$$
\frac{\mathcal V}{X_1}\le\frac{\exp(-L/2)}{fmL^2},
\qquad
\frac{\mathcal V}{X_2}\le
\frac{\exp(-L/2)}{(\log x)^2x^{5/2+3\varepsilon-2\theta}} .
$$

Al comparar las escalas entre sí, $bL^2$ se cancela por completo. Queda

$$
\frac{X_2}{X_1}=\frac{(\log x)^2}{2}\frac{v_2}{n}\frac{k}{mn^2}.
$$

Para la cota inferior se toman $v_2/n\ge x^{-\varepsilon}$, el menor $k$ y los mayores $m,n$. Para la superior se invierten las elecciones. Resulta

$$
\frac{(\log x)^2}{2}x^{-15\varepsilon/2-3\theta}
\le\frac{X_2}{X_1}\le
\frac{(\log x)^2}{2}x^{-5\varepsilon+3\theta}.
$$

Aun sustituyendo $(\log x)^2$ por $L$, la cota superior queda en $\tfrac12 x^{-4\varepsilon+3\theta}$, que tiende a cero. Todas las mayorantes son independientes del índice de la familia. Esto prueba las tres afirmaciones.

**Consecuencia para la Nota 14.** Supongamos además sus hipótesis de comparación para $E$ totalmente imaginario, con grado a lo sumo $D$, donde $D$ crece a lo sumo polinómicamente en $x$, y $2\le t\le x^{400}$. Pongamos $H=D(t-1)$. La proposición «Presupuesto exacto y error local» de la [Nota 14](tex/capitulos/14-finitud-y-control-uniforme.tex) da, para $\mathcal K(E,t)=\log\prod_{1\le a<t}\#K_{2a}(\mathcal O_E)$,

$$
0\le\mathcal K(E,t)-\mathcal V(E,t)
\le H(H+1)\log(2H(H+1))=o(\sqrt b).
$$

En efecto, el logaritmo de la mayorante es $O(\log x)$, mientras que $\log\sqrt b=x^\varepsilon/2$. Por tanto, $\mathcal K(E,t)\le(1+o(1))\sqrt b$. La corrección es pequeña respecto de $\sqrt b$. No se ha probado que sea pequeña respecto de $\mathcal V$, que podría anularse.

## 6. Del rango de un paso a la suma de los pasos

En la [Nota 25](tex/capitulos/25-comparacion-integral-theta-y-defecto-aritmetico.tex), $\eta_j$ ya incluye la suma ponderada sobre los lugares pertinentes. Para [los índices $1\le j\le m$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/DataParams₂.lean#L208-L208), [`LinkN` y `LinkN_at`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalTheoremInputs.lean#L40-L53) dan, una vez aportadas la finitud y la sumabilidad del §1,

$$
\eta_j\le D_j^0\bigl[C_N(X_1+X_2)+\mathcal V\bigr].
$$

El coeficiente $C_N$ se escoge antes de $x,i,j$. Por ejemplo, bajo todas las hipótesis de transporte del [§7 de la nota anterior](Primos-y-suma-ponderada.md), se puede tomar $64(C+1)^3+C_1$. El argumento siguiente admite cualquier constante común de `LinkN`.

### Por qué se puede extraer el rango

Sin más información, la suma de las cotas contiene $\sum_{j=1}^m D_j^0$. La igualdad $D_j^0=D^0$ para cada paso constituye la entrada independiente `SmallLevelRankEq`. El rango $D^0$ puede variar con el miembro elegido.

Una [demostración suficiente](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/AdmissibleParameterJoins/NandDIVb.lean#L12-L30) consta de dos hechos. Primero, $\dim_{\mathbb C} M_j=D^0$ por `RankMj`. Segundo, la aplicación `thetaP` correspondiente a $\mu_0$ es sobreyectiva en ese paso. La aplicación transpuesta `thetaT` es entonces inyectiva, de modo que su imagen $Z_j$ conserva la dimensión del dominio. Así $D_j^0=\dim_{\mathbb C}Z_j=D^0$. La [versión para familias](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/AdmissibleParameterJoins/NandDIVb.lean#L52-L65) exige los dos hechos desde un mismo umbral. Allí se recoge también otra vía que usa `RankMj`, `Conclusion42`, isotipia interna, un lugar para cada paso y `adm3`.

Ahora sí, sumar la desigualdad anterior da

$$
\boxed{\displaystyle
\sum_{j=1}^m\eta_j\le mD^0\bigl[C_N(X_1+X_2)+\mathcal V\bigr].}
$$

El mismo término de Selmer se ha permitido en cada paso. Por eso en esta cota aporta $mD^0\mathcal V$. No hay un factor 2 en esta suma. Tampoco se ha dividido por $D^0$, de modo que el argumento incluye el rango cero.

### La cota usada y una variante más ajustada

[`divinN_at`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/CharacterBoxes/DivinNOfHypV.lean#L76-L115) usa las desigualdades

$$
\mathcal V\le\sqrt b\le b\le B_0,\qquad
X_1=LB_0,\qquad X_2\le LN_c .
$$

Bastan $f,m,L\ge1$, $N_c\ge0$ y $(\log x)^2\le L$. En particular, aquí se admite $N_c=0$. [`divinN_of_hypV`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/CharacterBoxes/DivinNOfHypV.lean#L117-L130) toma el máximo de los umbrales de la familia, de `HypV`, `LinkN`, `SmallLevelRankEq` y de la comparación logarítmica. La [conclusión `DIVinN_at`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalTheoremInputs.lean#L59-L63) y su suma son

$$
\begin{aligned}
\eta_j &\le D^0(|C_N|+1)L(B_0+N_c),\\
\sum_{j=1}^m\eta_j &\le mD^0(|C_N|+1)L(B_0+N_c).
\end{aligned}
$$

**Proposición 2.** Si además se cumplen las hipótesis del §5 y $C_N>0$ es fijo, se puede conservar $C_N$ en lugar de $|C_N|+1$ desde un umbral posiblemente mayor.

**Demostración.** Para $x$ suficientemente grande, $L\ge2(\log x)^2$ y $\mathcal V\le C_N X_2$ por la proposición 1. Luego

$$
\mathcal V\le C_N\bigl(L-(\log x)^2\bigr)N_c .
$$

Por ello $C_N X_2+\mathcal V\le C_N LN_c$. Queda probada la afirmación. Si conservamos los dos términos originales, obtenemos además

$$
\sum_{j=1}^m\eta_j
\le mD^0X_1\left[
C_N+\frac{C_N}{2}(\log x)^2x^{-5\varepsilon+3\theta}
+\frac{\exp(-L/2)}{fmL^2}\right].
$$

El corchete es $C_N+o(1)$ uniformemente. La afirmación es unilateral. En particular, no hay aquí una equivalencia asintótica para la suma de los defectos.

## 7. Qué queda al pasar a las pendientes

La serie se controla antes de elegir el paso. El rango común permite sumar en $j$ y deja visible el factor $mD^0$. Nada de esto permite fijar de una vez las once cotas absolutas de [(26.32)](Uniformidad-26-32.md). Lo uniforme es el coeficiente de una expresión que depende de $x$ y del miembro elegido.

El siguiente cotejo empieza en [`InpAtOf`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/ThirdPlaceSeries/InpAtOf.lean#L23-L31), donde se entrega `DIVinN_at` para cada paso y se pide otra identificación de $D^0$ con el rango en el nivel de referencia. Hay que seguir el término hasta las pendientes, localizar el doblamiento, comprobar en qué cociente se cancela cada rango y separar la contribución de `DIVt` y `LinkDIVt`. La comparación final debe expresarse en la escala $x^{C\varepsilon}\mathcal B$ de la [Nota 9](tex/capitulos/09-parametros-y-ventanas-comunes.tex).

**Control de fuentes.** Los enlaces a Lean fijan la revisión `7cbf7a0`. Las proposiciones 1 y 2, la consecuencia para la Nota 14 y la suma explícita en $j$ son deducciones en español. El cotejo del código fue estático, sin ejecutar Lean. El [registro](REGISTRO.json) conserva los intervalos y los controles aritméticos.
