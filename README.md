# Hipótesis de Riemann — Notas de estudio

Cuaderno de estudio en español, iniciado por Alevi Peña, sobre la propuesta de Alpöge para la hipótesis generalizada de Riemann de las funciones $L$ de Dirichlet. Reúne la reconstrucción de la edición compacta en Lean y el estudio de las exposiciones A y B. El objetivo es reconstruir los argumentos, explicar sus dependencias y contrastarlos con las fuentes y con declaraciones concretas del desarrollo Lean. Se reciben correcciones, preguntas y contribuciones expositivas.

**[Leer el PDF](pdf/notas-hipotesis-riemann.pdf) · [Estado del estudio](ESTADO.md) · [Cómo contribuir](CONTRIBUTING.md)**

El manuscrito editable está en LaTeX. Cada tramo distingue las demostraciones desarrolladas en el cuaderno, los resultados recibidos como entradas externas y las cuestiones pendientes. La preparación utiliza asistencia de IA para los borradores, el cotejo localizado y la edición; el alcance de las comprobaciones queda registrado de forma explícita.

## Cierre editorial provisional · 12 de diciembre de 2026

La [concordancia final](tex/concordancia.tex), pp. 531–533, reúne los dos recorridos por pregunta, distingue sus cotas unilaterales y precisa el alcance de las cinco declaraciones de la edición compacta. Se conserva la paginación del cuerpo de las notas.

| Para estudiar | Pasaje del PDF |
| --- | --- |
| El paso de un cero supuesto a una cota para la suma sobre primos | §§0.17–0.26, pp. 29–58 |
| Las veinte deducciones directas y sus desarrollos | §§0.27–0.71, pp. 59–202 |
| Las entradas citadas y las hipótesis que usa cada paso | §§0.72–0.79, pp. 203–221 |
| La cota superior en ventanas completas y el orden de las elecciones | Notas 1, 3 y 9, pp. 222–224, 228–235 y 302–313 |
| Las condiciones de uniformidad aún pendientes | Nota 26, §§26.16–26.18, pp. 521–524 |

La [identificación de las revisiones](fuentes/README.md#las-dos-revisiones-de-lean) distingue la reproducción formal de H9.12 de los cotejos de las notas. El cierre editorial no añade una ejecución de Lean.

<details>
<summary>Recorrido detallado de los §§0.4–0.79</summary>

La [introducción](tex/capitulos/00-introduccion.tex) reconstruye el paso de la no anulación a la localización de los ceros de zeta (§0.4, pp. 16–18) y de las funciones de Dirichlet (§0.7, pp. 20–21). El [§0.17](tex/capitulos/00-reduccion-grh.tex), pp. 29–31, explica la reducción de `New.grh` a una cota unilateral y el papel de los caracteres torcidos. El [§0.18](tex/capitulos/00-dos-escalas.tex), pp. 32–35, deduce esa cota a partir de la desigualdad (⋆), la existencia de datos admisibles y las propiedades analíticas de los errores.

El [§0.19](tex/capitulos/00-covolumen.tex), pp. 36–38, obtiene (⋆) comparando las dos cotas de un mismo covolumen. El [§0.20](tex/capitulos/00-altura-fila.tex), pp. 39–41, explica cómo se elige el primo de nivel para acotar la altura por fila. El [§0.21](tex/capitulos/00-formas-cortas.tex), pp. 42–45, construye el racional que controla la norma y el índice. El [§0.22](tex/capitulos/00-suficiencia.tex), pp. 46–47, elige las traslaciones y completa la deducción de la cota superior del covolumen a partir de las entradas citadas.

Los [§0.23](tex/capitulos/00-altura-base.tex), [§0.24](tex/capitulos/00-razon-volumen.tex) y [§0.25](tex/capitulos/00-formas-largas.tex), pp. 48–56, desarrollan las dos estimaciones de altura y su combinación mediante la fórmula del producto. El [§0.26](tex/capitulos/00-cierre.tex), pp. 57–58, prueba la cota preliminar del resto y recorre el argumento hasta los ceros de las funciones de Dirichlet. El [inventario del §0.27](tex/capitulos/00-inventario.tex), pp. 59–61, registra las veinte tareas directas desarrolladas y distingue las entradas que se siguen citando.

El [§0.28](tex/capitulos/00-transformada.tex), pp. 62–63, calcula la transformada del error para los dos módulos. El [§0.29](tex/capitulos/00-landau.tex), pp. 63–64, prueba el lema de Landau. El [§0.30](tex/capitulos/00-torcidos.tex), pp. 65–68, obtiene la densidad de los torcidos excepcionales y elige un mismo primo para todos los caracteres a altura fija.

El [§0.31](tex/capitulos/00-primos-ventanas.tex), pp. 69–70, demuestra la existencia de primos en ventanas para potencias de una base fija. El [§0.32](tex/capitulos/00-datos.tex), pp. 71–73, construye los datos de las dos escalas, incluidos los lugares gruesos. El [§0.33](tex/capitulos/00-torre.tex), pp. 74–75, identifica los lugares en la torre ciclotómica y deduce las cotas del discriminante raíz.

El [§0.34](tex/capitulos/00-generadores.tex), pp. 76–79, construye las columnas cortas y calcula la pérdida de dimensión por cada diferencia central. El [§0.35](tex/capitulos/00-cadenas.tex), pp. 80–83, muestra por qué un mismo escalar sirve para todos los caracteres auxiliares. El [§0.36](tex/capitulos/00-infinito.tex), pp. 84–86, acota la norma en el infinito y el [§0.37](tex/capitulos/00-divisibilidad.tex), pp. 87–91, obtiene la divisibilidad en los lugares finitos.

El [§0.38](tex/capitulos/00-proyeccion.tex), pp. 92–93, explica por qué la proyección conserva la integridad. El [§0.39](tex/capitulos/00-coordenadas.tex), pp. 94–95, pasa de las coordenadas de Weyl a las de Bessel. El [§0.40](tex/capitulos/00-momentos.tex), pp. 96–102, utiliza los momentos de las traslaciones para acotar la dimensión de la preimagen del §0.22.

El [§0.41](tex/capitulos/00-filas-auxiliares.tex), pp. 103–106, construye las filas que completan la base. El [§0.42](tex/capitulos/00-emparejamiento.tex), pp. 107–108, prueba la integridad de la matriz de emparejamientos. El [§0.43](tex/capitulos/00-inyectividad.tex), pp. 109–113, estudia la inyectividad de los levantamientos y explica por qué la dimensión es la misma en todos los pasos, incluido el caso usado en el §0.40.

Los [§0.44](tex/capitulos/00-volumen-cadena.tex) y [§0.45](tex/capitulos/00-comparacion.tex), pp. 114–117, factorizan el volumen de la cadena y construyen las formas de comparación. El [§0.46](tex/capitulos/00-determinantes.tex), pp. 118–121, calcula las cotas del determinante y de los valores de Hecke. El [§0.47](tex/capitulos/00-familia.tex), pp. 122–125, explica por qué la misma familia de caracteres sirve en ambas estimaciones de altura.

Los [§0.48](tex/capitulos/00-pendientes-locales.tex) y [§0.49](tex/capitulos/00-torsion-simultanea.tex), pp. 126–131, reconstruyen la elección simultánea de un carácter anticiclotómico y sus primeras potencias. Los [§0.50](tex/capitulos/00-ribet.tex) y [§0.51](tex/capitulos/00-operador-ribet.tex), pp. 132–138, explican cómo la longitud de los cociclos controla el denominador de la proyección mediante los operadores de Ribet.

Los [§0.52](tex/capitulos/00-seis-copias.tex) y [§0.53](tex/capitulos/00-jet-indicador.tex), pp. 139–144, reconstruyen el jet de una indicadora con una escala común a todos los primos. Los [§0.54](tex/capitulos/00-cuatro-bloques.tex) y [§0.55](tex/capitulos/00-numero-clases.tex), pp. 145–150, deducen la identidad de los cuatro bloques y siguen las potencias del número de clases hasta la estimación de altura de los cocientes de Hecke.

El [§0.56](tex/capitulos/00-punto-grande.tex) y el [§0.57](tex/capitulos/00-aproximacion-theta.tex), pp. 151–156, explican cómo elegir el punto de evaluación y aproximar un coeficiente no nulo en la identidad. El [§0.58](tex/capitulos/00-aislamiento.tex), pp. 157–159, deduce la separación por rotaciones. El [§0.59](tex/capitulos/00-periodos-productos.tex), pp. 160–164, reconstruye la ortogonalidad de los productos y el argumento de períodos del §0.54.

El [§0.60](tex/capitulos/00-doblamiento.tex), pp. 165–167, reduce el producto de dos levantamientos a una integral. El [§0.61](tex/capitulos/00-serie-rallis.tex), pp. 168–170, obtiene la serie de Rallis y justifica su convergencia absoluta. El [§0.62](tex/capitulos/00-dato-dual.tex), pp. 171–173, explica cómo se aísla el término de la identidad para probar la inyectividad. El [§0.63](tex/capitulos/00-normalizacion-rallis.tex), pp. 174–177, compara las normalizaciones y calcula el exponente del nivel en la fórmula de volumen del §0.44.

El [§0.64](tex/capitulos/00-rigidez.tex), pp. 178–180, prueba la rigidez local de las etiquetas a partir de la compatibilidad en la inercia. El [§0.65](tex/capitulos/00-giros-cubicos.tex), pp. 181–182, reconstruye el reemplazo por giros cúbicos. El [§0.66](tex/capitulos/00-traza-simple.tex), pp. 183–186, explica cómo aplicar la comparación simple a las formas buenas. El [§0.67](tex/capitulos/00-determinantes-firmas.tex), pp. 187–189, deduce la igualdad de dimensiones, multiplicidades y determinantes y vuelve a los §§0.43, 0.44 y 0.47.

El [§0.68](tex/capitulos/00-descensos.tex), pp. 190–192, elige los descensos. El [§0.69](tex/capitulos/00-cuadrado.tex), pp. 193–195, explica por qué basta la primera ley del cuadrado para la inyectividad. El [§0.70](tex/capitulos/00-cuadrado-adjunto.tex), pp. 196–198, deduce la ley adjunta por transformación de Fourier. El [§0.71](tex/capitulos/00-coste-intercambios.tex), pp. 199–202, calcula el coste de los intercambios en el volumen de la cadena y en las filas auxiliares.

Los §§0.72–0.75 revisan las hipótesis y los puntos de aplicación de los resultados citados en las veinte deducciones. El [§0.72](tex/capitulos/00-entradas-analisis.tex), pp. 203–204, trata el análisis y la elección de los datos. El [§0.73](tex/capitulos/00-entradas-columnas.tex), pp. 205–207, sigue las columnas hasta la selección de las traslaciones. El [§0.74](tex/capitulos/00-entradas-levantamientos.tex), pp. 208–210, distingue la igualdad de dimensiones de su positividad. El [§0.75](tex/capitulos/00-entradas-caracteres.tex), pp. 211–213, explica qué debe controlar una misma familia de caracteres.

Los §§0.76–0.79 vuelven desde las veinte deducciones al argumento de los §§0.17–0.26. El [§0.76](tex/capitulos/00-auditoria-escalas.tex) explica qué se conserva al mover la escala y cuándo se elige el nivel. El [§0.77](tex/capitulos/00-auditoria-filas.tex) sigue una misma familia de filas. El [§0.78](tex/capitulos/00-auditoria-gram.tex) distingue los determinantes y el [§0.79](tex/capitulos/00-auditoria-producto.tex) recupera la cota unilateral a partir de las dos alturas.

El [estado del estudio](ESTADO.md) distingue la reproducción formal de H9.12 de las reconstrucciones expositivas de H9.13–80.

</details>

**Historial, 24 de noviembre de 2026:** edición preparada de **26 notas en 336 páginas**. La Nota 26, «Levantamientos locales, filas y control uniforme», desarrolla los levantamientos exactos de cociclos, la comparación de filas con torsión, los invariantes por menores y los núcleos del cambio de coeficientes y de base aritmética. Contiene trece resultados demostrados y seis ejercicios resueltos. Proporciona cotas explícitas para los caracteres negativos y conserva las hipótesis de periodos y del bloque automorfo. La base publicada es la edición de 25 notas, commit `e9251948cf0e4fb8bd1e87654afecddaaf849d3a`. No se ejecutó Lean ni se auditó su clausura transitiva; el cuaderno no certifica GRH.

**Historial, 23 de noviembre de 2026:** se incorpora la **Nota 16, «Torsión integral, complejos y determinantes»**, en [tex/capitulos/16-torsion-integral-complejos-y-determinantes.tex](tex/capitulos/16-torsion-integral-complejos-y-determinantes.tex). El cuaderno contiene **dieciséis notas**. La entrega desarrolla la cota de Gabber, el descenso integral por índice finito y la construcción de un complejo libre para el subgrupo de congruencia de nivel tres. Desde el retracto de Ash y el teorema clásico de bases acotadas demuestra la estimación de torsión de todos los primos con $C_T=20$. La fórmula de la Nota 15 permite entonces $C_K=111$, bajo sus restantes entradas. Contiene doce resultados con prueba y cinco ejercicios resueltos. Los controles y sus alcances se detallan en el [estado del estudio](ESTADO.md#compilación-y-composición).

**A sigue designando el ejemplar de 55 páginas y B, el de 73 páginas.** A93 y B76 se identifican por separado. La revisión de la Nota 12 cotejó A93, §9, pp. 61–62, y B73/B76, §§5.1–5.2, pp. 53–55/54–56. Demuestra que la clase residual del modelo se anula al pasar al módulo divisible con la acción levantada de los mismos caracteres y añade la comparación condicional con un mapa de núcleo controlado. Se conservan los nueve manifiestos Lean anteriores; la Nota 12 no añadió lecturas ni ejecución de Lean.

## Archivos del manuscrito

El documento principal es `main.tex`. La [introducción y fundamentos](tex/capitulos/00-introduccion.tex) abre la sección 0, seguida de la guía de lectura y de las veintiséis notas.

| Archivo | Contenido |
| --- | --- |
| [tex/capitulos/00-introduccion.tex](tex/capitulos/00-introduccion.tex) | Definiciones y resultados fundamentales, pruebas breves, vocabulario aritmético y seis ejercicios con soluciones. |
| `tex/capitulos/00-guia.tex` | Integra la introducción en la sección 0 y añade el alcance, la concordancia de notación, el mapa de estudio de A/B, el complemento C y la guía de cotejo de A93. |
| `tex/capitulos/01-sumas-y-transformadas.tex` | Suma suavizada, transformada de Mellin, regularización y residuos. |
| `tex/capitulos/02-proyecciones-y-denominadores.tex` | Proyección racional que introduce denominadores y lema local sobre longitudes. |
| `tex/capitulos/03-criterio-unilateral-de-ventanas.tex` | Criterio analítico completo: desigualdad unilateral, colas del núcleo, selección de polos, Cauchy y contradicción. |
| `tex/capitulos/04-identidad-de-caracteres.tex` | Ortogonalidad, inercia, cancelación exacta, ejemplo local y selección finita de caracteres. |
| [tex/capitulos/05-marcos-y-pendientes.tex](tex/capitulos/05-marcos-y-pendientes.tex) | Operadores de Gram, desigualdad de codimensión, normalización de pendientes, cortes de Harder–Narasimhan y transferencia de la media. |
| [tex/capitulos/06-periodos-y-torres-theta.tex](tex/capitulos/06-periodos-y-torres-theta.tex) | Torres, periodos bilineales, mínimo espectral, ideales fraccionarios, costes de índice y rango, Cauchy, gamma y balance del término principal. |
| [tex/capitulos/07-geometria-evaluaciones-y-marcos.tex](tex/capitulos/07-geometria-evaluaciones-y-marcos.tex) | Pendientes por componentes y cubiertas, recorte ortogonal, interpolación y Gram, correlaciones y defectos colectivos del marco. |
| [tex/capitulos/08-cohomologia-y-denominadores.tex](tex/capitulos/08-cohomologia-y-denominadores.tex) | Longitudes, congruencias, cociclos y torcidos; dualidad, dos cotas de torre, capa fija, selección de ventana y paso de finitud a sumabilidad. §8.17 incorpora C para explicar el mecanismo de las torres. |
| [tex/capitulos/09-parametros-y-ventanas-comunes.tex](tex/capitulos/09-parametros-y-ventanas-comunes.tex) | Presupuesto normalizado, equilibrio de raíz cuadrada, extracción de caracteres, absorción de constantes, cuantificadores y reescalamiento a una ventana común. |
| [tex/capitulos/10-primos-auxiliares-y-control-uniforme.tex](tex/capitulos/10-primos-auxiliares-y-control-uniforme.tex) | Congruencias y módulo creciente, segundo momento con clase excepcional, control maximal, conductores primitivos, selección sucesiva de primos, cola y escala delgada, con entradas analíticas explícitas. |
| [tex/capitulos/11-representaciones-de-galois-y-compatibilidad-local.tex](tex/capitulos/11-representaciones-de-galois-y-compatibilidad-local.tex) | Polarización, pesos y condiciones locales; extracción de sumandos, trazas, prolongaciones y pegado cuadrático, con ampliación a toda la familia y transporte en lugares descompuestos. |
| [tex/capitulos/12-congruencias-de-Hecke-reticulos-y-Selmer.tex](tex/capitulos/12-congruencias-de-Hecke-reticulos-y-Selmer.tex) | Congruencias de Hecke y denominadores exactos, retículos estables, cociclos y cambio de coeficientes, condiciones de Selmer, Bockstein y comparación condicional con núcleo controlado. |
| [tex/capitulos/13-de-congruencias-a-selmer.tex](tex/capitulos/13-de-congruencias-a-selmer.tex) | Congruencias de traza y determinante, retículo de rango dos, clase de anulador exacto, condiciones locales y ejemplo aritmético en el primo 37; nueve resultados demostrados y cinco ejercicios resueltos. |
| [tex/capitulos/14-finitud-y-control-uniforme.tex](tex/capitulos/14-finitud-y-control-uniforme.tex) | Finitud clásica y presupuesto exacto, corrección local acotada, menores y torsión, compacidad, crecimiento por capas y suma factorial de torcidos; diez resultados y cinco ejercicios resueltos. |
| [tex/capitulos/15-cota-cuantitativa-de-la-capa-fija.tex](tex/capitulos/15-cota-cuantitativa-de-la-capa-fija.tex) | Bockstein, conteo homológico, caracteres de clases, interpolación integral, detección y cancelación; cota cuantitativa condicionada, catorce resultados y cinco ejercicios resueltos. |
| [tex/capitulos/16-torsion-integral-complejos-y-determinantes.tex](tex/capitulos/16-torsion-integral-complejos-y-determinantes.tex) | Saturación y Gabber, descenso integral, congruencia de nivel tres, coordenadas y celdas, cota de torsión en todos los primos y precisión sobre el umbral de Soulé; doce resultados y cinco ejercicios resueltos. |
| [tex/capitulos/17-rango-homologico-estabilidad-y-ciclos.tex](tex/capitulos/17-rango-homologico-estabilidad-y-ciclos.tex) | Rango homológico filtrado, estabilidad integral y realización de ciclos. |
| [tex/capitulos/18-clases-unidades-y-cancelacion.tex](tex/capitulos/18-clases-unidades-y-cancelacion.tex) | Grupos de clases, unidades y cancelación de la altura. |
| [tex/capitulos/19-transporte-selmer-y-extension-auxiliar.tex](tex/capitulos/19-transporte-selmer-y-extension-auxiliar.tex) | Transporte hacia Selmer, condiciones locales y extensión auxiliar. |
| [tex/capitulos/20-cohomologia-finita-y-evaluaciones-normalizadas.tex](tex/capitulos/20-cohomologia-finita-y-evaluaciones-normalizadas.tex) | Cohomología de grupos finitos y evaluaciones normalizadas. |
| [tex/capitulos/21-detectores-reales-y-separacion-por-pesos.tex](tex/capitulos/21-detectores-reales-y-separacion-por-pesos.tex) | Detectores reales de homología impar y separación por pesos. |
| [tex/capitulos/22-sobreyectividad-y-operadores-de-hecke.tex](tex/capitulos/22-sobreyectividad-y-operadores-de-hecke.tex) | Sobreyectividad de formas invariantes y operadores de Hecke. |
| [tex/capitulos/23-alturas-particiones-y-reduccion-aritmetica.tex](tex/capitulos/23-alturas-particiones-y-reduccion-aritmetica.tex) | Alturas, particiones de la unidad y reducción aritmética. |
| [tex/capitulos/24-estabilidad-homologica-integral.tex](tex/capitulos/24-estabilidad-homologica-integral.tex) | Estabilidad homológica integral sobre dominios de Dedekind. |
| [tex/capitulos/25-comparacion-integral-theta-y-defecto-aritmetico.tex](tex/capitulos/25-comparacion-integral-theta-y-defecto-aritmetico.tex) | Defectos de proyección, filtración, ideales de Hecke, compresión de presentaciones, módulos de columnas, condiciones locales y normalización del presupuesto theta. |
| [tex/capitulos/26-levantamientos-locales-filas-y-control-uniforme.tex](tex/capitulos/26-levantamientos-locales-filas-y-control-uniforme.tex) | Levantamientos exactos, presentación de filas, torsión, invariantes y Bockstein, restricción aritmética y presupuesto uniforme. |
| `tex/referencias.tex` | Referencias A/A93/B/B76/C, código consultado, bibliografía clásica —incluidos Ribet, Weibel, Milne y el alcance de las cotas de Soulé— y estado matemático de esta entrega. |
| [tex/concordancia.tex](tex/concordancia.tex) | Comparación de los dos recorridos, notación y alcance de los cinco enunciados. |

El [PDF integrado](pdf/notas-hipotesis-riemann.pdf) reúne las 26 notas en **533 páginas**. La Nota 26 ocupa las pp. 510–524 y las fuentes y el estado, las pp. 525–530. La concordancia final ocupa las pp. 531–533. La auditoría ocupa las pp. 214–221. Los §§0.72–0.75 reúnen 28 entradas de lectura sobre D01–D20.

**Historial:** la edición de la Nota 16 contenía 200 páginas.

## Contribuir

Puedes abrir una [issue](https://github.com/lachenmann/riemann-notas/issues) para plantear una pregunta o señalar una posible corrección, y una [pull request](https://github.com/lachenmann/riemann-notas/pulls) para proponer un cambio. Son especialmente útiles las justificaciones de pasos omitidos, los ejemplos que aclaren una construcción y los cotejos precisos entre las fuentes y Lean.

Indica el archivo, la proposición o ecuación afectada, el razonamiento y la fuente utilizada. La [guía de contribución](CONTRIBUTING.md) explica cómo mantener la notación, los cuantificadores y el alcance de cada comprobación.

## Compilar

Se necesita una instalación de TeX Live o equivalente que incluya pdfLaTeX, `latexmk` y los paquetes declarados en `tex/preambulo.tex` y `main.tex`. La bibliografía está incorporada en el documento y no requiere Biber.

Desde la raíz del proyecto:

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=build main.tex
```

El resultado es `build/main.pdf`. También puede ejecutarse `make pdf`. Para actualizar la copia de lectura, después de revisar el resultado, se utiliza `make entrega`.

En Overleaf puede importarse el ZIP del proyecto y seleccionarse `main.tex` como documento principal, con pdfLaTeX como compilador.

## Organización del trabajo

La versión revisada está en `main.tex`, `tex/` y el PDF de lectura. Los borradores personales en Markdown se mantienen en un cuaderno externo y se incorporan manualmente después de revisar el argumento, las hipótesis y las referencias. Las contribuciones se realizan sobre los archivos de este repositorio.

[ESTADO.md](ESTADO.md) recoge el avance y el punto de reanudación. [REGISTRO.json](REGISTRO.json) conserva la identificación de las fuentes, los manifiestos del cotejo y el historial de los controles realizados.

## Fuentes

**A.** *Dirichlet L-functions and the critical line*, ejemplar de 55 páginas recibido como `riemann_hypothesis.pdf`. La portada del ejemplar no identifica un autor.

**A93.** *Dirichlet L-functions and the critical line*, [versión larga de 93 páginas](https://www.ulam.ai/research/rh-long.pdf), ejemplar `295153115a03` consultado el 23 de noviembre de 2026. El archivo de ULAM la vincula a la misma exposición que A55; reorganiza capítulos y añade lemas y explicaciones. La portada no identifica autor ni fecha. Se conserva como ejemplar separado, con una [tabla de correspondencias](fuentes/README.md#a93-versión-larga-y-guía-de-cotejo).

**B.** Robin Zhang, *A preliminary note on Alpöge’s proposed proof of the generalized Riemann hypothesis*, 21 de noviembre de 2026, ejemplar de 73 páginas recibido como `GRH note.pdf`.

**B76.** Robin Zhang, mismo título, 22 de noviembre de 2026, ejemplar de 76 páginas y SHA-256 `3bd82fa3d242fe473cb371cbab0a8d211cb7dd05f72ba2db1b4c4ef8f27478a3`. La Nota 12 utiliza el [cotejo localizado de §§5.1–5.2](fuentes/README.md#b76-cotejo-localizado-para-la-nota-12), conservando las citas anteriores de B73.

**C.** riemann-rev, *Twisted cokernels in a cyclotomic tower*, «Deformalization 1», 22 páginas. [PDF de consulta](https://nasqret.github.io/riemann-rev/digests/tower-bound.pdf); ejemplar `c054c66c84bc` consultado el 23 de noviembre de 2026. Se incorpora como complemento de la Nota 8. Su concordancia remite a `Deicyde/riemann-hypothesis@40e56bab026552e089d7afcfeff08d2defb9c005`, mientras los siete cotejos existentes al incorporar C conservaron la revisión de CocoSgt indicada abajo.

Los enlaces de consulta son el [PDF de A](https://www.ulam.ai/research/riemann_hypothesis.pdf) y el [PDF de B en la web de Robin Zhang](https://www.ihes.fr/~rzhang/files/GRH%20note.pdf). [fuentes/README.md](fuentes/README.md) identifica los ejemplares mediante sus hashes. **Las citas de B conservan el ejemplar de 73 páginas del 21 de noviembre.** B76 se incorpora como fuente separada de la Nota 12 para los pasajes cotejados de §§5.1–5.2, pp. 54–56; queda pendiente una comparación íntegra de ambas versiones.

La introducción utiliza además la DLMF y textos de Sutherland, Kedlaya, Vaughan y Milne. La Nota 5 añade referencias a Grayson y Bost para la filtración aritmética y las desigualdades de pendientes. La Nota 6 incorpora Gan y Gan–Qiu–Takeda para las convenciones theta y las fórmulas de producto interno. La Nota 7 incorpora Moriwaki y Demailly como antecedentes de volumen aritmético y extensión holomorfa. La Nota 8 añade Stacks para la aditividad de longitudes, Milne para la dualidad global y Ferrero–Washington para la anulación clásica del invariante de Iwasawa. Los datos especializados y las constantes de la propuesta se distinguen de esos resultados clásicos. La Nota 11 añade Chenevier–Harris y Sorensen como antecedentes acotados de existencia y descenso. La Nota 13 añade [Ribet (1976), pp. 151–155](fuentes/README.md#nota-13-de-las-congruencias-a-selmer-construcción-y-condiciones-locales), para la entrada residual y su condición local en el ejemplo del primo 37. La Nota 14 añade [Weibel y los localizadores de comparación cohomológica](fuentes/README.md#nota-14-finitud-y-control-uniforme-de-las-longitudes-cohomológicas), junto con las precisiones de menores y Nakayama. La Nota 15 añade [Milne para Minkowski y Chebotarev y Soulé para el alcance de las cotas de torsión](fuentes/README.md#nota-15-cota-cuantitativa-de-la-capa-fija). La Nota 16 añade [Bayer-Fluckiger–Emery–Houriet para la geometría, y Brown y Weibel para el descenso homológico](fuentes/README.md#nota-16-torsión-integral-complejos-y-determinantes). La [bibliografía de fundamentos](fuentes/README.md#bibliografía-de-fundamentos) reúne los antecedentes del cuaderno.

**Código de la guía inicial.** La reconstrucción de H9 sigue la [edición compacta de lsernau/grh-lean](https://github.com/lsernau/grh-lean/tree/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src). El registro distingue el control formal de H9.12 del cotejo textual posterior.

**Código de las notas.** Se utiliza el espejo `CocoSgt/riemann-hypothesis-lean`, fijado en la revisión `7cbf7a0c32fca1badf05931879a37c3f8a2b03b4`. La nota de ventanas distingue `PoleData`, `WindowHypU` y el teorema `landau_window`; desarrolla también el corolario que parte de una cota puntual. La nota de caracteres coteja `ch_balance`, la interpretación de `primVal` y los pasos de selección que enlazan con la combinación retenida. La Nota 5 coteja `FrameLA1`, `frame_linear_algebra_first`, `TheoremFSharp` y `frame_theorem_sharp`, con atención a las normalizaciones, los pesos de rango y los casos límite. La Nota 6 añade el descenso del periodo, el mínimo espectral y los puentes de racionalidad, Bessel y transporte del mismo mapa con sus retículos y métricas. La Nota 7 distingue las entradas geométricas de las pruebas de descenso, recorte, interpolación y compresión del marco; su manifiesto delimita 19 lecturas completas y cuatro selectivas. La Nota 8 coteja `SecondBound`, la aplicación de `LemmaK` mediante `point`, la selección `window1` y el paso `vvRecord` que proporciona finitud y sumabilidad antes de usar `LinkN`. Sus 34 lecturas completas y dos selectivas conservan los límites de los ensamblajes condicionados. La Nota 9 conserva el presupuesto de traza de `ErrWindows`, el orden de elección de constantes y familias en `ChCore` y `TopWin`, la entrada analítica `PairEx` y el transporte de ventanas en `WinPairs`. Sus 26 lecturas completas y dos selectivas distinguen las pruebas de ensamblaje de la existencia de los datos. Los manifiestos documentan los archivos recuperados, sus hashes y el alcance de cada lectura. No se compiló ni ejecutó código Lean en estos cotejos, ni se comparó todo el espejo con la distribución original.

La **Nota 10** añade la [octava lectura localizada](fuentes/README.md#código-lean-utilizado-en-la-nota-de-primos-auxiliares-y-control-uniforme): **34 archivos, 28 leídos completos y seis selectivamente, con 3704 líneas leídas**. Distingue la definición de `PairEx` en `PairGood` del teorema productor `QH.pairEx`, cuya prueba se leyó; el recorrido depende de entradas importadas cuya clausura no se auditó. El argumento diádico de `BadShare` proporciona control simultáneo, pero su estimación y su prueba no son una transcripción del Lema 5.2 de A93. La reducción al carácter primitivo precede a su uso en las sumas: la coincidencia con un carácter de módulo mayor solo se afirma sobre unidades, y el producto de caracteres primitivos de conductores coprimos proporciona la identidad global requerida por `BoxOfS`. La reconstrucción conserva como entradas los resultados uniformes sobre progresiones, regiones libres de ceros, densidad de ceros, colas y fórmula explícita.

El noveno cotejo, `lean_source_review_galois`, registra **36 archivos: 32 lecturas completas y cuatro selectivas, con 3299 líneas leídas**. Distingue las interfaces de sus productores, la igualdad eventual de trazas de `IndexTwoPatch.main` de las isomorfías de `ResInjective`, y las leyes locales fuertes calificadas por `Good`. La prueba expositiva por clausuras de Zariski y la prueba Lean por caracteres de la representación adjunta siguen rutas distintas. Los hashes Git de los 36 archivos coinciden; no se ejecutó Lean ni se auditó la clausura completa de dependencias.

Para la Nota 16 se realizó una búsqueda exploratoria de `ExponentLe` en GitHub, limitada a nombres, rutas y fragmentos de importaciones. Este bloque no incorpora un nuevo cotejo de declaraciones ni una ejecución de Lean; no se recuperaron archivos completos y se conservan los nueve manifiestos anteriores. El [estado del estudio](ESTADO.md#cotejo-con-a-a93-b-c-y-lean) delimita este alcance.

La **Nota 25** añade un [cotejo de la comparación integral theta](fuentes/README.md#nota-25-comparación-integral-theta): 27 archivos Lean leídos completos y diez selectivamente, en la misma revisión fijada. El inventario distingue otros 27 archivos descargados sin cotejo sustantivo registrado. Las pruebas de retículos, ideales y presentación se exponen en la nota; la producción uniforme de los datos locales conserva sus entradas. Se registran los hashes, localizadores e hipótesis en `REGISTRO.json`.

La **Nota 26** añade el [cotejo de levantamientos locales, filas e invariantes](fuentes/README.md#nota-26-levantamientos-locales-filas-y-control-uniforme): 23 archivos únicos, con 15 lecturas completas, siete selectivas y una de cabecera e inventario; 4206 líneas registradas sin duplicarlas. Las pruebas de invariantes, núcleos y restricción se desarrollan en la nota. Se conservan las hipótesis cristalinas, la condición no ramificada del productor de columnas y la entrada independiente de filas.

Las referencias A/A93/B/B76/C utilizan las páginas impresas y los números de sección, resultado o ecuación de esos ejemplares. Este cuaderno es material de estudio propio; el cotejo local de algunos pasos no constituye una auditoría completa del desarrollo Lean.

## Continuar el trabajo

El [estado del estudio](ESTADO.md) registra el cierre editorial H9.80. La [Nota 26](tex/capitulos/26-levantamientos-locales-filas-y-control-uniforme.tex) distingue las condiciones de (26.32) de las cotas deducidas en (26.33).

El desarrollo aritmético pendiente debe realizar los certificados de la Nota 26 en la familia theta variable: una ventana compatible de saltos y bases locales, los retículos matriciales y las condiciones de periodos de las filas, y menores de valoración controlada en el bloque automorfo. Debe mantener las cotas de separadores, generadores, grados y pérdidas auxiliares al variar la torre. La Nota 26 ya demuestra las consecuencias algebraicas y cohomológicas de esos datos; su realización uniforme sigue siendo el paso especializado pendiente. La cota de capa fija $C_K=111$ conserva su alcance y sus hipótesis.

Las instrucciones de edición del proyecto están en [AGENTS.md](AGENTS.md).
