# Mohammed Mouhajer

**IA générative et automatisation | LLM, RAG, agents IA et Data Engineering**

Casablanca, Maroc · [LinkedIn](https://www.linkedin.com/in/mohammed-mouhajer-48053b2a8/) · [mouhajermed02@gmail.com](mailto:mouhajermed02@gmail.com) · [English](https://github.com/MedByteSystems/MedByteSystems/blob/main/README.en.md)

**Disponible pour un stage de fin d’études de six mois à partir de mars 2027.**

## Profil

Je suis élève ingénieur en dernière année à l’EMSI Casablanca, spécialisé en intelligence artificielle, data et cloud. Je développe en Python des applications qui aident leurs utilisateurs à retrouver une preuve, vérifier un calcul ou décider d’une intervention. Je m’intéresse particulièrement aux systèmes qui associent modèles de langage, recherche documentaire et validation humaine.

## Cinq projets à explorer

| Question de départ | Projet | Exemple à consulter |
| --- | --- | --- |
| Comment repérer un montant incohérent avant de déposer une offre ? | [TenderGuard AI](https://github.com/MedByteSystems/TenderGuard-AI) | [Un écart de 700 MAD, puis sa correction](https://github.com/MedByteSystems/TenderGuard-AI/blob/main/test_review.py) |
| Pourquoi une impression reste-t-elle bloquée et quelle action autoriser ? | [ARI · Diagnostic Windows](https://github.com/MedByteSystems/Agent-autonome-de-r-solution-d-incidents-IT) | [Dix scénarios de diagnostic](https://github.com/MedByteSystems/Agent-autonome-de-r-solution-d-incidents-IT/blob/main/AIMS/evaluation.py) |
| Combien de vélos déplacer avant la prochaine pointe ? | [SmartBike](https://github.com/MedByteSystems/SmartBike-Lakehouse) | [Calcul d’un transfert entre deux stations](https://github.com/MedByteSystems/SmartBike-Lakehouse#une-décision-expliquée-en-chiffres) |
| Comment vérifier une réponse générée à partir d’un cours ? | [RAG Scholar](https://github.com/MedByteSystems/Rag-learning-assistant) | [Réponse avec ses références](https://github.com/MedByteSystems/Rag-learning-assistant/blob/main/rag-learning-assistant/docs/images/rag-answer.png) |
| Comment rapprocher ventes et achats sans compter deux fois les mêmes opérations ? | [EODIP](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform) | [Tableau de bord Power BI](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform/blob/main/docs/images/EODIP_Sales_SupplyChain_Dashboard.png.png) |

## Projets techniques

### [TenderGuard AI · Système RAG d’audit et de pré-contrôle des appels d’offres](https://github.com/MedByteSystems/TenderGuard-AI)

Une pièce peut être présente dans le dossier et rester impossible à vérifier. Une équipe de réponse doit distinguer ce cas d’un document réellement absent et savoir quelle clause relire.

J’ai associé la recherche de clauses avec LangChain et Qdrant à des contrôles explicites des justificatifs et des montants. Le préparateur corrige une pièce, puis le validateur compare les versions et consulte les extraits d’origine. Sur un dossier de test, le système a signalé **quatre non-conformités critiques**. Le [test public](https://github.com/MedByteSystems/TenderGuard-AI/blob/main/test_review.py) reproduit l’une de ces situations, un écart de **700 MAD**.

### [ARI · Assistant multi-agents pour le diagnostic Windows](https://github.com/MedByteSystems/Agent-autonome-de-r-solution-d-incidents-IT)

Deux utilisateurs peuvent signaler la même panne d’impression alors que le service est arrêté chez l’un et fonctionne chez l’autre. Le technicien doit pouvoir justifier chaque intervention.

J’ai orchestré avec LangGraph des agents qui recueillent des observations système et réseau. Le technicien valide l’action proposée avant son exécution. Le [test de basculement](https://github.com/MedByteSystems/Agent-autonome-de-r-solution-d-incidents-IT/blob/main/AIMS/test_routage_relais.py) simule deux indisponibilités d’API et le relais par un modèle local via Ollama.

### [SmartBike · Plateforme Data Lakehouse et prédiction de flux en temps réel](https://github.com/MedByteSystems/SmartBike-Lakehouse)

Lorsqu’une station se vide, déplacer des vélos depuis une autre peut simplement déplacer la pénurie. La décision dépend à la fois des places libres, du stock actuel et de la demande attendue.

J’ai combiné les historiques de trajets et les relevés transmis par MySQL, Debezium et Kafka. Spark MLlib estime les flux à **30 minutes**. Streamlit présente les transferts proposés. Le [calcul de référence sur 78 277 trajets synthétiques](https://github.com/MedByteSystems/SmartBike-Lakehouse/blob/main/docs/baseline_demo.json) utilise la moyenne historique. Le [modèle Random Forest](https://github.com/MedByteSystems/SmartBike-Lakehouse/blob/main/src/batch.py) est évalué séparément dans MLflow.

### [RAG Scholar · Assistant de révision sur PDF](https://github.com/MedByteSystems/Rag-learning-assistant)

Une explication de cours est plus facile à vérifier quand l’étudiant peut remonter au passage utilisé. L’assistant recherche les extraits dans ChromaDB, puis Ollama génère une réponse, un résumé ou un quiz. L’interface regroupe les références par fichier et page.

[Exemple de réponse](https://github.com/MedByteSystems/Rag-learning-assistant/blob/main/rag-learning-assistant/docs/images/rag-answer.png) · [Routage des demandes](https://github.com/MedByteSystems/Rag-learning-assistant/blob/main/rag-learning-assistant/backend/agents/router.py) · [Installation](https://github.com/MedByteSystems/Rag-learning-assistant#installation)

## Expériences professionnelles

### PERFECT IPP · Stage en Data Engineering

**Casablanca, juin – septembre 2026**

Une même référence produit peut apparaître sur plusieurs ventes et plusieurs achats. Pour éviter les doubles comptages dans Power BI, la [vue de suivi logistique](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform/blob/main/sql/bi/vw_supply_chain_performance.sql) agrège ces opérations séparément avant de les rapprocher.

J’ai automatisé l’intégration de six fichiers CSV dans PostgreSQL avec Python et SQL. Le pipeline détecte les doublons, les valeurs manquantes et les références invalides avant de charger les données dans un entrepôt en étoile à cinq dimensions et deux tables de faits.

Après nettoyage, le jeu de données synthétiques contient **98 315 ventes et 19 646 achats**. Le tableau de bord Power BI suit sept indicateurs, dont le taux de retard des livraisons.

[Projet EODIP](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform) · [Étapes du pipeline](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform/blob/main/run_pipeline.py#L10-L16) · [Schéma en étoile](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform/blob/main/docs/images/star-schema.svg) · [Tableau de bord Power BI](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform/blob/main/docs/images/EODIP_Sales_SupplyChain_Dashboard.png.png)

### Omega Ingenieros · Stage en ingénierie logicielle

**Rabat, juillet – septembre 2025**

J’ai développé une application de suivi des incidents en PHP et Laravel. Un tableau de bord permet de suivre les incidents et un export CSV facilite leur analyse.

### EKM · Stage en développement applicatif

**Casablanca, mars – avril 2024**

J’ai développé des interfaces React et des API REST avec Laravel pour gérer les stocks et les commandes.

## Compétences techniques

| Domaine | Compétences et outils |
| --- | --- |
| IA générative | LLM, RAG, systèmes multi-agents, LangChain, LangGraph, Qdrant, Ollama, OCR |
| Data Engineering et automatisation | Python, SQL, ETL, PostgreSQL, MySQL, Spark, Kafka, Delta Lake, Airflow |
| Machine Learning et MLOps | Spark MLlib, scikit-learn, MLflow, Docker, Grafana |
| Développement et BI | FastAPI, PHP, Laravel, Git, Streamlit, Microsoft Power BI, DAX |

## Formation

| Période | Formation | Établissement |
| --- | --- | --- |
| Octobre 2024 – septembre 2027 | Cycle d’ingénieur en informatique et réseaux, spécialité Intelligence artificielle, Data et Cloud (IADC) | EMSI, Casablanca |
| 2022 – 2024 | Technicien spécialisé en développement full-stack | ISGI, Casablanca |
| 2020 – 2022 | Fondamentaux en physique et mathématiques | Faculté Ben M’Sick, Casablanca |
| 2020 | Baccalauréat scientifique, sciences physiques | Lycée Charif Al Idrissi, Casablanca |

## Langues

Arabe (langue maternelle) · Français (courant) · Anglais (professionnel)
