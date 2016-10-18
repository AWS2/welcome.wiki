###1-Prevision: 
Crear subcarpetas en las que almacenan las imagenes seleccionadas en cada una, que puedes cambiar el nombre tanto de las carpetas como de las imagenes (sin que se desconfigure el codigo).

###1-Codigo: 
Con esta parte del codigo lo que creamos es un desplegable para escoger la carpeta que queremos abrir para mirar las imagenes.
```html
<FORM action='index.php' method='post'>
<SELECT name="carpeta">
```
```php
<?php
		$dir = opendir("img");
		$arxiu = readdir($dir);
		
			while( $arxiu!==false )
			{
				if($arxiu!='..' && $arxiu!= '.'){
				echo '<OPTION value="'.$arxiu.'">'.$arxiu.'</option>';
			}
				$arxiu = readdir($dir);
			}
		closedir($dir);
?>
</SELECT>
```

- Con este INPUT logramos hacer el boton para enviar al codigo, cual es la carpreta seleccionada para que se abra.
```html
<INPUT type="submit" value="abrir carpeta"/><br />
```
- Atraves del INPUT anterior, lo guardamos, en $_POST, y abrimos on la ruta img/$_POST, que es la carpeta donde estan las subcarpetas con las imagenes. Y la excepcion del IF es para que no e lea las carpetas ".." y "."
```php
<?php
if(isset($_POST["carpeta"])){
$ruta = "img/".$_POST["carpeta"]."/"; // Aqui indicamos ruta
 $filehandle = opendir($ruta); // con opendir abrimos las carpeta que hemos seleccionado anteriormente
  while ($file = readdir($filehandle)) {
   if ($file != "." && $file != "..") {
    $tamanyo = GetImageSize($ruta . $file);
            ?>
     <img src="<?php echo $ruta.$file ?>" width="150px"><br>    
            <?php
   } 
  } 
closedir($filehandle); // cerramos archivo
}
?>
```