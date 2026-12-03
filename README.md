# PFE — Pipeline d’ingestion API avec Databricks et Azure

Projet de fin d’études réalisé chez Bex Solutions et présenté devant un jury.
J’ai construit un pipeline de bout en bout pour récupérer les données d’une API,
les stocker dans un entrepôt de données sur Azure et les préparer dans Databricks.

## Ce que j’ai réalisé

- Étudié la documentation de l’API et mis en place l’extraction des données.
- Organisé le stockage des données dans un entrepôt sur Azure.
- Structuré les transformations dans Databricks à travers les couches
  **Raw → Staging → enriched → Curated -> serving**.

## Mes autres contributions pendant le stage

En parallèle du PFE, j’ai créé des notebooks pour certaines étapes de pipelines
et de workflows existants. J’ai aussi travaillé avec les équipes métier pour
comprendre pourquoi des valeurs manquaient ou étaient incorrectes, puis examiné
les différentes couches pour localiser l’origine du problème et contribuer
aux corrections.

## Ce que cette expérience m’a appris

- **Pipelines de données.** Découper le traitement en étapes permet de suivre
  le parcours d’une donnée et de repérer à quel moment une anomalie apparaît.
- **ETL et ELT.** En ETL, la transformation précède le chargement dans le
  système cible. En ELT, les données sont d’abord chargées dans la plateforme
  cible, puis transformées sur place. Cette distinction m’a aidé à comprendre
  où placer les transformations dans une architecture de données.
- **Modélisation des données.** Pour préparer une table exploitable, il faut
  définir ce que représente chaque ligne, quelles clés relient les tables
  et quelles règles métier donnent leur sens aux champs.
- **Qualité des données.** J’ai appris à remonter les étapes d’un pipeline pour
  déterminer si une valeur manquait dès la source ou si elle avait été perdue
  au cours d’un traitement. Les échanges avec les équipes métier m’ont aidé
  à comprendre quelles valeurs étaient attendues.
- **Entrepôt de données.** J’ai compris le rôle de l’entrepôt dans la
  centralisation des données et la mise à disposition de tables cohérentes
  pour les usages d’analyse et de reporting.
  [Voir la présentation du PFE (PDF)](./presentation-pfe.pdf)
