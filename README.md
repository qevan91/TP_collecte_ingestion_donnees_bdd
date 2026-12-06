# M1 TP1 — Staging Ingestion (SQL / Oracle)

Initialisation de la zone de staging sur base Oracle pour l'ingestion des données temps réel Vélib'.

## Structure du dépôt

- `SQL/001_init_staging.sql` : script d'initialisation du schéma/table de staging (`staging.velib_raw` et objets associés).

## Cible de données (`staging.velib_raw`)

- `source` : identifiant de la source de données (ex. `context.source_name`)
- `endpoint` : URL de l'endpoint interrogé (ex. `https://velib-metropole-opendata.smovengo.cloud/opendata/Velib_Metropole/station_status.json`)
- `external_id` : identifiant métier de la station (`station_id`)
- `run_id` : identifiant d'exécution du job ETL
- `payload` : charge utile JSON brute de la station
- `payload_hash` : empreinte SHA-256 (hexadécimale, 64 caractères) calculée sur `payload`

## Exécution

Exécuter le script `SQL/001_init_staging.sql` sur l'instance / PDB Oracle cible avant de lancer le job Talaxie d'ingestion.