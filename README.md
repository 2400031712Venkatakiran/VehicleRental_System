# Vehicle Rental System

A Python command-line exercise for modelling a small vehicle rental workflow.

## Features represented in the code

- Define a base vehicle class and car/bike variants.
- Register vehicles in a rental manager.
- Create and return rental records.
- Calculate rent from the vehicle's daily rate and rental duration.

## Technologies

- Python 3
- Object-oriented programming
- Inheritance and composition
- In-memory dictionaries

## Project structure

```text
.
├── main.py
└── README.md
```

## Run

```bash
python main.py
```

## Current limitations

The application is an early command-line exercise. The rental listing method and input validation need further review, and records are not persisted.

## Possible improvements

- Fix and test rental-listing behaviour.
- Validate rental duration and vehicle availability.
- Add pricing configuration and persistent storage.
- Add unit tests for rent calculations and return operations.

## Learning outcomes

Inheritance, composition, dictionary-based lookup, and modelling a rental lifecycle.