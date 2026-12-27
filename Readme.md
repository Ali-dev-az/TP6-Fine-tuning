# TP6 – Fine-Tuning de Qwen2.5 avec LoRA

## Présentation

Ce projet consiste à adapter le modèle **Qwen/Qwen2.5-1.5B-Instruct** à une tâche de classification de descriptions de tâches en utilisant le fine-tuning supervisé (SFT) avec la méthode **LoRA (Low-Rank Adaptation)**.

À partir d'une description en texte libre, le modèle doit générer une réponse structurée au format JSON contenant trois informations :

- `categorie` : catégorie de la tâche.
- `priorite` : niveau de priorité.
- `bloquant` : indique si la tâche est bloquante.

## Objectifs

- Évaluer les performances du modèle de base.
- Réaliser un fine-tuning avec LoRA.
- Comparer les performances avant et après l'entraînement.
- Sauvegarder et recharger l'adaptateur LoRA.
- Fusionner l'adaptateur avec le modèle de base.

## Structure du projet

```text
TP6-Fine-tuning/
│
├── train.jsonl
├── val.jsonl
├── finetune_classification_complete.ipynb
├── .gitignore
└── README.md
```

## Technologies utilisées

- Python
- PyTorch
- Hugging Face Transformers
- PEFT
- TRL
- Datasets
- LoRA

## Exécution

1. Cloner le dépôt :

```bash
git clone https://github.com/Ali-dev-az/TP6-Fine-tuning.git
cd TP6-Fine-tuning
```

2. Créer un environnement virtuel :

```bash
python3 -m venv .venv
source .venv/bin/activate
```

3. Installer les dépendances :

```bash
pip install transformers peft trl datasets accelerate matplotlib
```

4. Ouvrir le notebook `finetune_classification_complete.ipynb` dans VS Code ou Jupyter Notebook.

5. Exécuter les cellules dans l'ordre.

## Résultat attendu

Obtenir un modèle Qwen2.5 adapté à la classification de tâches, capable de produire des réponses JSON structurées, puis comparer ses performances avec celles du modèle initial.

## Auteur

**Ali-dev-az**

Projet réalisé dans le cadre du TP6 – Fine-Tuning.
