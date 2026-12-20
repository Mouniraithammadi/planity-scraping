# Planity Coiffeur Scraper ✂️💈

Ce projet permet de scraper automatiquement l'ensemble des salons **Coiffeurs & Barbiers** référencés sur [Planity.com](https://www.planity.com/coiffeur/france).

---

## 📌 Informations extraites

1. **Nom de l'entreprise** (`nom`)
2. **Lien Planity** (`url`)
3. **Ville** (`ville`, `code_postal`, `adresse`)
4. **Numéro de Téléphone** (`telephone`)
5. **Email** (`email` si disponible)
6. **Website** (`website` - site externe pour extraction d'emails au prochain step)
7. **Réseaux Sociaux** (`facebook`, `instagram`)
8. **Prestations & Tarifs** (`prestations_summary` - catégories, durées et prix)
9. **Note & Nombre d'avis** (`note`, `nombre_avis`)

---

## 📁 Fichiers générés

| Fichier | Description |
|---|---|
| [planity_resultats.json](planity_resultats.json) | Export JSON structuré avec auto-sauvegarde batch |
| [planity_resultats.csv](planity_resultats.csv) | Export CSV UTF-8 avec BOM (Excel/Google Sheets) |
| [planity_resultats.xlsx](planity_resultats.xlsx) | Classeur Excel propre prêt à l'emploi |
| [planity_urls.txt](planity_urls.txt) | Index des URLs d'établissements Planity |
| [requirements.txt](requirements.txt) | Liste des dépendances Python à installer |

---

## Vérifier les résultats

Choisissez un établissement dans [l’exemple JSON](sample_scraped.json) et comparez ses prestations avec [la page HTML enregistrée](sample_establishment.html). Vérifiez les unités de durée, les prix et les champs absents avant de traiter un lot complet.

Pour contrôler les exports, comparez le nombre de liens d’établissement distincts dans les trois formats. Un salon peut proposer plusieurs prestations, ce qui explique que le nombre de lignes puisse varier.

## 🚀 Utilisation sur Serveur

### 1. Installation des dépendances
```bash
pip install -r requirements.txt
```

### 2. Exécution du scraper complet (53 961 Coiffeurs)
```bash
# Sur serveur avec concurrence élevée (ex: 50 ou 100 travailleurs simultanés)
python coiffeur_scraper.py --concurrency 50
```

### 3. Exécution en arrière-plan (Linux nohup / screen)
```bash
nohup python coiffeur_scraper.py --concurrency 100 > scraper.log 2>&1 &
```

---

## ⚙️ Options du Scraper

- `--concurrency N` : Nombre de requêtes HTTP parallèles (par défaut `50`). Sur serveur rapide, vous pouvez monter à `100`.
- `--max-urls N` : Limite optionnelle si besoin de tester un sous-ensemble.
- `--output NOM` : Nom du préfixe des fichiers (par défaut `planity_resultats`).

---

**Thèmes** · [python](https://github.com/topics/python) · [web-scraping](https://github.com/topics/web-scraping) · [data-extraction](https://github.com/topics/data-extraction) · [json](https://github.com/topics/json)
