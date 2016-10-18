#Add flexbox css#

The development made on the ‘welcome’ project have been to improve the look&feel using the css flexblox property.

To achieve this purpose, we added three new tags on the index.php file. First one is the tag <link.... href="flexbox.css"....></link> that includes new properties for the new look&feel. 

The other two are “div” to wrap the code that will be manipulate by the css properties. This new divs are necessary to be referenced on the css file.

All new lines have been highlighted with bold.

 ```php
    <!DOCTYPE html>
    <html lang="en">
    <head>
    **<link rel="STYLESHEET" type="text/css" href="flexbox.css"></link>**
    <meta charset="UTF-8">
    <title>Document</title>
    </head>
    <body>
      <h1>AWS2 Matrix World</h1>
      <ul>
      <?php


      **echo "<div class='flex-container'>";**

      $imgs = scandir("./img",SCANDIR_SORT_ASCENDING);
      foreach( $imgs as $img ) {   
        if( substr($img,-3)=="jpg" ) {
            $name = substr($img,0,-4);
               ** echo "<div class='flex-item'>";**
                echo "<a href='profile/$name.html'>\n";
                echo "<img src='img/$img' width='130'><br/>\n";
                echo $name."</a>";
               ** echo "</div>";**
                echo "<br/><br/>\n\n";
          }
      }
      **echo "</div>";**
       ?>
    </ul>
    </body>
    </html>
```

The goal of the new styles are to align the image elements in the center, to add 22% width and add padding to each block and the picture contained. 

When the element doesn’t fit on the screen, the flex-wrap property makes the next element to jump under the current one to adapt the content to the screen of our device.

```css
    .flex-container {
        display: -webkit-flex;
        display: flex;
        -webkit-justify-content: center;
        width: 100%;
        height: 100%;
        background-color: white;
        clear: left;
        flex-wrap: wrap;
    }

.flex-item {
    background-color: #99ccff;
    width: 22%;    
    margin: 10px;
    text-align: center;
     -webkit-align-content: center;

}
```
This class sets the widht at 80% and padding at 5% of the image inside of the flex-item class.


```css
.flex-item img {
    
    width: 80%;
    /*height: 100%;*/
    padding: 5%;
}
```

Alingment the text in the center
```css
 h1{
	text-align: center;
 }

```
Sets background color and text color
```css
 body{
	background-color: #99ccff;
	color: white;
 }
```