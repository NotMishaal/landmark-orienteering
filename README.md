# Landmark Challenge Optimization Engine (LCOE)

## Backend Setup Instructions

### Prerequisites
- Python 3.11+
- Docker (optional, for containerized deployment)
- Google Maps API Key with the following APIs enabled:
  - Geocoding API
  - Distance Matrix API
  - Maps JavaScript API

### Getting Your Google Maps API Key

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select an existing one
3. Enable the following APIs:
   - Geocoding API
   - Distance Matrix API
   - Maps JavaScript API
4. Go to "Credentials" and create an API key
5. **Important**: Restrict your API key:
   - For HTTP referrers (frontend): Add your domain
   - For IP addresses (backend): Add your server IP
   - Or use separate keys for frontend/backend

### Local Development Setup

#### Option 1: Direct Python

```bash
# Clone the repository
git clone <your-repo>
cd lcoe-backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set environment variable
export GOOGLE_MAPS_API_KEY="your_api_key_here"

# Run the server
python main.py

# Or using uvicorn directly
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

#### Option 2: Docker

```bash
# Create .env file
cp .env.example .env
# Edit .env and add your API key

# Build and run
docker-compose up --build

# Or build manually
docker build -t lcoe-backend .
docker run -p 8000:8000 -e GOOGLE_MAPS_API_KEY="your_key" lcoe-backend
```

### Verify Installation

Once running, visit:
- API Docs: http://localhost:8000/docs
- Health Check: http://localhost:8000/health
- Root: http://localhost:8000/

### Testing the API

```bash
curl -X POST "http://localhost:8000/api/v1/optimize" \
  -H "Content-Type: application/json" \
  -d '{
    "landmarks": [
      {"name": "Lotus Tower", "score": 50},
      {"name": "Galle Face Green", "score": 40},
      {"name": "Viharamahadevi Park", "score": 35}
    ],
    "config": {
      "pace": 6.0,
      "budget": 85,
      "origin": "Independence Square, Colombo"
    }
  }'
```

### Frontend Integration

Update your React frontend to use the backend:

```javascript
const optimizeRoute = async () => {
  setLoading(true);
  setError(null);
  
  try {
    const landmarks = parseLandmarks(landmarksText);
    
    const response = await fetch('http://localhost:8000/api/v1/optimize', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        landmarks,
        config: {
          pace: pace,
          budget: maxTime,
          origin: origin
        }
      })
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.detail || 'Optimization failed');
    }

    const result = await response.json();
    setResult(result);
    setStep('result');
  } catch (err) {
    setError(err.message);
  } finally {
    setLoading(false);
  }
};
```

### Deployment

#### Google Cloud Run

```bash
# Build and push to Google Container Registry
gcloud builds submit --tag gcr.io/YOUR_PROJECT_ID/lcoe-backend

# Deploy
gcloud run deploy lcoe-backend \
  --image gcr.io/YOUR_PROJECT_ID/lcoe-backend \
  --platform managed \
  --region asia-south1 \
  --allow-unauthenticated \
  --set-env-vars GOOGLE_MAPS_API_KEY="your_key"
```

#### Local Network (Race Day Recommendation)

For zero-latency on race day, run locally on the same device:

```bash
# Run backend locally
docker-compose up -d

# Frontend connects to localhost:8000
# No internet latency!
```

### API Endpoints

#### `POST /api/v1/optimize`

**Request:**
```json
{
  "landmarks": [
    {"name": "Lotus Tower", "score": 50},
    {"name": "Galle Face Green", "score": 40}
  ],
  "config": {
    "pace": 6.0,
    "budget": 85,
    "origin": "Independence Square, Colombo"
  }
}
```

**Response:**
```json
{
  "total_score": 90,
  "total_time_estimated": 45.5,
  "total_distance_km": 7.58,
  "route_sequence": [...],
  "excluded_landmarks": [],
  "warnings": []
}
```

### Performance Notes

- **Geocoding**: ~200-500ms per landmark
- **Distance Matrix**: ~500-1000ms for 10 landmarks
- **OR-Tools Solver**: ~1-5 seconds (with 5s timeout)
- **Total**: Target <10 seconds for 10 landmarks

### Troubleshooting

**Error: "Google Maps API key not configured"**
- Ensure `GOOGLE_MAPS_API_KEY` environment variable is set
- Check API key is valid and has billing enabled

**Error: "Failed to get distance matrix"**
- Check API quotas in Google Cloud Console
- Verify Distance Matrix API is enabled
- Check for API key restrictions

**Slow performance**
- Reduce solver timeout (line 329: `search_params.time_limit.seconds`)
- Use greedy fallback for >15 landmarks
- Run locally to eliminate network latency

**Geocoding failures**
- Landmarks must be real places in Colombo
- Try more specific names (e.g., "Lotus Tower Colombo" vs "Tower")
- Check warnings in response for details

### Cost Estimation

Google Maps API pricing (as of 2024):
- Geocoding: $5 per 1000 requests
- Distance Matrix: $5-10 per 1000 elements
- For 10 landmarks per race: ~$0.01 per optimization

**Free tier**: $200/month credit covers ~20,000 optimizations

### License

MIT License - See LICENSE file

### Support

For issues during the race, check:
1. `/health` endpoint
2. Docker logs: `docker-compose logs -f`
3. API documentation: `/docs`