# Choix de l'approche mobile


Pour le choix du Pixel, j'ai préfèré utilisé mon Ancien téléphone, un Samsung Galaxy S21 avec la configuration suivante

D'après le site Officiel de Samsung

Modèle européen SM-G991B, sorti en 2021.

| Élément | Caractéristique |
|---|---|
| Processeur (SoC) | Exynos 2100 (5 nm) |
| CPU | 8 cœurs : 1 × Cortex-X1 à 2,9 GHz, 3 × Cortex-A78 à 2,8 GHz, 4 × Cortex-A55 à 2,2 GHz |
| GPU | Mali-G78 MP14 |
| NPU (puce d'IA) | 3 cœurs, environ 26 TOPS |
| RAM | 8 Go LPDDR5 |
| Stockage | 128 ou 256 Go (UFS 3.1), sans carte microSD |
| Écran | 6,2 pouces Dynamic AMOLED 2X, 2400 × 1080, de 48 à 120 Hz |
| Batterie | 4 000 mAh, charge filaire 25 W, sans fil 15 W |
| Système | Android 11 à la sortie, mis à jour jusqu'à Android 15 (One UI 7) |
| Réseau | 5G, Wi-Fi 6, Bluetooth 5.0, USB-C |
| Dimensions et poids | 151,7 × 71,2 × 7,9 mm, 169 g, étanche IP68 |

### Ce qui compte pour les mesures

- Ollama dans Termux utilise que le CPU du téléphone
- Sur les 8 Go de RAM, Android en laisse en pratique 3 à 4 Go à une application. C'est cohérent avec le plantage des modèles  de 2 Go ou plus quit sont survenu pendant les tests [incidents.md](../../bench/csv_s21/incidents.md).
