#Welcome Wiki
##Documentation of the archive CSS-Flexbox

###1- To choose a project
We chose Flexbox because it is aboslutely new for us and we'll can learn a new skill, this skill unkonown.
At the beginning, we don't found any information and we don't know how to start with the project, but little by little, we reach the way to find the right code to do a table flexbox

###2- Code modification

To make the modifications of the skin, we use flexbox. You can see in the css code that we use some specifics tags, we can modify code to our liking the appearence of the web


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

    ```php
    echo '<div class="container">';
    ```
    ```php
    require_once('lib/autoloader.php');
    ```

  
    ```php
    echo '<div class="container">';
    ```

  echo '\<div class="item">';

#### PHP >= 5.3 without composer
  1. You need only **composer** folder. To get it clone repo:

    ``` sh
    $ git clone https://github.com/pubnub/php.git ./pubnub-php
    ```

  2. Copy **composer/lib** folder to your project and include **autoloader.php** file.
  3. Require autoloader.php:

    ```php
    require_once('lib/autoloader.php');
    ```

#### PHP >= 5.3 with composer
  1. Add **pubnub** package to your composer.json file:

    ``` json
    {
        "require": {
            "pubnub/pubnub": "3.8.*"
        }
    }
    ```
  2. Run ```composer install``` from command line

### PHP API