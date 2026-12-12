# La fila conjugada y el coste del paso j

**Nota de investigación · 12 de diciembre de 2026 · Lectura posterior a H9.80**

[Seguimiento](Seguimiento-Riemann.md) · [Uniformidad en (26.32), §§2 y 4.1](Uniformidad-26-32.md) · [Wach y la ausencia de salto cero, §§6–7](Wach-salto-cero.md) · [Nota 26, §26.18](tex/capitulos/26-levantamientos-locales-filas-y-control-uniforme.tex)

¿Cuánto cuesta pasar de una columna $u$ a su fila conjugada $w$? La estimación anterior reservaba $m d_u E_\ell$ para el levantamiento en la fila y $r c_0(u)$ para los invariantes. Se pueden mejorar los dos sumandos. El primero depende de la posición del paso $j$ en la construcción. Para el segundo importa que solo vemos una parte de los invariantes a través de un cociclo reducido módulo $\ell^{E_\ell}$.

**Resultado.** Bajo las hipótesis del caso dividido que se precisan abajo, la colongitud normalizada de cada morfismo admisible de la fila está acotada por

$$
\boxed{(m-j)d_u E_\ell+r\min\{E_\ell,C_\ell\}.}
$$

Al reunir las filas y las columnas, la contribución local, con el término auxiliar $\ell^{-2}$ reservado aparte, admite el mayorante

$$
\boxed{\widehat P\le [N+2(m-j)f]E_\ell+25 f n\,t^2 n_V L.}
$$

Aquí $N$ cuenta las columnas, $f$ suma sus grados y $E_\ell$ es el [exponente común de levantamiento](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/LocalErrorBoundPlaces.lean#L18-L21). El exponente $C_\ell$ de Wach se recuerda en el §3. En particular, en el último paso $j=m$ queda **una copia explícita de la ventana por columna**. El mínimo del término de torsión puede seguir dependiendo de $E_\ell$. La fórmula sin redondear del §4 distingue ambas dependencias.

**Hipótesis y alcance.** Fijamos el [espejo 7cbf7a0](https://github.com/CocoSgt/riemann-hypothesis-lean/tree/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4) y las entradas del §2 de *Uniformidad en (26.32)*, incluidas `Hypotheses₂`, `Setup`, los datos canónicos, las dos hipótesis de levantamiento y las condiciones del teorema del índice. Tomamos un índice torcido en `RangeAD`, con `SplitK`, $\ell\ge5$ fuera de `gset` y $\pi\in Z_{\rm good}(i)$. Conservamos [la elección de signo y las condiciones locales](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/UnramifiedPlacesDeclared.lean#L30-L62) de esa construcción. El rango exacto, el mínimo y la nueva suma se deducen aquí. Las referencias a Lean corresponden a una lectura estática.

## 1. Contar antes de acotar

Escribimos $j=j(i)$, con [$1\le j\le m$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/DataN.lean#L69-L74), y ponemos $a=m-j$. Conviene distinguir el paso $j$ del número $j_u$ del §26.18, que mide una dimensión de cohomología. Para el grado local escribimos $d_u$. La [declaración de lugares](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/EmbeddingTypes.lean#L111-L120) empareja cada columna con su conjugada. Por [invariancia del grado](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JumpAndLengthOfAdmitted.lean#L615-L619), $d_w=d_u$.

**Proposición 1.** Para la columna, $j_u=a d_u$. Para la fila conjugada y toda extensión de coeficientes admitida, la dimensión sobre el cuerpo de coeficientes de $H^1_f$ de la representación dual `T2O` es también $a d_u$.

**Demostración.** La [fórmula de dimensión](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JumpAndLengthOfAdmitted.lean#L23-L39) usa Bloch–Kato, continuidad, cristalinidad, escisión de los encajes, la regla de cómputo de la filtración y la anulación de $H^0$ en el espacio vectorial. Con estas entradas, la dimensión de $H^1_f$ es la suma, sobre los encajes, de las multiplicidades de los saltos negativos. La [definición de la dimensión local](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/QuotientHomNonvanishingBound.lean#L766-L767) permite aplicar esta regla a `WpO`. Las condiciones de [columna](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/EmbeddingTypes.lean#L173-L178) y [fila dual](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/EmbeddingTypes.lean#L205-L235) suministran las hipótesis respectivas.

El signo importa incluso después de ampliar los coeficientes. La construcción toma el mismo testigo de `ConclusionJa` para declarar las columnas y para leer los saltos. Por [`embU_iff`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/AdmG2TwistSetup.lean#L32-L83), todo encaje en el cuerpo ampliado se lee a través del cuerpo de coeficientes inicial. La [columna](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JumpAndLengthOfAdmitted.lean#L934-L957) tiene orientación directa. En la [fila conjugada](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JumpAndLengthOfAdmitted.lean#L967-L988), `ambTypeD` excluye esa orientación en **cada** encaje.

El [diccionario de multiplicidades](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/AdmissibleParameterJ.lean#L94-L119) requiere la buena representación y la descomposición semisimple en $\pi$. Cada elemento del conjunto efectivo cuenta una vez. Los valores son enteros por [`jj_int`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/AdmG2TwistSetup.lean#L108-L145), la [inclusión de $J_W$ en $J_J$](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/DecompositionLocalAbove.lean#L25-L28) y la transformación entera $q\mapsto-q-1$. Por tanto podemos contar directamente en los conjuntos de parámetros.

| Lugar | Conjunto de saltos en un encaje | Número de negativos |
| --- | --- | --- |
| Columna $u$ | $J_W^+$ | $m-j$ |
| Fila $w$ | $\{-q-1:q\in J_W^-\}$ | $m-j$ |

Para ver la segunda cuenta sin perder el signo, escribamos $q=t-1-x$ con $x$ en el conjunto directo de los parámetros de ese encaje. El peso dual es $x-t$. Por las separaciones del §1 de la nota de Wach, cada $x$ satisface $x\le-2$ o $x\ge t+1$. Así $x-t<0$ equivale a $x<0$. Entre los pesos bajos $e_{j-1}-b_i+(t-1)/2$ esto ocurre precisamente para $i\ge j$, con $0\le i<m$. Los pesos restantes están por encima de $t+1$. Esta cuenta coincide con los [recuentos por signo](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/AdmissibleParameterJ.lean#L141-L163). No requiere igualar las etiquetas de dos encajes distintos.

Hay $d_u$ encajes en cada lado. La suma da las dos igualdades. En la [estimación de la fuente](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JumpAndLengthOfAdmitted.lean#L95-L117) se conserva la inclusión en el conjunto de $m$ pesos bajos. Contar los que tienen el signo requerido permite reemplazar $m$ por $m-j$. $\square$

## 2. Qué mide la fila

Trabajemos en $w$ sobre una extensión de coeficientes buena $F'$ con anillo de enteros $\mathcal O'$. Abreviemos $G=G_w$, $E=E_\ell$ y $e_{\rm loc}=\operatorname{long}_{\mathcal O'}(\mathcal O'/\ell\mathcal O')$. El entero $e_{\rm loc}$ normaliza las longitudes en esta extensión. El parámetro `e'` de los lemas de levantamiento corresponde a nuestro $E$.

La condición [`RowAt`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/QuotientHomNonvanishingBound.lean#L124-L151) cuantifica sobre todo morfismo equivariante continuo $F:V_1\to V_2$ que lleva el retículo $T_1$ sobre $T_2$. Las representaciones son continuas y de dimensión finita. La primera se sumerge en una suma finita de miembros de la familia `rDuO`. La segunda, con su retículo, se identifica en coordenadas integrales con `T2O`. El cambio de coordenadas y su inversa preservan los retículos y transportan los cociclos, como en el [paso al retículo estándar](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JumpAndLengthOfAdmitted.lean#L244-L277).

Denotemos por $Z_i$ los cociclos de $T_i$ que satisfacen la condición finita de Bloch–Kato, y por $B_i=\delta T_i$ los cobordes integrales. La [colongitud](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/WeaklyAdmissibleFiltrations/Statement.lean#L258-L266) se define por

$$
\operatorname{col}(F)=
\operatorname{long}_{\mathcal O'}
\frac{Z_2}{Z_2\cap(F_*Z_1+B_2)}.
$$

El [convenio de normalización](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/WeaklyAdmissibleFiltrations/Statement.lean#L544-L545) compara esta longitud con el mayorante multiplicado por $e_{\rm loc}$. La sobreyectividad en retículos implica la sobreyectividad en espacios vectoriales porque $T_2$ genera $V_2$. Así $V_1$ y $V_2$ son subcocientes de sumas de la familia, como exige el [levantamiento dual](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JumpAndLengthOfAdmitted.lean#L226-L243). Se obtiene

$$
\ell^E Z_2\subseteq F_* Z_1+B_2 .
$$

Pongamos $Z=Z_2$, $B=B_2$ y $Q_E=Z/[Z\cap(\ell^E Z+B)]$. Esta es la reducción cuya longitud se llama [`lenModPow`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/EmbeddingTypes.lean#L45-L55). Por [paso al cociente](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JumpAndLengthOfAdmitted.lean#L142-L149), $Q_E$ se proyecta sobre el módulo cuya longitud buscamos. Falta estimar la longitud de $Q_E$. Conservaremos las dos fuentes de esa longitud por separado.

## 3. El rango y la torsión en el mismo cociente

Sea $M=Z\cap\delta V_2$ y $\overline Z=Z/M$. La proyección natural da una sucesión exacta

$$
0\longrightarrow K_E\longrightarrow Q_E
\longrightarrow \overline Z/\ell^E\overline Z
\longrightarrow 0,\qquad K_E=\operatorname{im}(M\to Q_E).
$$

En efecto, $B\subseteq\delta V_2$ y $\ell^E Z\subseteq Z$. Un cociclo que va a cero a la derecha es suma de un elemento de $M$ y uno de $\ell^E Z$. La [prueba de la estimación integral](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/SatakeParameters/PeriodDataCrystallineAdmissible.lean#L11-L51) separa precisamente los cobordes racionales de los integrales.

**Parte de rango.** Por construcción $\overline Z$ se inyecta en $H^1_f(V_2)$, de dimensión $a d_u$ por la proposición 1. Usamos la [finitud local](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/SatakeParameters/AmbientH1fOfLocalFiniteness.lean#L13-L24). Para cualquier submódulo finitamente generado de $\overline Z/\ell^E\overline Z$, levantamos sus generadores a $\overline Z$. Generan un módulo libre de rango a lo sumo $a d_u$ sobre el anillo de valoración discreta. Su reducción módulo $\ell^E$ se proyecta sobre el submódulo elegido. Por el [criterio de longitud por submódulos finitamente generados](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/SatakeParameters/LengthQuotientSmulLeFinrankOfEmbedding.lean#L8-L69),

$$
\operatorname{long}_{\mathcal O'}(\overline Z/\ell^E\overline Z)
\le a d_u E e_{\rm loc}.
$$

Así evitamos suponer que $\overline Z$ sea finitamente generado.

**Parte de torsión.** Recordemos las constantes de Wach

$$
H=\lfloor 2e^L\rfloor+1,\qquad
\lambda=\lfloor\log_\ell(2H)\rfloor,\qquad
C=C_\ell=2+r(4+2\lambda)\le2+2rL.
$$

Para cada extensión buena y cada [retículo estándar](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/EmbeddingTypes.lean#L93-L95), se toma la [ventana dual explícita](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/JointCondH0allCanon.lean#L35-L49) con extremos $-H,H$ y nivel inicial $s=1$. Se conservan la continuidad, cristalinidad y [existencia del módulo de Wach](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/AdmH0Setup.lean#L39-L56). Aplicamos [la anulación por encaje](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/LocalSituation.lean#L193-L199) antes de ampliar el exponente a la constante canónica. El §7 de la nota de Wach da $\ell^C(V_2/T_2)^G=0$.

La observación adicional es que $K_E$ solo ve la imagen de los cobordes racionales dentro de $Q_E$. Definamos

$$
S=\{v\in V_2:\delta v\in Z\}.
$$

Para $v\in S$ las diferencias $\sigma v-v$ pertenecen a $T_2$. Luego $v+T_2$ es fijo, de donde $\ell^C v\in T_2$. Así $S\subseteq\ell^{-C}T_2$ y $S$ es libre de rango a lo sumo $r$. La aplicación $v\mapsto[\delta v]$ lleva $S$ sobre $K_E$. Su núcleo contiene dos submódulos por motivos diferentes.

- Contiene $\ell^C S$ porque $\delta(\ell^C v)$ es un coborde integral.
- Contiene $\ell^E S$ porque $\delta(\ell^E v)$ pertenece a $\ell^E Z$.

La suma de ambos submódulos es $\ell^{\min(E,C)}S$. En consecuencia

$$
\operatorname{long}_{\mathcal O'}K_E\le r\min(E,C)e_{\rm loc}.
$$

La [estimación mediante todos los invariantes](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/SatakeParameters/LengthIntegralCocyclesRationalCoboundariesLe.lean#L35-L55) basta para el término $rC$. El mínimo se obtiene al tener en cuenta la reducción en $Q_E$. Cuando $E<C$, esta deducción no da la anulación de todos los invariantes por $\ell^E$.

**Proposición 2.** Por aditividad de la longitud en la sucesión exacta y por la sobreyección del §2,

$$
\frac{\operatorname{col}(F)}{e_{\rm loc}}\le
a d_u E+r\min(E,C).
$$

La cota vale para toda la familia de morfismos de la fila. No se ha reducido el exponente exigido por el levantamiento. $\square$

## 4. Volver al teorema del índice

**Dónde se puede cambiar una cota.** En [`EmbeddingTypes.admitted`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/EmbeddingTypes.lean#L270-L278), $c_0$ interviene solo en [`H0ColumnLengthBound`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/EmbeddingTypes.lean#L180-L192). A pesar del nombre, esta cláusula se refiere al retículo dual del lugar conjugado. Con la anulación de Wach se puede aportar $C$ en esa cláusula y [repetir la prueba de la fila](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JumpAndLengthOfAdmitted.lean#L961-L993) con la misma ventana. Este camino da $m d_u E+rC$.

Para conservar además el rango exacto y el mínimo, volvemos un paso más atrás. El [teorema del índice con longitudes locales](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/SelmerLengthBoundAtPoint.lean#L23-L28) acepta una función racional de filas. Tomamos

$$
\operatorname{lenRow}(w)=a d_w E+r\min(E,C),\qquad
\operatorname{exp}(v)=E.
$$

La proposición 2 verifica [`LengthBoundAtPlaces`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/DecompositionData.lean#L251-L261) para toda fila y toda extensión buena. El levantamiento en columnas conserva su prueba original. En el [ensamblaje en un punto](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/SplitCaseBoundAtPointOfAdmittedItems.lean#L14-L32) se mantienen las entradas de reciprocidad de Artin, dualidad local de Tate y característica de Euler, las dos condiciones `admG2` (por punto y por signo), las condiciones de integralidad, no ramificación, Bloch–Kato y la cota $c_B$. Se vuelve a aplicar el teorema con la función indicada y se desarrolla su conclusión directamente. La [especialización `boundSplit`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/EmbeddingTypes.lean#L284-L313) volvería a introducir $m$ y $r c_0(u)$.

**La suma.** Sean $\mathcal C$ las columnas, $\mathcal R$ las filas, $N=|\mathcal C|$, $D=D_\delta$ y $b_u$ la longitud normalizada de los invariantes de la columna. Escribimos $B_\chi$ para el [máximo de las longitudes normalizadas de los caracteres](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/QuotientHomNonvanishingBound.lean#L403-L406) en las columnas y los índices $0<e<t$. Usamos la [partición](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/DecompositionData.lean#L95-L99), la conjugación y la [suma de grados](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/LocalDegreeSum.lean#L11-L20). Así $|\mathcal R|=N$ y cada parte suma $f=2n$ en grados. La [definición de `lenW`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/DecompositionData.lean#L177-L179) distingue los dos lugares. Por la [fórmula de columna](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/QuotientHomNonvanishingBound.lean#L847-L855) y las proposiciones 1 y 2, a cada pareja le corresponde

$$
\begin{aligned}
\text{columna}\quad &E+a d_u(E+D)+2D+b_u,\\
\text{fila}\quad &a d_u E+r\min(E,C).
\end{aligned}
$$

Reservamos $\ell^{-2}$ para los lugares auxiliares. Al sumar e incluir los otros términos del [índice global](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/DecompositionData.lean#L323-L335), definimos

$$
\begin{aligned}
\widehat P={}&(N+2af)E+[af+2N+4n_V(N+1)]D\\
 &+\sum_{u\in\mathcal C}b_u+rN\min(E,C)\\
 &+t(f+2N)c_B+tN B_\chi .
\end{aligned}
$$

Con las [condiciones de finitud y las exclusiones del primo](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/StarInequalityRowsADOfGlobalTheorems.lean#L20-L56), en particular la finitud del Selmer del punto y de los grupos correspondientes a $0<e<t$, y con [`KillAt`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/CommutingEndomorphismCondition.lean#L45-L51) y $\zeta_v\ne1$ en los lugares auxiliares, obtenemos

$$
\operatorname{vcc}_i(\pi)\le s_\pi+\mathrm{VVr}(\ell)
+v_\ell(h_E)+\widehat P+\ell^{-2}.
$$

Es una desigualdad para el índice fijo y el punto elegido. La [definición canónica](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/NonGaloisDescent/DecompositionInvariantsCondition.lean#L28-L46) fija $X.c_0$ por igualdad y [`DataAD`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/CommutingEndomorphismCondition.lean#L174-L177) fija también la descomposición del error. Ambas se conservan. La nueva desigualdad procede de volver a aplicar el teorema del índice.

## 5. Cuánto mejora la estimación

Sea $P$ la expresión local del §4.1 de *Uniformidad en (26.32)*, antes de reemplazar $b_u$ o $c_B$ por mayorantes. La [expansión anterior](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/InertiaEigenvalues/StarInequalityRowsADOfGlobalTheorems.lean#L61-L85) y la [definición del resto](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/LocalErrorBoundPlaces.lean#L40-L45) permiten una comparación exacta,

$$
\boxed{P-\widehat P=jf(2E+D)+
r\sum_{u\in\mathcal C}\bigl(c_0(u)-\min(E,C)\bigr).}
$$

El primer sumando reúne $jf E$ de la fila y $jf(E+D)$ de la columna. El segundo corresponde íntegramente a la fila. La longitud $b_u$ es la misma en ambos miembros. Contar aquí un segundo ahorro por los invariantes de la columna duplicaría una mejora que solo aparece al comparar dos **cotas** para $b_u$.

### Una cota que solo usa la escala

Por la nota de Wach, $\sum b_u\le rNC$. Para evaluar $c_B$ conservamos el entero [`cBnum`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/NonGaloisDescent/FinrankMaxUnramifiedSubfieldPadicFinExtPos.lean#L376-L381) con los parámetros canónicos. Pongamos $\mu=\lfloor\log_\ell(2(H-1))\rfloor$. Puede diferir de $\lambda$, pero $\mu\le\lambda$. Entonces

$$
\begin{aligned}
c_B&=6+\mu+7t+4tn n_V(4+2\mu)\\
&\le 8tn n_V L+8t+L .
\end{aligned}
$$

En efecto, $4+2\mu\le 2L$ y $t\ge 6$. Usamos [las restricciones de rango](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/LocalRingCardinality/Params.lean#L6-L34), que dan $r\ge7$, $t\ge r+6\ge13$ por paridad, $n_V=r+t\ge20$ y $3m<t$. Además $N\le f$, $D\le5t/4$ y $B_\chi\le t$. Sea $S_0=f n n_V t^2 L$. Se obtienen las tres cotas

$$
\begin{aligned}
[af+2N+4n_V(N+1)]D+tN B_\chi
 &\le \tfrac{89}{4}ft^2,\\
\sum b_u+rN\min(E,C)&\le ft^2(4/t+4L),\\
t(f+2N)c_B&\le 24 S_0+ft^2(24+3L/t).
\end{aligned}
$$

Para la primera basta acotar el corchete por $17ft$, usando $a\le m<t/3$, $n_V\le2t$ y $N+1\le2f$. La segunda usa $C\le2+2rL$ y $r<t$. Fuera de $24 S_0$ queda a lo sumo $ft^2(48+5L)\le 11ft^2L\le S_0$, pues $L\ge8$ y $n n_V\ge20$. Así se obtiene el coeficiente $25$ del comienzo.

**Qué significa el paso de 480 a 25.** El redondeo a 25 también es posible con las constantes originales. En efecto, $c_0=5+\lambda+4n n_V(4+2\lambda)\le (8+2/20)n n_V L$ y $r/t^2\le1/24$ por $(r+6)^2\ge24r$. Aun usando $2rNc_0$ para los dos términos de invariantes, estos cuestan a lo sumo $(27/40)S_0$. Fuera de ellos y de $24S_0$ queda a lo sumo

$$
ft^2(89/4+24+3L/t)\le (5/16)S_0.
$$

La suma de las dos fracciones es $79/80$. Por eso el cambio del coeficiente grueso procede en gran medida de evaluar $c_B$ directamente. La ganancia propia de la comparación de filas se mide en $P-\widehat P$ y en el coeficiente de la ventana.

### Ejemplo aritmético

Tomemos los datos numéricos del §4.3 de la nota anterior con $L=8$, $\ell=5$, $m=2$, $n=2$, $k=6$, $t=13$, $N=2$ y dos grados iguales a dos. Resultan $f=4$, $r=7$, $n_V=20$, $D=14$, $H=5962$, $\mu=\lambda=5$, $c_0=2250$, $C=100$ y $c_B=29222$. Para separar la dependencia de la ventana, dejamos $E$ como variable y escribimos $q=\min(E,100)$.

| Mayorante | Coeficiente explícito de $E$ | Coeficiente de $D$ | Torsión presupuestada en las dos filas |
| --- | ---: | ---: | ---: |
| Anterior | 18 | 252 | 31 500 |
| Paso $j=1$ | 10 | 248 | $14q$ |
| Paso $j=2$ | 2 | 244 | $14q$ |

Si $E\ge100$, el ahorro de las dos filas por torsión es $30\,100$. A ello se suman $8E+56$ en el primer paso o $16E+112$ en el segundo por el recuento de rangos. El ejemplo comprueba las multiplicidades en la suma. No presupone la existencia de una familia automorfa con estos tamaños.

## 6. Alcance para (26.32)

En la rama dividida, el parámetro de columna se conoce ahora por paso, $j_u=(m-j)d_u$, y la fila conjugada tiene un mayorante compatible con el mismo levantamiento. El crecimiento de la familia sigue impidiendo fijar simultáneamente las once constantes de (26.32). Quedan separados el coste de las filas en la rama inerte, los primos excluidos y la suma ponderada global. Para proseguir con las filas inertes conviene empezar por [`IsRowB`](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/CommutingEndomorphismCondition.lean#L165-L168) y [las dos condiciones locales](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Formalism/SharpRestriction/LevelLetterCocycles/JointConditionsZpowers/CommutingEndomorphismCondition.lean#L184-L187) que separan la rama B de las ramas C y D.
