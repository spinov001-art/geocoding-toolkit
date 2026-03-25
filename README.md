# Free Geocoding Toolkit 📍

> Convert addresses to coordinates and back using free APIs. No Google Maps API key needed.

## APIs Used

| API | Key Required | Features |
|-----|-------------|----------|
| [Nominatim (OpenStreetMap)](https://nominatim.org/) | ❌ No | Forward + reverse geocoding |
| [Open-Meteo Geocoding](https://open-meteo.com/) | ❌ No | City name to coordinates |
| [Photon](https://photon.komoot.io/) | ❌ No | Fast, multilingual geocoding |

## Quick Start

```python
import requests

def geocode(address):
    """Convert address to coordinates (free, no key)"""
    resp = requests.get('https://nominatim.openstreetmap.org/search', params={
        'q': address, 'format': 'json', 'limit': 1
    }, headers={'User-Agent': 'GeocodingToolkit/1.0'})
    results = resp.json()
    if results:
        r = results[0]
        print(f"📍 {r['display_name']}")
        print(f"   Lat: {r['lat']}, Lon: {r['lon']}")
        return float(r['lat']), float(r['lon'])
    return None

def reverse_geocode(lat, lon):
    """Convert coordinates to address"""
    resp = requests.get('https://nominatim.openstreetmap.org/reverse', params={
        'lat': lat, 'lon': lon, 'format': 'json'
    }, headers={'User-Agent': 'GeocodingToolkit/1.0'})
    data = resp.json()
    print(f"📍 {data.get('display_name')}")
    return data

# Forward geocoding
geocode('1600 Pennsylvania Ave, Washington DC')

# Reverse geocoding
reverse_geocode(48.8584, 2.2945)  # Eiffel Tower
```

## Use Cases

- **Logistics**: Convert delivery addresses to coordinates
- **Real estate**: Map property listings
- **Travel apps**: Find places by name
- **Analytics**: Geocode customer addresses for mapping
- **Research**: Convert location data for spatial analysis

## Part of the [Research API Suite](https://github.com/spinov001-art/awesome-free-research-apis)

## License

MIT — [Aleksej Spinov](https://github.com/spinov001-art)
