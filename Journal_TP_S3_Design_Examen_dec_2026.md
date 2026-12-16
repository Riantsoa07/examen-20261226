# Journal de travail – TP Préparation Examen (sujet B : coopérative de tracteurs)

> Fichier à remplir **en parallèle** du travail et à rendre avec le projet.
> Renseigner chaque section au fur et à mesure, sans attendre la fin. Les heures sont notées au moment réel de l'action.

---

## 1. Identification du groupe

| Champ | Valeur |
|---|---|
| Promotion | DSP6|
| Groupe (numéro ou nom) |ETU4891, ETU4911 |
| Lien du dépôt Git | https://github.com/Riantsoa07/etu4911-4891.git|
| SGBD choisi (MySQL ou PostgreSQL) |Mysql |
| Heure de début du TP |09:45 |
| Heure de fin du TP | |

### Membres du binôme

| Nom et prénom | Numéro d'étudiant | Adresse e-mail | Compte Git |
|---|---|---|---|
| MAMIZO Ida Riantsoa |ETU4891 |idariantsoa@gmail.com |Riantsoa07|
| RAFALIARISOA Felaniaina Lucie |ETU4911 |rafaliarisoafelana@gmail.com |Felana42|

---

## 2. Répartition du travail

Indiquer pour chaque étape le responsable principal, l'heure de début et l'heure de fin.

| Étape | Responsable (E1, E2 ou les deux) | Début | Fin | Terminée (oui, non, partielle) |
|---|---|---|---|---|
| 1. Conception et base de données |E1 | 09:45|10:15 | oui|
| 2. Requêtes SQL : activité et bénéfices |E2|09:50 | 10:20|oui |
| 3. Pannes et disponibilité | E1|10:35 |10:56 |oui |
| 4. Salaire et pourcentages modifiables |E2 |10:35 | 1056|oui |
| 5. Application web (3 pages) |E1 et E2 | 10:40| 11:30| oui|
| Bonus : interventions les plus rentables | E2| | | |
| Bonus : taux de pannes mensuel | E1|11:35 |12:10 |oui |

### Commits principaux

| Heure | Auteur | Message du commit | Étape concernée |
|---|---|---|---|
| |E1 | | Etape1|
| | E2| Ajout donne| Etape2|
| |E1 et E2 | |Etape3 |

---

## 3. Étape 1 – Conception et base de données

### 3.1 Tables identifiées

| Table | Rôle | Colonnes principales |
|---|---|---|
| `tracteur` | Informations sur les tracteurs et recette minimum journalière | `id`, `immatriculation`, `modele`, `recette_minimum` |
| `chauffeur` | Informations sur les chauffeurs | `id`, `nom`, `prenom` |
| `parcelle` | Informations sur les parcelles travaillées | `id`, `nom`, `client`, `surface_hectares` |
| `intervention` | Travail effectué sur une parcelle par un chauffeur avec un tracteur | `id`, `tracteur_id`, `chauffeur_id`, `parcelle_id`, `date_heure_debut`, `date_heure_fin`, `recette`, `gasoil` |
| `panne` | Période d'indisponibilité d'un tracteur | `id`, `tracteur_id`, `date_debut`, `date_fin` |
| `parametre_salaire` | Historique des taux de salaire et de leur date d'effet | `id`, `taux_bas`, `taux_haut`, `date_effet` |
| `salaire_journalier` | Salaire calculé et conservé pour un chauffeur et un jour | `id`, `chauffeur_id`, `tracteur_id`, `date_jour`, `recette_journaliere`, `pourcentage_applique`, `montant_salaire` |


### 3.2 Schéma (MCD ou MLD)

Coller ici le schéma (image ou texte) :

```text
TRACTEUR (id, immatriculation, modele, recette_minimum)
CHAUFFEUR (id, nom, prenom)
PARCELLE (id, nom, client, surface_hectares)
INTERVENTION (id, tracteur_id, chauffeur_id, parcelle_id,
             date_heure_debut, date_heure_fin, recette, gasoil)
PANNE (id, tracteur_id, date_debut, date_fin)
PARAMETRE_SALAIRE (id, taux_bas, taux_haut, date_effet)
SALAIRE_JOURNALIER (id, chauffeur_id, tracteur_id, date_jour,
                    recette_journaliere, pourcentage_applique, montant_salaire)

Relations :
- Un tracteur possède plusieurs interventions et plusieurs pannes.
- Un chauffeur réalise plusieurs interventions.
- Une parcelle peut recevoir plusieurs interventions.
- Une ligne de salaire journalier concerne un chauffeur, un tracteur et une date.
```

### 3.3 Choix de conception à justifier

- Où est enregistré le couple chauffeur et tracteur pour une journée ?
  Réponse : Dans la table `intervention`, avec `chauffeur_id`, `tracteur_id` et les dates/heures de l'intervention. Des règles de contrôle doivent empêcher qu'un autre couple chauffeur/tracteur soit utilisé le même jour.
- Comment est modélisée la panne (période avec date de début et date de fin) ?
  Réponse : Dans la table `panne`, avec `date_debut` et `date_fin`, reliée au tracteur par `tracteur_id`.
- Où est stocké le montant de recette minimum par tracteur ?
  Réponse : Dans la colonne `recette_minimum` de la table `tracteur`.
- Où sont stockés les pourcentages de salaire (6 % et 20 %) ?
  Réponse : Dans la table `parametre_salaire`, avec une `date_effet` pour conserver l'historique des taux.

### 3.4 Script de création et données de test

Fichiers du dépôt : `sql/` (indiquer les noms)

```sql
-- Coller ici les instructions principales (CREATE TABLE)
Tables prévues :
racteur, chauffeur, parcelle, intervention,
panne, parametre_salaire, salaire_journalier.
Les instructions CREATE TABLE seront copiées ici après validation
du script init.php exécuté avec succès.
```

Jeu de données : nombre de tracteurs, de chauffeurs, d'interventions, de jours couverts.

---

## 4. Étape 2 – Requêtes SQL : activité et bénéfices

### Demande 1 – Liste par jour des tracteurs et du chauffeur (hectares, recette, gasoil)

```sql
SELECT
    date_jour,
    tracteur_id,
    chauffeur_id,
    hectares,
    recette,
    gasoil,
    benefice_tracteur,
    SUM(benefice_tracteur) OVER (
        PARTITION BY date_jour
    ) AS benefice_jour
FROM (
    SELECT
        date(i.date_heure_debut) AS date_jour,
        t.id AS tracteur_id,
        c.id AS chauffeur_id,
        SUM(p.surface_hectares) AS hectares,
        SUM(i.recette) AS recette,
        SUM(i.gasoil) AS gasoil,
        SUM(i.recette) - SUM(i.gasoil) AS benefice_tracteur
    FROM intervention i
    JOIN tracteur t ON i.tracteur_id = t.id
    JOIN chauffeur c ON i.chauffeur_id = c.id
    JOIN parcelle p ON i.parcelle_id = p.id
    WHERE date(i.date_heure_debut) = ?
    GROUP BY date(i.date_heure_debut), t.id, c.id
)
ORDER BY tracteur_id;

```

Résultat obtenu (copie du tableau ou capture) :


```01/12/2026

Tracteur : TRACT-001
Chauffeur : Jean
Hectares : 5.5
Recette : 250000 Ar
Gasoil : 50000 Ar
Bénéfice tracteur : 200000 Ar
Bénéfice journalier : 490000 Ar

Tracteur : TRACT-002
Chauffeur : Paul
Hectares : 1.5
Recette : 180000 Ar
Gasoil : 40000 Ar
Bénéfice tracteur : 140000 Ar
Bénéfice journalier : 490000 Ar

Tracteur : TRACT-003
Chauffeur : Marie
Hectares : 4
Recette : 200000 Ar
Gasoil : 50000 Ar
Bénéfice tracteur : 150000 Ar
Bénéfice journalier : 490000 Ar


02/12/2026

Tracteur : TRACT-001
Chauffeur : Paul
Hectares : 5.5
Recette : 250000 Ar
Gasoil : 50000 Ar
Bénéfice tracteur : 200000 Ar
Bénéfice journalier : 470000 Ar

Tracteur : TRACT-002
Chauffeur : Jean
Hectares : 1.5
Recette : 160000 Ar
Gasoil : 35000 Ar
Bénéfice tracteur : 125000 Ar
Bénéfice journalier : 470000 Ar

Tracteur : TRACT-003
Chauffeur : Marie
Hectares : 4
Recette : 190000 Ar
Gasoil : 45000 Ar
Bénéfice tracteur : 145000 Ar
Bénéfice journalier : 470000 Ar


03/12/2026

Tracteur : TRACT-001
Chauffeur : Marie
Hectares : 5.5
Recette : 250000 Ar
Gasoil : 45000 Ar
Bénéfice tracteur : 205000 Ar
Bénéfice journalier : 495000 Ar

Tracteur : TRACT-002
Chauffeur : Paul
Hectares : 1.5
Recette : 170000 Ar
Gasoil : 40000 Ar
Bénéfice tracteur : 130000 Ar
Bénéfice journalier : 495000 Ar

Tracteur : TRACT-003
Chauffeur : Jean
Hectares : 4
Recette : 210000 Ar
Gasoil : 50000 Ar
Bénéfice tracteur : 160000 Ar
Bénéfice journalier : 495000 Ar

```

Difficultés rencontrées :

### Demande 2 – Total du bénéfice par tracteur

```sql
SELECT
    t.id,
    t.immatriculation,
    SUM(i.recette) AS total_recette,
    SUM(i.gasoil) AS total_gasoil,
    SUM(i.recette - i.gasoil) AS total_benefice
FROM tracteur t
JOIN intervention i
    ON t.id = i.tracteur_id
GROUP BY t.id, t.immatriculation
ORDER BY t.id;
```

Résultat obtenu :

```text
TRACT-001
Total recette : 750000 Ar
Total gasoil : 145000 Ar
Total bénéfice : 605000 Ar

TRACT-002
Total recette : 510000 Ar
Total gasoil : 115000 Ar
Total bénéfice : 395000 Ar

TRACT-003
Total recette : 600000 Ar
Total gasoil : 145000 Ar
Total bénéfice : 455000 Ar

```

Vérification manuelle d'au moins un total (calcul à la main) :

### Demande 3 – Total du bénéfice par jour

```sql
SELECT
    DATE(i.date_heure_debut) AS jour,
    SUM(i.recette) AS total_recette,
    SUM(i.gasoil) AS total_gasoil,
    SUM(i.recette - i.gasoil) AS total_benefice
FROM intervention i
GROUP BY DATE(i.date_heure_debut)
ORDER BY jour;

```

Résultat obtenu :

```text
01/12/2026

Total recette : 630000 Ar
Total gasoil : 140000 Ar
Total bénéfice : 490000 Ar


02/12/2026

Total recette : 600000 Ar
Total gasoil : 130000 Ar
Total bénéfice : 470000 Ar


03/12/2026

Total recette : 630000 Ar
Total gasoil : 135000 Ar
Total bénéfice : 495000 Ar
```

---

## 5. Étape 3 – Pannes et disponibilité

### Demande 4 – Tracteurs disponibles à une date donnée

Dates testées (au moins une date avec panne, une date sans panne, une date en limite de période) :

| Date testée | Tracteurs attendus | Tracteurs obtenus | Conforme |
|---|---|---|---|
| 2026-04-02 | TRACT-001, TRACT-002, TRACT-003 | TRACT-001, TRACT-002, TRACT-003 | Oui |
| 2026-04-04 | TRACT-001, TRACT-002, TRACT-003 | TRACT-001, TRACT-002, TRACT-003 | Oui |
| 2026-12-04 | TRACT-001, TRACT-002 | À tester | En attente |

```sql
SELECT *
FROM tracteur t
WHERE NOT EXISTS (
    SELECT 1
    FROM panne p
    WHERE p.tracteur_id = t.id
      AND p.date_debut <= ?
      AND (p.date_fin IS NULL OR p.date_fin >= ?)
)
ORDER BY t.id;
```

---

## 6. Étape 4 – Salaire des chauffeurs

### Demande 5 – Salaire journalier de chaque chauffeur

Règle appliquée : 20 % si recette journalière ≥ recette minimum, 6 % sinon.

```sql
SELECT
    i.tracteur_id,
    i.chauffeur_id,
    date(i.date_heure_debut) AS date_jour,
    SUM(i.recette) AS recette_journaliere,
    t.recette_minimum,
    CASE
        WHEN SUM(i.recette) >= t.recette_minimum THEN 20
        ELSE 6
    END AS pourcentage,
    SUM(i.recette) *
    CASE
        WHEN SUM(i.recette) >= t.recette_minimum THEN 20
        ELSE 6
    END / 100 AS salaire
FROM intervention i
JOIN tracteur t ON t.id = i.tracteur_id
GROUP BY
    i.tracteur_id,
    i.chauffeur_id,
    date(i.date_heure_debut),
    t.recette_minimum
ORDER BY date_jour, i.tracteur_id;

```

Résultat obtenu :

```text
Résultat calculé manuellement à partir des données initiales
du fichier database/init.php pour le 01/12/2026.

Chauffeur Jean :
  Tracteur : TRACT-001
  Recette journalière : 250 000 Ar
  Recette minimum : 100 000 Ar
  Pourcentage : 20 %
  Salaire : 50 000 Ar

Chauffeur Paul :
  Tracteur : TRACT-002
  Recette journalière : 180 000 Ar
  Recette minimum : 120 000 Ar
  Pourcentage : 20 %
  Salaire : 36 000 Ar

Chauffeur Marie :
  Tracteur : TRACT-003
  Recette journalière : 200 000 Ar
  Recette minimum : 90 000 Ar
  Pourcentage : 20 %
  Salaire : 40 000 Ar


```

### Modification des pourcentages

Méthode choisie pour conserver les anciens salaires corrects (historique, date d'effet, autre) : J'utilise une table parametre_salaire avec une colonne date_effet pour conserver l'historique des pourcentages.

Lorsqu'on modifie les pourcentages, une nouvelle ligne est ajoutée dans cette table sans supprimer les anciennes valeurs. Pour calculer un salaire, le système utilise les pourcentages correspondant à la date du salaire.

Les salaires calculés sont enregistrés dans salaire_journalier avec le pourcentage appliqué et le montant du salaire. Ainsi, les anciennes valeurs restent inchangées après une modification.

Schéma de la table des pourcentages :

```sql
CREATE TABLE parametre_salaire (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    taux_bas REAL NOT NULL,
    taux_haut REAL NOT NULL,
    date_effet DATE NOT NULL
);

```

Test réalisé (avant et après modification) :

| Chauffeur | Jour | Salaire avant modification | Salaire après modification | Identique pour les anciens jours |
|---|---|---|---|---|
|Jean |01/12/2026 | 50 000 Ar| 50 000 Ar|Oui |
| Paul|01/12/2026 |36 000 Ar | 36 000 Ar| Oui|

---

## 7. Étape 5 – Application web (PHP Flight MVC)

### 7.1 Structure du projet

| Élément | Fichier ou dossier |
|---|---|
| Fichier de routes | `app/config/routes.php` |
| Contrôleurs | `app/Controllers/InterventionSaisieController.php`, `app/Controllers/InterventionController.php`, `app/Controllers/SalaireController.php` |
| Modèles ou accès base de données | `app/Models/InterventionSaisieModel.php`, `app/Models/InterventionModel.php`, `app/Models/SalaireModel.php` |
| Vues | `app/views/intervention_saisie.php`, `app/views/liste.php`, `app/views/salaire.php` |
| Configuration de la base | `app/config/config.php` ; base SQLite : `database/app.sqlite` |


### 7.2 Pages réalisées

| Page | Route | Contrôleur et méthode | Réalisée (oui, non, partielle) | Responsable |
|---|---|---|---|---|
| Saisie d'une intervention | `GET /intervention` et `POST /intervention/ajouter` | `InterventionSaisieController::index()` et `InterventionSaisieController::ajouter()` | Oui | À compléter |
| Liste par jour avec filtre sur la date | `GET /liste` | `InterventionController::listeJour()` | Partielle : test de la nouvelle intervention à confirmer | À compléter |
| Salaire journalier et modification des pourcentages | `GET /salaires` et `POST /salaires/pourcentages` | `SalaireController::index()` et `SalaireController::modifierPourcentages()` | Oui | À compléter |

### 7.3 Captures d'écran

Ajouter les images dans le dossier `captures/` du dépôt et les référencer :

- Saisie d'une intervention : ![saisie](captures/intervention.png)
- Liste par jour : ![liste](captures/liste.png)
- Salaire : ![salaire](captures/salaires.png)

### 7.4 Fonctionnalités non terminées ou limites connues

-
-

---

## 8. Bonus (si le temps le permet)

### Interventions les plus rentables par jour

```sql

```

### Taux de pannes par mois (en pourcentage, 22 jours de travail par mois)

```sql
WITH RECURSIVE jours_panne AS (
    SELECT
        tracteur_id,
        date(date_debut) AS jour,
        date(COALESCE(date_fin, date('now'))) AS fin
    FROM panne

    UNION ALL

    SELECT
        tracteur_id,
        date(jour, '+1 day'),
        fin
    FROM jours_panne
    WHERE jour < fin
),

jours_ouvrables AS (
    SELECT DISTINCT
        tracteur_id,
        jour
    FROM jours_panne
    WHERE strftime('%w', jour) NOT IN ('0', '6')
)

SELECT
    t.id AS tracteur_id,
    t.immatriculation AS tracteur,
    strftime('%Y-%m', j.jour) AS mois,
    COUNT(*) AS nombre_jours_panne,
    ROUND(COUNT(*) * 100.0 / 22, 2) AS taux_panne
FROM jours_ouvrables j
JOIN tracteur t ON t.id = j.tracteur_id
GROUP BY
    t.id,
    t.immatriculation,
    strftime('%Y-%m', j.jour)
ORDER BY mois, t.id;
```

---

## 9. Usage de l'IA

Lister **chaque** prompt utilisé (assistant IA, moteur de recherche, forum), sans en omettre.

| N° | Heure | Étudiant | Outil | Prompt envoyé (copie intégrale) | Utilisation de la réponse (reprise telle quelle, adaptée, rejetée) |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |

### Exemple de réponse de l'IA corrigée ou rejetée

Décrire un cas où la réponse proposée était fausse ou inadaptée, et la correction apportée :

---

## 10. Bilan

### Fonctionnalités opérationnelles

-

### Points bloquants restants

-

### Apprentissages principaux (3 lignes maximum par étudiant)

- Étudiant 1 :
- Étudiant 2 :

### Déclaration

Nous déclarons que chaque membre du binôme peut expliquer l'ensemble du code et des requêtes rendus.

Signatures (noms) : 
