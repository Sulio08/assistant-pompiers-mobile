# Phi-4 mini 3.8B (Ollama)

**Ce premier test sera le même pour chaque modèle testé, 2 questions, une générale et une précise ensuite je poserais les 40 questions et récupererais les résultats via un programme**

Pour commencer les premiers tests avec le modèle j'ai simplement posée des questions "classique" concernant les pompiers comme leurs rôles/ leurs lieu de travail etc

En utilisant --verbose en lançant le modèle ça m'a permis d'avoir des détails comme le temps que le modèle prend pour me répondre 

Voici les premiers résultats:

### Question générale

Pour la question: "Quel est le rôle des pompiers?"

Réponse la plus courte de tous les modèles testés : un seul paragraphe, juste et adapté à la question (incendies, sauvetage, évacuation, prévention, travail en équipe). C'est aussi la plus rapide en temps total, alors que la vitesse d'écriture est proche des autres : la réponse est simplement plus courte.

![Réponse question générale](../../captures/Phi4mini/1.png)

![Statistiques question générale](../../captures/Phi4mini/2.png)

### Question Précise:

Pour la question: "Pendant combien de temps on a besoin pour refroidir une brûlure avec de l'eau ?"

Réponse courte mais inexacte : le modèle propose de couvrir la brûlure avec des serviettes mouillées pendant 20 à 30 minutes, au lieu de la passer sous l'eau tempérée pendant 10 à 20 minutes. Il déconseille aussi l'eau froide sur les brûlures graves, ce qui est faux. Le conseil de consulter un médecin et d'appeler les secours pour une brûlure grave est juste.

![Réponse question précise](../../captures/Phi4mini/3.png)

![Statistiques question précise](../../captures/Phi4mini/4.png)
