# Tree of Thoughts avec LangChain

## Description

Ce projet démontre l'utilisation de la technique **Tree of Thoughts (ToT)** avec LangChain pour résoudre un problème de planification stratégique. J'ai comparé cette approche avancée avec un prompt basique pour montrer les différences de qualité dans les résultats.

## Contenu du projet

- `tree_of_thoughts_demo.ipynb` : Notebook principal avec tout le code
- `rapport.md` : Rapport détaillé expliquant la technique et les résultats
- `results_comparison.json` : Fichier généré avec les résultats de comparaison
- `.env.example` : Template pour configurer les clés API

## Installation

### Prérequis

- Python 3.9+
- Compte DeepSeek (ou OpenAI)

### Étapes d'installation

1. Installer les dépendances :
```bash
pip install -r requirements.txt
```

2. Configurer votre clé API :

Créez un fichier `.env` à la racine du projet :

**Pour DeepSeek :**
```
API_PROVIDER=deepseek
DEEPSEEK_API_KEY=votre_clé_ici
DEEPSEEK_BASE_URL=https://api.deepseek.com
```

**Pour OpenAI :**
```
API_PROVIDER=openai
OPENAI_API_KEY=votre_clé_ici
```

## Utilisation

Lancez Jupyter Notebook :
```bash
jupyter notebook tree_of_thoughts_demo.ipynb
```

Le notebook est organisé en sections :
1. Configuration de l'API
2. Approche basique (prompt simple)
3. Approche Tree of Thoughts (technique avancée)
4. Comparaison des résultats
5. Analyse critique

## Le problème résolu

J'ai appliqué les deux techniques à un cas réel : une startup tech avec 500K$ de budget doit choisir sa stratégie de croissance parmi :
- Expansion géographique
- Développement de nouveaux produits
- Acquisition de clients
- Amélioration de l'infrastructure

## Résultats

Tree of Thoughts génère des réponses beaucoup plus détaillées et nuancées :
- Explore 4 approches différentes
- Évalue chacune selon des critères objectifs
- Sélectionne les 2 meilleures
- Les développe en détail
- Synthétise une recommandation finale
