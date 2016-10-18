En nuestra rama lo que hemos realizado ha sido la función de ordenar las imágenes por orden alfabético, con y sin case sensitive.

Lo primero de todo fue crear un par de botones para las funcionalidades:

```html
    <button id="sensitive">Ordenar (case sensitive)</button>
    <button id="insensitive">Ordenar (case insensitive)</button>
```

Y después asignamos con javascript las funciones al hacer click en los botones, la primera ordena con case sensitive que es como viene por defecto la página y la segunda con case insensitive:

```javascript
    <script type="text/javascript">
       document.getElementById("sensitive").onclick = function () {
           location.href = "index.php";
       };
    </script>

    <script type="text/javascript">
       document.getElementById("insensitive").onclick = function () {
            location.href = "index.php?order=alpha";
       };
    </script>
```

Ahora solo nos queda indicar como mostrar las imágenes antes de mostrarlas por el foreach, en caso de que hayamos seleccionado case insensitive, order será alpha y entrará en la condicion del if que realiza la ordenacion: 

```html
    <ul>
```
```php
    <?php
       $imgs = scandir("./img",SCANDIR_SORT_ASCENDING);
    
        if(isset($_GET['order'])){
            if($_GET["order"]=="alpha"){
                natcasesort($imgs);
            }
        }
    
        foreach( $imgs as $img ) {
            if( substr($img,-3)=="jpg" ) {
                $name = substr($img,0,-4);
                echo "<li>\n";
                echo "<a href='profile/$name.html'>\n";
                echo "<img src='img/$img' width='130'><br/>";
                echo $name."</a>";
                echo "<br /><br />\n";
                echo "</li>\n\n";
            }
        }
    ?>
```
```html
    </ul>
```

**Daniel Mojonero y Aitor Poncelas**