# Qué potencia de ℓ anula los invariantes

**Nota de investigación · 12 de diciembre de 2026 · Lectura posterior a H9.80**

[Seguimiento](Seguimiento-Riemann.md) · [Uniformidad en (26.32), §§2–4](Uniformidad-26-32.md) · [Nota 26, §§26.10 y 26.18](tex/capitulos/26-levantamientos-locales-filas-y-control-uniforme.tex)

Una clase fija de $V/T$ admite un representante $y$ para el que cada diferencia $\sigma y-y$ pertenece a $T$. Sería un error concluir que $y$ es fijo. Por ejemplo, si un generador actúa en $\mathbb Q_5$ multiplicando por $6$, su único vector fijo es cero, pero fija la clase de $1/5$ módulo $\mathbb Z_5$. La diferencia vale $1$. El problema integral consiste en acotar qué denominador puede tener un representante de una clase fija.

**Resultado.** En el caso dividido del §2 de la nota anterior, con sus hipótesis y las elecciones canónicas, basta el exponente entero

$$
C_\ell=2+r\bigl(4+2\lfloor\log_\ell(2H)\rfloor\bigr),
\qquad H=\lfloor 2e^L\rfloor+1.
$$

Se obtiene $\ell^{C_\ell}A_u^{G_u}=0$ para cada columna $u$ y, en particular,

$$
\frac{h_{0,u}}{e_{\mathcal O}}\le rC_\ell\le 2r+2r^2L.
$$

La idea es conservar la estimación de **un encaje** hasta el final. El exponente $C_\ell$ y la última desigualdad son deducciones de esta nota. El argumento de la fuente pasa por una constante que abarca todos los encajes. En el §6 se compara esa constante con la que obtenemos aquí. Ambos procedimientos permiten que $r$ y $L$ varíen.

**Alcance.** Se lee el [espejo 7cbf7a0](https://github.com/CocoSgt/riemann-hypothesis-lean/tree/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4). Se mantienen las hipótesis de los §§2–3 de la investigación anterior. Entre ellas figuran `Hypotheses₂`, `Setup`, `TwLoc`, `RangeAD`, `SplitK`, $\ell\notin\mathrm{gset}$, $\pi\in Z_{\rm good}(i)$ y $\ell\ge5$. Citamos las entradas de teoría de Hodge $p$-ádica y reconstruimos cómo se combinan. El cotejo de las declaraciones y sus pruebas es estático. No se ejecutó Lean.

## 1. Dónde se excluye el cero

Fijemos la etiqueta de los parámetros y el paso $1\le j\le m$. Pongamos $a=j-1$, $c=(t-1)/2$. Los [conjuntos de saltos](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/AdmissibleParameterJ.lean#L18-L49) del bloque torcido tienen, en la orientación directa, la forma

$$
J_W^+=\{e_a+v_i+c:0\le i<k-1\}
\ \cup\ \{e_a-b_i+c:0\le i<m\}.
$$

Para la otra orientación se reflejan por $q\mapsto t-1-q$. El conjunto completo `JJ` incorpora además el bloque $0,\ldots,t-1$. Ese bloque contiene el cero en ambas orientaciones. Por eso hay que localizar primero la representación a la que se aplica el argumento.

Por las [separaciones de los parámetros](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/Params.lean#L50-L69), con $\Delta=(t+3)/2$ se tiene $e_i-b_i\ge\Delta$ y $b_{i+1}-e_i\ge\Delta$ cuando existe el índice siguiente. En particular los $b_i$ crecen. Si $i\le a$, entonces $e_a-b_i+c\ge\Delta+c=t+1$. Si $i>a$, entonces $e_a-b_i+c\le-\Delta+c=-2$. Por otro lado, la intercalación de los $u_i,v_i$ da $v_i>u_{k-1}>-b_0$, luego $e_a+v_i+c>t+1$.

La reflexión intercambia los intervalos $(-\infty,-2]$ y $[t+1,\infty)$. Así, en ambas orientaciones,

$$
0,-1\notin J_W,\qquad 0\notin\{q:-q-1\in J_W\}.
$$

La segunda exclusión requiere descartar **menos uno** en el conjunto original. Esta es la razón del margen de dos unidades en el extremo negativo. Véanse las [condiciones directas](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/AdmissibleParameterJ.lean#L131-L137) y [duales](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/AdmissibleParameterJ.lean#L149-L163).

**Del parámetro al salto efectivo.** Se usa aquí el [resultado de descomposición local](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/DecompositionLocalAbove.lean#L93-L119), con la identificación de saltos por signo, las condiciones de tamaño, la buena representación y la descomposición semisimple en el punto elegido. Para cada encaje $\tau$ y la orientación correspondiente, un salto $q$ de `WpO` pertenece a $J_W$, y uno de `T2O` satisface $-q-1\in J_W$. Bastan estas inclusiones. El conjunto de saltos efectivos $J_\tau$ de cada representación verifica

$$
0\notin J_\tau,\qquad |J_\tau|\le k-1+m=r,\qquad |q|\le H\quad(q\in J_\tau).
$$

La [cota de tamaño](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/DecompositionLocalAbove.lean#L78-L87) usa $|q|\le 2b$ antes de la operación dual. El sumando $1$ en $H$ cubre el desplazamiento dual. Aquí [la escala](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/DataParams₂.lean#L19-L31) satisface $b=e^L$ con [la misma $L$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ResidueCharacters/TwistedPlaces.lean#L16-L22) que en la nota anterior.

## 2. La afirmación local y sus hipótesis

Escribimos $p=\ell$. Sea $K$ el cuerpo local de base, $F$ el de coeficientes, $T$ un retículo estable en una representación continua $V$ sobre $F$. Sea $K_j=K_0(\mu_{p^j})$, con $K_0$ la parte no ramificada de $K$, y $K_\infty=\bigcup_j K_j$. La [condición de la torre](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/DataNLoc.lean#L465-L482) exige aquí $s\ge1$, $K\subseteq K_s$ y que $F$ contenga las imágenes de $K_s$ por todos los encajes sobre $\mathbb Q_p$. En la [construcción de la columna](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/JointCondH0WallOfCanon.lean#L17-L41) se toma $s=1$.

Para una ventana $[-M_0,h_0]$, el [nivel ciclotómico](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/LocalSituation.lean#L13-L23) es

$$
\nu=\min\{j\ge0:M_0+h_0\le p^j(p-1)\},\qquad M=2s+\nu+1.
$$

El extremo $h_0$ de esta ventana es ajeno a la longitud $h_{0,u}$. Denotemos por $J_{\rm dR}$ los saltos de la filtración de de Rham sin separar encajes. La [hipótesis de Wach](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/LocalSituation.lean#L122-L153) exige cristalinidad sobre $K_s$, $J_{\rm dR}\subseteq[-M_0,h_0]$ y un módulo $\mathcal N$ con base que bajo la comparación da una familia libre y generadora. Para el elemento $Q$ del anillo de Wach se pide

$$
Q^{M_0}\varphi(\mathcal N)\subseteq\mathcal N,\qquad
Q^{h_0}\mathcal N\subseteq\langle\varphi(\mathcal N)\rangle .
$$

La acción de $\Gamma$ preserva $\mathcal N$ y es trivial módulo el parámetro de Wach. También lo preservan los endomorfismos equivariantes del retículo. En la aplicación, la [cristalinidad y la ventana común](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/JointCondH0WallOfCanon.lean#L42-L69) se obtienen por resultados distintos. El [teorema de existencia de Wach](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/JointConditionAdm5.lean#L36-L43) aporta el módulo. La mera separación de los saltos no proporciona estas entradas.

**Proposición local** ([`H0at`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/LocalSituation.lean#L193-L199)). En el marco de comparación de la fuente, bajo las hipótesis anteriores y para un encaje $\tau:K\hookrightarrow F$ tal que $0\notin J_\tau$,

$$
p^{c_\tau}(V/T)^{G_K}=0,\qquad
c_\tau=2+\sum_{a\in J_\tau}\bigl(M+v_p(a)\bigr).
$$

Se suman **valores distintos**. Una multiplicidad mayor en la misma graduación no repite el sumando. Los §§3–5 reconstruyen [la demostración](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/InvariantsVanishAtPrimeOfAdmissible.lean#L156-L220).

## 3. Qué aporta la comparación integral de Wach

Tomemos una base del $\mathbb Z_p$-módulo subyacente a $T$. Escribamos $d$ para su rango, $A_\sigma$ para las matrices de la acción y $B_j=\mathcal O_{\mathbb C_p}^j$. El entero $d$ cuenta coordenadas sobre $\mathbb Z_p$ y puede diferir del rango $r$ de la representación sobre los coeficientes.

**La primera potencia de $p$.** Se cita el [encaje entre retículos sobre $A_{\mathrm{inf}}$ y la especialización de Fontaine](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/ExistsDecompletionFrameOfLattice.lean#L329-L346). Bajo la [especialización desplazada](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/ExistsDecompletionFrameOfLattice.lean#L366-L383) aparece $\xi=\zeta_{p^{1+\nu}}-1$ para una raíz primitiva. Como

$$
v_p(\xi^{M_0+h_0})=\frac{M_0+h_0}{p^\nu(p-1)}\le1,
$$

$p$ es múltiplo integral de $\xi^{M_0+h_0}$. Esta es la elección que evita perder una potencia por cada unidad de anchura de la ventana.

Las [columnas especializadas](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/ExistsDecompletionFrameOfLattice.lean#L165-L184) forman una matriz cuadrada $D$ de entradas enteras. La otra inclusión de retículos, [tras especializar](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/ExistsDecompletionFrameOfLattice.lean#L427-L470), sitúa $\xi^{M_0+h_0}$ veces cada vector coordenado en $DB_d$. En efecto, los generadores especializados tienen coordenadas enteras en esas columnas y la propiedad se conserva al sumar y restar, como muestra el [cálculo matricial](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/ExistsDecompletionFrameOfLattice.lean#L200-L234). Así $pB_d\subseteq DB_d\subseteq B_d$. En particular $D$ es invertible y $pD^{-1}$ es integral. La [comparación de acciones](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/NonGaloisDescent/ExpStar.lean#L33-L38) da $D U^0_\sigma=A_\sigma\sigma(D)$ sobre $G_M=\operatorname{Gal}(\overline{\mathbb Q}_p/K_M)$.

**La componente de $\tau$.** Si $\sum_j\alpha_j\otimes\beta_j$ es un elemento de separabilidad de $K/\mathbb Q_p$ y $B(x)$ representa la multiplicación por $x\in F$, se forma el [idempotente](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/ExistsTauComponentFrameOfLattice.lean#L171-L190)

$$
E_\tau=\sum_j\beta_j B(\tau(\alpha_j)).
$$

Conmuta con $A_\sigma$. En la base dada por $D$ se [escribe el proyector](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/ExistsTauComponentFrameOfLattice.lean#L199-L233) como $E'=D^{-1}E_\tau D$. La [construcción sobre el anillo de enteros](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/ExistsIntegralFactorOfIdempotentSubfield.lean#L97-L103) da matrices integrales $R,S$ con

$$
RS=I_h,\qquad RE'=R,\qquad E'SR=E'.
$$

Estas identidades bastan aunque $E'$ tenga denominadores. Se pone $P=RD^{-1}$ y $\Lambda=PB_d$. De $PDS=I_h$ y de la integralidad de $pD^{-1}$ se deducen las dos inclusiones

$$
B_h\subseteq\Lambda,\qquad p\Lambda\subseteq B_h.
$$

Una tercera propiedad permite volver al retículo. Para los vectores racionales se cumple

$$
y\in\mathbb Q_p^d,\quad Py\in\Lambda\quad\Longrightarrow\quad y\in\mathbb Z_p^d.
$$

En efecto, la [prueba de integralidad](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/ExistsTauComponentFrameOfLattice.lean#L235-L251) usa un encaje que deshace $\tau$ sobre $K$ y una matriz integral $\mathrm{Pr}$ que detecta integralidad en vectores racionales. Como $\sum_j\alpha_j\beta_j=1$, se tiene $\mathrm{Pr}E_\tau=\mathrm{Pr}$. Por $E_\tau DSP=DE'SRD^{-1}=E_\tau$ se obtiene $\mathrm{Pr}=\mathrm{Pr}DSP$. Si $Py=Px$ para $x\in B_d$, entonces $\mathrm{Pr}y=\mathrm{Pr}x$ es integral, lo que da la afirmación. Invertir directamente $P$ sería injustificado, pues puede ser rectangular.

La [comparación en esa componente](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/ExistsTauComponentFrameOfLattice.lean#L253-L260), incluida la base de símbolos de de Rham, proporciona [matrices](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/ExistsSubBasis.lean#L85-L102) $U_\sigma=R U^0_\sigma S$, un generador $g$ módulo $H_\infty=\operatorname{Gal}(\overline{\mathbb Q}_p/K_\infty)$ y una base $e_j$ sobre $\mathbb C_p$ con pesos $u_j$ en un conjunto finito $J\subseteq J_\tau$. En las [convenciones de la fuente](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/Foundations/HTBasis.lean#L51-L77),

$$
PA_\sigma=U_\sigma\sigma(P),\qquad
R_\sigma w=U_\sigma\sigma(w),\qquad
R_\sigma e_j=\chi(\sigma)^{-u_j}e_j .
$$

Las $U_\sigma$ son continuas, de entradas en $\mathcal O_{K_M}$ y triviales sobre $H_\infty$. Para el carácter ciclotómico $\chi$ se tiene [la normalización](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/Foundations/HTBasis.lean#L23-L40) $v_p(\chi(g)-1)=M$. La acción de Wach, trivial módulo su parámetro, da tras elevar el generador al nivel elegido la estimación $\|U_g-I\|_{\max}<p^{-1/(p-1)}$ que se utilizará en el complemento ciclotómico.

## 4. Del representante al cociclo integral

Sea $y\in\mathbb Q_p^d$ un representante de una clase fija. Para $\sigma\in G_M\subseteq G_K$ se cumple $A_\sigma y-y\in\mathbb Z_p^d$. Con $w=Py$ y $\delta z(\sigma)=R_\sigma z-z$ resulta

$$
\delta w(\sigma)=P(A_\sigma y-y)\in\Lambda,\qquad
c(\sigma)=p\,\delta w(\sigma)\in B_h .
$$

Aquí se gasta la primera potencia. El [cociclo continuo $c$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/PrimePowSmulMemOfTwistedInvariantModLattice.lean#L274-L300) representa una clase de torsión. Basta elegir $k$ tan grande que $x_0=p^{k+1}w$ sea integral. Entonces $p^kc=\delta x_0$. Aquí $k$ designa un exponente auxiliar, independiente de la notación de rangos del §1. Su valor depende del representante y debemos eliminarlo de la respuesta.

**La segunda potencia de $p$.** En $H_\infty$ la acción sobre los vectores se reduce a la acción sobre sus coordenadas. Se aplica la [anulación integral de Tate en grado uno](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/CocycleTwistCoboundaryOnBall.lean#L247-L270). Existe $x_1\in B_h$ con $p\,c|_{H_\infty}=\delta x_1|_{H_\infty}$. Pongamos

$$
c_1=p\,c-\delta x_1,\qquad x_2=p\,x_0-p^kx_1.
$$

Ahora $c_1|_{H_\infty}=0$ y $p^kc_1=\delta x_2$. En particular $x_2$ es fijo por $H_\infty$. También lo es $c_1(g)$, pues para $\eta\in H_\infty$ se puede calcular $c_1(\eta g)$ usando $\eta g=g(g^{-1}\eta g)$. La [identificación de los enteros fijos](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/CocycleTwistCoboundaryOnBall.lean#L272-L305) sitúa ambos vectores en $\widehat{\mathcal O}_{K_\infty}^{\,h}$. Basta, por tanto, resolver allí

$$
(R_g-I)z=p^N b_g,\qquad b_g=c_1(g),
$$

con un $N$ independiente de $k$. Sabemos que $x_2$ resuelve la ecuación con $k$ en lugar de $N$.

## 5. Qué cuesta resolver la ecuación del generador

Se usa la [descomposición integral de Tate](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/TorsionCoinvariantsTwistedCyclotomicGenerator.lean#L175-L217) en la parte de nivel $M$ y el complemento $X_M$. Escribamos $b_g=b_0+b_X$. Ambas partes son estables bajo $R_g$.

**Parte de nivel $M$.** Aquí $g$ fija las coordenadas y $R_g$ actúa por $U_g$. Se cita la identidad polinómica de Hodge–Tate `aeval_prod_eq_zero_hodgeTate_cyclotomicFrame` utilizada en el pasaje anterior,

$$
F_J(U_g)=0,\qquad F_J(X)=\prod_{a\in J}(X-\chi(g)^{-a}).
$$

Esta entrada es importante porque la base del §3 diagonaliza una acción semilineal. Para deducir la identidad de una matriz lineal hace falta la comparación ciclotómica. El polinomio contiene un factor por cada valor distinto del peso.

Como $0\notin J$, el escalar $\beta=F_J(1)$ es distinto de cero. Escribamos $F_J(X)-\beta=(X-1)Q_J(X)$. Los coeficientes de $Q_J$ son enteros. Por sustitución,

$$
(U_g-I)(-Q_J(U_g)b_0)=\beta b_0.
$$

Si $a\ne0$, la expansión binomial da $v_p(1-\chi(g)^{-a})=M+v_p(a)$. En efecto, elevar una unidad de $1+p\mathbb Z_p$ a una potencia prima con $p$ conserva la valoración de su diferencia con $1$, y elevarla a $p$ la aumenta en uno pues $p$ es impar. Invertir la unidad conserva la valoración. De ahí

$$
R_J=v_p(\beta)=\sum_{a\in J}(M+v_p(a)).
$$

Multiplicando la solución por $p^{R_J}/\beta$, que es una unidad, se obtiene una solución integral con exponente $R_J$.

**Complemento.** La [estimación de perturbación](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/TorsionCoinvariantsTwistedCyclotomicGenerator.lean#L218-L260) utiliza la cercanía de $U_g$ a $I$ del §3. Para una raíz primitiva $\zeta_p$, el argumento aplica esa estimación a $p^N b_X/(\zeta_p-1)$. En cuanto $N\ge1$, el cociente escalar es integral en $K_M$ porque $v_p(\zeta_p-1)=1/(p-1)$. El lema citado da una solución en el complemento. Las dos ecuaciones se resuelven con el mismo exponente

$$
N=\max\{1,R_J\}.
$$

Los costes se combinan por un máximo porque se suman dos soluciones en componentes distintas. Si $J\ne\varnothing$, ya se tiene $R_J\ge M\ge1$.

**Regreso a la clase fija.** La solución $z$ es fija por $H_\infty$. El cociclo $p^Nc_1-\delta z$ se anula sobre $H_\infty$ y sobre $g$. Por continuidad y generación topológica [se anula en todo $G_M$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/CocycleTwistCoboundaryOnBall.lean#L307-L344). Sustituyendo $c_1$ y $c$ obtenemos

$$
p^{N+1}c=\delta(z+p^Nx_1),\qquad
\delta\bigl(p^{N+2}w-z-p^Nx_1\bigr)=0 .
$$

Solo ahora tenemos un vector exactamente fijo. Desarrollado en la base $e_j$, cada coeficiente $a_j$ satisface $\chi(\sigma)^{-u_j}\sigma(a_j)=a_j$. El [teorema de anulación de invariantes de los giros no triviales](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/PrimePowSmulMemOfTwistedInvariantModLattice.lean#L212-L247) fuerza $a_j=0$, ya que $u_j\ne0$. En consecuencia

$$
P(p^{N+2}y)=p^{N+2}w=z+p^Nx_1\in B_h\subseteq\Lambda.
$$

Por la propiedad de integralidad del §3, $p^{N+2}y\in\mathbb Z_p^d$. Si $J\ne\varnothing$, se amplía la suma de $J$ a $J_\tau$ para obtener $c_\tau$. Si $J=\varnothing$, la base obliga a $h=0$, por lo que $Py=0\in\Lambda$ ya implica que $y$ es integral. Este [caso vacío](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/InvariantsVanishAtPrimeOfAdmissible.lean#L180-L187) explica por qué no hace falta conservar el máximo con $1$ en el enunciado local.

## 6. De un encaje a una cota por columna

**El recorrido de la fuente.** La [constante intermedia](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/NonGaloisDescent/DecompositionInvariantsCondition.lean#L78-L81) para el intervalo entero $[0,1)$ se escribe

$$
c_{\rm dR}=d_p+2+\max\left\{1,
\sum_{a\in J_{\rm dR}\setminus\{0\}}(M+v_p(a))\right\},
$$

donde $d_p=\max\{0,v_p([K_M:\mathbb Q_p])-v_p([K:\mathbb Q_p])\}$. Por [inclusión de los saltos](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/TorsionExponentKillsInvariantsNoJumpZero.lean#L12-L47), $c_\tau\le c_{\rm dR}$. La [prueba con todos los encajes](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/TorsionExponentKillsInvariantsNoJumpZero.lean#L53-L71) elige uno, aplica el resultado local y amplía el exponente. La [condición de columna](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/NonGaloisDescent/DecompositionInvariantsCondition.lean#L94-L104) asegura $c_{\rm dR}\le c_0(u)$. Para $\lambda=\lfloor\log_\ell(2H)\rfloor$ la [elección canónica](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/NonGaloisDescent/DecompositionInvariantsCondition.lean#L31-L46) y la [cota conjunta](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/JointConditionAdm5.lean#L20-L51) dan

$$
c_0(u)=5+\lambda+4n n_V(4+2\lambda)\le120\,n n_V L.
$$

**Deducción por encaje.** Todos los encajes dan exponentes para el mismo grupo $(V/T)^{G_K}$. Hay al menos uno por la condición de la torre. Podemos tomar $c_{\min}=\min_\tau c_\tau$ sin sumar sobre los encajes. Este mínimo es el mejor de los exponentes así obtenidos, y puede ser mayor que el exponente mínimo que anula realmente el grupo.

En la columna canónica $M_0=h_0=H$ y $s=1$. Como $2H<\ell^{\lambda+1}$ se tiene $\nu\le\lambda+1$ y $M\le4+\lambda$. Cada $a\in J_\tau$ es un entero no nulo con $|a|\le H$, de modo que $v_\ell(a)\le\lambda$. Aplicando el §1 se obtiene

$$
c_{\min}\le 2+r(4+2\lambda)=C_\ell\le c_0(u).
$$

El último paso usa $r\le n_V$ y $n\ge1$. Para pasar a $L$, nótese que $2H\le4e^L+2\le5e^L$ porque $L\ge8$. Así $\lambda\le1+L/\log 5$. Los cuatro primeros términos de $2\sum_{j\ge0}(2/3)^{2j+1}/(2j+1)=\log 5$ ya suman más de $8/5$. Como $L\ge8$,

$$
4+2\lambda\le 6+\tfrac54 L\le 2L .
$$

Esto prueba $C_\ell\le 2+2rL$. No ha sido necesario acotar el número de encajes por el grado del cuerpo. El nivel $M$ sigue dependiendo de la ventana de todos los saltos.

**Ejemplo de la cuenta.** Para $p=5$, $s=1$, ventana $[-25,25]$ y pesos $-5,2,2,25$, se tiene $\nu=2$ y $M=5$. La suma vale $(5+1)+5+(5+2)=18$, luego $c_\tau=20$. Contar dos veces el peso $2$ daría $25$. Es un ejemplo aritmético de la fórmula local, sin presuponer que esos datos procedan de la familia theta.

## 7. Longitudes, menores y fila dual

La [aplicación equivariante inyectiva](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/LenUnitInvariantsTwistedLatticeLeOfKillingExpone.lean#L92-L104) lleva los invariantes de $A_u$ a los del cociente local y refleja la anulación por cualquier potencia de $\ell$. Por tanto $\ell^{c_{\min}}A_u^{G_u}=0$. Si $\varpi$ es un uniformizante del anillo de coeficientes original y $v_\varpi(\ell)=e_{\mathcal O}$, cada exponente de Smith de la matriz de filas del §26.10 es a lo sumo $e_{\mathcal O}c_{\min}$. La [estimación de longitud](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/LenUnitInvariantsTwistedLatticeLeOfKillingExpone.lean#L122-L137), junto con (26.13) y (26.17), da

$$
\frac{h_{0,u}}{e_{\mathcal O}}\le b_u\le r c_{\min}\le r C_\ell,\qquad
\min_J v_\varpi(\det B_J)\le e_{\mathcal O}r C_\ell .
$$

Aquí $b_u$ es la longitud normalizada de los invariantes de la columna y $J$ recorre las selecciones de $r$ filas originales. Se obtiene así $B_0\le 2r+2r^2L$ en la tabla del §2 de [Uniformidad en (26.32)](Uniformidad-26-32.md).

En el lugar conjugado se vuelve a empezar con `T2O`. La [construcción dual](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/JointCondH0allCanon.lean#L30-L49) proporciona también $s=1$, la ventana $[-H,H]$, la cristalinidad y la exclusión del cero. Para cada [extensión y retículo admitidos](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/NonGaloisDescent/DecompositionInvariantsCondition.lean#L111-L128) se calcula su propio $c_\tau$. El §1 vuelve a dar a lo sumo $r$ saltos y el mismo $C_\ell$. Bajo la hipótesis de retículo estándar, el [paso a la longitud dual](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/AdmH0Setup.lean#L32-L56) admite por tanto la cota $r C_\ell$. Los mínimos por encaje de los dos lugares pueden diferir.

**Qué queda abierto.** Se ha acotado cada longitud de invariantes en la rama dividida. La expresión del coste de filas en el §4.1 de la nota anterior ya incorpora $r c_0(u)$. Para mejorar esa expresión hay que localizar la desigualdad anterior a tal sustitución y comprobar qué otras condiciones utilizan $c_0(u)$. La cota de esta nota por sí sola no cambia el coste de las ventanas, la rama inerte, los primos excluidos ni la suma ponderada global del §26.18.
