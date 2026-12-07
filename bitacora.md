* Bitacora - paina code consult

Nombre: Duban Felipe Sarmiento vera
Tema:** Pagina de consultor de software con html y css

* Paso 1 = Mirar el modelo
Primero mire la imagen del modelo y anote las partes menu portada con foto
los logos de empresas las tarjetas de servicios el proceso de 4 pasos y el final

*Paso 2 = Carpetas
Cree la carpeta code consult y adentro css img y paginas para no tener todo
revuelto

* Paso 3 = el index.html
Hice la estructura con header varias section y un footer le puse un id a cada
seccion = inicio, servicios, proceso, empresas y  contacto

* Paso 4 = menu que funciona
los links del menu usan href="#servicios" y asi Eso hace que al darle clic
baje a esa parte y que el id y el href tienen que llamarse igualito

* Paso 5 = los 5 logos
Cada logo es un link <a> a otra pagina dentro de la carpeta paginas
Cada pagina tiene una foto y una descripcion corta

* Paso 6 = el css
Empece con el fondo oscuro y las variables de color en root Despues usee
flex para la portada y grid para las tarjetas y los pasos

* Paso 7 = Efectos
le puse hover a los logos y a las tarjetas para que cambien de color
tambien el scroll-behavior = smooth para que baje suave.

* Paso 8 - Celular
Con @media (max-width: 800px) hice que se acomode en pantallas chiquitas.

* Problemas que tuve: - cambie el nobre de la carpeta pricipal y se borro gran 
parte del ptoyecto sin guardar
-la imagen no cargaba en las paginas de empresa: era la ruta, tocaba ../img/
-las tarjetas se veian pegadas, arregle con gap
-me toco revisar que el nombre de las fotos coincidiera con el del codigo 
-no alcance a organizar todas la inagenes que se viera todo 

* Lo que apreni
Rutas relativas, flex, grid, anclas y hover.