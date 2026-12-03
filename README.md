# Strażnik Płatności – wykrywanie oszustw w transakcjach kartowych

> „Zatrzymać oszustwo, nie zatrzymując klienta.”

Demo panelu analityka antyfraudowego. Model ocenia ryzyko oszustwa w każdej transakcji, proponuje decyzję
(przepuść / dodatkowa weryfikacja / blokada), wyjaśnia ją i pokazuje, ile kosztuje wybrany kompromis.

Ekrany: Progi i koszty, Porównanie metod, Transakcje, Sprawdź transakcję. Jak z nich korzystać:
[docs/tutorial.md](docs/tutorial.md). Wyniki modeli: [results/summary.md](results/summary.md).

## Uruchomienie

Wytrenowane modele są w repozytorium (`artifacts/`), więc aplikacja działa od razu, bez pobierania danych.

**Lokalnie** (Python 3.12 i [uv](https://docs.astral.sh/uv/)):

```bash
uv sync
uv run python -m streamlit run app.py
```

Windows ze Smart App Control: ustaw `UV_PYTHON_PREFERENCE=only-system`, żeby uv użył Pythona z python.org
zamiast pobierać własny (system blokuje jego niepodpisane pliki).

**Docker:** `docker compose up --build`, aplikacja działa pod adresem http://localhost:8501.

**Uczenie od nowa** (np. po zmianie cech): pobierz z Kaggle zbiór
[Credit Card Transactions Fraud Detection Dataset](https://www.kaggle.com/datasets/kartik2112/fraud-detection)
(wymaga konta), wrzuć pliki `fraudTrain.csv` i `fraudTest.csv` do folderu `data/` i uruchom
`uv run python train.py` (ok. 1 minuty). `uv run python report.py` odświeża potem `results/`. W Dockerze wystarczy
usunąć folder `artifacts/` – przy następnym starcie modele nauczą się same.

## Jak to działa

- **Dane:** syntetyczne transakcje z USA (generator Sparkov). Uczenie na danych z 01.2019–06.2020, test
  na późniejszych (06–12.2020). Kwoty przeliczone na zł kursem NBP (1 USD = 3,9247 zł).
- **Cechy:** kwota, godzina, kategoria sklepu i historia karty (kwota względem średniej, wydatki w 24 h,
  czas od poprzedniej transakcji). Bez imienia, adresu i zawodu; płeć i wiek tylko w wariancie porównawczym
  w raporcie.
- **Metody:** trzy proste reguły (punkt odniesienia), regresja logistyczna i XGBoost, który działa w aplikacji.
  Decyzje wyjaśniają wartości SHAP z XGBoost.
- **Koszty** (nasze założenia, `src/config.py`): przepuszczone oszustwo kosztuje tyle, ile jego kwota,
  weryfikacja 5 zł i zatrzymuje 90% oszustw, zablokowana uczciwa transakcja 100 zł.

## Struktura

```
app.py        nawigacja i progi wspólne dla ekranów
assets/       logo w panelu bocznym
views/        cztery ekrany aplikacji
train.py      uczenie modeli (artifacts/)
report.py     tabele i wykresy wyników (results/)
src/          konfiguracja, cechy, reguły, ocena metod i kosztów, pomocnicze funkcje aplikacji
docs/         tutorial ze zrzutami ekranu
packages.txt  biblioteka systemowa dla XGBoost w Streamlit Community Cloud
```
