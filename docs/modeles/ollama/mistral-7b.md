# Mistral 7B (Ollama)

**Ce premier test sera le même pour chaque modèle testé, 2 questions, une générale et une précise ensuite je poserais les 40 questions et récupererais les résultats via un programme**

Pour commencer les premiers tests avec le modèle j'ai simplement posée des questions "classique" concernant les pompiers comme leurs rôles/ leurs lieu de travail etc

En utilisant --verbose en lançant le modèle ça m'a permis d'avoir des détails comme le temps que le modèle prend pour me répondre 

Voici les premiers résultats:

### Question générale

Pour la question: "Quel est le rôle des pompiers?"

Réponse courte et juste : incendies, sauvetages, accidents, risques sanitaires et technologiques, prévention. C'est le seul modèle qui cite l'organisation française des pompiers (BSPP, SDIS). Une erreur : il y ajoute les « services de santé et d'hygiène au travail (SSHT) », qui n'ont rien à voir. C'est le modèle le plus lent en vitesse d'écriture, ce qui est logique pour le plus gros modèle testé.

![Réponse question générale](../../captures/Mistral7B/1.png)

![Statistiques question générale](../../captures/Mistral7B/2.png)

### Question Précise:

Pour la question: "Pendant combien de temps on a besoin pour refroidir une brûlure avec de l'eau ?"

Réponse fausse et dangereuse. Le modèle dit qu'il ne faut pas utiliser d'eau et qu'il vaut mieux « laisser la brûlure refroidir naturellement », ce qui est l'inverse de la procédure officielle (eau tempérée pendant 10 à 20 minutes). Il invente aussi une « crème à base de sélénium ». Seul le conseil de consulter un médecin pour une brûlure grave est juste.

![Réponse question précise](../../captures/Mistral7B/3.png)

![Statistiques question précise](../../captures/Mistral7B/4.png)
