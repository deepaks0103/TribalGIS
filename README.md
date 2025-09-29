# TribalGIS Docker Deployment

A complete Forest Rights Act claim processing system with OCR, NER, and WebGIS capabilities.

## Features

- **OCR Processing**: Extract text from scanned forest rights claim documents using Tesseract
- **Named Entity Recognition**: Identify persons, places, and organizations using spaCy
- **Geocoding**: Convert place names to coordinates using Nominatim
- **Interactive Maps**: Visualize claims on Leaflet maps with OpenStreetMap tiles
- **Data Persistence**: Store claims and extracted data in SQLite database
- **Docker Ready**: Containerized deployment with nginx reverse proxy

## Quick Start

### Using Docker Compose (Recommended)

1. **Start the application:**
   ```bash
   docker-compose up --build -d
   ```

2. **Access the application:**
   - Main app: http://localhost (nginx proxy)
   - Direct Flask: http://localhost:5000

3. **Stop the application:**
   ```bash
   docker-compose down
   ```

### Using Docker only

1. **Build the image:**
   ```bash
   docker build -t tribalgis .
   ```

2. **Run the container:**
   ```bash
   docker run -p 5000:5000 -v $(pwd)/uploads:/app/uploads -v $(pwd)/claims.db:/app/claims.db tribalgis
   ```

## System Requirements

- Docker and Docker Compose
- At least 2GB RAM (for spaCy model)
- Network access for geocoding and map tiles

## Technology Stack

- **Backend**: Flask, Python 3.11
- **OCR**: Tesseract OCR
- **NLP**: spaCy en_core_web_sm model
- **Database**: SQLite
- **Maps**: Leaflet.js with OpenStreetMap
- **Deployment**: Docker, nginx
- **Geocoding**: Nominatim (OpenStreetMap)

## File Structure

```
├── app.py              # Main Flask application
├── Dockerfile          # Container build instructions
├── docker-compose.yml  # Multi-service orchestration
├── nginx.conf          # Reverse proxy configuration
├── requirements.txt    # Python dependencies
├── uploads/            # Uploaded documents (auto-created)
└── claims.db          # SQLite database (auto-created)
```

## Usage

1. **Upload Document**: Select an image of a forest rights claim document
2. **Process**: Click "Process & Preview" to run OCR and NER
3. **Review**: Check extracted text and identified entities on the map
4. **Save**: Click "Save to DB" to store the claim data

## Development

To run in development mode:

```bash
# Install dependencies
pip install -r requirements.txt

# Download spaCy model
python -m spacy download en_core_web_sm

# Run Flask app
python app.py
```

## Production Notes

- Uses production WSGI server (gunicorn) in Docker
- Nginx reverse proxy for better performance
- Rate-limited geocoding to respect OpenStreetMap usage policies
- Persistent volumes for uploads and database
- Optimized Docker layers for faster builds

## License

MIT License - Feel free to use for educational and commercial purposes.