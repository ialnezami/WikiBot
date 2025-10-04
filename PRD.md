# WikiBot: Internal Knowledge Assistant
## Product Requirements Document

---

## 1. Executive Summary

**WikiBot** is an AI-powered internal knowledge assistant that helps employees quickly find information from company wikis, documentation, and knowledge bases using natural language questions. Built with LangChain and LangGraph, it uses RAG (Retrieval-Augmented Generation) to provide accurate, cited answers.

**Problem**: Employees waste 2-3 hours daily searching through scattered documentation, wikis, and knowledge bases.

**Solution**: Ask questions in plain English, get instant answers with source citations.

---

## 2. Goals

- **Primary**: Reduce time spent searching for internal information by 70%
- **Secondary**: Increase documentation usage and identify knowledge gaps
- **Success Metric**: 80% of questions answered correctly with <5 second response time

---

## 3. Target Users

**Primary Users**: All company employees (engineering, sales, HR, operations)

**Use Cases**:
- "How do I submit expenses?"
- "What's our API rate limiting policy?"
- "Who approved the Q3 marketing budget?"
- "Where is the onboarding checklist?"

---

## 4. Core Features

### 4.1 Natural Language Search (P0 - MVP)

**What**: Ask questions in plain English instead of keyword search

**Requirements**:
- Text input with autocomplete for common questions
- Support follow-up questions (conversation memory)
- Handle typos and informal language
- Multi-language support (English, Spanish initially)

**Example**:
```
User: "how do i reset my vpn password"
Bot: "To reset your VPN password:
1. Go to okta.company.com
2. Click 'Forgot Password'
3. Follow email instructions

Source: IT Support Wiki > VPN Setup Guide"
```

---

### 4.2 Document Ingestion (P0 - MVP)

**What**: Automatically index company knowledge sources

**Supported Sources**:
- Confluence/Notion pages
- Google Docs/Drive folders
- GitHub wikis and README files
- Shared PDFs (policies, handbooks)
- Slack channels (optional, selected channels)

**Requirements**:
- Auto-sync every 6 hours
- Incremental updates (only changed documents)
- Access control (respect source permissions)
- Support documents up to 50MB each

**Technical**:
- Use LangChain document loaders
- Chunk documents (500-1000 tokens with overlap)
- Store in vector database (Pinecone or Weaviate)

---

### 4.3 Smart Answer Generation (P0 - MVP)

**What**: Generate answers using RAG pattern

**How it Works**:
1. User asks question
2. Convert question to embedding
3. Retrieve top 5 relevant document chunks
4. LLM generates answer using retrieved context
5. Cite sources with links

**Requirements**:
- Always cite sources (document name + link)
- Show confidence score (High/Medium/Low)
- If uncertain, say "I don't know" instead of guessing
- Provide multiple sources when available

**LLM Choice**: 
- GPT-4 Turbo (for quality)
- Fallback to GPT-3.5 Turbo (for cost)

---

### 4.4 Conversation History (P1)

**What**: Remember context from previous questions

**Requirements**:
- Store last 5 exchanges per session
- Allow "What about X?" follow-ups
- Clear conversation button
- Auto-expire after 1 hour of inactivity

---

### 4.5 Feedback & Learning (P1)

**What**: Improve answers based on user feedback

**Requirements**:
- 👍 👎 buttons on each answer
- "Report incorrect" option
- Track most asked questions
- Dashboard showing:
  - Answer accuracy rate
  - Most searched topics
  - Unanswered questions (gaps)

---

### 4.6 Access Control (P0 - MVP)

**What**: Only show information users have permission to see

**Requirements**:
- Integrate with company SSO (Okta/Auth0)
- Respect source permissions (if user can't see doc, don't retrieve it)
- Department-specific filtering (HR sees HR docs, Eng sees Eng docs)
- Audit log of all queries

---

## 5. Technical Architecture

### System Flow

```
User Question
     ↓
[LangGraph Agent]
     ↓
1. Question Analysis (classify intent)
     ↓
2. Retrieval (vector search)
     ↓
3. Re-ranking (select best chunks)
     ↓
4. Answer Generation (LLM with context)
     ↓
5. Citation Formatting
     ↓
Response to User
```

### Technology Stack

| Component | Technology | Why |
|-----------|-----------|-----|
| **Frontend** | React + Next.js | Fast, SEO-friendly |
| **Backend** | FastAPI (Python) | Async, LangChain native |
| **LLM Orchestration** | LangChain | RAG pipeline, chains |
| **Agent Framework** | LangGraph | Multi-step reasoning |
| **Vector DB** | Pinecone | Managed, scalable |
| **Embeddings** | OpenAI text-embedding-3-large | High quality |
| **LLM** | GPT-4 Turbo | Best accuracy |
| **Auth** | Okta/Auth0 | SSO integration |
| **Database** | PostgreSQL | User data, feedback |
| **Cache** | Redis | Speed up repeated queries |
| **Hosting** | AWS (ECS + S3) | Reliable, scalable |
| **Monitoring** | Datadog | Performance tracking |

---

## 6. LangChain Implementation Details

### RAG Pipeline (LangChain)

```python
from langchain.chains import RetrievalQA
from langchain.vectorstores import Pinecone
from langchain.embeddings import OpenAIEmbeddings
from langchain.llms import ChatOpenAI

# Setup vector store
embeddings = OpenAIEmbeddings(model="text-embedding-3-large")
vectorstore = Pinecone.from_existing_index("company-wiki", embeddings)

# Create retriever with filters
retriever = vectorstore.as_retriever(
    search_kwargs={
        "k": 5,  # top 5 results
        "filter": {"department": user.department}  # access control
    }
)

# Create QA chain
qa_chain = RetrievalQA.from_chain_type(
    llm=ChatOpenAI(model="gpt-4-turbo", temperature=0),
    retriever=retriever,
    return_source_documents=True
)

# Run query
result = qa_chain({"query": "How do I reset my password?"})
```

### LangGraph Workflow

```python
from langgraph.graph import StateGraph, END

# Define workflow states
workflow = StateGraph()

# Add nodes
workflow.add_node("classify_question", classify_intent)
workflow.add_node("retrieve_docs", retrieve_relevant_docs)
workflow.add_node("generate_answer", generate_answer_with_llm)
workflow.add_node("format_response", format_with_citations)

# Add edges (flow)
workflow.add_edge("classify_question", "retrieve_docs")
workflow.add_edge("retrieve_docs", "generate_answer")
workflow.add_edge("generate_answer", "format_response")
workflow.add_edge("format_response", END)

# Set entry point
workflow.set_entry_point("classify_question")

# Compile
app = workflow.compile()
```

---

## 7. User Interface

### Web Interface (Primary)

**Layout**:
- Search bar at top (like Google)
- Answer panel with:
  - Main answer text
  - Source citations (clickable links)
  - Confidence indicator
  - Feedback buttons
- Sidebar: Recent questions, suggested topics
- Settings: Language, department filter

**Design**: Clean, minimal, fast (similar to Perplexity.ai)

---

### Slack Integration (P2)

**Commands**:
- `/ask [question]` - Get answer in Slack
- `/wiki search [keywords]` - Traditional search
- DM the bot directly

**Response Format**:
```
:white_check_mark: Answer found (High confidence)

To reset your VPN password:
1. Visit okta.company.com
2. Click "Forgot Password"
3. Check your email

:book: Sources:
• IT Support Wiki > VPN Guide (link)
• New Hire Onboarding Doc (link)

Was this helpful? :thumbsup: :thumbsdown:
```

---

## 8. Security & Privacy

### Data Security
- All data encrypted at rest (AES-256)
- TLS 1.3 for data in transit
- Vector embeddings stored separately from raw documents
- API keys in secure vault (AWS Secrets Manager)

### Access Control
- SSO required (no separate login)
- Row-level security in vector DB based on user permissions
- Audit log: who asked what, when
- PII detection: flag/redact sensitive info in answers

### Compliance
- GDPR: Users can request data deletion
- SOC 2: Audit logs, access controls
- Data retention: Queries stored 90 days, then anonymized

---

## 9. MVP Scope (First 8 Weeks)

### Must Have (P0)
✅ Natural language Q&A  
✅ Confluence + Google Docs ingestion  
✅ Citation with source links  
✅ Basic access control (SSO)  
✅ Web interface  
✅ Feedback buttons  

### Nice to Have (P1 - Post-MVP)
⏳ Conversation memory  
⏳ Multi-language support  
⏳ Slack integration  
⏳ Analytics dashboard  
⏳ GitHub wiki support  

### Future (P2)
🔮 Voice interface  
🔮 Mobile app  
🔮 Document summarization  
🔮 Auto-generate FAQs  

---

## 10. Development Timeline

| Week | Milestone | Deliverable |
|------|-----------|-------------|
| **1-2** | Setup & Architecture | Infrastructure, vector DB setup, auth |
| **3-4** | Document Ingestion | Confluence/Docs loaders, chunking, embedding pipeline |
| **5-6** | RAG Pipeline | LangChain retrieval, LLM integration, citation logic |
| **7** | UI & Integration | Web interface, SSO, basic styling |
| **8** | Testing & Launch | Load testing, security audit, beta launch |

**Team**: 2 backend engineers, 1 frontend engineer, 1 PM

---

## 11. Success Metrics

### Usage Metrics (Month 1)
- **Adoption**: 60% of employees try it
- **Daily Active Users**: 40%
- **Questions per User**: Average 3-5/day
- **Response Time**: <5 seconds for 95% of queries

### Quality Metrics
- **Answer Accuracy**: 80%+ (based on thumbs up/down)
- **Citation Rate**: 100% (every answer has source)
- **Confidence**: 70% marked "High confidence"
- **"Don't Know" Rate**: <10% (low enough to be useful)

### Business Impact (Month 3)
- **Time Saved**: 1.5 hours per employee per week
- **Documentation Views**: 3x increase (people follow citations)
- **Support Tickets**: 30% reduction (self-service)

---

## 12. Risks & Mitigation

| Risk | Impact | Mitigation |
|------|--------|-----------|
| **Hallucinated answers** | High | Use RAG (grounded in docs), low temperature, cite sources |
| **Outdated information** | Medium | Auto-sync every 6 hours, show last-updated date |
| **Privacy leaks** | Critical | Row-level security, audit logs, PII detection |
| **High LLM costs** | Medium | Cache common queries, use GPT-3.5 for simple questions |
| **Poor adoption** | High | Slack integration, training sessions, gamification |
| **Slow responses** | Medium | Use streaming, optimize retrieval, add caching |

---

## 13. Cost Estimate (Monthly)

| Item | Cost |
|------|------|
| **OpenAI API** (10K queries/day) | $800 |
| **Pinecone** (vector DB) | $70 |
| **AWS Hosting** (ECS + S3) | $200 |
| **Monitoring** (Datadog) | $100 |
| **Auth** (Okta/Auth0) | $150 |
| **Total** | **~$1,320/month** |

**Cost per Employee**: ~$1.32/month (for 1000 employees)  
**ROI**: If saves 1.5 hours/week per employee @ $50/hr = $300/month value

---

## 14. Launch Plan

### Week 1-2: Internal Alpha
- 10 team members test
- Fix critical bugs
- Gather initial feedback

### Week 3-4: Beta (50 users)
- One department (e.g., Engineering)
- Measure accuracy and adoption
- Iterate based on feedback

### Week 5: Company-wide Launch
- Announce in all-hands meeting
- Training videos and documentation
- Slack announcement with demo GIF
- Office hours for questions

### Post-Launch
- Weekly usage reports
- Monthly accuracy reviews
- Quarterly feature releases

---

## 15. Future Enhancements

### Phase 2 (Months 3-6)
- **Proactive Suggestions**: "You might also want to know..."
- **Document Summarization**: TLDR of long docs
- **Knowledge Gaps**: Alert admins about missing docs
- **Multi-modal**: Upload images, ask about diagrams

### Phase 3 (Months 6-12)
- **Agent Actions**: "Create a Jira ticket for me"
- **Scheduled Digests**: Daily summary of new docs
- **Team Wikis**: Department-specific assistants
- **Integration Hub**: Connect to all tools (Salesforce, Zendesk, etc.)

---

## 16. Appendix

### Sample Prompts for Testing
1. "How do I submit an expense report?"
2. "What's the company vacation policy?"
3. "Who do I contact about 401k questions?"
4. "Explain our API authentication flow"
5. "Where can I find the Q4 OKRs?"

### Technical Debt Considerations
- Plan for vector DB migration if scale exceeds 10M documents
- Implement A/B testing framework by Month 3
- Add observability for LangGraph workflow steps

### Dependencies
- IT team: Confluence API access, Okta integration
- Legal team: Data privacy review
- HR team: Approve HR document access levels

---

**Document Version**: 1.0  
**Last Updated**: October 2025  
**Owner**: Product Team  
**Next Review**: After MVP Launch