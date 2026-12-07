# Golf Handicap Tracker

**BTE 320 Final Project | Robert Cotter | Fall 2026**

A Python program that loads my last 20 rounds from GHIN, calculates my Handicap Index, and lets me enter a new round to see how my handicap changes.

## How to run

1. Open `golf_tracker.ipynb` in Google Colab.
2. Upload `rounds.csv` using the folder icon on the left.
3. Run the cells top to bottom. Step 2 asks for 18 hole scores separated by spaces, for example:
   `5 5 4 3 6 4 5 3 5 3 5 4 4 5 4 5 5 5`

## Files

- `golf_tracker.ipynb`: the program, with notes explaining each part
- `rounds.csv`: my last 20 rounds from GHIN (date, course, course rating, slope, score, home/away)

## How the handicap is calculated

- Differential for one round = (113 / slope) x (score - course rating)
- Handicap Index = average of the 8 lowest differentials from the last 20 rounds

## Class topics used

- Classes: `Hole`, `Par3Hole`, `Course`, `Round`, `Golfer`
- Inheritance and polymorphism: `Par3Hole` inherits from `Hole` and changes `score_label()`
- Private attribute: `Golfer.__rounds`
- Recursion: `total_strokes()`
- Exceptions: try/except for a missing file and bad score input
- Pandas: `read_csv`, `mean`, `min`, `groupby`
