Buenas Enric,

Prevision:
Crear subcarpetas en las que almacenan las imagenes seleccionadas en cada una, que puedes cambiar el nombre tanto de las carpetas como de las imagenes (sin que se desconfigure el codigo).

Codigo:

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