# Omega · Suivi des incidents techniques

[Retour au portfolio](https://github.com/MedByteSystems) · [English](README.en.md) · [Ouvrir le fichier de démonstration](demo.html)

À 8 h 15, la borne d’accueil d’un site cesse de se connecter. L’agent prévient l’équipe technique. Une heure plus tard, un collègue reprend le poste. Il doit retrouver ce qui a déjà été essayé, savoir qui traite la demande et pouvoir expliquer aux visiteurs si la borne est de nouveau disponible.

Quand les réponses se trouvent dans des échanges de courriels et des pièces jointes séparées, un simple changement d’équipe peut interrompre le suivi. Le problème consiste à **conserver le fil d’un incident de la déclaration à la clôture**.

## Ce que j’ai développé pendant mon stage

Chez **Omega Ingenieros**, j’ai travaillé sur une application web de suivi d’anomalies. Une référence relie le signalement du site, la réponse technique, les observations de diagnostic et la fiche de résolution.

L’agent du site suit les demandes de son entité. L’équipe technique traite les incidents ouverts et renseigne les actions. L’administrateur dispose d’une vue transversale, de filtres et de rapports PDF.

> **À propos des images et de la démo**  
> Le code Laravel du stage reste privé. J’ai recréé ce parcours dans une simulation autonome avec un équipement, un site et des données fictifs. Les quatre captures ci-dessous proviennent de cette simulation. Elle illustre les décisions prises à chaque étape sans connexion au système de l’entreprise.

## Essayer le parcours hors ligne

1. Ouvrir [demo.html](demo.html) sur GitHub. Cliquer sur l’icône de téléchargement **Download raw file**, puis ouvrir le fichier enregistré dans un navigateur.
2. Modifier la priorité ou le symptôme. Passer à la prise en charge et vérifier que la fiche conserve les changements.
3. Préciser la garantie et le plan d’intervention. À la dernière étape, essayer de confirmer la clôture avant de cocher la vérification du retour au service.
4. Cocher la confirmation, afficher le bilan et choisir **Imprimer le bilan** pour obtenir une version papier ou PDF. **Réinitialiser** rétablit le scénario initial.

La simulation fonctionne sans compte ni appel réseau. Les modifications restent en mémoire jusqu’au rechargement. Les onglets permettent d’explorer les étapes librement. Le parcours illustre les écrans et les décisions, sans reproduire le contrôle des rôles du serveur.

## 1. Une fiche qui évite de répéter le diagnostic

La borne est alimentée et le poste voisin fonctionne. L’agent ajoute ces deux observations au signalement afin que l’équipe technique puisse commencer par les éléments qui restent à vérifier. Dans l’application métier, une photo peut aussi compléter la description.

![Signalement de la borne fictive avec sa référence et son niveau d’urgence](etape-1.png)

## 2. Une prise en charge explicite

L’équipe examine l’urgence demandée et enregistre ses premières observations. Le site sait ainsi que la demande a été reçue. La fiche passe de **Soumise** à **Ouverte**.

![Confirmation de la priorité et observations de réception](etape-2.png)

## 3. Un diagnostic que la personne suivante peut reprendre

Dans cet exemple, l’équipe prévoit de contrôler le raccordement local avant de tester une nouvelle session. Le dossier indique la garantie, le plan proposé et l’état **En cours**. Un collègue qui reprend l’intervention retrouve les hypothèses et la prochaine action.

![Diagnostic avec garantie et plan d’intervention sur une borne fictive](etape-3.png)

## 4. Une clôture vérifiable

Le remplacement du connecteur est l’intervention. La session réussie sur la borne est la vérification du résultat. Le compte rendu distingue les deux pour qu’une personne puisse comprendre pourquoi l’incident a été clôturé.

![Contrôle final et compte rendu de résolution](etape-4.png)

## Comment fonctionne la version Laravel ?

| Besoin | Choix de conception |
| --- | --- |
| Retrouver la même fiche depuis plusieurs espaces | Les modèles Eloquent associent la référence d’incident, le site et le déclarant. |
| Séparer les responsabilités | Les routes Laravel distinguent les rôles. Les formulaires Blade présentent les champs utiles à chaque étape. |
| Retrouver une demande | Recherche par référence, filtres par statut, site ou période selon l’espace. |
| Informer les intervenants | Les changements de statut alimentent les notifications en base et les messages électroniques. |
| Suivre l’activité | Le tableau de bord agrège les dossiers par période et par statut. Dompdf produit une fiche individuelle et des rapports. |

**Environnement de développement** · PHP, Laravel 10, MySQL, Blade, Tailwind CSS, Alpine.js, Vite et Dompdf.

## Ce que le scénario permet de vérifier

Le même incident reste identifiable tout au long du parcours. L’agent retrouve les observations initiales, l’équipe distingue une intervention prévue d’une intervention terminée et le bilan indique comment le retour au service a été confirmé.

Pour quantifier l’impact en exploitation, il faudrait comparer les délais de prise en charge, de résolution et les taux de réouverture sur des périodes comparables. Cette démonstration ne contient aucune statistique interne.

[Voir le code de la simulation](demo.html) · [Explorer les autres projets](https://github.com/MedByteSystems)
