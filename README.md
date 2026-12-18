# How Does Weather Change Bike-Share Demand?

**Bluebikes Boston, January to September 2025: weather-aware demand, forecasting and rebalancing**

BA775 Business Analytics Toolbox, Boston University · Section A06 · Fall 2025

> **In one sentence.** Nine months of Boston Bluebikes trips, joined with daily weather in a relational data model, show when and where the city rides and how heat and rain reshape demand. The results are published as two interactive Tableau dashboards and two data stories aimed at the people who move bikes between stations.

[**Article on the portfolio**](https://claude.ai/artifact/FpMH9DyEhjjWvwe9kiX2Rh#p-bikes) · [Notebook in Colab](https://colab.research.google.com/drive/1Fpzkx0RnaJVrT5pT-3B1S6dmDLnZoYGI?usp=sharing)

---

## Contents

1. [Questions](#1-questions)
2. [Dashboards and data stories](#2-dashboards-and-data-stories)
3. [Data](#3-data)
4. [Methods](#4-methods)
5. [Data model](#5-data-model)
6. [How to reproduce](#6-how-to-reproduce)
7. [Limitations](#7-limitations)
8. [Team](#8-team)

---

## 1. Questions

1. How does ridership vary by hour, weekday and station?
2. How strongly do temperature and rain shift demand?
3. Which stations run empty or full, and when should rebalancing trucks act?

## 2. Dashboards and data stories

| View | What it shows | Link |
|---|---|---|
| Dashboard 1: How the city rides | Ridership by time, day and station | [Open in Tableau Public](https://public.tableau.com/views/BA775-TeamA06-Dashboard/Dashboard-HowtheCityRides) |
| Dashboard 2: When weather rules the ride | Demand under different temperature and rain conditions | [Open in Tableau Public](https://public.tableau.com/views/BA775-TeamA06-Dashboard/Dashboard-WhenWeatherRulestheRide) |
| Story 1: How the city rides | Guided walk-through of riding patterns | [Open in Tableau Public](https://public.tableau.com/views/BA775-TeamA06-Dashboard/HowtheCityRidesStory) |
| Story 2: When weather rules the ride | Guided walk-through of weather effects | [Open in Tableau Public](https://public.tableau.com/views/BA775-TeamA06-Dashboard/WhenWeatherRulestheRide) |

**Dashboard 1: How the city rides**

<img width="994" alt="Tableau dashboard: how the city rides" src="https://github.com/user-attachments/assets/37c97416-de75-4c56-aef1-d884fe2ff6fe" />

**Dashboard 2: When weather rules the ride**

<img width="994" alt="Tableau dashboard: when weather rules the ride" src="https://github.com/user-attachments/assets/09d174d7-d9d6-4824-ae35-357a26d5755e" />

**Story 1: How the city rides**

<img width="994" alt="Tableau story: how the city rides" src="https://github.com/user-attachments/assets/13d4a0d5-0297-48d6-9ae8-ac2a53e1ff5d" />

**Story 2: When weather rules the ride**

<img width="994" alt="Tableau story: when weather rules the ride" src="https://github.com/user-attachments/assets/c2f2aa2f-a191-40b9-8354-3d95b42f9182" />

## 3. Data

| Dataset | Content | Source |
|---|---|---|
| Bluebikes trip histories, January to September 2025 | Every trip: start and end station, times, rider type | [Bluebikes System Data](https://bluebikes.com/system-data) |
| Daily weather, Boston | Temperature and precipitation by day | Public weather records for Boston |

## 4. Methods

- **Data model.** Trips, stations and daily weather in a relational schema, joined on date and station (diagram below).
- **Analysis.** SQL and Python for cleaning, aggregation and feature building; demand forecasting with weather as an input.
- **Communication.** Two dashboards and two Tableau stories written for an operations audience.

## 5. Data model

<img width="796" alt="Entity-relationship diagram of trips, stations and weather" src="https://github.com/user-attachments/assets/1ec97e65-cbd7-41a7-9c3c-3563b66f18a6" />

## 6. How to reproduce

The analysis notebook is `A06-Bluebikes-Weather-Forecasting.ipynb`. GitHub cannot display some of its interactive objects, so open it in [Google Colab](https://colab.research.google.com/drive/1Fpzkx0RnaJVrT5pT-3B1S6dmDLnZoYGI?usp=sharing) and run all cells from top to bottom.

## 7. Limitations

- Weather is daily, so it cannot capture a short afternoon shower.
- The period covers January to September only, without the late-autumn season.

## 8. Team

Section A06: Emily Su, Vishesh Goyal, Grace Kung, Mokhinur Talibzhanova, Anton Falk.

Contact: [mokhinur@bu.edu](mailto:mokhinur@bu.edu) · [Portfolio](https://claude.ai/artifact/FpMH9DyEhjjWvwe9kiX2Rh)
