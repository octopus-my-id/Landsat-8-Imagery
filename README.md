# Landsat-8-Imagery

Landsat 8 satellite imagery processing system with automated download, preprocessing, and analysis capabilities. Designed for time-series analysis and change detection applications.

## Processing Pipeline

- **Automated Acquisition**: USGS API integration with scene selection based on cloud cover, date ranges, and path/row specifications
- **Radiometric Correction**: Conversion from DN to radiance and reflectance with sensor-specific coefficients
- **Atmospheric Correction**: Dark Object Subtraction (DOS) and optional FLAASH implementation
- **Cloud Detection**: Fmask algorithm implementation for accurate cloud and shadow masking
- **Mosaicking**: Automated scene stitching with feathering and histogram matching
- **Band Combinations**: Custom composite generation (false-color, NDVI, urban indices)

## Analysis Capabilities

- Land cover classification with Random Forest algorithm
- Change detection using multi-temporal analysis
- Thermal band processing for surface temperature estimation
- Pan-sharpening for enhanced spatial resolution
- Spectral indices calculation (20+ vegetation and urban indices)

## Storage Architecture

- Original scenes stored in compressed format
- Processed products in GeoTIFF with cloud-optimized GeoTIFF (COG) format
- Metadata catalog with PostgreSQL for efficient scene discovery
- On-demand processing with caching for frequently requested products

## Tech Stack

- Python
- Rasterio
- GDAL
- FastAPI
- GeoPandas
- PostGIS
- Docker

## Architecture

FastAPI-based REST API for Landsat imagery processing. Rasterio and GDAL for image processing operations. GeoPandas for spatial data handling. PostGIS for metadata catalog. Docker containerization for deployment.

## Folder Structure

```
Landsat-8-Imagery/
├── docs/
├── src/
│   ├── api/
│   ├── processing/
│   ├── download/
│   └── utils/
├── tests/
├── .github/
│   └── workflows/
├── package.json
├── README.md
├── LICENSE
├── .gitignore
├── .env.example
├── CHANGELOG.md
└── CONTRIBUTING.md
```

## Roadmap

- [ ] Add support for additional satellite sensors
- [ ] Implement automated change detection alerts
- [ ] Add machine learning for land cover classification
- [ ] Implement real-time processing pipeline
- [ ] Add web-based visualization dashboard

## Installation

```bash
# Clone the repository
git clone https://github.com/username/Landsat-8-Imagery.git
cd Landsat-8-Imagery

# Install dependencies
pip install -r requirements.txt

# Copy environment variables
cp .env.example .env

# Configure your .env file with USGS API credentials

# Start development server
uvicorn src.api.main:app --reload
```

## Development

```bash
# Run tests
pytest

# Run linter
black .

# Download sample scenes
python src/download_sample.py

# Start production server
uvicorn src.api.main:app --host 0.0.0.0 --port 8000
```

## License

MIT License - see LICENSE file for details.
