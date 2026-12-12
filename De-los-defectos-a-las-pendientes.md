# De los defectos a las pendientes

**Nota de investigación · 12 de diciembre de 2026 · Lectura posterior a H9.80**

[Seguimiento](Seguimiento-Riemann.md) · [La serie de Selmer](Selmer-torres-y-ventanas.md) · [Nota 5](tex/capitulos/05-marcos-y-pendientes.tex) · [Nota 6](tex/capitulos/06-periodos-y-torres-theta.tex) · [Nota 9](tex/capitulos/09-parametros-y-ventanas-comunes.tex) · [Nota 25](tex/capitulos/25-comparacion-integral-theta-y-defecto-aritmetico.tex)

En el paso $j$ de la torre theta aparece un defecto ponderado $\eta_j$. Al sumar las cotas de la nota anterior apareció el factor $mD^0$. La fórmula de pendiente de la Nota 25 contiene además un 2. ¿Cuánto hay que cargar finalmente al presupuesto de la Nota 9?

**Resultado.** Llamemos $\beta$ a la cota por unidad de rango de cada paso. El término que procede de las longitudes aporta a lo sumo **$m\beta$** al error de la comparación de base. Se cancela $D^0$ al dividir por el rango positivo de la base. Cada paso admite la misma cota y hay $m$ pasos. El 2 de la pendiente duplicada merece un examen aparte. El defecto interviene en una cota de un índice hermitiano que ya forma parte de la comparación de determinantes. El retorcimiento común aparece duplicado y se cancela al comparar las dos pendientes.

Los §§1–5 reconstruyen esta cuenta con sus hipótesis. El §6 demuestra una cota uniforme del presupuesto completo **por traslación**. La demostración numérica presupone las comparaciones geométricas y los controles de ventana allí especificados.

## 1. Qué se suma y sobre qué lugares

Fijemos un miembro de la familia y pongamos

$$
\begin{gathered}L=x^\varepsilon,\quad b=\exp L,\quad f=2n,\\
B_0=fmbL,\quad N_c=\frac{v_2kbL^2}{n^2},\quad
\beta=C_\eta L(B_0+N_c).\end{gathered}
$$

Aquí $v_2=\#T_2$. La [entrada `DIVinN_at`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalTheoremInputs.lean#L59-L63) da $\eta_j\le D^0\beta$ para $1\le j\le m$. Podemos usar $C_\eta=|C_N|+1$ bajo las hipótesis del [§6 de la nota anterior](Selmer-torres-y-ventanas.md). Reservaremos $c_e$ para la constante que debe cubrir también otros errores.

Sea $K$ el cuerpo de coeficientes. Para un lugar finito $w$ escribimos

$$
\ell_w=\frac{\log\mathrm Nw}{[K:\mathbb Q]},\qquad
e_w=e(w/p),\qquad
\eta_j=\sum_{w\in S,\ \mu_w\ne\mu_0}\ell_w e_w\eta_{j,w}.
$$

El [peso local](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/DataArith.lean#L39-L42) ya contiene el divisor $[K:\mathbb Q]$. El índice de ramificación en [`etaSum`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalTheoremInputs.lean#L34-L38) devuelve la longitud entera a partir de la longitud normalizada.

La comparación de retículos emplea un conjunto $\mathrm{Tw}$ de lugares retorcidos. Para $i\in\{0,\ldots,m-1\}$ y $j=i+1$, llamemos $\lambda_{j,w}$ a [la longitud entera `etaJW`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/Divisibility/LiftLat.lean#L116-L124) en la componente seleccionada por $\mu_w$. La [compatibilidad numérica](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/Divisibility/SumLeEtaSumNum.lean#L18-L44) identifica $\lambda_{j,w}=e_w\eta_{j,w}$ bajo la correspondencia de lugares. La [condición `TieTwRec`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/Divisibility/LinkDefN.lean#L34-L40) solo da una inclusión de conjuntos. Como los sumandos son no negativos y la correspondencia es inyectiva, [se obtiene](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/Divisibility/SumLeEtaSumNum.lean#L45-L58)

$$
\sum_{w\in\mathrm{Tw}}\ell_w\lambda_{j,w}
\le\eta_j\le D^0\beta .
$$

Así, una cota del total sobre todos los pasos perdería información que todavía se necesita. [`inpAt_of_alt`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/ThirdPlaceSeries/InpAtOf.lean#L23-L35) recibe la desigualdad **para cada** $j$ y [aplica `inEta3_num`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/ThirdPlaceSeries/InpAtOf.lean#L46-L56) antes de construir las entradas de la comparación.

## 2. El rango que se cancela

Hay tres igualdades que conviene probar por separado.

1. La [igualdad a nivel pequeño](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalTheoremInputs.lean#L48-L53) identifica $D_j^0=D^0$ al preparar `DIVinN`. Ya se utilizó en la estimación del §1.
2. El dato [`hD` de `inEta_num`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/Divisibility/SumLeEtaSumNum.lean#L60-L84) identifica $D^0$ con la dimensión en la componente de referencia $\mu_0$ al nivel elegido. La fuente escribe esta última dimensión mediante `dZ` del bloque de referencia.
3. En los datos de filas, [`dQ_eq`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/IndefiniteForms/IndefUse.lean#L109-L111) identifica esa dimensión con el rango $D$ de la base. La biyección de los espacios da la igualdad de dimensiones. Además, [`rankZ` y `D_pos`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/IndefiniteForms/IndefUse.lean#L136-L146) dan, bajo las condiciones de buena definición requeridas, el rango $D$ de los bloques levantados y la positividad de $D$.

Hasta aquí se podía multiplicar por un rango nulo. Ahora se usa $D>0$. En particular,

$$
\frac{1}{D}\sum_{w\in\mathrm{Tw}}\ell_w\lambda_{j,w}
\le\frac{D^0}{D}\,\beta=\beta .
$$

La igualdad entre los rangos se usa en el nivel de base. El cambio posterior de nivel tiene una pérdida propia.

### Los denominadores adicionales

Sea $s$ un entero positivo de comparación y sea $d_g>0$ un múltiplo común de todos los enteros $G_{j,w}$ que la fuente llama `DG` en los bloques pertinentes. Escribimos $\nu_w$ para la valoración aditiva entera. La cantidad que entra en [`etaYOf`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/Divisibility/LinkDef.lean#L85-L94) es

$$
\widehat\eta_{j,w}
=\lambda_{j,w}+D\bigl(\nu_w(G_{j,w})+\nu_w(s)\bigr).
$$

Para un entero $a>0$, el ideal $(a)$ tiene norma $a^{[K:\mathbb Q]}$. Por factorización de ideales, $\sum_w\ell_w\nu_w(a)=\log a$. Restringir la suma a $\mathrm{Tw}$ solo puede disminuirla. Como $\nu_w(G_{j,w})\le\nu_w(d_g)$, [el cálculo con los denominadores](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/Divisibility/TwistedPlaceEtaSumLeExtended.lean#L63-L96) da

$$
\begin{aligned}
\frac{1}{D}\sum_{w\in\mathrm{Tw}}\ell_w\widehat\eta_{j,w}
&=\frac{1}{D}\sum_{w\in\mathrm{Tw}}\ell_w\lambda_{j,w}
 +\sum_{w\in\mathrm{Tw}}\ell_w\bigl(\nu_w(G_{j,w})+\nu_w(s)\bigr)\\
&\le\beta+\log d_g+\log s=:E_{2,j}.
\end{aligned}
$$

Por tanto, $\sum_j E_{2,j}=m\beta+m\log d_g+m\log s$. El múltiplo común permite una misma cota aunque el entero local cambie con $w$. La suma sobre lugares se ha efectuado antes de volver a contar los pasos.

## 3. Dónde aparece el factor dos

### Un índice de inclusión y un índice hermitiano

Si $C\subseteq T$ son retículos completos de rango $D>0$ con las mismas métricas, la Nota 25 da

$$
\mu_2(T)-\mu_2(C)=\frac{2}{D}\sum_w\ell_w
\operatorname{long}_w(T_w/C_w).
$$

En particular, si un retorcimiento amplía en $\sigma_w$ unidades cada una de las $D$ direcciones, el índice local aporta $D\sigma_w$. [`ShiftMu`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/QuotientMetricDivisors/DivIntoDualShift.lean#L52-L61) da el cambio de pendiente $2\sum_w\ell_w\sigma_w$, con signo según la dirección del cambio, también para desplazamientos enteros de soporte finito.

En el cálculo de las filas se plantea otra pregunta. Sea $T$ el retículo proyectado, $C$ el retículo de corte y $T^\#$ el dual hermitiano de $T$. Se tiene [$C\subseteq T$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/Divisibility/LiftLat.lean#L202-L213) y $\lambda_{j,w}=\operatorname{long}_w(T_w/C_w)$. El [índice relativo con signo](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/HermitianLattices/StatementLat.lean#L92-L99) se define por

$$
[A:B]_w=\operatorname{long}_w(A_w/(A_w\cap B_w))
-\operatorname{long}_w(B_w/(A_w\cap B_w)).
$$

Tomando un subretículo común de índice finito se comprueba la aditividad en una cadena, aun sin inclusiones sucesivas. El término de Gram que se necesita es

$$
j_{T,w}=[T:T^\#]_w
=[T:C]_w+[C:T^\#]_w
=\lambda_{j,w}+[C:T^\#]_w .
$$

Supongamos que $\pi_w^{r}C_w\subseteq T^\#_w$, con $\pi_w$ un uniformizante y $r\ge0$. Entonces $[C:T^\#]_w\le[C:\pi_w^r C]_w=Dr$. Esta es la [comparación local por el dual de la proyección](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/QuotientMetricDivisors/HermitianTwistDivisors/AuxStatement14.lean#L348-L380). En la aplicación, la [comparación de las clases](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/QuotientMetricDivisors/HermitianTwistDivisors/ClassSumDualGeOfFamily.lean#L150-L160) y [la cota del exponente](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/Divisibility/LiftLatLemmas.lean#L344-L363) permiten tomar $r=J_{j,w}+\nu_w(G_{j,w})+\nu_w(s)$. La [desigualdad `jw_le`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/Divisibility/LiftLatLemmas.lean#L663-L668) y la hipótesis $J_{j,w}\le e_w J^0_{j,w}$ [dan finalmente](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/Divisibility/TwistedPlaceEtaSumLeExtended.lean#L30-L61)

$$
j_{T,w}\le D e_wJ^0_{j,w}+\widehat\eta_{j,w}.
$$

El sumando $\lambda_{j,w}$ procede de **un solo** tramo del índice relativo. Aplicarle la fórmula de diferencia de pendientes de $T$ y $C$ alteraría la cantidad que se está estimando.

**Ejemplo local.** En rango uno, con la forma estándar sobre $\mathbb Q_p$, sean $T=\mathbb Z_p$ y $C=p^3\mathbb Z_p$. Entonces $T^\#=T$, $[T:C]_p=3$ y $[C:T^\#]_p=-3$. El índice hermitiano de $T$ vale cero. En cambio, para los retículos globales $\mathbb Z$ y $p^3\mathbb Z$ con métrica usual, la diferencia de pendientes duplicadas vale $6\log p$. Los dos cálculos son compatibles.

### La suma que usa el determinante

El término [`Aw`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/IndefiniteForms/IndefSide.lean#L275-L285) suma dos índices de transporte, uno en $w$ y otro en su conjugado, y un índice hermitiano $j_{T,w}$. En [`BoundsSum`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/QuotientMetricDivisors/StatementACE.lean#L43-L57) las dos cotas locales tienen la forma

$$
\begin{aligned}
\sum_j (I_{w,j}+I^c_{w,j})
 &\le D\left[\sum_j(2F_{w,j}+r_{w,j})+\frac{2}{p_w^2}\right],\\
j_{T,w}&\le D e_wJ^0_{j,w}+\widehat\eta_{j,w}.
\end{aligned}
$$

Aquí $p_w$ designa el parámetro local `ell` de la primera cota y $F_{w,j}=e_w F^0_{w,j}$ en los lugares retorcidos. Las cotas se combinan sobre un soporte común con las condiciones prescritas fuera de $\mathrm{Tw}$. [La suma ponderada](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/QuotientMetricDivisors/HermitianTwistDivisors/BoundsSum.lean#L26-L76) divide por $D$ y conserva el 2 del primer renglón y el coeficiente 1 del segundo. Con $F_*=\sum_j\sum_{w\in\mathrm{Tw}}\ell_w F_{w,j}$, [la conclusión de base](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/IndefiniteForms/IndefUse.lean#L271-L294) es

$$
\mu_{\rm base}-\overline{\log\kappa}
\le\sum_j L_{3,j}+2F_*+L_G+\sum_j(E_{1,j}+E_{2,j})+E_3.
$$

$E_{1,j}$ comprende el error de transporte y el término de exponente. $E_{2,j}$ es el del §2. El [paso por el covolumen del dual](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/DivisorInequality/DivisorInequalityProofs/BaseLevelBoundsWithCovolumeHolds.lean#L47-L69) utiliza la [normalización duplicada](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/QuotientMetricDivisors/Statement.lean#L31-L36). La comparación ya está expresada en esas unidades.

## 4. Del nivel de base a la evaluación

### Qué más debe cubrir la constante

En la [especialización a los retículos levantados](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/Divisibility/TwistedPlaceEtaSumLeExtended.lean#L262-L280) se toman $L_G=\lambda_0+\log s$, $E_3=1$ y $E_{2,j}=\beta+\log d_g+\log s$. Sea $P_\Omega$ la contribución principal del periodo en la comparación de base y supongamos $\sum_j L_{3,j}\le P_\Omega+E_{L3}$. Para pasar al [presupuesto `errB`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/Divisibility/Inputs.lean#L198-L206) se pide, entre otras condiciones, [la desigualdad](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/Divisibility/TwistedPlaceEtaSumLeExtended.lean#L154-L170)

$$
\begin{aligned}
E_B&=E_{L3}+\lambda_0+\log s+\sum_j E_{1,j}+1\\
&\qquad +m(\beta+\log d_g+\log s)\\
&\le c_e\,mL(B_0+N_c).
\end{aligned}
$$

Se ve ahora qué parte queda por demostrar si solo se conoce la cota de Selmer. Al restar $m\beta$, todos los demás sumandos deben caber en $(c_e-C_\eta)mL(B_0+N_c)$. La presencia de $\log s$ tanto fuera como dentro de la suma procede de dos comparaciones diferentes. Una controla el determinante del bloque de referencia y la otra, el índice de cada levantamiento.

### La pérdida del cambio de nivel

Escribamos $\mu_0'=\mu_{\rm base}-\overline{\log\kappa}$ y $\mu_1'=\mu_{\rm col}-\overline{\log\kappa}$. El [cambio de nivel `Passage`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/IndefiniteForms/IndefSide.lean#L336-L343) conserva la normalización por $\kappa$. Para los parámetros $\delta_0,H,\Lambda$ de esta comparación se usa

$$
\mu_1'\le\mu_0'+3\delta_0(\mu_0'+H+28\Lambda)+28\Lambda .
$$

El [argumento de paso](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/Divisibility/ConstantGeTwentyEight.lean#L211-L245) requiere $0\le\delta_0$, $Q_0\ge1$, $3\delta_0 Q_0\le1$ y $\mu_0'+H+28\Lambda\le Q_0$. Así $\delta_0\le1/3$ y el término multiplicado por $3\delta_0$ cuesta a lo sumo 1. Con $\Lambda\le\lambda_0$, $\lambda_0\ge0$, $m\ge1$ y $C_0\ge28$ se obtiene

$$
\mu_1'\le\mu_0'+1+C_0m\lambda_0 .
$$

Aquí se compara una pendiente con otra mediante una desigualdad. En particular, no hace falta identificar el rango del nuevo nivel con $D^0$.

### La conclusión que se entrega para cada palabra

[`divClausesR_of`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/Divisibility/ConstantGeTwentyEight.lean#L184-L209) reúne la integralidad de la evaluación desplazada, el control de la norma al cuadrado, la comparación de pendientes y la fórmula del desplazamiento. La [tercera cláusula](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/Divisibility/ConstantGeTwentyEight.lean#L111-L121), con [`RecNums.divIneq`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/Divisibility/DivisionHeightBoundStatement.lean#L131-L157) y las demás cotas numéricas de ese resultado, es

$$
\mu_1'+h_u^{\rm bruto}-2F_*\le\mathrm{rhs}_u .
$$

Para volver a los datos de la familia se identifican [la pendiente dual, la altura y el término común](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/Divisibility/RecBridge.lean#L179-L199). Si $\mu_*=\mu_{\rm col}$ y $h_u=h_u^{\rm bruto}-\overline{\log\kappa}$, el lado izquierdo es $\mu_*+h_u-F_o$, con

$$
F_o=2F_*,\qquad \operatorname{sz}_w(z)=2\ell_w e_wz.
$$

La [definición de `Fo`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/DataParams₂.lean#L203-L220) ya incluye el 2 por medio de `sz`. El [lado derecho antes de ampliar las constantes](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/Divisibility/Inputs.lean#L200-L206) es

$$
\mathrm{MAIN}_u+(50C_0+10)t a L_a
+60c_e\,mL(B_0+N_c),
$$

donde $t=\#T_1$ cuenta posiciones superiores, $a=xb$ es la [escala de amplitud](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/DataParams₂.lean#L27-L31) y $L_a=\log(a\,\mathrm{rd}_E)$. En particular, $t$ ya no denota el corte de los torcidos de Selmer. La [expresión principal](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/DataParams₂.lean#L224-L234) es

$$
\mathrm{MAIN}_u=S_{\rm div}-A_\Sigma\log T_u,\quad
S_{\rm div}=m\sum_{\tau\in T_1}\bigl(\phi(a_\tau)-a_\tau\log\Omega\bigr),
$$

con $A_\Sigma=\sum_\tau a_\tau$ y $\phi(z)=z\log z-z$, extendida en cero por continuidad. [`rhs_le_record`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/Divisibility/RecBridge.lean#L261-L286) permite tomar $c_D\ge\max(0,50C_0+10,60c_e)$ y $e_D\ge1$ para esta desigualdad si $L_a\ge0$. Las otras cláusulas pueden requerir aumentar $c_D$. Con $E_D=c_DtaL_a+c_Dm(B_0+N_c)x^{e_D\varepsilon}$, queda

$$
\boxed{\mu_*+h_u-F_o\le S_{\rm div}-A_\Sigma\log T_u+E_D.}
$$

**Precisión sobre los nombres.** En la revisión cotejada conviene distinguir tres enunciados que en el seguimiento quedaron agrupados bajo «DIVt». [`LinkDIVt`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalTheoremInputs.lean#L77-L95) significa la implicación

$$
\mathrm{LinkEta}\ \Longrightarrow\
\bigl(\mathrm{DIVinN}\Longrightarrow\mathrm{LinkDIV}\bigr).
$$

`LinkEta` es el [cubrimiento local](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalTheoremInputs.lean#L45-L50). `LinkDIV` afirma la existencia de una constante y un umbral comunes para todas las cláusulas de `LinkDIV_at`. Además de la desigualdad encuadrada incluye las condiciones de evaluación, marco, anulación, identidad de Bessel, plenitud, altura, nivel y variación entre palabras. La [construcción por filas](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/Divisibility/RecBridge.lean#L534-L572) usa datos adicionales de compatibilidad y un máximo de umbrales. En esa demostración concreta el primer antecedente se descarta al introducirlo. La [versión para las familias construidas](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/ThirdPlaceSeries/DIVRecBridgeSel.lean#L193-L201) exige los datos y cotas del núcleo de evaluación.

Por último, [`data_DIV`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/QuadraticLogDerivCongr.lean#L580-L590) transporta la desigualdad encuadrada a [`DIV` en los datos de promedios](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/RankGapBounds/MeanBoundSecondForm.lean#L111-L121). Esta última es la que aporta $E_D$ al presupuesto. Contar también la implicación `LinkDIVt` como una partida de error sumaría dos veces el mismo argumento.

## 5. Qué se cancela al promediar

Fijemos una traslación $u_0$ y una palabra $u$. Denotemos por $G_a$ la ganancia finita común y por $E_u$ la corrección de nivel. La [cota inferior de la pendiente desplazada](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/QuotientSlopeBoundsWith.lean#L19-L25) es

$$
\mu(N_u)\ge\mu(M_u)+G_a+F_o-E_u-\mathcal L_u .
$$

Al despejar $h_u$ en el §4 y restarlo, los términos $F_o$ se cancelan **antes** de cualquier estimación absoluta. Resulta

$$
\mu(N_u)-h_u\ge
\mu(M_u)+G_a+\mu_*-S_{\rm div}
+A_\Sigma\log T_u-E_u-E_D-\mathcal L_u.
$$

La [estimación de nivel y el conteo](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/QuotientSlopeBoundsWith.lean#L24-L32) dan $|E_u-mA_\Sigma\ell_g|\le mc_E B_0$ y

$$
\log T_u\ge W(u_0)+m\ell_g-E_T,\qquad
W(u_0)=\sum_j\frac1f\sum_\rho\log(w_{j,\rho}v/\pi).
$$

Como $A_\Sigma\ge0$, se obtiene $A_\Sigma\log T_u-E_u\ge A_\Sigma W(u_0)-A_\Sigma E_T-mc_EB_0$. Se ha cancelado el nivel. Por último, al sustituir $\log\Omega=\gamma_E+\log(\pi/v)-\Re\ell_\kappa$ en $S_{\rm div}$ se cancela $\log(v/\pi)$, y [la identidad del término principal](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/ChainSlopeWindows/LevelOfCongruence.lean#L105-L111) da

$$
S_{\rm div}-A_\Sigma W(u_0)=\mathrm{Main}(u_0).
$$

Por eso [`Main`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/RankGapBounds/MeanBoundSecondForm.lean#L105-L109) depende de la traslación, mientras que `MAIN` del §4 aún dependía de la palabra. Este cálculo es el de las Notas 6 y 9 en la notación de los datos formales.

### El segundo denominador

En [el modelo de la familia](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/QuadraticLogDerivCongr.lean#L464-L502) el peso de cada palabra es $d_u=\operatorname{rk}N_u$. La [pendiente media del marco](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/DataArith.lean#L126-L135) es

$$
s_{\rm mar}=\sum_u p_u\bigl(\mu(N_u)-h_u\bigr),\qquad
p_u=\frac{d_u}{\sum_v d_v}.
$$

La familia de palabras es finita y no vacía. [`MuRank`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/AdmissibleParameterJoins/SumLogPrimeFactorsLe.lean#L717-L722) exige rangos positivos desde un umbral común. Con la plenitud y las demás entradas [interviene en `LinkMu`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/AdmissibleParameterJoins/SumLogPrimeFactorsLe.lean#L775-L783). Así $\sum_v d_v>0$ y los pesos suman 1. Para cualquier coste común $A$, se tiene $\sum_u p_u A=A$. En particular, el promedio conserva $E_D$ entero. El $m$ que apareció al sumar los pasos permanece en él. Para el retículo de llegada, [`latF`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/QuadraticLogDerivCongr.lean#L1335-L1352) pide además `RRRankF`, la positividad eventual del rango de `RR`. La positividad de los rangos de las palabras no prueba esta última condición.

La [comparación del marco](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/RankGapBounds/MeanBoundSecondForm.lean#L151-L163) usa además $(1-\delta)^{-1}$, donde [el rango retenido satisface](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/DataRows.lean#L68-L78) $D_{\rm filas}=(1-\delta)D_{\rm total}$. Ese inverso multiplica la pérdida espectral del marco. La fórmula del [error por traslación](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/QuotientSlopeBoundsWith.lean#L41-L54) deja $E_D$ fuera del paréntesis. La positividad permite formar los cocientes y la cota $\delta\le\bar\delta\le1/2$ limita esta pérdida.

**Comprobación.** Si $m=3$, $D^0=D=6$ y cada paso admite un defecto 18, el total antes de normalizar es 54 y el término de longitudes cuesta a lo sumo 9. Para dos palabras de rangos 2 y 5, el promedio de esta cota común sigue siendo $(2\cdot9+5\cdot9)/7=9$. Se han omitido en esta cuenta los demás costes para aislar el efecto de los rangos.

## 6. Una cota común para cada traslación

El resultado [`each_unit_bound_statement`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/ChainSlopeWindows/LevelOfCongruence.lean#L175-L197) da, con las [hipótesis de `PointwiseBoundVariant`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/QuotientSlopeBoundsWith.lean#L67-L75),

$$
\Delta_{u_0}=\mathrm{ASK}(u_0)-\mathrm{Main}(u_0)\le E(u_0),
\qquad E(u_0)=\mathrm{ErrX5at}(u_0).
$$

Se reciben la configuración de pesos y rangos, `DIV`, las comparaciones de nivel y altura, el conteo, las cotas de pendientes iniciales y de cocientes, el control de las pérdidas, la desigualdad del marco, su cota de altura y los parámetros espectrales. La [estimación inferior del promedio](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/ChainSlopeWindows/LevelOfCongruence.lean#L50-L66) usa las cancelaciones del §5. Para el resultado puntual, [`LossBounds`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/QuotientSlopeBoundsWith.lean#L34-L43) exige las dos cotas de pérdida en cada traslación. Una estimación de su media por sí sola sería insuficiente.

### El exponente y las hipótesis

En la notación de la [Nota 9](tex/capitulos/09-parametros-y-ventanas-comunes.tex) escribamos

$$
P=ta\left(1+\frac{m^2}{k}\right)+m(B_0+N_c).
$$

Esta es la expresión [`ErrText`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/ErrorFormsWeakWindowsFalse.lean#L16-L26). En el modelo $a=xb$ y $a_\tau\le2a$. Por tanto, al tomar en la Nota 9 la cota de amplitudes $a_E=2xb$, se cumple $P\le\mathcal B$. Esta elección evita suponer que todos los $a_\tau$ son menores o iguales que $xb$.

La [demostración de `error_sizes`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/ChainSlopeWindows/SubThreeMulLogTwoLe.lean#L259-L317) acota la expresión media con exponente $e_D+e_L+3$, donde $e_L$ es el exponente de la pérdida finita. En [el archivo `ErrorFormsEventualPowerBound`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/ErrorFormsEventualPowerBound.lean#L11-L45) se **define** una proposición con un máximo en lugar de esa suma. La siguiente demostración es una deducción del cuaderno a partir de las fórmulas de error. No presupone que declarar una proposición en Lean equivalga a demostrarla.

**Proposición.** Bajo [`ErrWindows` y `LargeX`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/ErrorFormsWeakWindowsFalse.lean#L28-L52), para los datos finitos y las familias de palabras no vacías de la comparación, se cumple simultáneamente

$$
E(u_0)\le x^{C_*\varepsilon}P\quad\text{para todo }u_0,\qquad
C_*=\max\{e_D+1,e_L+2,3\}.
$$

La misma cota vale para [`errorTermWith`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/QuotientSlopeBoundsWith.lean#L56-L65), donde se sustituye el logaritmo del número de palabras por su media uniforme. En particular, si $e_D\le2$ y $e_L\le1$ se puede tomar $C_*=3$. Es una condición sobre los exponentes disponibles.

**Demostración.** Pongamos $y=x^\varepsilon$, $y_D=y^{e_D}$, $y_L=y^{e_L}$, $V=\max(y,y_L)$ y $Z=\max(y_D,yV)$. Denotemos por $K_1\ge0$ una cota común para los siete coeficientes no negativos de [`ConstsBound`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/ErrorFormsWeakWindowsFalse.lean#L21-L26). Sean $g=1+e_K$, $h=1+c_{HH}$ y $R=(1+K_1)^2gh$, con $e_K,c_{HH},e_D,e_L\ge0$. La hipótesis de escala grande es

$$
\log x\le y,\qquad 200R\le y.
$$

Reunimos las consecuencias de la ventana que usaremos. Se tiene $x\ge1$, $0<\varepsilon\le1$, $t\ge1$, $1\le b$, $xb\le a$, $m\le x^{1/2+\varepsilon/2}\le x$, $xm\le k$ y $1\le k\le\min(a,x^{e_K})$. Además,

$$
\begin{gathered}
0\le L,L_a\le2y,\qquad 0\le kb'\le a,\qquad
0\le X''\le a,\qquad 0\le A_\Sigma\le 2ta,\\
B_0,N_c\ge0,\qquad
\log\#W_{u_0}\le(k-3)\log2\le k,\qquad
\bar\delta\le1/2 .
\end{gathered}
$$

Aquí $W_{u_0}$ es el conjunto de palabras de la traslación. Distinguimos la cota espectral de las cotas aritméticas. Con $\bar\eta,\bar e\ge0$, la condición adicional de `ErrWindows` dice que

$$
T_{\rm esp}=(\bar\eta+4\sqrt{\bar e})\,x^{c_{HH}}b
\le K_1 y\,ta.
$$

Que $\bar\eta$ y $\bar e$ estén acotados por 1 no bastaría en general, debido a $x^{c_{HH}}$. El [contraejemplo a la versión débil](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/ChainSlopeWindows/SubThreeMulLogTwoLe.lean#L462-L488) explica por qué se conserva esta entrada. En [el ensamblaje de la familia](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/QuadraticLogDerivCongr.lean#L1052-L1066), el término espectral se acota primero por $6b$ y se usa $b\le ta$.

Tenemos $mb\le a$, $m/k\le1$, $\log k\le gy$, $\log(1+x^{c_{HH}})\le hy$. Cada una de las cantidades $1,b,ta,ta\,m^2/k,mB_0,mN_c$ es a lo sumo $P$. Para seguir las constantes escribimos [la expresión puntual](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/QuotientSlopeBoundsWith.lean#L37-L54) del modo siguiente, con $c_T,c_S,c_1,c_L$ para los coeficientes de conteo, pendiente, comparación de cocientes y pérdida.

$$
\begin{aligned}
P_L&=c_Ltmb\,y_L,\\
M_L&=c_1P_L+c_1tm(a/k+b')c_TmL+c_1X''+1,\\
V_0&=2mc_EB_0+c_H(taL_a+mB_0)+A_\Sigma c_T\log k,\\
U&=c_StaL_a(2+m/k)+V_0+c_1mB_0+M_L .
\end{aligned}
$$

La expresión de $V_0$ es [`Vvar`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/RankGapBounds/MeanBoundSecondForm.lean#L161-L167). El error completo es

$$
\begin{aligned}
E(u_0)={}&A_\Sigma c_T L_a(1+m^2/k)+E_D+mc_EB_0\\
&+c_S taL_a(1+m/k)+\log\#W_{u_0}+P_L+M_L\\
&+\frac{4\log(1+x^{c_{HH}})(U+b)+T_{\rm esp}}{1-\bar\delta}.
\end{aligned}
$$

Primero, $P_L\le K_1 y_LP$. La desigualdad $b'\le a/k$ controla el término de $M_L$ que contiene dos factores $m$,

$$
c_1tm(a/k+b')c_TmL
\le4K_1^2 y\,ta\,m^2/k\le4K_1^2 yP.
$$

Por tanto $M_L\le7(1+K_1)^2VP$. Para $V_0$ los tres sumandos cuestan a lo sumo $2K_1P$, $3K_1 yP$ y $2K_1gyP$, respectivamente. Así $V_0\le7K_1gyP$. En $U+b$ el primer término cuesta a lo sumo $6K_1yP$. Sumando las otras cotas se obtiene

$$
U+b\le(6+7+1+7+1)(1+K_1)^2gVP
=22(1+K_1)^2gVP .
$$

Como $(1-\bar\delta)^{-1}\le2$ y $yV\le Z$, la última línea de $E(u_0)$ cuesta a lo sumo

$$
176RZP+2K_1 yP\le178RZP.
$$

Para las dos primeras líneas se pueden leer directamente los siguientes coeficientes de $RZP$.

| Partida | Cota antes de usar $RZP$ | Coeficiente |
| --- | --- | ---: |
| Conteo | $4K_1yP$ | 4 |
| Evaluación $E_D$ | $K_1(2y+y_D)P$ | 3 |
| Nivel | $K_1P$ | 1 |
| Pendiente inicial | $4K_1yP$ | 4 |
| Número de palabras | $P$ | 1 |
| Pérdida finita $P_L$ | $K_1y_LP$ | 1 |
| Comparación $M_L$ | $7(1+K_1)^2VP$ | 7 |

La suma es 21. En consecuencia,

$$
E(u_0)\le199RZP\le yZP
=\max(y^{e_D+1},y^{e_L+2},y^3)P
=x^{C_*\varepsilon}P .
$$

El único término que cambia en la versión media es $\log\#W_{u_0}$. Su media también está acotada por $P$. Esto demuestra las dos afirmaciones. El máximo aparece porque la pérdida finita pasa por el logaritmo del marco, mientras que $E_D$ se suma fuera de él. Ningún producto $y_Dy_L$ entra en la expresión original.

## 7. Qué se entrega a la Nota 9

Con todas las entradas puntuales del §6, un mismo sistema de parámetros para las traslaciones y las condiciones de tamaño de la Nota 9, podemos tomar

$$
\Delta_{u_0}\le E=x^{C_*\varepsilon}\mathcal B
\quad\text{para toda traslación }u_0 .
$$

Para $Q=tmb$ y $d=v_2/n$, la cota $\mathcal B/Q\le10x^{1/2+13\varepsilon/8}$ de esa nota y $d\ge x^{-\varepsilon}$ dan

$$
\boxed{\frac{2E}{Qd}\le20x^{1/2+(C_*+21/8)\varepsilon}.}
$$

Este último 2 procede del coeficiente $Qd/2$ del selector de caracteres. Es independiente del 2 de la pendiente. Si, por ejemplo, $e_D=2$ y $e_L=1$, la suma de exponentes daría $C=6$ y la proposición da $C_*=3$. El exponente adicional tras normalizar baja en ese caso de $69\varepsilon/8$ a $45\varepsilon/8$.

### Cuándo se puede tomar $e_L=0$

El [enunciado `StLoss`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/SuppSat.lean#L12-L16) y [su demostración por `stCore`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/GlobalTheory/PowFourLtCeilThresholdPrime.lean#L2156-L2158) permiten fijar $e_L=0$ si se dispone de `ChosenTT`, `ChosenBad` para el parámetro correspondiente, [`LinkG`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalTheoremInputs.lean#L122-L140) y `CoverAll`. El [paso intermedio](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/TopDensityNGeSixteen.lean#L1699-L1705) usa las estimaciones sobre primos de orden pequeño. Esta elección de exponente es independiente de $\varepsilon$, aunque el umbral y el coeficiente de la pérdida puedan depender de la familia.

Conviene leer el cuantificador de [`LossF`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/QuadraticLogDerivCongr.lean#L262-L267). Para cada escala suficientemente grande de la ventana se eligen dos sucesiones de pesos. Se controlan todos los miembros compatibles con esa elección. El [paso a `LossBounds`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/QuadraticLogDerivCongr.lean#L1022-L1028) aplica la cota en el miembro asociado a cada traslación y verifica la compatibilidad de los pesos. Con esas entradas, la proposición del §6 reduce el exponente a

$$
C_*=\max\{e_D+1,3\}.
$$

**Alcance.** Se obtiene una cota unilateral del exceso bajo hipótesis. [`LinkGLOBAL`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalTheoremInputs.lean#L158-L164) conserva la elección de evaluación y las entradas de ganancia finita, marco, proporción de filas, evaluación y pendientes. El [ensamblaje de estas entradas](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/QuadraticLogDerivCongr.lean#L1879-L1887) exige también las hipótesis de conteo, pendientes, rango, caracteres y cubrimiento. La cota $e_D\le2$ para la familia concreta sigue sin deducirse de este cálculo. El cálculo mantiene la distinción entre coeficientes uniformes y [cotas absolutas en (26.32)](Uniformidad-26-32.md).

**Para continuar.** Reconstruir la pérdida finita $\mathrm{ASK}-G_a$ y el término de órbitas $\mathrm{IO}$ de [`LossBounds`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SizeWindowBrackets/QuotientSlopeBoundsWith.lean#L34-L36) desde `LinkG`. Hay que reconstruir cómo se obtiene $e_L=0$ en `stCore`, qué aporta `CoverAll` y qué cambia en la [vía alternativa `lossF_of_7W`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalSchurBounds/LossesSmallShares.lean#L301-L306) antes de usar la extracción de la [Nota 4](tex/capitulos/04-identidad-de-caracteres.tex). Una cota solo para el promedio no justifica por sí misma el paso al selector.

**Control de fuentes.** Los enlaces al código se fijan en la revisión `7cbf7a0`. La prueba numérica del §6 y los ejemplos local y de promedios son desarrollos en español. El cotejo fue estático, sin ejecutar Lean. El [registro](REGISTRO.json) conserva los intervalos y las comprobaciones.
