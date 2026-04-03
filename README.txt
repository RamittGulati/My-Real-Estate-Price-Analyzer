# Real Estate Valuation Prediction

## Project Overview
This project aims to predict the house price per unit area (Ping) using various features related to house transactions in Taiwan. The dataset includes continuous and integer features that can be used to develop machine learning models for predicting real estate prices based on factors like house age, proximity to MRT stations, and more.

## Dataset Description
The dataset consists of the following variables:

| Variable Name                             | Role      | Type       | Description                                                                  | Units                            | Missing Values |
|-------------------------------------------|-----------|------------|------------------------------------------------------------------------------|----------------------------------|----------------|
| `No`                                      | ID        | Integer    | Record identifier                                                            | N/A                              | No             |
| `X1 transaction date`                     | Feature   | Continuous | Transaction date (e.g., 2013.250 represents March 2013)                       | N/A                              | No             |
| `X2 house age`                            | Feature   | Continuous | Age of the house                                                             | Year                             | No             |
| `X3 distance to the nearest MRT station`  | Feature   | Continuous | Distance to the nearest MRT station                                           | Meter                            | No             |
| `X4 number of convenience stores`         | Feature   | Integer    | Number of convenience stores within walking distance                         | Integer                          | No             |
| `X5 latitude`                             | Feature   | Continuous | Geographic coordinate - latitude                                              | Degree                           | No             |
| `X6 longitude`                            | Feature   | Continuous | Geographic coordinate - longitude                                             | Degree                           | No             |
| `Y house price of unit area`              | Target    | Continuous | House price per unit area (1 Ping = 3.3 square meters)                        | 10,000 New Taiwan Dollar / Ping  | No             |

### Target Variable:
- **`Y house price of unit area`**: The price per unit area in 10,000 New Taiwan Dollar/Ping. Ping is a local unit where 1 Ping = 3.3 square meters.

## Usage Instructions
### 1. Required Libraries
This project uses Flask , Numpy, Panda, sklearn
