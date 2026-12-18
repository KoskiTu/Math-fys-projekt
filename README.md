# Kiihtyvyys- ja GPS-datan analyysi (Streamlit)

Soveltavan matematiikan ja fysiikan projektityö, jossa analysoidaan Phyphox-sovelluksella samanaikaisesti mitattua kiihtyvyys- (`Linear Acceleration`) ja sijaintidataa (`Location`) sekä visualisoidaan tulokset Streamlitillä.

## Kansiorakenne

```text
Math-fys-projekt/
├── Main.py
├── README.md
└── Data/
    ├── Accelerometer.csv
    └── Location.csv
```

## Käynnistys

Suora ajo julkisesta GitHub-reposita (testattu toimivaksi):

```bash
python -m streamlit run [https://raw.githubusercontent.com/KoskiTu/Math-fys-projekt/main/Main.py](https://raw.githubusercontent.com/KoskiTu/Math-fys-projekt/main/Main.py)
```

Paikallinen ajo kloonatusta reposta (`Math-fys-projekt`-kansiosta):

```bash
python -m streamlit run Main.py
```

Jos `streamlit` on suoraan PATHissa:

```bash
streamlit run [https://raw.githubusercontent.com/KoskiTu/Math-fys-projekt/main/Main.py](https://raw.githubusercontent.com/KoskiTu/Math-fys-projekt/main/Main.py)
```

## Mitä sovellus laskee ja näyttää

- **Askelmäärä suodatetusta datasta:** Kaistanpäästösuodatetun kiihtyvyyskomponentin huippujen tunnistus (`scipy.signal.find_peaks`).
- **Askelmäärä Fourier-analyysillä:** Tehospektritiheyden (`scipy.signal.welch`) dominoiva taajuus kerrottuna mittauksen kestolla.
- **Keskinopeus ja kuljettu matka:** GPS-pisteiden välinen etäisyys Haversine-kaavalla ja keskinopeus (m/s ja km/h).
- **Askelpituus:** Kuljettu matka jaettuna suodatetusta datasta lasketulla askelmäärällä.
- **Kuvaajat:**
  1. Suodatettu kiihtyvyysdata ja tunnistetut askeleet
  2. Tehospektritiheys (PSD) ja huipputaajuus
  3. Reitti kartalla (`st.map`)

## Käytetyt kirjastot

- `numpy`
- `pandas`
- `matplotlib`
- `scipy`
- `streamlit`

## Koodi (`Main.py`)

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from scipy.signal import butter, filtfilt, find_peaks, welch
import streamlit as st

st.set_page_config(page_title="Liike- ja GPS-analyysi", layout="wide")
st.title("Kiihtyvyys- ja GPS-datan analyysi")

# Tarkista GitHubista Raw-napilla, että tämä polku täsmää repoosi
BASE_RAW_URL = "[https://raw.githubusercontent.com/KoskiTu/Math-fys-projekt/main/Data](https://raw.githubusercontent.com/KoskiTu/Math-fys-projekt/main/Data)"
ACC_PATH = f"{BASE_RAW_URL}/Accelerometer.csv"
LOC_PATH = f"{BASE_RAW_URL}/Location.csv"

@st.cache_data
def load_data(acc_path, loc_path):
    acc = pd.read_csv(acc_path)
    loc = pd.read_csv(loc_path)
    return acc, loc

def haversine_m(lat1, lon1, lat2, lon2):
    r = 6371000.0
    phi1, phi2 = np.radians(lat1), np.radians(lat2)
    dphi = np.radians(lat2 - lat1)
    dlambda = np.radians(lon2 - lon1)
    a = np.sin(dphi / 2.0) ** 2 + np
