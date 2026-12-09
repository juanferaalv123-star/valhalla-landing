Titulo: Valhalla landing page
Nombre: Juan Felipe Ramos Alvarez
Clan: Nakamoto
Cohorte: 8

Link Repo:
Link Pagina:


Decisiones tecnicas

Uso de Flexbox y Grid para organizar los elementos

Decidí utilizar Flexbox en el encabezado para distribuir el logo, el nombre de la marca y el menú de navegación en una misma fila. También utilicé Grid y Flexbox para organizar las secciones y distribuir textos, imágenes y tarjetas. Elegí estas herramientas porque facilitan la alineación de los elementos y permiten adaptar el diseño a diferentes tamaños de pantalla.

Grid con dos hijos en "Nosotros" (y por qué no usé Grid en "Servicios")

En "Nosotros" el contenido es se compone de dos columnas: texto a un lado, imagen al otro. Para eso Grid es ideal: grid md:grid-cols-2 reparte las dos columnas en partes iguales y items-center las alinea verticalmente.

El error original que cometi era que el grid tenía cinco hijos directos (span, h2, p, img y el botón), y Grid coloca cada hijo en su propia celda. Por eso el texto y el botón quedaban separados. La solución fue agrupar todo el texto en un solo div, así el grid queda con solo dos hijos: texto e imagen.

En "Cómo funciona" usé Flexbox (flex flex-col md:flex-row) porque ahí la lógica es distinta: no es una cuadrícula, sino dos bloques que se apilan en móvil y van en fila en escritorio. Flexbox es más natural para una dirección única (fila o columna) y para alinear un ícono junto a su texto en cada servicio (flex items-start gap-4).

Regla que apliqué: Grid cuando pienso en columnas y filas a la vez; Flexbox cuando pienso en una sola línea de elementos.

Creación del menú de navegación

Decidí crear el menú utilizando Tailwind CSS, mediante las etiquetas <nav>, <ul>, <li> y <a>. No necesesitaba JavaScript porque el menú solamente debía permitir navegar entre las páginas de Inicio, Servicios y Contacto. Utilicé enlaces href para dirigir al usuario a cada sección o archivo HTML, y clases de Tailwind para controlar su distribución, separación y apariencia.


Retos encontrados y como los resolvi

Comprensión de las clases de Tailwind CSS
- Reto: Algunas clases eran difíciles de entender y no sabía exactamente qué función cumplían, como shrink-0, snap-start y w-[85%].
- Solución: Fui analizando la función de cada clase y cómo combinarlas para conseguir los resultados que necesitaba sin escribir tanto CSS tradicional.

Distribución del contenido de la página
- Reto: Me costaba organizar correctamente los textos, las imágenes y algunas secciones del codigo estaban mal organizadas.
- Solución: Analize y reorganize Flexbox y Grid para distribuir el contenido en columnas y conseguir una estructura más ordenada.

Posicionamiento de elementos
- Reto: Tuve problemas para mover algunos elementos, como los botones, textos y enlaces, hacia arriba, abajo o hacia los lados.
- Solución: Busque en la documentacion de tailwind y en distintas paginas sobre como se organizan estos elementos y como deben ir organizados 