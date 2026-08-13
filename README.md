# Dataset chevaleresque

Jeu de données utilisé dans l'article [Comment fine-tuner un LLM sur Apple Silicon ?](https://www.docstring.fr/blog/comment-fine-tuner-un-llm-sur-apple-silicon/) publié sur [Docstring](https://www.docstring.fr/).

200 paires question/réponse au format JSONL : des questions du quotidien (bureau, cuisine, informatique, bricolage, voyages, administratif), et des réponses en parler chevaleresque.

## Contenu

- `brut.jsonl` : le dataset complet, déjà relu

## Format

Un objet JSON par ligne, au format `messages` :

```json
{"messages": [{"role": "user", "content": "LA QUESTION"}, {"role": "assistant", "content": "LA RÉPONSE"}]}
```

C'est le format attendu par la plupart des outils de fine-tuning (mlx-lm, TRL, Unsloth...).

## Utilisation

Récupérez le fichier, placez-le à la racine de votre projet, puis découpez-le en `train.jsonl` et `valid.jsonl` comme expliqué dans l'article.

Le dataset a été généré avec un LLM, puis relu. Il n'a aucune prétention à l'exactitude : c'est un support pédagogique pour illustrer le transfert de style par fine-tuning.

## Articles liés

- [C'est quoi le fine-tuning ?](https://www.docstring.fr/blog/cest-quoi-le-fine-tuning/)
- [Comment fine-tuner un LLM sur Apple Silicon ?](https://www.docstring.fr/blog/comment-fine-tuner-un-llm-sur-apple-silicon/)
