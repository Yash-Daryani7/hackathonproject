# Hackathon Dynamic ETL Pipeline

Upload any JSON/CSV file. The pipeline automatically infers schema, cleans every record, and loads everything into MongoDB. See results instantly on the website or in Compass.

Features:
- Web-based uploads
- Supports JSON/CSV, easy to expand
- Scalable: Batch processing, cloud-ready
- Schema evolves dynamically
- Modular, easy-to-read code

## How To Run
1. Install requirements: pip install -r requirements.txt
2. Start MongoDB (server/compass)
3. Run: python app.py
4. Open website: http://127.0.0.1:5000
5. Upload your data, see results, check Compass

## Extend
Add cleaning, tags, analytics, APIs, dashboards...
