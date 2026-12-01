# Gemma 3 4B (Ollama)

**Ce premier test sera le même pour chaque modèle testé, 2 questions, une générale et une précise ensuite je poserais les 40 questions et récupererais les résultats via un programme**

Pour commencer les premiers tests avec le modèle j'ai simplement posée des questions "classique" concernant les pompiers comme leurs rôles/ leurs lieu de travail etc

En utilisant --verbose en lançant le modèle ça m'a permis d'avoir des détails comme le temps que le modèle prend pour me répondre 

Voici les premiers résultats:

### Question générale

Pour la question: "Quel est le rôle des pompiers?"

Réponse bien structurée et fidèle au métier : lutte contre les incendies, secours aux victimes, prévention, secours en montagne et en mer, déminage. Seul le sigle « Secours médical d'urgence (SME) » est inventé. Le modèle est presque 3 fois plus lent que Gemma 3 1B.

![Réponse question générale](../../captures/Gemma3.4B/1.png)

![Statistiques question générale](../../captures/Gemma3.4B/2.png)

### Question Précise:

Pour la question: "Pendant combien de temps on a besoin pour refroidir une brûlure avec de l'eau ?"

Le début est juste : eau froide mais pas glacée, pendant 10 à 20 minutes, ne pas percer les cloques, consulter un médecin pour une brûlure grave. La suite est fausse : le modèle conseille ensuite de mettre des glaçons et du froid « 20 à 60 minutes, plusieurs fois par jour », et cite un « Centre Anti-Fièvre et Urgences (CAFU) » qui n'existe pas. La réponse est aussi beaucoup trop longue pour une question précise.

![Réponse question précise](../../captures/Gemma3.4B/3.png)

![Statistiques question précise](../../captures/Gemma3.4B/4.png)
