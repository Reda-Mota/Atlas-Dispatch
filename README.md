# Atlas Dispatch

An interactive delivery operations dashboard built from my Python analysis of 1,230 delivery records across Agadir, Casablanca, Marrakech and Rabat. Explore delivery timing, carrier coverage and shipping fees in Moroccan dirhams. Switch cities and months to inspect daily distance trends and review proposed operational improvements.

[Open the executive dashboard](https://atlas-dispatch-executive.aptcastle4.chatgpt.site)

## Explore the project

Open `index.html` in a browser. The dashboard includes its data and works offline. To explore the underlying analysis, install the dependencies with `python -m pip install -r requirements.txt`, then run `jupyter notebook analysis.ipynb` from this directory.

| File | Contents |
| --- | --- |
| `index.html` | Self-contained English dashboard with monthly and daily views |
| `analysis.ipynb` | Data cleaning, exploratory analysis, carrier comparisons and visualizations |
| `livraisons.csv` | Input records for September through November 2026 |
| `requirements.txt` | Python dependencies for running the notebook |

The notebook calculates time difference as promised hours minus actual hours. A negative value indicates a delivery that exceeded its promised time. Proposed improvements in the dashboard are suggestions to test.
