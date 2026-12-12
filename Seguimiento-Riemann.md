# Seguimiento de Riemann explicado

**12 de diciembre de 2026 · Punto de partida para retomar el proyecto**

La edición de referencia es [H9.80](https://github.com/lachenmann/riemann-notas/tree/1a51942527d6c1a0ee5627a8585fb9bd3bc640a0). El manuscrito se mantiene sin cambios. Al retomar el trabajo, leer estas entradas y consultar el [estado del cuaderno](ESTADO.md). El punto de partida para la investigación de la [Nota 26](tex/capitulos/26-levantamientos-locales-filas-y-control-uniforme.tex) es la entrada 8.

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

**Alcance del cotejo.** El archivo de enunciados de `ComparatorChallenges` deja la prueba de `extended_riemann_hypothesis` con `sorry`. Esto describe únicamente el archivo enlazado. En este cotejo no se localizó una reproducción independiente ni se estableció un vínculo con las cotas de (26.32) discutidas en el §26.18. La construcción uniforme de los certificados sigue pendiente en las notas.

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

**Para retomar.** Leer los §§6–7 de la entrada 8 y el pasaje sobre `LinkDIVt` de la [Nota 9](tex/capitulos/09-parametros-y-ventanas-comunes.tex). Desde `InpAtOf`, seguir `DIVinN_at` hasta las pendientes. Precisar en qué paso se dobla el término, qué rango aparece en cada denominador, dónde se usa su positividad y qué queda del factor $mD^0$. Separar el aporte de `DIVt` y cotejar el resultado con $x^{C\varepsilon}\mathcal B$.
