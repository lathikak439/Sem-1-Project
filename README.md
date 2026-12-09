# GreenCart – Store Restocking System

## About the Project

The aim of our project is to help a grocery store decide which products to restock and in what quantities. Since different products sell at different rates and deliveries happen only once a week, we need to make the best use of the limited restocking capacity.

## How It Works

1. We create a dictionary to store product details such as SKU, price, current quantity, alarm quantity, sales history and depletion rate.
2. We record or simulate daily demand and update the available stock accordingly.
3. If the demand exceeds the available stock, we record the unfulfilled demand separately.
4. At the end of every week, we calculate how quickly each product is selling, how long its remaining stock will last and how many units need to be restocked.
5. We divide the products into different priority classes based on their restocking requirements.
6. Using a greedy algorithm, we restock the products in order of priority until the delivery capacity is reached or all requirements are met.
7. We update the inventory, display a weekly report and start the next cycle.

## Priority Classes

| Class | Days of Stock Remaining |
|---|---|
| A | 0–2 days |
| B | More than 2, up to 4 days |
| C | More than 4, fewer than 7 days |
| D | 7 days or more |
| E | No demand |

## Formulae Used

- Depletion Rate = Units Sold / Opening Stock
- Daily Demand = (Units Sold + Unmet Demand) / 7
- Days Left = Current Stock / Daily Demand
- Needed Units = max(0, Daily Demand × 7 − Current Stock)
- Restocked Units = min(Needed Units, Remaining Capacity)

## Constraints and Edge Cases

- Restocking takes place every 7 days.
- The default delivery capacity is 200 units.
- Stock and demand cannot be negative.
- Sales cannot exceed the available quantity.
- Products with sufficient stock or no demand are not restocked.
- Cases involving zero demand or zero opening stock are handled separately.

## Concepts Used

Dictionaries, lists, loops, functions, conditional statements, searching, sorting and greedy algorithm

## How to Run

Open the `.ipynb` file in Jupyter Notebook and run all the cells. The menu allows the user to view inventory, record or simulate demand and access weekly reports.
