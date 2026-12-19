# Battle of Denver Neighborhoods

Clustering Denver neighborhoods by rent, crime and nearby amenities, to help someone moving to the city decide where to start looking.

This was my capstone for the IBM Data Science Professional Certificate on Coursera (2021) and my first end-to-end Python analysis.

**[View the notebook with its interactive maps on nbviewer](https://nbviewer.org/github/roman-pk/denver-neighborhoods-clustering/blob/main/battle-of-denver-neighborhoods.ipynb)** · [Slide deck (PDF)](battle-of-denver-neighborhoods-slides.pdf)

## What it does

1. **Crime:** loads Denver's open crime data, keeps the offenses that harm people or property, and maps them as a heat map.
2. **Amenities:** queries the Foursquare Places API for apartments, grocery stores, gyms, parks and restaurants around each neighborhood center.
3. **Rent:** joins average rental rates per neighborhood. These were originally scraped with BeautifulSoup and are now stored in [`data_files/denver_rates.csv`](data_files/denver_rates.csv).
4. **Clustering:** runs k-means on rent, crime and venue counts. The elbow method picks k = 5.
5. **Results:** box plots per cluster and Folium maps to explore clusters, crime and venues.

## Findings

- Across all neighborhoods the average rent was about $1,558 a month, with about 1.65 reported crimes a day.
- Theft from vehicles, larceny and auto theft were the most common crimes in almost every neighborhood.
- Clusters 0 (higher rent) and 3 (lower rent) balance safety, quiet streets and nearby amenities best.

## Tech

Python · pandas · NumPy · scikit-learn (k-means) · Folium · geopy · Matplotlib/Seaborn · Foursquare API

## Run it

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export FOURSQUARE_CLIENT_ID=...  FOURSQUARE_CLIENT_SECRET=...  FOURSQUARE_ACCESS_TOKEN=...
jupyter notebook battle-of-denver-neighborhoods.ipynb
```

The full crime CSV is too large for the repo. When the notebook asks, choose `external` to download it from the Denver Open Data catalog. The notebook was written against Foursquare's v2 API, so new runs may need the venue step updated. The saved outputs and maps still show the original results.

## What I'd do differently

Dig deeper into crime categories and traffic data, and handle API errors properly instead of filtering out the neighborhoods that caused them.
