# Fonctionnalités de l'application : Diagramme des cas d'utilisation

![](http://img15.hostingpics.net/pics/63749111cu.png)

## Jouer
Il s’agit littéralement de “jouer son tour de jeu” et non pas “jouer une carte”. Le joueur a la possibilité de poser une carte, piocher une carte ou passer son tour. Nous avons donc utilisé le lien de généralisation entre ‘’Jouer‘’ et ces trois cas d’utilisation puisque lorsqu’un utilisateur joue, il est obligé d'exécuter au moins une de ces trois actions. 

_Lien d’extension entre Piocher une carte et Poser une carte_ : Lorsqu’un joueur pioche une carte et qu’elle est jouable, il a la possibilité de jouer la carte. Il a donc le choix d’où l’usage d’un lien d’extension.

## Recevoir un effet
Nous avons défini ‘’Recevoir un effet‘’ sans rapport avec ‘’Passer son tour‘’ ou ‘’Inverser le sens de jeu‘’ car ce ne sont pas des effets que subit directement le joueur, autrement dit le joueur n’a pas d’action à faire pour ces effets.

## Signaler uno
Lorsqu’un joueur joue son avant-dernière carte, il doit immédiatement signaler « uno » pour indiquer à ses adversaires qu’il n’a plus qu’une seule carte en main.

## Recevoir une pénalité
Lorsque quelqu’un joue une carte ‘’+4‘’, le joueur suivant peut se méfier, et peut demander à voir son jeu pour vérification. Et si cette carte ne devait logiquement pas être jouée, le joueur qui vient de la poser à mauvais escient la reprend, et c’est alors à lui de tirer 4 cartes de la pioche et de passer son tour. En revanche, s’il avait bien le droit de jouer cette carte, le joueur « suspicieux » à tort doit alors tirer 2 cartes de plus dans la pioche et passer son tour.
On peut également recevoir des pénalités si l’on oublie de signaler « uno » lorsque l’on a qu’une carte et donc pour la même raison que Recevoir un effet, il s’agit bien d’un lien de généralisation.