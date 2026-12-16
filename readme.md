# Engeto-pa-5-projekt

Pátý projekt v Kurzu Datový analytik v programu Python od Engeta.

## Popis projektu

Cílem projektu je vytvoření interaktivního dashboardu v Power BI, který vizualizuje vývoj světové populace, HDP na obyvatele a míry nezaměstnanosti ve vybraných zemích v období let 1950 až 2025.

Projekt využívá veřejně dostupné datové sady ze serveru Kaggle.

## Zdroje dat

Pro analýzu byly použity tři datové sady ve formátu CSV:

```
https://www.kaggle.com/datasets/lucalullo/global-employment-unemployment-rates-1991-2025
```
```
https://www.kaggle.com/datasets/fredericksalazar/global-gdp-pib-per-capita-dataset-1960-present
```
```
https://www.kaggle.com/datasets/lucalullo/global-population-by-country-1950-2024
```

## Načtení a úprava dat

Data byla importována do Power BI prostřednictvím funkce Získat data → Text/CSV.

Následně byla zpracována v prostředí Power Query, kde byly provedeny potřebné transformace a úpravy datových typů.

## Vytvoření datového modelu

Pro propojení jednotlivých datových sad byla vytvořena samostatná dimenzní tabulka Country.

Tabulka obsahuje:

- Kódy zemí (CountryCode).
- Anglické názvy zemí.

Jednotlivé tabulky byly propojeny prostřednictvím odpovídajících kódů zemí (CountryCode nebo IsoCode).

Chybějící názvy zemí byly doplněny pomocí podmíněného výrazu v Power Query. Následně byly odstraněny duplicitní záznamy, aby každý kód země představoval jedinečnou hodnotu.

## Vytovření vizualizací

Dashboard obsahuje čtyři stránky.

### 1. Vývoj světové populace (1950–2024)

Spojnicový graf znázorňuje vývoj počtu obyvatel ve vybraných zemích v období let 1950 až 2024.

Pro interaktivní analýzu byly přidány průřezy umožňující:

- Výběr konkrétní země.
- Výběr sledovaného období.

### 2. TOP 10 zemí podle HDP na obyvatele (2023)

Skupinový pruhový graf zobrazuje deset zemí s nejvyšším HDP na obyvatele v roce 2023.

Data byla filtrována podle:

- Roku 2023.
- Deseti nejvyšších hodnot HDP na obyvatele.

Součástí stránky je také interaktivní mapa vytvořená pomocí Azure Maps, která zobrazuje geografické umístění jednotlivých zemí.

### 3. Míra nezaměstnanosti (2025)

Stránka porovnává míru nezaměstnanosti v jednotlivých zemích v roce 2025.

Obsahuje dva pruhové grafy:

- TOP 10 zemí s nejnižší mírou nezaměstnanosti.
- TOP 10 zemí s nejvyšší mírou nezaměstnanosti.

Oba grafy byly filtrovány podle roku 2025 a příslušných hodnot míry nezaměstnanosti.

### 4. Dashboard – souhrnný přehled

Úvodní stránka obsahuje tři karty s hlavními ukazateli:

- Celkový počet obyvatel v roce 2024.
- Průměrné HDP na obyvatele v roce 2023.
- Míra nezaměstnanosti v roce 2025 (%).

Pro výpočet průměrného HDP na obyvatele byla vytvořena míra v jazyce DAX:

Průměrné HDP = AVERAGE(GlobalGDPPerCapita[gdp_per_capita])

Míra vypočítává aritmetický průměr hodnot HDP na obyvatele v aktuálním kontextu filtrování.

### Interaktivita a navigace

Pro snadnější orientaci v dashboardu byly vytvořeny navigační prvky:

- Tlačítka umožňující přechod mezi jednotlivými stránkami.
- Navigační šipky ZPĚT a VPŘED.
- Interaktivní průřezy pro filtrování dat.
- Interaktivní mapa Azure Maps.

Tyto prvky umožňují uživateli přehledně procházet jednotlivé vizualizace a analyzovat data podle vlastního výběru.

## Použité technologie

- Microsoft Power BI Desktop – tvorba datového modelu a vizualizací.
- Power Query – čištění a transformace dat.
- DAX – tvorba výpočtových měr.
- CSV – vstupní datové soubory.
- Azure Maps – geografická vizualizace dat.

## Ukázka projektu

![alt text](Dashboard.png)


