# Seguimiento de Riemann explicado

**13 de diciembre de 2026 · Punto de partida para retomar el proyecto**

La edición de referencia es [H9.80](https://github.com/lachenmann/riemann-notas/tree/1a51942527d6c1a0ee5627a8585fb9bd3bc640a0). El manuscrito se mantiene sin cambios. Al retomar el trabajo, leer estas entradas y consultar el [estado del cuaderno](ESTADO.md). El punto de partida para la investigación de la [Nota 26](tex/capitulos/26-levantamientos-locales-filas-y-control-uniforme.tex) es la entrada 10.

## 1. Rubinstein · Teorema C y determinante de Gram

**Cotejo concluido.** H9.75–76 ya distingue los determinantes. No se propone una aclaración.

Michael O. Rubinstein, [*An outline of the shortened proof of the Riemann hypothesis*, v1.5.14, §8, p. 25, ecuación (8.7)](https://math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/outline_versions/rh-outline-v1.5.14.pdf#page=25), 11 de diciembre de 2026. En el esquema, la fórmula del producto se aplica al determinante de Gram sin torcer de una base completa. La conclusión del teorema C acota por abajo el parámetro de la cota de covolumen. No da por separado una cota inferior para la norma aritmética del determinante inicial de orden $n$.

| Paso | Cotejo con H9.80 |
| --- | --- |
| Familia original | El [§0.19](tex/capitulos/00-covolumen.tex), p. 37, llama $C_\sigma(y)$ al cuadrado del covolumen de las $n$ filas levantadas y transformadas por $\sigma$. La cota $C_\sigma(y)\le e^V$ se exige para todo $\sigma$. |
| Base completa | El [§0.23](tex/capitulos/00-altura-base.tex), pp. 48–49, añade $\nu=D-n$ filas y forma $X=(y,z)$. El [§0.78](tex/capitulos/00-auditoria-gram.tex), p. 218, designa por $H_X=\det G_1(X)$ el determinante de orden $D$. Corresponde al $\widetilde H$ de Rubinstein. |

**Dónde interviene Fischer.** En cada conjugada, Fischer separa los dos bloques de la matriz de Gram y Hadamard acota el bloque añadido. Con la notación del §0.78 resulta

$$
C_\sigma(X)\le C_\sigma(y)\,C_\sigma(z)
\le \exp(V+\nu\beta_0).
$$

Formar el producto hermitiano antes de aplicar $\sigma$ puede cambiar el resultado. Si $c$ es la conjugación compleja, el §0.78 usa Cauchy–Schwarz para pasar de las dos familias transformadas al conjugado del determinante fijo,

$$
|\sigma(H_X)|^2\le C_{c\sigma c}(X)\,C_\sigma(X)
\le \exp\bigl(2(V+\nu\beta_0)\bigr).
$$

**Dónde interviene la fórmula del producto.** La [exposición de las alturas](tex/capitulos/00-formas-largas.tex), pp. 54–56, y el [§0.79](tex/capitulos/00-auditoria-producto.tex), p. 221, explicitan un paso adicional en la edición compacta. El determinante de la base completa interviene en la primera estimación de altura. Al combinar los testigos de $a$ y $a^{-2}$, se cancelan los cocientes en cada lugar. La fórmula del producto se aplica al testigo algebraico $H_1^2H_2$ de la unidad. Así se distingue el papel de $H_X$ del que cumple el testigo final.

## 2. OpenAI · Zetas de Dedekind · 12 de diciembre de 2026

**Vía externa.** Registro del 12 de diciembre. La [ficha del preprint *The extended Riemann hypothesis for Dedekind zeta functions*](https://github.com/openai/math/blob/2c4c41bc/preprints/The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026/README.md) fecha la edición el 11 de diciembre de 2026.

**Objetivo.** Para todo cuerpo de números $K$, cada cero de $\zeta_K$ en la franja abierta $0<\operatorname{Re}s<1$ tiene parte real $1/2$. El caso $K=\mathbb Q$ recupera la hipótesis de Riemann.

**Cuantificadores en Lean.** En la revisión `2c4c41bc`, la [línea 81](https://github.com/openai/math/blob/2c4c41bc/lean/ComparatorChallenges/ExtendedRiemannHypothesis.lean#L81) corresponde a los caracteres primitivos de Dirichlet. El [bloque ERH, líneas 89–112](https://github.com/openai/math/blob/2c4c41bc/lean/ComparatorChallenges/ExtendedRiemannHypothesis.lean#L89-L112) considera toda función $Z\colon\mathbb C\to\mathbb C$ holomorfa fuera de $1$ que coincida con la serie de Dedekind de $K$ cuando $\operatorname{Re}s>1$. Para cada continuación de ese tipo exige

$$
0<\operatorname{Re}s<1 \quad\text{y}\quad Z(s)=0
\quad\Longrightarrow\quad \operatorname{Re}s=\tfrac12.
$$

**Reproducción externa (12 de diciembre de 2026).** [Andrew Sutherland](https://math.mit.edu/`drew/erh/) y [Michael Rubinstein](https://github.com/mrubinst/openai-erh-lean-check) recompilaron por separado la revisión [`0a7d702ba75d`](https://github.com/openai/math/commit/0a7d702ba75db81ba09de7600adeefcd637588c1). En ambas comprobaciones, Comparator aceptó los cinco enunciados de los dos archivos de desafíos. El [control de axiomas](https://github.com/mrubinst/openai-erh-lean-check/blob/d6688059aef3c856f3b6b372d318e895600049f2/index.html#L87-L92) dio en los cinco casos únicamente `propext`, `Classical.choice` y `Quot.sound`.

El [archivo de enunciados](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/ComparatorChallenges/ExtendedRiemannHypothesis.lean#L89-L112) coincide con el de `2c4c41bc`. El `sorry` de `extended_riemann_hypothesis` ocupa el lugar reservado a la prueba en el desafío. La [solución, `dedekindZeta_criticalLine`](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/ExtendedRiemannHypothesis/Main.lean#L14-L21), construye para cada $K$ una función entera $g$ con $g(1)\ne0$ y $g(s)=(s-1)\zeta_K(s)$ para $\operatorname{Re}s>1$. Demuestra además que todos los ceros de $g$ en la franja abierta están en la recta crítica.

**De la existencia a la unicidad.** El cociente $g(s)/(s-1)$ proporciona una continuación fuera de $1$. Dada cualquier continuación $Z$ del enunciado, el [adaptador, `extended_riemann_hypothesis`](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/ExtendedRiemannHypothesis/FormalConjectures.lean#L245-L262), aplica el principio de identidad en el dominio conexo $\mathbb C\setminus\{1\}$. Como ambas funciones coinciden en un entorno de $2$, se tiene $Z(s)=g(s)/(s-1)$ en todo ese dominio. En la franja abierta $s-1\ne0$, de modo que $Z$ y $g$ tienen allí los mismos ceros.

**Alcance del cotejo.** La reproducción externa verifica los enunciados formales. No sustituye la revisión matemática del preprint ni establece un vínculo con [las cotas de (26.32)](Uniformidad-26-32.md) del §26.18. La construcción uniforme de los certificados sigue pendiente en las notas. H9.80 permanece intacto.

## 3. Investigación de (26.32) · 12 de diciembre de 2026

**Resultado.** La nota [Uniformidad en (26.32)](Uniformidad-26-32.md) muestra por qué las once constantes de la proposición 26.13 no pueden fijarse simultáneamente en la escala creciente del espejo. Para los índices torcidos del rango estudiado se deducen cotas dependientes de la escala. En el caso dividido se obtiene además un criterio para los menores a partir del exponente que anula los invariantes. La deducción conserva las hipótesis de la fuente.

**Continuación.** La entrada 4 desarrolla la anulación que se utiliza en el §3. La rama inerte mantiene un coste de filas separado. Los primos excluidos y la suma ponderada global quedan fuera de esta estimación. H9.80 se conserva como edición de referencia.

## 4. Wach y la ausencia de salto cero · 12 de diciembre de 2026

**Resultado.** [Qué potencia de ℓ anula los invariantes](Wach-salto-cero.md) reconstruye el paso desde una clase fija módulo el retículo hasta un vector fijo en la componente de un encaje. En el caso dividido, con las hipótesis y elecciones canónicas de la entrada 3, se deduce $B_0\le r C_\ell\le 2r+2r^2L$. La fila dual admite la misma cota para su longitud de invariantes tras repetir el argumento con su propio retículo. El cotejo fue estático.

**Continuación.** La entrada 5 recoge la comparación de filas y la suma por parejas.

## 5. La fila conjugada y el paso j · 12 de diciembre de 2026

**Resultado.** En [La fila conjugada y el coste del paso j](Fila-conjugada.md) se deduce, para la rama dividida canónica, el rango $(m-j)d_u$ en la columna y en su fila conjugada. La colongitud normalizada de la fila admite la cota $(m-j)d_uE_\ell+r\min(E_\ell,C_\ell)$. Al volver al teorema del índice, el coeficiente explícito de $E_\ell$ baja de $N+2mf$ a $N+2(m-j)f$. El §5 separa la diferencia exacta entre mayorantes del redondeo numérico. El cotejo fue estático y H9.80 sigue intacto.

**Continuación.** La entrada 6 reúne las tres ramas inertes y distingue el coste canónico de la cota directa para el índice.

## 6. Las filas inertes B, C y D · 12 de diciembre de 2026

**Resultado.** En [Las filas inertes B, C y D y la suma por grados](Filas-inertes.md) se deduce que hay a lo sumo $f$ filas. En B cada una exige $J+1$ letras. En C y D la alternancia fuerza grado par y el coste de la banda depende de la suma de $d_w+1$ sobre los lugares marcados. Con las hipótesis de la nota, el resto común se acota por $33fn n_Vt^2L$, frente al coeficiente 840 del §4.2 de *Uniformidad*. El §6 vuelve al teorema del índice para aprovechar cotas menores sin modificar los racionales de la tabla. El cotejo fue estático y H9.80 sigue intacto.

**Continuación.** La entrada 7 sitúa los primos restantes en la suma ponderada y precisa las hipótesis para pasar a la Nota 25.

## 7. Primos excluidos, lista excepcional y suma ponderada · 12 de diciembre de 2026

**Resultado.** [Los primos que faltaban y la suma ponderada](Primos-y-suma-ponderada.md) separa los generadores, los divisores de $Q_S$ y el 3, los ramificados $q,d$, los primos grandes con coste de filas nulo, los excepcionales grandes y el resto ordinario. La lista excepcional concreta se reconstruye por divisores de enteros en ventanas. En la escala grande del §5 sus primos vuelven a A o C.

Bajo las hipótesis de la nota, fuera de la parte ordinaria el coste ponderado, incluidos los términos globales de $G_0$ y reservando aparte la serie de Selmer, es a lo sumo $(4C+2)fmbL$. Para la tabla completa se deduce $\eta_{\rm tot}(j)\le d_j[64(C+1)^3 fmbL^2+\mathcal V]$. El §7 separa el coste adicional del transporte desde la familia recortada. Son deducciones en español a partir de cotas citadas. H9.80 sigue intacto.

**Continuación.** La entrada 8 sigue la serie de Selmer hasta las ventanas y explica la suma de los pasos de la Nota 25.

## 8. La serie de Selmer al variar el cuerpo y el corte · 12 de diciembre de 2026

**Resultado.** [La serie de Selmer al variar el cuerpo y el corte](Selmer-torres-y-ventanas.md) reconstruye la selección de una ventana común, la reunión de las tres cotas y el cambio de escala que permite pasar de 401 a 400. Con las entradas citadas, $\mathcal V(E,t)\le\sqrt b$ para los miembros disponibles de la familia. Las excepciones de las torres son índices de torcidos. La entrada 7 seleccionaba primos.

Con las hipótesis de tamaño del §5, $\mathcal V=o((\log x)^2N_c)$ y $(\log x)^2N_c=o(fmbL^2)$ uniformemente. El §6 separa la hipótesis de rango de la cota de Selmer y deduce $\sum_{j=1}^m\eta_j\le mD^0(C_N+o(1))fmbL^2$ para una constante fija $C_N>0$ de `LinkN`. Se conservan las dependencias de escala de la entrada 3. H9.80 sigue intacto.

**Continuación.** La entrada 9 identifica los rangos, el lugar del factor dos y la contribución de las longitudes al presupuesto por traslación.

## 9. De los defectos a las pendientes · 12 de diciembre de 2026

**Resultado.** [De los defectos a las pendientes](De-los-defectos-a-las-pendientes.md) sigue `DIVinN_at` hasta la comparación de base. Si $\eta_j\le D^0\beta$, las longitudes aportan a lo sumo $m\beta$ tras identificar y dividir por el rango positivo de la base. Se añaden $m(\log d_g+\log s)$ y las otras partidas del §4. El índice hermitiano contiene una vez la longitud del cociente. El retorcimiento común $2F_*$ se cancela antes del promedio por rangos de las palabras. El §4 precisa el sentido de `LinkDIVt`, `LinkDIV` y `DIV`.

Bajo las hipótesis puntuales, `ErrWindows` y `LargeX`, el §6 demuestra en español que para toda traslación $\Delta_{u_0}\le x^{C_*\varepsilon}\mathcal B$, con $C_*=\max\{e_D+1,e_L+2,3\}$ y $a_E=2xb$ en la Nota 9. Se distingue el enunciado definido en el espejo de la demostración desarrollada aquí. Con las entradas de `StLoss` se puede usar $e_L=0$. Queda abierta la justificación de $e_D\le2$ para la familia concreta. H9.80 permanece intacto.

**Continuación.** La entrada 10 reconstruye las dos pérdidas finitas y la elección de pesos para todas las traslaciones.

## 10. Las pérdidas finitas y la elección común de pesos · 12 de diciembre de 2026

**Resultado.** [Las pérdidas finitas y la elección común de pesos](Perdidas-finitas-y-pesos-comunes.md) sigue `LinkG_at`, `stCore` y `lossF_of_core`. Bajo `ChosenTT`, `ChosenBad`, `LinkG` y `CoverAll`, en cada ventana suficientemente lejana hay pesos comunes con $\mathrm{IO}\le Q$ y $\mathrm{ASK}-G_a\le(3C+13)Q$ para cada traslación, donde $Q=\#\mathrm{TT}\,mb$. Se justifica así $e_L=0$. La partida `tPrHigh` conserva $2C(\log4)Q$ en el mayorante.

El §6 distingue la elección de pesos de la realización de cada traslación. El §7 compara `lossF_of_7W` y deduce en español que la proporción de vectores que incumplen `ChW_at` tiende a cero en la caja uniforme de pesos. Con las hipótesis de la entrada 9 queda $C_*=\max\{e_D+1,3\}$. H9.80 permanece intacto.

**Para retomar.** Leer los §§6–8 de la entrada 10 y la comparación de evaluación en [De los defectos a las pendientes](De-los-defectos-a-las-pendientes.md). Rastrear $e_D$ desde `rhs_le_record` en `RecBridge` hasta `arithAt_rec` y `DivisionKernelConstantBounds`. Distinguir la potencia suficiente para la desigualdad local de la que admite la familia completa. Cotejar la especialización $e_D=2$ de la [Nota 9](tex/capitulos/09-parametros-y-ventanas-comunes.tex) sin presuponerla.
