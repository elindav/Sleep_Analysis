# Sleep-EDF Data Dictionary

## 1. recording_sleep_summary.csv

Each row represents one sleep recording.

Contains:
- Recording ID
- Wake duration
- N1 duration
- N2 duration
- N3 duration
- N4 duration
- REM duration
- Total sleep-stage duration
- REM percentage

All durations are measured in minutes.

## 2. sleep_stage_intervals.csv

Each row represents one sleep-stage annotation interval.

Contains:
- Recording ID
- Onset time in seconds
- Duration in seconds
- Original sleep-stage label
- Standardized sleep-stage label

## Data source

Sleep-EDF Expanded, Sleep-Cassette subset.

PhysioNet: https://physionet.org/content/sleep-edfx/1.0.0/

DOI: 10.13026/C2X676

The data were processed from the original Hypnogram EDF files.
