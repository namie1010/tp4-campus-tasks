# tp4-campus-tasks
##reponses.txt
TP4 – Questions de compréhension

Q1. Pourquoi utilise-t-on setTaches(avant => ...) ?

Réponse :
Pour calculer le nouvel état à partir de la version la plus récente du tableau.

Q2. Quelle méthode permet de retirer une tâche sans modifier le tableau existant ?

Réponse :
La méthode filter().

Q3. Quel est le rôle de onChangeText ?

Réponse :
Il permet de mettre à jour l'état du texte saisi dans le champ TextInput.

##tests.txt
TP4 – Tests guidés et vérifications

1. Démarrer l'application : 2 cartes, compteur 1 / 2.
2. Ajouter « Réviser JSX » : 3 cartes, compteur 2 / 3.
3. Changer le statut : compteur 1 / 3.
4. Changer une deuxième fois : compteur 2 / 3.
5. Tester une saisie vide ou contenant uniquement des espaces : message d'erreur, compteur inchangé.
6. Supprimer toutes les tâches : compteur 0 / 0 et liste vide.
7. Ajouter une tâche après avoir vidé la liste : nouvelle carte, compteur 1 / 1.
