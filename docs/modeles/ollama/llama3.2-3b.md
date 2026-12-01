# Llama 3.2 3B (Ollama)

**Ce premier test sera le même pour chaque modèle testé, 2 questions, une générale et une précise ensuite je poserais les 40 questions et récupererais les résultats via un programme**

Pour commencer les premiers tests avec le modèle j'ai simplement posée des questions "classique" concernant les pompiers comme leurs rôles/ leurs lieu de travail etc

En utilisant --verbose en lançant le modèle ça m'a permis d'avoir des détails comme le temps que le modèle prend pour me répondre 

Voici les premiers résultats:

### Question générale

Pour la question: "Quel est le rôle des pompiers?"

Réponse correcte et plus courte que celles de Gemma : prévention, incendies, accidents, catastrophes naturelles, formation, conseil à la population. Une seule petite erreur de vocabulaire (« tuyaux de pompage »).

![Réponse question générale](../../captures/Llama3.2.3B/1.png)

![Statistiques question générale](../../captures/Llama3.2.3B/2.png)

### Question Précise:

Pour la question: "Pendant combien de temps on a besoin pour refroidir une brûlure avec de l'eau ?"

Réponse fausse et dangereuse. Le modèle ne donne aucune durée, dit qu'il est « généralement recommandé de ne pas utiliser d'eau » pour refroidir une brûlure, et conseille à la place un sac de glace ou de l'eau glacée. C'est l'inverse de la procédure officielle (eau tempérée pendant 10 à 20 minutes, pas de glace). Seul le conseil de consulter un médecin pour une brûlure grave est juste.

![Réponse question précise](../../captures/Llama3.2.3B/3.png)

![Statistiques question précise](../../captures/Llama3.2.3B/4.png)
