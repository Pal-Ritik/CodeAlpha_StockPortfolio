# CodeAlpha_StockPortfolio
# Hardcoded stock prices
stock_prices = {
    "AAPL": 180,
    "TSLA": 250,
    "GOOGL": 140,
    "MSFT": 320,
    "AMZN": 150
}

total_investment = 0

print("===== STOCK PORTFOLIO TRACKER =====")
print("Available Stocks:")
for stock, price in stock_prices.items():
    print(f"{stock} : ${price}")

# Number of different stocks
n = int(input("\nHow many different stocks do you want to enter? "))

# Open file to save results
file = open("portfolio.txt", "w")
file.write("Stock Portfolio Summary\n")
file.write("-----------------------\n")

for i in range(n):
    stock_name = input("\nEnter Stock Name: ").upper()

    if stock_name in stock_prices:
        quantity = int(input("Enter Quantity: "))

        investment = stock_prices[stock_name] * quantity
        total_investment += investment

        print(f"Investment in {stock_name}: ${investment}")

        file.write(f"{stock_name} - Quantity: {quantity}, Investment: ${investment}\n")

    else:
        print("Stock not found!")

file.write(f"\nTotal Investment: ${total_investment}")
file.close()

print("\n==============================")
print(f"Total Investment Value: ${total_investment}")
print("Portfolio saved in 'portfolio.txt'")
