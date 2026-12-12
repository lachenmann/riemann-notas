# La uniformidad en (26.32) y el crecimiento de la familia theta

**Nota de investigación · 12 de diciembre de 2026 · Lectura posterior a H9.80**

[Seguimiento](Seguimiento-Riemann.md) · [Nota 25, pp. 504–505](tex/capitulos/25-comparacion-integral-theta-y-defecto-aritmetico.tex) · [Nota 26, pp. 517 y 521–524](tex/capitulos/26-levantamientos-locales-filas-y-control-uniforme.tex)

**Resultado.** Si la escala $x$ crece sin cota con los tamaños prescritos en el espejo, es imposible fijar de una vez las once constantes de (26.32). En particular, crecen el rango $n_0$, el corte $t$ y el coste del separador. La proposición 26.13 sigue siendo válida para familias que satisfacen sus hipótesis. Para la familia creciente se puede conservar la escala en la estimación. El §4 da esa estimación para dos clases de primos y separa el coste de las filas.

**Fuente y alcance.** Se estudia la revisión [7cbf7a0 de CocoSgt/riemann-hypothesis-lean](https://github.com/CocoSgt/riemann-hypothesis-lean/tree/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4), utilizada en las Notas 25 y 26. Los enlaces siguientes fijan esa revisión. Los argumentos algebraicos y las estimaciones que se deducen aquí se distinguen de los resultados citados de la fuente. El cotejo es de lectura, sin ejecutar Lean. La reproducción de H9.12 corresponde a otra revisión y otro repositorio.

## 1. Qué puede mantenerse fijo

En la notación de [Ranks](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/Params.lean#L6-L34), $n$ denota el parámetro de la fuente. El [grado del cuerpo](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/MemPrimesOverOfMem.lean#L16-L22) es $[E:\mathbb Q]=2f$. Se tienen

$$
f=2n,\qquad 2\le m\le f\le k,\qquad
r=k+m-1,\quad n_V=r+t,\quad r+5\le t,\quad 3m<t.
$$

La [formulación de la desigualdad de longitudes](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/AdmissibleDesigns/HigherColumnInvariantsBound.lean#L512-L528) identifica $n_0=r$ y fija la valoración del separador. Esta identificación importa porque un presupuesto abstracto con otros parámetros no tiene por qué describir la familia.

**Proposición 1.** Considérese cualquier sucesión de datos con $x\ge1$, $x\to\infty$, $\varepsilon>0$ y las condiciones [SizeN y SizeK](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/ElevenLe.lean#L9-L33). Entonces $n_0$, $t$ y $D_\delta$ no admiten cotas absolutas comunes. En cada miembro donde rige la identificación de los parámetros de (25.37) con los del espejo, el error local explícito satisface

$$
\frac{\mathcal E_{\rm loc}}{e_{\mathcal O}}\ge 4t(t-1).
$$

**Demostración.** Como $\theta=\varepsilon/100$, los exponentes inferiores de $n$ y $k$ son $2+8\varepsilon-\theta$ y $9/2+10\varepsilon-\theta$. Así $f\ge 2x^2$, $r\ge k+1\ge x^{9/2}+1$ y $t\ge r+5$. La [fórmula de la fuente](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalToGlobal/NormalizedHeckeFactors/TwoPowS0EqTwoPartModulus.lean#L149-L165) da, para el módulo $Q_S$ del cuerpo,

$$
s_0=\max\{1,v_\ell(Q_S)\},\qquad
D_\delta=(t-1)s_0+v_\ell((t-1)!)\ge t-1 .
$$

En efecto, se suman $s_0+v_\ell(j)$ para $1\le j<t$. En (25.37) basta retener el sumando $4(r+t)(|\mathcal C|+1)D_\delta$. Todos los demás son no negativos. Esto prueba la afirmación incluso si no hay columnas.

La cota inferior afecta al **error presupuestado**. Una cota superior grande para la longitud de un ideal no obliga a que la longitud real sea grande. Tampoco se ha supuesto que existan datos para cada $x$.

## 2. Parámetros y ámbito del cálculo

Fijemos un índice $i$ y un punto $\pi\in Z_{\rm good}(i)$. Se toman las hipótesis de [rowsAD_in_setting](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/StarAndSizeBound.lean#L22-L39), incluidos los datos de parámetros, los funtores y la comparación, [Hypotheses₂ y Setup](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/NonGaloisDescent/BoundAtTwoAndThreeForFamily.lean#L18-L49), $C_2\ge1$, la segunda conclusión de Wach y las condiciones conjuntas del teorema. Entre las entradas figuran las de Fontaine, reciprocidad de Artin, Bloch–Kato local, dualidad de Tate, característica de Euler, finitud local y comparación integral de Bhatt–Scholze. Al pasar de los enunciados formales a las notas se conservan las condiciones de finitud, los retículos y las identificaciones de (25.38).

El índice ha de ser [TwLoc](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ResidueCharacters/TwistedPlaces.lean#L45-L77), con $\ell$ fuera de los dos primos de `gset` y en [RangeAD](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/CommutingEndomorphismCondition.lean#L76-L77). En concreto se excluyen los divisores de $Q_S$, el 3, $q$ y $d$. Por encima del umbral `lStar` solo entran los primos de la lista excepcional. Como [2 divide el módulo](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/RamificationFrobenius/TotientGaloisClasses/HostFacts.lean#L95-L100), aquí $\ell\ge5$. La división en [SplitK e InertK](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/StarInequalityRowsADOfGlobalTheorems.lean#L44-L56) es la de la fuente. En particular, `SplitK` no afirma que todos los grados locales en $E$ sean uno.

Escribimos $L$ para `large₂`, con $L\ge8$ por `Setup`, y ponemos

$$
U=120\,n\,n_V L,\qquad N=|\mathcal C|,\qquad
D=D_\delta,\qquad Z=\sum_{w\in\mathcal Q}v_{\zeta,w}/e_{\mathcal O}.
$$

En el caso **SplitK**, las once cantidades de (26.32) se controlan así. La última columna permite recuperar la hipótesis usada en cada paso.

| Cantidad | Valor o cota en esta escala | Fundamento |
| --- | --- | --- |
| $N$ | $N\le f$ | [Partición](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/DecompositionData.lean#L95-L99) y [conjugación](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/EmbeddingTypes.lean#L111-L120) |
| $j_w$ | $j_w\le m d_w$ y $\sum_{w\in\mathcal C}j_w\le mf$ | [JumpConditions](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/EmbeddingTypes.lean#L280-L291) y [deducción](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JumpAndLengthOfAdmitted.lean#L1005-L1020) |
| $e'_w$ | Se elige $E_\ell$ común, calculado abajo | [Ventanas](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/LiftColumnRowSetup.lean#L99-L157) |
| $D_\delta$ | $t-1+v_\ell((t-1)!)\le5(t-1)/4$ | $s_0=1$ y la suma de Legendre |
| $B_0$ | $B_0\le rU$ | [Inyección](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/AdmissibleDesigns/KernelLengthHigherColumns.lean#L141-L153) y §3 |
| $B_\chi$ | $B_\chi\le1+\lfloor\log_\ell(t-1)\rfloor\le t$ | (26.24), con índices de ramificación locales iguales a uno |
| $t$ | $r+5\le t$, con $t\le x^{C_t+\theta}$ si se impone [SizeT](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/ElevenLe.lean#L51-L52) | Parámetro de la escala |
| $n_0$ | $r=k+m-1$ | [Cardinal del bloque cero](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/AdmissibleDesigns/HigherColumnInvariantsBound.lean#L350-L351) |
| $c_B$ | $c_B\le tU$ | [Cota conjunta](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/JointConditionAdm5.lean#L20-L51) |
| $\sum_{w\in\mathcal R}(d_w+2)$ | $f+2N\le3f$ | Suma de grados por conjugación |
| $Z$ | $tZ\le\ell^{-2}$ | [KillAt](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/CommutingEndomorphismCondition.lean#L45-L51) y [coste auxiliar](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/AdmissibleDesigns/HigherColumnInvariantsBound.lean#L340-L348) |

Para el paso de $D_\delta$ a su cota, se usa $\ell\nmid Q_S$ y $v_\ell((t-1)!)=\sum_{j\ge1}\lfloor(t-1)/\ell^j\rfloor\le(t-1)/(\ell-1)$. Las cotas de $c_B$, $c_0$ y $b_u$ proceden de la [versión con constante de columna ampliada](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/CommutingEndomorphismCondition.lean#L220-L226), con constante 120. Es importante conservar el factor $n n_V$.

**Grados.** Los lugares de filas y columnas forman una partición de los lugares sobre $\ell$. En este caso, la conjugación da una biyección entre ambas partes y [conserva los grados](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JumpAndLengthOfAdmitted.lean#L615-L619). La [suma de todos los grados](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/LocalDegreeSum.lean#L11-L20) es $2f$. Por tanto, cada parte suma $f$. Como $d_w\ge1$, resulta $N\le f$. Esto explica por qué conviene sumar las cotas $m d_w$ en lugar de multiplicar el máximo por el número de columnas. El propio término de filas $f+2N$ crece al menos como $2x^2$ en esta rama.

**Caracteres negativos.** Para $1\le a<t$, el §26.12 da la cota $1+v_\ell(a)$ en las bases no ramificadas de esta rama. El máximo de esta cota se obtiene en la mayor potencia de $\ell$ que no excede $t-1$. Si $\ell>t$, la condición de soporte $\ell-1\mid a$ es imposible y $B_\chi=0$. En ningún caso se incluye el torcido cero.

**Dos ventanas.** Sea $h=\lfloor h_B\rfloor_+$, donde el subíndice indica parte entera en los naturales y [$h_B=b+\mathrm{Sc}+\mathrm{etaSz}+t+2$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ResidueCharacters/TwistedPlaces.lean#L16-L26). Para la ventana $[-h,h]$, la [definición de eA](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/LocalErrorBoundPlaces.lean#L18-L21) con $C_A=23$ da

$$
E_\ell=\left\lceil 23\left(2+\frac{2h}{\ell}+\log_\ell(2h+1)\right)\right\rceil.
$$

La fuente verifica por separado los saltos de la representación torcida y de la dual. En esta última aparece $-a-1$. Después aplica dos veces el levantamiento, una por representación, con continuidad, cristalinidad y las condiciones de base y coeficientes. La [reunión de las hipótesis](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/UnramifiedPlacesDeclared.lean#L30-L62) incluye además la no ramificación. Obtener el mismo entero para ambas ventanas exige las dos verificaciones.

**Pérdida auxiliar.** En la fuente, $\zeta_w$ es el [valor de un carácter en el generador elegido](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/DataN.lean#L229-L232). Se exige $\zeta_w\ne1$ para convertir la longitud del cociente por $\zeta_w-1$ en una valoración finita. La estimación de su suma usa el [torcido elegido](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/ChosenTwistAnnihilatesSelmerGroups.lean#L8-L32), con las condiciones de compatibilidad de la elección y de las firmas. La mera no anulación de $\zeta_w-1$ no controla su valoración.

## 3. Cómo obtener un menor de valoración controlada

El §26.10 da un criterio mediante menores de tamaño máximo. La prueba de [JointConditionAdm5](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/JointConditionAdm5.lean#L36-L51) permite llegar a él por otra información sobre la representación. Para una columna $u$ del caso dividido, la construcción de Wach y la ausencia de salto cero dan un exponente de anulación a lo sumo $c_0(u)$. La [prueba local](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/TorsionExponentKillsInvariantsNoJumpZero.lean#L53-L71) elige un encaje, usa la cota en ese encaje y amplía el exponente. El [paso al retículo de la representación](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/LenUnitInvariantsTwistedLatticeLeOfKillingExpone.lean#L92-L104) transporta la anulación por una aplicación inyectiva equivariante. Se obtiene, bajo esas entradas,

$$
\ell^{c_0(u)} A_u^{G_u}=0,\qquad
A_u\simeq(K/\mathcal O)^r,\qquad c_0(u)\le U.
$$

Aquí $G_u$ actúa por la representación torcida del bloque automorfo. El [cálculo normalizado de la fuente](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/LenUnitInvariantsTwistedLatticeLeOfKillingExpone.lean#L122-L137) acota la longitud de los invariantes. Podemos precisar lo que esto exige de las matrices.

**Proposición 2.** Para una acción integral como en el §26.10, la anulación anterior equivale a que el módulo de filas de los operadores $\rho_u(g)-I$ contenga $\varpi^{e_{\mathcal O}c_0(u)}\mathcal O^{1\times r}$. En particular hay $r$ filas originales, posiblemente de operadores distintos, cuyo menor satisface

$$
v_\varpi(\det B_J)\le e_{\mathcal O} r c_0(u).
$$

**Demostración.** Elijamos las filas generadoras del §26.10 y apliquemos Smith. Una dirección de rango faltante dejaría una copia de $K/\mathcal O$ en el núcleo, imposible bajo la anulación. En rango completo, si los exponentes son $a_1,\ldots,a_r$, la anulación equivale a $a_j\le e_{\mathcal O} c_0(u)$ para cada $j$, pues $v_\varpi(\ell)=e_{\mathcal O}$. En la base de Smith esas mismas desigualdades dicen que el módulo de filas contiene el submódulo indicado. El criterio se conserva al deshacer el cambio de base. Por (26.17), el mínimo de las valoraciones de los menores es $\sum_j a_j$. Así se obtiene el menor anunciado y, por la comparación inyectiva de (26.13), la cota $h_{0,u}/e_{\mathcal O}\le r c_0(u)$.

**Qué información se ha ganado.** Una cota para la suma de los exponentes no equivale a esa misma cota por coordenada dividida por $r$. Por ejemplo, en $\mathbb Z_5$ las matrices diagonales de entradas $(1,25)$ y $(5,5)$ tienen determinantes de valoración dos. En la primera hay que multiplicar el núcleo de la aplicación sobre el módulo divisible por $25$ para anularlo. En la segunda basta $5$. El argumento por anulación controla cada exponente y permite que las filas elegidas cambien con $u$. No identifica una lista de elementos de Galois común a toda la familia.

## 4. Una cota que conserva la escala

Escribamos $P$ para la parte del mayorante local que queda al retirar los términos globales de Selmer y del grupo de clases, y al reservar por separado $\ell^{-2}$ para la contribución auxiliar. La fórmula [StarAD](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/CommutingEndomorphismCondition.lean#L132-L139) se lee entonces

$$
\operatorname{vcc}_i(\pi)\le s_\pi+
\mathrm{VVr}(\ell)+v_\ell(h_E)+P+\ell^{-2}.
$$

Las longitudes están normalizadas por $e_{\mathcal O}$. Aquí $s_\pi$ es la longitud global del bloque automorfo en la fuente, $\mathrm{VVr}$ suma los Selmer negativos y $h_E$ es el número de clases. Definimos $P$ por la suma de los términos locales de la fuente, sin sustraer cantidades de una desigualdad. Las estimaciones siguientes son deducciones en estas notas de investigación.

### 4.1. Caso dividido (SplitK)

Para $u\in\mathcal C$, la [comparación de filas conjugadas](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JumpAndLengthOfAdmitted.lean#L676-L700) aporta $m d_u E_\ell+r c_0(u)$. La columna aporta a lo sumo $E_\ell+m d_u(E_\ell+D)+2D+b_u$, donde $b_u$ es la longitud normalizada de los invariantes del bloque automorfo, que domina la del núcleo de la columna. La [separación de los dos costes](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/StarInequalityRowsADOfGlobalTheorems.lean#L57-L85) da

$$
P=(N+2mf)E_\ell+P_0.
$$

En efecto, el coeficiente de $E_\ell$ en cada pareja es $1+2m d_u$. Por la [definición del resto](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/LocalErrorBoundPlaces.lean#L40-L45) y el §2,

$$
\begin{aligned}
P_0\le{}& [mf+2N+4n_V(N+1)]D\\
 &+2rNU+t^2U(f+2N)+tN B_\chi .
\end{aligned}
$$

En la segunda línea se han usado $b_u\le rU$ y $r c_0(u)\le rU$ por separado. Uno procede del bloque de la columna y el otro de la fila dual. El control de los invariantes de esta última utiliza su [propio retículo y sus propios saltos](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/AdmH0Setup.lean#L32-L56).

**Cota simplificada.** Se tiene $t\ge11$, $n_V\le2t$, $N\le f$, $m<t/3$ y $U\ge960$. De aquí

$$
mf+2N+4n_V(N+1)\le17ft .
$$

Como $D\le5t/4$ y $B_\chi\le t$, los términos que no llevan $U$ suman a lo sumo $(89/4)ft^2$. Los otros dos suman a lo sumo $(3+2/t)ft^2 U$. Puesto que $3+2/11+89/(4\cdot960)<4$, se sigue que

$$
\boxed{P\le (N+2mf)E_\ell+480\,f n\,t^2 n_V L .}
$$

### 4.2. Caso inerte (InertK)

La [declaración de lugares](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/CommutingEndomorphismCondition.lean#L167-L177) deja vacías las columnas. Todo lugar sobre $\ell$ es de fila. Ahora $\sum_{w\in\mathcal R}d_w=2f$ y $\sum_{w\in\mathcal R}(d_w+2)\le6f$. Denotemos por $P_{\rm filas}$ la suma de los costes de filas de la rama B o de las ramas C y D, según corresponda. El [resto en esta rama](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/CommutingEndomorphismCondition.lean#L63-L66) cumple

$$
P-P_{\rm filas}\le6ft^2 U+4n_V D
\le6ft^2 U+10t^2\le7ft^2 U.
$$

Por tanto

$$
\boxed{P\le P_{\rm filas}+840\, f n\,t^2 n_V L .}
$$

En esta estimación no se ha usado la ventana dual del caso dividido. La suma $P_{\rm filas}$ sigue explícita.

### 4.3. Comprobación de alcance

El [ensamblaje en Lean](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/StarAndSizeBound.lean#L22-L39) usa $7200\,f n\,t^2 n_V L^2$ para la parte que allí se llama *errorBoundHub*. En el cálculo anterior esa parte es $P_0$ o $P-P_{\rm filas}$. Las constantes 480 y 840 proceden de sumar por grados y conservar $L$ hasta el último paso. Como $L\ge8$, ambas cotas implican la estimación más holgada usada en ese ensamblaje. No se atribuyen al código las dos desigualdades encuadradas.

**Comprobación aritmética.** Para $m=2$, $f=4$, $k=6$, $r=7$, $t=13$ y $\ell=5$, la suma del separador es $12+v_5(12!)=14$. Si hay dos columnas de grado dos y las dos filas conjugadas, el coeficiente de $E_\ell$ es $2(1+2\cdot2\cdot2)=18$. El de $D$ es $2\cdot4+2\cdot2+4\cdot20\cdot3=252$. Estos valores prueban la cuenta de multiplicidades en el ejemplo. No se está construyendo un dato automorfo con esos parámetros.

## 5. Qué queda por reconstruir

La cuestión planteada en el §26.18 se divide en dos. La pretensión de fijar once constantes absolutas queda descartada en la escala creciente. La existencia de cotas con dependencia explícita se ha reducido aquí a resultados localizados del espejo para el rango indicado. Esta reducción conserva las hipótesis de dichos resultados.

El siguiente paso es reconstruir el paso de la ventana de saltos al exponente que anula los invariantes en el §3. Hay que justificar la ausencia de salto cero en el retículo adecuado y seguir la comparación de Wach hasta la cota de anulación. Para el caso inerte queda además el coste separado de las filas. Fuera de este rango se necesitan los tratamientos de los primos excluidos. El paso a una suma ponderada global conserva las condiciones de la Nota 25. Ninguna de estas deducciones establece un vínculo con la vía externa de las zetas de Dedekind.
