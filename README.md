# 🧠 Klasyfikacja obrazów Pokémonów (ResNet18, PyTorch)

Projekt pokazuje, jak zbudować model **klasyfikacji obrazów Pokémonów I generacji** przy użyciu **ResNet18** i **PyTorch**.  
Zawiera pełny proces: od pobrania danych z Kaggle, przez augmentację, po trening, walidację i predykcję.

---

## 🎯 Cel
Nauczyć model rozpoznawać gatunki Pokémonów na podstawie zdjęć.

---

## ⚙️ Użyte technologie
- **PyTorch** i **torchvision** – model i przetwarzanie obrazów  
- **ResNet18 (pretrained ImageNet)** – konwolucyjna sieć neuronowa  
- **KaggleHub** – pobieranie zbioru danych  
- **Matplotlib, Pandas** – wizualizacja i analiza wyników  

---

## 🧩 Etapy projektu
1. Pobranie i wczytanie datasetu  
2. Analiza liczebności klas  
3. Augmentacja i balansowanie danych  
4. Podział na zbiór treningowy i walidacyjny  
5. Trening modelu ResNet18  
6. Walidacja i test predykcji na nowych obrazach  

---

## 📊 Wyniki
Model osiąga wysoką dokładność w rozpoznawaniu gatunków Pokémonów po kilku epokach uczenia.  
*(dokładne wyniki i przykładowe predykcje można znaleźć w notatniku `PokemonClassifier.ipynb`)*