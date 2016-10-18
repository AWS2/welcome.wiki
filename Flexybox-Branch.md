Add flexbox css
La mejora que hemos realizado sobre el proyecto welcome ha sido dar una apariencia más atractiva mediante el uso de la propiedad flexbox de css3.

Para ello, hemos incluido tres linea de codigo en el index.php, para indicar sobre que fichero se debia extraer la información sobre el style encontramos la rimera linea <link.... href="flexbox.css"....></link>. En ella indicamos que archivo contendra las propiedades que dan la nueva imagen al index.php. Las otras dos lineas encierran parte del codigo en 'div' a los cuales asignamos las clases a las que perteneceran. Esto será necesario para poder referirnos a estas partes del codigo en el fichero flexbox.css. (Todas las lineas modificadas las encontramos resaltadas en negrita).

 ```php
    <!DOCTYPE html>
    <html lang="en">
    <head>
    <link rel="STYLESHEET" type="text/css" href="flexbox.css"></link>
    <meta charset="UTF-8">
    <title>Document</title>
    </head>
    <body>
      <h1>AWS2 Matrix World</h1>
      <ul>
      <?php


      echo "<div class='flex-container'>";

      $imgs = scandir("./img",SCANDIR_SORT_ASCENDING);
      foreach( $imgs as $img ) {   
        if( substr($img,-3)=="jpg" ) {
            $name = substr($img,0,-4);
                echo "<div class='flex-item'>";
                echo "<a href='profile/$name.html'>\n";
                echo "<img src='img/$img' width='130'><br/>\n";
                echo $name."</a>";
                echo "</div>";
                echo "<br/><br/>\n\n";
          }
      }
      echo "</div>";
       ?>
    </ul>
    </body>
    </html>
```
En el fichero flexbox.css es donde encontramos la propiedades que ahora dan formato a nuestro index.php. Las lineas de codigo que componen este fichero css son las que explicaremos a continuación:


Este código centra los elementos imagen en el cuerpo de la página y la propiedad **flex-wrap** provoca que, al no caber los elementos, si se reduce la pantalla se iran recolocando en la parte inferior, de manera que se adapata al dispositivo donde está ejecutando el código.
```css
    .flex-container {
        display: -webkit-flex;
        display: flex;
        -webkit-justify-content: center;
        float: center;
        width: 100%;
        height: 100%;
        background-color: white;
        clear: left;
        flex-wrap: wrap;
    }

```

Esta clase proporciona una anchura de un 22%, le da margenes a cada bloque con su foto y alinea su contenido
en el centro

```css

.flex-item {
    background-color: #99ccff;
    width: 22%;    
    margin: 10px;
    text-align: center;
     -webkit-align-content: center;

}
```
Esta clase le proporciona una anchura del 80% de su contenido padre,que es la clase flex-item
y le da un padding interior de 5%.

```css
.flex-item img {
    
    width: 80%;
    /*height: 100%;*/
    padding: 5%;
}
```

```css
.first {
    -webkit-order: -1;
    order: -1;
}
```
Alinea el texto en el interior de la etiqueta h1 en el centro.
```css
 h1{
	text-align: center;
 }

```
Formatea el cuerpo de la página con un color de fonde y un color de texto.
```css
 body{
	background-color: #99ccff;
	color: white;
 }
```