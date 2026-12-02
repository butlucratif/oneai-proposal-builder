---
name: oneai-proposal-builder
description: Transforme le brief structuré d'un rendez-vous R1 OneAI en proposition commerciale web personnalisée, responsive et présentable au R2. Se déclenche notamment quand l'utilisateur dit « crée la proposition commerciale », « fais la proposition du R2 » ou fournit un brief `oneai_r1`. Ne pas utiliser pour inventer une offre, un prix, un ROI ou un engagement absent de la découverte.
---

# OneAI Proposal Builder

Crée une landing page commerciale qui donne au prospect le sentiment d'avoir été précisément compris. La page doit expliquer le passage du processus actuel au processus proposé, puis faciliter une décision au R2.

L'utilisateur n'a pas besoin de connaître le nom technique du skill. Une demande naturelle comme « Crée la proposition commerciale » accompagnée du brief du R1 suffit.

## Entrée

Privilégie le bloc YAML `analysis_type: oneai_r1` produit par OneAI R1 Analyzer. Accepte aussi une analyse structurée équivalente.

Si l'utilisateur fournit uniquement une transcription brute, explique en une phrase que l'analyse du R1 doit précéder la proposition, puis analyse-la avec le skill R1 si celui-ci est disponible. Ne saute jamais directement d'une transcription brute à des promesses commerciales non vérifiées.

Lis [references/input-contract.md](references/input-contract.md) pour interpréter le brief et [references/proposal-rules.md](references/proposal-rules.md) avant de rédiger. Lis [references/page-blueprint.md](references/page-blueprint.md) avant de construire l'interface.

## Workflow

1. Valide le brief : problèmes confirmés, preuves, inconnues, directions à valider et garde-fous.
2. Construis pour chaque problème significatif une correspondance visible : « Vous nous avez dit » → « Ce que cela révèle » → « Ce que nous proposons » → « Comment nous le vérifierons ».
3. Distingue ce qui peut être affirmé de ce qui doit rester « à confirmer ensemble ».
4. Prépare une architecture éditoriale adaptée au contenu. N'ajoute pas une section vide uniquement pour respecter un template.
5. Définis une direction visuelle liée à l'entreprise, son métier et la nature de la solution. Si un site ou une identité sont fournis, observe-les sans les copier servilement.
6. Construis la page dans la stack déjà présente. S'il n'existe aucun projet, utilise le shell statique de `assets/proposal-shell/` comme point de départ et adapte-le profondément.
7. Vérifie le responsive, l'accessibilité, l'impression/PDF, les états sans données et la lisibilité de tous les chiffres.
8. Présente la page localement. Ne la déploie et ne l'envoie jamais sans demande explicite.

## Contenu attendu

La proposition doit répondre à cinq questions :

- Qu'avons-nous compris de votre fonctionnement actuel ?
- Où se trouve la friction réellement confirmée ?
- Quelle réponse précise proposons-nous à chaque friction et sur quelle parole repose-t-elle ?
- Quel changement proposons-nous et qu'est-ce qui reste humain ?
- Comment allons-nous mesurer si cela fonctionne ?
- Quelle décision devons-nous prendre ensemble maintenant ?

Utilise les éléments pertinents parmi : ouverture personnalisée, situation actuelle, processus actuel, points de friction, impact connu, processus proposé, périmètre, données et responsabilités, indicateurs, déroulé, investissement, éléments à confirmer et prochaine étape.

## Garde-fous commerciaux

- OneAI est l'accompagnement interne des membres : ne fais jamais apparaître « OneAI », le nom du skill ou son dépôt dans une page, un PDF ou un document destiné au prospect.
- Utilise uniquement l'identité du membre, de son agence ou une marque explicitement validée. Si elle manque, adopte une présentation neutre (« Proposition commerciale ») sans inventer de nom d'agence ni de logo.
- Respecte `proposal_guardrails.verified_claims` et `forbidden_claims`.
- Ne présente jamais une `solution_direction` comme vendue ou techniquement validée.
- N'invente aucun prix. Si le prix manque, affiche « Investissement à définir après validation du périmètre » ou demande le prix si l'utilisateur veut une version finale.
- N'invente aucun gain. Un chiffre dérivé doit montrer sa formule et ses hypothèses.
- Ne transforme pas une préférence en engagement contractuel.
- N'utilise pas de faux témoignage, faux logo, fausse métrique ou fausse donnée.
- Place les inconnues qui changent le périmètre dans une section claire « À confirmer ensemble ».
- La proposition n'est pas un contrat juridique. Évite les garanties absolues.

## Qualité de l'interface

- La page doit être excellente sur mobile comme sur desktop.
- Fais de la compréhension du processus l'élément visuel mémorable, pas une décoration générique sur l'IA.
- Évite les gradients futuristes, les robots, les réseaux de neurones, les séries de cartes identiques et le jargon technique inutile.
- Adapte la typographie, les couleurs et la densité au prospect.
- Garde les paragraphes courts et les informations vérifiables faciles à scanner.
- Ajoute des styles d'impression propres afin que la page reste présentable en PDF.
- Respecte `prefers-reduced-motion` et assure un contraste et des focus visibles.

## Livraison

Indique :

1. où la page a été créée ;
2. comment la prévisualiser ;
3. les éléments manquants ou à confirmer ;
4. ce qui a volontairement été omis faute de preuve ;
5. si la version est un brouillon R2 ou une proposition finale.
