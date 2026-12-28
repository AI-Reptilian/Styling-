# Styling
occasion = input("Occasion (casual, party, work, sports): ").lower()
color = input("Favorite color: ").lower()
budget = int(input("Budget in euros: "))

if occasion == "casual":
    outfit = "T-shirt, jeans and sneakers"
elif occasion == "party":
    outfit = "dress, heels and earrings"
elif occasion == "work":
    outfit = "blazer, trousers and loafers"
elif occasion == "sports":
    outfit = "tank top, leggings and running shoes"
else:
    outfit = "hoodie and joggers"

if budget >= 100:
    extra = "bag"
else:
    extra = "cap"

print(f"Your design: {outfit} with a {color} {extra}.")