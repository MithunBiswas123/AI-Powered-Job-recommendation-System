# AI-Powered Job Recommender System with MCP

An intelligent job recommendation system that scrapes jobs from **LinkedIn** and **Unstop**, uses your profile data or resume, and leverages AI to recommend the best matching jobs based on your skills.

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.109-green.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## 👤 Default Profile

This system is pre-configured for **Mithun Biswas**:
- 🔗 **LinkedIn**: [linkedin.com/in/mithun-biswas-2aa655303](https://www.linkedin.com/in/mithun-biswas-2aa655303)
- 🏆 **Unstop**: [unstop.com/u/mithubis7517](https://unstop.com/u/mithubis7517)

## 🚀 Features

- **👤 Profile Integration**: Connect your LinkedIn and Unstop profiles for personalized recommendations

- **📄 Resume Parsing**: Upload PDF, DOCX, or TXT resumes and automatically extract:
  - Personal information (name, email, phone)
  - Technical skills and soft skills
  - Work experience
  - Education history
  - Certifications

- **🔍 Job Scraping**: Real-time job scraping from:
  - **LinkedIn** - World's largest professional network
  - **Unstop** - India's leading platform for jobs, internships, and competitions

- **🤖 AI-Powered Matching**: 
  - Semantic similarity using sentence embeddings
  - Skill-based matching algorithm
  - Personalized match scores (0-100%)
  - AI-generated recommendation reasons

- **🔧 MCP Integration**: Model Context Protocol server for integration with AI assistants

- **🎨 Beautiful UI**: Modern, responsive web interface with:
  - Profile-based recommendations
  - Drag & drop resume upload
  - Real-time job search
  - Categorized results (Excellent/Good/Other matches)
  - Skill gap analysis

## 📁 Project Structure

```
Major/
├── main.py                     # FastAPI application
├── config.py                   # Configuration settings
├── requirements.txt            # Python dependencies
├── .env.example               # Environment variables template
├── models/
│   ├── __init__.py
│   ├── database.py            # SQLAlchemy models
│   └── schemas.py             # Pydantic schemas
├── services/
│   ├── __init__.py
│   ├── linkedin_scraper.py    # LinkedIn job scraper
│   ├── linkedin_profile.py    # LinkedIn profile scraper
│   ├── unstop_scraper.py      # Unstop job scraper
│   ├── unstop_profile.py      # Unstop profile scraper
│   ├── profile_manager.py     # Profile management service
│   ├── resume_parser.py       # Resume parsing service
│   ├── recommendation_engine.py # AI recommendation engine
│   └── mcp_server.py          # MCP server implementation
└── static/
    └── index.html             # Frontend UI
```

## 🛠️ Installation

### 1. Clone/Navigate to the project
```bash
cd Major
```

### 2. Create virtual environment
```bash
python -m venv venv
venv\Scripts\activate  # Windows
# or
source venv/bin/activate  # Linux/Mac
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure environment
```bash
copy .env.example .env
# Edit .env and add your OpenAI API key (optional but recommended)
```

### 5. Run the application
```bash
python main.py
```

Or with uvicorn:
```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### 6. Open in browser
Navigate to: http://localhost:8000

## 📖 API Endpoints

### Profile Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/profile/linkedin` | Fetch LinkedIn profile data |
| GET | `/api/profile/unstop` | Fetch Unstop profile data |
| GET | `/api/profile/combined` | Get combined profile from both platforms |
| GET | `/api/profile/default` | Get default profile (Mithun Biswas) |

### Resume Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/resume/parse` | Parse resume and extract information |
| POST | `/api/resume/analyze` | Analyze resume with skill categorization |

### Job Search Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/jobs/search` | Search jobs from all sources |
| GET | `/api/jobs/linkedin` | Search LinkedIn jobs |
| GET | `/api/jobs/unstop` | Search Unstop jobs/internships |

### Recommendation Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/recommendations` | Get AI recommendations based on resume |
| GET | `/api/recommendations/profile` | Get recommendations from profile URLs |
| GET | `/api/recommendations/default` | Get recommendations for default profile |
| POST | `/api/recommendations/skills` | Get recommendations based on skill list |

### Chat Endpoint
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/chat` | Chat with AI career advisor |

## 🔧 MCP Server Usage

The project includes an MCP (Model Context Protocol) server for integration with AI assistants like Claude.

### Available MCP Tools:

1. **parse_resume** - Parse resume files and extract information
2. **search_jobs** - Search jobs on LinkedIn and Unstop
3. **get_job_recommendations** - Get AI-powered job recommendations
4. **match_resume_to_job** - Calculate match score between resume and job
5. **analyze_skill_gaps** - Analyze skill gaps for target role

### Running MCP Server:
```bash
python -m services.mcp_server
```

### MCP Configuration (for Claude Desktop):
```json
{
  "mcpServers": {
    "job-recommender": {
      "command": "python",
      "args": ["-m", "services.mcp_server"],
      "cwd": "path/to/Major"
    }
  }
}
```

## 🎯 How It Works

### 1. Resume Parsing
```
Upload Resume → Extract Text → Identify Sections → Extract Skills → Build Profile
```

### 2. Job Matching
```
User Skills → Create Embedding → Compare with Job Embeddings → Calculate Similarity → Rank Jobs
```

### 3. Recommendation Score
```
Score = (Semantic Similarity × 0.4) + (Skill Match × 0.6)
```

- **Excellent Match**: 75-100%
- **Good Match**: 50-74%
- **Other**: Below 50%

## 🔑 Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `OPENAI_API_KEY` | OpenAI API key for enhanced recommendations | - |
| `APP_HOST` | Server host | 0.0.0.0 |
| `APP_PORT` | Server port | 8000 |
| `DEBUG` | Debug mode | True |
| `EMBEDDING_MODEL` | Sentence transformer model | all-MiniLM-L6-v2 |

## 📊 Sample API Usage

### Get Job Recommendations
```bash
curl -X POST "http://localhost:8000/api/recommendations" \
  -F "file=@resume.pdf" \
  -F "location=India"
```

### Search Jobs
```bash
curl "http://localhost:8000/api/jobs/search?query=Python%20Developer&location=Bangalore&source=all"
```

### Parse Resume
```bash
curl -X POST "http://localhost:8000/api/resume/parse" \
  -F "file=@resume.pdf"
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📝 License

MIT License - feel free to use this project for learning and development.

## 🙏 Acknowledgments

- LinkedIn for job listings
- Unstop for opportunities data
- OpenAI for AI capabilities
- FastAPI for the awesome framework

---

**Built with ❤️ for job seekers**
