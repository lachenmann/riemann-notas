# Las filas inertes B, C y D y la suma por grados

**Nota de investigación · 12 de diciembre de 2026 · Lectura posterior a H9.80**

[Seguimiento](Seguimiento-Riemann.md) · [Uniformidad en (26.32), §§2 y 4.2](Uniformidad-26-32.md) · [La fila conjugada, §§2 y 5](Fila-conjugada.md) · [Nota 26, §26.18](tex/capitulos/26-levantamientos-locales-filas-y-control-uniforme.tex)

En el caso dividido recorríamos los lugares por parejas, asociando a cada columna su fila conjugada. En el caso inerte desaparecen las columnas. ¿Con qué se cuenta ahora? Cada fila lleva una lista cíclica de intervalos de saltos. Su longitud es el grado local. Averiguar cuántas letras exige cada lista permite contar las filas y sumar lo que cuesta cada una.

El §4.2 de *Uniformidad* dejaba indicada la suma de las filas y acotaba el resto por $840 f n n_V t^2 L$. Aquí se calcula esa suma en las tres ramas y se reduce el coeficiente del resto a **33**. Hay además una segunda estimación. Si volvemos al teorema del índice con las cotas reales de los morfismos, podemos evitar parte del margen que se reservó al elegir los racionales de la tabla. El §6 explica por qué hay que volver a ese teorema.

## 1. Dos decisiones distintas

Fijemos $i$, $\ell=\ell_i$ y $\pi\in Z_{\rm good}(i)$. Conservamos las hipótesis del §2 de *Uniformidad*, las [entradas de comparación y los datos canónicos](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/NonGaloisDescent/BoundAtTwoAndThreeForFamily.lean#L18-L29) de [`Setup`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/NonGaloisDescent/BoundAtTwoAndThreeForFamily.lean#L41-L49), los parámetros, funtores, [condiciones conjuntas](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/CommutingEndomorphismCondition.lean#L184-L187) e hipótesis de finitud del [argumento de admisibilidad](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/AdmissibleAtInert.lean#L27-L45) y del teorema del índice. En particular, suponemos $C_2\ge1$ y `WachCoordinates.Conclusion2` para ese $C_2$. La constante 320 que aparecerá en C y D procede de otro resultado.

Tomamos un índice `TwLoc` en [`RangeAD`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/CommutingEndomorphismCondition.lean#L76-L77), fuera de `gset`. Se excluyen los divisores de $Q_S$, el 3 y los primos $q,d$. Por encima de $\ell_\star$ se exige pertenecer a la lista excepcional. [`InertK`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ResidueCharacters/TwistedPlaces.lean#L43-L53) comprende las clases `signal` e `inertClass`. Puede haber varios lugares sobre $\ell$. La condición sobre `splitBound` da $\ell\ge11$.

Sea $o_\ell$ el menor entero positivo con $\ell^{o_\ell}\equiv\pm1\bmod 2^{e+2}$, con $e$ el parámetro de la fuente. Escribimos $L_w$ para `host.Lw`, fijo para todos los lugares, y usamos los [umbrales](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/DataParams.lean#L34-L40) de la escala, en particular $\ell_A=kL/(m\,\mathrm{de2})$. La [clasificación de la tabla](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ResidueCharacters/TwistedPlaces.lean#L167-L190) es la siguiente.

| Rama | Tamaño | Orden | Estimación de fila |
| --- | --- | --- | --- |
| B | $\ell<\ell_A$ | $o_\ell>4L_w$ | Órbita larga |
| C | $\ell\ge\ell_A$ | Cualquiera | Ventanas alternadas |
| D | $\ell<\ell_A$ | $o_\ell\le4L_w$ | Ventanas alternadas |

La igualdad en el umbral de tamaño pertenece a C. Para un primo pequeño, la igualdad en el umbral de orden pertenece a D. En la [elección de las longitudes](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/CommutingEndomorphismCondition.lean#L153-L178) basta preguntar si vale `IsRowB`. [C y D se estiman juntas](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/LocalBoundTableRowsCDAdmissible.lean#L119-L135). La segunda decisión ocurre al elegir una palabra para una fila de C o D y consiste en averiguar si todas las letras son gruesas.

## 2. Qué se suma

Sean $\mathcal R$ los lugares de $E$ sobre $\ell$, $R=\#\mathcal R$ y $d_w=[E_w:\mathbb Q_\ell]$. Por la [suma de grados](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/LocalDegreeSum.lean#L11-L20), $\sum_w d_w=2f$, con $f=2n$. Usamos $r=k+m-1$ y $n_V=r+t$. En la [descomposición inerte](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/CommutingEndomorphismCondition.lean#L63-L66) la contribución local canónica es

$$
P=\sum_{w\in\mathcal R}q_w^{\rm can}+\mathcal E,\qquad
\mathcal E=t(2f+2R)c_B+4n_VD_\delta .
$$

Aquí $q_w^{\rm can}$ es el racional `X.lenRow i w`. El factor $2f+2R$ viene de sumar $d_w+2$. La [desigualdad del índice](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/StarInequalityRowsADOfGlobalTheorems.lean#L87-L109) toma la forma

$$
\operatorname{vcc}_i(\pi)\le s_\pi+\mathrm{VVr}(\ell)+v_\ell(h_E)+P+\ell^{-2}.
$$

Se han dejado aparte el bloque automorfo, la suma de Selmer, el número de clases y la contribución auxiliar acotada mediante `KillAt`.

**La magnitud local.** Escribamos $c(F)$ para la colongitud normalizada del morfismo $F$ del §2 de *La fila conjugada*. Se mide el conúcleo sobre los cociclos finitos del destino, módulo imágenes y cobordes integrales, en unidades de longitud de $\mathcal O'/\ell\mathcal O'$. La [condición real de fila](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/IsTwistedDualOfGaloisRep.lean#L36-L49) abarca todas las sobreyecciones equivariantes admisibles entre retículos de las representaciones continuas indicadas allí, para cada extensión buena de coeficientes. El origen se realiza dentro de sumas de duales torcidos y el destino es el dual torcido prescrito, de rango $r$. Véanse [los morfismos de fila](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/QuotientHomNonvanishingBound.lean#L124-L146) y [la medida de longitud](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/CrystallineMapLemmas.lean#L33-L37).

**Las letras.** La [palabra](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/IsTwistedDualOfGaloisRep.lean#L60-L73) registra para cada $a\in\mathbb Z/d_w\mathbb Z$ una ventana central $[-\eta,\eta]$ y otra distante $[z_a,z_a+S]$ o su reflejada. Se recorre la órbita de los encajes. La [no ramificación](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/LongOrbitsRowColengthInertLocalisation.lean#L80-L90) identifica su longitud con $d_w$. En cada letra la multiplicidad central del destino es a lo sumo $m$. Una letra es gruesa si $\beta\le z_a\le\beta+\eta$. En las restantes $z_a\le W$.

Reservamos $\beta$ para el umbral de la palabra y $b$ para la escala global. Con la [notación de la fuente](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ResidueCharacters/TwistedPlaces.lean#L18-L39),

$$
\begin{aligned}
L&=x^\varepsilon\ge8,\quad b=e^L,\quad \eta_3=\mathrm{etaSz}+t+2,\\
h_B&=b+S_c+\eta_3,\qquad w_P=w_B+(t+1)/2,\qquad G_P=w_P+S_c+\eta_3 .
\end{aligned}
$$

Por [`WordBase`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/IsTwistedDualOfGaloisRep.lean#L84-L104) y [la condición de tamaño](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/EmbeddingTypeJumps.lean#L260-L260),

$$
\beta+\eta+S\le h_B,\quad W\le w_P,\quad S\le S_c,\quad
\eta\le\eta_3,\qquad e^L\le h_B\le2e^L .
$$

La palabra puede depender del punto y de la extensión. Para deducir una propiedad del grado a partir de ella hay que disponer de al menos una extensión buena. Podemos tomar [`CoefExt.self`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/DecompositionData.lean#L101-L109) por [`CoefExt.isGood`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/DecompositionData.lean#L127-L132) y [`good_one`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/DecompositionData.lean#L161-L166), pues la no ramificación da [$K_w=K_{w,0}\subseteq K_s$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/DataNLoc.lean#L472-L478) para $s=1$ y $\ell\ne2$.

## 3. B. Cuántas letras se necesitan para una órbita larga

Pongamos

$$
J=\max\{1,\lceil\log_{\ell-1}\ell_A\rceil\},\qquad
T_B=\frac{h_B}{(\ell-1)^{J+1}}+(G_P+1)(J+1)+L .
$$

[`WordsB`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/IsTwistedDualOfGaloisRep.lean#L108-L129) exige $J+1\le d_w$ y $C_2(J+1)(W+S+\eta+1)\le\beta$. Impone además [una separación cíclica](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/CrystallineMapLemmas.lean#L97-L101). Desde una letra gruesa miramos hacia atrás. O bien las $J$ posiciones anteriores carecen de letras gruesas, o bien aparece una a distancia $v\le J$ y es la única en las $v+J$ posiciones anteriores.

Sea $G=W+S+\eta$. En [la cota de Wach para B](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Counterexamples/HeckeCharacterExamples/InertPlacesGoodSet.lean#L35-L54), [la altura $h$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/WachCoordinates.lean#L143-L161) es $\beta+\eta+S$ si hay alguna letra gruesa y $G$ en caso contrario. Se tiene

$$
c(F)\le C_2(d_w+1)r
\left[\frac{h}{(\ell-1)^{J+1}}+(G+1)(J+1)+\log_\ell h\right].
$$

Incluso si faltan letras gruesas, $G\le\beta$ por la desigualdad de tamaños. Así $h\le h_B$, $G\le G_P$ y $\log_\ell h\le L$ por $\ell\ge11$ y $h_B\le2e^L$. En las fórmulas de la fuente se toma $\log_\ell 0=0$. Resulta $c(F)\le C_2(d_w+1)rT_B$.

La [base de la fila](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/IsTwistedDualOfGaloisRep.lean#L23-L25) se suma exactamente. Además $\ell_A>\ell>\ell-1$ da $J\ge2$. Por tanto

$$
B_\Sigma:=\sum_w(d_w+1)rT_B=(2f+R)rT_B,\qquad
R\le\left\lfloor\frac{2f}{J+1}\right\rfloor .
$$

Si $J+1>2f$, ni siquiera cabe una fila. Para datos que satisfacen las hipótesis, la [elección racional de B](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/LongOrbitsRowColengthInertLocalisation.lean#L109-L148) da

$$
3C_2 B_\Sigma<\sum_w q_w^{\rm can}<(3C_2+1)B_\Sigma .
$$

Por ejemplo, si $f=4$ y $J=2$, se reparten ocho letras en filas de al menos tres. Caben una fila de grado ocho o dos de grados tres y cinco o cuatro y cuatro, atendiendo solo al recuento. Así, el factor $2f+R$ vale nueve o diez. El recuento por sí solo no garantiza que todas estas particiones se realicen.

En la desigualdad para la suma, el factor tres pertenece a la elección racional. La cota real anterior solo requiere $C_2$.

## 4. C y D. Dónde se paga la banda

Las [condiciones locales](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/TwentyWordsLeB.lean#L84-L104) proporcionan una palabra con los límites de [`WordBox` y una de dos configuraciones](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/TwentyWordsLeB.lean#L36-L58).

* **NT.** Hay al menos una letra que no es gruesa. Los signos alternan, no hay tres letras gruesas consecutivas, $z_a>\eta$ para toda letra y $20\max(W,S,\eta)\le\beta$.
* **AT.** Todas son gruesas. La longitud es par y el signo se determina por la paridad de la posición desplazada. Se exigen además las desigualdades `big1` y `big2`, una raíz primitiva de orden $\ell$ en los coeficientes y la condición de multiplicidades de `WordBaseC`.

En NT, al dar $d_w$ pasos se vuelve al mismo signo. Como cada paso lo invierte, $d_w$ es par también en este caso. En ambas configuraciones $d_w\ge2$. Junto con el §3 obtenemos **$R\le f$ en las tres ramas**. La paridad de C y D se ha deducido sin imponerla a B.

### La banda de una palabra y la banda de un lugar

En NT, sea $h=\beta+\eta+S$ si hay letras gruesas y $h=W+S$ si faltan. En ambos casos $h\le h_B$. La [condición de banda](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/CrystallineMapLemmas.lean#L68-L73) pide una letra que no sea gruesa, vecina de una gruesa por cualquiera de los dos lados, cuyo tamaño $z$ cumpla

$$
|\ell z-\beta|\le320\left(\ell\eta+\ell S+\frac{\beta}{\ell}+z+\ell\log_\ell(2h)\right).
$$

Denotemos su indicador por $I_{\rm loc}$. El [indicador del lugar](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/TwentyWordsLeB.lean#L106-L115), $I_w$, vale uno si hay **algún** punto bueno $\pi'$, alguna extensión buena y alguna palabra NT admisible con banda en ese lugar. Por eso $I_{\rm loc}\le I_w$. Aunque la palabra que estamos estudiando sea AT, otra elección puede activar $I_w$.

Hay una prueba sencilla para descartar la banda en todo el primo. Basta que

$$
\ell w_P+320\left(\ell\eta_3+\ell S_c+h_B/\ell+w_P+\ell L\right)
< b-(t+1)/2 .
$$

En efecto, el lado izquierdo dominaría $\beta$ por la desigualdad de banda, pues $z\le W\le w_P$ y $\log_\ell(2h)\le L$. Pero `WordBox` exige $\beta\ge b-(t+1)/2$. Si el criterio falla, aún podemos usar la [aproximación aritmética](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/LocalBoundTableFromDataBandCondition.lean#L36-L41). La banda obliga a que exista $s\in[w''(n),w_B]$ con

$$
|\ell s-b|\le1921(\ell\eta_3+\ell S_c+b/\ell+s+\ell L).
$$

Aquí se aplica directamente `band_arith` con $C=6\cdot320+1$, usando $|z-s|\le(t+1)/2$ y $b-(t+1)/2\le\beta\le b-(t+1)/2+1$, como en [el paso de la palabra al intervalo](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/LocalBoundTableFromDataBandCondition.lean#L75-L112). La existencia de tal $s$ es una condición necesaria. Por sí sola no produce una palabra.

### La suma de las filas canónicas

Separemos los [tres sumandos de la fuente](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/TwentyWordsLeB.lean#L15-L32). Definamos

$$
Q=1+h_B/\ell+\log_\ell h_B,\qquad
F_0=(w_P+\eta_3)/\ell+S_c+L .
$$

| Coste por lugar | Suma sobre los lugares |
| --- | --- |
| $H_w=(d_w+1)r h_B/\ell^2$ | $H_\Sigma=(2f+R)r h_B/\ell^2$ |
| $F_w=(d_w+1)r(F_0+\eta_3 I_w)$ | $F_\Sigma=r[(2f+R)F_0+\eta_3 A]$ |
| $M_w=d_w m Q$ | $M_\Sigma=2fm Q$ |

Aquí $A=\sum_w(d_w+1)I_w$ satisface $0\le A\le 2f+R\le3f$. Dos lugares con banda pueden tener costes distintos. Por ejemplo, si $f=4$ y los grados son $2,2,4$, marcar solo el lugar de grado cuatro da $A=5$. Marcar uno de grado dos da $A=3$. En ambos casos $2f+R=11$ y el coeficiente de $mQ$ sigue siendo ocho.

Al sustituir [`rowC`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/NonGaloisDescent/BoundAtTwoAndThreeForFamily.lean#L29-L29) en [las tres constantes](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/CommutingEndomorphismCondition.lean#L153-L165) salen $320+48=368$, $6\cdot320+12+6\cdot25=2082$ y $3\cdot23\cdot320+12\cdot23+9=22365$. Por [la selección racional en C y D](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/RowsCDRowConditionLocalBounds.lean#L62-L74),

$$
\begin{aligned}
P_0&=368H_\Sigma+2082F_\Sigma+22365M_\Sigma,\\
P_0&<\sum_w q_w^{\rm can}<P_0+F_\Sigma .
\end{aligned}
$$

Solo el coeficiente del segundo sumando aumenta en una unidad al pasar al extremo superior del intervalo.

## 5. Antes de elegir los racionales

**Proposición.** En C y D toda aplicación admisible de la fila $w$ satisface

$$
c(F)\le 320(H_w+F_w)+14720M_w .
$$

**Demostración.** Escribamos $d=d_w$. Usaremos dos estimaciones comunes. Para $0<u\le2h_B$,

$$
1+\log_\ell(2u)\le1+\frac{L+\log 8}{\log 11}\le L
$$

por $L\ge8$. Para $u=0$ se usa la convención de la fuente y el lado izquierdo vale uno. Si $H'$ es la anchura máxima empleada en el levantamiento, el [exponente de levantamiento](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/RowBoundsOfNonThickLetter.lean#L123-L141) cumple

$$
e'\le23(2+H'/\ell+\log_\ell(H'+1))\le46Q .
$$

En efecto, $H'\le2h_B$ por `WordBox` en NT y por las ventanas que se describen abajo en AT. Basta entonces usar $2h_B+1\le h_B^2$, pues $h_B\ge e^8$.

**Una letra no gruesa.** En [el primer miembro de `ThmB`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/CrystallineMapLemmas.lean#L75-L92), [aplicado a la palabra NT](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/RowBoundsOfNonThickLetter.lean#L99-L116), se obtiene

$$
\begin{aligned}
c(F)\le{}&320(d+1)r\left[\frac h{\ell^2}+\frac{W+\eta}{\ell}
+S+1+\log_\ell(2h)+\eta I_{\rm loc}\right]\\
&+320dm e'.
\end{aligned}
$$

El corchete queda acotado por $h_B/\ell^2+F_0+\eta_3 I_w$, usando [la comparación de indicadores](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/RowBoundsOfNonThickLetter.lean#L143-L159). Como $320\cdot46=14720$, se obtiene la cota anunciada.

**Todas las letras gruesas.** Ahora las [ventanas alternadas](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/RamifiedCoefficientChains.lean#L15-L40) dan $H_0=\max_a z_a+S+\eta\le h_B+\eta_3\le2h_B$ y $H'\le H_0$. Usamos las [estimaciones previas a la comparación](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/RowBoundsOfAllLettersThick.lean#L27-L37) en [la construcción de la fila AT](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/RowBoundsOfAllLettersThick.lean#L180-L205), con [sus cotas de altura](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/RowBoundsOfAllLettersThick.lean#L208-L231). Para cierto exponente $e_0$,

$$
\begin{aligned}
e_0&\le32H_0/\ell^2+4S+10\eta/(\ell-1)+25(1+\log_\ell(2H_0)),\\
c(F)&\le(d+1)r e_0+4dm e'\\
&\quad+\tfrac32 d\left[rS+2m\left(\frac{H_0+1}{\ell-1}+1\right)\right].
\end{aligned}
$$

El primer término de $e_0$ aporta a lo sumo $64H_w$ al multiplicar. Usamos $10/(\ell-1)\le11/\ell$ y $4+3/2\le25$ para reunir lo restante de $e_0$ y el término en $rS$ bajo $25(d+1)rF_0$. Por último,

$$
3\left(\frac{H_0+1}{\ell-1}+1\right)
\le3+\frac{99}{10}\frac{h_B}{\ell}\le10Q ,
$$

ya que $H_0+1\le3h_B$ y $\ell/(\ell-1)\le11/10$. Se obtiene en AT la cota más pequeña

$$
64H_w+25(d+1)rF_0+194M_w,\qquad 194=4\cdot46+10 .
$$

Esta implica la de la proposición. Para aprovecharla separadamente en el teorema del índice habría que poder escoger una palabra AT en cada extensión buena del lugar en cuestión. La estimación común admite ambas configuraciones. $\square$

## 6. Volver al índice

**Proposición.** Bajo las hipótesis del §1, con `GoodR`, [`IntegralityFromMetric`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/DecompositionData.lean#L350-L354) y las condiciones de finitud del índice, definamos

$$
\widehat P_{\rm filas}=
\begin{cases}
C_2 B_\Sigma & \text{en B},\\
320(H_\Sigma+F_\Sigma)+14720M_\Sigma & \text{en C o D}.
\end{cases}
$$

Entonces

$$
\boxed{\operatorname{vcc}_i(\pi)\le s_\pi+\mathrm{VVr}(\ell)+v_\ell(h_E)
+\widehat P_{\rm filas}+\mathcal E+\ell^{-2}.}
$$

**Demostración.** Sea $a_w$ la cota real de la fila en el §3 o el §5. Se ha elegido independientemente del morfismo y de la extensión buena. Para $\epsilon>0$ tomemos un racional $q_w$ con

$$
a_w<q_w<a_w+\epsilon/R .
$$

Hay al menos una fila porque $\sum d_w=2f>0$. Extendemos la función por cero fuera de las filas. El [paso de `RowL` a `RowAt`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/RowBoundAtPlaceOfLatticeColengthBound.lean#L17-L25) da [la condición de longitud](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/DecompositionData.lean#L251-L261) con esta función. En [las hipótesis del índice](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/DecompositionData.lean#L316-L335) solo se ha cambiado esa condición. El levantamiento de columnas es vacuo y las demás entradas se conservan como en [la prueba inerte](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/AdmissibleAtInert.lean#L47-L66).

El teorema del índice admite cualquier función racional con esas propiedades. Al aplicarlo, la suma sobre filas y columnas se reduce a $\sum_w q_w$ y el resto sigue siendo $\mathcal E$. Usamos [`KillAt`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/CommutingEndomorphismCondition.lean#L45-L51) para el término auxiliar. La suma de los racionales es menor que $\widehat P_{\rm filas}+\epsilon$. La conclusión vale para todo $\epsilon>0$, lo que prueba la proposición. $\square$

Esta deducción da otro mayorante de $\operatorname{vcc}_i(\pi)$. Los racionales de `X.lenRow` y la tabla canónica se conservan. Por ejemplo, en B su suma es estrictamente mayor que $3C_2B_\Sigma$. Sustituirla en una cota superior de $P$ por $C_2B_\Sigma$ invertiría el sentido de la comparación necesaria.

### El resto común

La [elección canónica de la constante](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/NonGaloisDescent/DecompositionInvariantsCondition.lean#L28-L46) y [su fórmula](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/NonGaloisDescent/FinrankMaxUnramifiedSubfieldPadicFinExtPos.lean#L376-L381) son las mismas que en el §5 de *La fila conjugada*. Si $\mu=\lfloor\log_\ell(2\lfloor2b\rfloor)\rfloor$, entonces $\mu\le(L+\log4)/\log11\le L-2$ y

$$
c_B=6+\mu+7t+4tn n_V(4+2\mu)\le8tn n_V L+8t+L .
$$

Por [los parámetros de rango](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/Params.lean#L6-L34), $n\ge1$, $t\ge13$ y $20\le n_V=r+t\le2t$. Como $s_0=1$, la suma de Legendre da $D_\delta=t-1+v_\ell((t-1)!)\le5t/4$. Con $S_0=fn n_Vt^2L$ y $R\le f$ queda

$$
\begin{aligned}
\mathcal E
&\le4ft(8tn n_V L+8t+L)+10t^2\\
&=32 S_0+ft^2(32+4L/t+10/f)\\
&\le33 S_0 .
\end{aligned}
$$

En la última línea basta $32+4L/t+10/f\le6L\le n n_V L$. El coeficiente 33 procede de contar las filas y evaluar $c_B$ directamente. Vale también para la tabla original. Así se completa la estimación del §4.2 de *Uniformidad* en sus propios términos,

$$
P\le33S_0+
\begin{cases}
(3C_2+1) B_\Sigma & \text{en B},\\
368H_\Sigma+2083F_\Sigma+22365M_\Sigma & \text{en C o D}.
\end{cases}
$$

Para usar la proposición basta, en cambio, sumar $33S_0$ a $\widehat P_{\rm filas}$ en el mayorante del índice. En ambos cálculos el coeficiente 33 se refiere exclusivamente al resto.

## 7. Alcance para (26.32)

Se han sumado las contribuciones de los lugares **sobre un primo fijo**. La dependencia de $J$, de $h_B$, del peso $A$ y de los parámetros de rango sigue visible. Queda por estudiar [el tratamiento de los primos fuera de estas ramas](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ResidueCharacters/TwistedPlaces.lean#L196-L222), incluidos los generadores, y después la suma ponderada sobre primos. La realización simultánea de las once condiciones de (26.32) para la familia variable sigue abierta.

**Fuentes y verificación.** Los enlaces a Lean fijan la revisión `7cbf7a0` del espejo. Las cotas afinadas y la nueva aplicación del teorema del índice son deducciones de esta nota. El cotejo de las declaraciones y de los pasos usados fue estático. Los controles aritméticos se registran en [el inventario](REGISTRO.json).
