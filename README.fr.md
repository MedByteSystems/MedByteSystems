# Mohammed Mouhajer

**IA générative et automatisation | LLM, RAG, agents IA et Data Engineering**

Casablanca, Maroc · [LinkedIn](https://www.linkedin.com/in/mohammed-mouhajer-48053b2a8/) · [mouhajermed02@gmail.com](mailto:mouhajermed02@gmail.com) · [English](https://github.com/MedByteSystems/MedByteSystems/blob/main/README.en.md)

**Disponible pour un stage de fin d’études de six mois à partir de mars 2027.**

## Profil

Élève ingénieur en dernière année à l’EMSI Casablanca, spécialisé en intelligence artificielle, data et cloud, je développe en Python des applications qui combinent recherche documentaire, modèles de langage et automatisation. Je travaille aussi sur la qualité des données, de leur collecte à leur exploitation dans des modèles prédictifs et des tableaux de bord.

[Pré-contrôle des appels d’offres](https://github.com/MedByteSystems/TenderGuard-AI) · [Diagnostic Windows](https://github.com/MedByteSystems/Agent-autonome-de-r-solution-d-incidents-IT) · [Prévision des flux de vélos](https://github.com/MedByteSystems/SmartBike-Lakehouse) · [Révision sur PDF](https://github.com/MedByteSystems/Rag-learning-assistant) · [Pilotage des ventes et des achats](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform)

## Compétences techniques

| Domaine | Compétences et outils |
| --- | --- |
| IA générative | LLM, RAG, systèmes multi-agents, LangChain, LangGraph, Qdrant, Ollama, OCR |
| Data Engineering et automatisation | Python, SQL, ETL, PostgreSQL, MySQL, Spark, Kafka, Delta Lake, Airflow |
| Machine Learning et MLOps | Spark MLlib, scikit-learn, MLflow, Docker, Grafana |
| Développement et BI | FastAPI, PHP, Laravel, Git, Streamlit, Microsoft Power BI, DAX |

## Expériences professionnelles

### PERFECT IPP · Stage en Data Engineering

**Casablanca, juin – septembre 2026**

J’ai automatisé l’intégration de six fichiers CSV dans PostgreSQL avec Python et SQL. Le pipeline détecte les doublons, les valeurs manquantes et les références invalides avant de charger les données dans un entrepôt en étoile à cinq dimensions et deux tables de faits.

Après nettoyage, le jeu de données synthétiques contient **98 315 ventes et 19 646 achats**. Le tableau de bord Power BI suit sept indicateurs, dont le taux de retard des livraisons.

[Projet EODIP](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform) · [Étapes du pipeline](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform/blob/main/run_pipeline.py#L10-L16) · [Schéma en étoile](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform/blob/main/docs/images/star-schema.svg) · [Tableau de bord Power BI](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform/blob/main/docs/images/EODIP_Sales_SupplyChain_Dashboard.png.png)

### Omega Ingenieros · Stage en ingénierie logicielle

**Rabat, juillet – septembre 2025**

J’ai développé une application de suivi des incidents en PHP et Laravel. Un tableau de bord permet de suivre les incidents et un export CSV facilite leur analyse.

### EKM · Stage en développement applicatif

**Casablanca, mars – avril 2024**

J’ai développé des interfaces React et des API REST avec Laravel pour gérer les stocks et les commandes.

## Projets techniques

### [TenderGuard AI · Système RAG d’audit et de pré-contrôle des appels d’offres](https://github.com/MedByteSystems/TenderGuard-AI)

Pour faciliter la revue d’un dossier, j’ai associé la recherche de clauses avec LangChain et Qdrant à des contrôles explicites sur les justificatifs et les montants. Le préparateur peut corriger une pièce, puis le validateur compare les versions et consulte les extraits d’origine.

Sur un dossier de test, le système a signalé **quatre non-conformités critiques**, dont un écart de **700 MAD**.

[Reproduire l’écart de 700 MAD sur un document Word fictif](https://github.com/MedByteSystems/TenderGuard-AI/blob/main/test_review.py) · [Guide de prise en main](https://github.com/MedByteSystems/TenderGuard-AI/blob/main/GUIDE.fr.md)

### [ARI · Assistant multi-agents pour le diagnostic Windows](https://github.com/MedByteSystems/Agent-autonome-de-r-solution-d-incidents-IT)

J’ai orchestré avec LangGraph des agents qui analysent les données système et réseau. L’application FastAPI présente les éléments du diagnostic au technicien, qui valide chaque intervention. En cas d’indisponibilité des API distantes, un modèle local via Ollama peut prendre le relais.

[Examiner les dix scénarios de diagnostic](https://github.com/MedByteSystems/Agent-autonome-de-r-solution-d-incidents-IT/blob/main/AIMS/evaluation.py) · [Voir le test de basculement simulé](https://github.com/MedByteSystems/Agent-autonome-de-r-solution-d-incidents-IT/blob/main/AIMS/test_routage_relais.py)

### [SmartBike · Plateforme Data Lakehouse & Prédiction de Flux en Temps Réel](https://github.com/MedByteSystems/SmartBike-Lakehouse)

J’ai combiné les historiques de trajets avec les variations de disponibilité transmises par MySQL, Debezium et Kafka. Spark traite ces données dans Delta Lake, Airflow orchestre les traitements et Great Expectations contrôle leur qualité.

Un modèle Random Forest sous Spark MLlib prévoit les flux **à 30 minutes**. MLflow suit les expérimentations et Streamlit affiche les transferts recommandés.

[Voir les résultats de la moyenne historique sur 78 277 trajets synthétiques](https://github.com/MedByteSystems/SmartBike-Lakehouse/blob/main/docs/baseline_demo.json) · [Examiner le modèle Spark MLlib](https://github.com/MedByteSystems/SmartBike-Lakehouse/blob/main/src/batch.py)

### [RAG Scholar · Assistant de révision sur PDF](https://github.com/MedByteSystems/Rag-learning-assistant)

Ce projet complémentaire permet de vérifier la réponse d’un modèle local à partir du document d’origine. ChromaDB retrouve les passages et Ollama génère la réponse. Lorsque plusieurs passages proviennent de la même page, le système regroupe les références par fichier et par numéro de page.

[Exemple de réponse](https://github.com/MedByteSystems/Rag-learning-assistant/blob/main/rag-learning-assistant/docs/images/rag-answer.png) · [Routage des demandes](https://github.com/MedByteSystems/Rag-learning-assistant/blob/main/rag-learning-assistant/backend/agents/router.py#L44) · [Installation](https://github.com/MedByteSystems/Rag-learning-assistant#installation)

## Formation

| Période | Formation | Établissement |
| --- | --- | --- |
| Octobre 2024 – septembre 2027 | Cycle d’ingénieur en informatique et réseaux, spécialité Intelligence artificielle, Data et Cloud (IADC) | EMSI, Casablanca |
| 2022 – 2024 | Technicien spécialisé en développement full-stack | ISGI, Casablanca |
| 2020 – 2022 | Fondamentaux en physique et mathématiques | Faculté Ben M’Sick, Casablanca |
| 2020 | Baccalauréat scientifique, sciences physiques | Lycée Charif Al Idrissi, Casablanca |

## Langues

Arabe (langue maternelle) · Français (courant) · Anglais (professionnel)
