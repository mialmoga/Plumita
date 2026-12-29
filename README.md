# Plumita

**Editor vectorial de bolsillo.** Pluma, nodos y jaladores, hechos para dibujarse con el pulgar.

Un solo archivo HTML, sin dependencias, sin servidor y sin internet. Lo abres en el navegador del teléfono y dibujas curvas Bézier como en Illustrator, CorelDRAW o FreeHand, pero solo con las herramientas que de verdad se usan.

Plumita no busca reemplazar a los editores profesionales. Es para bocetar, y para esos días en que ya hiciste demasiados logos y nomás no sale nada nuevo: en vez de un lienzo en blanco, te pone algo enfrente para que lo termines tú.

> *Para quienes dibujan donde no hay escritorio: en el camión, en la fila, en la sala de espera.*
> *Y para toda la gente que alguna vez pensó "ojalá esto existiera en el celular".*

<p align="center">
  <img src="docs/img/principal.jpeg" width="300" alt="Una figura con un nodo seleccionado y sus jaladores listos para editar la curva">
 <br> <a href="https://mialmoga.github.io/Plumita/">Plumita en GitHub pages</a>
</p>

---

## Qué hace

**Dibujo**
- **Pluma:** toca para poner nodos, arrastra para sacar jaladores y curvar, toca el primer nodo para cerrar la forma. Con la pluma también puedes **continuar un trazo abierto** tocando uno de sus extremos (los extremos libres se marcan con un anillo), y si estás dibujando y tocas el extremo de **otro** trazo abierto, **los une** en uno solo.
- **Lápiz:** dibuja a mano alzada con el dedo; al soltar, la línea se ajusta a curvas de Bézier con pocos nodos (algoritmo de Schneider). El control **Suavizado** (panel → **Trazo**) decide cuánto simplifica: más alto, menos nodos. Si el final cae cerca del principio, la forma se cierra y se rellena. Si empiezas sobre el extremo de un trazo abierto, lo continúa. Un segundo dedo a media línea la descarta.
- **Línea y formas básicas:** el botón de Línea agrupa cinco variantes (tócalo otra vez con una activa para abrir la tira): **Línea**, **Rectángulo** (con esquinas redondeadas ajustables), **Elipse**, **Polígono** (3 a 24 lados) y **Estrella** (puntas y radio interior ajustables). Rectángulo y elipse se arrastran de una esquina a la opuesta; con **1:1** salen cuadrados y círculos perfectos y con **Desde el centro** el primer toque es el centro (en escritorio, Shift y Alt hacen lo mismo). Polígono y estrella se dibujan desde el centro: el radio y el giro siguen al dedo. Se ven en vivo mientras arrastras, usan el imán de la retícula y quedan como trazos normales con nodos editables (la elipse, 4 nodos; el rectángulo redondeado, 8). Heredan el estilo y la capa activos y entran a la simetría en vivo. Los ajustes están en el panel, pestaña **Forma**, en *Ajustes de formas*.
- **Nodos:** mueve nodos, estira los jaladores para ajustar la curva, o arrastra el trazo completo.
- **Varios nodos a la vez** (con **Nodos**, botón redondo **☑**): toca nodos para sumarlos o quitarlos, enciérralos con un recuadro o toca un trazo para tomar todos los suyos; pueden ser de formas distintas. Arrastra uno y se mueven todos. Jala un jalador y los demás responden según la forma elegida: **Parejo** (mismo giro y estirón), **Espejo** (los volteados giran al revés), **Empujar** (todas las puntas se mueven lo mismo), **Mismo ángulo**, **Ángulo espejo**, **Alternado** (uno sí y uno al revés) y **Cascada** (más fuerte cerca, más suave lejos). Después de soltar puedes tocar otra forma, o **↻**, y el mismo jalón se rehace de esa manera, en un solo paso de deshacer. **Dos lados** cambia también el jalador opuesto; **Suavizar**, **Esquina** y **Borrar** actúan sobre todos. Los nodos sin jaladores se quedan quietos al curvar.
- **Mover:** selecciona una forma y arrástrala entera. Su caja trae un círculo arriba para **rotarla** y esquinas para **escalarla** (proporcional, con la esquina opuesta fija). Con el imán encendido, mueve a saltos de retícula y rota de 15° en 15°.
- **Selección múltiple y grupos:** el botón ☑ (flotante, a la derecha) permite sumar o quitar formas de la selección con un toque. Con la herramienta Mover, **mantén pulsado y arrastra** para seleccionar todo lo que vayas tocando a tu paso. **Agrupar** y **Desagrupar** (panel → **Organizar**) hacen que varias formas se comporten como una: se seleccionan juntas y se mueven, rotan, escalan, duplican, espejan, borran, recolorean y reordenan en bloque. Los grupos se guardan en los proyectos; en el SVG exportado quedan aplanados.
- **Alinear y distribuir** (panel → **Organizar** → *Alinear y distribuir*): alinea a la izquierda, al centro o a la derecha, y arriba, al centro o abajo. Con **una** forma seleccionada alinea al lienzo; con **varias**, entre ellas; el selector *Respecto a* permite forzar *Lienzo* o *Selección*. **Distribuir** (3 o más objetos) reparte con **espaciado igual** o **centros iguales**, horizontal o vertical, dejando fijos los objetos de los extremos. Un **grupo cuenta como un solo objeto**, y puedes elegir medir **con contorno** (lo que ves) o **solo la forma**. Se puede deshacer.
- **Capas** (botón flotante ▤): capas reales, tipo carpeta, de una sola profundidad. Cada capa tiene nombre editable (✎), ojo para **ocultar**, candado para **bloquear** y su lista de objetos (miniatura, nombre, ojo y candado propios). Lo **oculto** no se ve, no se puede tocar y **no se exporta**; lo **bloqueado** se ve y se exporta pero no se selecciona (ideal para la foto de referencia o un fondo; Ctrl+A y la selección continua lo saltan). Se reordena arrastrando con el asa ≡ o con ▲ y ▼, tanto capas como objetos, y un objeto se puede soltar sobre otra capa. **+ Capa**, **Duplicar** y **Borrar** (con confirmación si tiene objetos; siempre queda al menos una), y **Mover aquí** pasa lo seleccionado a la capa activa. Todo lo que dibujes nace en la capa activa, que cambia sola cuando seleccionas un objeto. En el SVG exportado cada capa sale como un `<g>` con su nombre, y los proyectos antiguos abren con una sola «Capa 1».
- **Simetría en vivo con copias vinculadas** (panel → **Forma** → *Simetría en vivo*): activa la simetría y todo lo que dibujes con la Pluma, el Lápiz o la Línea se refleja al instante. Tipos: **espejo con eje vertical (↔)**, **horizontal (↕)**, **cuatro cuadrantes (✛)** y **radial** de 2 a 24 ejes, con *Reflejar* para que cada rebanada sea espejo de la vecina (mandalas y caleidoscopios; hasta 47 copias). Un control de **Ángulo** gira los ejes y el **centro** se arrastra (punto magenta en el lienzo) o vuelve al centro del lienzo. Las copias están **vinculadas**: editas los nodos o el color del original y todas las copias lo siguen. Tocar una copia selecciona al original. Con el Lápiz ves los trazos fantasma mientras dibujas. **Desvincular** convierte todo en objetos independientes. Las guías no se exportan; las copias sí. Un proyecto guardado regenera sus copias al abrirse.
- **Degradados lineales y radiales** (panel → **Color** → *Degradado*), en el **relleno** y en el **contorno**: elige *Lineal* o *Radial* y arranca del color actual hacia blanco. Cada degradado tiene de 2 a 10 **paradas**, cada una en su tarjeta con selector de color, **campo de código** (`#f80`, `ff8000`…), **cuentagotas** 💧 (toma un color del dibujo o de la foto de referencia), posición y opacidad (puedes ir de un color a transparente); la parada activa se marca en azul. Una fila de **Usados** (tus últimos colores, los del dibujo y los de otros degradados) aplica un color con un toque a la parada activa. Además: **+ Parada**, quitar, **Invertir** y **Restablecer**. Con el apartado abierto, los **puntos del degradado se arrastran en el lienzo** (inicio y fin en el lineal; centro y borde en el radial). El degradado **sigue a su forma**: se mueve, rota, escala y se refleja con ella (Mover, alinear, espejo, copias de simetría vinculadas, duplicar) y pasa a los resultados de pathfinder y a *Contorno a forma*. Elegir un color plano o *Sólido* quita el degradado. Se exporta como degradado real (SVG, PNG e íconos) y **Abrir SVG** lee los degradados lineales y radiales de otros programas (unidades del objeto o del espacio, `gradientTransform`, paradas heredadas por `href`). El **radial** puede ser ovalado: en el lienzo, el centro lo mueve completo, el punto redondo lo gira y lo agranda, y el cuadrito lo aplasta; casi redondo se vuelve redondo.
- **Medidas exactas** (panel → **Organizar** → *Medidas exactas*): escribe **X**, **Y**, **Ancho**, **Alto** y **Grosor** del contorno, y **Girar °** (gira la selección esa cantidad). Un selector de **9 puntos** elige desde dónde se miden X e Y y qué punto queda fijo al cambiar el tamaño o al girar (esquinas, lados y centro), y el candado **bloquea la proporción**. Con **varias formas** o un grupo, las medidas son las de la caja que las envuelve y todo se escala junto. *Con contorno* mide lo que ves (el ancho incluye el grosor del contorno) y *Solo forma* mide la geometría. Degradados, huecos y copias de simetría siguen a la forma. Se puede deshacer.
- **Convertir:** convierte un nodo de punta a suave (y al revés). Si lo arrastras, saca jaladores.
- **± Nodo:** toca un nodo para quitarlo, o toca el trazo en un tramo para agregar uno sin cambiar su forma.

**Formas**
- **Pathfinder:** **Sumar**, **Restar**, **Intersecar** (deja solo lo que se encima), **Excluir** (quita lo que se encima, que queda como hueco) y **Dividir** (corta las dos formas en piezas sueltas: lo exclusivo de cada una y el traslape, que toma el color de la forma de encima). Todo sobre formas cerradas y **conservando las curvas** (no las convierte en polígonos). Si una forma está dentro de otra, Restar y Excluir dejan un hueco, Intersecar deja la de dentro y Dividir deja ambas. Las piezas de Dividir quedan seleccionadas pero sin agrupar.
- **Contorno a forma:** convierte el trazo de la forma seleccionada en una figura rellenable, respetando el grosor, las esquinas (punta, redonda, bisel), los extremos (plano, redondo, cuadrado) y la alineación (centro, dentro, fuera). Un trazo abierto se vuelve una figura cerrada; una forma cerrada se vuelve un anillo (una forma con hueco editable). Si la forma tenía relleno, conserva el relleno sin contorno y la figura nueva queda encima; si no, la figura reemplaza al trazo. Los trazos con rayas o puntos hay que pasarlos a sólido antes. Por dentro se calcula el contorno desplazado, se limpian los cruces y se reajustan las curvas con pocos nodos; en las pruebas el resultado coincide con el trazo original con menos de 1 % de diferencia de píxeles. Los nodos quedan en las esquinas y en los extremos de cada curva, con los menos posibles.
- **Máscaras** (panel → **Forma** → *Máscara*): selecciona dos o más formas y **la de encima** se vuelve la máscara. **Ventana** deja ver solo lo que queda dentro, **Perforar** hace un agujero y **Por luz** usa sus colores (el blanco muestra, el negro oculta, y un degradado desvanece). No destruye nada: **Soltar máscara** devuelve todas las formas. El conjunto se mueve, rota, escala, duplica y espeja junto; con *Nodos* editas la máscara, que se marca en verde al seleccionarla y con ◧ en Capas. Tocar otro tipo la cambia, el ojo la apaga y agregar otra forma encima cruza dos máscaras. Se exporta como `clipPath` o `mask`.
- **Huecos editables:** los huecos son contornos como cualquier otro. Al seleccionar una forma ves los nodos de todos sus contornos, y puedes mover nodos, estirar jaladores, convertir curva/recta y agregar o quitar nodos igual que en el exterior. Si un hueco se queda con menos de 3 nodos, desaparece. **Soltar hueco** lo convierte en una forma independiente (con el mismo estilo de la original). Tocar dentro de un hueco selecciona lo que hay detrás, como debe ser.
- Relleno, contorno y grosor, con paleta rápida y selector libre de color.
- **Estilo de línea** (panel → **Trazo**; la opacidad está en **Color**): **esquinas** en punta, redondas o biseladas; **extremos** planos, redondos o cuadrados; trazo **sólido, de rayas, de puntos o mixto** (los guiones escalan con el grosor); **alineación** del contorno al centro, **dentro** o **fuera** de la forma (en formas cerradas, huecos incluidos); y **opacidad** independiente para relleno y contorno. Las formas nuevas heredan el estilo activo, y todo se conserva al duplicar, espejar, agrupar, sumar y restar, soltar un hueco, guardar proyectos y exportar a SVG o PNG. Dentro y fuera se resuelven con recortes (`clipPath`) dentro del SVG, así que se ven igual en navegadores y en editores.
- **Corte de las puntas** (panel → **Trazo** → *Corte: En ángulo*): en trazos abiertos y sólidos, cada extremo se corta en el ángulo que quieras, los dos **iguales** o cada uno por su lado. Con **Nodos** aparece un punto naranja en cada punta: gíralo con el dedo y se pega cada 15° y al ángulo de tus **guías** con imán.
- **Pluma ancha** (panel → **Trazo** → *Pluma: Ancha*): el trazo engorda y adelgaza según su dirección, como una plumilla de caligrafía. **Plumilla** es el ángulo y **Contraste** qué tanto cambia el grosor. Sigue siendo un trazo con nodos y jaladores, funciona con Pluma, Lápiz y simetría, y se combina con el corte. **De mi guía** copia el ángulo de una guía. Al exportar sale como forma rellena, para que se vea igual en cualquier programa; si vuelves a abrir ese SVG en Plumita, regresa como trazo editable.
- **Grosor variable** (panel → **Trazo** → *Perfil*): la línea engorda y adelgaza a lo largo de su recorrido. Hay perfiles para arrancar: parejo, punta al final, punta en los dos lados, panza, gota y cintura; **Voltear** los cambia de lado. Con **Nodos** aparecen rombos verdes: jálalos hacia afuera o hacia adentro para el grosor y a lo largo para moverlos; los circulitos agregan un punto nuevo y dos toques seguidos quitan uno. Sigue siendo una línea editable, se combina con la pluma ancha y con el corte, y al exportar sale como forma rellena que Plumita vuelve a abrir como trazo. No se aplica a líneas de rayas o puntos.
- **Lápiz con pulso** (panel → **Trazo** → *Lápiz* → *Pulso*): el grosor sale de cómo mueves el dedo: rápido adelgaza, lento engorda. Con una pluma digital que mida presión, usa la presión. **Cuánto** decide qué tanto se nota y **Puntas** si el trazo empieza y termina afilado. Se ve mientras dibujas y queda como línea de grosor variable, que puedes corregir con los rombos verdes. Plumita se va acostumbrando a tu velocidad. Si continúas una línea, lo que ya estaba dibujado conserva su grosor.
- **Puntitos:** un toque con el **Lápiz** deja un punto del grosor del trazo, con la forma de la plumilla si usas pluma ancha. Con pulso, si dejas el dedo apretado, engorda. En el extremo de una línea no pinta, para no estorbar cuando quieres continuarla.
- **Deformar** (panel → **Forma**): arco, onda, ojo de pez y perspectiva sobre lo que selecciones, sin la retícula de lettering. Varias formas se deforman como un solo dibujo. **Ajustar en el lienzo** muestra los puntos azules (curva) y rosas (lente). Cada trazo guarda su original: puedes mover, girar, escalar, duplicar o editar el dibujo y después cambiar la deformación o quitarla con **Ninguna** y **Ninguno**. **Fijar** olvida el original y deja poner otra deformación encima. También queda fijo si pasas el trazo a forma, si una pieza sale de la zona deformada o si la retícula de lettering lo adapta.
- Duplicar, llevar al frente, mandar atrás.
- **Copiar, cortar y pegar:** con *Mover* (o *Nodos* y una forma seleccionada) aparece una barrita con **Copiar, Cortar, Pegar, Duplicar, Máscara y Borrar**. Funciona entre proyectos y pestañas, y conserva grupos, máscaras y degradados. *Pegar en su lugar* usa la posición original. Lo copiado viaja como SVG, así que otros programas pueden leerlo, y también puedes pegar en Plumita un SVG copiado de otro lado. **Copiar código** (botón ☰) da el SVG limpio de lo seleccionado o, sin selección, de todo el dibujo.
- **Espejo:** crea una copia reflejada de la forma seleccionada, de lado a lado (↔), de arriba a abajo (↕) o las tres copias de los cuatro cuadrantes (✛). El eje puede ser el **centro del lienzo** (ideal para dibujar una mitad y completar la otra) o el **borde de la forma** (la copia queda pegada). La copia es editable como cualquier otra, y los jaladores y huecos se reflejan con ella.

**Color**
- **Código hexadecimal:** escribe `#ff8000`, `ff8000` o `#f80` en relleno o contorno (también `none`).
- **Usados:** fila con tus últimos colores (se guardan) y los colores del dibujo abierto, para reutilizar uno sin buscarlo en el selector.
- **Cuentagotas:** toca el 💧 de relleno o contorno y luego cualquier forma: toma su color. Si tocas la **foto de referencia**, toma el color de ese punto de la foto.

**Primera visita**
- Quien abre Plumita por primera vez ve la portada, trazada por Brujo en la propia Plumita, con tres opciones: **Jugar con el ejemplo**, **Empezar en blanco** o **🎲 Blackout**. Si ya hay un dibujo guardado en el navegador, no aparece. Se puede abrir después en ☰ → **🖼 Ver ejemplo**.

**Inspiración (para cuando estás en blanco)**
- **Formas-letra:** botón ☰ → **✨ Inspiración**. Una galería de piezas que parecen letras sin serlo, en dos familias: **geométrica** y **caligráfica** (pluma ancha). No usa fuentes ni escribe palabras: propone trazos a medio resolver para que tú los termines. Se ajustan **Resuelta** (de pedazos sueltos a casi alfabeto), **Inclinación**, **Grosor**, **Espacio**, **Piezas** y el ángulo de la **Pluma**.
- **Calcar** deja la pieza tenue de fondo: no se selecciona, no se exporta y se guarda con el proyecto. En panel → **Lienzo** la mueves, cambias de tamaño u opacidad, la quitas o la conviertes en formas. **Insertar** la mete como formas editables, un grupo por signo.
- **🎲 Blackout:** un toque y pone pieza y paleta al azar, con el lápiz listo para dibujar encima.
- **Favoritas (☆):** guarda la receta de la pieza en el navegador, así que puedes reabrirla y moverle.
- **Paletas con significado:** 22 (fuerza, luto, misterio, retro…), heredadas de LogoLab. La activa aparece en panel → **Color** → *Paleta*; sus colores se aplican a relleno o contorno según lo elegido en *Usados*.

**Retícula de lettering** (panel → **Lienzo**)
- De 1 a 12 **celdas**, una por signo, con línea **base**, **altura x**, **ascendente**, **descendente** e **inclinación** (hasta 30° en el panel y 45° en el lienzo). No usa fuentes: tú dibujas cada signo.
- **Ajustar** muestra puntos para mover las guías con el dedo: morado, kerning; verde, ancho y alturas; rojo, base y altura x; naranja, inclinación; azul, curva de la base. Arrastrar dentro mueve toda la retícula. **Listo** termina.
- **Base** curva la retícula completa, con imán y todo: **Recta**, **Arco** (hacia arriba o hacia abajo, hasta medio círculo), **Onda** (altura y vueltas) o **Mi trazo**, que usa como base la línea o el círculo que tengas seleccionado. **Llenar mi trazo** ajusta el tamaño de las celdas al largo de tu línea. **Letras** decide si van **Giradas** (se inclinan con la curva) o **Paradas** (siguen verticales y solo suben y bajan). La curva tiene un tope para que las letras giradas no se encimen por dentro.
- **Lente** deforma la retícula completa y se suma a la base, así que puedes tener letras en arco *y además* en perspectiva. **Ojo de pez** infla o chupa las letras alrededor de un punto: con **Ajustar**, el punto rosa del centro lo mueve y el de arriba cambia la fuerza. **Perspectiva** se aleja hacia el lado que elijas, o jalas cada esquina con los puntos rosas; tiene un tope para que las letras no se volteen. **Grosor** decide si los trazos se quedan **Parejos** o cambian **Con la distancia** (lo lejano más delgado). Un trazo largo se adelgaza a lo largo de su recorrido mientras se aleja, y sigue siendo línea.
- **El dibujo** decide qué pasa con tus letras cuando cambias la retícula. **Quieto:** no se mueven. **Se mueve:** cada letra viaja con su celda, sin deformarse. **Se adapta:** se deforman junto con la retícula, en vivo: el ancho de celda las ensancha, las alturas estiran cada zona por su lado, y la inclinación, el kerning y la curva también las cambian. El grosor del trazo no se deforma.
- **Doblar a la base** (con *Quieto* o *Se mueve*): dobla lo seleccionado o, si no hay nada seleccionado, todas las letras de la retícula. Si después cambias la base, toca otra vez el botón. Cada letra doblada guarda su versión recta, así que nunca se dobla sobre lo doblado, puedes cambiar la curva las veces que quieras y, con *Se adapta*, volver a **Recta** sin perder nada. Si editas una letra ya doblada, el cambio también pasa a su versión recta; si la sacas de la retícula, se suelta.
- **Imán:** los nodos se pegan a las líneas, a los lados inclinados y al centro de cada celda solo cuando están cerca; los jaladores se enderezan si van casi horizontales o casi con la inclinación; y al mover una forma, su borde de arriba o de abajo se pega a las líneas.
- **Kerning** por pares (botones o puntos morados). Con **Se mueve**, lo que hay en cada celda se mueve con ella; un fondo que ocupa casi todo el ancho se queda en su sitio.
- **Acomodar pieza** reparte la pieza de inspiración, un signo por celda y con la misma inclinación.
- No se exporta, se guarda con el proyecto y deshacer también la regresa.

**Guías** (botón redondo **Guías**)
- Juegos de **líneas paralelas** horizontales, verticales o diagonales, en una lista como la de capas. Cada juego tiene su color, ángulo, número de líneas, separación, ojo e **imán**. Funcionan con o sin la retícula de lettering.
- **Jala** decide para qué sirve el imán: **Nodos** (el nodo se pega a la línea), **Jaladores** (el jalador toma el ángulo de la guía desde su nodo, con el largo que tú le des, para que todas las curvas lleven la misma tendencia) o **Los dos**. Si dos guías se cruzan cerca, el nodo cae en el cruce, también con las líneas de la retícula.
- **🔒 Obligar el ángulo:** los jaladores siempre quedan exactos en ese ángulo. Sin candado, el imán solo jala cuando pasas cerca.
- **Ajustar** las mueve, rota y separa con el dedo. **Reflejar** copia el juego con la inclinación contraria.
- **Tomar de → Mis líneas** convierte en guías las líneas rectas seleccionadas; **Un jalador** copia el ángulo del nodo seleccionado.
- No se exportan, se guardan con el proyecto y no estorban al tocar el dibujo.

**Emblemas y efectos planos** (botón ☰ → **🛡 Emblemas**)
- **46 formas** (escudos, sello, corona, sol, luna, engrane, montaña, ojo, listón…), cada una con otra forma al centro, y **12 efectos:** plano, contorno, calcomanía, sombra dura, recorte, insignia, superposición, dividido, rayas, ecos, radial y rayos. Trae 16 ejemplos, después genera combinaciones al azar, y tus favoritos se guardan con ☆.
- Controles de **Redondeo** (en cualquier forma, incluso entre curvas), **Grosor**, **Tamaño del centro**, **Cantidad** y **Ángulo**; las 22 paletas, y un toque a los colores los rota.
- Con algo seleccionado, **Colocar** pone el emblema **arriba**, **al lado** o **detrás** de tu dibujo; si no cabe, centra y achica el conjunto.
- **Efecto en mi dibujo** (panel → **Forma** → *Efectos*) aplica esos efectos a lo que tengas seleccionado, por ejemplo tu lettering.
- Todo queda como trazos editables; recorte, dividido y rayas usan máscaras de verdad.

**Ayudas para trazar**
- **Imagen de referencia:** carga una foto (por ejemplo, de un dibujo en papel) y trázala a mano. Opacidad ajustable; la mueves y escalas con un dedo y pellizco. No se exporta.
- **Retícula** de 10, 20, 25, 50 o 100 px, con **imán** para que pluma, línea, nodos y jaladores salten a las intersecciones.
- **Guía de ícono** (no se exporta): marca la zona visible y el círculo seguro de **Android** (ícono adaptativo, 108 dp con 72 dp visibles y 66 dp seguros) y la máscara de esquinas de **Apple**.
- **Exportar assets para app:** un `.zip` con `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` (180×180, con fondo sólido) y `favicon.ico` (16, 32 y 48 px), más un `LEEME.txt` con las líneas listas para pegar en tu HTML y tu manifest.

<table>
  <tr>
    <td align="center"><img src="docs/img/fondo.jpeg" width="240" alt="Foto de un dibujo como imagen de fondo, con un trazo encima"><br><sub>Una foto de fondo con opacidad baja, para calcarla a mano</sub></td>
    <td align="center"><img src="docs/img/reticula.jpeg" width="240" alt="Cuadrícula sobre el lienzo con trazos alineados"><br><sub>Retícula con imán: todo cae en las intersecciones</sub></td>
  </tr>
</table>

**Proyectos**
- **Guardar** baja un archivo `plumita-AAAAMMDD-HHMM.plumita.json` con todo: trazos, tamaño del lienzo, retícula y la imagen de fondo con su opacidad y posición.
- **Abrir** continúa un proyecto guardado; **Nuevo** empieza un lienzo en blanco. Ambos preguntan antes de reemplazar lo que tengas. El archivo se valida antes de abrirse, así que uno ajeno o dañado no rompe nada.
- **Abrir también importa SVG**, incluidos los que exportó Plumita (vuelven idénticos) y los hechos con Illustrator, Inkscape u otras herramientas: cada forma queda como trazos con nodos y jaladores editables. Entiende rutas (rectas, curvas, arcos, relativas y absolutas), rectángulos, círculos, elipses, líneas y polígonos, grupos y transformaciones, y colores en atributos, `style` o clases CSS simples. Las formas con huecos, como una letra O, conservan el hueco.
  También lee máscaras y recortes (anidados incluidos), formas reutilizadas (`use`, `symbol`), estilos en la etiqueta `<svg>`, hojas CSS con cualquier selector y variables, todos los colores de CSS con su transparencia, `fill-rule`, medidas en porcentaje y SVG anidados.
- **Insertar** (botón ☰) agrega al dibujo abierto, sin borrar nada, un **archivo** SVG o proyecto, o **código SVG** pegado: un `<svg>` completo, etiquetas sueltas o solo los datos de un path. Llega centrado, a un tamaño razonable y seleccionado.
- Así puedes tener varios dibujos y volver a cualquiera. Los archivos son portables: guárdalos en tu nube o mándalos a otro teléfono.

**Pensado para móvil**
- **Panel con pestañas:** el cuadrito de color abre un panel con **Color**, **Trazo**, **Forma**, **Organizar** y **Lienzo**; recuerda la última que usaste. En pantallas anchas se acomoda a la derecha. Proyecto, insertar, exportar, íconos y pantalla completa están en el botón **☰**.
- Zoom y desplazamiento con dos dedos.
- **Zoom a la selección:** botón flotante ⌖ (acerca a lo seleccionado con margen y respetando las barras; sin selección, ajusta al lienzo; tocarlo otra vez regresa a la vista anterior) y, en el panel, pestaña **Lienzo**, la fila **Vista** con *A la selección*, *100 %* (1 unidad = 1 píxel, centrado en la selección) y *Al lienzo*. En escritorio: `Ctrl+2`, `Ctrl+1` y `Ctrl+0`.
- **Recortar al lienzo** (panel → **Lienzo**): esconde lo que se sale del lienzo mientras trabajas, como saldrá al exportar. No borra nada; con él encendido, lo que está fuera tampoco se selecciona al tocarlo.
- **Zona de toque ajustable** (8 a 28 px, por defecto 18; panel → **Lienzo** → *Zona toque*): el margen con que se agarran los nodos, los jaladores, los puntos del degradado y los trazos se mide en **píxeles de pantalla**, así que no cambia con el zoom. Cuando hay varios nodos juntos gana **siempre el más cercano al dedo**, no el primero de la lista.
- **Botón mano ✋** para mover el lienzo con un dedo sin cortar el trazo que estás haciendo.
- **Vista previa** (botón redondo del ojo): deja solo tu dibujo, sin guías, retículas, pieza para calcar, imagen de fondo ni selección, y junta los botones redondos en uno. Puedes mover el lienzo y acercarte. Toca el ojo otra vez, o cualquier herramienta, y todo regresa como estaba.
- **Cerrar trazo** con un botón, sin tener que atinarle al primer nodo.
- Si un segundo dedo cae a la mitad de un toque con la pluma, el nodo accidental se descarta solo.
- Pantalla completa y dos pestañitas (arriba y abajo) que pliegan las barras para dar más espacio al lienzo.
- Deshacer y rehacer (hasta 80 pasos).

**Exportar**
- **SVG** y **PNG** (×1, ×2 o ×4), con el tamaño de lienzo que elijas y fondo transparente o blanco.

---

## Cómo usarlo

1. Descarga `vectores.html`.
2. Ábrelo en el navegador (probado en Chrome para Android).
3. Listo. No hay nada que instalar.

o 1. En linea [Plumita en GitHub pages](https://mialmoga.github.io/Plumita/)

### Guía rápida

| Quiero… | Hago… |
|---|---|
| Guardar, abrir (proyecto o SVG) o empezar un dibujo | Botón ☰ → *Proyecto* |
| Elegir el tamaño del lienzo | Toca el botón con las medidas (arriba) |
| Exportar | Botón ☰ → *Exportar*: *SVG* o *PNG* |
| Cambiar color, trazo, imagen o retícula | Toca el cuadrito de color (arriba) para abrir el panel y elige la pestaña |
| Editar o soltar un hueco | Herramienta *Nodos*: toca un nodo del hueco y edítalo como cualquier otro. Para separarlo, panel → **Forma** → *Soltar hueco* |
| Seleccionar varias formas | Botón ☑ y toca cada forma; o con *Mover*, mantén pulsado y desliza sobre ellas |
| Ocultar, bloquear, renombrar o reordenar capas y objetos | Botón ▤ (flotante, a la derecha) |
| Poner una posición o tamaño exactos | Panel → **Organizar** → *Medidas exactas*: escribe el valor y pulsa Enter |
| Alinear o distribuir | Panel → **Organizar** → *Alinear y distribuir*; selecciona las formas y toca el botón |
| Una chispa para empezar | Botón ☰ → *✨ Inspiración* o *🎲 Blackout* |
| Dibujar letras a mano con guías | Panel → **Lienzo** → *Retícula de lettering* → *Activar* |
| Letras en arco, en onda o sobre mi línea | *Retícula de lettering* → *Base*, y *Doblar a la base* si ya las dibujaste |
| Letras en perspectiva o con ojo de pez | *Retícula de lettering* → *Lente*, con *El dibujo: Se adapta* |
| Curvar o poner en perspectiva un emblema o dibujo | Selecciónalo y panel → **Forma** → *Deformar* |
| Armar un logo con emblema y letras | Selecciona tus letras → ☰ → *🛡 Emblemas* → *Colocar* |
| Ponerle sombra dura o calcomanía a mi dibujo | Selecciónalo → panel → **Forma** → *Efecto en mi dibujo* |
| Ver solo mi dibujo, sin guías ni calco | Botón del **ojo** |
| Cambiar varias curvas de un solo jalón | **Nodos** → **☑**, escoge los nodos y jala un jalador |
| Que mis curvas lleven la misma inclinación | Botón **Guías** → *+ Diagonal* → *Jala: Jaladores* |
| Cortar la punta de una línea en diagonal | Panel → **Trazo** → *Corte: En ángulo* y gira el punto naranja con **Nodos** |
| Un trazo tipo caligrafía | Panel → **Trazo** → *Pluma: Ancha* |
| Una línea que termine en punta | Panel → **Trazo** → *Perfil* |
| Trazos con pulso, como firma | Panel → **Trazo** → *Pulso: Encendido*, y dibuja con el **Lápiz** |
| Agrupar o desagrupar | Panel → **Organizar** → *Grupo* |
| Copiar, cortar o pegar | Herramienta *Mover* → barrita de abajo a la izquierda |
| Agregar un SVG sin perder mi dibujo | Botón ☰ → *Insertar en este dibujo* |
| Recortar o perforar formas con otra | Selecciónalas (☑), con la máscara encima, y panel → **Forma** → *Máscara* |
| Mover, rotar o escalar una forma | Herramienta *Mover*: arrastra la forma, el círculo de arriba (rotar) o una esquina (escalar) |
| Tomar un color de otra forma o de la foto | Panel → **Color** → *Gotero* → toca el color |
| Usar un color exacto | Panel → **Color** → *Código*: escribe el hexadecimal |
| Hacer los íconos de una app | Activa la *Guía ícono*, dibuja dentro de la zona segura y exporta con *Exportar assets para app* (botón ☰) |
| Dibujar un rectángulo, elipse, polígono o estrella | Toca el botón de Línea (o `R` `E` `G` `S`) y elige la variante; ajustes en el panel → **Forma** → *Ajustes de formas* |
| Hacer una copia espejo | Selecciona la forma, panel → **Forma** → *Espejo*; elige el *Eje* (lienzo o forma) |
| Sumar o restar | Selecciona una forma cerrada con *Nodos*, panel → **Forma**, toca *Sumar* o *Restar* y luego toca la otra forma |
| Mover imagen de referencia | Panel → **Lienzo** → *Mover*, y arrastra o pellizca |
| Navegar sin tocar el dibujo | Botón ✋ (derecha) |
| Ganar espacio | Pestañitas ▲ ▼ y botón ☰ → *Pantalla completa* |

### En escritorio (ratón y teclado)

Pensado para el teléfono, pero también se lleva bien con una computadora:

| Acción | Atajo |
|---|---|
| Pluma, Lápiz, Línea/formas, Nodos, Mover, Convertir, ± Nodo | `1` a `7` (en el orden de los botones; `3` es la última forma usada), o `P` `N` `L` `A` `V` `C` `+` `-` |
| Línea, Rectángulo, Elipse, Polígono, Estrella | `L` `R` `E` `G` `S` |
| Cuentagotas de relleno / de contorno | `I` / `Shift+I` |
| Seleccionar todo / Agrupar / Desagrupar | `Ctrl+A` / `Ctrl+G` / `Ctrl+Shift+G` |
| Sumar o quitar una forma de la selección | `Shift` + clic con la herramienta Mover |
| Deshacer / Rehacer | `Ctrl+Z` / `Ctrl+Y` (o `Ctrl+Shift+Z`) |
| Duplicar la forma | `Ctrl+D` |
| Copiar / Cortar / Pegar / Pegar en su lugar | `Ctrl+C` / `Ctrl+X` / `Ctrl+V` / `Ctrl+Shift+V` |
| Guardar proyecto | `Ctrl+S` |
| Borrar | `Supr`: el nodo seleccionado o, si no hay nodo, la forma completa |
| Mano (mover el lienzo) | Mantén `Espacio` y arrastra; al soltar vuelves a tu herramienta |
| Terminar el trazo / deseleccionar / cerrar el panel | `Enter` / `Esc` |
| Panel de color y opciones | Clic derecho (se abre junto al cursor) |
| Zoom | Rueda del ratón |
| Zoom a la selección / 100 % / al lienzo | `Ctrl+2` / `Ctrl+1` / `Ctrl+0` |
| Mover el lienzo con el ratón | Botón central, o `Espacio` + arrastrar |

Los botones muestran su atajo al pasar el cursor por encima.

<table>
  <tr>
    <td align="center"><img src="docs/img/color-booleanas.jpeg" width="240" alt="Panel de color abierto y resultado de sumar o restar formas"><br><sub>Panel de color y booleanas: sumar y restar conservando las curvas</sub></td>
    <td align="center"><img src="docs/img/exportar.jpeg" width="240" alt="Cuadro de tamaño del lienzo con botones para descargar SVG y PNG"><br><sub>Tamaño del lienzo y exportación a SVG o PNG</sub></td>
  </tr>
</table>

### Del lienzo al archivo

<table>
  <tr>
    <td align="center"><img src="docs/img/exportando.jpeg" width="240" alt="Descarga del archivo en el teléfono"><br><sub>Exportando desde el teléfono</sub></td>
    <td align="center"><img src="docs/img/resultado.png" width="240" alt="PNG final creado con la herramienta"><br><sub>El PNG final, hecho con Plumita</sub></td>
      <td align="center"><img src="docs/img/resultado.svg" width="240" alt="PNG final creado con la herramienta"><br><sub>El SVG final, hecho con Plumita</sub></td>
  </tr>
</table>

---

## Instalar y usar sin internet

Plumita es una PWA: con el `site.webmanifest` se puede instalar desde el navegador y abrir como app, y con `sw.js` sigue funcionando **sin conexión**. El service worker usa *red primero*: si hay internet siempre carga la versión más reciente y el caché solo entra como respaldo. En cada release sube el número de `VERSION` en `sw.js` para limpiar cachés viejos. Los service workers solo funcionan sobre `https` (como GitHub Pages) o `localhost`, no abriendo el archivo directo.

## Privacidad

Todo ocurre en tu dispositivo. Los proyectos son archivos que tú guardas donde quieras. No hay cuentas, red ni analítica. El trabajo se guarda en el `localStorage` del navegador (`vec-doc`, `vec-ref`, `vec-grid`, `vec-ui`, `vec-clip`, `vec-insp`, `vec-fav`, `vec-ins`, `vec-pal`, `vec-em`, `vec-favem`, `vec-hi`, `vec-crop`), así que sigue ahí si recargas la página. Si la foto de referencia es demasiado pesada para el almacenamiento del navegador, simplemente no se recuerda al recargar, pero tu dibujo vectorial sí.

---

## Cómo funciona por dentro

Todo vive en un solo archivo, organizado por secciones comentadas: geometría, historial, interfaz, dibujo, gestos, estilo, booleanas, referencia y retícula, pantalla completa y pestañas.

- **Modelo:** cada trazo es una lista de nodos `{x, y, i, o, s}`, donde `i` y `o` son los jaladores de entrada y salida (relativos al nodo) y `s` indica si el nodo es suave. Los trazos cerrados pueden llevar `holes`.
- **Render:** SVG puro; el mismo `path` que se ve en pantalla es el que se exporta.
- **Entrada:** Pointer Events, con gestos de uno y dos dedos manejados a mano.
- **Pluma ancha:** la plumilla es una elipse. El trazo se estira a un espacio donde esa elipse es un círculo, ahí se calcula el contorno de un trazo normal y se regresa, así que todo sale en un solo contorno, sin uniones entre pedazos.
- **Booleanas con curvas:** se buscan las intersecciones entre los segmentos Bézier muestreándolos y afinando con Newton; se corta cada trazo en esos puntos con De Casteljau; cada pedazo se clasifica como dentro o fuera de la otra forma con un test de punto en polígono; y los pedazos que se quedan se vuelven a encadenar en contornos cerrados. Los huecos se pintan con la regla `evenodd`.
- **Imán:** redondea al múltiplo más cercano del tamaño de celda.

---

## Limitaciones conocidas

- Las booleanas ignoran los huecos de las formas que sumas o restas; el resultado sí puede traer huecos nuevos.
- Las booleanas funcionan sobre formas **cerradas**. Dos formas que comparten un borde exactamente coincidente pueden dar un resultado inesperado.
- Al **importar SVG** se omiten texto, imágenes y filtros; los patrones quedan en gris y la opacidad de un grupo se reparte entre sus formas; los degradados de forma o de contorno se leen (los que no se pueden resolver quedan en gris). Se leen esquinas, extremos, guiones y opacidad (los guiones se aproximan al más parecido de los cuatro tipos). Un SVG muy grande se reduce para caber en el lienzo (máximo 8000 px) y uno muy pequeño, como un ícono, se amplía.
- **Contorno a forma** aproxima el resultado con curvas de Bézier ajustadas (error de décimas de unidad), no es el desplazamiento matemático exacto; en trazos muy gruesos sobre curvas muy cerradas puede convenir revisar los nodos.
- Las capas son de un solo nivel (no hay subcapas); los grupos viven dentro de una capa, y un grupo con objetos en capas distintas se selecciona entero pero solo con lo que esté visible y desbloqueado.
- Los efectos de emblema recolorean con la paleta elegida (se pierden los colores y degradados originales; deshacer los regresa) y los que usan máscara quedan en dos o tres grupos: selecciónalos juntos o cópialos recién insertados.
- En la simetría vinculada, las copias no se editan directamente (se edita el original); mover, rotar o escalar el original mueve sus copias reflejadas, y Alinear/Distribuir miden solo el original. Si cambias el tipo o los ejes, todos los objetos vinculados se recalculan; **Desvincular** antes si quieres conservarlos como estaban.
- Las formas básicas no son «formas vivas»: una vez dibujadas, sus lados, puntas o esquinas se editan con los nodos, no con los ajustes.
- El cuentagotas toma el color de la primera parada; no hay degradados de malla ni cónicos.
- Los grupos son planos (no hay grupos dentro de grupos) y las operaciones de pathfinder piden una sola forma, así que desagrupa antes de usarlas.
- No hay texto. En las máscaras, las formas que ya estaban agrupadas pierden su grupo anterior; un proyecto con máscaras abierto en una versión vieja de Plumita se ve sin ellas.
- La pantalla completa depende del navegador; Safari en iPhone no la permite en páginas web.
- Está probado en Chrome para Android y con pruebas automáticas de la lógica geométrica. En otros navegadores puede haber detalles por pulir.

---

## Créditos

- **Brujo**: idea, dirección de producto, pruebas en el teléfono y todas las observaciones que fueron moldeando la herramienta, como el botón de mano y el de cerrar trazo.
- **Claude (Anthropic)**, modelo Claude Sonnet 5.5: diseño de la arquitectura y escritura del código, en conversación con Brujo.

Se construyó por etapas, probando cada una en un teléfono real antes de seguir con la siguiente.

---

## Licencia

Copyright © 2026 Brujo. [GPL v3 o posterior](LICENSE).

Puedes usarla, estudiarla, cambiarla y compartirla. Si distribuyes una copia o una versión modificada, gratis o cobrando, tienes que entregar también su código fuente, bajo esta misma licencia y conservando los créditos. Nadie puede convertirla en software cerrado.

Lo que dibujas con Plumita es tuyo: la licencia cubre el programa, no tus dibujos.

Las versiones publicadas antes de este cambio salieron con licencia MIT.
