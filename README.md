# Vizualizare geometrică 3D

O animație 3D în Python și Matplotlib. Două raze se rotesc pe un cerc păstrând un unghi constant. Proiecțiile punctelor pe o elipsă determină un segment mobil care lasă o urmă colorată în spațiu.

## Previzualizare

![Cadru din animația 3D cu elipsa, cercul și razele OP și OQ](docs/angle-visualization-preview.jpg)

[Animația completă](docs/angle-visualization.mp4) · [Raport](docs/geometry-report.pdf)

## Parametri

În [script](main.py) poți modifica semiaxele elipsei, unghiul dintre raze și înălțimea punctului H.

## Instalare

1. Clonează acest repository
2. Instalează dependințele:
   ```
   pip install -r requirements.txt
   ```

## Utilizare

Rulează scriptul principal:

```sh
python3 main.py
```

Scriptul salvează animația în directorul curent înainte să deschidă fereastra Matplotlib.
