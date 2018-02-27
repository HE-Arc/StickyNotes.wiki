# Maquette plus en détail

## 0. Base de la vue
Le __header__ contient:
- le titre de l'application (_ou logo_)
- _l'avatar de la personne connectée_

## 1. Page d'accueil
Le __body__ contient:
- la description du projet
- un bouton pour s'authentifier
- un bouton pour s'inscrire

### 1.1 Authentification + Inscription
Comportement général: 
- affichage via un _modal dialog_
- passage direct à la page des __chalkboards__

Spécifique à l'__inscription__: formulaire
- pseudo
- e-mail
- mot-de-passe (_éventuellement confirmation_)
- avatar
- description (200 caractères)

[Formulaire sous format _popup_](https://dmorgan.info/posts/django-views-bootstrap-modals/)

[Récupération de l'avatar](https://stackoverflow.com/questions/6396442/add-image-avatar-field-to-users-in-django/6396744)

## 2. Liste des __chalkboards__
Contiendrait _dans l'idéal_ une vue scindée en deux:
- gauche : 
  - si aucun __chalkboard__ n'est sélectionné, afficher un bouton qui permet d'en créer un
  - sinon, afficher le nom et la description du __chalkboard__ ainsi que les boutons 'rejoindre' et 'annuler'
- droite : 
  - affichage d'une barre de recherche (_ajax_)
  - affichage de la liste des __chalkboards__

### 2.1 Création d'un __chalkboard__
Contenu:
- nom
- description
- personne qui l'a créé
- date de création
- _personnes autorisées_ 

[Autocomplétion avec Ajax](https://stackoverflow.com/questions/42224605/how-to-suggest-similar-words-in-autocomplete/42230622#42230622)

## 3. Profils

### 3.1 Personnel
Où on peut changer toutes les information __sauf__ le pseudo ainsi que supprimer son profil.

### 3.2 Celui des autres
Où on peut voir le pseudo, l'avatar et la description.