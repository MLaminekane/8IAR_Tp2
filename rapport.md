# Rapport: Tree of Thoughts Prompting avec LangChain

## 1. Introduction

Dans ce projet, j'ai implémenté et testé la technique **Tree of Thoughts (ToT)** en utilisant LangChain. L'objectif était de comparer cette approche avancée avec un prompt basique pour voir concrètement la différence de qualité dans les réponses.

### Problème choisi

J'ai appliqué les deux techniques à un cas réaliste : une startup tech avec 500K$ de budget doit choisir sa stratégie de croissance parmi 4 options : expansion géographique, développement produit, acquisition clients, ou amélioration infrastructure.

---

## 2. La Technique: Tree of Thoughts

### Comment ça fonctionne

Tree of Thoughts est une technique qui imite la façon dont on réfléchit vraiment à un problème complexe. Au lieu de demander directement une réponse au LLM, on lui fait explorer plusieurs pistes de réflexion.

**Les 5 étapes :**

1. **Génération** : Créer 4 approches différentes pour résoudre le problème
2. **Évaluation** : Noter chaque approche selon des critères précis (faisabilité, impact, risque, alignement)
3. **Sélection** : Garder les 2 meilleures approches
4. **Expansion** : Développer ces approches en détail (plan d'action, budget, timeline, métriques)
5. **Synthèse** : Combiner le meilleur des deux pour une recommandation finale

### Différence avec un prompt normal

**Prompt basique :**
```
Problème → LLM → Réponse
```
Une seule réponse, pas d'exploration, pas de comparaison.

**Tree of Thoughts :**
```
Problème → Génération (4 options) → Évaluation → Sélection (top 2) → 
Expansion → Synthèse → Réponse optimale
```
---

## 3. Implémentation avec LangChain

J'ai créé une classe Python `TreeOfThoughts` qui gère tout le processus. Voici les points clés de l'implémentation :

### Structure du code

```python
class TreeOfThoughts:
    def __init__(self, llm, num_thoughts=4):
        self.llm = llm
        self.num_thoughts = num_thoughts
        self.thoughts_history = []  # Pour garder une trace du processus
    
    def generate_thoughts(self, problem) -> List[str]
    def evaluate_thoughts(self, problem, thoughts) -> List[Dict]
    def select_best_thoughts(self, evaluations, top_k=2) -> List[Dict]
    def expand_thoughts(self, problem, selected_thoughts) -> List[str]
    def synthesize_solution(self, problem, expanded_thoughts) -> str
    def solve(self, problem) -> str 
```

### Choix techniques

- **LangChain** : Simplifie l'interaction avec l'API et la gestion des prompts
- **DeepSeek API** : 10-20x moins cher qu'OpenAI avec une qualité comparable
- **Format JSON** : Pour l'évaluation structurée des pensées
- **Historique** : Sauvegarde de chaque étape pour analyse

### Exemple de prompt d'évaluation

```python
eval_prompt = """
Évaluez cette approche selon les critères suivants (score 1-10):
1. Faisabilité (avec le budget de 500K$)
2. Impact potentiel sur la croissance
3. Risque
4. Alignement avec le contexte de l'entreprise

Répondez au format JSON:
{
    "faisabilite": <score>,
    "impact": <score>,
    "risque": <score>,
    "alignement": <score>,
    "justification": "<explication>"
}
"""
```

---

## 4. Comparaison des Résultats

### Résultats quantitatifs

| Métrique | Basique | Tree of Thoughts | Différence |
|----------|---------|------------------|------------|
| Longueur (mots) | 202 | 279 | +38% |
| Longueur (caractères) | 1,419 | 1,997 | +41% |
| Paragraphes | 8 | 9 | +13% |
| Temps d'exécution | ~5 sec | ~60 sec | +1100% |
| Appels API | 1 | 6 | +500% |
| Coût (DeepSeek) | $0.0001 | $0.002 | +1900% |

### Différences qualitatives observées

**Approche basique :**
- Recommande directement le développement de produit
- Justification simple et directe
- Allocation budgétaire générale (350K$ dev, 100K$ marketing, 50K$ tech)

**Tree of Thoughts :**
- Explore 4 approches différentes avant de décider
- Recommande une stratégie hybride (innovation + acquisition)
- Plan détaillé sur 12 mois avec 3 trimestres
- Métriques de succès précises
- Considère les trade-offs entre les options

---

## 5. Analyse Critique

### Forces de Tree of Thoughts

✅ **Exploration complète** : Considère plusieurs angles différents  
✅ **Évaluation objective** : Les scores permettent de comparer factuellement  
✅ **Transparence** : On voit le raisonnement, pas juste la conclusion  
✅ **Qualité supérieure** : Les réponses sont plus nuancées et actionnables  
✅ **Réduction des biais** : Moins de risque de tomber sur la première idée qui vient

### Faiblesses

❌ **Coût élevé** : 6 appels API vs 1  
❌ **Temps long** : ~1 minute vs 5 secondes  
❌ **Complexité** : Plus de code à maintenir  
❌ **Pas toujours nécessaire** : Overkill pour des questions simples

### Quand utiliser chaque approche ?

**Prompt basique** : Questions simples, besoin de rapidité, budget limité

**Tree of Thoughts** : Décisions importantes, problèmes complexes, besoin de justification, enjeux élevés

---

## 6. Conclusion

Tree of Thoughts est une technique puissante pour les problèmes complexes. Dans mon test, elle a produit une réponse 40% plus longue et beaucoup plus détaillée que le prompt basique, avec un plan d'action concret sur 12 mois.

Le surcoût (temps et argent) est justifié pour des décisions importantes, mais pas nécessaire pour des questions simples. Avec DeepSeek, le coût reste très raisonnable.