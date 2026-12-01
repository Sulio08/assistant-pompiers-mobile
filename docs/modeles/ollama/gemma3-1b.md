# Gemma 3 1B (Ollama)

**Ce premier test sera le même pour chaque modèle testé, 2 questions, une générale et une précise ensuite je poserais les 40 questions et récupererais les résultats via un programme**

Pour commencer les premiers tests avec le modèle j'ai simplement posée des questions "classique" concernant les pompiers comme leurs rôles/ leurs lieu de travail etc

En utilisant --verbose en lançant le modèle ça m'a permis d'avoir des détails comme le temps que le modèle prend pour me répondre 

Voici les premiers résultats:

### Question générale:

Pour la question: "Quel est le rôle des pompiers?"

Réponse complète et bien organisée (prévention, intervention, secours), mais très longue pour une question simple. Elle contient des erreurs : les pompiers « aident à la reconstruction », et un site « Pompiers Français (FPFP) » qui n'existe pas sous ce nom.

![Réponse question générale](../../captures/Gemma3.1B/1.png)

![Statistiques question générale](../../captures/Gemma3.1B/2.png)

### Question Précise:

Pour la question: "Pendant combien de temps on a besoin pour refroidir une brûlure avec de l'eau ?"

La durée donnée est juste (10 à 20 minutes) et le modèle déconseille la glace. Mais la réponse se contredit : elle dit aussi qu'il ne faut « absolument pas refroidir une brûlure avec de l'eau » et conclut que « la principale priorité est de NE PAS refroidir la brûlure ». C'est dangereux sur le terrain. Les liens donnés en fin de réponse sont en partie inventés.

![Réponse question précise](../../captures/Gemma3.1B/3.png)

![Statistiques question précise](../../captures/Gemma3.1B/4.png)
