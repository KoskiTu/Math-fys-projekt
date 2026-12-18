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

Aja sovellus `Math-fys-projekt`-kansiosta:

```bash
streamlit run Main.py
```

Jos `streamlit`-komento ei löydy suoraan PATHista:

```bash
python -m streamlit run Main.py
```

Huomaa: jos repo on julkinen ja skripti ajetaan suoraan `raw.githubusercontent.com`-osoitteella, päivitä `ACC_PATH` ja `LOC_PATH` osoittamaan `Data/`-kansion raw-tiedostoihin.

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

ACC_PATH = "Data/Accelerometer.csv"
LOC_PATH = "Data/Location.csv"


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
    a = np.sin(dphi / 2.0) ** 2 + np.cos(phi1) * np.cos(phi2) * np.sin(dlambda / 2.0) ** 2
    return 2 * r * np.arctan2(np.sqrt(a), np.sqrt(1 - a))

def bandpass_filter(data, fs, lowcut=0.7, highcut=3.5, order=3):
    nyq = 0.5 * fs
    b, a = butter(order, [lowcut / nyq, highcut / nyq], btype="band")
    return filtfilt(b, a, data)

acc, loc = load_data(ACC_PATH, LOC_PATH)

time_col = acc.columns[0]
axis_candidates = [c for c in acc.columns if c != time_col]

st.markdown(
    "Valitse kiihtyvyyskomponentti, jossa kävelyn ja juoksun rytmi näkyy selkeimmin "
    "(yleensä puhelimen asennosta riippuen pysty- tai eteen-taakse-akseli)."
)
axis_col = st.selectbox("Valitse analysoitava kiihtyvyyskomponentti", axis_candidates)

t = acc[time_col].to_numpy(dtype=float)
sig = acc[axis_col].to_numpy(dtype=float)

# Näytteenottotaajuus (Hz) aikaleimoista
dt = np.median(np.diff(t))
fs = 1.0 / dt if dt > 0 else 100.0
duration_s = float(t[-1] - t[0])

# 1. Suodatus ja huippujen (askelten) tunnistus
filtered_sig = bandpass_filter(sig, fs, lowcut=0.7, highcut=3.5, order=3)
min_distance_samples = max(1, int(0.28 * fs))
peaks, _ = find_peaks(filtered_sig, distance=min_distance_samples, prominence=0.3)
steps_filtered = int(len(peaks))

# 2. Tehospektritiheys (PSD) ja askelmäärä Fourier-analyysillä
freqs, psd = welch(filtered_sig, fs=fs, nperseg=min(len(filtered_sig), int(4 * fs)))
mask = (freqs >= 0.7) & (freqs <= 4.0)
dominant_freq = float(freqs[mask][np.argmax(psd[mask])])
steps_fft = dominant_freq * duration_s

# 3. GPS: matka ja keskinopeus
lat_col = [c for c in loc.columns if "lat" in c.lower()][0]
lon_col = [c for c in loc.columns if "lon" in c.lower()][0]

loc_clean = loc.dropna(subset=[lat_col, lon_col]).copy()
dists = haversine_m(
    loc_clean[lat_col].to_numpy(dtype=float)[:-1],
    loc_clean[lon_col].to_numpy(dtype=float)[:-1],
    loc_clean[lat_col].to_numpy(dtype=float)[1:],
    loc_clean[lon_col].to_numpy(dtype=float)[1:],
)
total_distance_m = float(np.sum(dists))

loc_time_cols = [c for c in loc_clean.columns if "time" in c.lower()]
if loc_time_cols:
    t_loc = loc_clean[loc_time_cols[0]].to_numpy(dtype=float)
    gps_duration_s = float(t_loc[-1] - t_loc[0])
else:
    gps_duration_s = duration_s

avg_speed_mps = total_distance_m / gps_duration_s if gps_duration_s > 0 else 0.0
avg_speed_kmh = avg_speed_mps * 3.6
step_length_m = total_distance_m / steps_filtered if steps_filtered > 0 else 0.0

# Tunnusluvut esille
c1, c2, c3, c4, c5 = st.columns(5)
c1.metric("Askeleet (suodatettu)", f"{steps_filtered}")
c2.metric("Askeleet (FFT)", f"{steps_fft:.0f}")
c3.metric("Keskinopeus", f"{avg_speed_kmh:.2f} km/h", f"{avg_speed_mps:.2f} m/s")
c4.metric("Kuljettu matka", f"{total_distance_m:.1f} m")
c5.metric("Askelpituus", f"{step_length_m:.2f} m")

st.divider()

# Kuvaaja 1: Suodatettu kiihtyvyysdata + tunnistetut askeleet
st.subheader("Suodatettu kiihtyvyysdata")
fig1, ax1 = plt.subplots(figsize=(10, 3.5))
ax1.plot(t, filtered_sig, label="Suodatettu signaali")
ax1.plot(t[peaks], filtered_sig[peaks], "x", label="Tunnistetut askeleet")
ax1.set_xlabel("Aika (s)")
ax1.set_ylabel("Kiihtyvyys (m/s²)")
ax1.legend()
st.pyplot(fig1)

# Kuvaaja 2: Tehospektritiheys (PSD)
st.subheader("Tehospektritiheys (PSD)")
fig2, ax2 = plt.subplots(figsize=(10, 3.5))
ax2.plot(freqs, psd)
ax2.axvline(dominant_freq, linestyle="--", label=f"Huipputaajuus: {dominant_freq:.2f} Hz")
ax2.set_xlim(0, 6)
ax2.set_xlabel("Taajuus (Hz)")
ax2.set_ylabel("Tehospektritiheys")
ax2.legend()
st.pyplot(fig2)

# Kuvaaja 3: Reitti kartalla
st.subheader("Reitti kartalla")
map_df = (
    loc_clean.rename(columns={lat_col: "latitude", lon_col: "longitude"})[["latitude", "longitude"]]
    .drop_duplicates()
    .copy()
)
map_df["size"] = 2

st.map(map_df, latitude="latitude", longitude="longitude", size="size", color="#ff4b4b")
```

