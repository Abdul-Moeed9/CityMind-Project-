# CityMind - AI Urban Intelligence System

CityMind is an AI-based smart city simulation built in Python. It combines multiple search, optimization, and machine learning techniques to plan a city layout, build an efficient road network, place emergency resources, route ambulances during disruptions, and predict crime-risk zones.

## Features

- Constraint-based city layout planning using CSP, forward checking, AC-3, MRV, and min-conflicts fallback
- Road network optimization using Kruskal's algorithm
- Ambulance placement using a genetic algorithm and shortest-path response evaluation
- Emergency routing with A* search and dynamic road-block/flood handling
- Crime-risk prediction and police deployment using K-Means clustering and a decision-tree model
- Interactive Pygame UI for visualizing the grid, roads, emergency routing, risk heatmaps, and simulation events

## Project Structure

- `main.py` - console simulation entry point
- `ui.py` - interactive Pygame visualization
- `challenge1.py` - city layout CSP
- `challenge2.py` - road network optimization
- `challenge3.py` - ambulance placement
- `challenge4.py` - emergency routing
- `challenge5.py` - crime-risk prediction and police deployment
- `design_doc.docx` - design documentation
- `report.docx` - final project report

## Requirements

- Python 3.10+
- Pygame

Install dependencies:

```bash
pip install pygame
```

Run the console simulation:

```bash
python main.py
```

Run the interactive UI:

```bash
python ui.py
```

## Suggested GitHub Description

AI smart city simulation using CSP, Kruskal's algorithm, genetic algorithms, A* routing, K-Means, and decision trees for urban planning, emergency response, and crime-risk prediction.
