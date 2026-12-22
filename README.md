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

### Fait
- [x] Import des données (`projet.rmd`)
- [x] Création des sous-tableaux filtrés par indicateur : `df_incidence`, `df_mortalite`, `df_prevalence`
- [x] Statistique descriptive : répartition du nombre d'EPCI par région (barplot)
- [x] Résumés statistiques (min/max/médiane/moyenne) par pathologie, pour chaque indicateur
- [x] Boxplots de l'incidence par région, un par pathologie (3 graphiques), régions triées par médiane
- [x] Boxplots de la mortalité par région, un par pathologie (3 graphiques), régions triées par médiane

### À faire
- [ ] Vérification des hypothèses (normalité des résidus, homogénéité des variances) sur `df_incidence`
- [ ] ANOVA (ou Kruskal-Wallis) : incidence ~ région — problématique 1
- [ ] Test post-hoc si effet significatif (Tukey ou Dunn) + calcul du η² (part inter-région / intra-région)
- [ ] Vérification des hypothèses sur `df_mortalite`
- [ ] ANOVA à deux facteurs avec interaction : mortalité ~ pathologie × région — problématique 2
- [ ] Interaction plot (mortalité moyenne par pathologie, une ligne par pathologie, x = région)
- [ ] Rédaction du rapport (Introduction, Matériel et Méthodes, Résultats, Discussion)
- [ ] Préparation des slides pour l'oral

## Rendu

| Livrable | Deadline |
|---|---|
| Rapport (5-10 pages) + script `.Rmd` | Lundi 04/01, 23h |
| Oral (10 min présentation + questions) | Mercredi 06/01, 10h-12h |

## Structure du dépôt

- `projet.rmd` — script principal (import, exploration, analyses)
