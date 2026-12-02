# 01UP: Úvod do pravděpodobnosti 1

Materiály k předmětu **Úvod do pravděpodobnosti 1** (ZS 2026/27) na Katedře matematiky FJFI ČVUT v Praze.

- **Přednášející:** Jan Vybíral
- **Oficiální stránka předmětu:** <https://kmlinux.fjfi.cvut.cz/~vybirja2/UP-2026/index.html>
- **Čas a místo:** čtvrtek 8:00, B-115
- **Cvičení v zastoupení:** Jiří Franc (část cvičení)

Aktuální informace (termíny testů, hodnocení, doporučená literatura) jsou vždy na oficiální stránce předmětu. Tento repozitář je jen pracovní kopie materiálů a doplňky ke cvičením.

## Struktura

```
Lectures/
└── UP1_skripta.pdf                 # poznámky k přednášce (J. Vybíral)
Exercises/
├── Ex01/  Ex01.pdf                 # Opakování, kombinatorika, nezávislé jevy
├── Ex02/  Ex02.pdf                 # Další jednoduché úlohy, podmíněná pravděpodobnost
├── Ex03/  Ex03.pdf                 # Další úlohy a lékařské testy
├── Ex04/  Ex04.pdf                 # Střední hodnota
├── Ex05/  Ex05.pdf                 # Náhodná procházka na Z
│   ├── nahodna_prochazka_FJFI_interaktivni_v2.ipynb
│   ├── 05_cviceni_nahodna_prochazka_reseni.pdf
│   └── 05_cviceni_nahodna_prochazka_reseni.tex   # zdroj řešení (XeLaTeX/tectonic i pdfLaTeX)
└── Ex06/  Ex06.pdf                 # Nerovnosti, střední hodnoty, grafy
```

## Cvičení

| Cvičení | Téma | Zadání | Doplňky |
|---|---|---|---|
| Ex01 | Opakování, kombinatorika, nezávislé jevy | [PDF](Exercises/Ex01/Ex01.pdf) | |
| Ex02 | Další jednoduché úlohy, podmíněná pravděpodobnost | [PDF](Exercises/Ex02/Ex02.pdf) | |
| Ex03 | Další úlohy a lékařské testy | [PDF](Exercises/Ex03/Ex03.pdf) | |
| Ex04 | Střední hodnota | [PDF](Exercises/Ex04/Ex04.pdf) | |
| Ex05 | Náhodná procházka na Z | [PDF](Exercises/Ex05/Ex05.pdf) | [Notebook](Exercises/Ex05/nahodna_prochazka_FJFI_interaktivni_v2.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/francji1/01UP/blob/main/Exercises/Ex05/nahodna_prochazka_FJFI_interaktivni_v2.ipynb), [řešení](Exercises/Ex05/05_cviceni_nahodna_prochazka_reseni.pdf) |
| Ex06 | Nerovnosti, střední hodnoty, grafy | [PDF](Exercises/Ex06/Ex06.pdf) | |

### Ex05: interaktivní notebook

Notebook prochází všech devět úloh 5. cvičení (důkaz, přesná numerická kontrola, Monte Carlo simulace a interaktivní graf) a přidává rozšíření: ruinování hráče, Pólyovu větu v 1D/2D/3D, generující funkce, martingaly a Catalanova čísla.

Nejjednodušší je otevřít ho v Google Colab tlačítkem výše a spustit **Runtime → Run all**. Lokálně stačí:

```bash
pip install numpy matplotlib ipywidgets jupyter
jupyter notebook Exercises/Ex05/nahodna_prochazka_FJFI_interaktivni_v2.ipynb
```

### Ex05: řešení

`05_cviceni_nahodna_prochazka_reseni.pdf` obsahuje řešení úloh 1 až 9. Zdrojový LaTeX je v `05_cviceni_nahodna_prochazka_reseni.tex`. Slouží jako studijní pomůcka; doporučujeme nejdřív úlohy zkusit vyřešit samostatně.

## Autorství

Poznámky k přednášce a zadání cvičení jsou převzaté z oficiální stránky předmětu a jejich autorem je Jan Vybíral. Notebook a řešení k 5. cvičení jsou doplňkové materiály ke cvičení.
