# Tutorial: Using the Python CLI

This tutorial shows how to calculate the UGI using the command-line Python script.

## Step 1: Open your terminal

Navigate to the project folder:

cd urbanicity-gradient-index-UGI

## Step 2: Run the script (English version)

python python/UGI_user_EN.py

Or in Portuguese:

python python/UGI_user_PT.py

## Step 3: Enter basic information

The script will prompt you:

Enter locality information
------------------------------------------
Locality name: Springfield
Population size: 15000
Population density (people/km²): 350
Distance to nearest urban center (km): 8

## Step 4: Assess infrastructure

For each of the 37 infrastructure items, enter:

- 1 or yes if present
- 0 or no if absent
- Press Enter for "no"

Example:

Economic Infrastructure
------------------------------------------
Factory (Industrial facilities present): 1
Supermarket (Large retail stores): 0
Public Market (Municipal/public markets): 1
...

## Step 5: View results

The script will display:

Final UGI Score: 52.34/100
Classification: Urban

And a detailed breakdown of each component.

## Step 6: Save results (optional)

At the end, the script will ask:

Save results to file? (y/n):

If you type y, a JSON file with the results will be saved.

[⬅️ Back to Home](Home)