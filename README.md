# Factures bloquées : que faut-il automatiser en priorité ?

**Où se bloquent les factures fournisseurs dans le système de gestion (ERP) d'une entreprise, et que faut-il automatiser en priorité ?**

Avant de payer une facture, une entreprise vérifie qu'elle correspond à la commande et à la marchandise reçue. Si quelque chose manque, le paiement est bloqué et quelqu'un doit souvent intervenir. Ce projet suit 11 698 factures d'un groupe industriel, étape par étape, pour comprendre où se trouve ce travail manuel et comment le réduire.

**Que veut dire « facture » ici ?** Les données suivent chaque ligne de commande, sans numéro de facture. Une « facture » désigne donc une ligne de commande facturée. En regroupant les lignes d'un même fournisseur enregistrées au même moment, on obtient environ 9 500 factures, avec les mêmes résultats : 22 % bloquées et 70 % débloquées à la main.

![Tableau de bord Power BI](tableau_de_bord.png)

## Résultats principaux

- **22 % des factures sont bloquées** (2 588 sur 11 698), et **70 % des déblocages sont faits à la main**.
- **La cause la plus claire** : la facture est enregistrée avant l'arrivée de la marchandise (46 % des blocages).
- **Un blocage court ne va pas avec un paiement plus tardif** : 71 jours, comme les autres factures. Au-delà de 60 jours de blocage, le délai passe à 106 jours.
- **L'automatisation fonctionne déjà en partie** : quand la marchandise n'est pas encore reçue, la part des déblocages manuels passe de 73 % (janvier à mai 2018) à 26 % (à partir de juin).
- **45 % des blocages n'ont pas de cause visible** dans les données, et 94 % d'entre eux sont débloqués à la main.

## Recommandations

1. Terminer l'automatisation du déblocage à la réception de la marchandise.
2. Enregistrer le motif de chaque blocage.
3. Créer une alerte pour les blocages de plus de 30 jours.
4. Travailler avec les quelques fournisseurs les plus concernés.

## Méthode

1. **Préparer** : extraire les commandes et les étapes d'un fichier de 729 Mo au format XES.
2. **Nettoyer** : retirer les étapes en double et les dates hors période.
3. **Mesurer** : calculer avec SQL la durée entre l'émission, l'enregistrement et le paiement.
4. **Expliquer** : classer les blocages par cause et regarder qui les débloque.
5. **Prédire** : estimer le risque de blocage avec une forêt aléatoire, pour les factures dont la marchandise est déjà reçue. Le score AUC est de 0,72 : contrôler les 20 % de factures les plus risquées permet de trouver 48 % des blocages.
6. **Présenter** : construire un tableau de bord Power BI.

## Données

| Élément | Description |
| --- | --- |
| Source | [BPI Challenge 2019](https://data.4tu.nl/articles/_/12715853), Boudewijn van Dongen, 4TU.ResearchData |
| Licence | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Contenu | historique des achats d'un groupe de peintures basé aux Pays-Bas, noms masqués |
| Modification | données réduites à la catégorie « Additives », année 2018 |

Le fichier d'origine est trop volumineux pour être publié ici.

## Contenu du dépôt

| Fichier | Rôle |
| --- | --- |
| `analyse_factures.ipynb` | toute l'analyse, avec une explication pour chaque étape |
| `tableau_de_bord.xlsx` | données utilisées par le tableau de bord |
| `tableau_de_bord.png` | image du tableau de bord Power BI |
| `graphique_durees.png` | délai de paiement selon la durée du blocage |

**Outils :** Python, SQL (DuckDB), pandas, matplotlib, scikit-learn, Power BI.

## Lancer le projet

1. Télécharger `BPI_Challenge_2019.xes` depuis la [source](https://data.4tu.nl/articles/_/12715853) et le placer dans un dossier `data/`.
2. Installer les outils : `pip install -r requirements.txt`
3. Ouvrir `analyse_factures.ipynb` et cliquer sur **Run All**.

## Limites

- Une seule entreprise, une seule catégorie d'achats, en 2018 : les résultats ne décrivent pas les entreprises françaises d'aujourd'hui.
- La date d'échéance n'est pas disponible : l'étude mesure un délai, pas un retard.
- Le motif du blocage n'est pas enregistré : les causes sont déduites de l'ordre des étapes.
- Seules les lignes payées, avec une seule facture et un seul paiement, sont étudiées : 17 % des lignes facturées sont écartées.
- Une personne peut débloquer plusieurs lignes en même temps : le nombre de déblocages manuels ne mesure pas le temps de travail.
- Le modèle de prédiction aide à choisir les factures à vérifier en premier, mais il ne décide pas seul.

## Auteure

Wissal Bouhal, MSc Data Science & AI, TBS Education.

Projet étudiant personnel, sans lien avec l'entreprise étudiée.
