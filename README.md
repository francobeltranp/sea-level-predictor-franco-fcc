# Sea Level Predictor

This project analyzes global average sea level change since 1880 and predicts sea level rise through 2050.

## Features

- Scatter plot of historical sea level data from 1880-2013
- Line of best fit using all historical data (1880-2013) projected to 2050
- Line of best fit using recent data (2000-2013) projected to 2050
- Comparison of different prediction models

## Data Source

Global Average Absolute Sea Level Change, 1880-2014 from the US Environmental Protection Agency using data from CSIRO, 2015; NOAA, 2015.

## Usage

Run the main script to generate the sea level plot:

```bash
python3 main.py
```

This will:
1. Generate a scatter plot with two lines of best fit
2. Save the plot as `sea_level_plot.png`
3. Run unit tests to verify the implementation

## Files

- `sea_level_predictor.py` - Main implementation
- `main.py` - Test runner
- `test_module.py` - Unit tests
- `epa-sea-level.csv` - Historical sea level data

## Requirements

- Python 3.x
- pandas
- matplotlib
- scipy
- numpy
