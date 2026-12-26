# Mohammed Mouhajer

**IA générative & Data Engineering | LLM, RAG et agents IA**

Casablanca, Maroc · [LinkedIn](https://www.linkedin.com/in/mohammed-mouhajer-48053b2a8/) · [mouhajermed02@gmail.com](mailto:mouhajermed02@gmail.com) · [English](https://github.com/MedByteSystems)

**Disponible pour un stage de fin d’études de six mois à partir de mars 2027.**

## Profil

Élève ingénieur en dernière année à l’EMSI Casablanca, je développe des applications d’IA générative en Python. Mes projets portent sur la recherche de justificatifs dans des documents, la validation humaine des actions proposées par des agents et le contrôle de la qualité des données.

Le code de [RAG Scholar montre comment citer les pages d’un PDF](https://github.com/MedByteSystems/Rag-learning-assistant/blob/main/rag-learning-assistant/backend/agents/rag_agent.py#L165-L187). Celui d’[EODIP montre comment détecter les ventes sans produit associé](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform/blob/main/src/validation/validate_pipeline.py#L90-L101).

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

### TenderGuard AI · Pré-contrôle des dossiers d’appels d’offres

Pour vérifier un dossier, il faut retrouver le justificatif correspondant à chaque exigence du règlement de consultation. J’ai développé un système RAG qui extrait le texte des fichiers PDF et Word, applique l’OCR aux pièces scannées et recherche les passages pertinents avec LangChain et Qdrant.

Sur un dossier de test, le système a signalé **quatre non-conformités critiques**, dont un écart de **700 MAD** sur le montant déclaré.

### Assistant multi-agents pour le diagnostic Windows

Des agents orchestrés avec LangGraph analysent les données système et réseau. Le service Python et FastAPI transmet leurs observations à un LLM qui propose des vérifications ciblées. **Le technicien valide chaque action avant son exécution.**

Pour tester la continuité du diagnostic, j’ai simulé une panne des API distantes et vérifié le basculement automatique vers un modèle local avec Ollama.

### Data Lakehouse · Prévision des flux de vélos en libre-service

Pour anticiper la saturation ou la pénurie de vélos en station, j’ai combiné les historiques de trajets et les variations de disponibilité transmises en temps réel par MySQL, Debezium et Kafka. Spark traite les données dans Delta Lake. Airflow orchestre les traitements et Great Expectations contrôle la qualité des données.

Un modèle Random Forest entraîné avec Spark MLlib prévoit les flux **à 30 minutes**. MLflow suit les expérimentations et Streamlit affiche les transferts de vélos recommandés.

### [RAG Scholar · Assistant de révision sur PDF](https://github.com/MedByteSystems/Rag-learning-assistant)

Ce projet complémentaire permet de vérifier la réponse d’un modèle local à partir du document d’origine. ChromaDB retrouve les passages et Ollama génère la réponse. Lorsque plusieurs passages proviennent de la même page, le système regroupe les références par fichier et par numéro de page.

[Exemple de réponse](https://github.com/MedByteSystems/Rag-learning-assistant/blob/main/rag-learning-assistant/docs/images/rag-answer.png) · [Routage des demandes](https://github.com/MedByteSystems/Rag-learning-assistant/blob/main/rag-learning-assistant/backend/agents/router.py#L44) · [Installation](https://github.com/MedByteSystems/Rag-learning-assistant#run-locally)

## Formation

| Période | Formation | Établissement |
| --- | --- | --- |
| Octobre 2024 – septembre 2027 | Cycle d’ingénieur en informatique et réseaux, spécialité Intelligence artificielle, Data et Cloud (IADC) | EMSI, Casablanca |
| 2022 – 2024 | Technicien spécialisé en développement full-stack | ISGI, Casablanca |
| 2020 – 2022 | Fondamentaux en physique et mathématiques | Faculté Ben M’Sick, Casablanca |
| 2020 | Baccalauréat scientifique, sciences physiques | Lycée Charif Al Idrissi, Casablanca |

## Langues

Arabe (langue maternelle) · Français (courant) · Anglais (professionnel)
