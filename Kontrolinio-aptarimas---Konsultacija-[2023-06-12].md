# Kontrolinis

# Užduotis 1:

Susikurti klasę “BankoSąskaita”, kuri saugotų sąskaitos numerį ir balansą. Klasė turi turėti metodus pinigų pridėjimui prie balanso, pinigu išėmimui bei balanso grąžinimui.

Susikurti “BankoSąskaita” klasės objektą ir išbandyti visus metodus bent po vieną kartą.

```
class BankAccount:
    def __init__(self, account_number, initial_balance=0):
        self.account_number = account_number
        self.balance = initial_balance

    def deposit(self, amount):
        if amount <= 0:
            return "Invalid deposit amount"
        self.balance += amount
        return "Deposit successful"

    def withdraw(self, amount):
        if amount <= 0:
            return "Invalid withdrawal amount"
        if amount > self.balance:
            return "Insufficient funds"
        self.balance -= amount
        return "Withdrawal successful"

    def get_balance(self):
        return self.balance


# Create a bank account object
account = BankAccount("1234567890")

# Deposit funds
print(account.deposit(1000))

# Withdraw funds
print(account.withdraw(300))


# Check account balance
balance = account.get_balance()
print("Account Balance:", balance)
```

# Užduotis 2:

Susikurti klasę “Figūra”, kuri saugoja ilgį ir plotį. Klasė turi turėti metodus plotui ir perimetrui apskaičiuoti ir grąžinti

Susikurti klasę “Stačiakampis”, kuris paveldi iš “Figūra”. Stačiakampio klasėje turi būti įgyvendinti stačiakampio ploto ir perimetro skaičiavimo metodai.

Susikurti klasę “StatusisTrikampis”, kuris paveldi iš “Figūra”. Trikampio klasėje turi būti įgyvendinti stačiojo trikampio ploto ir perimetro skaičiavimo metodai.

Susikurti bent po vieną stačiakampį ir trikampį, atspausdinti jų plotus ir perimetrus

```
import math

class Shape:
    def __init__(self, length, width):
        self.length = length
        self.width = width

    def calculate_area(self):
        pass

    def calculate_perimeter(self):
        pass

class Rectangle(Shape):
    def __init__(self, length, width):
        super().__init__(length, width)

    def calculate_area(self):
        return self.length * self.width

    def calculate_perimeter(self):
        return 2 * (self.length + self.width)

class RightTriangle(Shape):
    def __init__(self, length, width):
        super().__init__(length, width)

    def calculate_area(self):
        return 0.5 * self.length * self.width

    def calculate_perimeter(self):
        hypotenuse = math.sqrt(self.length ** 2 + self.width ** 2)
        return self.length + self.width + hypotenuse

# Testing the classes
rectangle = Rectangle(5, 10)
triangle = RightTriangle(3, 4)

print("Rectangle Information:")
print("Area:", rectangle.calculate_area())
print("Perimeter:", rectangle.calculate_perimeter())
print()

print("Right Triangle Information:")
print("Area:", triangle.calculate_area())
print("Perimeter:", triangle.calculate_perimeter())
```

# Užduotis 3:

Sukurti programa, kuri paprašytų įvesti stačiakampio ilgį ir plotį. Sukurti funkcija, kuri priimtų ilgi ir plotį, apskaičuotų plotą bei perimetrą ir juos grąžintų. Gautą rezultatą išspausdinti į terminalą. Taip pat, reikia į programą pridėti loggerį ir išlogginti rezultatą (plotą ir perimetrą) į failą.

```
import logging

# Configure logger
logging.basicConfig(filename='rectangle.log', level=logging.INFO,
                    format='%(asctime)s - %(levelname)s - %(message)s')

# Function to calculate the area and perimeter of a rectangle
def calculate_rectangle_properties(length, width):
    area = length * width
    perimeter = 2 * (length + width)

    # Log the calculations
    logging.info(f"Rectangle - Length: {length}, Width: {width}")
    logging.info(f"Area: {area}, Perimeter: {perimeter}")

    return area, perimeter

# Prompt user for the length and width of the rectangle
length = float(input("Enter the length of the rectangle: "))
width = float(input("Enter the width of the rectangle: "))

# Calculate the area and perimeter of the rectangle
area, perimeter = calculate_rectangle_properties(length, width)

# Print the calculated results
print(f"Area: {area}")
print(f"Perimeter: {perimeter}")
```

# Užduotis 4:

* Sukurti programą su TKinter. Programa turi turėti:
* Laukelį, į kurį įvedama temperatūrą
* Mygtuką, kurį paspaudus į laukelį įrašyta temperatūrą būtų konvertuojama iš farenheito į celsijų. Konvertuota temperatūra turi būti atvaizduota programoje kaip tekstas.
* Mygtuką, kurį paspaudus į laukelį įrašyta temperatūrą būtų konvertuojama iš celsijaus į farenhaitą. Konvertuota temperatūra turi būti atvaizduota programoje kaip tekstas.
* Tekstą, kuris atvaizduos temperatūros konvertavimo rezultatą    


```
import tkinter as tk


# Function to convert temperature
def convert_to_f():
    try:
        temperature = float(entry.get())
        result = temperature * 9 / 5 + 32
        result_label.config(text="Result: " + str(result) + "°F")
    except ValueError:
        result_label.config(text="Invalid input")


def convert_to_c():
    try:
        temperature = float(entry.get())
        result = (temperature - 32) * 5 / 9
        result_label.config(text="Result: " + str(result) + "°C")
    except ValueError:
        result_label.config(text="Invalid input")


# Create the main window
window = tk.Tk()
window.title("Temperature Converter")

# Create input field and label
entry = tk.Entry(window)
entry.pack()

# Create the f to c convert button
convert_button = tk.Button(window, text="Fahrenheit to Celsius", command=convert_to_c)
convert_button.pack()

# Create the c to f convert button
convert_button = tk.Button(window, text="Celsius to Fahrenheit", command=convert_to_f)
convert_button.pack()

# Create the result label
result_label = tk.Label(window, text="Result: ")
result_label.pack()

# Start the main loop
window.mainloop()
```

# Užduotis 5:

Sukurti programa, kuri uždėtų nuotraukai kontrastą ir išsaugotų atnaujintą nuotrauką

```
from PIL import Image, ImageEnhance

# Load the image
image_path = "dog.jpeg"
image = Image.open(image_path)

# Adjust contrast
contrast_factor = 1.5
enhancer = ImageEnhance.Contrast(image)
enhanced_image = enhancer.enhance(contrast_factor)

# Save the modified image
output_path = "output.jpg"
enhanced_image.save(output_path)

print("Image with contrast adjustment saved successfully.")
```

# Jupyter Notebook

Įsirašome su **pip3 install notebook**. Įrašinėkite ne per pycharm terminalą, o per savo pagrindinį kompiuterio terminalą. 

Išbandome parašydami terminale: **jupyter notebook**

Išbandykite python kodą, pamėginkite paeksperimentuoti. Jei norite kad kodas langelyje suveiktų, spauskite ant langelio ir laikykite shift + enter

daugiau apie Jupyter Notebook rytojaus paskaitoje:

Smalsesniems rekomenduojamas video - https://www.youtube.com/watch?v=HW29067qVWk&t=37s

<img width="1247" alt="image" src="https://github.com/MantsSk/CA_Python/assets/22573801/24f38f98-a0bb-4b91-8d4c-5e70f9be3cf0">

# Užduotys:

## 1:

atsisiųskite šį [failą](https://github.com/robotautas/kursas/blob/master/requests/uzduotis.json). parašykite programą, kuri nuskaitys failo turinį ir performuos jį taip:

```
{
  "colors": [
    {
      "color": "black",
      "rgb": "255, 255, 255",
      "hex": "#000"
    },
    {
      "color": "white",
      "rgb": "0, 0, 0",
      "hex": "#FFF"
    },
    {
      "color": "red",
      "rgb": "255, 0, 0",
      "hex": "#FF0"
    },
    {
      "color": "blue",
      "rgb": "0, 0, 255",
      "hex": "#00F"
    },
    {
      "color": "yellow",
      "rgb": "255, 255, 0",
      "hex": "#FF0"
    },
    {
      "color": "green",
      "rgb": "0, 255, 0",
      "hex": "#0F0"
    }
  ]
}
```

Išsaugokite rezultatą į .json failą savo kompiuteryje.

## 2:

Parašykite programą, kuri nuskaitytų delfi antraštes, patikrintų, ar jos turi dvitaškį. Dalį iki dvitaškio sudėtų į vieną sarašą, dalį po dvitaškio į kitą. Antrą sarašą išmaišykite (google). Tuomet atspausdinkite pirmas dalis iš pirmo sarašo, prie jų prijunkite antras dalis iš antro sąrašo. Turėtume gauti panašių variantų:

Orai : už 9 šlakius teks sumokėti 26 tūkstančius eurų Antradienio vakare kauniečius išgąsdino termofikacijos elektrinė : ar bus naujagimių bumas?

Sukurkite blogų žodžių sąrašą, pagal kurį išsifiltruoja pranešimai apie COVID, mirtis ir t.t. Išfiltruokite ankstyvoje stadijoje, kol dar antraštės neperskirtos.

## 3:

Parašykite žaidimą, kuris iš svetainės http://quotes.toscrape.com/ pateiks citatas, o žaidėjui reikės atspėti autorių. Žaidėjui neatspėjus, reikės pasufleruoti autoriaus inicialus, dar kartą neatspėjus - gimimo datą ir vietą. Jeigu žaidėjas neatspėja iš 3 kartų, jam atspausdinamas teisingas atsakymas ir paklausiama, ar nori tęsti.

