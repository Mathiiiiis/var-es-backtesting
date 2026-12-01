# VaR et Expected Shortfall avec backtesting

Mesure du risque de marché d'un portefeuille multi-actifs par trois méthodes (historique, paramétrique, Monte Carlo), calcul de l'Expected Shortfall, puis validation des modèles par backtesting statistique (tests de Kupiec et de Christoffersen).

## Question de recherche

Les modèles de VaR couramment utilisés sont-ils fiables, notamment en période de crise (stress de mars 2020) ? La VaR gaussienne sous-estime-t-elle les risques de queue par rapport aux approches historique et Student ?

## Données

* 8 ETF via `yfinance` : SPY, QQQ, EFA, EEM, TLT, GLD, XLE, XLF
* Données 2015-2024, rendements journaliers simples (prix ajustés), portefeuille équipondéré
* Après la fenêtre initiale de 250 jours, le backtest couvre 2 265 jours (2016-2024), dont le krach Covid de 2020

## Méthodes

| Méthode | Principe |
|---|---|
| Historique | Quantile empirique des pertes sur la fenêtre |
| Gaussienne | `VaR = -mu_p + sigma_p * z_alpha`, `sigma_p = sqrt(w' Σ w)` |
| Student (nu = 5) | Idem avec queues épaisses, variance calée sur la fenêtre |
| Monte Carlo | 10 000 scénarios corrélés (Cholesky de Σ), chocs gaussiens |

* Niveaux : 95 % et 99 %, horizon 1 jour
* Expected Shortfall : perte moyenne au-delà de la VaR, pour chaque méthode
* Estimation glissante : fenêtre de 250 jours, recalculée chaque jour, sans information du futur

## Backtesting

* **Kupiec (POF)** : le taux de dépassements est-il égal à `1 - alpha` ?
* **Christoffersen** : les dépassements sont-ils indépendants (pas de grappes) ?
* **Couverture conditionnelle** : combinaison des deux (χ² à 2 ddl)
* Seuil de rejet : p-value < 5 %

## Résultats

![Rendements vs VaR 99 %](rendements_vs_var99.png)
![Zoom 2020](zoom_2020.png)

### VaR 99 % (22,7 dépassements attendus sur 2 265 jours)

| Méthode | Dépassements | Taux | p Kupiec | p Christoffersen | p Cond. Cov. | Verdict |
|---|---|---|---|---|---|---|
| Historique | 34 | 1,50 % | 0,0257 | 0,0001 | < 0,0001 | Rejeté |
| Gaussienne | 51 | 2,25 % | < 0,0001 | 0,0009 | < 0,0001 | Rejeté |
| Student (nu = 5) | 39 | 1,72 % | 0,0017 | 0,0042 | 0,0001 | Rejeté |
| Monte Carlo | 53 | 2,34 % | < 0,0001 | 0,0013 | < 0,0001 | Rejeté |

### VaR 95 % (113,3 dépassements attendus)

| Méthode | Dépassements | Taux | p Kupiec | p Christoffersen | p Cond. Cov. | Verdict |
|---|---|---|---|---|---|---|
| Historique | 117 | 5,17 % | 0,7191 | 0,0003 | 0,0013 | Rejeté |
| Gaussienne | 111 | 4,90 % | 0,8277 | 0,0003 | 0,0014 | Rejeté |
| Student (nu = 5) | 129 | 5,70 % | 0,1370 | 0,0003 | 0,0005 | Rejeté |
| Monte Carlo | 116 | 5,12 % | 0,7917 | 0,0002 | 0,0011 | Rejeté |

### Extension EWMA (lambda = 0,94)

| Niveau | Méthode | Dépassements | Taux | p Kupiec | p Christoffersen | p Cond. Cov. | Verdict |
|---|---|---|---|---|---|---|---|
| 95 % | EWMA-Gaussienne | 122 | 5,39 % | 0,4045 | 0,8620 | 0,6959 | OK |
| 95 % | EWMA-Student | 141 | 6,23 % | 0,0098 | 0,7757 | 0,0343 | Rejeté |
| 99 % | EWMA-Gaussienne | 51 | 2,25 % | < 0,0001 | 0,4604 | < 0,0001 | Rejeté |
| 99 % | EWMA-Student | 35 | 1,55 % | 0,0157 | 0,1184 | 0,0160 | Rejeté |

Tableaux complets : `backtest_results.csv` et `backtest_results_ext.csv`.

## Conclusions

1. **La VaR gaussienne sous-estime nettement le risque à 99 %** : 51 dépassements au lieu de 23 attendus (2,25 % contre 1 %), soit un taux plus de deux fois trop élevé. La méthode Monte Carlo, qui simule des chocs gaussiens corrélés, donne logiquement le même résultat (53 dépassements) : elle ne corrige pas l'hypothèse de normalité, elle l'approxime numériquement.
2. **Les approches à queues épaisses font mieux, sans passer le test.** L'historique (34 dépassements, p = 0,026) et la Student (39, p = 0,002) se rapprochent du niveau attendu, mais restent rejetées par Kupiec à 99 %. Sur cet échantillon, l'historique est la plus proche de 1 %.
3. **À 95 %, la fréquence est correcte mais pas l'indépendance.** Aucun modèle n'est rejeté par Kupiec, tous le sont par Christoffersen (p ≈ 0,0003) : les dépassements arrivent par grappes, visibles en février 2018, en mars 2020 et au printemps 2022. Le problème principal est donc la **dynamique de la volatilité**, plus que la forme des queues.
4. **Le stress de 2020 révèle deux défauts opposés.** Les modèles à fenêtre de 250 jours réagissent trop lentement : 8 à 10 dépassements entre février et juin 2020, concentrés sur quelques jours de mars. À l'inverse, la VaR historique reste figée à environ 6,9 % jusqu'en mars 2021, car la pire perte de mars 2020 reste dans la fenêtre : elle devient très conservatrice, donc coûteuse en capital.
5. **Un modèle conditionnel corrige l'indépendance.** Avec l'EWMA, Christoffersen n'est plus rejeté (p entre 0,12 et 0,86 selon le modèle et le niveau). À 95 %, l'EWMA-Gaussienne est le seul modèle qui passe tous les tests. À 99 %, la fréquence reste trop élevée (Kupiec rejeté) : l'EWMA règle les grappes, pas l'épaisseur des queues. La Student à nu = 5 remise à l'échelle par la variance a un quantile à 95 % inférieur à celui de la gaussienne, ce qui explique ses 5,7 % de dépassements à ce niveau.

## Limites

* Peu de dépassements à 99 % (environ 23 attendus) : puissance limitée des tests
* Huit modèles testés sur le même échantillon : un rejet isolé doit être lu avec prudence
* nu = 5 fixé et non estimé ; Monte Carlo gaussien (pas de copule ni de Student multivarié)
* Portefeuille équipondéré, pas de coûts de liquidation ni de rééquilibrage
* Les dépassements de 2020 pèsent lourd dans les tests : le résultat dépend en partie de cette période

## Pistes d'amélioration

GARCH(1,1) ou Filtered Historical Simulation (volatilité conditionnelle et queues épaisses ensemble), estimation de nu par maximum de vraisemblance, Monte Carlo avec Student multivarié, backtest formel de l'ES (Acerbi-Szekely), VaR à 10 jours.

## Reproduire

```bash
pip install numpy pandas scipy matplotlib yfinance ipykernel
```
Ouvrir `var_es_backtesting.ipynb` dans VS Code (extension Jupyter) et exécuter toutes les cellules.

## Références

* Kupiec (1995), *Techniques for Verifying the Accuracy of Risk Measurement Models*
* Christoffersen (1998), *Evaluating Interval Forecasts*
* Comité de Bâle, *Supervisory framework for the use of backtesting* (1996)
