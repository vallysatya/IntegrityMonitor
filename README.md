# Interview Cheating Detection API

A comprehensive API for detecting cheating during online interviews by monitoring various user actions and behaviors in real-time.

## Features

### 🔍 **Multi-Modal Detection**
- **Screen Activity Monitoring**: Detects suspicious applications, multiple tabs, screen sharing
- **Keyboard/Mouse Tracking**: Identifies copy-paste patterns, rapid typing, unusual mouse movements
- **Browser Activity Analysis**: Monitors suspicious URLs, incognito mode, search history
- **Audio/Video Analysis**: Detects multiple faces, audio anomalies, device issues
- **Process Monitoring**: Identifies suspicious processes, high resource usage
- **Network Activity**: Detects VPN usage, suspicious connections, data transfer anomalies

### 📊 **Real-Time Analysis**
- Continuous monitoring during interview sessions
- Configurable detection thresholds
- Confidence scoring for each detection
- Risk level assessment (Low, Medium, High, Critical)

### 🎯 **Evidence Collection**
- Automatic screenshot capture
- Video/audio recording capabilities
- File upload support
- Comprehensive logging and metadata

### 📈 **Reporting & Analytics**
- Detailed session reports
- Cheating event tracking
- Evidence management
- Statistical analysis

## Quick Start

### Prerequisites

- Python 3.8+
- Windows/Linux/macOS
- Webcam and microphone (for audio/video monitoring)

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd useractions2
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
```

3. **Run the API**
```bash
python -m app.main
```

The API will be available at `http://localhost:8000`

### API Documentation

Once running, visit `http://localhost:8000/docs` for interactive API documentation.

## API Endpoints

### Session Management

#### Start Interview Session
```http
POST /api/v1/session/start
```

**Request Body:**
```json
{
  "candidate_id": "candidate_123",
  "interview_id": "interview_456",
  "duration_minutes": 60,
  "monitoring_level": "high"
}
```

**Response:**
```json
{
  "session_id": "uuid-session-id",
  "status": "started",
  "message": "Interview monitoring session started successfully",
  "monitoring_features": ["screen_monitoring", "keyboard_mouse_tracking", ...]
}
```

#### Stop Interview Session
```http
POST /api/v1/session/stop/{session_id}
```

#### Get Session Status
```http
GET /api/v1/session/{session_id}/status
```

#### Get Session Report
```http
GET /api/v1/session/{session_id}/report
```

### Detection Endpoints

#### Detect Single Action
```http
POST /api/v1/detect/action
```

**Request Body:**
```json
{
  "session_id": "session_id",
  "action_type": "screen_activity",
  "timestamp": "2024-01-01T12:00:00Z",
  "data": {
    "window_title": "Test Application",
    "application_name": "test_app",
    "screen_resolution": "1920x1080",
    "active_window_rect": {"x": 0, "y": 0, "width": 1920, "height": 1080},
    "tab_count": 2,
    "browser_tabs": ["Tab 1", "Tab 2"]
  }
}
```

#### Detect Bulk Actions
```http
POST /api/v1/detect/bulk
```

### Evidence Management

#### Upload Evidence
```http
POST /api/v1/evidence/upload
```

**Form Data:**
- `session_id`: Session identifier
- `evidence_type`: Type of evidence (screenshot, video, audio, etc.)
- `file`: Evidence file
- `description`: Optional description

### Health Check

#### API Health Status
```http
GET /api/v1/health
```

## Detection Capabilities

### Screen Activity Detection

**Detects:**
- Suspicious applications (TeamViewer, AnyDesk, VNC, etc.)
- Multiple browser tabs
- Screen sharing applications
- Multiple monitor setups
- Suspicious browser tabs

**Example Response:**
```json
{
  "session_id": "session_id",
  "timestamp": "2024-01-01T12:00:00Z",
  "action_type": "screen_activity",
  "cheating_detected": true,
  "confidence_score": 0.85,
  "risk_level": "high",
  "cheating_type": "screen_sharing",
  "description": "Suspicious application detected: teamviewer",
  "evidence_list": [
    {
      "type": "suspicious_app",
      "app_name": "teamviewer",
      "strength": 0.8,
      "weight": 1.0
    }
  ]
}
```

### Keyboard/Mouse Detection

**Detects:**
- Copy-paste operations (Ctrl+C, Ctrl+V)
- Suspicious key combinations
- Rapid typing patterns
- Unusual mouse movements
- Suspicious clipboard content

### Browser Activity Detection

**Detects:**
- Suspicious URLs (Stack Overflow, GitHub, Reddit, etc.)
- Multiple browser tabs
- Incognito/private browsing
- Suspicious search terms
- Rapid tab switching

### Audio/Video Detection

**Detects:**
- Multiple faces in video
- Audio anomalies
- Video quality issues
- Camera/microphone problems
- Face detection failures

### Process Monitoring

**Detects:**
- Suspicious processes (TeamViewer, AnyDesk, etc.)
- High CPU/memory usage
- Network processes
- Virtual machine indicators

### Network Activity Detection

**Detects:**
- VPN usage
- Proxy connections
- Suspicious network connections
- High data transfer rates
- Network anomalies

## Configuration

### Monitoring Levels

1. **Low**: Basic screen monitoring only
2. **Medium**: Screen, keyboard/mouse, and browser monitoring
3. **High**: All monitoring features enabled

### Detection Thresholds

Configurable thresholds for each detection type:

```json
{
  "screen_change_threshold": 0.3,
  "keyboard_suspicious_pattern_threshold": 0.7,
  "mouse_suspicious_pattern_threshold": 0.7,
  "browser_suspicious_site_threshold": 0.8,
  "audio_anomaly_threshold": 0.6,
  "video_anomaly_threshold": 0.6,
  "process_suspicious_threshold": 0.8,
  "network_anomaly_threshold": 0.7
}
```

## Integration Guide

### Frontend Integration

```javascript
// Start monitoring session
const startSession = async (candidateId, interviewId) => {
  const response = await fetch('/api/v1/session/start', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      candidate_id: candidateId,
      interview_id: interviewId,
      duration_minutes: 60,
      monitoring_level: 'high'
    })
  });
  return response.json();
};

// Send user action for detection
const detectAction = async (sessionId, actionType, data) => {
  const response = await fetch('/api/v1/detect/action', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      session_id: sessionId,
      action_type: actionType,
      timestamp: new Date().toISOString(),
      data: data
    })
  });
  return response.json();
};

// Get session report
const getSessionReport = async (sessionId) => {
  const response = await fetch(`/api/v1/session/${sessionId}/report`);
  return response.json();
};
```

### Real-Time Monitoring

```javascript
// Example: Monitor screen activity
setInterval(async () => {
  const screenData = await captureScreenData();
  const result = await detectAction(sessionId, 'screen_activity', screenData);
  
  if (result.cheating_detected) {
    console.log('Cheating detected:', result.description);
    // Handle cheating detection
  }
}, 5000); // Check every 5 seconds
```

## Testing

Run the comprehensive test suite:

```bash
# Run all tests
pytest tests/

# Run specific test file
pytest tests/test_main.py

# Run with coverage
pytest --cov=app tests/
```

## Security Considerations

### Privacy Protection
- All evidence is stored locally by default
- Sensitive data is hashed and encrypted
- User consent is required for monitoring
- Data retention policies can be configured

### Access Control
- API authentication can be added
- Role-based access control
- Session-based permissions
- Audit logging

### Data Protection
- Evidence files are stored securely
- Database encryption support
- Network traffic encryption (HTTPS)
- Regular security updates

## Deployment

### Docker Deployment

```dockerfile
FROM python:3.9-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .
EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Environment Variables

```bash
# Database configuration
DATABASE_URL=sqlite:///./cheating_detection.db

# Monitoring settings
MONITORING_LEVEL=high
DETECTION_THRESHOLDS={"screen_change_threshold": 0.3}

# Evidence storage
EVIDENCE_DIR=./evidence
MAX_EVIDENCE_SIZE=100MB

# Notification settings
WEBHOOK_URL=https://your-webhook-url.com
EMAIL_NOTIFICATIONS_ENABLED=false
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support and questions:
- Create an issue on GitHub
- Check the API documentation at `/docs`
- Review the test examples in the `tests/` directory

## Roadmap

- [ ] Machine learning-based detection improvements
- [ ] Mobile app support
- [ ] Cloud deployment options
- [ ] Advanced analytics dashboard
- [ ] Integration with popular interview platforms
- [ ] Real-time alerting system
- [ ] Multi-language support 