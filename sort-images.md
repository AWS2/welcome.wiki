# Sort-images

En nuestra rama lo que hemos realizado ha sido la función de ordenar las imágenes por orden alfabético, con y sin case sensitive.

Lo primero de todo fue crear un par de botones para las funcionalidades (habrá espacios a lo largo del código en las etiquetas para mostrarlas correctamente por pantalla):

**_< button id="sensitive">Ordenar (case sensitive)< /button>_**

**_< button id="insensitive">Ordenar (case insensitive)< /button>_**

Y después asignamos con javascript las funciones al hacer click en los botones, la primera ordena con case sensitive que es como viene por defecto la página y la segunda con case insensitive:

**_< script type=" text / javascript" >_**

**   _document.getElementById("sensitive").onclick = function () {    _**

**       _location.href = "index.php";_**

**   _};_**

**_< /script>_**

**_< script type=" text/ javascript">_**
   **_document.getElementById("insensitive").onclick = function () {    _**
       **_location.href = "index.php?order=alpha";_**
   **_};_**
**_< /script>_**

Ahora solo nos queda indicar como mostrar las imágenes antes de mostrarlas por el foreach, en caso de que hayamos seleccionado case insensitive, order será alpha y entrará en la condicion del if que realiza la ordenacion: 

**_<ul>_**
**_<?php_**
    **_$imgs = scandir("./img",SCANDIR_SORT_ASCENDING);_**
    
    **_if(isset($_GET['order'])){_**
        **_if($_GET["order"]=="alpha"){_**
            **_natcasesort($imgs);_**
        **_}_**
    **_}_**
    
    **_foreach( $imgs as $img ) {    _**
        **_if( substr($img,-3)=="jpg" ) {_**
            **_$name = substr($img,0,-4);_**
            **_echo "<li>\n";_**
            **_echo "<a href='profile/$name.html'>\n";_**
            **_echo "<img src='img/$img' width='130'><br/>";_**
            **_echo $name."</a>";_**
            **_echo "<br /><br />\n";_**
            **_echo "</li>\n\n";_**
        **_}_**
    **_}    _**
**_?>_**
**_</ul>_**