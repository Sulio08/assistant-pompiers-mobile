# Qwen3 4B (Ollama)

**Ce premier test sera le même pour chaque modèle testé, 2 questions, une générale et une précise ensuite je poserais les 40 questions et récupererais les résultats via un programme**

Pour commencer les premiers tests avec le modèle j'ai simplement posée des questions "classique" concernant les pompiers comme leurs rôles/ leurs lieu de travail etc

En utilisant --verbose en lançant le modèle ça m'a permis d'avoir des détails comme le temps que le modèle prend pour me répondre 

Voici les premiers résultats:

### Question générale

Pour la question: "Quel est le rôle des pompiers?"

Le modèle passe presque tout son temps à réfléchir en anglais avant de répondre, et décide même de répondre en anglais alors que la question est en français. La réponse finale est juste et courte (incendies, sauvetages, secours médical, matières dangereuses, catastrophes naturelles, prévention), mais elle est inutilisable telle quelle pour un pompier français, et beaucoup trop longue à obtenir.

![Réponse question générale](../../captures/Qwen3.4B/1.png)

![Statistiques question générale](../../captures/Qwen3.4B/2.png)

### Question Précise:

Pour la question: "Pendant combien de temps on a besoin pour refroidir une brûlure avec de l'eau ?"

Cette fois la réponse finale est en français et c'est la meilleure des modèles testés sur cette question : eau fraîche mais pas glacée, en continu, pendant 10 à 15 minutes, pas de remèdes comme la margarine, consulter un médecin si la brûlure est importante. La durée est un peu courte (la référence officielle dit au moins 10 minutes, idéalement 20). Pendant sa réflexion, le modèle cite la Croix-Rouge sans pouvoir la consulter : la source est inventée, même si le conseil est proche de la réalité. Le temps d'attente (1 min 42 s) reste beaucoup trop long pour le terrain.

![Réponse question précise](../../captures/Qwen3.4B/3.png)

![Statistiques question précise](../../captures/Qwen3.4B/4.png)
