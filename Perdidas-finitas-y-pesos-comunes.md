# Las pérdidas finitas y la elección común de pesos

12 de diciembre de 2026 · Lectura posterior a H9.80 · [Seguimiento](Seguimiento-Riemann.md) · [De los defectos a las pendientes](De-los-defectos-a-las-pendientes.md) · [Nota 9](tex/capitulos/09-parametros-y-ventanas-comunes.tex)

Al extraer un carácter en la [Nota 4](tex/capitulos/04-identidad-de-caracteres.tex) se combinan varias traslaciones de una misma expresión. Si al cambiar de traslación tuviéramos que volver a elegir los pesos, también cambiaría lo que intentamos combinar. ¿Qué se puede elegir antes de conocer la traslación?

La respuesta se obtiene separando dos costes. Al descartar un primo se pierde la ganancia que podía compensar la suma aritmética. Al conservar las órbitas de un primo aparece otro gasto, medido por $\mathrm{IO}$. Un mismo número no negativo por primo permite controlar los dos. La existencia de miembros de la familia con los pesos elegidos requiere un argumento adicional.

## 1. Qué se ha de probar en cada ventana

Fijemos una familia `Fm` y $0<\varepsilon<1/52$. Trabajamos con $x>1$ suficientemente grande en `Fm.Win`. Usaremos las [escalas del argumento](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/ErrorFormsWeakWindowsFalse.lean#L87-L97)

$$
\begin{aligned}
 L&=x^\varepsilon,\qquad b=\exp L,\qquad a=xb,\\
 X'&=\exp(x^{\varepsilon/3}),\qquad b'=a/X',\\
 w''&=b'/(xn),\qquad X''=a/w''=xnX'.
\end{aligned}
$$

Escribamos $t=\#\mathrm{TT}$ para el número de posiciones elegidas, $m=\#J$ para el de levantamientos y $Q=tmb$. La letra $t$ designa aquí una cardinalidad. El parámetro `P.t` que interviene en el §5 se escribirá $t_{\rm aux}$.

**Proposición condicional.** Supongamos `ChosenTT Fm`, `ChosenBad Fm Cb`, `LinkG Fm` y `Fm.CoverAll`. Hay un umbral y una constante $C_L\ge0$ independientes de $x$ tales que, en cada ventana por encima del umbral, se pueden elegir dos sucesiones enteras admisibles de modo que para todo miembro que las realice se tenga

$$
 \mathrm{IO}\le Q,\qquad
 \mathrm{ASK}-G_a\le (3C+13)Q\le C_L Q.
$$

Aquí $C$ es la parte positiva de la constante de `LinkG`. Se puede tomar $C_L=3|K|+13$ con $K$ fijo que domina a $C$ en las ventanas. Usando $C_L$ para ambas desigualdades obtenemos [`LossF Fm 0`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/QuadraticLogDerivCongr.lean#L262-L267). Las [hipótesis de `StCore` y `StLoss`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/SuppSat.lean#L12-L16) se refieren a la misma familia. El §6 explica la realización en cada traslación.

La segunda desigualdad es unilateral. En [`Loss_at`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/QuadraticLogDerivCongr.lean#L203-L209) vale para toda lectura compatible del marco, con los datos aritméticos identificados con `arithOf` y todo corte natural $N$ que domine $a_\tau/w_j(\rho)$ en las posiciones y los índices de `InPhi`. En [`LoP`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/RankGapBounds/MeanBoundSecondForm.lean#L105-L109) se reserva $P_L=C_LQx^{e_L\varepsilon}$. Poner $e_L=0$ conserva una pérdida de orden a lo sumo $Q$.

## 2. La suma por primos y el factor dos

En un lugar finito $w$ sean $\ell_w$ el peso logarítmico y $e_w$ el índice de ramificación. Escribimos $g_{j,w}$ para la ganancia efectiva, anulada sobre los primos descartados. Las definiciones de [`Ga`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/DataParams₂.lean#L203-L220) y [`IOsum`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/QuadraticLogDerivCongr.lean#L163-L163) dan

$$
\begin{aligned}
 G_a&=2\sum_w\ell_w e_w
        \left(\sum_{j\in J}g_{j,w}-\tau_w\right),\\
 \mathrm{IO}&=\sum_w\ell_we_w\,\mathrm{io}_w.
\end{aligned}
$$

$G_a$ es la ganancia finita de esta comparación. Reservamos $G_\chi$ para la suma individual de caracteres. La diferencia de normalización importa al estimar las órbitas.

Para los [primos inertes de la suma ordinaria](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/SuppSat.lean#L29-L35) $\mathcal P$ pongamos

$$
 A_{j\tau p}=\sum_{i\in I_{j\tau p}}
      \max\{a_\tau/p^i-w_{j\tau p}(i),0\}.
$$

Los índices son impares y los pesos están acotados inferiormente por $w''$. En el primo auxiliar $d_{\rm aux}$ se toman exponentes positivos y pesos no negativos. Llamemos $D_{\rm aux}$ a la suma correspondiente sobre $j,\tau$, multiplicada una vez por $\log d_{\rm aux}$. Véanse [`askAt`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/SecondKindBucket.lean#L95-L96) y [los dos conjuntos de exponentes](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/WindowSettingSatisfiable.lean#L273-L295).

La [regla de agrupación](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/SecondKindBucket.lean#L13-L36) asigna a la fibra sobre $p$ peso total $\log p$. En los datos ya agrupados la proyección es la identidad, como se comprueba en [`unitRule_at`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/PowFourLtCeilThresholdPrime.lean#L1982-L1988). Las identificaciones [`Ga_at`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/PowFourLtCeilThresholdPrime.lean#L210-L219), [`ASK_at`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/PowFourLtCeilThresholdPrime.lean#L386-L395) e [`IO_at`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/PowFourLtCeilThresholdPrime.lean#L253-L260) permiten escribir, con $s$ el conjunto de candidatos del §3,

$$
\begin{aligned}
 B_p&=\sum_{j,\tau}A_{j\tau p}
        -\left(\sum_j g_{j,p}-\tau_p\right),\\
 \mathrm{ASK}-G_a&=2\sum_{p\in\mathcal P}(\log p) B_p+D_{\rm aux},\\
 \mathrm{IO}&=\sum_{p\in s}(\log p)\,\mathrm{io}_p .
\end{aligned}
$$

**Qué se recibe de [`LinkG_at`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalTheoremInputs.lean#L122-L140).** Para cada palabra $u$ y cada $w$ de característica residual distinta de $T_u$ se exige la inclusión local `LocLe` con su redondeo y la cota de longitud $\mathrm{lenMN}_{u,w}\le\mathrm{duS}_u(\tau_w+\mathrm{io}_w)$. Si el conjunto de órbitas retenidas es vacío, los dos sumandos y la longitud se anulan en ese dominio. Para los lugares inertes con $p\le X''$ se acota cada ganancia entre $0$ y $4ta/p$ y se compara la ganancia neta con la suma en las posiciones cubiertas. Se añaden una cota para $S_v$, la inclusión de las órbitas buenas en el caso admitido y una media local que usaremos en el §3. `LinkG` proporciona una constante $C_0$, un umbral común a los miembros y un término $b_o=b^{\delta(x)}$ con $\delta(x)\to0$. Eventualmente $b_o\le\sqrt b$.

La [clasificación](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/SuppSat.lean#L32-L58) se hace en orden. Los [primos conservados](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/PowFourLtCeilThresholdPrime.lean#L621-L634) son los que quedan fuera de `drop`. Entre los descartados se separan primero los [mayores que $X''$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/PowFourLtCeilThresholdPrime.lean#L653-L666), luego los candidatos con señal estrictamente superior a $\theta=x^{-\varepsilon}$ y por último los restantes. En las tres clases descartadas [se anulan la ganancia efectiva y la corrección $\tau_p$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/PowFourLtCeilThresholdPrime.lean#L687-L700).

| Clase | Estimación que se emplea |
|---|---|
| `served` | Sobre $\mathrm{TT}_p$ se resta la ganancia. Quedan los errores locales y el coste de las posiciones omitidas. |
| `high` | Para $p>X''$ se aprovecha el umbral $w''=a/X''$ dentro de la parte positiva. |
| `second` | Entre los descartados hasta $X''$ se carga el candidato completo si $\mathrm{Sig}_p>\theta$. |
| `first` | Se suma sobre órdenes pequeños o sobre potencias en una banda estrecha. |

En la última fila, [`firstHyp_at`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/PowFourLtCeilThresholdPrime.lean#L843-L855) da la [disyunción](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/WindowSettingSatisfiable.lean#L297-L301). O bien $p\le\max(Y,X'')$, $p$ es coprimo con $4\cdot2^{e_2}$ y el orden de `hOf` es menor que $x^{\varepsilon/4}$, o bien $p\ge p_0$ y alguna potencia positiva pertenece a $[X'(1-\rho),X'(1+\rho)]$. Las dos estimaciones pueden sumar de más si hay solapamiento.

Para ver la ganancia de la fila `high`, tomemos $x$ suficientemente grande para que $X''\ge2$ y $\mathrm{th}\le1/2$. Puesto que $X''w''=a$, si $p>X''$ y $i\ge2$, entonces $p^i>X''(1+\mathrm{th})$, de modo que la parte positiva se anula. Para $i=1$ sólo pueden contribuir los enteros de $(X'',X''(1+\mathrm{th}))$. Hay a lo sumo $X''\mathrm{th}+1$ y cada uno aporta a lo sumo $w''\mathrm{th}$ antes del peso logarítmico. La [cota de esta clase](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/ChainSlopeWindows/AdmissibleSchurLemma.lean#L408-L432) por cada par $(j,\tau)$ queda así en

$$
 2\log(2X'')\left(a\,\mathrm{th}^2+w''\mathrm{th}\right).
$$

En la primera fila, al pasar la [comparación local](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/SecondKindBucket.lean#L38-L52) al otro lado resulta

$$
 B_p\le\sum_{j\in J}\sum_{\tau\in\mathrm{TT}\setminus\mathrm{TT}_p} A_{j\tau p}
       +m\,\#\mathrm{TT}_p\,\mathrm{lo}_p+m\,\mathrm{fl}_p ,
$$

y para estimar una posición omitida basta usar $a_\tau\le a(1+\mathrm{th})$, con $\mathrm{th}\le1/2$ eventualmente. Para $p\ge2$,

$$
 A_{j\tau p}\le a(1+\mathrm{th})\frac{p}{p^2-1}
 \le\frac{2a}{p}.
$$

Así una posición cuesta a lo sumo $4ma h_p$, donde $h_p=(\log p)/p$. Descartar todas cuesta a lo sumo $4mta h_p$. El primer factor dos viene de la serie geométrica y el segundo de la normalización de la suma.

[Cada omisión en un primo conservado](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/PowFourLtCeilThresholdPrime.lean#L722-L734) cuenta entre las posiciones malas del conjunto $s_B$ de primos de orden grande con la condición residual. Sean $\delta_1=x^{-\varepsilon/8}$, $\beta=\max(C_b,0)x^{-2}$ y $H_B=\sum_{p\in s_B}h_p$. Las [dos hipótesis de selección](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/Chosen.lean#L18-L36) dan $\delta_1 n/2\le t\le2\delta_1n$ y

$$
 \sum_{p\in s_B} h_p\,\#\mathrm{badTops}_p
 \le4\beta\delta_1 n H_B\le8\beta t H_B .
$$

Multiplicar por $4ma$ explica el [coeficiente $32$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/TopDensityNGeSixteen.lean#L1772-L1795) de la partida `tBad`. Esta estimación ponderada permite que un primo individual tenga muchas omisiones.

## 3. Una media en el espacio de pesos

Fijemos primero un índice $i_0$ de la ventana. A cada posición $\tau$ le asignamos un par de enteros en

$$
 I_a=\left[a,a+\frac{a}{kx^{A/2}}\right]\cap\mathbb Z,
 \qquad I_b=[b',b_{\rm top}]\cap\mathbb Z.
$$

El conjunto $\Omega=(I_a\times I_b)^{\mathrm{TT}}$ es finito. Los propios pesos de $i_0$ muestran que es [no vacío](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/TopDensityNGeSixteen.lean#L1826-L1851). Identificamos las posiciones por sus índices naturales, como en `Wt`, y promediamos uniformemente sobre $\Omega$.

Para cada primo, la aplicación $\tau\mapsto\mathrm{bs}(\mathrm{stepP}(p),\tau)$ agrupa las posiciones según el representante $v$ de su órbita. Denotemos por $N_v$ el número de posiciones de la [fibra correspondiente](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GrowthBounds/IsResidueClassZero.lean#L161-L171). Al sumar sobre los representantes buenos, cada posición interviene a lo sumo una vez. Por tanto $\sum_v N_v\le t$.

El [conjunto $s$ de candidatos](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GrowthBounds/IsResidueClassZero.lean#L276-L303) consta de los primos $p<X'$ que satisfacen `IsResidueClassZero`, tienen orden aditivo de `hP` al menos $x^{\varepsilon/4}$ y, si $p\ge p_0$, quedan fuera de la banda. Para $p\in s$ y $o\in\Omega$ escribimos

$$
 S_p(o)=\mathrm{Sig}_p(o)=m\sum_{v\ \mathrm{bueno}}\kappa_v(o)\ge0.
$$

La primera cláusula de [`MeanKappaBound`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GrowthBounds/IsResidueClassZero.lean#L330-L351) acota la media local de $\kappa_v$ por $N_vx^{-12}$. Para $p<p_0$ se dispone además de esa cota punto a punto. ¿Por qué se puede usar la primera media en el conjunto de todas las posiciones?

Si la expresión local consulta $r$ posiciones distintas, fijar los pares sobre ellas deja exactamente $(\#I_a\,\#I_b)^{t-r}$ extensiones. Al dividir por $\#\Omega$ se obtiene el promedio uniforme local. El código hace el [recuento por fibras](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/PowFourLtCeilThresholdPrime.lean#L1690-L1705) y después [lo aplica a las dos cajas de enteros](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/PowFourLtCeilThresholdPrime.lean#L1743-L1782). Por linealidad,

$$
 \mathbb E S_p\le m x^{-12}\sum_v N_v\le mt x^{-12}=:s_0.
$$

Este es el paso de [`pf_sum_Sig_le`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/PowFourLtCeilThresholdPrime.lean#L1783-L1811) a [`mean_SigO`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/PowFourLtCeilThresholdPrime.lean#L1943-L1964). Aunque dos primos consulten las mismas posiciones, ambas estimaciones siguen valiendo. Además, [`Sig_eq`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/PowFourLtCeilThresholdPrime.lean#L504-L515) identifica la señal calculada con $i_0$ y $o$ con la de cualquier miembro que realice $o$. Esto último permite usar la media antes de escoger la traslación.

**El segundo coste.** El conjunto `VV` contiene los representantes buenos si el primo es candidato y $S_p(o)\le\theta$. En los demás casos es vacío. Si es vacío, $\mathrm{io}_p=0$. En otro caso la [definición de `ioP`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GrowthBounds/IsResidueClassZero.lean#L335-L351) usa el máximo, sobre `VV`, de los enteros $S_v$ obtenidos redondeando hacia arriba la suma de déficits positivos. Por `LinkG_at`,

$$
 S_v\le\frac{2mN_v a}{p},\qquad
 \mathrm{io}_p=2S_p(o)\max_{v\in\mathrm{VV}}S_v
       \le\frac{4mta}{p}S_p(o).
$$

La [última desigualdad](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/TopDensityNGeSixteen.lean#L1797-L1820) vale también para el conjunto vacío. Aquí el dos multiplica al máximo dentro de $\mathrm{io}_p$. No se vuelve a multiplicar por dos al sumar sobre $p$. En la frontera $S_p(o)=\theta$ todavía pueden contribuir las órbitas y no se cobra la partida `second`.

## 4. Un vector que sirve para las dos estimaciones

Pongamos $H=\sum_{p\in s}h_p$ y definamos

$$
 U(o)=\sum_{\substack{p\in s\\ S_p(o)>\theta}}h_p,\qquad
 V(o)=\sum_{p\in s}h_p S_p(o).
$$

Denotemos por $D_{\rm det}$ la suma de las diez partidas del §5 que admiten una cota común independiente del vector. El [reparto del déficit](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/ChainSlopeWindows/AdmissibleSchurLemma.lean#L762-L774) y la [reunión de las clases](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/ChainSlopeWindows/OneLeThresholdMulPowers.lean#L1114-L1130) dan, para todo miembro compatible con $o$,

$$
\begin{aligned}
 \mathrm{ASK}-G_a&\le D_{\rm det}+4mta\,U(o),\\
 \mathrm{IO}&\le4mta\,V(o).
\end{aligned}
$$

En la primera línea hemos ampliado la suma de la segunda clase excepcional a todos los candidatos que superan el umbral. En la segunda hemos incluido incluso candidatos con conjunto de órbitas vacío. Ambos aumentos están permitidos por la positividad.

El punto decisivo es que $U(o)\le V(o)/\theta$ para **cada** vector. En efecto, si el primo se cuenta en $U$, su contribución a $V$ supera $\theta h_p$. La media de $V$ es a lo sumo $s_0 H$. Elijamos un minimizador $o_*$ de $V$ en la caja finita. Entonces

$$
 V(o_*)\le s_0H,\qquad U(o_*)\le s_0H/\theta .
$$

Esta demostración directa evita escoger por separado un vector para cada desigualdad. La [prueba de `loss_choice`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/ChainSlopeWindows/AdmissibleSchurLemma.lean#L1008-L1032) controla la suma de dos mayorantes no negativos y [`loss_choice_uniform`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/ChainSlopeWindows/OneLeThresholdMulPowers.lean#L929-L939) traslada el resultado a todos los índices auxiliares. Las dos demostraciones admiten el mismo presupuesto conjunto

$$
 T_{\rm exc}=4mta(s_0/\theta+s_0)(\log Y+\log4),
$$

porque $H\le\log Y+\log4$ por la cota de la suma de $(\log p)/p$ para primos hasta $Y$. En [los parámetros concretos](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/PowFourLtCeilThresholdPrime.lean#L1485-L1507), $Y=X'(1+C_r\rho)$ y los candidatos están por debajo de $X'$. Las [condiciones de ventana](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/WindowSettingSatisfiable.lean#L95-L110) dan $Y\le2X'$ y $s_0\le x^{-2}$. Por ejemplo, dividiendo por $Q$ cuando es positivo se ve directamente que

$$
 \frac{T_{\rm exc}}{Q}
 \le 4x^{-1}(x^\varepsilon+1)
       (x^{\varepsilon/3}+\log8)\longrightarrow0 .
$$

La pequeñez de esta parte todavía deja por estimar $D_{\rm det}$.

## 5. Qué impide deducir una pérdida total despreciable

Sean $C=\max(C_0,0)$, $1\le K$ fijo con $C\le K$ y $\sigma=100Kx^{4\varepsilon-1}$. Para $x$ suficientemente grande se tiene $\sigma\le1$. Según las [definiciones de las partidas](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/WindowSettingSatisfiable.lean#L130-L161) y las [cotas de tamaño](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/WindowSettingSatisfiable.lean#L169-L189) y [de la suma](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/WindowSettingSatisfiable.lean#L189-L227), el reparto es el siguiente.

| Partidas | Procedencia | Mayorante por partida |
|---|---|---|
| `tFloors`, `tCp`, `tPrLow`, `tOr` | Redondeos y términos locales en los primos conservados | $\sigma Q$ |
| `tBad` | Posiciones omitidas en esos primos | $\sigma Q$ |
| `tOrders`, `tBand` | Orden pequeño y potencias en la banda | $\sigma Q$ |
| `tHigh`, `tD` | Primos mayores que $X''$ y primo auxiliar | $\sigma Q$ |
| `tPrHigh` | Parte de la comparación local que contiene $X'Q_2$ | $(2C\log4+3\sigma)Q$ |
| `tSecondIo` | Presupuesto conjunto $T_{\rm exc}$ del §4 | $\sigma Q$ |

Las primeras cinco filas forman $D_{\rm det}$. Conviene distinguir `tHigh` y `tPrHigh`. La primera estima primos descartados. La segunda procede de la estimación local sobre primos conservados. Para entender por qué su mayorante tiene un término constante, basta sustituir [la definición de $Q_2$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/WindowSettingSatisfiable.lean#L79-L91),

$$
\begin{aligned}
 Q_2&=C\left(\frac{b'}x+\eta+\mathrm{Sc}
      +(w''+t_{\rm aux})\frac{\log x}{\delta_1}\right)+b_o,\\
 T_{\rm PrHigh}&=2(\log4)mtX'Q_2 .
\end{aligned}
$$

Como $X'b'/x=a/x=b$, el primer sumando aporta exactamente $2C(\log4)Q$ a esta partida. Los demás se acotan juntos por $3\sigma Q$. Véanse [la estimación de la partida](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/ChainSlopeWindows/OneLeThresholdMulPowers.lean#L444-L526) y [la suma de los mayorantes](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/ChainSlopeWindows/OneLeThresholdMulPowers.lean#L779-L817). Por consiguiente,

$$
\begin{aligned}
 D_{\rm det}+T_{\rm exc}
    &\le (2C\log4+13\sigma)Q\\
    &\le (3C+13)Q,\qquad T_{\rm exc}\le Q .
\end{aligned}
$$

El $13$ reúne nueve unidades de las partidas ordinarias, tres del resto de `tPrHigh` y una del par excepcional. El término constante pertenece al **mayorante**. Si $C>0$, este cálculo no prueba $\mathrm{ASK}-G_a=o(Q)$ ni da una cota inferior para el déficit real. Para $\mathrm{IO}$ basta la última partida. Esa es la separación usada al concluir [la estimación conjunta eventual](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/ChainSlopeWindows/OneLeThresholdMulPowers.lean#L1131-L1153).

## 6. De la elección a cada traslación

[`loss_points_of_choices`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/PowFourLtCeilThresholdPrime.lean#L2039-L2059) toma el máximo de los umbrales para las ventanas, la cardinalidad de las posiciones, las posiciones malas, `LinkG` y la identidad aritmética. Elige $i_0$ en la ventana. Después [identifica los conjuntos de primos, las escalas y las señales](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/PowFourLtCeilThresholdPrime.lean#L2098-L2129) para los miembros que realizan un vector. En este punto podría ocurrir, en ausencia de una hipótesis de existencia, que algún vector admisible careciera de realización.

[`CoverAll`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/FamCore.lean#L180-L185) dice que, para $x>x_1$, fijados $i_0$, cualquier traslación $u_0<n$ y cualesquiera pesos admisibles, hay un miembro con **esa traslación y esos pesos**. Tiene dos usos distintos.

1. **Al construir las estimaciones uniformes.** Se usa [la traslación cero](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/TopDensityNGeSixteen.lean#L1853-L1856) para obtener un miembro por vector. Consideremos todas las funciones $\upsilon$ que a cada $o\in\Omega$ asignan un miembro que lo realiza. El §4 elige un vector común a todas esas funciones. Si ahora $i$ es cualquier miembro que realiza $o_*$, tomamos una función de ese conjunto y cambiamos su valor en $o_*$ por $i$. La función modificada sigue perteneciendo al conjunto. Aplicarle la cota demuestra que ésta vale para $i$. Ésta es la [sustitución en un único argumento](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/TopDensityNGeSixteen.lean#L1879-L1909) que permite pasar de una realización a todas.
2. **Al usar los pesos elegidos.** Para cada $u_0<n$ se aplica el cubrimiento al mismo $o_*$. Así se obtiene un miembro $i(u_0)$ que realiza $o_*$ en la traslación prescrita. Se puede cambiar de miembro porque la estimación ya vale para todos los compatibles.

[`stCore`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/PowFourLtCeilThresholdPrime.lean#L2131-L2158) reúne los datos exigidos por [`SmallOrderPrimes`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/TopDensityNGeSixteen.lean#L1687-L1705). En particular, la constante para el recuento de órdenes pequeños se puede especificar antes de fijar los parámetros $e,K$ y el umbral. [`lossF_of_core`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/TopDensityNGeSixteen.lean#L1714-L1756) toma la constante del teorema conjunto, recupera $Q$ por igualdad de cardinalidades y escalas y reemplaza $3C+13$ por $3|K|+13$. Como $x^{0\varepsilon}=1$, esto concluye la proposición del §1 mediante `stLoss`.

En el [paso a `LossBounds`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/QuadraticLogDerivCongr.lean#L1022-L1028), el índice `M.pt u0` viene con la identidad de pesos `M.pt_w u0`. Para la parte aritmética se entrega la lectura correspondiente a $u_0$ y la verificación del corte $N=\lceil2a\rceil$. Para $\mathrm{IO}$ basta la primera componente de `Loss_at`. Identificando de nuevo $t,m,b,x,\varepsilon$ se obtiene [exactamente el par requerido](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/QuotientSlopeBoundsWith.lean#L34-L39),

$$
 \forall u_0,\qquad
 \mathrm{ASK}(u_0)-G_a(u_0)\le P_L,\qquad
 \mathrm{IO}(u_0)\le P_L .
$$

La media se tomó sobre vectores de pesos. En esta última línea no queda ningún promedio sobre traslaciones.

## 7. La vía alternativa y cuántos vectores sirven

La [formulación por sumas pequeñas](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/WeightVectorSmallSharesSeven.lean#L17-L33) separa dos condiciones. `ChosenBadp` exige que la suma de posiciones malas del §2, con pesos $h_p$, sea a lo sumo $t x^{-2+\varepsilon}$. Para $C_b\ge0$ se deduce de las hipótesis anteriores por [`chosenBadp_of_old`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/LossesSmallShares.lean#L357-L407). En efecto, $H_B\le2x^{\varepsilon/3}$ y eventualmente $16C_b\le x^{2\varepsilon/3}$. Por su parte, `ChW_at` pide

$$
 W(o):=2U(o)+4V(o)\le x^{-9}.
$$

[`ChosenW`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/WeightVectorSmallSharesSeven.lean#L44-L59) selecciona pesos para los que vale esta última desigualdad en todos los miembros compatibles. [`chosenW_of`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/LossRequirementsOfSmallShares.lean#L253-L286) la obtiene a partir de `LinkG` y los tamaños incluidos en la familia. En efecto, $W\le(2/\theta+4)V$ y $H\le2x^{\varepsilon/3}$. Basta aplicar [la cota de la media y el transporte a los miembros](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/LossRequirementsOfSmallShares.lean#L288-L329).

**Una consecuencia cuantitativa.** Conservemos los exponentes antes de su última simplificación en [`size_alt_alt`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/LossRequirementsOfSmallShares.lean#L173-L220). Bajo `SizeN`, `SizeM` y `SizeTT`,

$$
\begin{aligned}
 m&\le x^{\varepsilon/100+(1-\varepsilon/8)/2},\\
 t&\le 2x^{2+8\varepsilon+\varepsilon/100-\varepsilon/8}.
\end{aligned}
$$

Usando $2x^\varepsilon+4\le6x^\varepsilon$ resulta

$$
\begin{aligned}
 \mathbb E W
 &\le (2x^\varepsilon+4)mt x^{-12}\,2x^{\varepsilon/3}\\
 &\le24x^{-19/2+(10999/1200)\varepsilon}.
\end{aligned}
$$

Cada vector que incumple el umbral aporta más de $x^{-9}$ a la suma de los $W(o)$. Al dividir por el tamaño de la caja se deduce

$$
 \frac{\#\{o\in\Omega:W(o)>x^{-9}\}}{\#\Omega}
 \le24x^{-1/2+(10999/1200)\varepsilon}
 \longrightarrow0 .
$$

El exponente es menor que $-1/4$ en el intervalo fijado. Así, la proporción de vectores que sirven tiende a uno. La afirmación se refiere a la medida uniforme sobre la caja. Los miembros de la familia podrían realizar unos vectores con mayor multiplicidad que otros. Para cada vector que pasa la prueba, $4V\le W$ y $4U\le2W$ dan, usando $a=xb$,

$$
 \mathrm{IO}\le Qx^{-8},\qquad
 \mathrm{ASK}-G_a\le D_{\rm det}+2Qx^{-8}.
$$

La estimación de la proporción y estas dos consecuencias se deducen aquí en español. El término de `tPrHigh` sigue presente.

**Qué cambia al usar [`lossF_of_7W`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/LossesSmallShares.lean#L298-L313).** [`losses_of_small_share_weight`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/LossRequirementsOfSmallShares.lean#L86-L101) usa `ChosenTT`, `ChosenBadp` y `LinkG` para obtener, pasado un umbral común, la implicación `ChW_at` $\Rightarrow$ `Loss_at` con $e_L=0$ en cada miembro. [`stLoss7W`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/LossRequirementsOfSmallShares.lean#L153-L167) la combina con `ChosenW` tomando el máximo de los dos umbrales. La conclusión `LossF` sólo cuantifica sobre miembros compatibles. Si ninguno realizara los pesos, la implicación universal sería vacía. Por eso esta derivación puede prescindir de `CoverAll` hasta el momento de pedir realizaciones.

`ChosenWS` agrega la existencia de un miembro compatible y permite obtener `LossFS` por `lossF_of_7`. Un único miembro tampoco proporciona todas las traslaciones. El [ensamblaje global](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/QuadraticLogDerivCongr.lean#L1879-L1887) conserva el cubrimiento y las demás hipótesis de conteo, pendientes, rango, marco y caracteres.

## 8. Alcance para la Nota 9

Con las hipótesis de la [entrada anterior](De-los-defectos-a-las-pendientes.md) y las de la proposición del §1 para la misma familia, el exponente del presupuesto por traslación se reduce a

$$
 C_*=\max\{e_D+1,e_L+2,3\}=\max\{e_D+1,3\}.
$$

En particular, si se logra justificar $e_D\le2$, ese máximo será $3$. La [Nota 9](tex/capitulos/09-parametros-y-ventanas-comunes.tex) usa en su especialización $e_D=2$, $e_L=0$ y la expresión aditiva $C=e_D+e_L+3=5$. Son dos cuentas distintas. La presente reconstrucción justifica condicionalmente el valor de $e_L$. Sigue pendiente rastrear el coste de la evaluación que fija $e_D$. Se mantiene la [distinción de uniformidad de (26.32)](Uniformidad-26-32.md).

**Fuentes y control.** Los enlaces al código remiten a la revisión `7cbf7a0`. Se han cotejado enunciados y pasos de las pruebas por lectura estática. La elección por minimización del §4 y el recuento del §7 son argumentos desarrollados aquí. El [registro](REGISTRO.json) conserva los intervalos consultados y los controles aritméticos. Esta lectura no constituye una nueva ejecución de Lean.
