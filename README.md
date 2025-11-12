# osint-saas-backend

FastAPI backend for OSINT SaaS Platform - Phase 1: MVP with unified search, social media footprint mapping, breach data enrichment, and metadata extraction.

## 📋 Project Overview

This is the backend API for the OSINT (Open Source Intelligence) SaaS Platform, a comprehensive intelligence gathering tool for investigators, journalists, law firms, and security researchers.

**Phase 1 Focus**: MVP Launch (0-6 months)
- Unified OSINT search engine
- Social media footprint mapping
- Breach data enrichment
- Metadata extraction capabilities

## 🛠 Tech Stack

- **Framework**: FastAPI (Python 3.11+)
- **Database**: Neo4j (Graph Database)
- **Data Processing**: Scrapy, Pandas
- **APIs**: Shodan, Censys, HaveIBeenPwned
- **Cloud**: AWS GovCloud / Azure
- **Container**: Docker, Docker Compose
- **Testing**: pytest
- **Async**: asyncio, httpx

## 📁 Project Structure

```
osint-saas-backend/
├── app/
│   ├── __init__.py
│   ├── main.py                 # FastAPI application entry point
│   ├── models.py               # Neo4j data models and schemas
│   ├── config.py               # Configuration management
│   ├── api/
│   │   ├── __init__.py
│   │   └── endpoints.py        # API route endpoints
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── ingestion.py        # Data ingestion (Scrapy, APIs)
│   │   ├── enrichment.py       # Data enrichment logic
│   │   └── extractors.py       # Metadata extraction utilities
│   ├── services/
│   │   ├── __init__.py
│   │   ├── search_service.py   # Unified search logic
│   │   └── graph_service.py    # Neo4j graph operations
│   └── tests/
│       ├── __init__.py
│       ├── test_core.py        # Core functionality tests
│       └── test_api.py         # API endpoint tests
├── docs/
│   ├── ARCHITECTURE.md         # System architecture documentation
│   ├── API.md                  # API documentation
│   └── SETUP.md                # Detailed setup guide
├── .env.example                # Environment variables template
├── Dockerfile                  # Docker container definition
├── docker-compose.yml          # Multi-container setup
├── requirements.txt            # Python dependencies
├── pytest.ini                  # Pytest configuration
├── .gitignore                  # Git ignore patterns
├── LICENSE                     # MIT License
└── README.md                   # This file
```

## 🚀 Quick Start

### Prerequisites
- Python 3.11+
- Docker & Docker Compose
- Neo4j (locally or via Docker)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Government0G1/osint-saas-backend.git
   cd osint-saas-backend
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Setup environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

5. **Start Neo4j database**
   ```bash
   docker-compose up -d neo4j
   ```

6. **Run the application**
   ```bash
   uvicorn app.main:app --reload
   ```

API will be available at `http://localhost:8000`

## 📚 Core Features (Phase 1)

### 1. Unified Search
- Search by username, email, domain, phone number
- Cross-platform correlation
- Returns consolidated results

### 2. Social Media Footprint Mapping
- Automated account discovery
- Social network analysis
- Activity timeline reconstruction

### 3. Breach Data Enrichment
- Email/password exposure checks
- Breach history lookup
- Risk scoring

### 4. Metadata Extraction
- EXIF data from images
- PDF/DOCX document analysis
- Archive metadata retrieval

## 🔌 API Endpoints

### Search Endpoints
```
GET  /api/search/unified          - Unified OSINT search
GET  /api/search/email            - Email-based search
GET  /api/search/username         - Username-based search
GET  /api/search/domain           - Domain-based search
GET  /api/search/phone            - Phone number search
```

### Data Enrichment
```
GET  /api/enrichment/breaches     - Check breach exposure
GET  /api/enrichment/metadata     - Extract metadata
GET  /api/enrichment/socials      - Social media footprint
```

### System
```
GET  /health                      - Health check
GET  /docs                        - API documentation (Swagger UI)
GET  /redoc                       - API documentation (ReDoc)
```

## 🧪 Testing

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=app

# Run specific test file
pytest app/tests/test_api.py
```

## 🐳 Docker

```bash
# Build image
docker build -t osint-saas-backend .

# Run container
docker run -p 8000:8000 osint-saas-backend

# With docker-compose
docker-compose up
```

## 📖 Documentation

- [Architecture](./docs/ARCHITECTURE.md) - System design and components
- [API Reference](./docs/API.md) - Detailed API documentation
- [Setup Guide](./docs/SETUP.md) - Comprehensive setup instructions

## 🔐 Security

- HTTPS only in production
- API key authentication
- Rate limiting
- Input validation & sanitization
- GDPR, SOC2, ISO 27001 compliance by design

## 📝 Environment Variables

```env
NEO4J_URI=bolt://localhost:7687
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=your_password

SHODAN_API_KEY=your_api_key
CENSYS_API_ID=your_api_id
CENSYS_API_SECRET=your_api_secret
HIBP_API_KEY=your_api_key

API_KEY_SECRET=your_secret_key
DATABASE_URL=your_db_url
AWS_REGION=us-gov-west-1
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📜 License

MIT License - See [LICENSE](./LICENSE) file for details

## 👥 Team

- **Project Lead**: [@Government0G1](https://github.com/Government0G1)
- **Roadmap**: [OSINT SaaS Platform - Strategic Roadmap](https://github.com/users/Government0G1/projects/1)

## 📧 Support

For issues and questions:
- [GitHub Issues](https://github.com/Government0G1/osint-saas-backend/issues)
- [GitHub Discussions](https://github.com/Government0G1/osint-saas-backend/discussions)

## 🎯 Roadmap

- **Phase 1 (0-6 months)**: MVP with core OSINT features ✓
- **Phase 2 (6-18 months)**: Advanced analytics, GEOINT, ML
- **Phase 3 (18-36 months)**: Enterprise scale, predictive analytics

See [Strategic Roadmap Project](https://github.com/users/Government0G1/projects/1) for detailed tracking.
