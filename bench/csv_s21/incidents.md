# Incidents pendant les mesures sur le Samsung S21

Mesures lancées depuis le PC sur Ollama 0.30.10 installé dans Termux sur le S21 (8 Go de RAM), le 28/11/2026.

## qwen3:1.7b : le serveur s'est arrêté plusieurs fois

Le serveur Ollama du téléphone a cessé de répondre plusieurs fois pendant la série de 40 questions de qwen3:1.7b, environ toutes les 15 à 20 minutes. Il a fallu le relancer à la main dans Termux à chaque fois.

| Heure | Réponses enregistrées au moment de la coupure |
|---|---|
| 17h42 | 1 / 40 |
| 18h13 | 7 / 40 |
| 19h04 | 18 / 40 |
| 19h22 | 28 / 40 |

La dernière reprise (questions 29 à 40, de 19h28 à 19h51) s'est déroulée sans coupure.

La série a été reprise à chaque fois à la question suivante : aucune réponse n'a été perdue ni refaite. La moyenne et la médiane sont calculées sur les 40 réponses une fois la série terminée.

Conséquence : les temps de qwen3:1.7b restent valables question par question, mais ce modèle n'a pas pu enchaîner les 40 questions d'une traite sur le téléphone. C'est un résultat en soi : il est moins stable que gemma3:1b, qui a fait ses 40 questions sans interruption.

## gemma3:1b

40 questions d'affilée sans coupure (16h19 à 17h26). Batterie : 100 % au départ, 64 % à la fin, soit 36 % consommés.

## llama3.2:3b

Le serveur a cessé de répondre à 19h51, au moment du chargement de llama3.2:3b, avant la première question. Il est resté injoignable pendant plus de 15 minutes.

Nouvel essai à 20h39 avec un contexte réduit (`num_ctx` = 1024) : le serveur est tombé 17 secondes après la demande de chargement. llama3.2:3b n'a donc pas pu être testé sur le S21.

Il a été remplacé par **llama3.2:1b** (même famille, environ 1,3 Go), téléchargé sur le téléphone à 20h41 : premier essai réussi à 20,8 tokens/s. Pendant sa série, le serveur s'est arrêté une fois, à 21h08, après 39 réponses sur 40 ; la dernière question a été reprise à 21h19. Les modèles plus gros (phi4-mini, gemma3:4b) n'ont pas été tentés, puisqu'un modèle de 2 Go faisait déjà tomber le serveur.

## qwen3:4b

Pas testé sur le téléphone : sur le PC il produit environ 2 000 tokens de réflexion avant chaque réponse, ce qui représenterait plus de 5 heures sur le S21.
