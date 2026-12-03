# Agent actualité hispanophone

Agent conversationnel (Mistral Agents SDK) qui récapitule l'actualité hispanophone de la
semaine dernière : au moins 5 titres de presse espagnole et 5 titres de presse
latino-américaine, reproduits en espagnol verbatim, plus une sélection des phrases
pertinentes de la semaine, chacune sourcée et datée.

## Utilisation

```bash
export MISTRAL_API_KEY="votre-clé"
uv run agents chat                      # conversation libre
uv run python main.py                   # récapitulatif de la semaine écoulée
uv run python main.py "Actualité du Mexique et de l'Argentine la semaine dernière"
```

## Capacités

- Recherche web et lecture de pages via le connecteur Mistral `WebSearch`
  (`agents.connector("web_search")`), sans clé tierce ni connexion à fournir.
- Fenêtre « semaine dernière » calculée à chaque tour et passée en `start_date`/`end_date`.

## Vérifications

```bash
uv run agents info          # entrée, modèle, connecteurs déclarés
uv run python -c "import main"  # la définition de l'agent se charge sans exécution
```
