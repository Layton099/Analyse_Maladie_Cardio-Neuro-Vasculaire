# Projet R — Maladies cardio-neuro-vasculaires

Analyse des taux standardisés d'incidence, de mortalité et de prévalence des maladies cardio-neuro-vasculaires par EPCI (données PMSI-MCO, 2021-2023).

## Jeu de données

`maladies-cardio-neuro-vasculaires-taux-standardises-epci.csv`

- 1250 EPCI × 3 pathologies (Insuffisance cardiaque, Cardiopathies ischémiques, Accidents vasculaires cérébraux) × 3 indicateurs (Incidence, Mortalité, Prévalence) = 11 250 lignes
- Source : [odissé Santé publique France](https://odisse.santepubliquefrance.fr/explore/assets/maladies-cardio-neuro-vasculaires-taux-standardises-epci/)

## Problématiques retenues

1. **Disparité géographique de l'incidence** — y a-t-il une différence d'incidence selon la région, et cette variabilité est-elle surtout inter-région ou intra-région ?
2. **Homogénéité des écarts de mortalité entre pathologies selon la région** — l'effet de la pathologie sur la mortalité dépend-il de la région (interaction pathologie × région) ?

## État d'avancement

### Fait — Exploration des données
- [x] Import des données (`projet.rmd`)
- [x] Création des sous-tableaux filtrés par indicateur : `df_incidence`, `df_mortalite`, `df_prevalence`
- [x] Statistique descriptive : répartition du nombre d'EPCI par région (barplot)
- [x] Résumés statistiques (min/max/médiane/moyenne) par pathologie, pour chaque indicateur
- [x] Boxplots de l'incidence par région, un par pathologie (3 graphiques), régions triées par médiane
- [x] Boxplots de la mortalité par région, un par pathologie (3 graphiques), régions triées par médiane

### Fait — Problématique 1 (disparité géographique de l'incidence)
- [x] Tableau récapitulatif des taux d'incidence par pathologie (`kable`)
- [x] Vérification de la normalité des résidus sur l'ensemble des régions (QQ-plot + Shapiro-Wilk), avec comparaison taux brut vs log
- [x] Vérification de la normalité région par région (Shapiro-Wilk par région, 16/17 régions normales → hypothèse de normalité retenue)
- [x] Vérification graphique de l'homogénéité des variances (`plot(model, 1)`)
- [x] ANOVA (`aov`) : incidence ~ région, + calcul du η² (part inter-/intra-région)
- [x] Test post-hoc de Tukey (paires de régions significativement différentes) + visualisation
- [x] Kruskal-Wallis réalisé en complément/vérification

### À faire
- [ ] **Étendre l'ANOVA/Tukey/η² aux deux autres pathologies** (Cardiopathies ischémiques, AVC) — l'analyse actuelle ne couvre que l'Insuffisance cardiaque (`ic`), à répliquer sur `ci` et `avc` pour répondre complètement à la problématique 1
- [ ] Formaliser l'homogénéité des variances avec un test de Levene (`leveneTest`), en plus du graphique des résidus
- [ ] Interpréter et rédiger les résultats de la problématique 1 (quelle(s) région(s) se démarque(nt), part inter-/intra-région)
- [ ] Vérification des hypothèses sur `df_mortalite`
- [ ] ANOVA à deux facteurs avec interaction : mortalité ~ pathologie × région — problématique 2
- [ ] Interaction plot (mortalité moyenne par pathologie, une ligne par pathologie, x = région)
- [ ] Rédaction du rapport (Introduction, Matériel et Méthodes, Résultats, Discussion)
- [ ] Préparation des slides pour l'oral

## Répartition du travail

| Qui | Tâche |
|---|---|
| Personne 1 | Exploration des données, Matériel et Méthodes, appui transversal |
| Personne 2 | Problématique 1 (disparité géographique de l'incidence) |
| Personne 3 | Problématique 2 (interaction pathologie × région sur la mortalité) |

## Rendu

| Livrable | Deadline |
|---|---|
| Rapport (5-10 pages) + script `.Rmd` | Lundi 04/01, 23h |
| Oral (10 min présentation + questions) | Mercredi 06/01, 10h-12h |

## Structure du dépôt

- `projet.rmd` — script principal (import, exploration, analyses)
