# Plumita · traspaso a un hilo nuevo

Pega este archivo (o súbelo) al principio del hilo nuevo junto con `vectores.html`, `sw.js` y `README.md`.

## Qué es
**Plumita**: editor vectorial de bolsillo, un solo archivo HTML (`vectores.html`, sin dependencias, funciona offline). Hecho para el pulgar en Chrome de Android, con soporte de escritorio. Repo: github.com/mialmoga/Plumita (GitHub Pages; el HTML va como `index.html`). Autor: Brujo (producto, pruebas) + Claude (código). Licencia GPL v3 o posterior.

## Cómo trabaja Brujo (importante)
- Habla en **español**, tono cercano; responde corto y claro (se lee en el móvil).
- **Antes de escribir código, confirmar el plan** (qué se hará, cómo se verá, límites) y esperar un "va".
- **Guardar en `/mnt/user-data/outputs`** cada archivo terminado antes de seguir, y hacer **respaldo** `vectores_etapaN.html` antes de cada ronda.
- Probar antes de entregar (jsdom + comparación con renderizador real) y **actualizar el README** en cada función.
- Decir con honestidad lo que no se pudo probar (por ejemplo, el uso real con los dedos).
- Mensaje final de cada ronda: qué se hizo, cómo se usa, qué NO hace, y proponer lo siguiente.

## Archivos
- `vectores.html` · la app completa (≈150 KB).
- `sw.js` · service worker (red primero, caché de respaldo; sube `VERSION` en cada release).
- `README.md` · documentación para el repo (ya incluye todo lo de abajo).
- `LICENSE`, `docs/img/*.png` · licencia GPL v3 o posterior (antes MIT) e imágenes de relleno del README (Brujo las reemplaza con capturas).
- `tests/lib.js`, `tests/reg.js`, `tests/tol2.js` · arnés de pruebas (ver más abajo).

## Estructura del código
Todo el JS está en un solo `<script>`, dividido en secciones con comentarios `/* ---------- nombre (etapa N) ---------- */`, en este orden: geometría · historial/guardado · interfaz · dibujo · gestos · estilo · exportar · booleanas · imagen de referencia y retícula · pantalla completa y pestañas · mano y cerrar trazo · proyectos · importar SVG · espejo · huecos editables · escritorio (teclado y ratón) · íconos para app · color/gotero/Mover · selección múltiple y grupos · continuar trazos y lápiz · estilos de línea · contorno a forma · alinear y distribuir · capas · simetría vinculada · degradados · medidas exactas · formas básicas · zona de toque y zoom · inicio. **Máscaras** (etapa 26) va antes de alinear y distribuir.
Las funciones son declaraciones globales; las variables de estado son `let` al nivel del script (en las pruebas se leen con `window.eval('view.s')`).

## Modelo de datos
- `doc = {w,h,paths:[],layers:[],al,sym}`; `view={s,ox,oy}`; `style` = estilo activo; `sel` (trazo primario), `msel` (selección múltiple), `selN` (nodo), `selH` (hueco), `cur` (trazo en dibujo), `g` (gesto en curso), `tool`.
- **Trazo** `p`: `{id,nodes:[{x,y,i:[dx,dy],o:[dx,dy],s}],closed,holes:[nodes[]],fill,stroke,sw, join,cap,dash,align,fo,so, gid, ly, hid, lk, nm, sm/sc/sf (simetría), gf/gs (degradado)}`. `i`/`o` son jaladores relativos al nodo; `s` = nodo suave. Los valores por defecto no se guardan.
- **Degradado** `{t:'l'|'r', pts:[[x,y],[x,y]], s:[{o,c,a}]}` en coordenadas del dibujo (userSpaceOnUse); `fill`/`stroke` guardan el color de la primera parada como respaldo.
- **Máscara**: un trazo con `mt` (`c` ventana, `x` perforar, `l` por luz) y `mn` (juego) dentro del mismo `gid` que las formas que recorta. Mismo juego = se suman; juegos distintos = se cruzan. Copias de simetría: `mg`. Todo se pinta con `paintList()`; `paintT()` dice a qué se le cambia el color; `unionSeen()` mide lo visible.
- **Capas**: `doc.layers=[{id,name,vis,lock}]` de abajo hacia arriba; `doc.paths` se mantiene ordenado por capa (`normLy()`); las copias de simetría (`sc`) se regeneran en `syncSym()` y no se seleccionan (`pk()` las excluye).
- Un cambio = `commit()` (normaliza, sincroniza simetría, guarda historial, redibuja). `draw()` redibuja todo el SVG.
- Proyecto guardado: `.plumita.json` `{app:'plumita',v:1,doc,ref,grid}`; se valida con `cleanProject()` (rechaza lo malformado, no guarda copias de simetría).

## Funciones principales (resumen)
Pluma, Lápiz (ajuste de Bézier de Schneider), Línea y formas (rect, elipse, polígono, estrella), Nodos, Mover/rotar/escalar, Convertir, ± Nodo; huecos editables; booleanas con curvas (sumar, restar, intersecar, excluir, dividir); contorno a forma; grupos y selección múltiple (también selección continua); capas; alinear y distribuir; medidas exactas; estilos de línea y opacidad; degradados lineal y radial (relleno y contorno); simetría en vivo vinculada (espejo, cuatro cuadrantes, radial 2–24); cuentagotas y colores usados; imagen de referencia, retícula con imán, guía de ícono Android/Apple, exportar SVG/PNG y assets de app (zip + favicon.ico); abrir SVG (incluye degradados); proyectos guardar/abrir; PWA (manifest + sw.js); atajos de escritorio; zoom a la selección y zona de toque ajustable.

## Pruebas
`npm i jsdom` y luego `node tests/reg.js` (regresión compacta; imprime OK/FALLA por caso). `tests/lib.js` arma una página con jsdom (`boot()` devuelve helpers: `openJ`, `getDoc`, `tap`, `drag`, `key`, `tool`, etc.). Para pruebas visuales se compararon exportaciones SVG con `cairosvg` (pip) contra SVG de referencia. Notas: tras un tap que dispara una promesa (cuentagotas) hay que esperar un instante antes de `getDoc()`; `view` y demás se leen con `w.eval(...)`.

## Qué sí y qué no (criterio de Brujo)
Plumita es para bocetar y salir del bloqueo creativo, no para reemplazar a los editores profesionales. Si algo ayuda a arrancar o a bocetar, entra; si es acabado fino, no. Fuera a propósito: calco interactivo, efectos 3D, patrones y puntas de flecha (para eso está la pluma). En el README, los nombres de otros programas se quedan solo donde ya están (la introducción y abrir SVG); no repetirlos en más lugares.

## Pendiente / ideas
Hecho: ronda 1 (importador SVG rehecho + máscaras, etapa 26) y ronda 2 (copiar, cortar, pegar e insertar, etapa 27: `copyData()`, `readPaste()`, `insertPr()`, barrita `#sbar`), ronda 3 (menú, etapa 28: panel `#sty` con pestañas `#stt`/`#stb`, `showTab()`, `openTab()`, y menú `#menu` en ☰), ronda 4 (inspiración, etapa 29: recetas `{f,sd,res,inc,gro,esp,n,pl,pal}`, `inspPaths()`, `ghost` para calcar, `PALS`, favoritas en `vec-fav`), ronda 5 (retícula de lettering, etapa 30: `doc.lt`, `ltChange()` mueve celdas y dibujo, `sp()` es el imán, `inspPaths(rec,lt)` acomoda la pieza), ronda 6 (emblemas, etapa 31: `SHP` formas, `EFX` efectos, `emPaths()`, `insertEm()`, `roundNodes()` redondea cualquier esquina, `inDoc()` pinta trazos fuera del dibujo), etapa 32 (primera visita: `EXDOC` es la portada trazada por Brujo, `firstRun()`; los trazos de un solo nodo se limpian al abrir y al deshacer), etapa 33 (guías: `doc.gd`, `gdNear()` nodos, `gdHandle()` jaladores, panel `#gdp`; ojo: los ids `gdadd`, `gdinv` y `gdrst` son de los degradados).
Etapa 34 (v25), pluma ancha y corte de puntas: propiedades del trazo `nb` (contraste 0–95), `na` (ángulo de plumilla), `c0`/`c1` (ángulo del corte, null = normal), en grados como las guías. `isBrush()`, `nibM()` (matriz de la plumilla), `strokePolys()` (contorno crudo, usado por la pintura en vivo vía `brushRaw()` con caché, y por `strokeOutline()`), `cutEnds()`, `brushShapes()` (contorno limpio para exportar), `turnBr()` (gira los ángulos al transformar). Al exportar va relleno con `data-plumita` para recuperar el trazo al importar; al copiar como SVG ese atributo se quita. Inspiración caligráfica ya usa este trazo.
Etapa 35 (v26), base curva: `doc.lt.cv` `{t,a,h,n,m,q,cl,x,y}`. La retícula se calcula siempre recta y `ltMap()` da `W(x,y)` (plano → lienzo) e `inv(x,y)`; imán (`ltNearB`), jaladores (`ltDirs`), guías (`ltGuidesB`), puntos y pieza de inspiración pasan por ahí. `bendPath()`/`bendNodes()` doblan un trazo con pocos nodos usando cualquier `W`.
Etapa 36 (v27), vista previa: `pv`/`setPv()`, botón `#eye`; `draw()` pinta solo `paintList()`, un dedo mueve el lienzo y cualquier herramienta la quita. No cambia el proyecto.
Etapa 37 (v28), varios nodos: `mn` (referencias `{id,h,k}`), activo con `mnOn()` (`multiOn` en Nodos). Gestos `mh` (jalador), `mk` (nodos), `mb` (recuadro). `MP` guarda el último jalón y `MF` las formas; para agregar una basta otra entrada en `MF`. `mnRedo()` rehace el jalón con otra forma y sustituye el paso del historial.
Etapa 38 (v29), la retícula adapta el dibujo: `doc.lt.fol` = `false` quieto, `true` se mueve, `'a'` se adapta. Versión recta en `p.fl`. Todo cambio de retícula pasa por `adRun(fn)` → `adBegin()` (toma el plano) y `adApply()` (reacomoda con `adR()`/`adWarp()` y dobla con `flPut()`). `adFlat()`/`unbend()` regresan a recto solo los tramos editados. `commit()` y `restore()` cierran el cambio (`LA=null`).
Etapa 39 (v30), lente: `doc.lt.ln` `{t:'n'|'p'|'q',k,x,y,q,d,a,g}`, en fracciones de la caja de la retícula. `ltMap()` compone base (`ltMap0`) y lente (`lnFns`); otra deformación = otro caso en `lnFns` con `f` y `b` (ida y vuelta). `quadOk()` es el tope de la perspectiva. `M.esc(c)` da el factor de grosor y `p.fl.sw` guarda el original. `ltBent()`/`bentL()` = hay base curva o lente; `cvOn()` = solo base.
Etapa 40 (v31), contorno con pocos nodos: `fitRun()` pone nodos en esquinas, extremos y cambios recta–curva, y quita los que sobran; `cleanContours()` brinca huecos en puntas finas. Etapa 41 (v31), grosor variable: `p.vw=[[u,f],…]` (inmutable: siempre se reemplaza la lista), `vwFn()`, `vwVerts()` (radio e inclinación por vértice para `offsetLoop()`), puntos `vwKnobs()`, `vwEsc()` lo combina con el lente, `revP()` voltea el sentido de un trazo.
Etapa 42 (v32), lápiz con pulso: los puntos del lápiz son `[x,y,t,presión]`; `pulF()` saca el grosor (velocidad suavizada respecto a `pulRef`, que aprende del usuario, o presión con `pointerType` pen), `vwFit()` lo reduce a pocos puntos y `vwJoin()` lo une al continuar una línea. `pulMk()` es la vista en vivo. Ajustes en `localStorage` `vec-pul`. De paso: `flatContour()` muestrea fino las vueltas cerradas (antes la punta salía mochada), el cierre del lápiz se redondea si casi no hace esquina, y con pluma digital apoyada se ignora la palma (`penId`).
La idea de Brujo: inspirar en un blackout creativo, sin resolver por completo. Sin fuentes reales.
1. Degradado radial elíptico.
2. Deformar cualquier dibujo fuera de la retícula (curva y lente sobre la selección).

## Límites conocidos
Los grupos son planos; las capas, de un solo nivel; las booleanas piden una sola forma (sin grupos) e ignoran los huecos de las formas originales; la pantalla completa no existe en Safari de iPhone; el contorno a forma es una aproximación (<1 % de diferencia de píxeles en las pruebas); lo probado fue en jsdom y Chrome de Android (por Brujo).
