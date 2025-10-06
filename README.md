# WikiBot - AI-Powered Internal Knowledge Assistant

WikiBot is an AI-powered internal knowledge assistant that helps employees quickly find information from company wikis, documentation, and knowledge bases using natural language questions. Built with LangChain and LangGraph, it uses RAG (Retrieval-Augmented Generation) to provide accurate, cited answers.

## 🚀 Features

- **Natural Language Q&A**: Ask questions in plain English instead of keyword search
- **Document Ingestion**: Automatically index company knowledge sources (Confluence, Google Docs, PDFs)
- **Smart Answer Generation**: RAG-powered answers with source citations
- **Confidence Scoring**: High/Medium/Low confidence indicators
- **Feedback System**: Thumbs up/down feedback to improve answers
- **Modern Web Interface**: Clean, fast React-based UI
- **Rate Limiting**: Built-in protection against abuse

## 🏗️ Architecture

### Backend (FastAPI + LangChain)
- **FastAPI**: Modern, fast web framework for building APIs
- **LangChain**: Framework for developing LLM applications
- **LangGraph**: Multi-step reasoning and workflow management
- **Pinecone**: Vector database for document embeddings
- **OpenAI**: GPT-4 Turbo for answer generation
- **PostgreSQL**: User data and feedback storage
- **Redis**: Caching and rate limiting

### Frontend (React + TypeScript)
- **React 18**: Modern React with hooks and concurrent features
- **TypeScript**: Type-safe development
- **Material-UI**: Beautiful, accessible component library
- **React Query**: Server state management
- **Framer Motion**: Smooth animations
- **React Router**: Client-side routing

## 📋 Prerequisites

- **Python 3.8+**
- **Node.js 16+**
- **PostgreSQL 12+**
- **Redis 6+**
- **OpenAI API Key**
- **Pinecone Account**

## 🛠️ Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd WikiBot
```

### 2. Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Copy environment file
cp env.example .env

# Edit .env with your configuration
# - Set OPENAI_API_KEY
# - Set PINECONE_API_KEY
# - Configure DATABASE_URL
# - Configure REDIS_URL

# Run database migrations (when implemented)
# alembic upgrade head

# Start the backend server
python main.py
```

### 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Copy environment file
cp env.example .env

# Edit .env with your configuration
# - Set REACT_APP_API_URL

# Start the frontend development server
npm start
```

### 4. Access the Application

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:8000
- **API Documentation**: http://localhost:8000/docs

## 🔧 Configuration

### Backend Environment Variables

```bash
# Required
OPENAI_API_KEY=your-openai-api-key
PINECONE_API_KEY=your-pinecone-api-key
DATABASE_URL=postgresql://user:password@localhost/wikibot
REDIS_URL=redis://localhost:6379

# Optional
DEBUG=true
SECRET_KEY=your-secret-key
OPENAI_MODEL=gpt-4-turbo
PINECONE_INDEX_NAME=wikibot-docs
```

### Frontend Environment Variables

```bash
REACT_APP_API_URL=http://localhost:8000/api/v1
REACT_APP_NAME=WikiBot
REACT_APP_VERSION=1.0.0
```

## 📚 Usage

### 1. Ask Questions

Navigate to the home page and ask questions in natural language:

- "How do I submit an expense report?"
- "What's our API rate limiting policy?"
- "Where can I find the onboarding checklist?"

### 2. View Sources

Each answer includes:
- **Source documents** with excerpts
- **Confidence level** (High/Medium/Low)
- **Processing time**
- **Clickable links** to original documents

### 3. Provide Feedback

Use the thumbs up/down buttons to help improve the system.

## 🔌 API Endpoints

### Questions
- `POST /api/v1/ask` - Ask a question
- `POST /api/v1/feedback` - Submit feedback

### Search
- `POST /api/v1/search` - Search documents

### Health
- `GET /api/v1/health` - Health check

### Admin
- `POST /api/v1/ingest` - Ingest documents

## 🧪 Development

### Backend Development

```bash
cd backend

# Run with auto-reload
uvicorn main:app --reload --host 0.0.0.0 --port 8000

# Run tests
pytest

# Format code
black .

# Lint code
flake8 .
```

### Frontend Development

```bash
cd frontend

# Start development server
npm start

# Run tests
npm test

# Build for production
npm run build

# Lint code
npm run lint
```

## 📦 Deployment

### Docker Deployment (Coming Soon)

```bash
# Build and run with Docker Compose
docker-compose up -d
```

### Manual Deployment

1. **Backend**: Deploy to AWS ECS, Google Cloud Run, or similar
2. **Frontend**: Build and deploy to AWS S3, Netlify, or Vercel
3. **Database**: Use managed PostgreSQL (AWS RDS, Google Cloud SQL)
4. **Cache**: Use managed Redis (AWS ElastiCache, Google Memorystore)

## 🔒 Security

- **Authentication**: SSO integration (Okta, Auth0)
- **Authorization**: Role-based access control
- **Rate Limiting**: Prevent abuse and manage costs
- **Data Encryption**: TLS 1.3 for data in transit
- **Audit Logging**: Track all queries and access

## 📊 Monitoring

- **Health Checks**: Built-in endpoint monitoring
- **Structured Logging**: JSON logs with correlation IDs
- **Metrics**: Prometheus-compatible metrics
- **Error Tracking**: Comprehensive error handling

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- **Documentation**: Check the [Wiki](wiki-url) for detailed guides
- **Issues**: Report bugs and request features via [GitHub Issues](issues-url)
- **Discussions**: Join the [GitHub Discussions](discussions-url) for questions

## 🗺️ Roadmap

### Phase 1 (Current)
- ✅ Basic Q&A functionality
- ✅ Document ingestion pipeline
- ✅ Web interface
- ✅ Feedback system

### Phase 2 (Next)
- 🔄 Conversation memory
- 🔄 Multi-language support
- 🔄 Slack integration
- 🔄 Analytics dashboard

### Phase 3 (Future)
- 🔮 Voice interface
- 🔮 Mobile app
- 🔮 Document summarization
- 🔮 Auto-generate FAQs

---

**Built with ❤️ by the WikiBot Team**