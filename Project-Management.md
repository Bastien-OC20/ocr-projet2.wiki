# Overview
Ce projet a été réalisé en [Html5](https://fr.wikipedia.org/wiki/HTML5) et [css3](https://fr.wikipedia.org/wiki/Feuilles_de_style_en_cascade#CSS3). Pour plus de facilité a gérer le "mobile first", j'ai choisi d'utiliser [Bootstrap](https://getbootstrap.com/) comme Framework pour gérer le responsive. 

## Procéder
- **Installation :**
Étant un Framework, Boostrap utilise un content delivery network (CDN), ou réseau de diffusion de contenu, qui est constitué d’ ordinateurs reliés en réseau à travers Internet et qui coopèrent afin de mettre à disposition du contenu ou des données à des utilisateurs. 
<br><br>En ajoutant ces balises dans le **head** de ma page web, je peux alors faire appel aux différentes feuilles de style en ligne, comme par exemple la feuille de style permettant de gérer les petites tailles d'écrans.

**Latest compiled and minified CSS**

    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css" integrity="sha384-HSMxcRTRxnN+Bdg0JdbxYKrThecOKuH5zCYotlSAcp1+c8xmyTe9GYg1l9a69psu" crossorigin="anonymous">

**Optional theme**

    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap-theme.min.css integrity="sha384-6pzBo3FDv/PJ8r2KRkGHifhEocL+1X2rVCTTkUfGk7/0pbek5mMa1upzvWbrUbOZ" crossorigin="anonymous">

**Latest compiled and minified JavaScript**

    <script src="https://stackpath.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js" integrity="sha384-aJ21OjlMXNL5UyIl/XNwTMqvzeRMZH2w8c5cRVpzpU8Y5bApTppSuUkhZXN0VxHd" crossorigin="anonymous"></script>

Et celles-ci après la balise **body** 

     <script src="https://code.jquery.com/jquery-3.3.1.slim.min.js" integrity="sha384-q8i/X+965DzO0rT7abK41JStQIAqVgRVzpbzo5smXKp4YfRvH+8abtTE1Pi6jizo" crossorigin="anonymous"></script>

     <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.7/umd/popper.min.js" integrity="sha384-UO2eT0CpHqdSJQ6hJty5KVphtPhzWj9WO1clHTMGa3JDZwrnQq4sF86dIHNDz0W1" crossorigin="anonymous"></script>

     <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/js/bootstrap.min.js" integrity="sha384-JjSmVgyd0p3pXB1rRibZUAYoIIy6OrQ6VrjIEaFf/nJGzIxFDsf4x0xIM+B07jRM" crossorigin="anonymous"></script>


## Balises sémantiques 

Les balises sémantiques définissent clairement le rôle du contenu qu'elles englobent. Cette information explicite aide les navigateurs à comprendre les rôles et l'importance relative de différentes parties de votre page.

- Balise **`<header>`**

Comme son nom l'indique la balise `<header>` est la balise d'entête (Il ne s'agit pas de la balise `<head>`. Là on parle de conteneurs, donc ce sont des balises intégrées dans la balise `<body>`). 

Si par exemple le site appartient à une entreprise, alors la balise `<header>` contiendra des informations comme le logo, l'enseigne ou le slogan.


Il ne faut pas s'attendre à ce que le navigateur place la balise `<header>` en haut de la page. Elle sera affichée là où elle a été déclarée. Il faut donc faire en sorte de la mettre en haut de la page en la déclarant en premier ou en utilisant des styles CSS.

- Balise **`<footer>`**

La balise `<footer>` est le pied de page. Elle doit normalement être placée en bas de celle ci ou en bas d'un bloc. Elle contient des informations en guise de conclusion. Elle peut aussi contenir des liens du bas de page, les copyrights ou des mentions spécifiques comme les termes légaux ou les conditions d'utilisation...


- Balise **`<nav>`**

La balise `<nav>` renferme les liens du menu de navigation principal du site Web. On peut la placer n'importe où sur notre page, mais il est fréquent que le menu principal soit placé sur les cotés ou sur le bord de la page d'une manière assez visible pour faciliter la navigation.


- Balise **`<section>`**

La balise <section> constitue un bloc principal qui traite le même sujet ou contient des informations de même nature. C'est généralement la partie dont le contenu change d'une page à une autre. Une section peut contenir sa propre entête `<header>` et son propre pied de page `<footer>`.


- Balise **`<aside>`**

La balise `<aside> `renferme du contenu supplémentaire à un bloc. Elle peut être placée dans la balise <section> ou déclarée à part. Le contenu qu'elle peut inclure peut représenter des liens annexes à un sujet traité dans une section, la définitions d'un terme apparu avant, les références d'une publication...


 - Balise **`<article>`**

La balise `<article>` est destinée à accueillir des informations externes au site Web. En effet, une page ne contient pas toujours que notre propre contenu. On peut, au choix, mettre des blocs qui contiennent des données provenant d'autres site Web comme la météo, les flux RSS, les annonces ou la publicité. Le meilleur endroit pour mettre ce contenu c'est dans la balise <article>. De cette manière le navigateur et les outils de recherche de et d’indexation savent que ce sont des données qui proviennent d'ailleurs. 


## User guide 

- Guide Bootstrap: [**https://getbootstrap.com/**](https://getbootstrap.com/) 