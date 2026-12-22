# Fine-tuning LoRA de Qwen2.5-1.5B-Instruct — classification de tâches en JSON

À partir d'une description de tâche en texte libre, le modèle doit répondre uniquement avec :

```json
{"categorie": "bug", "priorite": "haute", "bloquant": true}
```

## Structure

```
.
├── data/
│   ├── train.jsonl          # 24 exemples d'entraînement
│   └── val.jsonl            # 7 exemples d'évaluation (avant / après)
├── fine_tune_test.ipynb     # notebook complet (étapes 0 à 2d)
├── resultats/               # métriques et courbes, créés par le notebook
├── requirements.txt
└── .gitignore               # exclut adaptateur/, modele_fusionne/, checkpoints/
```

## Installation

```bash
pip install -r requirements.txt
jupyter notebook fine_tune_test.ipynb
```

Un GPU est recommandé. Sur un GPU T4 (Colab), remplacer `BASE` par `Qwen/Qwen2.5-0.5B-Instruct`.

## Commits Git, étape par étape

Avant chaque commit, enregistrez le notebook (Ctrl+S) pour que les sorties des cellules soient dans le fichier.

```bash
# Étape 0 : création du dépôt
git init
git add .gitignore requirements.txt README.md data/ fine_tune_test.ipynb
git commit -m "etape 0 : structure du projet et donnees"
git branch -M main
git remote add origin https://github.com/<utilisateur>/finetune-qwen-lora.git
git push -u origin main

# Étape 1 : modèle de base évalué -> resultats/res_base.json
git add -A && git commit -m "etape 1 : evaluation du modele de base" && git push

# Étape 2a : entraînement LoRA -> resultats/courbe_loss.png, log_history.json
git add -A && git commit -m "etape 2a : entrainement LoRA (SFT)" && git push

# Étape 2b : adaptateur sauvegardé puis rechargé
git add -A && git commit -m "etape 2b : sauvegarde et rechargement de l'adaptateur" && git push

# Étape 2c : évaluation du modèle adapté -> resultats/res_finetune.json, comparaison.png
git add -A && git commit -m "etape 2c : evaluation du modele adapte et comparaison" && git push

# Étape 2d : fusion -> resultats/res_fusionne.json
git add -A && git commit -m "etape 2d : fusion LoRA et sauvegarde du modele fusionne" && git push
```

`git log --oneline` doit ensuite afficher les six commits.

### Poids des modèles

Les dossiers `adaptateur/` (~74 Mo) et `modele_fusionne/` (~3 Go) sont ignorés par Git.
Pour les partager quand même :
- **adaptateur** : Git LFS (`git lfs install && git lfs track "adaptateur/*.safetensors"`, puis retirer `adaptateur/` du `.gitignore`) ;
- **modèle fusionné** : le Hugging Face Hub (`fusionne.push_to_hub("<utilisateur>/qwen-taches-lora")`).

## Résultats

Le tableau se remplit après l'exécution du notebook. Les valeurs viennent de `resultats/*.json`.

| Métrique | Base | Fine-tuné | Fusionné |
|---|---|---|---|
| json_strict | | | |
| json_valide | | | |
| categorie | | | |
| priorite | | | |
| bloquant | | | |
| exact | | | |
