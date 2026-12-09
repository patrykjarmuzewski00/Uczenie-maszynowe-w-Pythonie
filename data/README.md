# Dane

Źródło: Kaggle – [Home Credit Default Risk](https://www.kaggle.com/competitions/home-credit-default-risk/data).
Pliki nie są w repozytorium (rozmiar ~740 MB i regulamin konkursu Kaggle).

## Jak pobrać

1. Zaloguj się na Kaggle, wejdź na stronę konkursu i zaakceptuj regulamin („Late Submission” → „I Understand and Accept”).
2. Pobierz do tego folderu (`data/`) trzy pliki i rozpakuj je:
   - `application_train.csv` – 307 511 wniosków kredytowych, 122 kolumny, zawiera `TARGET`
   - `bureau.csv` – 1,7 mln kredytów klientów w innych instytucjach (Biuro Kredytowe)
   - `previous_application.csv` – 1,7 mln poprzednich wniosków w Home Credit

Alternatywnie przez Kaggle API:

```bash
kaggle competitions download -c home-credit-default-risk -f application_train.csv -p data
kaggle competitions download -c home-credit-default-risk -f bureau.csv -p data
kaggle competitions download -c home-credit-default-risk -f previous_application.csv -p data
cd data && unzip -o "*.zip"
```

Docelowa struktura:

```
data/
├── application_train.csv
├── bureau.csv
└── previous_application.csv
```
