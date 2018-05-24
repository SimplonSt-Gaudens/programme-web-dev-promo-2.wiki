# Semaine 7
## Objectifs 
* Continuer sur Javascript
* Consolider les acquis

## Mardi
### Correction des exercices rendus

### Veille de la semaine
* mardi : media-queries,
* mercredi : les rôles dans une équipe Agile,
* jeudi : Merise,
* vendredi : UML.

### Ajax
![C'est du propre](http://scrat.hellocoton.fr/img/classic/avis-ajax-5000-je-nettoie-tout-distribues-gratuitement-13137164.jpg)
* [D'habitude, sur une page web, le fonctionnement est asynchrone :](https://fr.wikipedia.org/wiki/Client-serveur) l'utilisateur clique, les infos sont envoyées par le navigateur puis traitées par le serveur web. Des infos sont renvoyées par le serveur web et affichées par le navigateur.
* Avec Ajax, des infos sont envoyées et traitées "en direct". 
* Un exemple? Sur un formulaire classique, vous remplissez les champs, cliquez sur le bouton et recevez des infos en retour (pour savoir si vous avez bien rempli le formulaire, par exemple). Avec Ajax, les infos sont envoyées au fur et à mesure que vous remplissez les champs, sans autre intervention de l'utilisateur. 
* Pour cela, il vous faudra donc du HTML (et du CSS pour que ce soit joli), du javascript (et l'objet [XMLHttpRequest](https://openclassrooms.com/courses/dynamisez-vos-sites-web-avec-javascript/xmlhttprequest-1)), maîtriser le DOM et connaître XML.

#### XML ?!
* XML reprend le même objectif que celui qu'on a vu pour JSON : stocker des données dans un fichier. Sauf qu'il utilise pour cela une syntaxe bien précise, avec notamment des balises (comme HTML). Ca donne quelque chose comme ça (en l'indentant, ce sera tout de suite plus lisible... comme HTML) : 

      `<?xml version="1.0"?>`
       `<contact-info>`
       `<name>Tanmay Patil</name>`
       `<company>TutorialsPoint</company>`
       `<phone>(011) 123-4567</phone>`
      `</contact-info>`

#### OK mais comment ça marche? 
* [JSON/AJAX/jQuery](http://www.alsacreations.com/article/lire/1161-json-ajax-jquery-jsonp-getjson.html)
* [La doc qui va bien](http://api.jquery.com/jquery.ajax/)

#### Des liens pour mieux comprendre
* [La page wikipedia](https://fr.wikipedia.org/wiki/Ajax_(informatique))
* [Soudain, tout devient plus clair](https://developer.mozilla.org/fr/docs/AJAX/Premiers_pas)
* [XML sur Openclassroom](https://openclassrooms.com/courses/structurez-vos-donnees-avec-xml/qu-est-ce-que-le-xml)
* [XML en détail](https://www.w3.org/XML/)
* [Une petite présentation d'Ajax](http://boulogne.simplon.co/wp-content/uploads/2016/02/Tutoriel-JQuery-Ajax-Introduction.pdf)

#### Exercices
##### Le formulaire client
Créer  un fichier JSON  contenant  des  informations  sur  un client (nom, prénom, âge, profession, email, téléphone etc...) 
Créer une liste déroulante avec les noms des clients de la base et  lorsque  que  vous  sélectionnez  un  client,  l'ensemble de ses  informations apparaissent plus bas avec AJAX. 

##### API
* [Avant de commencer : ExpressJs](http://expressjs.com/fr/)
* [Avant de commencer : ExpressJS sur OC](https://openclassrooms.com/courses/des-applications-ultra-rapides-avec-node-js/le-framework-express-js)
* [Avant de commencer: tuto en ligne de commande](https://github.com/azat-co/expressworks)

######Les consignes
sur une page, prévoyez les fonctionnalités suivantes : 
**Step 1 : Météo**
Afficher la météo de Toulouse (température en °C et description). Utilisez une requête vers OpenWeather.

**Step 2 : Heure**
Afficher l'heure actuelle en France, l'heure de Tokyo et de San Francisco. Utiliser une requête vers TimeApi. Vous pouvez utiliser MomentJS pour rendre la manipulation des dates plus simples.

**Step 3 : Adresse**
Récupérer la latitude et la longitude de Saint-Gaudens. Utiliser une requête vers GoogleMaps Api (pas la peine de clé API si vous ne faites pas bcp de requêtes).

**Step 4 : Itinéraire**
Récupérer le temps et la distance d'un itinéraire de Toulouse à St Gaudens. Utiliser une requête vers GoogleMaps API.

**Bonus : Tout-en-un**
L'utilisateur saisit une ville pour obtenir : 
* la météo
* l'heure
* la latitude et la longitude
* le temps et la distance depuis St Gaudens.


## Mardi
### Kata
Développez la fonction getMiddle(input_text) : 
* Si input_text contient un nombre impair d'éléments, la fonction renvoie le caractère du milieu.
* Sinon, elle renvoie les deux caractères du milieu.

**Exemples:**

* getMiddle("test") renvoie "es"
* getMiddle("testing") renvoie "t"
* getMiddle("middle") renvoie "dd"
* getMiddle("A") renvoie "A"



### On reprend Ajax calmement

``` javascript
function traiteResultat(){
	console.log("resultat", this.responseText);
	var data = JSON.parse(this.responseText);
	console.log('Nom 0', data.participants[0].nom);
}

var requete = new XMLHttpRequest();
requete.onload = traiteResultat;

requete.open("get", "users.txt", true);
requete.send();


{
	"participants":[
		{
			"id":1,
			"nom":"Durant",
			"prenom":"Lea"
		},
		{
			"id":2,
			"nom":"Dupond",
			"prenom":"Joe"
		},
		{
			"id":3,
			"nom":"Martin",
			"prenom":"Jean"
		}
	]
}

```

:warning: Une étrangeté est à noter dans ce 1er exemple très basique : la référence à `this.responseText``
 dans la fonction `traiteResultat()`.

En fait, écrit de cette manière, traiteResultat s'éxecute dans le contexte ( aussi appelé **scope** )ππ de l'objet `requete` et non pas
 dans le contexte  "global" du script.

  En effet, si on essaye de logger `this` dans la fonction, on s'aperçoit que `this` renvoie en fait
  à l'objet XMLHttpRequest...

```javascript
function traiteResultat(){
	console.log("scope", this);
	// ...
}
```

C'est une des particularités du javascript 5 : le *scope* d'une fonction n'est pas forcèment celui dans lequel on
déclare la fonction.


Ici le scope dans lequel s'éxecute la fonction après réception des données, et celui de l'objet `requete`.

Oui et alors ? me direz vous...
Et bien le problème, est que, dans l'état, on ne pourra pas appeler les méthodes déclarées dans le contexte globale depuis la fonction `traiteResultat()`...

La solution ?

1. Il existe une "obscure" fonction **bind()** en javascript, qui permet de choisir le contexte dans lequel s'éxecutera une fonction.

2. on récuperera la valeur de responseText à partir de l'event, ou plutôt le target de l'event.


```javascript
/* la déclaration du paramètre event est facultative, mais son utilisation nous permet de récupérer
la référence de l'objet XMLHttpRequest, dans la mesure où c'est lui qui émet l'event,
et que par conséquent, c'est lui le target.
*/

function traiteResultat(event){
	console.log("resultat", event.target.responseText);
	var data = JSON.parse(event.target.responseText);
	console.log('Nom 0', data.participants[0].nom);
}

var requete = new XMLHttpRequest();

/* l'ajout de bind(this) permet de définir que l'on veut que
la fonction traiteResultat soit
 executée dans le contexte courant*/
requete.onload = traiteResultat.bind(this);

requete.open("get", "users.txt", true);
requete.send();
```

**Ancienne méthode IE9& -**

[ cf Ajax - OpenClassRoom ](https://openclassrooms.com/courses/dynamisez-vos-sites-web-avec-javascript/xmlhttprequest-1)

```javascript
function onLoadingState(event){
	console.log('data');
	if (requete.readyState === requete.DONE && requete.status === 200) {
		console.log('resultat', requete.responseText);
		var data = JSON.parse(requete.responseText);
		console.log('Nom 0', data.participants[0].nom);
	}
}

var requete = new XMLHttpRequest();
requete.addEventListener('readystatechange', onLoadingState );

requete.open("get", "users.txt", true);
requete.send();
```

## Mercredi
### Révisions

## Jeudi
### Randori : Nombres premiers
* Rédigez une fonction isPrime(num) qui renvoie un booléen (true si le nombre est premier, false sinon). 

### [Mini-CRM](https://github.com/SimplonSt-Gaudens/Mini-CRM-1) Le retour !

## Vendredi
### Show & tell
* Thibault : Cloud Computing
* Raphaël : React
* Jef : cycle en V
* Cyril : modèle MVC.