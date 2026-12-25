![Bank branch performance — Freddy Asiani](docs/banner.svg)

# Performance des agences & segmentation

**Comment comparer les agences sans confondre volume de dépôts, revenus de commissions et contribution opérationnelle ?**

[Portfolio Studio 2027](https://frederic-asiani.github.io/index.html) · [Laboratoire SQL interactif](https://frederic-asiani.github.io/projets/03-agences-clientele/) · [Code SQL](analyses.sql) · [Résultats](resultats_valides.json) · [Profil GitHub](https://github.com/Frederic-Asiani) · [Travaux sélectionnés](https://frederic-asiani.github.io/index.html#selection)

> Étude de démonstration : toutes les données et tous les résultats ci-dessous sont synthétiques, sans affiliation à une institution réelle.

| 7 | 300 | 13,13 % |
| :---: | :---: | :---: |
| agences | clients fictifs | dépôts des 10 premiers clients |

## Résultat et décision

Les dix premiers clients représentent 13,13 % des dépôts de septembre (1 861 219,55 USD au total). À interpréter comme une mesure de concentration simulée, non comme un benchmark bancaire.

## Approche analytique

Agrégations, CTE, jointures, COUNT DISTINCT, LAG, segmentation CASE WHEN.

- [Schéma relationnel](schema.sql) : grain et intégrité des tables.
- [Requêtes SQL](analyses.sql) : 6 analyses métier exécutées.
- [Résultats calculés](resultats_valides.json) : éléments contrôlables et reproductibles.
- [Données CSV](data/) et [base SQLite](banque_demo.sqlite) : réutilisation pédagogique.

## Reproduire

```bash
git clone https://github.com/Frederic-Asiani/bank-branch-performance-sql.git
cd bank-branch-performance-sql
sqlite3 banque_demo.sqlite < analyses.sql
```

## English summary

Branch performance, deposit growth, fee contribution and customer segmentation. This is a reproducible educational case built with synthetic data. Results are not claims about actual client performance. 6 queries, schema, CSV exports and computed results are included.

<details><summary>Documentation technique d'origine / Original technical notes</summary>

# Performance des agences et segmentation de clientèle

**Cas pratique SQL réalisé, exécuté et validé sur SQLite 3 (données entièrement synthétiques).**

Comparaison des agences, évolution des dépôts, contribution des commissions après charges et comportement client (indicateurs simplifiés).

## Fichiers
- `banque_demo.sqlite` : base SQLite préchargée, directement interrogeable.
- `schema.sql` : modèle relationnel avec clés primaires / étrangères / contraintes.
- `analyses.sql` : 6 requêtes d'analyse exécutées.
- `data/` : fichiers CSV reproductibles pour audit et visualisation.
- `resultats_valides.json` : résultats calculés par exécution réelle des requêtes.

## Volumétrie des données
- **agences** : 7 lignes
- **clients** : 300 lignes
- **comptes** : 450 lignes
- **soldes_mensuels** : 4,050 lignes
- **couts_agences** : 63 lignes
- **activites_clients** : 2,500 lignes

## Démarrer
```bash
sqlite3 banque_demo.sqlite < analyses.sql
```
Ou ouvrir `banque_demo.sqlite` dans DB Browser for SQLite, DBeaver ou Python sqlite3.

## Précautions méthodologiques
- Les montants monétaires sont exprimés en **USD fictifs** pour éviter les conversions et risques de change.
- Les noms, clients, transactions, institutions et observations sont fictifs.
- Toute alerte, probabilité, performance, ou métrique s'applique exclusivement aux données simulées.
- Aucune donnée bancaire réelle ni partenariat avec une banque n'est revendiqué.
- Moteur SQL testé : **SQLite 3.46**, requêtes adaptables à MySQL 8 (notamment dates et fonctions).


</details>

---
**Freddy Asiani** · Finance & politiques publiques · [LinkedIn](https://www.linkedin.com/in/freddy-asiani/) · [Portfolio](https://frederic-asiani.github.io/index.html)

## Contrôle qualité & périmètre / Quality review

Des activités et instantanés antérieurs à l’acquisition du client ont été signalés. La période 1er juillet–30 septembre couvre 92 jours inclus ; les titulaires de comptes forment un sous-ensemble des clients.

[Contrôles réalisés, limites et améliorations](https://frederic-asiani.github.io/projets/03-agences-clientele/#qualite).
