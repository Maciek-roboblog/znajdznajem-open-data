# Rynek wynajmu w Krakowie — raport kwiecień 2026

<!--
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Dataset",
  "name": "Rynek wynajmu w Krakowie — raport kwiecień 2026",
  "description": "Miesięczny agregat aktywnych ofert wynajmu w Krakowie (kwiecień 2026). 6 014 aktywnych ofert · mediana 2 500 zł miesięcznie. Źródło: agregat z 10 polskich portali ogłoszeniowych (OLX, Otodom, Gratka, Morizon i 6 innych). Aktualizacja: tygodniowa. License: CC BY 4.0.",
  "url": "https://github.com/Maciek-roboblog/znajdznajem-open-data/blob/main/reports/2026-04/krakow.md",
  "sameAs": "https://znajdznajem.pl/krakow/raport",
  "temporalCoverage": "2026-04",
  "spatialCoverage": {
    "@type": "Place",
    "name": "Kraków",
    "containedInPlace": {
      "@type": "Country",
      "name": "Poland"
    }
  },
  "creator": {
    "@type": "Organization",
    "name": "ZnajdzNajem",
    "url": "https://znajdznajem.pl",
    "contactPoint": {
      "@type": "ContactPoint",
      "email": "admin@znajdznajem.pl",
      "contactType": "Press"
    }
  },
  "license": "https://creativecommons.org/licenses/by/4.0/",
  "isAccessibleForFree": true,
  "keywords": [
    "rynek najmu",
    "wynajem mieszkań",
    "ceny najmu Kraków",
    "open data",
    "Polska",
    "Kraków"
  ],
  "variableMeasured": [
    {
      "@type": "PropertyValue",
      "name": "active_offers",
      "description": "Liczba aktywnych ofert (60-day window)"
    },
    {
      "@type": "PropertyValue",
      "name": "median_price",
      "description": "Mediana ceny miesięcznej (zł)"
    },
    {
      "@type": "PropertyValue",
      "name": "avg_price_per_m2",
      "description": "Średnia cena za metr kwadratowy (zł)"
    },
    {
      "@type": "PropertyValue",
      "name": "top_price_range",
      "description": "Najczęstsze widełki cenowe"
    },
    {
      "@type": "PropertyValue",
      "name": "cheapest_district",
      "description": "Dzielnica z najniższą medianą"
    },
    {
      "@type": "PropertyValue",
      "name": "most_expensive_district",
      "description": "Dzielnica z najwyższą medianą"
    }
  ],
  "distribution": [
    {
      "@type": "DataDownload",
      "encodingFormat": "text/csv",
      "contentUrl": "https://raw.githubusercontent.com/Maciek-roboblog/znajdznajem-open-data/main/data/latest/city-stats.csv"
    },
    {
      "@type": "DataDownload",
      "encodingFormat": "application/json",
      "contentUrl": "https://raw.githubusercontent.com/Maciek-roboblog/znajdznajem-open-data/main/data/latest/krakow.json"
    }
  ]
}
</script>
-->

![Rynek wynajmu w Krakowie — kwiecień 2026](krakow-og.png)

> **Open data z 10 portali rental** · ZnajdzNajem · CC BY 4.0 · wolno cytować z podaniem źródła

## Headlines (tweetable)

- **6 014** aktywnych ofert wynajmu w Krakowie w kwietniu 2026
- Mediana: **2 500 zł/mies.** · cena za m²: **68 zł**
- Najwięcej ofert w widełkach **2 500-2 999 zł**
- Najtańsza dzielnica: **Nowa Huta** · najdroższa: **Stare Miasto**

## Streszczenie

Krakowski rynek wynajmu w kwietniu 2026 roku charakteryzuje się znaczną podażą, z 6014 aktywnymi ofertami i blisko 1800 nowymi w ostatnim tygodniu. Mediana ceny wynosi 2500 zł, co przy cenie 68 zł/m² wskazuje, że najczęściej poszukiwane są mieszkania w przedziale 2500-2999 zł. Widoczna jest duża dysproporcja cenowa między dzielnicami, gdzie Nowa Huta pozostaje najtańsza, a Stare Miasto najdroższe, co pozwala na dopasowanie oferty do różnych budżetów.

Dane są agregatem publicznych ogłoszeń z OLX, Otodom, Gratka, Morizon i 6 innych portali. Wszystkie liczby są dostępne jako open data w repozytorium GitHub (patrz sekcja [Dane źródłowe](#dane-źródłowe)).

## Szczegółowe statystyki

| Wskaźnik | Wartość |
|---|---|
| Aktywne oferty | 6 014 |
| Mediana ceny miesięcznej | 2 500 zł |
| Średnia cena za m² | 68 zł |
| Najczęstsze widełki cenowe | 2 500-2 999 zł |
| Najtańsza dzielnica | Nowa Huta |
| Najdroższa dzielnica | Stare Miasto |
| Nowych ofert wczoraj | 13 |

## Co to znaczy dla najemców

Przy medianie 2 500 zł miesięcznie w Krakowie, najemca z budżetem 2 500-2 999 zł ma dziś do dyspozycji największą pulę ofert. Jeśli Twój budżet jest powyżej mediany, liczba dostępnych mieszkań maleje, ale konkurencja o nie również jest niższa. Warto śledzić alerty — dobre oferty w górnej połowie rozkładu znikają w ciągu 24-72h od publikacji.

Pełną mapę cen z per-dzielnicowym rozbiciem można obejrzeć tutaj:  
→ https://znajdznajem.pl/krakow/mapa-cen

## Co to znaczy dla wynajmujących

Jeśli wynajmujesz mieszkanie w Krakowie, porównaj swoją cenę z medianą (2 500 zł) oraz z medianą per m² (68 zł). Ogłoszenia wycenione o >15% powyżej mediany wymagają średnio 3-4x dłuższego czasu na znalezienie najemcy (na podstawie danych o czasie życia ogłoszeń).

## Metodologia

- **Źródła danych**: 10 publicznych portali ogłoszeniowych (patrz [sources.js](https://github.com/Maciek-roboblog/znajdznajem-open-data/blob/main/methodology.md))
- **Aktywna oferta**: widoczna przez scraper w ostatnich 60 dniach, nie oznaczona jako usunięta, nie zduplikowana (pHash + adres+cena+metraż)
- **Cadence**: snapshot tygodniowy (poniedziałek 06:00 Europe/Warsaw)
- **Dedup**: perceptual image hash ≤6 + normalized adres

Pełna metodologia: <https://github.com/Maciek-roboblog/znajdznajem-open-data/blob/main/methodology.md>

## Dane źródłowe

- **CSV**: `data/weekly/2026-W04/krakow.csv` w repo
- **JSON**: `data/weekly/2026-W04/krakow.json`
- **Live dashboard**: https://znajdznajem.pl/krakow/raport
- **Darmowy alert o nowych ofertach**: https://znajdznajem.pl/krakow/nowe-oferty

## Kontakt prasowy

- **Email**: admin@znajdznajem.pl
- **Custom data cuts**: dostępne dla dziennikarzy i badaczy (patrz [PRESS.md](https://github.com/Maciek-roboblog/znajdznajem-open-data/blob/main/PRESS.md))

## Licencja

CC BY 4.0 — wolno cytować, forkować, remixować pod warunkiem uznania autorstwa. Atrybucja: „Źródło: znajdznajem.pl, CC BY 4.0”. Licencja: [LICENSE-DATA](../../LICENSE-DATA).

---

*Raport wygenerowany automatycznie 2026-04-24T05:52:23 przez pipeline Jenkins `znajdznajem/marketing-weekly`.*
