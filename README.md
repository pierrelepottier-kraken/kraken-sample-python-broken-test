# kraken-sample-python-broken-test

Variante cassée de `kraken-sample-python` : un test échoue (`tests/test_transform.py`). Type détecté : `python`.

Attendu dans la CI : étape `tests` en échec, pas d'image publiée, pas de déploiement.

## Lancer en local

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements-dev.txt
.venv/bin/pytest -q    # 1 failed, 4 passed
```

Le contrôle requis `kraken / lint-test` signale un échec dans `test_transform_computes_fill_rate`. Le rapport JUnit permet de retrouver la valeur obtenue.

## Limites

Ce dépôt n'a pas de `Dockerfile` : il ne passe pas tel quel le workflow du Lab 3b. Il sert à la détection des types, aux tests du projet et à la soutenance.
