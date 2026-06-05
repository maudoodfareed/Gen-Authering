#  Gen-Authering Publication Generator - Production System


## 🏗️ System Architecture

```mermaid
graph TB
    UI[Streamlit UI] --> Coordinator[LangGraph Coordinator]
    
    Coordinator --> RepoAgent[Repository Agent]
    Coordinator --> AnalyzerAgent[Analysis Agent] 
    Coordinator --> WriterAgent[Writer Agent]
    Coordinator --> PDFAgent[PDF Agent]
    Coordinator --> EvaluatorAgent[Evaluator Agent]
    
    RepoAgent --> GitTool[Git Tool]
    AnalyzerAgent --> StaticAnalysis[Static Analysis]
    WriterAgent --> GroqLLM[Groq LLM API]
    PDFAgent --> PDFTool[PDF Generator]
    EvaluatorAgent --> TextStats[Text Statistics]
    
    GitTool --> Validation[Input Validation]
    GroqLLM --> CircuitBreaker[Circuit Breaker]
    
    Coordinator --> Logging[Audit Logging]
    Coordinator --> Monitoring[Health Monitoring]
    
    subgraph "Security Layer"
        Validation
        RateLimit[Rate Limiting]
        Sanitization[Input Sanitization]
    end
    
    subgraph "Resilience Layer" 
        CircuitBreaker
        RetryLogic[Retry Logic]
        Timeouts[Timeout Handling]
    end
```

## 🚀 Quick Start

### Prerequisites


   

2. **Set up Python environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Configure environment:**
   ```bash
   cp .env.example .env
   
   ```

4. **Run the application:**
   ```bash
   streamlit run streamlit_app.py
   ```

5. **Access the interface:**
   Open http://localhost:8501 in your browser

## 🛠️ Agent Architecture

### Core Agents

| Agent | Responsibility | Key Features |
|-------|---------------|--------------|
| **Repository Agent** | Clone and scan GitHub repos | SSL validation, size limits, file filtering |
| **Analysis Agent** | Extract code metrics and structure | AST parsing, security scanning, metadata extraction |
| **Writer Agent** | Generate research content | Multi-model fallback, content validation, academic formatting |
| **PDF Agent** | Convert to publication format | Professional layouts, error handling, format validation |  
| **Evaluator Agent** | Quality assessment | Readability metrics, content analysis, scoring |


## 🔒 Security Features

### Input Validation & Sanitization
- **URL Validation**: GitHub HTTPS URLs only, suspicious pattern detection
- **Content Sanitization**: XSS prevention, script tag removal, size limits
- **File Path Security**: Directory traversal prevention, extension whitelisting

### Rate Limiting & Access Control  
- **API Rate Limits**: Configurable per-hour limits for LLM calls
- **Circuit Breakers**: Automatic failure detection and recovery
- **Audit Logging**: Security event tracking with structured JSON logs

### Secure Configuration
- **Environment Isolation**: Separate configs for dev/staging/production
- **Credential Management**: Secure API key handling, secret rotation support
- **SSL/TLS**: HTTPS enforcement, certificate validation

## 📈 Monitoring & Observability

### Health Monitoring
- **Application Health**: `/health` endpoint with component status
- **Agent Status**: Individual agent health and performance metrics  
- **Resource Usage**: Memory, CPU, and API quota monitoring

### Logging & Auditing
- **Structured Logging**: JSON format with correlation IDs
- **Security Auditing**: Failed validation attempts, rate limit violations
- **Performance Tracking**: Response times, error rates, throughput
