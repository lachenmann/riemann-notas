# Estado del cuaderno

## Investigación posterior a H9.80 · 12 de diciembre de 2026

En [Qué potencia de ℓ anula los invariantes](Wach-salto-cero.md) se reconstruye la comparación de Wach y se obtiene, bajo las hipótesis del caso dividido, $B_0\le 2r+2r^2L$ al conservar el exponente de un encaje. La estimación dual se deduce por separado. Falta determinar cómo se propaga esta mejora al coste de la fila conjugada.

La nota [Uniformidad en (26.32)](Uniformidad-26-32.md) distingue el caso de parámetros acotados del crecimiento de la familia theta. Bajo las hipótesis del espejo citado se han localizado las dos ventanas de levantamiento y el control de invariantes, y se han deducido estimaciones por escala. El [seguimiento](Seguimiento-Riemann.md) indica la próxima comprobación. Se conserva el manuscrito H9.80 sin cambios. El cotejo fue estático.

## H9.77–80 — Cierre editorial provisional, 12 de diciembre de 2026

**Lectura.** La portada enlaza el argumento de la edición compacta con las 26 notas de estudio. La [concordancia](tex/concordancia.tex) reúne las preguntas comunes en la p. 531, compara las sumas, las dos cotas unilaterales y las convenciones de notación en la p. 532 y precisa el alcance de los cinco enunciados en la p. 533.

**Inventario.** Las veinte deducciones D01–D20 están desarrolladas en español. Las 28 entradas de los §§0.72–0.75 explicitan las hipótesis y el uso de resultados que se siguen citando. El cotejo de la edición compacta `72fead1` fue estático. La reproducción formal de los 794 módulos propios corresponde a H9.12. El espejo `7cbf7a0` se identifica por separado en la bibliografía de las notas.

**Control editorial.** Se conservaron el número y la página de las 1481 etiquetas previas. Se comprobaron los 2992 destinos de enlaces internos y las rutas e intervalos de 840 enlaces distintos a 216 archivos Lean. El PDF tiene 533 páginas.

**Para continuar.** En el §26.18 de la [Nota 26](tex/capitulos/26-levantamientos-locales-filas-y-control-uniforme.tex) queda por realizar simultáneamente las condiciones de (26.32) para la familia theta variable. El ejemplo de la p. 533 explica por qué conocer el rango en cada caso deja sin controlar la valoración de los menores al variar los datos.

## H9.73–76 — Auditoría transversal, 12 de diciembre de 2026

**Recorrido.** El [§0.76](tex/capitulos/00-auditoria-escalas.tex), pp. 214–215, calcula el desplazamiento de la ventana de nivel. El [§0.77](tex/capitulos/00-auditoria-filas.tex), pp. 216–217, sigue el racional y las filas desde las columnas hasta el índice y la cota de norma. El [§0.78](tex/capitulos/00-auditoria-gram.tex), pp. 218–219, distingue los determinantes y sus dimensiones. El [§0.79](tex/capitulos/00-auditoria-producto.tex), pp. 220–221, verifica las potencias del carácter, el signo del término de las dimensiones que faltan y la vuelta al criterio unilateral.

**Precisiones en el argumento principal.** Los §§0.19–0.20 delimitan el bloque de las filas iniciales y el caso sin lugares gruesos. El §0.24 justifica la no anulación antes de la división ordinaria. El §0.25 distingue la cota de los emparejamientos sobre la imagen y sobre la recta de rango uno.

**Control y alcance.** La edición de 530 páginas conserva la numeración de las 1472 etiquetas anteriores. Se comprobaron los 2722 enlaces internos, las 38 referencias directas y la coincidencia de los 17 enlaces de la auditoría con el inventario. Se ensayaron el redondeo, los determinantes y los exponentes con aritmética exacta. Se cotejó la revisión `72fead1` sin volver a ejecutar Lean.

**Situación al término de H9.76.** Quedaba por unificar las remisiones y las convenciones de lectura y por distinguir los resultados reproducidos en H9.12 de las deducciones y las citas del cuaderno.

## H9.69–72 — Revisión de las entradas especializadas, 12 de diciembre de 2026

**Cobertura.** Los 20 grupos de deducciones directas se revisan en 28 entradas. El [§0.72](tex/capitulos/00-entradas-analisis.tex), pp. 203–204, distingue la elección del torcido a altura fija de la uniformidad de las ventanas. El [§0.73](tex/capitulos/00-entradas-columnas.tex), pp. 205–207, precisa para qué columnas y qué torcidos sirven las cotas y la estimación de los momentos.

**Dependencias entre grupos.** El [§0.74](tex/capitulos/00-entradas-levantamientos.tex), pp. 208–210, explica cómo D13 usa la igualdad de dimensiones de D16 antes de probar que hay filas no nulas. Esa positividad interviene después en D17 y D18. El [§0.75](tex/capitulos/00-entradas-caracteres.tex), pp. 211–213, identifica las dos proyecciones de D19 y las condiciones simultáneas que impone D20.

**Alcance.** Se cotejaron enunciados y aplicaciones en la revisión `72fead1`, sin volver a ejecutar Lean. Entre las entradas que merecen un desarrollo ulterior están las estimaciones de energía con restricciones, la comparación simple de trazas y el paso de longitudes de Selmer a denominadores. Sigue pendiente la realización uniforme de los certificados de la Nota 26 en su propio recorrido.

**Control.** La edición de 522 páginas conserva la numeración de las 1468 etiquetas anteriores. Se verificaron los 2681 enlaces internos, las 38 referencias directas y la coincidencia de los 75 enlaces de los cuatro apartados con los del inventario. Esos 75 pasajes pertenecen a 60 archivos Lean.

**Situación al término de H9.72.** Quedaba por seguir las dependencias de D01–D20 hasta sus aplicaciones en los §§0.17–0.26.

## H9.65–68 — Descensos y leyes de intercambio, 12 de diciembre de 2026

**Inyectividad.** El [§0.68](tex/capitulos/00-descensos.tex), pp. 190–192, construye los descensos y comprueba la no anulación en la base. El [§0.69](tex/capitulos/00-cuadrado.tex), pp. 193–195, explica cómo la primera ley permite desplazar un descenso y deducir la inyectividad en ambas cuadrículas sin dividir por la constante de proporcionalidad.

**Volumen y filas.** El [§0.70](tex/capitulos/00-cuadrado-adjunto.tex), pp. 196–198, obtiene la ley adjunta para la primera cuadrícula. El [§0.71](tex/capitulos/00-coste-intercambios.tex), pp. 199–202, justifica las divisiones en la forma de Gram y recupera las cotas de altura $2m^2tx^{999}$ para la cadena y $4m^2tx^{999}$ para las filas. El orden inicial de las sumas se cuenta por separado.

**Alcance.** Se cotejó la revisión `72fead1` sin volver a ejecutar Lean. Se usan el intercambio de integrales theta, las identidades de los núcleos, la suma de Gauss matricial y las cotas del período final, entre otras entradas.

**Control.** La edición de 511 páginas incorpora 30 ecuaciones, conserva la numeración de las 1434 etiquetas anteriores y contiene 2614 enlaces internos con destino válido. Se comprobó la transformada en los 729 argumentos de un ejemplo sobre el cuerpo de tres elementos. También se ensayaron las sumas de Gauss, los signos, la cancelación de pesos y las cuentas de costes.

**Situación al término de H9.68.** Quedaba por revisar las hipótesis, las aplicaciones y el alcance de las entradas especializadas.

## H9.61–64 — Comparación de trazas de D16, 12 de diciembre de 2026

**Rigidez y giros.** El [§0.64](tex/capitulos/00-rigidez.tex), pp. 178–180, distingue el anulador y el determinante en la inercia. El [§0.65](tex/capitulos/00-giros-cubicos.tex), pp. 181–182, explica cómo tres giros permiten evitar dos etiquetas sin cambiar los coeficientes en matrices de polinomio reducible.

**Comparación.** El [§0.66](tex/capitulos/00-traza-simple.tex), pp. 183–186, construye una expresión de la traza con el soporte requerido por la comparación simple. El [§0.67](tex/capitulos/00-determinantes-firmas.tex), pp. 187–189, recupera dimensiones, multiplicidades y determinantes. Se sigue la transferencia de sistemas a la lista de D20 y la cancelación de los factores de Gram en D17.

**Alcance.** La prueba usa la existencia de representaciones asociadas, la compatibilidad local y global, el soporte de los caracteres cuspidales y la fórmula simple de trazas con sus entradas orbitales. Se cotejó la revisión `72fead1` sin volver a ejecutar Lean.

**Control.** La edición de 498 páginas incorpora 28 ecuaciones, conserva la numeración de las 1402 etiquetas anteriores y tiene 2563 enlaces internos con destino válido. Se comprobaron los giros sobre las 756 órbitas primitivas en grado tres sobre el cuerpo de 19 elementos, además de ejemplos de escala, signos, proyectores y determinantes.

**Situación al término de H9.64.** Quedaba por reconstruir la elección de los descensos, las dos leyes de intercambio y el coste de iterarlas en D14 y D16.

## H9.57–60 — La fórmula de Rallis en D16 y D17, 12 de diciembre de 2026

**Convergencia.** El [§0.60](tex/capitulos/00-doblamiento.tex), pp. 165–167, explica qué gráficas sobreviven en el doblamiento y justifica el paso a una integral sobre el grupo. El [§0.61](tex/capitulos/00-serie-rallis.tex), pp. 168–170, calcula la masa finita y obtiene la serie de Rallis con convergencia absoluta.

**Inyectividad y volumen.** El [§0.62](tex/capitulos/00-dato-dual.tex), pp. 171–173, varía el segundo dato para aislar una integral en la clase de la identidad. El [§0.63](tex/capitulos/00-normalizacion-rallis.tex), pp. 174–177, sigue los factores de nivel hasta el índice final del §0.44. La ecuación (0.274) da $a=-mrt-\binom{m}{2}t^2$.

**Alcance.** Se citan la fórmula de Siegel–Weil, las mayorantes theta, la positividad local, las leyes del triángulo y la comparación de trazas. Se cotejó la revisión `72fead1` sin volver a ejecutar Lean.

**Control.** La edición de 486 páginas incorpora 24 ecuaciones, conserva la numeración de las 1374 etiquetas anteriores y tiene 2521 enlaces internos con destino válido. Se comprobaron 700 casos de la fórmula del índice y se obtuvieron los índices 21 y 52 por enumeración independiente.

**Situación al término de H9.60.** Quedaba por desarrollar la comparación de trazas en D16 y examinar las leyes de intercambio del triángulo de D14 y D16.

## H9.53–56 — Separación y ortogonalidad de D18, 12 de diciembre de 2026

**La separación.** El [§0.56](tex/capitulos/00-punto-grande.tex), pp. 151–153, localiza un punto cerca del supremo y deduce la fórmula de reproducción a partir de Rallis. El [§0.57](tex/capitulos/00-aproximacion-theta.tex), pp. 154–156, construye la aproximación con el margen estricto de (0.232). El [§0.58](tex/capitulos/00-aislamiento.tex), pp. 157–159, fija un aproximante al aplicar Fubini y compara después cada rotación por separado. La contradicción en (0.244) prueba la sobreyectividad del §0.45.

**La ortogonalidad.** El [§0.59](tex/capitulos/00-periodos-productos.tex), pp. 160–164, añade planos hiperbólicos, transfiere el polinomio de Hecke y deduce la anulación por filas mediante un período sobre el estabilizador. La misma deducción explica el período del §0.54. Se corrigió en el §0.45 la potencia del generador del ideal del módulo cuadrado.

**Alcance.** Se usan la fórmula de Rallis, las estimaciones de Fock y de la serie discreta, el lema de las reflexiones, la transferencia no ramificada, las cotas theta y las identidades de Weil. Se cotejaron las fuentes en la revisión `72fead1` y se comprobaron ejemplos finitos. No se volvió a ejecutar Lean.

**Control.** La edición de 473 páginas añade 25 ecuaciones, conserva la numeración de las 1345 etiquetas anteriores y tiene 2462 enlaces internos con destino válido. Las 26 notas y las fuentes conservan su texto y composición salvo los folios.

**Situación al término de H9.56.** Quedaba por reconstruir la convergencia y la no anulación en la fórmula de Rallis y precisar los factores de nivel de D16 y D17.

## H9.49–52 — El jet indicador y la forma de prueba de D19, 12 de diciembre de 2026

**La escala común.** El [§0.52](tex/capitulos/00-seis-copias.tex), pp. 139–141, explica la dirección de la cota y por qué bastan seis copias para controlar una derivada. El [§0.53](tex/capitulos/00-jet-indicador.tex), pp. 142–144, reúne doce copias y recupera una indicadora para cada inclusión. La escala de (0.212) sirve para todos los primos.

**El número de clases.** El [§0.54](tex/capitulos/00-cuatro-bloques.tex), pp. 145–147, deduce la identidad de los cuatro bloques y comprueba las condiciones de la forma de prueba. El [§0.55](tex/capitulos/00-numero-clases.tex), pp. 148–150, explica el paso del cubo al cuadrado por inversión de Fourier y la aparición del cubo en el testigo (0.174) después de la proyección.

**Alcance.** Se usan, entre otras entradas, la cota de Katz, los lemas de acoplamiento de Frobenius, la realización de las secciones, las fórmulas de norma y la anulación de períodos. Se cotejó el código de la revisión `72fead1` y se comprobaron las identidades en ejemplos finitos. No se volvió a ejecutar Lean.

**Control.** La edición de 459 páginas añade 25 ecuaciones, conserva la numeración de las 1316 etiquetas anteriores y tiene 2407 enlaces internos con destino válido. Las 26 notas y las fuentes conservan su texto y composición salvo los folios.

**Situación al término de H9.52.** Quedaban por reconstruir la separación de D18 y el argumento de períodos utilizado en el §0.54.

## H9.45–48 — Torsión anticiclotómica y operadores de Ribet, 12 de diciembre de 2026

**El carácter común de D20.** El [§0.48](tex/capitulos/00-pendientes-locales.tex), pp. 126–128, explica cómo acortar los módulos de Selmer y acotar el número de lugares antes de elegir la precisión. El [§0.49](tex/capitulos/00-torsion-simultanea.tex), pp. 129–131, pasa de una elección por fila a un carácter cuyas primeras potencias sirven para todas las estimaciones.

**El denominador de D20.** El [§0.50](tex/capitulos/00-ribet.tex), pp. 132–135, utiliza la longitud de los cociclos normalizados para acotar la valoración de un coeficiente. El [§0.51](tex/capitulos/00-operador-ribet.tex), pp. 136–138, lo convierte en un valor propio de Hecke y explica los tres factores del orden del grupo en la proyección de (0.177).

**Alcance.** Se citan, entre otras entradas, el equilibrio de las filas, la detección por reciprocidad, la construcción de los primos de Taylor–Wiles, el cálculo de Fitting por bloques, las cotas cristalinas y los operadores locales. Se cotejaron las referencias con la revisión `72fead1` y se comprobaron identidades algebraicas en ejemplos finitos. No se volvió a ejecutar Lean.

**Control.** La edición de 447 páginas añade 22 ecuaciones, conserva la numeración de las 1290 etiquetas anteriores y tiene 2354 enlaces internos con destino válido. Las 26 notas y las fuentes conservan el texto y la composición salvo los folios.

**Situación al término de H9.48.** Tras desarrollar la torsión simultánea y los operadores de Ribet de D20, quedaban por reconstruir el jet y la forma de prueba de D19.

## H9.41–44 — Comparación de volúmenes y elección de los caracteres, 12 de diciembre de 2026

**D17 y D18.** El [§0.44](tex/capitulos/00-volumen-cadena.tex), pp. 114–115, identifica los operadores de Hecke comunes y calcula el escalar de (0.60). El [§0.45](tex/capitulos/00-comparacion.tex), pp. 116–117, construye las formas de comparación y obtiene la sobreyección a partir del lema de separación.

**D19 y D20.** El [§0.46](tex/capitulos/00-determinantes.tex), pp. 118–121, explica las dos cotas del determinante y el término negativo de la altura de Hecke. El [§0.47](tex/capitulos/00-familia.tex), pp. 122–125, reúne los sistemas que deben controlarse antes de elegir un carácter para cada identificación. Sus primeras potencias sirven a la vez para las dos estimaciones de altura.

**Control.** La edición de 434 páginas añade 17 ecuaciones, conserva la numeración de las 1269 etiquetas anteriores y tiene 2297 enlaces internos con destino válido. Se cotejaron las 38 referencias del inventario en la revisión `72fead1`. Las 26 notas y las fuentes conservan el texto y la composición salvo los folios. Se comprobaron identidades algebraicas en ejemplos finitos. No se volvió a ejecutar Lean.

**Situación al término de H9.44.** Se completaron las veinte tareas directas. Quedaban por desarrollar la torsión simultánea y los operadores de Ribet de D20.

## H9.38–40 — Filas auxiliares, emparejamiento e inyectividad, 11 de diciembre de 2026

**D14.** El [§0.41](tex/capitulos/00-filas-auxiliares.tex), pp. 103–106, construye generadores que permiten completar la base del §0.23. La normalización común preserva la generación. El coste de variar el carácter procede de los intercambios de los dos caminos del período.

**D15.** El [§0.42](tex/capitulos/00-emparejamiento.tex), pp. 107–108, explica por qué se eligen dos inmersiones y cómo se eliminan los denominadores de los estabilizadores. El nivel de llegada permite un subgrupo parabólico en los lugares auxiliares.

**D16.** El [§0.43](tex/capitulos/00-inyectividad.tex), pp. 109–113, establece las dos inyectividades a partir de las entradas citadas. El descenso por el triángulo vale también para la segunda cuadrícula de D14. La transferencia de trazas da la dimensión común en (0.159). Su aplicación con j = m justifica la comparación de D13 en la p. 97.

**Control.** La edición de 422 páginas añade 18 ecuaciones, conserva la numeración de las 1248 etiquetas anteriores y tiene 2242 enlaces internos con destino válido. Se cotejaron las 38 referencias del inventario en la revisión `72fead1`. Las 26 notas y las fuentes conservan el texto y la composición salvo los folios. Se hicieron comprobaciones algebraicas en ejemplos finitos, sin nueva ejecución de Lean.

**Situación al término de H9.40.** Quedaban cuatro tareas directas, D17–D20.

## H9.35–37 — Proyección, coordenadas y momentos, 11 de diciembre de 2026

**D11.** El [§0.38](tex/capitulos/00-proyeccion.tex), pp. 92–93, explica cómo conservar la integridad al proyectar sobre las filas. Para el carácter trivial, el paso de la cota puntual a la suma sobre las clases añade a lo sumo x⁹⁹ al exponente.

**D12.** El [§0.39](tex/capitulos/00-coordenadas.tex), pp. 94–95, transporta la dimensión de la preimagen de las coordenadas de Weyl a las de Bessel. La acción unitaria se comprueba en el espacio de formas. Al ramificar se aplica la cota del núcleo del §0.34.

**D13.** El [§0.40](tex/capitulos/00-momentos.tex), pp. 96–102, deduce la existencia de una traslación por un promedio. Antes de ramificar, el error es 19C/(2b⁴). La p. 102 separa el coste del defecto de Gram, los dos descartes de tipos y el segundo momento. La comparación de dimensiones de la p. 97 usa parte de D16 a través de la transferencia de trazas. La p. 60 identifica las demás entradas que se citan.

**Control.** El PDF de 411 páginas añade veinte ecuaciones y conserva la numeración de las 1225 etiquetas anteriores. Los 2194 enlaces internos tienen destino válido. Las 26 notas y las fuentes conservan el texto y la composición salvo los folios. Se cotejaron los pasajes de la revisión `72fead1` y se comprobaron identidades en ejemplos finitos. No hubo una nueva ejecución de Lean.

**Situación al término de H9.37.** Quedaban siete tareas, a partir de la construcción de las filas auxiliares.

## H9.31–34 — Columnas, cadenas y cotas locales, 11 de diciembre de 2026

**D07.** El [§0.34](tex/capitulos/00-generadores.tex), pp. 76–79, construye generadores integrales con una misma cota para todos los conjugados. La reserva de un factor 4 por cada lugar sobre el generador del nivel permite tomar las diferencias centrales. El argumento por órbitas da también la cota del núcleo que usa el §0.22.

**D08.** El [§0.35](tex/capitulos/00-cadenas.tex), pp. 80–83, compara las dos cadenas por emparejamiento. Las multiplicidades de los cortes permiten elegir un escalar independiente del carácter. El dato bueno puede variar con este último y sirve para todas las columnas ramificadas.

**D09.** El [§0.36](tex/capitulos/00-infinito.tex), pp. 84–86, recupera los factoriales a partir de las longitudes de las filas y el término negativo del nivel al restringir. Para la norma se usa el carácter trivial.

**D10.** El [§0.37](tex/capitulos/00-divisibilidad.tex), pp. 87–91, construye el módulo de divisibilidad. Se trata por separado el primo de nivel. En los primos pequeños se explica por qué se marcan ciertos lugares y por qué conviene ampliar la imagen del operador. El [§0.21](tex/capitulos/00-formas-cortas.tex) precisa cuándo se exige que las primeras m potencias del carácter conserven el soporte.

**Control.** La edición de 400 páginas añade 25 ecuaciones. Conserva la numeración de las 1196 etiquetas anteriores y los 2136 enlaces internos tienen destino válido. Las 26 notas y las fuentes coinciden con la edición anterior salvo los folios. Se comprobaron las 38 referencias del inventario en la revisión `72fead1`. Se mantienen las entradas especializadas que enumera la p. 60. El cotejo fue textual, sin nueva ejecución de Lean.

**Situación al término de H9.34.** Quedaban diez tareas, a partir de la proyección sobre las filas.

## H9.28–30 — Primos auxiliares, datos y torre ciclotómica, 11 de diciembre de 2026

**D04.** El [§0.31](tex/capitulos/00-primos-ventanas.tex), pp. 69–70, obtiene un disco común a los caracteres de módulos que son potencias de una base fija. La cota local se prueba por sumación parcial. El principio del máximo garantiza un primo en cada ventana admisible. Su aplicación en el §0.32 proporciona dos primos distintos cuyo producto es una norma y conserva todas las ventanas para elegir el nivel.

**D05.** El [§0.32](tex/capitulos/00-datos.tex), pp. 71–73, construye los datos para cada escala inicial suficientemente grande. Una esfera de Behrend excluye las relaciones de tres términos no triviales. La cuenta de lugares gruesos da H ≥ T/B antes de variar la segunda escala.

**D06.** El [§0.33](tex/capitulos/00-torre.tex), pp. 74–75, identifica los lugares infinitos y cuenta sus fibras. Una base entera del cuerpo compuesto, la diferente y la derivada del polinomio ciclotómico dan las dos cotas del discriminante raíz para todos los datos admisibles.

**Control.** El PDF de 384 páginas incorpora 17 ecuaciones y conserva la numeración de las 1176 etiquetas anteriores. Los 2071 enlaces internos tienen destino válido. El texto de las 26 notas y las fuentes se mantiene al desplazarlo siete páginas. Se cotejó la revisión 72fead1 sin volver a ejecutar Lean. Los argumentos en español incluyen pruebas alternativas y usan los resultados clásicos indicados en el inventario.

**Situación al término de H9.30.** Quedaban catorce tareas del [§0.27](tex/capitulos/00-inventario.tex). Comenzar por D07, la generación mediante columnas ramificadas cortas. A continuación, D08 y las estimaciones locales D09–D10.

## H9.25–27 — Transformada, lema de Landau y torcidos, 11 de diciembre de 2026

**D01.** El [§0.28](tex/capitulos/00-transformada.tex), pp. 62–63, demuestra la fórmula de la transformada para M y 1. Explica por qué se resta una sola unidad en la media de las derivadas logarítmicas y cómo se cancelan el polo doble y el simple.

**D02.** El [§0.29](tex/capitulos/00-landau.tex), pp. 63–64, desarrolla el lema de Landau para una cota unilateral eventual. El signo excluye el polo real en la abscisa de convergencia y la positividad permite atravesarla mediante Taylor.

**D03.** El [§0.30](tex/capitulos/00-torcidos.tex), pp. 65–68, desarrolla la estimación de densidad y la selección del primo común a todos los caracteres hasta la altura fijada. La cota de la suma sobre primos del §0.17 sigue dependiendo de la comparación aritmética.

**Control.** PDF de 377 páginas, 13 ecuaciones nuevas y 2034 enlaces internos con destino válido. Se conserva la numeración de las 1160 etiquetas previas. Las notas y las fuentes avanzan siete páginas sin cambio de contenido. Se cotejaron las fuentes de la revisión 72fead1 sin volver a ejecutar Lean.

**Situación al término de H9.27.** Quedaban 17 grupos de exposición en el [§0.27](tex/capitulos/00-inventario.tex). D04 exige ventanas logarítmicas para módulos crecientes. La divergencia en una clase fija de D03 resulta insuficiente para ello. Seguir con D05 y estudiar D06 en paralelo.

## H9.21–24 — Cota inferior, revisión del argumento e inventario, 11 de diciembre de 2026

**H9.21.** El [§0.23](tex/capitulos/00-altura-base.tex), pp. 48–50, reconstruye `Data.heightLe_volume_rows`. El cambio de base desaparece del cociente de determinantes. El emparejamiento mixto controla los conjugados. Las dos inmersiones locales comparten el carácter y explican el coste 2δ. Completar la base cuesta a lo sumo Db.

**H9.22.** El [§0.24](tex/capitulos/00-razon-volumen.tex), pp. 51–53, reconstruye `Data.heightLe_volume_ratio_sq`. El determinante en la imagen de cada levantamiento permite comparar los volúmenes. El producto de los m pasos y su normalización da la cota 2D(2L−h_pr) para el inverso del cuadrado.

**H9.23.** El [§0.25](tex/capitulos/00-formas-largas.tex), pp. 54–56, desarrolla `HeightLe.nonneg` y `Data.integral_forms_long`. Se construye el testigo de la unidad y se prueba su algebraicidad antes de aplicar la fórmula del producto a su norma racional. Así se obtiene D(h_pr−3L) ≤ V+2δ.

**H9.24.** El [§0.26](tex/capitulos/00-cierre.tex), pp. 57–58, prueba la estimación preliminar del resto y reúne las implicaciones hasta la no anulación y los enunciados de ceros. Se verificó dónde se necesita H ≥ T/B, la excepción del polo y la diferencia entre el carácter conjugado y el original. La portada orienta la lectura. El cotejo textual corresponde a la revisión `72fead1`. Se conserva el alcance de H9.12, sin una nueva ejecución de Lean.

**Inventario posterior.** El [§0.27](tex/capitulos/00-inventario.tex), pp. 59–61, distingue 20 grupos de resultados especializados y enlaza 38 declaraciones. D01–D06 conciernen al análisis y los datos, D07–D13 a las columnas y D14–D20 a los levantamientos. Se cuentan tareas expositivas de extensión desigual. La cadena principal queda reconstruida bajo esas entradas y los resultados clásicos citados.

El PDF de 370 páginas conserva la numeración de las 1138 etiquetas y añade 22. Los 1994 enlaces internos tienen destino válido. Se compararon las 26 notas y las fuentes, que avanzan catorce páginas sin cambios de texto salvo los folios. Las pequeñas variaciones tipográficas horizontales son menores de 0,12 puntos.

**Objetivo de H9.24 cumplido en H9.25–27.** Desarrollar [D01, `isPolar_primeError`](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/PrimeError.lean#L69). Tratar los módulos M y 1, la singularidad removible en 1 y el signo de los residuos. Después, D02 y D03.

## H9.19 y H9.20 — Formas cortas y elección de las traslaciones, 11 de diciembre de 2026

El [§0.21](tex/capitulos/00-formas-cortas.tex), pp. 42–45, reconstruye [`Data.short_forms`](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/ShortAndEnough.lean#L134-L168). Un mismo racional controla la norma sobre un conjunto generador y el índice para familias de columnas ramificadas integrales. Se acotan las pérdidas de las clases ±1 módulo m y del primo de nivel. La generación, la identidad entre cadenas, las estimaciones locales y las propiedades de la proyección se citan.

El [§0.22](tex/capitulos/00-suficiencia.tex), pp. 46–47, reconstruye [`Data.enough_forms`](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/ShortAndEnough.lean#L170-L178). A partir de la estimación de momentos y del control de los núcleos centrales se deduce D > 0. El descenso de una función logarítmica limita el número de traslaciones y deja a lo sumo 4D/b² dimensiones por cubrir. La misma familia satisface (0.30) y (0.31). Queda reconstruida la cota superior del §0.19 con las entradas indicadas.

El PDF tiene 356 páginas. Las 1126 etiquetas de H9.18 conservan su numeración y se añaden doce. Se comprobaron 1936 enlaces internos. Las 26 notas y las fuentes avanzan seis páginas sin cambios salvo los folios. Cotejo textual en la revisión de H9.12, sin nueva ejecución de Lean.

**Objetivo de H9.20 cumplido en H9.21.** Reconstruir [`Data.heightLe_volume_rows`](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/LongForms.lean#L36-L58). Explicar cómo completar la base, extender las matrices locales y obtener V + 2δ + Db. Separar la contribución de las filas auxiliares y la del determinante.

## H9.18 — La altura por fila y la elección del primo de nivel, 11 de diciembre de 2026

El [§0.20](tex/capitulos/00-altura-fila.tex), pp. 39–41, reconstruye [`Data.heightPerRow_le`](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/ShortAndEnough.lean#L44-L70). La definición da −mℛ al separar el término principal de cada suma. Se cancela ℓ_d en J(A)−Q y se demuestra la cota de Stirling por concavidad. Se comprueba que la ventana del nivel está disponible y se conserva explícito el error η = log N − λ. El extremo inferior basta para obtener (0.35). Se reciben la propiedad de existencia de primos de los datos admisibles y la cota del discriminante raíz. La cota de norma de Weyl se cita para indicar el paso siguiente. Cotejo textual de la revisión de H9.12, sin nueva ejecución de Lean.

El PDF tiene 350 páginas. Las 1118 etiquetas anteriores conservan su numeración y se añaden ocho. Se comprobaron 1909 enlaces internos. Las 26 notas y las fuentes avanzan tres páginas sin cambios en el cuerpo salvo los folios.

**Objetivo de H9.18 cumplido en H9.19.** Reconstruir [`Data.short_forms`](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/ShortAndEnough.lean#L134-L168). Explicar el factor racional común, el redondeo de los exponentes locales, la cancelación de las ganancias en la cota de norma y el control simultáneo del índice. Distinguir los resultados locales y la generación de las columnas que se toman como entradas.

## H9.17 — El covolumen y la cancelación de la altura principal, 11 de diciembre de 2026

El [§0.19](tex/capitulos/00-covolumen.tex), pp. 36–38, reconstruye [`star_inequality`](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Main.lean#L117-L145). Se obtiene la familia de la cota superior a partir de `short_forms` y `enough_forms`. La cota inferior se deduce de dos estimaciones de altura y de la fórmula del producto, con caracteres auxiliares cuya existencia se toma como entrada. Se explica el factor 2 del índice y se controla la diferencia entre n y D sin suponer positivo el exponente h. La estimación preliminar del resto se cita. El cálculo final da (⋆) para todo dato admisible. Se cotejaron los textos de H9.12 sin volver a ejecutar Lean.

El PDF tiene 347 páginas. Las 1111 etiquetas anteriores conservan su numeración y se añaden siete. Se comprobaron 1893 enlaces internos. Las 26 notas y las fuentes avanzan tres páginas sin cambio de composición salvo los folios.

**Objetivo de H9.17 cumplido en H9.18.** Reconstruir [`heightPerRow_le`](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/ShortAndEnough.lean#L43-L70). Explicar el origen de −mℛ en la altura por fila, la estimación de Stirling y la elección del primo de nivel que permite cancelar el exceso. Distinguir la cota de altura por fila de la cota de norma en `short_forms`.

## H9.16 — Dos escalas para una cota unilateral, 11 de diciembre de 2026

El [§0.18](tex/capitulos/00-dos-escalas.tex), pp. 32–35, reconstruye [`eventually_primeError_le_rpow`](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Main.lean#L147-L167). Para cada x grande se fija el cociente T/H antes de elegir la segunda escala. Se demuestra el lema de la ventana por momentos, se cuentan las fibras y se deduce la identidad del resto. El factor 1/m da la raíz cuadrada. La absorción de (0.28) da (0.19) con M, d y ε fijos. Se utilizan la existencia de datos admisibles, las propiedades analíticas de los errores y la desigualdad (⋆) como resultados previos. Cotejo textual sobre la revisión de H9.12, sin nueva ejecución de Lean.

El PDF tiene 344 páginas. Las 1102 etiquetas anteriores conservan su numeración y se añaden nueve. Se comprobaron 1883 enlaces internos. Las 26 notas y las fuentes avanzan cuatro páginas sin cambio de composición salvo los folios.

**Objetivo de H9.16 cumplido en H9.17.** Reconstruir [`star_inequality`](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Main.lean#L117-L145). Comparar las cotas del covolumen, justificar el coste de las dimensiones que faltan y del índice, cancelar la altura principal y acotar los términos restantes. Separar lo que aportan `exists_family_covolumeSq_le` e `integral_forms_long`.

## H9.15 — De un supuesto cero a una cota sobre sumas de primos, 11 de diciembre de 2026

El [§0.17](tex/capitulos/00-reduccion-grh.tex), pp. 29–31, reconstruye la reducción de [`New.grh`](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Main.lean#L169-L190). Se justifica la elección de ε, el paso al módulo 18480q, la conservación del cero en `entireL` y la construcción de `Parameters`. La cota (0.19) se toma como entrada para cada primo auxiliar, con umbral propio. La comparación en módulo 1 explica el signo de los términos torcidos. La contradicción usa la selección del primo, la descripción de los residuos y el lema de Landau, citados con sus hipótesis. El cotejo fue textual sobre la revisión formal de H9.12. No se volvió a ejecutar Lean.

El PDF tiene 340 páginas. Las 1096 etiquetas anteriores conservan sus números y se añaden seis. Se verificaron 1872 destinos de enlaces internos. Las 26 notas y las fuentes avanzan tres páginas sin cambios en la composición del cuerpo.

**Objetivo de H9.15 cumplido en H9.16.** Reconstruir [`eventually_primeError_le_rpow`](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Main.lean#L147-L167). Explicar la elección de la segunda escala en la ventana logarítmica, la identidad de los dos errores, la aplicación de `star_inequality` y la absorción que da (0.19). Distinguir los resultados recibidos de la deducción final.

## H9.14 — La hipótesis de Riemann sin presuponer la franja, 11 de diciembre de 2026

El §0.4, pp. 17–18, reconstruye [`New.zeta_zeros_on_line`](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Main.lean#L198-L204). De la no anulación a la derecha de la recta crítica para el módulo 1 se deducen las dos desigualdades para la parte real del cero. Se calcula el valor en cero, se explica el caso de −2 y se distingue la convención de Mathlib en los polos de gamma de la identidad meromorfa. La prueba toma como hipótesis la especialización de `New.grh`. Se cotejaron los textos de H9.12 sin volver a ejecutar Lean.

La edición tiene 337 páginas. Las 1096 etiquetas conservan su numeración y los 1861 enlaces internos tienen destino válido. Las antiguas pp. 18–336 pasan a las pp. 19–337 sin cambios de composición salvo los folios. El desarrollo de H9.13 pasa a la p. 21.

**Objetivo de H9.14 cumplido en H9.15.** Reconstruir el comienzo de `New.grh`. Partir de un presunto cero a la derecha de la recta crítica, justificar la elección de ε, el cambio al módulo 18480q y el paso de la función L a `entireL`. Identificar con precisión la cota unilateral que se necesita después.

## H9.13 — La simetría de los ceros, 11 de diciembre de 2026

El §0.7, p. 20, desarrolla [`New.zeros_on_line`](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Main.lean#L192-L196). La ecuación funcional cambia el carácter y el signo de la altura. La conjugación permite volver a la altura inicial y al carácter de partida. El ejemplo de conductor 5 y módulo 15 muestra qué sucede con el factor de Euler en 3. El argumento toma la no anulación en el semiplano como hipótesis. El cotejo se hizo sobre la revisión de H9.12, sin volver a ejecutar Lean.

El PDF conserva 336 páginas y la numeración de las 1096 etiquetas. Cambiaron el índice de la p. 2 y las pp. 20–24. La guía y las 26 notas conservan su composición.

**Objetivo de H9.13 cumplido en H9.14.** Desarrollar `New.zeta_zeros_on_line` en el §0.4. Explicar por qué la especialización al módulo 1 resuelve la franja abierta y qué hace falta para tratar el enunciado sin hipótesis de franja. Separar el valor en cero, los enteros negativos pares y el polo.

## H9.12 — Cierre de la verificación formal, 11 de diciembre de 2026

La [edición compacta de `lsernau/grh-lean`](https://github.com/lsernau/grh-lean/tree/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact), en la revisión `72fead102f663d5c7a407964a13dc0cf9d977207`, compiló y pasó una reproducción independiente con `leanchecker` en Ubuntu 24.04 sobre WSL 2 (Linux x86-64). Lake reutilizó los 79 módulos del corte H9-AX y compiló los 715 restantes. Entre el manifiesto, el recibo y el registro de reproducción coincidieron los 794 módulos propios. La auditoría de las cinco exportaciones de `Main` registró, en cada caso, solo `propext`, `Classical.choice` y `Quot.sound`. Se cotejaron los registros de `H9-12-evidencia.tar.gz` con el recibo `H9-12-verification.json`. Las revisiones y las huellas de la evidencia constan en `REGISTRO.json`.

La introducción añade una observación después de la proposición 0.7. Distingue la no anulación en el semiplano derecho y su excepción puntual de la localización de ceros en la franja abierta. Precisa la relación entre el enunciado para todos los caracteres y la formulación para primitivos de (0.10). Se conservan (0.5) y (0.10). Esta reproducción formal es posterior a los cotejos de la Nota 26 y no modifica su registro histórico. Verifica la interfaz de la edición compacta fijada, no las reconstrucciones del cuaderno ni otras revisiones del código.

Punto de reanudación de H9.12, desarrollado en H9.13. Estudiar cómo `New.zeros_on_line` aplica la ecuación funcional al carácter conjugado y cómo el paso por el carácter primitivo preserva los ceros dentro de la franja.

## Nota 26 preparada, 24 de noviembre de 2026

La publicación de la Nota 25 quedó confirmada en `e9251948cf0e4fb8bd1e87654afecddaaf849d3a`, con PDF de 320 páginas y SHA-256 `0af324b4216daff844da03401039064865e9216f14e27a29689679cb70baf807`. Se verificaron los 39 archivos de esa base. Esta entrega incorpora la **Nota 26, «Levantamientos locales, filas y control uniforme»**, con 18 apartados, 13 resultados demostrados, 33 ecuaciones numeradas y seis ejercicios resueltos.

La nota construye levantamientos exactos y una presentación del defecto de fila que conserva bordes integrales y torsión. Calcula los invariantes por Smith y el núcleo del paso de coeficientes finitos a divisibles. Demuestra una cota de restricción a una base aritmética de grado controlado sin presuponer finitud de los invariantes. Aplica la cota ciclotómica previa al supremo de columnas negativas y escribe los certificados necesarios para un presupuesto uniforme.

- PDF integrado: **336 páginas**; Nota 26, **pp. 316–330**. Compilación sin advertencias, referencias pendientes ni cajas desbordadas.
- Las **1026 etiquetas anteriores** conservan sus números y avanzan una página al crecer el índice. Se añaden **70**, para un total de **1096**.
- Comparación RGB a 96 ppp: **303 cuerpos de página y cabeceras** coinciden con la edición 25 publicada, excluidos los folios. Se verificaron todos los folios por separado. Se inspeccionaron visualmente las **33 páginas nuevas o modificadas** mediante las hojas de contacto registradas. Esta comparación no equivale a releer todo el libro.
- SHA-256 del PDF: `67f0bcd58e3e3b48bf14c890ee659142c8a60a156d105f75de941aab1c472045`. La copia de lectura coincide con el resultado compilado y revisado.
- Cotejo de **23 archivos Lean únicos**: 15 completos, siete selectivos y uno de cabecera/inventario, con 4206 líneas registradas. **No se ejecutó Lean ni se auditó la clausura transitiva.** Se releyeron las pp. 62–64 del ejemplar A93 fijado; no se hizo una nueva revisión de B76.
- Situación al preparar el paquete: **Nota 26 preparada para publicación**, sobre la base publicada de 25 notas. El publicador comprueba la base y los nueve archivos antes de trabajar en una copia aislada. La incorporación del Markdown al cuaderno externo es manual.

### Punto de reanudación

Realizar los certificados en la familia theta variable: ventanas y bases locales compatibles, retículo matricial y condiciones de periodos de las filas, y menores uniformes para el bloque automorfo. Controlar separadores, generadores, grados y pérdidas auxiliares antes de variar la torre. La cota de capa fija $C_K=111$ conserva sus hipótesis. No se certifica GRH.

Los apartados siguientes conservan el estado histórico de preparación de cada entrega. La publicación de la Nota 25 se confirma arriba; su entrada anterior describe el momento previo a esa publicación.

## Nota 25 preparada, 24 de noviembre de 2026

Base publicada verificada: `6fdbf39a2a106b32fa33f6745944d979bbcce711`. La edición de 24 notas y su PDF coinciden con los 38 blobs del repositorio recuperado. Se incorpora la **Nota 25, «Comparación integral theta y filtración del defecto aritmético»**, con 22 apartados, 15 resultados demostrados, 45 ecuaciones numeradas y seis ejercicios resueltos.

La nota construye el defecto de proyección y su filtración; compara los ideales de parejas con el ideal que separa un sistema de Hecke; reconstruye la compresión simultánea y el descenso de determinantes; precisa el módulo de columnas, el coste de los cobordes y las condiciones locales. Se distinguen las multiplicidades de Hecke, un bloque por torcido negativo y los errores locales. La normalización cancela el índice de ramificación bajo la comparación de coeficientes indicada; el factor dos se reserva para la fórmula de pendientes.

- PDF integrado: **320 páginas**; Nota 25, **pp. 298–314**. Compilación sin advertencias, referencias pendientes ni cajas desbordadas.
- Las **958 etiquetas anteriores** conservan número y página; 68 nuevas, 1026 en total. Dentro de las pp. 1–297, **295 páginas** conservan todos los píxeles RGB a 96 ppp; cambian solo las pp. 12 y 25.
- Inspección visual de las **25 páginas** nuevas o modificadas: 12, 25 y 298–320, mediante 13 láminas a 96 ppp. Las 17 páginas de la nueva nota quedaron cubiertas. La comparación de píxeles traslada el alcance de la revisión anterior; no equivale a releer matemáticamente todo el libro.
- SHA-256 del PDF integrado: `0af324b4216daff844da03401039064865e9216f14e27a29689679cb70baf807`. La copia de lectura coincide con el resultado compilado revisado.
- Cotejo de A93 y 37 archivos Lean: 27 completos y diez selectivos. Se registra por separado la recepción de otros 27. **No se ejecutó Lean ni se auditó su clausura transitiva.**
- Esta entrega está preparada localmente. La **publicación de la Nota 25 no se ha realizado**; la edición remota verificada sigue siendo la de 24 notas. El paquete de integración valida la base y sus archivos antes de preparar un árbol de trabajo separado. La incorporación del Markdown al cuaderno externo es manual.

### Punto de reanudación

Construir los proveedores locales uniformes: levantamientos del módulo de columnas, comparación `TieRow`, núcleos de invariantes y transporte a bases variables. Conservar explícitos los errores y fijar las constantes antes de variar primos auxiliares, altura de torre y ventana. La cota de capa fija con $C_K=111$ permanece bajo sus entradas y no sustituye estas comparaciones.

## Edición consolidada, 24 de noviembre de 2026

Base: `8e763183f77f37aec6179ca1b50c59fef385fdee`. Se integran las ocho notas revisadas 17–24. Las Notas 17–24 desarrollan la realización de ciclos, el conteo de clases y unidades, el transporte a Selmer, las evaluaciones finitas, el rango homológico impar, Hecke, alturas y estabilidad integral. Se conserva la deducción $C_K=111$ bajo las entradas clásicas y matemáticas explicitadas. La auditoría es localizada: no se ha ejecutado Lean ni comprobado su clausura transitiva; no se certifica GRH. Persisten las tareas de comparación integral theta y uniformidad de generadores y torres variables.

- Compilación completa: 303 páginas A4; sin referencias pendientes ni advertencias de composición.
- Se conservan las 618 etiquetas anteriores con sus números; se incorporan 340. Las páginas de las etiquetas anteriores avanzan cuatro unidades.
- Comparación de cuerpos y cabeceras a 96 ppp, sin folios: 53 páginas coinciden con el bloque revisado, 96 con la recompilación de la base en el mismo entorno. Las 154 restantes y las 96 páginas de la base recompilada se inspeccionaron mediante hojas de contacto (250 páginas de la edición integrada). Las 53 páginas idénticas al bloque revisado conservan la inspección anterior por igualdad de píxeles. No se afirma identidad de píxeles con la edición publicada anterior ni inspección a tamaño real de cada página. Los 303 folios (portada sin folio) y destinos internos se comprobaron por separado.
- SHA-256 del PDF integrado: `cb598ea2334175e5837131c1c154b2dddd681c9417f6e5a522120c54476a6a3a`.
- Se conservan los originales y las huellas de auditoría. No se ejecutó Lean. La incorporación a la bóveda no es automática.

| Nota | Páginas | Contenido |
| --- | --- | --- |
| 17 | 199–210 | Rango homológico filtrado, estabilidad integral y realización de ciclos |
| 18 | 211–220 | Grupos de clases, unidades y cancelación de la altura |
| 19 | 221–231 | Transporte hacia Selmer, condiciones locales y extensión auxiliar |
| 20 | 232–243 | Cohomología de grupos finitos y evaluaciones normalizadas |
| 21 | 244–253 | Detectores reales de homología impar y separación por pesos |
| 22 | 254–267 | Sobreyectividad de formas invariantes y operadores de Hecke |
| 23 | 268–284 | Alturas, particiones de la unidad y reducción aritmética |
| 24 | 285–297 | Estabilidad homológica integral sobre dominios de Dedekind |

### Siguiente desarrollo registrado tras la edición de 24 notas

Comparación integral theta y control de sus graduados, núcleos y errores; uniformidad en bases variables y cotas de torre. La conclusión de la capa fija conserva las entradas clásicas y el alcance de la auditoría.

## Historial hasta la Nota 16

23 de noviembre de 2026.

## Desarrollo matemático alcanzado

El manuscrito contiene una introducción y una guía en la sección 0, seguidas de dieciséis notas de estudio revisadas. La introducción, `tex/capitulos/00-introduccion.tex`, tiene 12 subsecciones y seis ejercicios con sus soluciones. Prepara el recorrido desde primos, zeta y caracteres de Dirichlet hasta Mellin y polos; presenta también retículos, índices, valoraciones, grado y pendiente, cuerpos de números, inercia y Frobenius.

Se incluyen pruebas breves de la infinitud de los primos, el producto de Euler y su no anulación en $\Re s>1$, la continuación de zeta a $\Re s>0$, la reducción de GRH al lado derecho de la franja, la extracción de clases por caracteres y el paso de ceros a polos. La continuación global, las ecuaciones funcionales y los teoremas clásicos sobre distribución de primos se identifican como resultados citados. La entrada a pendientes explicita el factor de normalización de A/B, desarrollado ahora en la Nota 5.

Las Notas 1–4 desarrollan la transformada de Mellin y sus correcciones, el ejemplo de proyección racional y el lema local de denominadores, el criterio unilateral de ventanas y el núcleo finito de la identidad de caracteres.

La Nota 4 demuestra la extensión y la ortogonalidad de caracteres de grupos abelianos finitos, incorpora el promedio sobre inercia y obtiene la identidad exacta entre la suma aritmética menos su término principal y la combinación de sumas corregidas. Se comprueban el conjugado, el factor $2/|I_p|$ y el signo $+a\ell_\kappa$. Un ejemplo en $C_2\times C_3$ muestra el efecto de tres posibles subgrupos de inercia.

La selección finita conserva $4o$ caracteres: los $o$ de la familia retenida y $3o$ auxiliares. Se demuestra el factor $b\delta_2/2$, el origen de $1/(3o+1)$ y una desigualdad que conserva explícitamente el error de coeficientes y las contribuciones auxiliares. Se exige que los factores extraídos de los promedios sean independientes de las variables promediadas.

La interpretación de los coeficientes como caracteres primitivos utiliza la entrada aritmética clásica indicada. La construcción del cuerpo y los conjuntos de selección, las estimaciones de pesos y argumentos, los caracteres auxiliares y la cota del exceso geométrico siguen por desarrollar. Haber probado la identidad y el criterio analítico no produce las ventanas aritméticas.

La **Nota 5, Marcos aproximados y pendientes medias**, tiene 13 subsecciones, cinco enunciados demostrados, 29 ecuaciones numeradas y tres ejercicios con soluciones. Prueba la cota de codimensión $(\eta+4\varepsilon+4\sqrt e)D$, la comparación de pendientes por mapas integrales, el traslado de cortes y la transferencia de la media. Explica las métricas auxiliares, las alturas globales, la saturación y el coste de índice con la normalización duplicada. La existencia y las propiedades clásicas de la filtración de Harder–Narasimhan se reciben como resultados citados.

La pérdida obtenida es $[4u\log(1+H_0/u)+(\eta+4\sqrt e)H_0]/(1-\delta)$, con el primer término igual a cero cuando $u=0$. Se demuestra mediante la proporción de pendientes bajas y la integral del déficit positivo; esta última puede ser mayor que el déficit de la media. Los ejemplos separan concentración y redundancia, y muestran por qué las normas individuales no dan por sí solas la estimación colectiva de la segunda traza. La Nota 7 desarrolla parte de las deducciones que producen sus hipótesis; la construcción especializada de todos los datos para la familia de periodos sigue pendiente.

La **Nota 6, Periodos y torres theta: divisibilidad y normas**, tiene 16 subsecciones, cinco enunciados demostrados, 34 ecuaciones numeradas y cuatro ejercicios con soluciones. Distingue las familias X, Y, W y V, las conjugaciones del periodo y las realizaciones racionales. Demuestra el lema de cociente con mínimo espectral, la ampliación integral por un ideal fraccionario, la cuenta exacta de pendiente e índice, Cauchy gaussiano y la estimación gamma entera.

El balance conserva el factor dos, el suelo de la suma completa de exponentes y la razón entre dimensión anterior al recorte y rango retenido. Las normalizaciones finitas comunes y las contribuciones de los primos auxiliares se cancelan antes de usar la transferencia de pendientes. La conclusión coincide con B, (4.10), como proposición condicionada a las cinco cotas de periodos y a las hipótesis del marco. La construcción especializada de esas entradas no se presenta como demostrada por estas deducciones.

La **Nota 7, Geometría, evaluaciones y control del marco**, tiene 15 subsecciones, siete enunciados con siete pruebas, 28 ecuaciones numeradas, cuatro ejercicios con soluciones y una tabla de entradas. Desarrolla el promedio por componentes, el descenso de pendientes por una cubierta y el recorte ortogonal con denominadores. Demuestra la absorción de errores exponenciales con exponentes fijados, el paso de interpolación a una cota de Gram y el control de las trazas y defectos colectivos a partir de correlaciones.

La nota conserva la normalización duplicada, distingue la pérdida de rango en las fuentes del recorte de filas y obtiene los parámetros $e=2e_0$ y $\eta=5\sigma+3\sqrt{\delta_0}$ bajo las hipótesis indicadas. El teorema especializado de interpolación se utiliza como entrada analítica; el lema de Gram tiene una prueba propia. La construcción geométrica de los modelos, la realización integral de la evaluación y los controles locales de jets no se declaran demostrados por estos pasos finitos.

La **Nota 8, Cohomología y denominadores**, tiene 17 subsecciones, diez enunciados con diez pruebas, 36 ecuaciones numeradas, cuatro ejercicios con soluciones y una tabla de seis casos. Estudia las longitudes de módulos, el coste de ideales de congruencia y proyectores, los cociclos que describen extensiones y los torcidos de Tate negativos. Conserva la corrección local y global de dualidad y distingue la finitud de cada longitud de la sumabilidad del presupuesto sobre todos los primos.

La selección finita separa los torcidos excepcionales y produce una ventana común. La segunda cota de torre compara Sha en la capa variable con $H^2$ en una capa fija de grado acotado; conserva el resto $R(\nu-j_0)_+$ y el $+1$ del transporte diádico. Las cotas profundas de cohomología, torsión y automorfía se enuncian con sus hipótesis. Estos pasos no cierran por sí solos todas las entradas aritméticas que producen las ventanas de $H_\psi$.

La **Nota 9, Elección de parámetros y ventanas comunes**, tiene 14 subsecciones, siete resultados con sus siete pruebas, 28 ecuaciones numeradas, cuatro ejercicios resueltos y dos tablas. Desarrolla el equilibrio entre $x/m$ y $m$, normaliza los cuatro términos del presupuesto y obtiene $H_\psi(x)\le x^{1/2+(C+4)\varepsilon}$ con sus umbrales explícitos. Distingue las contribuciones auxiliares, el error de argumento y el coste de los coeficientes aproximados.

La nota fija el exponente $C$ antes del margen $\varepsilon$, conserva una misma pareja de primos al transportar la ventana y explica la reducción del corte 401 al corte 400. El máximo finito de umbrales reúne las nueve entradas geométricas en una familia compatible. El enlace con el criterio unilateral está demostrado bajo la realización uniforme de esas entradas. El contraejemplo de ventanas disjuntas explica por qué no basta obtener intervalos favorables por separado.

La **Nota 10, Primos auxiliares y control uniforme**, tiene 16 subsecciones, once enunciados con sus once pruebas y cinco ejercicios resueltos. Desarrolla las congruencias, el segundo momento con su posible clase cuadrática excepcional, el lema maximal, las familias finitas y la selección sucesiva de la pareja. Conserva el término mixto de la clase excepcional y distingue la generalidad sobre secuencias acotadas que permite controlar la derivada.

El conductor del carácter primitivo identifica el primo nuevo y permite aplicar la exclusión por densidad de ceros. El paso a primitivas se realiza antes de la suma truncada; la igualdad con un carácter de módulo mayor se limita a las unidades cuando corresponde. La identidad $G=-S-yT$ mantiene el signo y la cola, con corte $X^{400}$. La representación integral de la suma con el polo sustraído trata también al carácter principal y da la cota delgada bajo una fórmula explícita uniforme.

El ensamblaje de la pareja y la cota delgada reciben expresamente las estimaciones profundas de progresiones, región y densidad de ceros, contornos y fórmula explícita. La nota demuestra cómo se usan juntas, con umbrales comunes, sin atribuirse la reconstrucción de esas entradas. Los cinco ejercicios comprueban congruencias, una proporción explícita, el coste de familias que crecen, la medida por fibras y las reservas de exponentes.

La **Nota 11, Representaciones de Galois y compatibilidad local**, contiene 18 subsecciones, once resultados con sus once demostraciones y cinco ejercicios resueltos. Explicita la polarización, los pesos con multiplicidad, las dos ramas de compatibilidad local y los testigos de realización. Demuestra la extracción positiva, la determinación por trazas, el transporte por sumandos, la finitud de prolongaciones en índice dos y el pegado cuadrático por clausuras de Zariski. Bajo las hipótesis literales de compatibilidad para todo par, amplía la conclusión eventual a todas las restricciones de la familia; esta deducción propia se distingue del enunciado de A93 y del código.

La nota conserva el cuerpo local exacto de la rama mansa, la monodromía cero separada de los polinomios de inercia, la misma representación antes de elegir el lugar y el giro final de pesos y Frobenius. El cotejo no obliga a corregir ecuaciones anteriores. Las comparaciones integrales de congruencias y Selmer siguen siendo un enlace adicional; una semisimplificación no conserva por sí sola una extensión.

La **Nota 12, Congruencias de Hecke, retículos y clases de Selmer**, contiene 14 apartados, nueve resultados demostrados —seis proposiciones y tres lemas—, una definición numerada, 21 ecuaciones y cinco ejercicios resueltos. Calcula exactamente el denominador de un proyector en un modelo integral, su álgebra de congruencias y las reducciones escindida y no escindida de dos retículos estables. El cálculo de cociclos funciona también para $\ell=2$.

La revisión demuestra que la clase residual no escindida del modelo se anula al pasar al módulo divisible con la acción levantada de los mismos caracteres. Por ello, el modelo no produce por sí solo una clase no nula del Selmer divisible. Se distinguen la condición finita de Bloch–Kato, la anulación local y la obstrucción Bockstein; se explicitan las acciones, las condiciones locales y el signo de los torcidos.

La comparación con Selmer se mantiene condicional: dado un mapa $f:\mathcal O/\mathfrak c\to S_{\mathcal L}$ con núcleo de longitud a lo sumo $\kappa$, se obtiene $n\le\kappa+\operatorname{length}_{\mathcal O}S_{\mathcal L}$. La cota del denominador exige además el mismo operador separador y la igualdad $v_\varpi(a)=n$. La Nota 13 desarrolla una construcción de rango dos con hipótesis explícitas y supervivencia de sus clases; la comparación aritmética general del defecto de Hecke y el control uniforme de sus datos permanecen pendientes.

La **Nota 13, De las congruencias a Selmer: construcción y condiciones locales**, ocupa las **pp. 151–159** y contiene **14 apartados, nueve resultados con sus nueve pruebas —tres lemas, cinco proposiciones y un teorema—, 24 ecuaciones numeradas (13.1)–(13.24) y cinco ejercicios con sus soluciones**. Desarrolla el paso de una congruencia de traza y determinante a un retículo de rango dos y una clase de anulador exacto, bajo irreducibilidad y separación de los caracteres residuales. El cambio de coeficientes conserva la clase cuando los invariantes de grado cero se anulan. El mapa local se hace explícito mediante vectores propios módulo una potencia de la uniformizante; la pérdida de longitud se mide por sus coordenadas.

El caso $\ell=37$, $k=32$ recibe la extensión residual globalmente no escindida y localmente escindida del **Teorema 1.3 de Ribet (1976), p. 152**. A partir de esa entrada, se desarrolla el cociclo con torcido $-31$, la elección de una coordenada sobre $\mathbf F_{37}$ y su paso inyectivo a un Selmer con coeficientes divisibles. La valoración de $B_{32}$ no determina por sí sola la longitud total ni la finitud del Selmer. La condición local se recibe del teorema clásico; no se atribuye automáticamente a cualquier retículo de una forma de peso 32 y nivel 1.

El desarrollo distingue esta construcción del mapa cuantitativo de la familia theta. Para éste permanecen abiertas la filtración del defecto integral, las multiplicidades, los núcleos y la cota cohomológica uniforme. La revisión matemática del TeX y el cotejo con su borrador Markdown están cerrados; este bloque no añade un manifiesto ni una ejecución de Lean.

La **Nota 14, Finitud y control uniforme de las longitudes cohomológicas**, ocupa las **pp. 160–170** y contiene **14 apartados, diez resultados con sus diez pruebas —siete proposiciones y tres lemas—, 22 ecuaciones numeradas, una tabla y cinco ejercicios con sus soluciones**. Recibe la finitud clásica de los grupos pares de teoría $K$ y su comparación cohomológica, y deduce la finitud y el soporte finito del presupuesto para cada cuerpo totalmente imaginario y corte fijos. Expresa exactamente la diferencia entre el presupuesto de teoría $K$ y el de Selmer mediante los invariantes locales y globales de grado cero, y acota esa corrección en grado y corte acotados, incluido el primo 2.

El desarrollo algebraico calcula longitudes por menores de una presentación, conserva la contribución de la torsión y prueba un criterio de uniformidad por compacidad con rango completo en todas las especializaciones. La igualdad de imágenes en una torre demuestra el crecimiento exacto con torsión sin dividir endomorfismos. La suma factorial de valoraciones mejora el coste de los torcidos ordinarios y conserva explícitamente los excepcionales y el término de altura. Los ejemplos de $\mathbf Q(i)$ y de módulos con torsión comprueban que las correcciones no se pueden omitir.

La finitud obtenida para datos fijos no estima uniformemente los tamaños de los grupos de teoría $K$ cuando varían los cuerpos y los cortes. El paso aritmético de las torres recibe las entradas de generación, unipotencia y descenso indicadas en C. La Nota 15 desarrolla ahora la deducción cuantitativa de `LemmaK` desde sus entradas explícitas. Permanecen por reconstruir esas entradas, la elección de un mismo número de generadores antes de los primos auxiliares y la comparación filtrada theta. La revisión matemática está cerrada dentro de este alcance; no se añadieron lecturas ni ejecución de Lean.

La **Nota 15, Cota cuantitativa de la capa fija: Bockstein, clases y torsión**, ocupa las **pp. 171–183** y contiene **17 apartados, catorce resultados con sus catorce pruebas —ocho lemas, cinco proposiciones y un teorema—, 32 ecuaciones numeradas, una tabla y cinco ejercicios con sus soluciones**. Prueba el prisma de conjugación, el levantamiento exacto de un ciclo reducido con Bockstein nulo y el conteo por rango y torsión ambiente, sin exigir generación finita de todo el grupo. Bajo el rango filtrado y la estabilidad integral recibidos, obtiene el número de valores por fibras y separa las contribuciones de las torsiones en grados $2e$ y $2e+1$.

La distribución integral aísla un peso y el interpolador tiene valoración exacta $2ec+2v_\ell(e!)$. Las familias de evaluación se eligen independientemente de las relaciones que se comparan, sobre cuerpos residuales que contienen las raíces requeridas. Chebotarev detecta las potencias globales mediante primos de grado absoluto uno; no se necesita acotar el menor primo detector. La comparación de clases y unidades conserva su entrada y su exponente grueso: mejorar el filtrado no mejora por sí solo el control de sus núcleos.

El factor $Q^{r_2}$ del conteo homológico se cancela exactamente con el de unidades en la comparación aritmética. La cota resultante es independiente de la altura $\nu$. Se reciben de forma separada el transporte cuantitativo a Selmer y la extensión auxiliar; no se identifica automáticamente $X_\nu$ con la torsión de Sha ni se presupone una restricción inyectiva para cualquier extensión. El cálculo de grado, discriminante, clases y corrección local deduce la forma de `LemmaK` con $C_K=\max(5C_T+9,29)+2$, donde $C_T\ge1$ es el exponente de la entrada de torsión.

Esta deducción no reconstruye el rango filtrado, la estabilidad integral, los ciclos aritméticos ni las comparaciones de clases y Selmer. La cota de torsión debe incluir todos los primos. El cotejo de Soulé (2003), pp. 778–779, delimita sus enunciados con primos excluidos; no los sustituye por una estimación integral completa. Los cinco ejercicios comprueban una obstrucción Bockstein, un grupo no finitamente generado que alcanza la cota, la pérdida exacta y la recibida, el coste de un núcleo y la necesidad de controlar los primos omitidos. No se añadieron lecturas ni ejecución de Lean.

La **Nota 16, Torsión integral, complejos y determinantes**, ocupa las **pp. 184–194** y contiene **15 apartados, doce resultados con sus doce pruebas —tres lemas, siete proposiciones y dos teoremas—, 23 ecuaciones numeradas, una tabla y cinco ejercicios resueltos**. Identifica la torsión homológica con la de un conúcleo y demuestra la cota de Gabber mediante saturación y determinantes. Las normas de las fronteras conservan las identificaciones de facetas; el número de celdas se acompaña siempre de una cota para sus coeficientes.

El descenso de índice finito admite acciones no triviales en la homología de la cubierta. Controla los coinvariantes por rango y torsión, utiliza la transferencia y la sucesión espectral clásicas, y trata por separado la columna cero: solo recibe imágenes finitas, por lo que el paso al término final no crea torsión adicional. Se prueba que el subgrupo de congruencia de nivel tres es sin torsión y tiene índice a lo sumo $3^{nN^2}$, incluso cuando el primo tres se ramifica.

El retracto de Ash y la existencia de bases acotadas de Bayer-Fluckiger–Emery–Houriet se reciben como resultados clásicos. Desde ellos se construye un conjunto finito de vectores mínimos mediante covolúmenes y empaquetamiento, se cuentan las celdas por ecuaciones independientes y las facetas antes de tomar cocientes, y se obtiene el complejo libre de $\Gamma(3)$. El descenso conserva todos los primos. La absorción da $C_T=20$ y permite $C_K=111$ en la Nota 15, bajo sus restantes entradas.

La revisión incluye un contraejemplo de orden cinco en $\operatorname{SL}_2(\mathcal O_{\mathbb Q(\sqrt5)})$ al umbral del Lema 9 de Soulé (2003), y prueba el umbral válido $p\le nN+1$. La nueva cota no usa aquel lema ni una comparación homológica con primos eliminados. Este diagnóstico se limita al enunciado examinado. La continuación se centra en el rango filtrado, la estabilidad integral, la construcción de ciclos y las comparaciones de clases, unidades y Selmer. No se incorpora un nuevo cotejo de declaraciones ni se ejecuta Lean.

El **§8.17** incorpora la **fuente C**, riemann-rev, *Twisted cokernels in a cyclotomic tower*, ejemplar de 22 páginas. Explica el conúcleo torcido con sus cuatro argumentos, los centros elegidos antes de variar torcido y capa y el crecimiento controlado por el número de generadores. Se admiten módulos con torsión; la presentación y el determinante proporcionan una cota superior. El descenso y la segunda cota conservan el $H^2$ de la capa fija. Las entradas 1 y 3 de C, los Inputs 2a/2b de su §8, la uniformidad de generadores en familias y la estimación `LemmaK` siguen identificados por separado. La Nota 9 añade una remisión al complemento y conserva la selección analítica de la misma pareja como entrada de su ensamblaje. La nueva remisión final de §8.17 señala la finitud para datos fijos obtenida en la Nota 14.

El nuevo **§0.16, «La versión larga A93: guía de cotejo»**, incorpora el ejemplar de 93 páginas de ULAM como ampliación separada de A55. Registra siete correspondencias de bloques y las precisiones sobre el promedio de extracción, el $H^2$ de la capa fija y la familia cuyos datos pueden variar con $x$. En los pasajes cotejados no se identificó una ecuación de las Notas 8 o 9 que necesite corrección. Se conserva su contenido matemático; A93 aporta desarrollos expositivos y localizadores para continuar las entradas pendientes.

## Cotejo con A, A93, B, C y Lean

La introducción incorpora bibliografía fundacional de la DLMF, Sutherland, Kedlaya, Vaughan y Milne. La Nota 5 añade Grayson y Bost para la filtración aritmética, el grado y las desigualdades de pendientes. La Nota 6 incorpora Gan y Gan–Qiu–Takeda como referencias de las convenciones theta y las fórmulas de producto interno. La Nota 7 añade Moriwaki para volumen aritmético y Demailly para el método de extensión holomorfa; la constante 280 y los pesos concretos de interpolación proceden de A. La Nota 8 añade Stacks para la aditividad de longitudes, Milne para Poitou–Tate con coeficientes finitos y Ferrero–Washington para la anulación de $\mu$ en el caso abeliano. Los localizadores están en `tex/referencias.tex` y [fuentes/README.md](fuentes/README.md). Sus resultados clásicos se distinguen de los pasos de la propuesta estudiados en las notas.

La Nota 4 sigue A, §4, proposiciones 4.2–4.3, pp. 12–17, y B, §3, proposición 3.1, pp. 19–23. El núcleo finito concuerda en signos y normalizaciones. La nota distingue la identidad abstracta de B de las hipótesis del host que dan la forma específica de la suma aritmética en A y Lean.

Se mantiene el espejo `CocoSgt/riemann-hypothesis-lean`, revisión `7cbf7a0c32fca1badf05931879a37c3f8a2b03b4`. Se cotejaron `ch_balance`, la ortogonalidad con inercia, `prim_read`, `gmA_eq`, `tops_sum` y la interfaz de extracción. El enlace con $H_\psi$ se especializa al nivel cíclico; los niveles generales permiten un carácter excepcional. La nota registra también la dependencia de los pesos y la correspondencia del ancho de banda.

La Nota 5 sigue A, §5, pp. 17–20, y B, §§4.3–4.4, pp. 39–44. Se cotejaron `FrameLA1` y `frame_linear_algebra_first`, así como `TheoremFSharp` y `frame_theorem_sharp`, con las normalizaciones y los pasos de cortes e integración. Se distinguen las variantes formales con $2\eta$ o con pérdida adicional de $\log|I|$. Los subobjetos de la filtración siguen siendo módulos sobre $\mathcal O_K$; el factor $[K:\mathbf Q]$ de la realización sobre $\mathbf Z$ cancela en medias y proporciones.

La Nota 6 sigue A, §6, pp. 20–28, y B, §4.1, pp. 24–30, y §4.5, pp. 46–51. El cotejo mantiene el mismo commit y añade `lean_source_review_periods`: 23 archivos, 19 leídos completos y cuatro de manera selectiva. Se identifican las pruebas de descenso, racionalidad, comparación de Bessel y transporte del mismo mapa con sus métricas y retículos. Las definiciones de proposiciones y los campos de estructuras se distinguen de sus pruebas.

Se conserva el factor espectral ρ(μ), igual a uno en la tupla de referencia; el mínimo se toma por inmersión antes del promedio. `LinkG_at` usa la dimensión anterior al corte ramificado, lo que exige mantener una comparación de rangos. `wordFacts_of_face` transporta el mismo emparejamiento mediante `hBk` y los retículos y métricas mediante `HLatTie`; `linkDIVt_of_rows` ensambla umbrales comunes a partir de sus entradas.

La Nota 7 sigue A, §7, pp. 28–34, y B, §4.3, pp. 33–40, y §4.4, pp. 41–46. El manifiesto `lean_source_review_geometry` identifica 23 archivos consultados: 19 lecturas completas y cuatro selectivas, con intervalos de líneas. Se cotejaron los datos de `CovolXOfCovol`, las pruebas de descenso y recorte, los dos niveles de `ot0`, `LinkS` y la compresión de las trazas del marco. Los campos y definiciones de proposiciones se distinguen de las pruebas y de los ensamblajes condicionados a entradas profundas. El lema matemático de Gram no se atribuye a una única declaración Lean como transcripción exacta.

La Nota 8 sigue A, §8, pp. 35–41, y B, §5, pp. 52–64. El manifiesto `lean_source_review_cohomology` identifica 36 archivos pertinentes: 34 leídos completos y dos selectivamente, con intervalos de líneas. Se cotejaron las dos partes de `ABound`, la comparación `SecondBound`, la aplicación de `LemmaK` mediante `point`, `window1` y la deducción `vvRecord` de finitud, sumabilidad y cota total. El orden de elección de las constantes conserva $R$ antes de los primos auxiliares y el discriminante sigue dependiendo de ellos mediante una estimación uniforme.

Los ensamblajes de `LemmaK` y `LinkN` conservan sus entradas explícitas. No se revisó la clausura completa de dualidad, homología, torsión ni automorfía; en `ExportBoundOfAdmissible.lean` se leyeron solo los intervalos registrados y no toda la prueba de `point_bound`. La identificación integral completa de los proyectores y de todas las longitudes normalizadas sigue delimitada como entrada.

La Nota 9 sigue A, §§10–11, pp. 46–52, con la extracción de A, Proposición 4.3, pp. 16–17, y B, §6, pp. 64–67. El manifiesto `lean_source_review_parameters` identifica 28 archivos pertinentes: 26 completos y dos selectivos, con 4497 líneas leídas. Se conserva el presupuesto de traza `ErrWindows`, el umbral uniforme de `ChCore`, el exponente general $e_D+e_L+7$ de `CoreGm`, el orden de `ExWin`/`ChainWin` y el reescalamiento de `WinPairs`. La definición de existencia `PairEx` se distingue de su realización. `WindowHypOfRpow` y `WindowHypUOfWindowHyp` conservan la integrabilidad y el carácter unilateral de la cota.

La Nota 10 sigue A, §3, pp. 7–12, y A93, §5, pp. 21–28. El octavo manifiesto, `lean_source_review_auxiliary_primes`, registra 34 archivos: 28 lecturas completas y seis selectivas, con 3704 líneas leídas y los 34 hashes Git cotejados. Localiza `QH.pairEx`, productor de la proposición que la Nota 9 recibió como entrada; sigue las etapas de primitivas, segundo momento, descarte por ceros y elección por fibras. El control diádico de `BadShare` y el Lema 5.2 de A93 utilizan pruebas y constantes distintas; se coteja su conclusión con sus hipótesis.

`RealBox` y `thinH` conservan las condiciones del cuerpo y de los conductores. Las seis lecturas selectivas corresponden a `PsiThin`, `twistK`, `MSqCount`, `MSqTwist`, `MSqMain` y `MSqMainB`; sus rangos están registrados. La clausura completa de las entradas analíticas, las pruebas importadas no leídas y la construcción del cuerpo permanecen fuera del cotejo. No se ejecutó Lean.

El noveno cotejo, `lean_source_review_galois`, registra **36 archivos: 32 lecturas completas y cuatro selectivas, con 3299 líneas leídas**. Distingue las interfaces de sus productores, la igualdad eventual de trazas de `IndexTwoPatch.main` de las isomorfías de `ResInjective`, y las leyes locales fuertes calificadas por `Good`. La prueba expositiva por clausuras de Zariski y la prueba Lean por caracteres de la representación adjunta siguen rutas distintas. Los hashes Git de los 36 archivos coinciden; no se ejecutó Lean ni se auditó la clausura completa de dependencias.

`REGISTRO.json` conserva íntegros los manifiestos de ventanas (34 archivos), caracteres (23), marcos (14) y periodos (23). El manifiesto de geometría añade 23 archivos a esta secuencia de cotejos. El manifiesto cohomológico añade 36 archivos a esta secuencia de cotejos. El manifiesto de parámetros añade 28; un archivo recuperado solo para localización queda fuera de sus conclusiones. El octavo manifiesto añade 34 archivos y el noveno añade 36. Los recuentos describen cada lectura y pueden compartir archivos. Cada entrada distingue declaraciones, pruebas e hipótesis; los hashes Git recalculados coinciden con los blobs recuperados. La configuración sigue declarando Lean 4.33.1 y la revisión de Mathlib registrada.

La incorporación de C fija la publicación en `nasqret/riemann-rev@198e87ac146b38a2b31e15faa3ba81c4bc4dd497` y el PDF mediante SHA-256 `c054c66c84bce37c1bb9c1cdf56a92e06d500b274fa7a28d30f97b802d4e4b87`. La descarga pública y la edición fijada son idénticas. Se revisaron sus argumentos algebraicos y el descenso bajo las entradas explícitas; cinco copias Lean anteriores se releyeron para precisar el mapa. C remite a `Deicyde/riemann-hypothesis@40e56bab026552e089d7afcfeff08d2defb9c005`, distinto del espejo y revisión de los siete manifiestos existentes al incorporar C. Su concordancia de 108 declaraciones y sus verificaciones formales se atribuyen a la fuente. La revisión documental se registra por separado en `source_C_review`.

A93 se fija mediante SHA-256 `295153115a035f909faee55ea26e2fbdd9471e4f1d89439a16480bbd74011dfb`. Se compararon íntegramente las secciones de primos de A55 y A93 y se leyeron de forma localizada la cohomología, el presupuesto y las ventanas, además del mapa de capítulos y la procedencia editorial. El Lema 5.2 maximal, los lemas 9.5–9.7 y el Lema 11.3 ofrecen pasos nuevos para el estudio; sus entradas especializadas permanecen delimitadas. El registro `source_A93_review` describe esta lectura sin atribuir una revisión completa de las 93 páginas. Sus enlaces remiten a la misma revisión CocoSgt de los siete manifiestos existentes al incorporar A93. Se consultó el informe externo de Sutherland citado por A93; sus comprobaciones no se reprodujeron aquí.

La Nota 12 añade un cotejo documental de B73/B76, §§5.1–5.2: Lema 5.1 en p. 53/p. 54, retículo y módulo en p. 54/p. 55, y longitudes, $S_\ell(E,j)$ y Observación 5.2 en pp. 54–55/55–56. Se releyeron la formulación y las convenciones de A93, §9, pp. 61–62. `source_B76_review` registra las identidades y el alcance; no se compararon completas ambas versiones de B ni se añadió un décimo manifiesto Lean.

La Nota 13 coteja A93, §9, pp. 61–67, y B76, §§5.1–5.2, pp. 54–56, con p. 57 para la normalización del índice. Ribet (1976), pp. 151–155, aporta la entrada clásica y el antecedente del cambio de retículo; Milne, *Algebraic Number Theory*, Teorema 8.31, p. 147, aporta Chebotarev. La auditoría del capítulo quedó cerrada sin correcciones matemáticas pendientes en el alcance revisado. Se conservan las revisiones documentales C/A93/B76 y los nueve manifiestos Lean anteriores.

La Nota 14 coteja C, §§2–8, pp. 2–15, y A93, Proposición 9.4 y desarrollo, pp. 67–74. Para las entradas clásicas utiliza Weibel, *The K-book*, AMS, GSM 145, 2013: capítulo IV, Teoremas 1.17–1.18 y 6.9, y capítulo VI, Teoremas 8.2 y 8.4, con páginas de los PDF independientes del autor. Milne, *Arithmetic Duality Theorems*, II, Proposición 2.9 y Teorema 2.13, precisa el paso entre cohomología étale y de Galois y el límite inverso. Stacks, etiquetas 07Z8 y 00DV, aporta los antecedentes de menores de Fitting y Nakayama. Los localizadores, hashes disponibles y alcances están en `fuentes/README.md`; las pruebas propias se distinguen de estas entradas profundas.

Durante la Nota 16 se realizó una búsqueda exploratoria de `ExponentLe` en GitHub que mostró nombres, rutas y fragmentos de importaciones. No se recuperaron archivos completos ni se cotejaron declaraciones en este bloque. Esa localización no constituye un cotejo de fuentes fijadas a una revisión ni se utiliza como evidencia matemática; no añade un décimo manifiesto Lean.

No se compiló ni ejecutó código Lean ni se obtuvo un informe de axiomas. El cotejo no abarca todas las dependencias ni una comparación integral del espejo con la distribución original de Alpöge. La lectura de `SecondBound` y de los pasos de torre indicados es localizada; no constituye una auditoría de todas sus dependencias.

## Soportes de trabajo y verificación

El bloque de la **Nota 16 está revisado e incorporado al manuscrito**. Se conservan íntegros los veinte eventos anteriores, los nueve manifiestos Lean y las revisiones de C, A93 y B76. Las dos revisiones matemáticas comprobaron la construcción del complejo, el descenso integral, las estimaciones aritméticas y los ejercicios, con las entradas clásicas y las condiciones de $C_K=111$ delimitadas arriba. Las comprobaciones locales de compilación, concordancia del Markdown y composición están cerradas.

El borrador `17-Torsion-integral-complejos-y-determinantes.md` conserva las **427 expresiones matemáticas del TeX: 40 en bloque y 387 en línea**, y las **3798 palabras de prosa** tras retirar únicamente el formato documentado. Se mantienen los 15 apartados, los doce resultados y sus doce pruebas, las 23 ecuaciones, la tabla y los cinco ejercicios con sus soluciones. Se comprobaron con KaTeX **453 de 453 expresiones del Markdown**, incluidas las de las remisiones y la bibliografía. La continuidad de la Nota 15 se cotejó íntegramente: se conserva todo su cuerpo salvo el párrafo de remisión y el enlace de navegación. En la introducción solo cambia el recuento de notas; la Nota 8 permanece intacta. Estos controles no constituyen una inspección dentro de Obsidian.

La actualización de la bóveda quedó aplicada y verificada. Contiene **25 archivos: diecinueve Markdown, cinco PDF originales y el SVG**. Se añadió `17-Torsion-integral-complejos-y-determinantes.md` y se actualizaron el mapa, los pendientes, el recuento de la introducción y la continuidad de la Nota 15: **cuatro reemplazos y un archivo nuevo**. Antes de los reemplazos se comprobaron las revisiones, los metadatos y los bytes completos; el nuevo nombre estaba libre. Los cinco archivos escritos se recuperaron íntegramente: **184683 bytes idénticos** a los candidatos aprobados, con nombre, tipo `text/markdown`, tamaño, padre y revisión posterior estable. Se conservan los 24 identificadores anteriores y sus carpetas padre, sin nombres duplicados. Veinte archivos previos quedaron sin cambios; los cinco PDF y el SVG conservan sus revisiones y hashes. No se inspeccionó la presentación dentro de Obsidian.

### Historial de soportes anteriores

El bloque de la **Nota 15 está revisado e incorporado**. Se conservan íntegros los diecinueve eventos anteriores, los nueve manifiestos Lean y las revisiones de C, A93 y B76. Las dos revisiones matemáticas comprobaron los mecanismos homológicos y aritméticos, los ejercicios y las hipótesis del teorema condicionado. Se explicitaron las familias de evaluación comunes a todas las relaciones, la aditividad de los caracteres y la condición sobre las raíces en los cuerpos residuales. La compilación, la concordancia del Markdown y la composición están cerradas. El evento 20 distingue esos controles de la publicación y su lectura posterior.

El borrador `16-Cota-cuantitativa-de-la-capa-fija.md` conserva las **584 expresiones matemáticas del TeX: 47 en bloque y 537 en línea**, y las **4830 palabras de prosa** tras retirar únicamente el formato documentado. Se mantienen los 17 apartados, los catorce resultados y sus catorce pruebas, las 32 ecuaciones, la tabla y los cinco ejercicios con sus soluciones. Se comprobaron con KaTeX **585 expresiones del Markdown**, incluida la bibliografía. La continuidad de la Nota 14 también se cotejó íntegramente: se conserva todo su cuerpo salvo el párrafo de remisión y el enlace de navegación. En la introducción solo cambia el recuento de notas; la Nota 8 permanece intacta. Estos controles no constituyen una inspección dentro de Obsidian.

La bóveda contiene ahora **24 archivos: dieciocho Markdown, cinco PDF originales y el SVG**. Se añadió `16-Cota-cuantitativa-de-la-capa-fija.md` y se actualizaron el mapa, los pendientes, el recuento de la introducción y la continuidad de la Nota 14. Los cuatro archivos reemplazados conservaron sus identificadores y carpetas. Antes de cada escritura se comprobaron las revisiones, los metadatos y los bytes completos; el nuevo nombre estaba libre. Los cinco archivos escritos se recuperaron íntegramente: **180272 bytes idénticos** a los candidatos aprobados, con nombre, tipo `text/markdown`, tamaño, padre y revisión posterior estable. Se conservan los 23 identificadores anteriores y no hay nombres duplicados. Diecinueve archivos previos quedaron sin cambios; los cinco PDF y el SVG conservan sus revisiones y hashes. No se inspeccionó la presentación dentro de Obsidian.

En la entrega de la **Nota 14**, el bloque quedó revisado. Se conservan íntegros los dieciocho eventos anteriores, los nueve manifiestos Lean y las revisiones de C, A93 y B76. La revisión matemática, el cotejo íntegro entre TeX y Markdown, la compilación y los controles de composición están cerrados. El registro acumulativo conserva por separado los controles estáticos, las operaciones sobre la bóveda y la publicación.

El borrador `15-Finitud-y-control-uniforme.md` conserva las **466 expresiones matemáticas del TeX: 48 en bloque y 418 en línea**, y las **3916 palabras de prosa** tras retirar únicamente el formato documentado. Se mantienen los 14 apartados, los diez resultados y sus diez pruebas, las 22 ecuaciones, la tabla y los cinco ejercicios con sus soluciones. Se verificaron con KaTeX **470 expresiones del Markdown**, incluidas las de bibliografía y remisiones. También se cotejó íntegramente la continuidad de la Nota 13. En la Nota 8 solo cambia la remisión final de §8.17; en la introducción, el recuento de notas. Estos controles estáticos no constituyen una revisión visual dentro de Obsidian.

La bóveda contenía entonces **23 archivos: diecisiete Markdown, cinco PDF originales y el SVG**. Se añadió `15-Finitud-y-control-uniforme.md` y se actualizaron el mapa, los pendientes, el recuento de la introducción y las remisiones de las Notas 8 y 13. Los cinco archivos existentes conservaron sus identificadores y carpetas. Antes de cada escritura se comprobaron las revisiones, los metadatos y los bytes completos; el nuevo nombre estaba libre. Los seis archivos escritos se recuperaron íntegramente y coincidieron byte por byte con los candidatos aprobados. Se comprobaron nombre, tipo `text/markdown`, tamaño, padre y revisión posterior estable. El inventario final no contiene nombres duplicados; los originales y el SVG permanecen sin cambios. El evento 19 conserva las guardas y la lectura posterior. No se inspeccionó la presentación dentro de Obsidian.

En el bloque de la **Nota 13** se conservaron íntegros los diecisiete eventos anteriores, los nueve manifiestos Lean y las revisiones de C, A93 y B76. Su revisión matemática, el cotejo íntegro entre TeX y Markdown, la compilación y los controles de composición quedaron cerrados. Los párrafos siguientes mantienen el historial de aquellas entregas.

El borrador `14-De-congruencias-a-Selmer.md` conserva las **417 expresiones matemáticas del TeX revisado: 31 en bloque y 386 en línea**. La prosa coincide en sus **3799 palabras** tras retirar únicamente los elementos de composición documentados; se conservan los 14 apartados, los nueve resultados y sus nueve pruebas, las 24 ecuaciones consecutivas y los cinco ejercicios con sus soluciones. Las 417 expresiones pasan la comprobación con KaTeX. El cotejo verifica además las referencias y los enlaces, el cuerpo anterior de la Nota 12 con su párrafo autorizado de continuidad y el cambio exclusivo del recuento en la introducción. Estos controles estáticos no constituyen una inspección visual dentro de Obsidian.

Tras la Nota 13, la bóveda contenía **22 archivos: dieciséis Markdown, cinco PDF originales y el SVG**. Se añadió `14-De-congruencias-a-Selmer.md` y se actualizaron el mapa, los pendientes, el recuento de la introducción y la continuidad de la Nota 12. Los cuatro archivos existentes conservaron sus identificadores. Antes de reemplazarlos se cotejaron sus revisiones, metadatos y bytes completos; se confirmó la ausencia del nuevo nombre. Los cinco archivos escritos se recuperaron íntegros del destino y coincidieron byte por byte con los candidatos aprobados. Se comprobaron nombre, identificador, tipo `text/markdown`, carpeta padre y revisión; las revisiones permanecieron estables después de la descarga. Los cinco PDF originales y el SVG no se editaron. El evento 18 conserva esta evidencia, las revisiones y los hashes; no se inspeccionó la presentación dentro de Obsidian.

El manuscrito se mantiene en el repositorio público [lachenmann/riemann-notas](https://github.com/lachenmann/riemann-notas), rama `main`. La integración de la Nota 12 partió del commit `968fe25b62738f6428afbef7d37c502e98d4a1e8` y añadió su revisión, sus remisiones y la identificación separada de B76. Se conservan los dieciséis eventos anteriores, los nueve manifiestos Lean y las revisiones documentales de C y A93. El decimoséptimo evento registra esta incorporación y distingue los controles de composición, la lectura posterior de la bóveda y la publicación guardada. La actualización de la bóveda se aplicó y se recuperó íntegramente; el libro completo se compiló y su composición quedó revisada con los alcances indicados abajo.

El borrador `13-Congruencias-de-Hecke-reticulos-y-Selmer.md` conserva las 32 fórmulas en bloque y las 343 expresiones en línea del TeX revisado, tras normalizar únicamente macros de presentación, espacios y etiquetas. Mantiene los 14 apartados, las 21 ecuaciones consecutivas, los nueve resultados con sus pruebas, la definición y los cinco ejercicios. Este cotejo es estático; no se atribuye a la integración una revisión visual dentro de Obsidian.

Tras integrar la Nota 12, la bóveda quedó con **21 archivos: quince Markdown, cinco PDF originales y el SVG**, con los diecinueve identificadores anteriores conservados. Se añadieron la Nota 12 y `Fuentes/GRH-note-B76-3bd82fa3d242.pdf`; se actualizaron el mapa, los pendientes, el recuento de la introducción y dos párrafos de continuidad de Galois, sin alterar sus fórmulas. Antes de reemplazar los cuatro archivos existentes se comprobaron sus bytes, metadatos y revisiones. Los seis archivos escritos se recuperaron completos desde el destino y coincidieron byte por byte con los candidatos; se comprobaron nombre, identificador, tipo, carpeta padre y revisión. El cuerpo aprobado de la Nota 12 se conserva íntegro y solo añade navegación. Los cuatro PDF anteriores permanecen intactos. No se inspeccionó la presentación dentro de Obsidian.

La entrega anterior incorporó la Nota 11, sus remisiones y el noveno manifiesto Lean; el decimosexto evento conserva sus controles de publicación y lectura posterior.

La entrega de la Nota 11 añadió `12-Representaciones-de-galois-y-compatibilidad-local.md` y actualizó el mapa, los pendientes, el recuento de la introducción y la continuidad de primos auxiliares. Quedaron catorce Markdown, cuatro PDF originales y el SVG, con los dieciocho identificadores anteriores conservados. Los cuatro archivos existentes se recuperaron completos y coincidieron byte por byte con sus versiones de partida antes de reemplazarlos. Los cinco Markdown escritos se recuperaron íntegros desde el destino y coincidieron con los candidatos; se comprobaron nombre, identificador, tipo y carpeta padre. La lectura cruzada conserva 492 expresiones matemáticas (458 en línea y 34 en bloque), 26 ecuaciones numeradas, once resultados y pruebas, cinco ejercicios y soluciones, las dos tablas y 46 identificadores literales. La prosa, los títulos, las posiciones de las fórmulas, 52 referencias y los enlaces se cotejaron; las fórmulas coinciden incluso antes de normalizar sangría. No se inspeccionó la presentación dentro de Obsidian.

La entrega de la Nota 10 añadió `11-Primos-auxiliares-y-control-uniforme.md` a los borradores. Actualizó el mapa y los pendientes; en la introducción cambió solo el recuento y en parámetros añadió únicamente la remisión de continuidad. Quedaron trece Markdown, cuatro PDF originales y el SVG, con los diecisiete identificadores anteriores conservados. Los cuatro archivos existentes se recuperaron completos antes de reemplazarlos y coincidieron con sus versiones de partida. Los cinco Markdown escritos se recuperaron del destino y coincidieron byte por byte con los candidatos; se comprobaron nombre, identificador, tipo y carpeta padre. La lectura cruzada conserva 555 expresiones matemáticas (499 en línea y 56 en bloque), 37 ecuaciones numeradas, once resultados con sus pruebas, cinco ejercicios con soluciones, las dos tablas del capítulo y 47 identificadores literales. Se cotejaron además la prosa, las referencias y los enlaces; la comparación de fórmulas normaliza solo la sangría inicial. No se inspeccionó la presentación dentro de Obsidian.

El original de A93 se conserva como `Fuentes/rh-long-295153115a03.pdf`. Se actualizaron solo el mapa y los pendientes, manteniendo sus identificadores y corrigiendo el localizador inicial del §9 de A55 a p. 42. Los dos Markdown se recuperaron completos antes de reemplazarlos y coincidieron con sus versiones de partida; los tres archivos escritos se recuperaron y cotejaron byte por byte, con nombre, tipo y carpeta padre comprobados. Tras incorporar A93 quedaron doce Markdown, cuatro PDF originales y el SVG. No se inspeccionó la presentación en Obsidian.

El PDF original de C se conserva como `Fuentes/tower-bound-c054c66c84bc.pdf`. Se actualizaron los borradores de cohomología y parámetros, el mapa y los pendientes, manteniendo sus identificadores. Antes de reemplazarlos se recuperaron completos y coincidieron con sus versiones de partida; los cinco archivos escritos, incluido C, se recuperaron y cotejaron byte por byte, con nombre, tipo y carpeta padre comprobados. Tras la incorporación de C quedaron doce Markdown, tres PDF originales y el SVG. El complemento conserva sus 86 expresiones matemáticas (82 en línea y cuatro en bloque), su tabla y las referencias resueltas; el cuerpo anterior de cohomología permanece idéntico. No se inspeccionó su presentación dentro de Obsidian.

La entrega de la Nota 7 dejó diez borradores Markdown en el cuaderno externo, los dos PDF de referencia y el diagrama `90-Assets/franja-critica.svg`. Se añadió `08-Geometria-evaluaciones-y-marcos.md` y se actualizaron el mapa y los pendientes. En el borrador de periodos solo cambió el párrafo de continuidad; en la introducción, el recuento de notas. Los cuatro archivos existentes se recuperaron y compararon antes de reemplazarlos. Los cinco archivos escritos se recuperaron completos desde el destino y se cotejaron byte por byte, con tipo y carpeta padre comprobados. La lectura cruzada íntegra de la Nota 7 conservó 451 expresiones matemáticas, 28 identificadores literales, enlaces, siete enunciados con sus pruebas y cuatro ejercicios con soluciones. El traspaso editorial continúa siendo manual; no se inspeccionó la presentación dentro de Obsidian. La nueva entrega añade `09-Cohomologia-y-denominadores.md`, con lo que quedan once borradores Markdown. Actualiza la introducción solo en el recuento, el mapa, los pendientes y únicamente la continuidad de geometría. Los cuatro originales se recuperaron completos y coincidieron con su versión de partida antes de reemplazarlos. Los cinco archivos escritos se recuperaron del destino y coincidieron byte por byte con los candidatos, con nombre, tipo `text/markdown` y carpeta padre comprobados. La lectura cruzada íntegra del nuevo borrador conserva las 721 expresiones matemáticas del cuerpo, 36 ecuaciones numeradas, diez enunciados con sus diez pruebas, cuatro ejercicios con sus soluciones, la tabla de casos y 80 identificadores literales. La comparación de fórmulas solo normaliza la sangría inicial de líneas; no se inspeccionó su presentación dentro de Obsidian.

La entrega de la Nota 9 añade `10-Parametros-y-ventanas-comunes.md`, con lo que quedan doce borradores Markdown. Actualiza el mapa, los pendientes, el recuento de la introducción y solo la continuidad de cohomología. Los cuatro archivos existentes se recuperaron completos y coincidieron con sus baselines antes de reemplazarlos. Los cinco archivos escritos se recuperaron del destino y coincidieron byte por byte con los candidatos, con nombre, tipo `text/markdown` y carpeta padre comprobados. La lectura cruzada completa del nuevo borrador conserva 458 expresiones matemáticas, 28 ecuaciones numeradas, siete resultados con sus pruebas, cuatro ejercicios con soluciones, las dos tablas y 56 identificadores literales. Se conservaron los incisos a)/b) del ejercicio de cuantificadores. No se inspeccionó la presentación dentro de Obsidian.

## Compilación y composición

La copia de lectura revisada contiene **dieciséis notas en 200 páginas A4**. La **Nota 16 ocupa las pp. 184–194** y las fuentes y el estado, las **pp. 195–200**. Las Notas 1–15 mantienen su paginación; la introducción ocupa las pp. 9–19 y la guía, las pp. 20–22. La compilación final terminó sin advertencias, referencias pendientes, caracteres faltantes ni cajas desbordadas. Se conservan los números y las páginas de las **582 etiquetas anteriores**, y se incorporan **36 etiquetas nuevas**, para un total de **618**, sin duplicados.

La revisión de composición cubre las **200 páginas** con alcances diferenciados. Se inspeccionaron directamente **16 páginas completas de la edición final: 8 y 186–200**. Se trasladó por igualdad exacta de todos los píxeles RGB la inspección de **12 páginas completas del candidato anterior: 1–7, 9, 21, 182 y 184–185**. Otros **172 cuerpos** conservan exactamente el texto, la geometría y los píxeles del PDF aprobado de la Nota 15: páginas finales **10–20, 22–181 y 183**. Los tres conjuntos son disjuntos y su unión cubre el libro; los folios y destinos de las etiquetas se comprobaron por separado. Se condensó la recapitulación de la guía, se reunieron el título y el enunciado de §16.6, se mantuvieron juntas la tabla y su alcance en §16.14 y se equilibraron los ejercicios y el cierre bibliográfico. No quedan incidencias de composición abiertas.

El PDF aprobado tiene SHA-256 `6074c9ac0e21e15fd76a65326034997754b36bf6f2dff758ab83b020917521ff`; el TeX final de la Nota 16 tiene SHA-256 `bb27512d3b75dabed2f4bc4baf3d6281dbef8586d2d9afb902210000e312d467`. La copia de lectura coincide byte por byte con el resultado compilado. El contenido cotejado por las dos revisiones matemáticas se conserva tras retirar únicamente las líneas vacías y las instrucciones completas de salto de página documentadas. La igualdad de píxeles permite trasladar una inspección; no se presenta como una nueva observación directa de todas las páginas ni como prueba de los resultados matemáticos.

### Historial de composición

La copia de lectura revisada contiene **quince notas en 189 páginas A4**. La **Nota 15 ocupa las pp. 171–183** y las fuentes y el estado, las pp. 184–189. El crecimiento del índice desplaza una página las Notas 1–14; la introducción ocupa las pp. 9–19 y la guía, las pp. 20–22. La compilación final terminó sin advertencias, referencias pendientes, caracteres faltantes ni cajas desbordadas. Se conservan los números de las **535 etiquetas anteriores**, cuyas páginas avanzan una unidad, y se incorporan **47 etiquetas nuevas**, para un total de **582**, sin duplicados.

La revisión de composición cubre las **189 páginas** con alcances diferenciados. Se inspeccionaron directamente las **páginas 7–8 de la edición final**, tras reunir el título de la Nota 15 con sus subapartados en el índice. Se trasladó por igualdad exacta de todos los píxeles RGB la inspección de **28 páginas completas del candidato anterior: 1–6, 9, 21, 168 y 171–189**. Otros **159 cuerpos** conservan exactamente el texto, la geometría y los píxeles del PDF aprobado de la Nota 14: páginas finales **10–20, 22–167 y 169–170**. La unión de los tres controles cubre el libro; los folios, destinos y enlaces internos se comprobaron por separado. Se condensó la recapitulación de la guía para eliminar una hoja de dos líneas y se equilibraron los ejercicios y el cierre bibliográfico. No quedan incidencias de composición abiertas.

El PDF aprobado tiene SHA-256 `1325e82023fbdb85a90249b6eed7a635775efd3cbb09a55d20028c97f1eca875`; el TeX de la Nota 15 tiene SHA-256 `ba35bf565e5e8f228e8e75d18c84d87dd23856b93dfd6d4b55fd53c8a2514606`. La copia de lectura coincide byte por byte con el resultado compilado. La igualdad de píxeles permite trasladar una inspección; no se presenta como una nueva observación directa de todas las páginas ni como prueba de los resultados matemáticos.

La entrega de la Nota 14 contenía **catorce notas en 174 páginas A4**. La **Nota 14 ocupaba las pp. 159–169** y las fuentes y el estado, las pp. 170–174. Las Notas 1–13 conservan su paginación; la introducción sigue en las pp. 8–18 y la guía, en las pp. 19–21. La compilación final terminó sin advertencias, referencias pendientes, caracteres faltantes ni cajas desbordadas. Se conservan los números y las páginas de las **497 etiquetas anteriores**, y se incorporan **38 etiquetas nuevas**, para un total de **535**, sin duplicados.

La revisión de composición cubre las **174 páginas** con tres alcances documentados. Se inspeccionaron directamente **once páginas completas de la edición final: 1–8, 20–21 y 101**. Se trasladó por igualdad exacta de píxeles RGB la inspección de **dieciocho cuerpos del candidato de 175 páginas**, pp. 158–175, a las pp. 157–174 finales. Otros **147 cuerpos** conservan exactamente el texto, la geometría y los píxeles del PDF aprobado de la Nota 13: páginas finales 9–19, 22–100, 102–156 y 170–171. Los dos traslados coinciden en las pp. 170–171; la unión cubre el libro completo. Se comprobaron por separado los folios, destinos y enlaces internos. Se retiraron dos saltos manuales obsoletos del índice y se equilibró la distribución de los ejercicios nuevos. No quedan incidencias de composición abiertas.

El PDF aprobado tiene SHA-256 `554517a310d69192809026df533392296b0877fe807c75d48ec1d2ec3bc22a5e`; el TeX de la Nota 14 tiene SHA-256 `ff6e7577080d03ee4718d775aa720a813c5291c04872d98cb8191f32f7977a17`. La copia de lectura coincide byte por byte con el resultado compilado. La identidad de cuerpos traslada las revisiones previas; no se presenta como una nueva inspección directa de todas las páginas.

La entrega de la Nota 13 contenía **trece notas en 163 páginas A4**. La **Nota 13 ocupaba las pp. 150–158**, la Nota 12 las pp. 141–149 y la Nota 11 las pp. 127–140. La introducción ocupaba las pp. 8–18; la guía, las pp. 19–21; las fuentes y el estado, las pp. 159–163. La compilación final terminó sin advertencias, referencias pendientes, caracteres faltantes ni cajas desbordadas. Se conservaron las **457 etiquetas anteriores** y se incorporaron **40 etiquetas nuevas**, para un total de **497**, sin duplicados.

La revisión de composición de la Nota 13 cubrió las **163 páginas** mediante dos controles distintos. Se inspeccionaron directamente **27 páginas completas: 1–8, 19–21 y 148–163**. Se comprobó la identidad exacta de píxeles de **138 cuerpos** con las páginas de la entrega anterior: pp. 8–18 → 9–19 y pp. 20–146 → 21–147. Ambos controles se solapan en las pp. 19 y 21. La revisión final quedó aprobada sin incidencias abiertas; la copia de lectura coincidió byte por byte con el resultado compilado.

El PDF de aquella entrega tiene SHA-256 `91f6fbee8934582a43392bad4b13044a34718411d44a711b16d9714842f2fee9`; el TeX auditado de la Nota 13 tenía SHA-256 `024b5c1f2325dfbd8ca1976dab256d0a648d19c22d4980f070ffb2070556fa24`. La comparación de cuerpos permite trasladar la revisión de composición de las páginas conservadas; no se presenta como una nueva inspección visual directa de todas las páginas.

La entrega anterior, correspondiente a la Nota 12, tuvo **153 páginas A4**. La **Nota 12 ocupa las pp. 140–148**; la Nota 11 conserva las pp. 126–139, y las fuentes y el estado ocupan las pp. 149–153. La introducción permanece en las pp. 7–17 y la guía, en las pp. 18–20. Las Notas 1–10 conservan su paginación. La compilación terminó sin advertencias, referencias pendientes, caracteres faltantes ni cajas desbordadas.

En la entrega de la Nota 12, la comparación conservó idénticos el texto y la geometría de los cuerpos de **129 páginas anteriores**. **Dieciocho cuerpos de páginas finales** coinciden píxel por píxel con imágenes ya inspeccionadas de esta entrega; además se inspeccionaron directamente la portada y el índice finales, pp. 1–6, y la guía final, pp. 19–20. Estas comprobaciones se solapan en p. 20 y, en conjunto, cubren las 153 páginas. Se verificaron los folios 2–153; la portada no lleva folio. Se conservan los números de las 420 etiquetas previas y se incorporan 37 etiquetas nuevas sin duplicados. La recapitulación de la guía se condensó para eliminar una hoja casi vacía del primer candidato. En aquella entrega no quedaron incidencias de composición abiertas; la copia de lectura coincidió byte por byte con el resultado compilado.

La identidad de texto y geometría y la identidad de píxeles se usan para trasladar la revisión de composición con alcances distintos; no se presenta como una nueva inspección visual directa de todas las páginas ni como una auditoría matemática completa.

La entrega de la Nota 11 produjo un PDF de **143 páginas A4**. La Nota 11 ocupa las **pp. 126–139**, y las fuentes y el estado, las pp. 140–143. La introducción ocupa las pp. 7–17; la guía, las pp. 18–20; la Nota 8, las pp. 82–100, con su complemento 8.17 en las pp. 99–100; la Nota 9, las pp. 101–112; y la Nota 10, las pp. 113–125. La compilación terminó sin advertencias, referencias pendientes, caracteres faltantes ni cajas desbordadas. Las 28 páginas nuevas o modificadas quedaron revisadas directamente o mediante comparación exacta con cuerpos del candidato ya inspeccionados; las otras 115 conservan todos los píxeles de sus cuerpos anteriores salvo el folio. Se comprobaron los 143 folios y se resolvieron tres saltos editoriales en guía, índice y cierre. La copia de lectura coincide byte por byte con el resultado compilado. El registro conserva los pares de páginas y el método de revisión.

La entrega de la Nota 7 produjo un PDF de 81 páginas A4: la Nota 7 ocupa las pp. 66–78, y las fuentes y el estado, las pp. 79–81. La introducción ocupa las pp. 5–15 y la guía las pp. 16–17; el crecimiento del índice desplaza una página las Notas 1–6. La compilación terminó sin advertencias, referencias pendientes, caracteres faltantes ni cajas desbordadas. Se inspeccionaron visualmente las 23 páginas nuevas o modificadas. Las otras 58 conservan exactamente los píxeles de sus páginas anteriores correspondientes, salvo el número de página, comprobado por separado. La copia de lectura coincide byte por byte con el resultado compilado. El registro identifica las páginas y el método de comparación.

En la entrega de la Nota 6 se verificó un PDF de 67 páginas, con la Nota 6 en las pp. 53–64 y las fuentes y el estado en las pp. 65–67. Esa compilación no tuvo advertencias, referencias pendientes, caracteres faltantes ni cajas desbordadas; se revisaron las páginas nuevas y modificadas, se comprobó la conservación de las restantes y la copia de lectura coincidió byte por byte con el resultado compilado. Las comprobaciones de composición se distinguen de una validación del argumento completo y de la ejecución de Lean.

## Contribuciones y versiones de las fuentes

El repositorio es público desde el 22 de noviembre de 2026. La entrada presenta el PDF y las fuentes LaTeX a lectores externos. [CONTRIBUTING.md](CONTRIBUTING.md) explica cómo proponer correcciones, ejemplos y cotejos mediante issues y pull requests. El acceso a la página y al PDF sin iniciar sesión se comprobó en la entrega anterior.

B conserva el ejemplar de 73 páginas del 21 de noviembre de 2026. B76 identifica por separado el de 76 páginas del 22 de noviembre. [fuentes/README.md](fuentes/README.md#b76-cotejo-localizado-para-la-nota-12) registra el cotejo de §§5.1–5.2 usado en la Nota 12 y su correspondencia con B73. Las citas anteriores permanecen ligadas a B73; la comparación íntegra entre versiones sigue pendiente.

## Siguiente desarrollo registrado tras la Nota 16

Desarrollar el **rango de la imagen homológica filtrada, la estabilidad integral y la realización de los ciclos** de A93, con los mapas y normalizaciones que requiere la cancelación de la altura. La Nota 16 ya proporciona la entrada integral de torsión con $C_T=20$ desde el retracto de Ash y el teorema clásico de bases acotadas. En la Nota 15 se puede usar $C_K=111$ bajo las restantes entradas: las comparaciones de clases, unidades y Selmer, la extensión auxiliar y los controles uniformes. Permanecen la elección de un mismo número de generadores antes de los primos auxiliares y la construcción aritmética completa de la familia.

Para la familia theta permanecen por construir la filtración del defecto integral, sus inyecciones de graduados, multiplicidades y torcidos, la comparación de ideales y el control de núcleos y errores. El paso de congruencias a Selmer de la Nota 13, la finitud de la Nota 14 y la deducción condicionada de la Nota 15 no identifican por sí solos todos los coeficientes y condiciones locales de esa familia. Las entradas analíticas uniformes, la geometría y la producción aritmética completa de las ventanas conservan los pendientes ya identificados.
