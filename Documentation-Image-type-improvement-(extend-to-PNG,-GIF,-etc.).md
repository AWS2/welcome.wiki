En el nostre projecte hem hagut de modificar el codi perquè pugui agafar imatges **png** i **gif**. Per poder fer això hem modificat el **if** i hem afegit un **or** amb la funció **substr** amb l'extensions **png** i **gif** tant com si l'extensió està en minúscules com si està en majúscules.

```
<?php
	$imgs = scandir("./img",SCANDIR_SORT_ASCENDING);
	foreach( $imgs as $img ) {
		
		if( substr($img,-3)=="jpg" or substr($img,-3)=="JPG" or substr($img,-3)=="png" or substr($img,-3)=="PNG" or substr($img,-3)=="gif" or substr($img,-3)=="GIF" ) {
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