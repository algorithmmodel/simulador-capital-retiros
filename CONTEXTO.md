# Simulador de capital y retiros — contexto del proyecto

Documento de traspaso. Léalo antes de tocar `index.html`.

---

## 1. Reglas de trabajo (no negociables)

- **Tratar de "usted".** Nunca "vos" ni "tú".
- **No escribir ni modificar código sin un "OK" explícito.** Proponer primero, esperar confirmación, después ejecutar.
- **Accesibilidad:** requisito de baja visión. Tipografía grande y alto contraste. **Prohibido texto o números chicos en gris apagado**, que era el problema real detrás de la regla vieja. El color nunca es la única señal: las líneas de los gráficos se distinguen además por el trazo (continuo, rayado, punteado).
- **El diseño es de fondo oscuro.** Decidido por Omar el 31 de diciembre de 2026 y hecho ese día. Reemplaza a la regla anterior, que decía "el diseño es de fondo claro, no proponer tema oscuro": Omar la revocó expresamente ("esa regla de fondo negro y gris no corre más"). Los secundarios son **claros** (`--ink-2:#B4B4BE`), no grises oscuros: sobre negro, un gris apagado no se lee. Contornos en dos niveles, `--line:#4D4D5A` para tarjetas y `--line-fuerte:#6A6A79` para lo que se toca o se escribe; el `#32323C` original se perdía contra el fondo. Título en dorado (`--dorado:#E3B341`), títulos de sección en blanco. Botones en píldora, borde fino, y relleno de color **solo** en la acción principal.
- **Sin dependencias externas.** Ni CDN, ni npm, ni build. Un archivo HTML autocontenido que se abre en Safari iOS y se publica tal cual en GitHub Pages.
- **Objetivo de uso:** iPhone (Safari) y Mac. La UI se diseña primero para pantalla angosta.

---

## 2. Qué es esto

Un simulador de horizonte financiero: capital inicial, aportes posteriores, retiros semestrales indexados por inflación, y un objetivo de capital final. Responde dos preguntas:

1. ¿Cuánto puedo retirar por semestre sin bajar del capital final que quiero dejar?
2. ¿Cuál es la probabilidad de que ese plan sobreviva?

Nació como reemplazo de un script de Scriptable para iOS que tenía varios bugs: el IIFE sin cerrar, aportes hardcodeados a los semestres 3/5/7 (se sumaban al capital invertido aunque el horizonte fuera menor a 4 años), y un criterio de sostenibilidad que comparaba capital real final contra capital nominal invertido.

---

## 3. Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | La aplicación completa. Corre tres modelos con los mismos datos: CAGR fijo, backtest histórico y Monte Carlo. |
| `CONTEXTO.md` | Este documento. |

**Hay un solo archivo, y se llama `index.html` porque es lo que GitHub Pages sirve por defecto.** No renombrarlo.

Hasta el 1 de agosto de 2026 hubo dos archivos: `index.html` era la v1 (solo el modelo determinístico) e `indexV2.html` agregaba el backtest y el Monte Carlo. Se unificaron en uno. La v1 aportó, y hay que conservar: el KPI grande de retiro sostenible, el gráfico de evolución del capital (nominal vs real), la lectura del estado en dólares ("sobran / faltan / capital agotado en"), las filas de total retirado y los dos multiplicadores, y el aviso al pasar de 30 años. Todo eso está marcado como "CAGR fijo" en la UI, porque son lecturas del modelo determinístico.

---

## 4. El motor

Es el contrato central del proyecto. Antes estaba duplicado en los dos archivos y había que mantener las dos copias sincronizadas a mano; ahora hay una sola. Los tres modelos lo llaman con los mismos datos: lo único que cambia es quién arma el array de retornos y cuántas veces se llama.

```js
simular(cfg, set, escala) -> {
  serie, finalNominal, finalReal, totalRetirado, totalAportado,
  agotado, pAgot, rv, tes, baa
}
```

- `set` trae **los tres activos y el nivel de precios**: `{rv, tes, baa, acum}`, cada uno un array de un retorno por semestre. Antes era un solo array de retornos. Esto es lo que permite el backtest y el Monte Carlo sin reescribir el motor: solo cambia quién arma los arrays y cuántas veces se llama.
- `escala` multiplica todos los montos de retiro (el base y los ajustes puntuales). Sirve para la búsqueda del retiro sostenible: escala la forma del plan sin deformarla.
- **Las funciones de sostenibilidad devuelven el factor de escala, no un monto.** Hay que multiplicar por `cfg.retBase`. Ya fue un bug una vez; no repetirlo.
- `orden` es una variable global: `"A"` = aporte → crecimiento → retiro (más favorable), `"B"` = aporte → retiro → crecimiento.

### Las dos reglas de la cartera

Decididas por Omar el 31 de diciembre de 2026, las dos medidas antes de aprobarse. **No cambiarlas sin volver a medir.**

1. **Cada monto que entra se invierte con su propio reparto, y nunca se vende para rebalancear.** El capital inicial lleva `capTes` y `capBaa`; cada aporte lleva los suyos (`pctTes`, `pctBaa`, en su propia fila de la pantalla). Lo que falta para 100 va a acciones. El motor **no persigue ninguna mezcla objetivo**: la proporción que termina teniendo la cartera es la consecuencia de esos repartos, no una meta. Hubo antes una senda de planeo (un porcentaje de hoy, otro al retiro, interpolado) y Omar la descartó: "el motor solo debe hacer simulaciones con los porcentajes que propongo, no debe hacer cálculos extraños".
2. **El retiro sale de los tres activos a la vez, en la proporción en que estén.** Un retiro del 3% de la cartera saca el 3% de cada activo, así que el retiro **no cambia la forma de la cartera**. Cuesta capital contra sacar de los bonos primero —en el escenario de referencia, $986.145 de mediana, un 12%— y Omar lo eligió sabiendo el número, porque quería que las proporciones no se movieran.

**Se eliminó la reposición de la reserva vendiendo acciones.** Medido sobre las 79 ventanas: no mejoraba ni una sola y hundía 1965 y 1966 (de 77/79 a 79/79 de éxito al sacarla, y la mediana del capital final subía de $1.661.714 a $2.206.938). El motivo es que obligaba a comprar bonos justo cuando la inflación de los setenta los destruía. **No reponerla.**

### Paso temporal

Todo es **semestral**. Las tasas anuales se parten en mitades geométricas: `(1+r)^0.5 - 1`. Esto vale tanto para el retorno como para la inflación.

### Inflación

`acum` es un array de `n+1` posiciones con el nivel de precios semestre a semestre: `acum[0] = 1` y `acum[i]` son los precios en el semestre `i`. El motor lo usa para dos cosas: indexar el retiro (`base * acum[i]`, porque el retiro se carga en dólares de hoy; ver sección 7) y deflactar el capital (`cap/acum[i]`). Antes eran dos `Math.pow(1+is, ...)`, que solo funcionaban con inflación fija; con inflación constante el array da exactamente el mismo número, verificado contra los siete valores de referencia.

Esto es lo que permite elegir, con un selector en la pantalla de carga, si el backtest y el Monte Carlo usan **la inflación constante que cargó el usuario** (opción por defecto) o **el IPC real de cada año**. El modelo de CAGR fijo usa siempre la constante. En Monte Carlo el bootstrap sortea **índices de año**, no retornos sueltos, así que el retorno y la inflación que entran a una corrida son los del mismo año: eso conserva la correlación entre inflación alta y retorno malo, que es justamente lo que hace peligrosas a las ventanas de los años setenta.

Un retorno anual histórico se convierte en dos semestres iguales (`aSemestral`). Es un supuesto: en la realidad el año no se reparte parejo. Está documentado en la app y hay que mantenerlo visible si se cambia algo.

---

## 5. Los tres modelos

| Modelo | Cómo arma `retornos` |
|---|---|
| CAGR fijo | `setConstante(cagr, anios)` — el mismo número en los 2n semestres. |
| Backtest histórico | `ventanasHistoricas(anios)` — cada ventana consecutiva de la serie real. Con 98 años (1928–2025) y horizonte 20 salen 79 ventanas. |
| Monte Carlo | `setsMonteCarlo(anios, corridas, bloque, seed)` — bootstrap por bloques: toma tramos consecutivos al azar (con wrap-around) para conservar la autocorrelación. |

### Serie de datos

`SERIE` = retornos totales anuales del S&P 500 con dividendos reinvertidos, 1928–2025, en porcentaje. `ANIO0 = 1928`. CAGR implícito de la serie: 10,03%.

**La serie tiene dos tramos y conviene saberlo.** Verificada contra NYU Stern (Damodaran) el 2 de agosto de 2026: los 88 años de 1928 a 2015 coinciden con esa fuente al segundo decimal. Los 10 años de 2016 a 2025 **no** coinciden: son los retornos totales publicados del índice (18,40% en 2020, 28,71% en 2021, −18,11% en 2022, 26,29% en 2023, 25,02% en 2024, 17,88% en 2025), y Damodaran, que reconstruye la serie con su propio método, da entre 0,07 y 0,38 puntos menos en cada uno de esos años (17,78% en 2025).

Los valores que están en el archivo son los correctos para este proyecto, porque son los que replica un ETF como SPY. Se midió el efecto de la diferencia: mueve el capital final de las ventanas que llegan hasta 2016–2024 entre 0,2% y 1,5%, y no cambia ninguna conclusión —ni la tasa de éxito, ni el retiro sostenible, ni la mediana, ni cuáles son las peores ventanas—, porque las ventanas críticas (1928 y 1929) están en el tramo que coincide. **No "corregir" esos años hacia los de Damodaran creyendo que están mal.**

`SERIE_CPI` = inflación anual de EE.UU. en el mismo período y en el mismo orden, calculada como variación diciembre a diciembre sobre la serie CPIAUCNS de FRED (Reserva Federal de St. Louis). `SERIE_CPI[k]` es la inflación del año en que el mercado rindió `SERIE[k]`; **el orden tiene que seguir emparejado**. Acumula 18,7x en los 98 años: 3,04% anual.

### Cómo agregar un año nuevo

Se hace una vez por año, en enero o después. Son dos números y nada más: el año final que aparece en todos los textos se calcula solo (`ANIO_FIN`, `PERIODO`).

1. **Retorno total del S&P 500 del año**, cierre a cierre, con dividendos. Tiene que ser la serie publicada del índice, no la de Damodaran (ver arriba). La tabla anual de la página de Wikipedia del S&P 500 usa ese criterio y coincide al segundo decimal con 2021–2024. **Cruzarlo** con el retorno de precio cierre a cierre de la serie `SP500` de FRED: la diferencia tiene que dar un dividendo razonable, entre 1,2 y 2 puntos. 2025 se cargó así: 16,39% de precio (FRED: 5.881,63 → 6.845,50) más 1,49 de dividendos = 17,88%.
2. **Inflación del año**, diciembre contra diciembre, de la serie `CPIAUCNS` de FRED. 2025: 315,605 → 324,054 = 2,68%.
3. Agregar cada número **al final** de `SERIE` y `SERIE_CPI`. Las dos listas tienen que quedar del mismo largo.
4. Recalcular y reemplazar las tablas de referencia de la sección 9, porque suma una ventana y el Monte Carlo sortea sobre un conjunto distinto. Los valores del modelo de CAGR fijo **no** tienen que moverse: si se mueven, se tocó otra cosa.

**Ojo:** son retornos *totales*, no de precio. Circulan tablas de retornos anuales que son de precio (2024 +23,31% en vez de +25,02%). No mezclar las dos.

### Búsqueda del retiro sostenible

`sostenibleNivel(cfg, sets, objetivo, nivel)` hace bisección sobre `escala` buscando el mayor retiro que sobrevive en al menos `nivel` de los casos. La tasa de éxito es monótona decreciente en la escala, así que la bisección es válida.

**Crítico:** los paths (`sets`) se generan **una sola vez** antes de bisecar. Si se regeneraran en cada iteración, el ruido rompería la monotonía y la búsqueda no convergería. Monte Carlo usa semilla fija (`20260801`) con un LCG para que los resultados sean reproducibles.

La bisección hace **22 pasos**, no 40. Sobre un rango que arranca en `[0, hi]` con `hi` de un dígito, 22 pasos dejan un error de menos de un centavo, y la tasa de éxito es una función escalonada cuyo escalón más chico con 1.000 corridas es de una décima de punto: más pasos no mueven el resultado. Verificado: 40 y 22 pasos dan el mismo número, y 22 tarda 45% menos. La búsqueda determinística hace 34 pasos por el mismo motivo.

Si se sube a 5.000 corridas conviene mover el cálculo a un Web Worker.

---

## 6. Criterio de éxito

Una corrida es exitosa si **no se agotó el capital y el capital final nominal llega al objetivo**. Está en la función `exitoso(s, objetivo)`, y **las tres búsquedas de retiro sostenible tienen que usarla**. No alcanza con mirar `finalNominal`: con el objetivo en 0% la comparación se vuelve siempre verdadera y un plan que funde el capital antes de tiempo pasa como sostenible. Era un bug real del modelo determinístico (reportaba $48.000 con los defaults, contra $43.258 que es el valor correcto).

El objetivo es un porcentaje del capital total invertido (nominal), configurable con slider de 0% a 100%. Preservar el 100% nominal es el techo del slider, y 0% significa que se puede consumir todo el capital dentro del horizonte.

**Advertencia que debe seguir visible en la UI:** el objetivo se define en términos nominales, pero preservar el 100% nominal a 20 años con 3% de inflación equivale a conservar solo ~55% del poder adquisitivo. La app muestra las dos lecturas al lado del slider. No sacar eso.

---

## 7. Cosas resueltas que no hay que volver a romper

- **`window.print()` no sirve.** Está bloqueado en vistas incrustadas. Hay un generador de PDF escrito a mano (`construirPDF`) que arma el archivo byte a byte: objetos, xref, offsets. Sin librerías. Validado con un lector real de PDF. Fuentes Helvetica/Helvetica-Bold con WinAnsiEncoding; el texto pasa por `latin1()` que reemplaza caracteres fuera de Latin-1.
- **Slider trabado en iOS.** El `range` necesita `touch-action: none`, si no el arrastre lo captura el scroll de la página. Además el thumb es de 34px y hay un campo numérico y botones −/+ como alternativa. No quitar ninguna de las tres vías.
- **Etiquetas de dos líneas desalineaban los campos.** Resuelto con `display:flex; flex-direction:column` en los items de grid y `margin-top:auto` en el input.
- **Compartir** usa `navigator.share()` con cadena de respaldo: clipboard API → `execCommand` → textarea visible para copiar a mano. Siempre da respuesta visible.
- **Nomenclatura de tasas.** Se muestran las cuatro por separado y con nombre completo: retorno nominal anual, inflación anual, retorno real anual (Fisher), retorno nominal semestral, inflación semestral. Antes decía solo "Tasa semestral" al lado del retorno real y se leía como contradicción. No volver a abreviar.
- **El gráfico de trade-off (retiro sostenible vs objetivo de legado) fue eliminado a pedido.** No reponerlo sin que lo pida.
- **Los retiros se cargan en dólares de hoy.** Desde el 13 de septiembre de 2026. El monto del retiro y el de cada ajuste se interpretan como poder de compra actual, y en cada semestre sale `monto * acum[i]`: lo que hoy son 90.000 llevado por la inflación hasta ese semestre. Antes el monto se tomaba en dólares del momento del primer retiro y la indexación arrancaba ahí, lo cual era una incoherencia —se suponía inflación para los años posteriores al primer retiro pero no para los anteriores— y además engañaba: con el primer retiro a tres años, "90.000" compraba lo que hoy compran 82.364. La interfaz lo dice con la expresión "poder de compra actual" (ver el punto siguiente) y muestra, en el resultado y en el pie de cada modelo, cuánto sale efectivamente de la cuenta en el primer retiro. Los retiros sostenibles también quedan en poder de compra actual, en la misma moneda que el retiro planteado, así que la comparación es directa. La tabla semestre a semestre y el total retirado siguen en nominal, porque muestran los dólares que efectivamente salen de la cuenta. **No volver a indexar desde el primer retiro.**
- **"Poder de compra actual", no "de hoy".** Implementado el 13 de septiembre de 2026 a pedido de Omar. Se descartó "actual" solo porque en finanzas "valor actual" es el monto descontado a una tasa de interés, y acá solo se descuenta inflación; se descartó "real" por menos claro. La frase es larga y **no se repite en cada rótulo** —probado sobre un dibujo: parte los rótulos en dos o tres renglones y desalinea los números—; va una sola vez por lugar: la ayuda del campo de retiro ("En poder de compra actual."), la de los ajustes ("También en poder de compra actual."), una franja arriba de las tarjetas de modelos y de las de capital final, y la leyenda chica debajo de cada capital final. Los rótulos quedan cortos: "Retiro semestral (USD)", "Nuevo retiro USD", "Retiro sostenible", "Su retiro", "Retiro máximo".
- **Objetivo de capital final en dólares.** Implementado el 13 de septiembre de 2026. El deslizante sigue siendo el valor por defecto; debajo hay un campo "Objetivo en USD (opcional)". **Si el campo tiene valor, manda ese; si está vacío, manda el deslizante** (`objetivoVigente()`). Existe porque el deslizante va de 5 en 5 y un objetivo concreto no se podía fijar: $100.000 sobre $3.530.000 es 2,8%. La lectura debajo del deslizante dice cuál de los dos está vigente, y el porcentaje que se muestra en resultados, resumen, PDF y comparación es el efectivo (`pctTxt`, con un decimal cuando viene del monto). Verificado con el escenario de la captura: con $100.000 los máximos pasan a 192.848 / 91.672 / 91.650 y el plan aprueba los dos modelos (97,5% y 95,4%); al vaciar el campo vuelve el 20%.
- **Pie de las tarjetas de los modelos.** Implementado el 13 de septiembre de 2026, aprobado sobre un dibujo. Reemplaza al "Capital requerido para retirar…". Dos renglones: *"En Año 3 / S1 sale: $93,552"* —el retiro sostenible de ese modelo llevado por la inflación cargada hasta el primer retiro, en azul— y *"Faltan $126,414 de capital"* o *"Sobran…"*, grande, en rojo o verde. El cálculo del sobra/falta sigue siendo `invertido − invertido × retiro / sostenible`, válido porque el motor es lineal en los montos. Las celdas de arriba son **una grilla de 2×2** —rótulos en la primera fila, números en la segunda— para que los números arranquen a la misma altura aunque un rótulo o un número ("73 de 79 (92.4%)") ocupe dos renglones. Antes cada celda era una columna propia, con `.modo .cifras div` sin `>`, que además dibujaba dos rayas por celda.
- **Capital al final: cada retiro con su capital final.** Implementado el 13 de septiembre de 2026, aprobado sobre un dibujo. Reemplaza las tarjetas "Capital final nominal" y "Capital final real", que se eliminaron. Resuelve una confusión real: en pantalla convivían el retiro planteado y el máximo, y el capital final grande no decía con cuál se calculó; Omar leyó "$187.899 de retiro sostenible" junto a "$12.693.394 de capital final" como un mismo escenario, cuando con el máximo el capital final es el objetivo. Una tarjeta por modelo con dos pares: *Su retiro → Capital final* y *Retiro máximo → Capital final* (en azul). Debajo de cada capital final, su valor en poder de compra actual en naranja. En el CAGR fijo es exacto; en histórico y Monte Carlo el número grande es la **mediana** y abajo va el **peor X%** (X = 100 − nivel exigido), en verde si alcanza el objetivo y en rojo si no. Ese peor caso **no es un percentil interpolado**: es el caso ordenado que decide el éxito (`peorNivel`: si al nivel exigido pueden fallar como mucho k casos, se muestra el k+1). Con el percentil interpolado el retiro máximo de Monte Carlo mostraba 705.045 en rojo contra un objetivo de 706.000, aunque cumplía por definición. Con el criterio correcto, el peor caso del retiro máximo cae justo sobre el objetivo, que es lo que significa "máximo". Números completos, sin abreviar. Para esto Monte Carlo guarda los dos capitales finales de cada corrida (números, no la simulación entera) y se corre una vez más cada modelo con su retiro máximo (`finalesCon`). Referencia verificada con el escenario de la captura (capital 3.500.000, tres aportes de 10.000, CAGR 10%, IPC real, retiro 90.000 desde Año 3/S1, objetivo 20%, nivel 95%): CAGR fijo 90.000 → 12.693.394 (7.028.025) y 187.899 → 706.000 (390.895); histórico 90.000 → 11.669.557 (6.601.563, peor 5% 468.301, rojo) y 86.888 → 12.047.889 (6.721.245, peor 5% 706.001, verde); Monte Carlo 90.000 → 13.187.905 (7.045.720, peor 5% 299.678, rojo) y 84.204 → 13.917.903 (7.530.368, peor 5% 706.000, verde).
- **Aportes y cambios de retiro no bloquean nunca el cálculo.** Desde el 13 de septiembre de 2026, a pedido de Omar. Antes, un ajuste de retiro anterior al primer retiro —justo lo que creaba "Agregar ajuste", en Año 2 con $0— se mostraba como error y deshabilitaba el botón, y el motivo quedaba arriba de todo, fuera de la vista. Ahora: las filas en **$0 se ignoran** (en las dos secciones), un cambio de retiro anterior al primer retiro **se ignora sin aviso** (el motor ya lo ignoraba), y una fila con monto fuera del horizonte deja una **nota naranja que no bloquea**. Un aporte puede ir en cualquier semestre, antes o después de empezar a retirar, y siempre se sumó así. Consecuencia buscada: un cambio de retiro en $0 no sirve para "dejar de retirar"; para eso hay que cargar un monto chico. Por defecto la pantalla trae **una sola fila de aporte, Año 2 en $0**, para completar; los tres aportes de 10.000 dejaron de ser el valor por defecto. La sección "Ajustes puntuales del retiro" se llama ahora **"Cambio de retiros"** y su botón "Agregar cambio", porque "ajustes" se confundía con "aportes".
- **Línea verde bajo los campos de retorno e inflación.** Muestra el CAGR nominal de la serie completa (10,03% con datos hasta 2025) como referencia para comparar con el CAGR cargado. Es solo informativa: no entra en ningún cálculo. Se calcula al cargar la página desde `SERIE`, así que se actualiza sola al agregar un año.
- **Retiro en $0 retiraba $1 por semestre.** Arreglado el 31 de diciembre de 2026. `retiroEn` tenía `base = retBase > 0 ? retBase : 1`: el reemplazo existe porque la búsqueda del sostenible escala el retiro base y necesita partir de algo distinto de cero, pero estaba dentro del cálculo del retiro, así que **también afectaba a la simulación que se muestra**. Con el primer retiro en Año 5/S1 y 20 años, un plan sin retiros reportaba "$46,39 retirados". Ahora `retiroEn` usa el retiro real y el reemplazo vive en `cfgParaBusqueda()`, que solo usan `sostenibleNivel`, `sostenibleDeterminista` y `finalesCon`. Verificado: el sostenible da el mismo número partiendo de un retiro cargado de $0 o de $12.345.
- **Los gráficos son SVG, no canvas.** Rehechos el 31 de diciembre de 2026 y aprobados sobre un dibujo. El abanico es un área rellena (p10–p90 al 30% y p25–p75 al 52%), no cuatro líneas punteadas superpuestas sin leyenda. El eje X es una **regla**: marca larga por año, corta por semestre. Al apoyar el dedo aparece una **cruz ámbar** con el valor pegado al eje Y, la etiqueta del semestre debajo del eje, y cuatro fichas con las cifras de ese momento. **El lienzo usa el ancho real en píxeles** (`medidas()` arma el `viewBox` con `getBoundingClientRect`): con un `viewBox` fijo de 600 metido en un teléfono de 375, un texto de 12px se veía a 7px. Por eso hay que redibujar al girar el teléfono, y hay un listener de `resize` con espera de 180 ms. Las fichas caen de a dos por fila con `auto-fit` y `minmax(130px,1fr)`: con cuatro columnas fijas desbordaban y empujaban el gráfico fuera de la pantalla.
- **El agotamiento no corta la simulación.** El motor recorre siempre los `n` semestres. Si el capital llega a cero, los períodos siguientes quedan en cero con retiro cero, pero un aporte posterior lo recupera y los retiros se reanudan. `agotado` se marca con el período del **primer** agotamiento y no se limpia nunca, así que el plan sigue siendo un fracaso para `exitoso()` aunque termine con capital. Antes había un `break`: los aportes posteriores se perdían y `totalAportado` los ignoraba, mientras que `invertido` —que define el objetivo de capital final— sí los contaba. Era una comparación contra un objetivo que incluía plata que el modelo nunca había sumado. La tabla pinta en rojo el semestre del agotamiento y los que quedan en cero, no todo lo que viene después.

---

## 8. Limitaciones conocidas (declaradas en la app)

1. **Las ventanas históricas se solapan.** Con 98 años de datos, las ventanas de 20 años independientes son ~5, no 79. El porcentaje describe la historia disponible, no es una probabilidad. La UI dice "76 de 79 ventanas", no "96,2% de probabilidad".

1bis. **Las bandas del abanico no son caminos.** Se calcula el percentil columna por columna, semestre a semestre, así que la línea de la mediana no es el recorrido de ninguna ventana real. Está aclarado abajo del gráfico; no sacarlo.
2. **La inflación es constante salvo que se pida lo contrario.** Por defecto los tres modelos usan la inflación que carga el usuario, lo que aísla el riesgo de secuencia de retornos. El selector "Inflación en el backtest y el Monte Carlo" permite cambiarla por el IPC real de cada año, que es el escenario más realista y más exigente: con la configuración de referencia, el retiro sostenible histórico al 90% baja de 21.165 a 19.227.
3. **El reparto de un retorno anual en dos semestres iguales** es una simplificación.
4. **No hay costos, impuestos ni comisiones.**

---

## 9. Cómo verificar cambios

```bash
# sintaxis del JS embebido
node -e "const s=require('fs').readFileSync('index.html','utf8');
         new Function(s.match(/<script>([\s\S]*)<\/script>/)[1]); console.log('OK')"
```

Para probar el motor sin DOM: extraer del archivo el bloque entre `var ANIO0` y `/* ---------- formato`, el bloque de `function percentil` hasta `/* ---------- filas dinámicas`, más el bloque entre `/* ===================== MOTOR` y `/* ---------- lectura de la UI`, declarar `var orden="A"` y evaluarlo.

Conviene además comprobar que todo `$("id")` usado en el JS tenga su elemento en el HTML: es el error más fácil de cometer al mover bloques de una vista a la otra.

### Validación externa: la regla del 4%

El test de referencia de abajo compara el motor consigo mismo, así que no detecta un error conceptual. Para eso está esta prueba, que lo compara contra un resultado publicado por terceros.

Caso canónico del Trinity Study: capital 1.000.000, retiro de 40.000 anuales (20.000 semestrales) ajustados por inflación desde el primer semestre, 30 años, sin aportes, objetivo 0% (éxito = no agotarse), cartera 100% acciones. Con 98 años de datos salen 69 ventanas.

| | Resultado |
|---|---|
| Orden A, IPC real de cada año | 66 de 69 = **95,7%** |
| Orden A, inflación constante 3% | 66 de 69 = **95,7%** |
| Orden B, IPC real | 64 de 69 = 92,8% |

La literatura reporta entre 95% y 98% de éxito para 100% acciones a 30 años con retiro del 4%. El motor cae dentro de ese rango con el orden A, que es el de la app. Barrido de tasas con orden B: hasta 3,5% sobreviven las 69 ventanas, en 4% empieza a fallar, en 5% cae a 78,3%.

Con los retiros en dólares de hoy (desde el 13 de septiembre de 2026) el primer retiro del caso canónico sale medio año indexado, así que la tasa efectiva es algo mayor al 4%: el orden A con IPC real bajó de 97,1% a 95,7%. Sigue dentro del rango publicado.

**Si esta prueba se aleja del rango 95–98%, hay un error conceptual en el motor**, aunque el test de referencia siga dando bien.

### Contabilidad

3.000 escenarios al azar (horizontes de 1 a 40 años, inflación de 0 a 15%, ambos órdenes, con y sin IPC real, 0-3 aportes, 0-2 ajustes) contrastados contra una implementación independiente escrita desde esta especificación: cero discrepancias, diferencia máxima 4,4e-14. La identidad `final = inicial + aportes + ganancias − retiros` cierra con error de 1,3e-16 relativo al dinero movido, que es el límite de precisión de un número decimal en JavaScript.

Al medir ese descuadre hay que normalizar por **el dinero total movido**, no por el capital final: las corridas que se agotan terminan en cero y dividir por cero infla el error hasta hacerlo parecer un problema.

**Test de regresión obligatorio:** correr la configuración de referencia de acá abajo y comparar los siete números. Antes este test comparaba la v1 contra la v2; con un solo archivo, la referencia es esta tabla.

### Resultado de referencia

**Configuración de referencia.** Desde el 13 de septiembre de 2026 **ya no coincide con los valores por defecto de la app**, que traen una sola fila de aporte en $0: para correr el test hay que cargar a mano los tres aportes de 10.000. Configuración: capital 100.000, 20 años, CAGR 9%, inflación 3%, aportes de 10.000 en años 2/3/4 (semestre 1), retiro 2.400 semestral desde año 5 semestre 1, objetivo 100% nominal, orden A, inflación constante.

| | Configuración de referencia | La misma ×5 |
|---|---|---|
| Capital final CAGR fijo | 479.765 | 2.398.826 |
| Sostenible CAGR fijo | 6.172 | 30.860 |
| Sostenible histórico al 90% | 3.706 | 18.529 |
| Sostenible Monte Carlo al 90% | 2.766 | 13.831 |
| Éxito histórico | 76 de 79 (96,2%) | igual |
| Éxito Monte Carlo | 91,6% | igual |
| Peores arranques | 1929, 1928, 1930, 1999, 2000 | igual |

Valores vigentes desde el **13 de septiembre de 2026**: serie hasta 2025 (98 años) y retiros en dólares de hoy. Los sostenibles están en dólares de hoy. Historial, por si hace falta rastrear un cambio: con la serie hasta 2024 y retiros en dólares del primer retiro eran 507.482 · 7.050 · 4.233 · 3.031 · 76 de 78 · 92,4%; al agregar 2025 (mismo criterio de retiro) pasaron a 507.482 · 7.050 · 4.233 · 3.160 · 77 de 79 · 92,9%.

**El modelo es lineal en los montos**: multiplicar capital, aportes y retiro por la misma constante multiplica todos los resultados en dinero por esa constante, y deja las tasas de éxito idénticas. La columna de la derecha es la configuración histórica de referencia del proyecto (capital 500.000, aportes 50.000, retiro 12.000) y sirve de comprobación cruzada: si los defaults ×5 no dan esa columna, el motor dejó de ser lineal y algo se rompió.

Con la configuración de referencia pero el objetivo en **0%**, el sostenible con CAGR fijo tiene que dar **7.574** (37.870 en la escala ×5) y no agotar el capital. Ese caso es el que detecta si alguien volvió a sacar el chequeo de agotamiento de la búsqueda (ver sección 6).

Con la configuración de referencia pero el selector de inflación en **IPC real de cada año**: éxito histórico 78 de 79, éxito Monte Carlo 91,9%, sostenible histórico al 90% **3.119** (15.594 ×5), sostenible Monte Carlo al 90% **2.834** (14.171 ×5). El CAGR fijo no se mueve, porque ese modelo siempre usa la inflación constante.

Y para el agotamiento con recuperación (sección 7): capital 100.000, retiro 40.000 desde el año 1 semestre 1, un único aporte de 2.000.000 en el año 10 semestre 2, 20 años, CAGR 9%, inflación 3%, orden A. El capital tiene que agotarse en **Año 2 / S1**, quedar en cero hasta el Año 10 / S1, y terminar en **2.899.899** con `agotado` en `true`. Si el capital final da 0, alguien repuso el `break`.

Que el histórico permita retirar un 40% menos que el CAGR fijo es el punto central del proyecto: es el costo de planificar contra la peor secuencia posible en vez de contra el promedio. Ojo con la redacción: `brecha = 1 − histórico/fijo` es cuánto **menos** permite el histórico. Dicho desde el otro lado, el fijo permite un 66% **más** (6.172 / 3.706). Hasta el 13 de septiembre de 2026 la pantalla decía "el CAGR fijo permitiría retirar un 40% más", que era falso.

---

## 10. Comparación de escenarios

El botón "Guardar este escenario para comparar", en la pantalla de resultados, agrega el escenario a una tabla comparativa que se muestra en las dos vistas: columnas los escenarios, filas los conceptos (capital, horizonte, retiro planteado, los tres retiros sostenibles, las dos tasas de éxito y el capital final). Tope de 6.

Se guarda **solo el resumen**, no la simulación entera: alcanza para comparar y entra en `localStorage` sin problema. Si el navegador tiene `localStorage` bloqueado (Safari en navegación privada), cae a una variable en memoria y la comparación sigue funcionando dentro de la sesión, aunque se pierda al cerrar. Clave: `carg_escenarios_v2`. Si cambian los campos del resumen **o lo que significan**, subir la versión de la clave para no mezclar datos viejos. Se subió a v2 cuando los retiros pasaron a dólares de hoy: los escenarios guardados antes quedan fuera de la tabla.

## 11. Pendientes

### Ideas (ninguna aprobada)

- **Mostrar los tramos del retiro sostenible cuando hay ajustes cargados.** Planteado el 2 de agosto de 2026 y postergado. `escala` multiplica el retiro base **y todos los ajustes**, así que el sostenible escala la forma del plan completa. Con un plan de tres tramos —50.000 desde el año 2, 100.000 desde el 6, 90.000 desde el 10— y un factor histórico de 1,28, la pantalla muestra solo `$63.982`, cuando el plan sostenible real es 63.982 → 127.964 → 115.168. Leído aislado, ese número se interpreta como "puede retirar 63.982 por semestre durante todo el horizonte", que es falso. La solución acordada: una línea con los tres tramos debajo del sostenible, visible **solo si hay ajustes cargados**.
- Pasar el escenario por la querystring, para compartir un caso por link.
- Web Worker para el cálculo, si crece la cantidad de corridas.
- Exportar CSV de la tabla semestral.
- Incluir los gráficos en el PDF (hoy no van; habría que rasterizar el SVG y el archivo se triplicaría).

### Abierto

- **Sacar la app de internet.** Pedido por Omar el 31 de diciembre de 2026, para después de aprobar los colores en el iPhone. Hoy vive en GitHub Pages, repositorio **público**: cualquiera con el link entra. La app **no necesita internet para nada** —no hace ninguna consulta externa, las series están adentro del archivo y el cálculo es local—; está publicada solo por comodidad de distribución. Opciones planteadas: Cloudflare Pages + Access (gratis hasta 50 usuarios, cierra de verdad), el HTML en iCloud Drive abierto desde Archivos (cero publicación, se actualiza solo), o repositorio privado sin Pages. Una contraseña metida en el propio HTML **no sirve**: el código viaja al navegador y se saltea mirando el fuente. Nada de esto borra lo que ya estuvo público.
- **Agregar series para evaluar diversificación de verdad.** Planteado el 31 de diciembre de 2026. Omar preguntó si convenía diversificar para aguantar una década mala. Medido sobre las 79 ventanas, **más renta fija empeora el piso**: con 0% de bonos la peor ventana deja $314k de poder de compra y con 100% deja $22k, porque la peor ventana es 1966 y en los setenta la inflación arrasó los bonos. Lo que sí mueve el piso es el retiro (bajarlo 10% casi lo duplica: $304k → $549k) y empezar más tarde (Año 6 → Año 10: $304k → $911k). Pero la serie tiene **solo tres activos de EE.UU.** —S&P 500, Tesoro 10 años, corporativos Baa— y no tiene oro, TIPS, acciones internacionales ni inmuebles, que son justamente los que anduvieron bien en los setenta. **Sin esas series no se puede responder si la diversificación protege.** Agregar un activo es agregar una columna a `DATOS` y leerla; el trabajo real es conseguir series anuales desde 1928, y oro y TIPS no tienen historia tan larga.

---

## 12. Marco conceptual

Es el eje del proyecto:

- El S&P 500 rindió entre 10% y 12% en casi cualquier ventana larga. La última década (15,5%) es la excepción, no la línea de base.
- Retorno real por Fisher: `(1+nominal)/(1+inflación) - 1`. No es resta simple.
- Gastar el rendimiento nominal completo mantiene el capital intacto en papel y lo funde en términos reales: 2.000.000 al 9% gastando 180.000 al año conserva 824.000 de poder de compra a 30 años.
- **El promedio histórico no sirve para dimensionar un retiro.** La regla del 4% no salió de un promedio: salió de probar todas las ventanas posibles y quedarse con la tasa que sobrevivió incluso a las peores. Quien se retiró en 1929, 1966 o 2000 vio caídas del 40-50% en los primeros años.
- Calcular con el promedio funciona si el futuro se parece al pasado reciente; la regla del 4% funciona si el futuro puede parecerse al peor pasado. **La diferencia entre ambos números es el precio del seguro** — y es exactamente lo que la app cuantifica.

Todo esto son datos históricos y reglas de planificación de uso general. No es asesoramiento financiero.
