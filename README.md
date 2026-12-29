# TechStore - Analyse des ventes

Tableau de bord Power BI des ventes d'une chaîne de magasins d'électronique au premier semestre 2024 (chiffre d'affaires, marges, régions, produits et clients).

## Dashboard

![TechStore Power BI Dashboard](dashboard_1.png)

## Data
- Sources : `Ventes.csv`, `Produits.csv`, `Magasins.csv`, `Clients.csv`.

## Technologies utilisées

- **Power BI** – Visualisation et tableaux de bord interactifs.
- **Power Query (ETL)** – Extraction, nettoyage et transformation des données.
- **DAX** – Mesures et indicateurs de performance (KPI).
- **Data Modeling** – Modélisation en étoile.
- **CSV** – Sources de données.

## Préparation des données (Power Query)

- **Ventes :** colonnes renommées (`Identifiant Vente`, `Date de Vente`, `Montant HT`), date convertie, ajout de `Montant TTC` (HT × 1,20).
- **Produits :** ajout de `Marge_Unitaire` et `Taux_Marge`, suppression des espaces superflus.
- **Magasins et Clients :** promotion des en-têtes et typage des colonnes.

## Modèle de données

Schéma en étoile, relations plusieurs-à-un à filtrage unique.

| Table de faits | Clé | Table de dimension | Clé |
|---|---|---|---|
| Ventes | `ID_Produit` | Produits | `ID_Produit` |
| Ventes | `ID_Client` | Clients | `ID_Client` |
| Ventes | `ID_Magasin` | Magasins | `ID_Magasin` |
| Ventes | `Date de Vente` | Calendrier | `Date` |

`Calendrier` couvre l’année 2024 : `Année`, `Numéro Mois`, `Nom du Mois`, `Trimestre`, `Jour Semaine`.

## Mesures DAX principales

```dax
CA Total = SUM ( Ventes[Montant HT] )

Nombre Ventes = COUNT ( Ventes[Identifiant Vente] )

Panier Moyen = DIVIDE ( [CA Total], [Nombre Ventes], 0 )

Marge Totale =
SUMX (
    Ventes,
    Ventes[Quantite]
        * ( RELATED ( Produits[Prix_Unitaire] ) - RELATED ( Produits[Cout_Unitaire] ) )
)

CA Mois Précédent =
CALCULATE ( [CA Total], DATEADD ( Calendrier[Date], -1, MONTH ) )

Évolution CA (%) =
VAR MoisActuel = [CA Total]
VAR MoisPrecedent = [CA Mois Précédent]
RETURN
    IF (
        ISBLANK ( MoisPrecedent ),
        BLANK (),
        DIVIDE ( MoisActuel - MoisPrecedent, MoisPrecedent, 0 ) * 100
    )

Produit A Risque =
VAR TauxMarge = DIVIDE ( [Marge Totale], [CA Total], 0 ) * 100
RETURN
    IF ( AND ( TauxMarge < 30, [Quantité Totale] < 10 ), "A Risque", "OK" )
```

Autres mesures : `Quantité Totale`, `Quantite Vendue`, `Marge Unitaire` (moyenne des prix moins moyenne des coûts).

## Contenu du tableau de bord

- **Indicateurs :** CA total, nombre de ventes, panier moyen, marge totale.
- **Graphiques :** CA par mois, CA par région, CA par produit, évolution de la marge.
- **Tableaux :** matrice produit × type de client, rentabilité et risque par produit, évolution mensuelle du CA.
- **Segments :** trimestre et magasin.

## Principaux résultats (sans filtre)

| Indicateur | Valeur |
|---|---|
| CA total | 15 550 € |
| Nombre de ventes | 20 |
| Panier moyen | 777,50 € |
| Marge totale | 5 450 € (35,0 %) |
| Quantité vendue | 39 |

- **Région :** l’Île-de-France arrive en tête avec 7 500 € (48,2 %).
- **Catégorie :** les Accessoires dominent avec 7 750 €.
- **Clientèle :** les Professionnels réalisent 8 450 €, les Particuliers 7 100 €.
- **Mois :** janvier et juin sont les plus forts (3 150 €), avril le plus faible (1 800 €).
- **Risque :** aucun produit n’est « à risque », car tous ont un taux de marge d’au moins 31,25 %.

## Utilisation

1. Ouvrir le fichier `.pbix` avec Power BI Desktop.
2. Filtrer avec les segments ou en cliquant sur les graphiques.
