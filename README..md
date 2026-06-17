import datatime  

stock_prices = {
    "AAPL": 180,
    "TSLA": 250,
    "GOOGL": 140,
    "AMZN": 135,
    "MSFT": 320,
    "NFLX": 450,
    "META": 300
}

portfolio = {}

print("=" * 60)
print("STOCK PORTFOLIO TRACKER")
print("=" * 60)

while True:

    print("\nAvailable Stocks:")
    for stock, price in stock_prices.items():
        print(f"{stock} : ${price}")

    stock_name = input("\nEnter Stock Name: ").upper()

    if stock_name not in stock_prices:
        print("Stock not found in price list.")
        continue

    try:
        quantity = int(input("Enter Quantity: "))

        if quantity <= 0:
            print("Quantity must be greater than 0.")
            continue

    except ValueError:
        print("Please enter a valid number.")
        continue

    if stock_name in portfolio:
        portfolio[stock_name] += quantity
    else:
        portfolio[stock_name] = quantity

    choice = input("Do you want to add another stock? (yes/no): ").lower()

    if choice != "yes":
        break

print("\n")
print("=" * 60)
print("PORTFOLIO SUMMARY")
print("=" * 60)

total_investment = 0

for stock_name, quantity in portfolio.items():

    stock_price = stock_prices[stock_name]
    investment = stock_price * quantity

    total_investment += investment

    print("Stock Name      :", stock_name)
    print("Quantity        :", quantity)
    print("Price Per Share :", stock_price)
    print("Investment      :", investment)
    print("-" * 60)

print("Total Investment Value :", total_investment)
print("=" * 60)

save_option = input(
    "\nDo you want to save the portfolio report? (yes/no): "
).lower()

if save_option == "yes":

    file_type = input("Enter file type (txt/csv): ").lower()

    if file_type == "txt":

        file = open("portfolio_report.txt", "w")

        file.write("STOCK PORTFOLIO REPORT\n")
        file.write("=" * 50 + "\n")

        for stock_name, quantity in portfolio.items():

            stock_price = stock_prices[stock_name]
            investment = stock_price * quantity

            file.write(f"Stock Name      : {stock_name}\n")
            file.write(f"Quantity        : {quantity}\n")
            file.write(f"Price Per Share : {stock_price}\n")
            file.write(f"Investment      : {investment}\n")
            file.write("-" * 50 + "\n")

        file.write(f"Total Investment Value : {total_investment}\n")

        file.close()

        print("Portfolio report saved as portfolio_report.txt")

    elif file_type == "csv":

        file = open("portfolio_report.csv", "w", newline="")

        writer = csv.writer(file)

        writer.writerow(
            ["Stock Name", "Quantity", "Price Per Share", "Investment"]
        )

        for stock_name, quantity in portfolio.items():

            stock_price = stock_prices[stock_name]
            investment = stock_price * quantity

            writer.writerow(
                [stock_name, quantity, stock_price, investment]
            )

        writer.writerow(
            ["TOTAL", "", "", total_investment]
        )

        file.close()

        print("Portfolio report saved as portfolio_report.csv")

    else:
        print("Invalid file type selected.")

else:
    print("Portfolio report not saved.")

print("\nThank you for using Stock Portfolio Tracker.")
print("=" * 60)
