# Kto nie spłaci kredytu? Scoring ryzyka kredytowego klientów detalicznych

Projekt końcowy z przedmiotu **Uczenie maszynowe w Pythonie** (Politechnika Gdańska, 2026).
Autor: **Patryk Jarmużewski**

Model ocenia, czy wnioskodawca będzie miał problemy ze spłatą kredytu. Dane pochodzą z wniosku kredytowego i z historii klienta w Biurze Kredytowym.
Bank może dzięki temu ograniczyć straty na niespłaconych kredytach bez odrzucania zbyt wielu dobrych klientów.

## Wyniki

| Model | ROC-AUC (5-fold CV) | PR-AUC (CV) |
|---|---|---|
| Baseline (Dummy) | 0,500 ± 0,000 | 0,081 ± 0,000 |
| Regresja logistyczna | 0,752 ± 0,002 | 0,231 ± 0,006 |
| Drzewo decyzyjne | 0,725 ± 0,002 | 0,196 ± 0,004 |
| Random Forest | 0,748 ± 0,002 | 0,228 ± 0,008 |
| XGBoost | 0,768 ± 0,002 | 0,255 ± 0,006 |
| LightGBM | 0,767 ± 0,003 | 0,255 ± 0,007 |
| **LightGBM strojony** | **0,771 ± 0,002** | **0,258 ± 0,007** |

**Zbiór testowy (LightGBM strojony):**
- ROC-AUC **0,776** (Gini 0,55), PR-AUC 0,272.
- Próg wybrany pod koszt błędów (FN = 5 × FP) odrzuca 12,9% wniosków i wyłapuje 41,7% niespłacających.
- Łączny koszt błędów spada o **18%** w porównaniu z sytuacją, w której kredyt dostaje każdy.

Najważniejsze cechy:
- zewnętrzne oceny scoringowe (`EXT_MEAN`, `EXT_SOURCE_*`),
- `CREDIT_TERM` (rata / kwota kredytu),
- `GOODS_CREDIT_RATIO`, staż pracy,
- zadłużenie w BIK (`BUR_DEBT_CREDIT_RATIO`).

## Zawartość repozytorium

```
├── scoring_kredytowy.ipynb   # cały projekt: EDA → cechy → modele → CV → strojenie → test → interpretacja
├── raport.pdf                # raport z projektu
├── requirements.txt          # wersje bibliotek
├── data/README.md            # skąd i jak pobrać dane
├── figures/                  # wykresy generowane przez notebook
└── results/                  # tabele wyników generowane przez notebook
```

## Dane

Kaggle, [Home Credit Default Risk](https://www.kaggle.com/competitions/home-credit-default-risk/data). Projekt używa dwóch plików:
- `application_train.csv` – 307 511 wniosków,
- `bureau.csv` – 1,7 mln rekordów z Biura Kredytowego.

Plików nie ma w repo, bo są za duże i obejmuje je regulamin konkursu. Instrukcja pobrania jest w [`data/README.md`](data/README.md).

## Jak uruchomić

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
# pobierz dane do folderu data/ (patrz data/README.md)
jupyter notebook scoring_kredytowy.ipynb
```

Notebook uruchamia się od góry do dołu bez zmian. Na laptopie trwa to ok. 40–60 min, z czego większość to walidacja krzyżowa i strojenie.
Wszystkie losowania mają ustalone ziarno (`SEED = 42`), więc wyniki da się powtórzyć.
