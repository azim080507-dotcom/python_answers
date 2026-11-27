
import random

son = random.randint(1, 100)
urinish = 0

print("Sonni top o'yiniga xush kelibsiz!")
print("Men 1 dan 100 gacha son o'yladim.")

while True:
    taxmin = int(input("Sonni kiriting: "))
    urinish += 1

    if taxmin < son:
        print("Kattaroq son kiriting!")

    elif taxmin > son:
        print("Kichikroq son kiriting!")

    else:
        print("Tabriklayman! Siz topdingiz!")
        print("Urinishlar soni:", urinish)
        break
