# APSY 780: Stroop Effect Mini Project

This repository contains the Python simulation, analysis, and visualization of the **Stroop Effect** for a mini-project in APSY 780.

---

## MiniProject_Extension Overview

The Stroop task measures cognitive interference by comparing **reaction times (RTs)** for congruent vs. incongruent trials. 
This project simulates RT data for multiple participants, computes individual and group Stroop effects, and visualizes the results.

**Key steps in the analysis:**
1. Simulate reaction times for multiple participants and trials.
2. Remove practice trials from the dataset.
3. Compute individual Stroop effects:  
   `Stroop Effect = Mean RT (Incongruent) - Mean RT (Congruent)`
4. Compute group average RTs for each condition.
5. Analyze Stroop effect over time using a sliding window.
6. Plot results with mean and standard deviation lines for visual clarity.

---

## Files in this Repository

| File/Folder | Description |
|-------------|-------------|
| `miniproject_extension.py` | Python code for simulation, analysis, and plotting. |
| `stroop_data.csv` | Simulated RT data for all participants. |
| `stroop_graphs/` | Folder containing output graphs: <br>• `stroop_over_time.png` <br>• `participant_effects.png` <br>• `group_avg_rts.png` |
| `README.md` | This project description. |

---

## Output Graphs

### Stroop Effect Over Time
This graph shows the Stroop effect across sliding windows of trials, with the **mean line** and **±1 standard deviation** band.

![Stroop Over Time](stroop_graphs/stroop_over_time.png)

---

### Individual Participant Stroop Effects
Barplot of Stroop effect for each participant.

![Participant Effects](stroop_graphs/participant_effects.png)

---

### Group Average Reaction Times
Barplot showing mean RTs for **congruent** and **incongruent** conditions across all participants.

![Group Average RTs](stroop_graphs/group_avg_rts.png)

---

## How to Run the Code

1. Install required packages:

pip install numpy pandas matplotlib seaborn

2. Run the Python Script

python miniproject_extension.py

3. Save the output graphs in the stroop_graphs/ folder

Notes
-All data is simulated for educational purposes APSY_780 under the guidance of Prof. Malhotra, https://www.cclab.ac/ at SUNY Albany

STUDENT

Austin Mueke APSY 780 Mini-project extension (Stroop Effect)

