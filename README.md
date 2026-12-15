# Projet 3 : Macroéconomie du Sénégal (séries multivariées)

Module *Time Series and Forecasting* (M. Djibril Ndior DIOUF), M2 DSIA, ISI, 2026-2027.
Groupe : Alpha Oumar DIALLO, Serigne Saliou MBACKE, Mariama KOULIBALY.

**Question.** Les chocs extérieurs (prix du pétrole, prix alimentaires mondiaux, taux de change FCFA/USD) améliorent-ils la prévision de l'inflation au Sénégal par rapport à des modèles univariés (ARIMA, modèles de fondation Chronos) ?

## Contenu

| Fichier | Description |
|---|---|
| `Projet3_Macro_Senegal_VAR_TSFM.ipynb` | Notebook complet et exécuté : VAR, Granger, réponses impulsionnelles, Johansen/VECM, ARIMA, Chronos-Bolt et Chronos-2, validation en origine glissante, tests de Diebold-Mariano, robustesse |
| `Rapport_Projet3_Macro_Senegal.pdf` / `.docx` | Rapport (version Word) |
| `LaTeX/` | Rapport en LaTeX : source `.tex`, PDF compilé et archive avec les figures |
| `data/` | Données utilisées (IHPC FAOSTAT, Brent, indice alimentaire et EUR/USD via FRED), date de fin figée à juin 2026 |
| `requirements_freeze.txt` | Versions exactes des bibliothèques |

## Reproduire les résultats

```bash
pip install -r requirements_freeze.txt
jupyter lab Projet3_Macro_Senegal_VAR_TSFM.ipynb
```

Puis « Restart Kernel and Run All Cells ». Le notebook lit les CSV de `data/` (aucun accès réseau nécessaire pour les données) ; seuls les modèles Chronos sont téléchargés depuis Hugging Face à la première exécution. Tout tourne sur CPU.
