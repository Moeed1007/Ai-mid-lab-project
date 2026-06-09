# AI Network Attack Simulation

## Project Description
This project simulates AI-based cybersecurity attack path analysis using multiple search algorithms and adversarial AI techniques.

The simulation models an attacker navigating a corporate enterprise network from an **Entry Router** to a **Classified Server**, applying seven AI search algorithms to find the path.

Implemented Algorithms (the simulation compares the behavior and performance of these):
- BFS
- DFS
- UCS
- A*
- Hill Climbing
- Minimax
- Alpha-Beta Pruning

The project also includes:
- Interactive graph visualization
- Attack path highlighting in orange
- Dynamic metrics panel (cost, nodes expanded, time)
- Performance comparison table that grows with each algorithm run

---

## Technologies Used

- Google Colab
- NetworkX
- Matplotlib
- Pandas
- ipywidgets

---

## Required Libraries

Install dependencies using:

```
pip install pandas networkx matplotlib ipywidgets jinja2
```

---

## How to Run

1. Open the `.ipynb` notebook in:
   - Google Colab (recommended)
   - VS Code Jupyter
   - Jupyter Notebook

2. Run all cells sequentially (Runtime → Run all).

3. Use the algorithm buttons in Cell 5 to visualize attack paths interactively.

4. To generate the PDF version, run Cell 6 and use File → Print → Save as PDF.

---

## Files Included

- `AI_Network_Attack_Simulation_GUI.ipynb` — Full notebook with GUI and PDF version in separate cells
- `report.tex` — LaTeX source for Overleaf report
- `README.md` — This file
