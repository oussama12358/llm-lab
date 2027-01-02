
# Rendu — évaluation

## État des labs

Les éléments disponibles pour les labs 4 à 7 figurent dans les sections suivantes. Les quatre rappels du Lab 7 sont présentés avec les résultats de la nouvelle évaluation.

## Modèle Polytechnique — v1 et v2 (évaluation obligatoire)

Le tableau ci-dessous concerne uniquement l’assistant Polytechnique entraîné sur le jeu du cours. Il ne concerne pas Boutique Atlas.

- [Notebook Colab Polytechnique — source](https://colab.research.google.com/github/oussama12358/llm-lab/blob/evaluation-verified-work/finetune/fine_tuning_colab.ipynb)
- [Notebook exécuté — sorties v1 et v2](rendu/fine_tuning_execute.ipynb)
- ![Sorties d’entraînement v1](rendu/polytechnique-v1-entrainement.png)
- ![Sorties d’entraînement v2](rendu/polytechnique-v2-entrainement.png)

Une Tesla T4 de 14,6 Go a été utilisée. Le jeu du cours contient 58 faits, 232 exemples d’entraînement et 58 questions de test. Les faits doivent être validés par l’école avant usage réel.

| Mesure — assistant Polytechnique | Base | v1 | v2 |
| --- | --- | --- | --- |
| Rappel lexical moyen sur 10 questions | 30,8 % | 91,2 % | 95,0 % |
| Questions au seuil de 80 % | 0/10 | 9/10 | 9/10 |
| Perte initiale à finale | — | 1,440 à 0,002 | 1,486 à 0,002 |
| Mémoire maximale | — | 10,9 Go | 6,9 Go |

Les deux entraînements ont été exécutés séparément pendant 6 époques. Pour v2, le lot était de 2 et le taux d’apprentissage de 0,0001, avec checkpointing des gradients. Le rappel lexical ne garantit pas l’exactitude factuelle.

## Registre et exports

Les deux exports Q4_K_M ont un en-tête GGUF. Le registre S3 existant `llm-lab-modeles-403213001826` a le versionnage activé.

| Version | Clé S3 | SHA-256 |
| --- | --- | --- |
| v1 | `mon-assistant/v1/model.gguf` | `80cbd4f03fa182e459378d762110ba6910563b8a4aac0e724df5fbb6dac2b0e4` |
| v2 | `mon-assistant/v2/model.gguf` | `c2fb74955ed76c95f454e663ffc57460ffb17ffee0a681589eb40f1bdbe6452f` |

Chaque fichier contient 2 019 377 312 octets. Les empreintes sont utilisées par le pipeline pour vérifier les téléchargements.

[Résultat de la vérification S3 du versionnage et des dates de dépôt](rendu/registre-s3-20261229.json).

Une vérification AWS en lecture seule du 1er janvier 2027 a de nouveau confirmé le versionnage activé et listé les quatre objets GGUF. Les clés Boutique ont chacune une version S3 active, datée du 31 décembre 2026 ; les clés Polytechnique v1/v2 datent du 29 décembre 2026. [Snapshot des versions, dates et tailles](rendu/registre-s3-20270101.json).

![Console S3 — versionnage activé](rendu/s3-versionnage-console.png)

## Déploiement et retour arrière

Les exécutions du pipeline ont réussi dans cet ordre

1. [Déploiement v1](https://github.com/oussama12358/llm-lab/actions/runs/52537952024)
2. [Déploiement v2](https://github.com/oussama12358/llm-lab/actions/runs/52539585220)
3. [Retour à v1](https://github.com/oussama12358/llm-lab/actions/runs/52540110587)
4. [Retour à v2](https://github.com/oussama12358/llm-lab/actions/runs/52540534314)

La réponse de santé a confirmé le modèle prêt. La version en service après restauration est v2. Les profils v1 et v2 permettent également de changer de modèle sur l’instance.

[Exécution du pipeline après ajout des profils](https://github.com/oussama12358/llm-lab/actions/runs/52541097130)

![Journal du déploiement v2 — vérification SHA-256](rendu/pipeline-v2-sha256.png)

![Journal du retour à v1 sans téléchargement](rendu/pipeline-retour-v1.png)

Le [journal GitHub du retour à v1](https://github.com/oussama12358/llm-lab/actions/runs/52540110587/job/162574129493) affiche « Déjà présent dans Ollama : rien à télécharger ».

## Interface et tests

Le titre, le bandeau, la couleur principale et le message de bienvenue ont été personnalisés pour Assistant Polytechnique Sousse. L’interface affiche le modèle associé aux réponses. La suite locale a réussi avec 12 tests ; les exécutions du pipeline sont liées plus haut.

La bascule directe des profils et les réponses de santé ont été vérifiées. Une requête sans code d’accès a été refusée.

### Interface et test du titre, partie 8

Les deux vues suivantes sont des rendus locaux dans Chrome des fichiers HTML historiques, sans connexion à l’API. Avant la personnalisation, le titre de l’onglet était « LLM Lab 5DS » au commit parent de `d136f93`. Après, le commit `d136f93` affiche le titre Polytechnique et le bandeau personnalisé.

![Interface avant, reconstitution locale](rendu/interface-avant-reconstitution.png)

![Interface après, reconstitution locale](rendu/interface-apres-reconstitution.png)

Le test `test_page_accueil` a été réexécuté localement sur les fichiers du commit `d136f93`. Il a échoué parce que l’ancienne assertion cherchait « LLM Lab ». Le commit `5039fb7` a ensuite aligné l’assertion sur le titre personnalisé. La suite actuelle a réussi avec 12 tests. Cette reproduction locale ne constitue pas un journal GitHub Actions historique.

![Échec local du test du titre](rendu/test-titre-reproduction-locale.png)

[Sortie complète de la reproduction locale](rendu/test-titre-reproduction-locale.txt)

## Preuves des labs 4 à 7

- ![Lab 4 — Sorties CloudFormation](rendu/lab4-cloudformation-sorties.png)
- ![Lab 5 — Historique GitHub Actions](rendu/lab5-actions-historique.png)
- ![Lab 6 — Réponse sur l’adresse de l’école avec le modèle actuel](rendu/lab6-adresse-modele-actuel.png)
- ![Lab 7 — Réponse RAG sur les frais](rendu/lab7-rag-frais.png)
- ![Lab 7 — Réponse RAG sur le TEF](rendu/lab7-rag-tef.png)

### Mesures du Lab 7 — nouvelle exécution du 29 décembre 2026

Les deux modèles ont été évalués sur les 58 questions de `finetune/test.jsonl`, chacun avec et sans RAG. Les 232 réponses uniques ont été vérifiées. Le calcul utilise le rappel lexical de `finetune/evaluer.py`, avec une température de 0 et une limite de 200 tokens.

| Modèle | Sans RAG | Avec RAG |
| --- | --- | --- |
| `llama3.2:3b` | 19,4 % | 56,7 % |
| `eps-assistant:latest` | 88,3 % | 89,9 % |

[Scores par question](rendu/lab7-evaluation-20261229.json). Le RAG utilise les passages et le seuil configurés dans l’application. Le rappel lexical ne mesure pas à lui seul l’exactitude des réponses. Ces résultats proviennent de cette nouvelle exécution. Les mesures Colab ci-dessus correspondent à une évaluation différente.

Aucune fusion dans `main` n’a été effectuée.

## Partie 9 — Questions de synthèse

1. Le modèle pèse environ 2 Go par version. Git conserve les scripts et `deploy/modele.env`, qui indique le chemin S3, la version et l’empreinte attendue.
2. SHA-256 permet de comparer le fichier téléchargé à celui attendu. Si l’empreinte diffère, le script doit interrompre le déploiement avant la création du modèle.
3. L’URL d’envoi temporaire permet à Colab de transférer le fichier vers l’emplacement prévu sans enregistrer les identifiants AWS dans le notebook.
4. Les chemins v1 et v2 organisent les versions applicatives. Le versionnage S3 conserve aussi les révisions successives d’une même clé.
5. Le script réutilise un modèle déjà présent dans Ollama, ce qui accélère un retour arrière. Avec 20 versions, il faudrait suivre les empreintes, l’espace disque, les versions encore utilisées et une politique de rétention.

## Bonus A — bascule directe entre v1 et v2

- ![Réponse avec v1](rendu/bonus-a-v1.png)
- ![Réponse avec v2](rendu/bonus-a-v2.png)
- ![Session directe — réponse v2](rendu/bonus-a-v2-session-directe.png)
- ![Même session — bascule vers v1 sans rechargement](rendu/bonus-a-bascule-directe.png)

Après la bascule de retour, la dernière vérification de santé indiquait `mon-assistant:v2`. Le profil v2 avait été restauré. Les commits de documentation sur `evaluation-verified-work` ne déclenchent pas le déploiement automatique configuré pour `main`.

En production, une bascule par commit conserve la configuration choisie dans Git, permet de relire les changements et fournit un historique des déploiements et retours arrière.

## Boutique Atlas — expérience complémentaire

Cette expérience est distincte des modèles Polytechnique v1/v2. Le [notebook Boutique](https://colab.research.google.com/github/oussama12358/llm-lab/blob/evaluation-verified-work/finetune/boutique_personnalisee_colab.ipynb) utilise le catalogue public `lamini/product-catalog-questions`, issu d’Instacart (Kaggle), sous licence CC BY 4.0.

Sur une Tesla T4, six époques de LoRA ont été réalisées sur 300 produits, dont 240 pour l’entraînement et 60 pour le test. Sur dix questions, le rappel lexical est passé de 2,3 % à 36,9 %. Cette mesure ne garantit pas l’exactitude factuelle.

Le GGUF a été stocké dans S3 sous `boutique-atlas/boutique-atlas-catalogue-q4_k_m.gguf` avec le SHA-256 `73d4d996f80ca793bbdd815e47500971b28dcabc6d84193623d0be0b9c1987c9`. Installé sous `boutique-atlas:catalogue`, il a répondu à un test API. L’application a ensuite été restaurée sur `mon-assistant:v2`. Ce test ne constitue pas une exécution du pipeline. Le catalogue ne contient pas les données privées d’une boutique réelle.

### Expérience Boutique Atlas avec sélection personnelle

Le [notebook source distinct](finetune/boutique_perso_colab.ipynb) sélectionne 43 fiches publiques de façon reproductible avec `SOURCE = "perso"` et `MES_FAITS`. Les 172 exemples d’entraînement et les 43 questions de test portent sur les mêmes faits, avec des formulations différentes. Les fiches viennent du catalogue public et ne décrivent pas les données privées d’une boutique.

Le [notebook exécuté dans Colab](rendu/boutique-perso-execute.ipynb) conserve les sorties textuelles. Sur une Tesla T4, les six pertes moyennes ont été 0,726, 0,055, 0,008, 0,001, 0,001 et 0,001. La mémoire maximale indiquée était de 12,5 Go. Le rappel lexical moyen sur les dix premières questions est passé de 8,9 % à 74,0 %, avec 5/10 réponses au seuil de 80 % après entraînement. Cette mesure ne garantit pas l’exactitude factuelle.

Le GGUF exporté contient 2 019 377 312 octets. Son SHA-256, vérifié sur le fichier téléchargé, est `4e6f4bf7e3aceb8257b223757f896ad4ca18988b2196199d48cdb923e3c0eed4`.

![Source et exemples dans Colab](rendu/boutique-perso-donnees-colab.jpg)

![Six époques dans Colab](rendu/boutique-perso-epoques-colab.jpg)

![Évaluation avant et après dans Colab](rendu/boutique-perso-evaluation-colab.jpg)

![Export et empreinte dans Colab](rendu/boutique-perso-export-colab.jpg)

L’envoi de cette nouvelle version a été interrompu par un refus explicite d’AWS. Le dernier avancement affiché était de 210 parties sur 241. L’objet final et son déploiement ne sont pas confirmés. Le transfert multipartiel peut rester présent dans le registre et entraîner des frais de stockage. Aucun déploiement de cette version n’est attesté à ce stade.

[Liste des versions S3 vérifiée le 2 janvier 2027](rendu/registre-versions-verifie.json). Les clés et dates affichées proviennent de la liste des versions S3.

## Preuves complémentaires

Les captures de `rendu/` couvrent les sorties CloudFormation, l’historique Actions, Lab 6, les essais RAG, S3, les déploiements v2 et retour à v1 ainsi que la bascule directe.

![CloudShell — versionnage activé](rendu/s3-versionnage-cloudshell.jpg)

![CloudShell — liste des modèles Polytechnique](rendu/s3-modeles-cloudshell.jpg)

Les interfaces avant/après et le test du titre sont des reproductions locales identifiées comme telles. Le journal GitHub Actions historique du test du titre en échec à la tâche 8.5 reste introuvable. Le journal local du test ne prouve pas un échec historique du pipeline.
