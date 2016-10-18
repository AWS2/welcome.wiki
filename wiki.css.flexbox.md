#Welcome Wiki
##Documentació de l'arxiu CSS-Flexbox

###1- Escollir un projecte
Vam escollir Flexbox perqué era totalment nou per a nosaltres i podiem aprendre una eina nova i poc coneguda. Era tot un repte.   
Al començament vam trobar poca informació i no sabiem per on començar, però poc a poc vam anar trobant el camí fins a trobar el codi adient per a fer que el Flexbox fes la seva feina.

###2- Modificació del codi

Per realitzar la modificació de la la aparença vam utilitzar el flexbox com es pot veure en el codi css que utilitzant alguns tags específics del codi ens permetia modificar al nostre gust el visionat de la web:

.container{
	display: flex;
	flex-wrap: wrap;
	justify-content: space-around;
	display: -webkit-flex;
    width: 400px;
    height: 250px;
    }

.item {
  width: 100px;
  height: 100px;
  margin-top: 80px;
  margin: 20px;
}

Posteriorment vam inserta dos div que en permetien ellaçar-los amb el css per tal de que els resultat es visualitzessin:
    \\echo '<div class="container">';
echo '<div class="item">';