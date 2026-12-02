# Contrat d'entrée

## Format recommandé

Le brief attendu porte :

```yaml
schema_version: "1.0"
analysis_type: "oneai_r1"
company: {}
meeting: {}
executive_summary: ""
current_processes: []
confirmed_problems: []
stated_goals: []
current_tools: []
constraints: []
objections: []
decision_criteria: []
commercial_preferences: []
commitments_made: []
unknowns: []
contradictions: []
questions_for_r2: []
problem_solution_mappings: []
solution_directions: []
proposal_guardrails:
  verified_claims: []
  forbidden_claims: []
  figures_allowed: []
  figures_missing: []
  recommended_next_step: ""
```

## Validation

Avant la construction, vérifie :

- qu'au moins un processus ou problème est étayé par une preuve ;
- que les directions de solution ont le statut `to_validate` tant qu'elles ne sont pas confirmées ;
- que tous les chiffres affichés figurent dans `figures_allowed` ou sont calculés explicitement ;
- que les affirmations interdites ne sont ni paraphrasées ni suggérées visuellement ;
- que les inconnues critiques restent visibles dans la proposition.
- que chaque correspondance relie une citation réelle, un problème confirmé, une réponse au statut `to_validate` et des critères de succès observables.

## Données complémentaires facultatives

L'utilisateur peut ajouter :

- nom et logo de son agence ;
- coordonnées du prospect ;
- couleurs ou site de l'entreprise ;
- prix et modalités ;
- calendrier souhaité ;
- démonstration, vidéo ou capture ;
- lien de prise de rendez-vous ou de signature.

L'absence de ces données ne doit pas bloquer un brouillon. Utilise des formulations neutres et n'invente pas de contenu de remplacement.
