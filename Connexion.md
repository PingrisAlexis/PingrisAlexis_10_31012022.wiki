# User stories
## Création compte

Étant donné que je suis visiteur, je veux accéder au site mais que je n’ai pas de compte,
lorsque je clique sur « créer un compte »,
alors un formulaire apparaît, demandant les informations nécessaires à l’inscription. 

## Formulaire d’inscription invalide

Étant donné que je suis visiteur, je rempli le formulaire de création de compte,
lorsque je ne fournis pas correctement les informations nécessaires,
alors, je suis invité compléter dûment le formulaire d’inscription.

## Formulaire d’inscription valide

Étant donné que je suis visiteur, je rempli le formulaire de création de compte,
lorsque je ne fournis pas correctement les informations nécessaires à la création du compte,
alors, je mené la page de connexion.

## Formulaire de connexion invalide

Étant donné que je suis visiteur, je rempli le formulaire de connexion,
lorsque je ne fournis pas correctement les informations nécessaires à la connexion,
alors, je invité à remplir dûment le formulaire de connexion.

## Formulaire de connexion: perte de mot de passe

Étant donné que je suis visiteur,
lorsque j’ai perdu le mot de passe de mon compte, je cliques sur « mot de passe oublié »,
alors, je suis dirigé vers la récupération de mot de passe.

## Formulaire perte de mot de passe invalide

Étant donné que je suis visiteur et que je suis devant le formulaire afin de retrouver mon mot de passe, 
lorsque je fournis une mauvaise adresse mail et que je cliques sur « récupérer mot de passe »,
alors, un message apparaît, me disant que l’adresse mail indiquée est introuvable.

## Formulaire perte de mot de passe valide

Étant donné que je suis visiteur et que je suis devant le formulaire afin de retrouver mon mot de passe, 
lorsque j’ai fournis mon adresse mail et que je cliques sur « recouper mot de passe »,
alors, je reçois un mail avec un lien me permettant de modifier mon ancien mot de passe.

## Formulaire de modification de mot de passe  invalide

Étant donné que je suis dirigé vers la modification de mot de passe,
lorsque je ne remplis pas les deux mots de passe de manière identique ,
alors, un message apparaît, me demandant de renseigner des mots de passe identiques.

## Formulaire de modification de mot de passe valide

Étant donné que je suis dirigé vers la modification de mot de passe,
lorsque je remplis  dûment le formulaire,
alors, un message sous forme de modal apparaît, m’informant que le mot de passe est bien modifié.

## Bouton  « flèche gauche »

Étant donné que je suis sur la page pour créer un compte, ou bien pour récupérer / modifier mon mot de passe,
lorsque je cliques sur le bouton « flèche gauche »,
alors, je suis dirigé sur la page Login.

## Modale message  de succès

Étant donné que j’ai bien dûment rempli le formulaire de création de compte,ou de récupération/modification de mot de passe,
lorsque je cliques sur l’un des boutons d’envoi des formulaires,
alors, une modal avec un message de succès apparaît.

## Bouton « croix » Modal message  de succès

Étant donné que la modal contenant un message de succès est apparu,
lorsque je cliques sur le bouton en forme de croix
alors, une modal avec un message de succès disparaît et je suis guidé vers la page Login.

## Formulaire de connexion invalide

Étant donné que je suis sur la page Login et que je veux me connecter,
lorsque je rentres une mauvaise adresse mail, ou un mauvais mot de passe,
alors, un message apparaît m’informant que la ou les données sont invalides.

## Formulaire de connexion valide

Étant donné que je suis sur la page Login et que je veux me connecter,
lorsque je rentres une bonne adresse mail, et un bon mot de passe,
alors, je suis dirigé sur la page Dashboard.