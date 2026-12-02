# Reproducibility Guide

## Environment
The assessment was conducted on Ubuntu Linux using Python 3 and the supplied CCSE-102 offline simulator.

## Setup
1. Extract the assessment package.
2. Open a terminal in the project directory.
3. Check Python: `python3 --version`
4. Initialise the simulator: `python3 azlocal.py init`
5. Review available commands: `python3 azlocal.py --help`

## Lab Execution
Follow the four laboratory guides in the `guides/` directory sequentially.

## Evidence
Assessment outputs are stored in `evidence/`, organised by lab.
The completed risk register is `evidence/risk_register.csv`.
Screenshots are stored in `screenshots/`.
The final assessment report is stored in `report/`.

## Limitations
The simulator is offline and does not provision actual Azure resources.
The local Linux HTTP health service is a real process running on the assessment machine, not an Azure-hosted service.

The simulator's `workspace/` directory contains runtime state and is intentionally excluded from Git.
