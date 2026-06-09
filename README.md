# Smart CPU Scheduler Predictor

A Machine Learning-based CPU Scheduling Simulator that predicts the most suitable scheduling algorithm for a given set of processes and executes it automatically.

## Features
- Predicts the best scheduling algorithm using a Random Forest Classifier
- Supports:
  - FCFS (First Come First Serve)
  - SJF (Shortest Job First)
  - Round Robin (RR)
- Calculates:
  - Completion Time (CT)
  - Turnaround Time (TAT)
  - Waiting Time (WT)
- Generates Gantt Chart visualizations
- Automatic feature extraction from process data

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- Google Colab

## How It Works
1. Input process details (Arrival Time, Burst Time).
2. Extract scheduling-related features.
3. Predict the most suitable scheduling algorithm.
4. Execute the selected algorithm.
5. Display scheduling metrics and Gantt Chart.

## Run the Project

Install dependencies:

```bash
pip install pandas numpy matplotlib scikit-learn
