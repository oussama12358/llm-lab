# Rendu — évaluation

## Lab 4 — CloudFormation

![Sorties CloudFormation](rendu/lab4-cloudformation-sorties.png)

## Lab 5 — Pipeline CI/CD

![Historique GitHub Actions](rendu/lab5-actions-historique.png)

## Lab 6 — Assistant Polytechnique

![Réponse sur l’adresse de l’école](rendu/lab6-adresse-modele-actuel.png)

## Lab 7 — Recherche documentaire

![Réponse sur les frais](rendu/lab7-rag-frais.png)

![Réponse sur le TEF](rendu/lab7-rag-tef.png)

Les deux modèles ont été testés avec et sans recherche documentaire sur 58 questions chacun, soit 232 réponses au total. Voici les résultats de cette nouvelle évaluation.

| Modèle | Sans RAG | Avec RAG |
| --- | --- | --- |
| `llama3.2:3b` | 19,4 % | 56,7 % |
| `eps-assistant:latest` | 88,3 % | 89,9 % |

[Résultats par question](rendu/lab7-evaluation-20261229.json). Le rappel lexical mesure les mots retrouvés dans les réponses. Il ne garantit pas leur exactitude.

## Modèles Polytechnique — v1 et v2

Les deux entraînements ont été réalisés séparément sur une Tesla T4. Le jeu du cours contient 58 faits, 232 exemples d’entraînement et 58 questions de test.

| Mesure | Base | v1 | v2 |
| --- | --- | --- | --- |
| Rappel moyen sur 10 questions | 30,8 % | 91,2 % | 95,0 % |
| Réponses au seuil de 80 % | 0/10 | 9/10 | 9/10 |
| Perte initiale à finale | — | 1,440 à 0,002 | 1,486 à 0,002 |
| Mémoire maximale | — | 10,9 Go | 6,9 Go |

- [Notebook Polytechnique dans Colab](https://colab.research.google.com/github/oussama12358/llm-lab/blob/evaluation-verified-work/finetune/fine_tuning_colab.ipynb)
- [Notebook exécuté](rendu/fine_tuning_execute.ipynb)

![Entraînement v1](rendu/polytechnique-v1-entrainement.png)

![Entraînement v2](rendu/polytechnique-v2-entrainement.png)

## Registre S3 — parties 1 et 2

Le registre `llm-lab-modeles-403213001826` a le versionnage activé. Les fichiers GGUF Polytechnique font environ 2 Go chacun.

| Version | Chemin S3 | SHA-256 |
| --- | --- | --- |
| v1 | `mon-assistant/v1/model.gguf` | `80cbd4f03fa182e459378d762110ba6910563b8a4aac0e724df5fbb6dac2b0e4` |
| v2 | `mon-assistant/v2/model.gguf` | `c2fb74955ed76c95f454e663ffc57460ffb17ffee0a681589eb40f1bdbe6452f` |

![Versionnage S3 activé](rendu/s3-versionnage-console.png)

![CloudShell — versionnage activé](rendu/s3-versionnage-cloudshell.jpg)

![CloudShell — modèles Polytechnique](rendu/s3-modeles-cloudshell.jpg)

[Vérification S3 du 29 décembre](rendu/registre-s3-20261229.json) · [Versions et dates du 1er janvier](rendu/registre-s3-20270101.json) · [Liste du 2 janvier](rendu/registre-versions-verifie.json)

## Déploiement et retour arrière — parties 3 à 7

Le pipeline vérifie le SHA-256 avant de créer le modèle. Les exécutions ont réussi dans cet ordre.

1. [Déploiement v1](https://github.com/oussama12358/llm-lab/actions/runs/52537952024)
2. [Déploiement v2](https://github.com/oussama12358/llm-lab/actions/runs/52539585220)
3. [Retour à v1](https://github.com/oussama12358/llm-lab/actions/runs/52540110587)
4. [Retour à v2](https://github.com/oussama12358/llm-lab/actions/runs/52540534314)

![Vérification SHA-256 au déploiement v2](rendu/pipeline-v2-sha256.png)

![Retour à v1](rendu/pipeline-retour-v1.png)

Le modèle était déjà présent lors du retour à v1. [Journal du retour](https://github.com/oussama12358/llm-lab/actions/runs/52540110587/job/162574129493). Après le retour à v2, le contrôle de santé a confirmé que le modèle était prêt.

[Pipeline après ajout des profils](https://github.com/oussama12358/llm-lab/actions/runs/52541097130)

## Interface et tests — partie 8

L’interface affiche le titre, le bandeau et le message de bienvenue d’Assistant Polytechnique Sousse. La suite locale a réussi avec 12 tests.

Les vues avant/après sont des reproductions locales des anciens fichiers HTML.

![Interface avant](rendu/interface-avant-reconstitution.png)

![Interface après](rendu/interface-apres-reconstitution.png)

L’ancien test cherchait « LLM Lab ». Son échec a été reproduit localement, puis le test a été mis à jour pour le nouveau titre. Le journal historique GitHub Actions de cet échec n’a pas été retrouvé.

![Échec local du test du titre](rendu/test-titre-reproduction-locale.png)

[Sortie du test local](rendu/test-titre-reproduction-locale.txt)

## Partie 9 — Questions de synthèse

1. Les modèles font environ 2 Go chacun. Git garde les scripts et la configuration du modèle choisi.
2. Le SHA-256 permet de vérifier le fichier. Si les empreintes diffèrent, le déploiement doit s’arrêter.
3. Une URL temporaire permet à Colab d’envoyer le fichier vers S3 sans stocker les identifiants AWS.
4. Les chemins v1/v2 distinguent les modèles. Le versionnage S3 garde les révisions d’un même fichier.
5. Un modèle déjà présent dans Ollama accélère le retour arrière. Avec 20 versions, il faut suivre les empreintes, l’espace disque et les versions encore utiles.

## Bonus A — Bascule directe

![Réponse v1](rendu/bonus-a-v1.png)

![Réponse v2](rendu/bonus-a-v2.png)

![Session directe — v2](rendu/bonus-a-v2-session-directe.png)

![Même session — retour à v1 sans rechargement](rendu/bonus-a-bascule-directe.png)

Le modèle actif a ensuite été remis sur `mon-assistant:v2`. Un changement par commit garde l’historique des déploiements.

## Bonus B — Fine-tuning dans Colab

Les entraînements Polytechnique v1/v2 sont présentés plus haut. Boutique Atlas est une expérience supplémentaire sur des données publiques.

### Boutique Atlas — catalogue public

Le [notebook Boutique](https://colab.research.google.com/github/oussama12358/llm-lab/blob/evaluation-verified-work/finetune/boutique_personnalisee_colab.ipynb) utilise `lamini/product-catalog-questions`, issu d’Instacart (Kaggle), sous licence CC BY 4.0.

Sur une Tesla T4, six époques ont été réalisées sur 300 produits, dont 240 pour l’entraînement et 60 pour le test. Le rappel lexical sur dix questions est passé de 2,3 % à 36,9 %.

Le GGUF a été stocké dans S3 sous `boutique-atlas/boutique-atlas-catalogue-q4_k_m.gguf`. Son SHA-256 est `73d4d996f80ca793bbdd815e47500971b28dcabc6d84193623d0be0b9c1987c9`. Installé sous `boutique-atlas:catalogue`, il a répondu à un test API. L’application a ensuite été restaurée sur Polytechnique v2. Ce test ne constitue pas un déploiement par le pipeline.

### Boutique Atlas — sélection personnelle

Le [notebook source](finetune/boutique_perso_colab.ipynb) utilise `SOURCE = "perso"` et `MES_FAITS`. Il sélectionne 43 fiches du catalogue public. Les 172 exemples d’entraînement et les 43 questions de test portent sur les mêmes faits, avec des formulations différentes. Il ne s’agit pas de données privées d’une boutique.

Le [notebook exécuté](rendu/boutique-perso-execute.ipynb) montre six époques sur une Tesla T4. Sur dix questions, le rappel lexical est passé de 8,9 % à 74,0 %, avec 5/10 réponses au seuil de 80 %. La mémoire maximale était de 12,5 Go.

Le GGUF fait 2 019 377 312 octets. SHA-256 `4e6f4bf7e3aceb8257b223757f896ad4ca18988b2196199d48cdb923e3c0eed4`.

![Source et exemples](rendu/boutique-perso-donnees-colab.jpg)

![Six époques](rendu/boutique-perso-epoques-colab.jpg)

![Évaluation](rendu/boutique-perso-evaluation-colab.jpg)

![Export et empreinte](rendu/boutique-perso-export-colab.jpg)

L’envoi de cette version a été interrompu par un refus AWS après au moins 210 parties sur 241. Le dépôt final et le déploiement de cette version ne sont pas confirmés. Des parties incomplètes peuvent rester dans S3.

Aucune fusion dans `main` n’a été effectuée.
