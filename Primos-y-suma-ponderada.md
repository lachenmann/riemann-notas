# Los primos que faltaban y la suma ponderada

**Nota de investigación · 12 de diciembre de 2026 · Lectura posterior a H9.80**

[Seguimiento](Seguimiento-Riemann.md) · [Uniformidad en (26.32)](Uniformidad-26-32.md) · [La fila conjugada](Fila-conjugada.md) · [Las filas inertes](Filas-inertes.md) · [Nota 25](tex/capitulos/25-comparacion-integral-theta-y-defecto-aritmetico.tex) · [Nota 26, §26.18](tex/capitulos/26-levantamientos-locales-filas-y-control-uniforme.tex)

Supongamos que un primo $\ell$ rebasa el umbral $\ell_\star$. ¿Podemos borrarlo de la suma? Primero hay que averiguar si es uno de los dos generadores. Después hay que comprobar si divide un entero de ciertas ventanas. Aun cuando ambas respuestas sean negativas y el coste de las filas se anule, el primo puede contribuir a través de otros términos del índice.

El inventario de los §§1–3 separa esas posibilidades. El §4 explica por qué la suma lleva un solo peso $\log\ell$ por primo. En los §§5–6 se deducen dos estimaciones, bajo las hipótesis de escala grande que allí se indican. Con $L=x^\varepsilon$, $b=e^L$ y $C$ la constante común de la tabla,

* Los términos ajenos a las filas ordinarias de $\ell\le\ell_\star$, incluidos los costes globales del §4 y reservando aparte la serie de Selmer, cuestan a lo sumo $(4C+2)fmbL$ antes de multiplicar por el rango del paso.
* Al reincorporar las filas ordinarias se puede usar $64(C+1)^3 fmbL^2$ en la misma posición.

El segundo coeficiente se obtiene conservando los sumandos de la prueba antes de redondearlos. La dependencia cúbica en $C$ y las dos potencias de $L$ permanecen.

## 1. Qué se clasifica

Fijamos un miembro de la familia, [los parámetros](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/DataParams.lean#L34-L40) y un paso $1\le j\le m$. Usamos [los rangos](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/Params.lean#L6-L34) $f=2n$, $2\le m\le f\le k$, $r=k+m-1$ y $n_V=r+t$. Suponemos una tabla `tb` que cumple [`AdmT`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ResidueCharacters/TwistedPlaces.lean#L227-L241) con constante $C>0$ y elección de parámetros `P`. Para describir cómo se construye usamos además [`Concl`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/NonGaloisDescent/BoundAtTwoThreeFamily.lean#L124-L139) y la tabla auxiliar de `StarF`. Los resultados que necesitan `SizesAt` o `Large` se identifican por separado. En la formulación [`admitted`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ResidueCharacters/TwistedPlaces.lean#L323-L323), la existencia de la tabla está condicionada a `ShaFinOdd`.

Sean $S$ el conjunto finito de características residuales del soporte torcido, $\mathcal G=\{g_0,g_1\}$ y $\mathcal X=\mathrm{tb.exc}$. Para un índice torcido $i$ de característica $\ell$ escribimos

$$
P_i=\sum_{\lambda\mid\ell}\mathrm{tb.len}(i,\lambda)+\mathrm{tb.BB}(i).
$$

La suma recorre los lugares de $E$ sobre $\ell$. Fuera de $\mathcal G$ se acota $P_i$ uniformemente en $i$. Para los generadores la cota recae directamente sobre la contribución del primo al paso $j$.

**Partición.** Recorremos la tabla de arriba abajo. Cada fila recibe solo los primos de $S$ que aún no se han asignado. La última columna da el término $\Lambda_\ell$ que se multiplicará por $\log\ell$.

| Conjunto | Condición | $\Lambda_\ell$ |
| --- | --- | --- |
| $S_H$ | $\ell\in\mathcal G$ | $Cx^C\eta_*$ |
| $S_F$ | $\ell\mid Q_S$ o $\ell=3$ | $Cfmb\log x+Cx^C L^2$ |
| $S_G$ | $\ell=q$ o $\ell=d$ | $2Cfmb$ |
| $S_0$ | $\ell>\ell_\star$ y $\ell\notin\mathcal X$ | $0$ |
| $S_X$ | $\ell>\ell_\star$ y $\ell\in\mathcal X$ | $B_*+R_\ell$ |
| $S_{\le}$ | $\ell\le\ell_\star$ | $B_*+R_\ell$ |

Aquí $\eta_*=\mathrm{etaSz}$, $B_*=Cfnt^2n_VL^2$ y $R_\ell$ es la cota de las filas A–D del §6. Las letras F, G y H siguen los nombres de los resultados de la fuente. En particular, el conjunto de los dos generadores se trata en H.

**Justificación.** [`lamG`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/MemPrimesOverOfMem.lean#L528-L529) pregunta primero por $\mathcal G$. Fuera de él se aplica [`lamB`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/MemPrimesOverOfMem.lean#L249-L263), que pregunta sucesivamente por F, G y la anulación. El último caso se ha separado en dos conjuntos para saber a qué lado de $\ell_\star$ se suma. Se obtiene la identidad exacta

$$
\sum_{\ell\in S}\log\ell\,\Lambda_\ell
=\sum_{T\in\mathcal P}\ \sum_{\ell\in T}\log\ell\,\Lambda_\ell,
\qquad
\mathcal P=\{S_H,S_F,S_G,S_0,S_X,S_{\le}\}.
$$

La prueba de [`point_bound`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/ExportBoundOfAdmissible.lean#L915-L962) admite filtros que se solapan porque añade mayorantes no negativos. Para una identidad hay que retirar los primos ya asignados. Por ejemplo, un primo $p>3$ que divide $Q_S$ y está por debajo del umbral puede satisfacer también el filtro numérico $p\ne2,3$, $p\le\ell_\star$. En la partición solo se paga en F.

[`RangeAD`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/CommutingEndomorphismCondition.lean#L76-L77) excluye F y G y admite un primo superior al umbral si pertenece a la lista excepcional. La exclusión de los generadores se impone aparte. En lo que queda, [la clasificación del cuerpo](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/DataHost.lean#L24-L37) da [división o inercia](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/MemPrimesOverOfMem.lean#L214-L218). Por tanto, $S_X$ vuelve a A–D. En la escala grande del §5 [se tiene $\ell_A<\ell_\star$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/ExportBoundOfAdmissible.lean#L281-L286), de modo que en $S_X$ solo pueden aparecer A y C. La igualdad $\ell=\ell_\star$ queda del lado ordinario.

## 2. Cómo se construye la excepción

La tabla abstracta exige un límite de cardinalidad y otro de tamaño. La [lista que se elige para la familia](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/ConclusionOfFamilyFacts.lean#L66-L79) tiene una descripción más precisa. En la [definición por ventanas](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/BlockTheory/NonGaloisCusps/BaseSizes.lean#L17-L34) se toma

$$
s_+=\left\lfloor\frac{2b}{\ell_\star}\right\rfloor,\qquad
\mathcal W=\{b,w''(n)\}\cup
\{b_T(u)+\lfloor b'/x\rfloor:u\in\mathrm{TT}\}.
$$

Para cada $W\in\mathcal W$ se consideran los enteros $a$ del intervalo cerrado

$$
W-\eta_*-2s_+-3\ \le a\le\
W+S_c+2\eta_*+2s_++4.
$$

La lista concreta reúne los primos $\ell>\ell_\star$ que dividen al menos uno de esos enteros. Si dos ventanas contienen un mismo múltiplo o si un primo divide varios enteros, la unión lo registra una sola vez.

**Por qué basta contar enteros.** Con `ParameterChoice'` y `SizesAt`, [`excOK_at`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/ExcludedPrimesFewAndSmallAlongFamily.lean#L32-L40) usa [la desigualdad $8b<\ell_\star^2$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/ExcludedPrimesFewAndSmallAlongFamily.lean#L52-L58) y demuestra que [cada entero considerado satisface $0<a<3b$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/ExcludedPrimesFewAndSmallAlongFamily.lean#L146-L167). La positividad es indispensable, pues todo primo divide a cero. Si dos primos distintos $p,q'>\ell_\star$ dividiesen $a$, tendríamos

$$
8b<\ell_\star^2<pq'\le a<3b .
$$

Esto es imposible. Hay [a lo sumo $\#\mathrm{TT}+2$ ventanas](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/ExcludedPrimesFewAndSmallAlongFamily.lean#L123-L144) y cada una contiene a lo sumo su longitud más uno en enteros. Por [la unión de los conjuntos de divisores](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/ExcludedPrimesFewAndSmallAlongFamily.lean#L169-L212),

$$
\begin{aligned}
\#\mathcal X
&\le(\#\mathrm{TT}+2)(S_c+3\eta_*+4s_++8)\\
&\le(\#\mathrm{TT}+2)(S_c+3\eta_*+t+8b/\ell_\star+9).
\end{aligned}
$$

Por ejemplo, para afinar esta cota cuando las ventanas se superponen, basta contar los enteros de su unión. La segunda es la forma que se conserva en [`ExcOK`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/NonGaloisDescent/BoundAtTwoThreeFamily.lean#L21-L27), junto con $\ell\le3b$ para cada elemento. Estas dos cotas por sí solas no exigen que toda entrada de una lista abstracta sea un primo superior al umbral. De ahí la intersección explícita en $S_X$.

**Un ejemplo de recuento.** Con $b=1000$ y $\ell_\star=100$, consideremos solo los intervalos de prueba $[201,207]$ y $[205,214]$. Los múltiplos pertinentes son $202=2\cdot101$, $206=2\cdot103$, $211$ y $214=2\cdot107$. El 206 aparece en ambos intervalos. Hay cinco incidencias y cuatro primos distintos. El ejemplo ilustra la unión y la divisibilidad, sin realizar los parámetros de una familia.

## 3. Qué recibe cada grupo

### F. Los divisores de $Q_S$ y el 3

[`small`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/RamificationFrobenius/TotientGaloisClasses/ConjEMemHostFIff.lean#L54-L56) es el conjunto de divisores primos de $Q_S$. Contiene [al 2](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/MemPrimesOverOfMem.lean#L21-L22). La unión con $\{3\}$ incluye al 3 una sola vez, aun cuando ya divida a $Q_S$.

Sea $T_i$ la suma de las longitudes y el resto de [la tabla auxiliar de F](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/NonGaloisDescent/BoundAtTwoThreeFamily.lean#L29-L34). Al formar [la tabla definitiva](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/NonGaloisDescent/BoundAtTwoThreeFamily.lean#L105-L118) se conserva el total mediante dos repartos.

* Si $\ell\mid Q_S$, todas las longitudes se hacen cero y $\mathrm{BB}(i)=T_i$.
* Si $\ell=3$ y $3\nmid Q_S$, se pone $\mathrm{BB}(i)=0$ y se asigna $T_i/N_3$ a cada uno de los $N_3$ lugares de $E$ sobre 3.

El conjunto de lugares sobre 3 es finito y no vacío. Por tanto, [la suma de las partes](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/AdmissibleTableOfLocalBounds.lean#L54-L78) devuelve $T_i$. El [control de F](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/LocalBoundTableAllPrimesConditionTwoThree.lean#L33-L64) se aplica al total. Sería incorrecto sumar otra vez $T_i$ tras el reparto.

### G. Los dos primos ramificados $q,d$

En [esta rama](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/LocalBoundTableAllPrimesRamifiedTypePrimes.lean#L8-L26) las longitudes son cero y el resto vale

$$
\begin{aligned}
\mathrm{midG}(\ell)={}&Cf\bigl[r(b/\ell+S_c+t+\eta_*+L)+mb\bigr]\\
&+C(frt)^C L .
\end{aligned}
$$

La condición [`Small`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/NonGaloisDescent/BoundAtTwoThreeFamily.lean#L91-L94) da $\mathrm{midG}(\ell)\le2Cfmb$. También sitúa a $q,d$, al 3 y a los divisores primos de $Q_S$ por debajo o en el umbral. Aunque estén allí, su coste ya se ha asignado.

### H. Los generadores

[Son dos primos distintos](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/DataHost.lean#L69-L74). Por [`g_Y`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/DataParams.lean#L266-L268) existe $Y$ con

$$
(kb)^8\le Y\le g_i\le2Y,\qquad \log Y\le C_{YL} L\le CL .
$$

Como $k\ge6$ y $b\ge1$, ambos superan $3b$ y quedan fuera de $\mathcal X$. Además $2\ell_\star<b$ en la construcción del §2. Si aplicásemos el criterio de anulación sin excluir a los generadores, perderíamos justamente estos dos términos.

La estimación [`StarH`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/NonGaloisDescent/BoundAtTwoThreeFamily.lean#L82-L85) actúa directamente sobre $\eta_j(\ell)=\mathrm{etaAt}(j,\ell)$. Si $d_j=\mathrm{dZ0}(j)$, [la contribución de cada generador](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/MemPrimesOverOfMem.lean#L108-L118) cumple

$$
\eta_j(\ell)\le d_j\log\ell\,
\bigl[Cx^C\eta_*+2/\ell^2+\mathrm{VVr}(\ell)+v_\ell(h_E)\bigr].
$$

### E. Por encima del umbral, fuera de las dos listas

Para $\ell>\ell_\star$, $\ell\notin\mathcal G\cup\mathcal X$, [`StarE`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/NonGaloisDescent/BoundAtTwoThreeFamily.lean#L17-L24) proporciona, para cada punto bueno,

$$
\operatorname{vcc}_i(\pi)\le s_i(\pi)+\mathrm{VVr}(\ell)+v_\ell(h_E)+\ell^{-2}.
$$

La [deducción desde la cota de congruencias](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/LocalBoundZeroAtLargePrimesOfCongruenceBound.lean#L87-L117) usa la identificación de la lista, las condiciones sobre los pesos y la familia, `KillAt` y `ShaFinOdd`. El [ensamblaje de la familia](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/ConclusionOfFamilyFacts.lean#L87-L92) aporta esas entradas. En [la tabla](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/LocalBoundTableAllPrimesVanishingExcluded.lean#L8-L29) se anulan las longitudes y el resto. La desigualdad muestra exactamente qué sobrevive.

## 4. Del índice a un único peso por primo

Hay dos conjuntos de lugares en el cálculo. La cantidad $P_i$ suma sobre los lugares $\lambda$ de $E$. La [cantidad que se quiere controlar](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ResidueCharacters/TwistedPlaces.lean#L97-L127) suma sobre los lugares torcidos $w$ del soporte. Agrupando estos últimos por característica residual se obtiene [la identidad](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/MemPrimesOverOfMem.lean#L45-L55)

$$
\eta_{\rm tot}(j)=\sum_{\ell\in S}\eta_j(\ell),\qquad
\eta_j(\ell)=\sum_{w\in\mathrm{twAt}(\ell)}
\mathrm{lwP}(w)\,e_w\,\eta_J(j,w),
$$

donde $e_w$ es el índice de ramificación. Denotamos por $M$ el orden del grupo finito `restRowsFiniteGroupCard` y por $\nu_\ell$ el [término ciclotómico `nuL`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ResidueCharacters/TwistedPlaces.lean#L55-L70). Fuera de los generadores, [las condiciones de la tabla](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ResidueCharacters/TwistedPlaces.lean#L133-L160) y [`loc_le_lamB`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/MemPrimesOverOfMem.lean#L384-L422) dan

$$
\begin{aligned}
\operatorname{vcc}_i(\pi)+v_\ell(M)
&\le \nu_\ell+2/\ell^2+\Lambda_\ell\\
&\quad+\mathrm{VVr}(\ell)+v_\ell(h_E)+v_\ell(M)
=:U_\ell .
\end{aligned}
$$

Una copia de $\ell^{-2}$ viene de la desigualdad del índice. La otra aparece al mayorar $s_i(\pi)$ por $\nu_\ell+\ell^{-2}$. Para que $U_\ell$ sirva a la vez en todos los puntos, la construcción toma [el máximo de cada longitud y del resto](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/CommutingEndomorphismCondition.lean#L91-L96) sobre los puntos buenos, con valor cero si el conjunto es vacío. La [comparación término a término](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/AdmissibleTableOfLocalBounds.lean#L88-L103) permite sumar esos máximos. No se requiere que un mismo punto los alcance todos.

Por [el paso de las multiplicidades al rango](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/MemPrimesOverOfMem.lean#L57-L90), cada $\eta_J(j,w)$ queda acotado por $d_j U_\ell$. Los pesos son no negativos y [su suma sobre $w$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ResidueCharacters/TwistedPlaces.lean#L276-L321) es a lo sumo $\log\ell$. Así

$$
\eta_j(\ell)\le d_j\log\ell\,U_\ell .
$$

En H la cota directa del §3 implica esta misma desigualdad al añadir $\nu_\ell$ y $v_\ell(M)$, ambos no negativos. El factor $d_j$ ya ha absorbido la suma de las multiplicidades y $\log\ell$ ya ha absorbido la suma de los pesos. Multiplicar ahora por el número de lugares repetiría ese recuento.

**La suma finita y la serie.** La contribución de $\nu_\ell+2/\ell^2$ se acota por $6+\mathrm{nuBudget}$. Para cada entero positivo $N$ se tiene $\sum_{\ell\in S}v_\ell(N)\log\ell\le\log N$ porque el producto de las potencias exactas correspondientes divide a $N$. Aplicamos esto a $h_E$ y a $M$. Finalmente, suponemos [la sumabilidad de `vvTerm`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/MemPrimesOverOfMem.lean#L558-L564) y escribimos

$$
\mathcal V=\sum_{\ell\ {\rm primo}}\log\ell
\sum_{a=1}^{t-1}\mathrm{shaLen}(\ell,a).
$$

Por no negatividad, la parte sobre $S$ es a lo sumo $\mathcal V$. Conservamos esta serie por separado en el mayorante global. Con

$$
G_0=6+\mathrm{nuBudget}+\log h_E+\log M,\qquad
\mathcal L(T)=\sum_{\ell\in T}\log\ell\,\Lambda_\ell ,
$$

[el cálculo de `etaSum_le`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/MemPrimesOverOfMem.lean#L605-L647) da

$$
\eta_{\rm tot}(j)\le d_j\,[G_0+\mathcal L(S)+\mathcal V].
$$

La finitud de cada longitud por separado no justifica el paso a la serie. La sumabilidad interviene en ese paso. La estimación de $G_0+\mathcal L(S)$ que sigue es finita.

## 5. Cuánto cuestan los primos apartados

En adelante añadimos [`Large`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/NEqRZeroMulXPow.lean#L418-L426), con el mismo $C$ de la tabla, y usamos las [cotas polinómicas](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ResidueCharacters/TwistedPlaces.lean#L227-L236) de los parámetros. Es una hipótesis más fuerte que $L\ge8$. En particular,

$$
(C+3)^2(1+\log x)^2\le L,\qquad n\le x^C .
$$

Definamos, siguiendo [la escala auxiliar de la fuente](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/ExportBoundOfAdmissible.lean#L95-L117),

$$
U=x^{C+2}\exp(x^{\varepsilon/4}),\qquad
X=fmbL^2,\qquad Y_0=fmbL.
$$

Aquí $U$ es una cota de tamaño, distinta del mayorante local $U_\ell$. Se tiene $1\le x^C\le U$ y [$L\le x$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/NEqRZeroMulXPow.lean#L460-L465), de modo que $x^C L^2\le U^3$. Usaremos [`big_le_b`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/ExportBoundOfAdmissible.lean#L498-L506),

$$
4\,000\,000(C+1)^2 U^{18}\le b .
$$

**Proposición 1.** Para la partición del §1,

$$
G_0+\mathcal L(S\setminus S_{\le})\le(4C+2)Y_0 .
$$

**Demostración.** Comenzamos por F. El producto de los primos distintos que dividen $Q_S$ divide a $Q_S$. Añadir el 3 cuesta a lo sumo $\log3$. De [$Q_S\le n^2$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/DataHost.lean#L46-L54) resulta [la cota de peso](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/CyclotomicBounds/SmallSum.lean#L41-L55)

$$
\sum_{\ell\in S_F}\log\ell\le 2C\log x+2\le2\sqrt L .
$$

Además $x^C L^2\le U^3\le b\le fmb$. Por eso

$$
\mathcal L(S_F)\le 2\sqrt L\,Cfmb(1+\log x)
\le\frac{2C}{C+3}\,Y_0 .
$$

En G, [cada logaritmo es a lo sumo $L$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/ExportBoundOfAdmissible.lean#L754-L765). Los dos primos cuestan juntos a lo sumo $4C Y_0$. En $S_0$ la suma de $\Lambda_\ell\log\ell$ es cero.

Para $S_X$ hay [a lo sumo $388U^8$ elecciones](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/ExportBoundOfAdmissible.lean#L576-L609). Cada una cuesta [a lo sumo $1000(C+1)^2U^9$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/ExportBoundOfAdmissible.lean#L348-L354) antes del peso. Como $\ell\le3b$, se tiene $\log\ell\le L+\log3\le3U$. De aquí se obtiene la primera fila del cuadro. Las otras dos son resultados citados.

| Término | Mayorante en unidades de $(C+1)^2U^{18}$ |
| --- | ---: |
| [Excepcionales por encima del umbral](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/ExportBoundOfAdmissible.lean#L611-L638) | $388\cdot1000\cdot3=1\,164\,000$ |
| [Dos generadores](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/ExportBoundOfAdmissible.lean#L651-L663) | $2$ |
| [Costes globales $G_0$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/ExportBoundOfAdmissible.lean#L825-L832) | $20$ |

La suma de las tres filas es menor que $b$, pues $1\,164\,022<4\,000\,000$. Ahora $b=Y_0/(fmL)$ y

$$
\frac{2C}{C+3}+\frac1{fmL}\le 2 .
$$

En efecto, $fm\ge1$ y $L\ge(C+3)^2$, de modo que la segunda fracción cabe en el margen $6/(C+3)$. Esto prueba la proposición. $\square$

Con $C$ fijo, el cociente entre este coste y $X$ está acotado por $(4C+2)/L$. Por tanto tiende a cero cuando $L$ crece. Esta comparación reserva la serie $\mathcal V$ y conserva el rango $d_j$ fuera del corchete.

## 6. Reunir las filas ordinarias

Queda $S_{\le}$. Vamos a usar las cotas de la tabla de la fuente. Las mejoras puntuales de *La fila conjugada* y *Las filas inertes* se obtuvieron volviendo al teorema del índice. Aquí se conservan los máximos de la tabla.

Pongamos $E_\ell^*=C(1+h_B/\ell+\log_\ell h_B)$ y $T_B$ como en el §3 de *Las filas inertes*. Sea $I_\ell$ el indicador de que existe $s\in[w''(n),w_B]$ con

$$
|\ell s-b|\le C(\ell\eta_3+\ell S_c+b/\ell+s+\ell L).
$$

Pongamos

$$
F_\ell^*=(w_P+\eta_3)/\ell+S_c+L+\eta_3 I_\ell .
$$

El indicador domina al de cada lugar por [la condición aritmética de banda](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ResidueCharacters/TwistedPlaces.lean#L191-L194). Se usa aquí la constante común $C$. Con la [definición de `lenB`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/MemPrimesOverOfMem.lean#L238-L255) se obtiene

$$
R_\ell=
\begin{cases}
(2fm+f)E_\ell^* & \text{en A},\\
4fCrT_B & \text{en B},\\
4fCr(h_B/\ell^2+F_\ell^*)+2fCm E_\ell^* & \text{en C o D}.
\end{cases}
$$

En particular, $E_\ell^*$ ya incluye una copia de $C$. La segunda copia en el último sumando de C y D procede del factor exterior.

**Proposición 2.** Con las hipótesis de la proposición 1 y la sumabilidad del §4,

$$
\boxed{\eta_{\rm tot}(j)\le
d_j\bigl[64(C+1)^3 fmbL^2+\mathcal V\bigr].}
$$

**Demostración.** Separamos los costes como en [`lenB_split`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/NEqRZeroMulXPow.lean#L931-L950). Al multiplicar $E_\ell^*$ por $\log\ell$ aparece

$$
C\left(\log\ell+h_B\frac{\log\ell}{\ell}+\log h_B\right).
$$

El coeficiente de $E_\ell^*$ en A es a lo sumo $3fm$ y en C y D es $2fmC$. La fuente usa la suma de ambos mayorantes. Las otras contribuciones se localizan por rama, salvo la parte con $F_\ell^*$ que se puede mayorar sobre todo $S_{\le}$ por no negatividad.

Cada línea del cuadro cita la estimación de suma utilizada. En B se cumple $5\le\ell<\ell_A$. En C se usa la cola a partir de $\ell_A$. En D el primo es impar y el orden es a lo sumo $4L_w$, lo que [restringe las clases de congruencia](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/MemPrimesOverOfMem.lean#L684-L695). En la última línea [la banda](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/NEqRZeroMulXPow.lean#L1356-L1359) cuesta un término en $\log\ell/\ell$ y otro restringido a $\ell\le2C$.

| Suma ponderada | Mayorante dividido por $X$ |
| --- | ---: |
| [Resto $B_*$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/NEqRZeroMulXPow.lean#L1081-L1084) | $C/L\le C$ |
| [Términos con $E_\ell^*$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/NEqRZeroMulXPow.lean#L1104-L1107) | $11C(3+2C)$ |
| [Órbita larga de B](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/NEqRZeroMulXPow.lean#L1191-L1195) | $80C$ |
| [Altura de C](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/NEqRZeroMulXPow.lean#L1281-L1286) | $64C$ |
| [Altura de D](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/NEqRZeroMulXPow.lean#L1309-L1313) | $32C$ |
| [Parte con $F_\ell^*$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/NEqRZeroMulXPow.lean#L1397-L1418) | $4C[102+4(2C+1)^2]$ |

[Antes del redondeo](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/ExportBoundOfAdmissible.lean#L53-L79), la suma de la columna derecha, usando $C$ en la primera fila, es

$$
K(C)=64C^3+86C^2+634C .
$$

Por la proposición 1 se obtiene la estimación que conserva las dos escalas,

$$
G_0+\mathcal L(S)\le
\left[K(C)+\frac{4C+2}{L}\right] X .
$$

Falta una restricción útil sobre la constante. Del intervalo de los generadores en el §3 se deduce

$$
8L\le 8(\log k+L)\le\log Y\le CL .
$$

Así $C\ge8$. En [el ensamblaje concreto](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/ConclusionOfFamilyFacts.lean#L49-L56), la constante común `Cs` es incluso mayor o igual que $22\,365$. Aquí basta la primera restricción. Como $L\ge1$, basta comparar $K(C)+4C+2$ con $64(C+1)^3$. La diferencia es

$$
64(C+1)^3-K(C)-4C-2
=106C^2-446C+62
=C(106C-446)+62>0 .
$$

Aplicando el §4 concluimos la demostración. $\square$

**Alcance.** El [resultado formal de referencia](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/ExportBoundOfAdmissible.lean#L893-L896) redondea a $2000(C+1)^3$. El 64 es una deducción aritmética de esta nota a partir de las estimaciones intermedias citadas. No se afirma que sea óptimo. El [paso final de la fuente](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/ExportBoundOfAdmissible.lean#L1023-L1053) admite además el sumando no negativo $(\log x)^2 N_c$ junto a $fmbL^2$. Se puede añadir también aquí. La serie $\mathcal V$ conserva coeficiente uno dentro del corchete.

## 7. Qué se puede transportar a la Nota 25

[`LinkN_at`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalTheoremInputs.lean#L30-L47) escribe $\eta_j$ donde aquí hemos escrito $\eta_{\rm tot}(j)$ y $D_j^0$ en la notación de la Nota 25 es nuestro $d_j$. Con $N_c\ge0$, la proposición 2 implica la desigualdad de esa declaración con constante $64(C+1)^3$ para los datos de la tabla. La identificación $D_j^0=D^0$ tiene [su propia hipótesis de rango](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/GlobalTheoremInputs.lean#L49-L53).

Para la familia importan tres pasos adicionales.

1. **Una constante para la familia.** En [`ConclF`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/NonGaloisDescent/BoundAtTwoThreeFamily.lean#L141-L143), $C$ y el umbral de $x$ se eligen antes del miembro de la familia. La [deducción de `ConclF`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/ConclusionOfFamilyFacts.lean#L37-L39) exige sus propias hipótesis. Una vez fijados $\varepsilon>0$ y $C$, [`Large` vale a partir de otro umbral](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/ExportBoundOfAdmissible.lean#L1084-L1096). Se pueden tomar los dos umbrales a la vez.
2. **El recorte.** El [productor de `LinkN`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/ThirdPlaceSeries/LinkNFam.lean#L37-L53) aplica los resultados locales a una familia recortada. Al regresar a la original, [`linkN_of_gd`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/HeckeGaloisCriteria/LinkNOfGd.lean#L38-L59) usa la bondad del recorte, `MultLe` y `adm3`. Si llamamos $C_1$ a la constante de los parámetros de la familia original, [el logaritmo del orden del grupo finito](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/HeckeGaloisCriteria/LinkNOfGd.lean#L59-L90) añade a lo sumo $C_1$ al coeficiente de $fmbL^2+(\log x)^2N_c$. Por tanto, si la proposición 2 se aplica a la recortada con constante común $C$, el mismo transporte permite $64(C+1)^3+C_1$. El 64 solo multiplica el término cúbico.
3. **La serie.** [`vvRecord`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/CharacterBoxes/DivinNOfHypV.lean#L17-L27) proporciona `ShaFinOdd`, sumabilidad y $\mathcal V\le B$ **si se dispone de** `VVle` para $E,t,B$. El inventario de primos no produce esa entrada.

La proposición 1 de *Uniformidad en (26.32)* ya descarta que las once cotas absolutas puedan fijarse simultáneamente para la familia creciente. La proposición 2 de esta nota conserva una constante común multiplicando una escala que cambia. Queda por comparar, en esa misma escala, el coste de la serie al variar $E,t$ y el factor $D_j^0$ al pasar de un paso a todos los pasos. Son las dependencias que interesan para continuar desde la Nota 25.

**Control de fuentes.** Todos los enlaces a Lean fijan la revisión `7cbf7a0`. La partición disjunta y las dos proposiciones se desarrollan aquí en español. El cotejo fue estático, sin ejecutar Lean. El [registro](REGISTRO.json) recoge los intervalos consultados y los controles aritméticos.
