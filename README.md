Voice Detector API
A lightweight FastAPI-based service that analyzes audio files to detect whether they are AI-generated or human voice using signal complexity analysis.
Features
Detect AI-generated vs human voice
Supports 5 languages: Tamil, English, Hindi, Malayalam, Telugu
Simple entropy-based analysis
Fast and lightweight
Easy-to-use REST API
How It Works
The API analyzes audio byte complexity:
plain
Copy
complexity_score = unique_bytes / total_bytes
Table
Copy
Score	Result
< 0.15	AI_GENERATED
≥ 0.15	HUMAN
AI-generated audio typically has more uniform patterns (lower entropy), while human speech contains natural variations.
Installation
bash
Copy
# Clone the repository
git clone https://github.com/gahnavishnani/voice-detector.git
cd voice-detector

# Install dependencies
pip install -r requirements.txt

# Run the server
uvicorn main:app --reload
API Usage
Endpoint
plain
Copy
POST /api/voice-detection
Headers
plain
Copy
x-api-key: my_secret_key_123
Content-Type: application/json
Request Body
JSON
Copy
{
  "language": "English",
  "audioFormat": "mp3",
  "audioBase64": "<your-base64-encoded-audio>"
}
Response
JSON
Copy
{
  "status": "success",
  "language": "English",
  "classification": "HUMAN",
  "confidenceScore": 0.85,
  "explanation": "Natural variation and higher signal complexity detected"
}
Supported Languages
Tamil
English
Hindi
Malayalam
Telugu
Tech Stack
Framework: FastAPI
Language: Python 3.x
Dependencies: pydantic, uvicorn
Limitations
Uses simplified entropy analysis (not ML-based)
Only MP3 format supported
Hardcoded API key (change for production)
Basic algorithm - may not detect sophisticated AI voices
