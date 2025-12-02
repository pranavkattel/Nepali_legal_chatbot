# Nepal Legal Assistant 

A comprehensive, AI-powered legal assistant for Nepal's Constitution and legal framework. Built with FastAPI backend, featuring advanced conversation memory, voice interaction, and a stunning Nepal-themed frontend.

## Features

### Core Features
- **AI-Powered Legal Assistance**: Get intelligent answers about Nepal's Constitution and laws using Qwen 3 4B model
- **Conversation Mode**: Engage in natural, context-aware conversations with memory of previous interactions
- **Smart Memory System**: Remembers last 10 messages (configurable) to provide contextual responses
- **Chat History**: Save, browse, search, and manage multiple conversation sessions
- **Vector-Based Search**: Advanced RAG (Retrieval-Augmented Generation) using ChromaDB for accurate legal document retrieval
- **Source References**: View exact legal document excerpts supporting each answer

### Voice & Audio Features
- **Voice Input**: Record questions using speech-to-text (Faster Whisper)
- **Text-to-Speech**: Listen to responses with Kokoro TTS engine
- **Full Voice Conversation Mode**: Hands-free interaction with automatic speech recognition and response playback
- **Multiple Voice Options**: Choose from various TTS voices
- **Voice Control**: Start, stop, and manage voice recordings and playback

### User Experience
- **Beautiful Nepal Theme**: Inspired by Nepal's mountains, flag colors, and cultural elements
- **Bilingual Support**: English and Nepali language support with Devanagari fonts
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Fast Performance**: Optimized async processing, caching, and connection pooling
- **Modern UI**: Clean, intuitive interface with smooth animations

## Tech Stack

### Backend
- **FastAPI**: High-performance async web framework
- **LangChain**: AI/LLM integration and orchestration
- **Ollama**: Local LLM inference (Qwen 3 4B model)
- **ChromaDB**: Vector database for semantic document search
- **PyPDF2**: PDF document processing and text extraction
- **Faster Whisper**: Speech-to-text transcription
- **Kokoro TTS**: Text-to-speech synthesis
- **SQLite**: Chat history and session management
- **Pydantic**: Data validation and settings management

### Frontend
- **HTML5/CSS3**: Modern web standards with CSS Grid and Flexbox
- **JavaScript (ES6+)**: Async/await, modules, and modern APIs
- **Font Awesome**: Comprehensive icon library
- **Google Fonts**: Noto Sans Devanagari & Inter typography
- **Service Worker**: Progressive Web App capabilities

### AI/ML Models
- **Qwen 3 4B**: Main language model (optimized for speed and accuracy)
- **mxbai-embed-large**: Embedding model for document vectorization
- **Faster Whisper**: Efficient speech recognition model
- **Kokoro TTS**: Neural text-to-speech engine

## Quick Start

### Prerequisites
- **Python 3.8+** (Python 3.11 recommended)
- **Ollama** installed and running
- **Git** for version control
- **PyAudio** dependencies (for voice features on Windows)
- At least **8GB RAM** for optimal performance

### Installation

#### Step 1: Clone the Repository
```bash
git clone https://github.com/pranavkattel/Nepali_legal_chatbot.git
cd nepali_legal_app
```

#### Step 2: Install Ollama and Models
```bash
# Install Ollama from https://ollama.ai
# Then pull required models:
ollama pull qwen3:4b # Main LLM (recommended for speed)
ollama pull mxbai-embed-large # Embedding model
```

#### Step 3: Setup Python Environment
```bash
# Create virtual environment (recommended)
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
cd backend
pip install -r requirements.txt
```

#### Step 4: Setup Voice Features (Optional)
```bash
# Windows: Install PyAudio
pip install pipwin
pipwin install pyaudio

# macOS:
brew install portaudio
pip install pyaudio

# Linux:
sudo apt-get install portaudio19-dev
pip install pyaudio
```

#### Step 5: Prepare Legal Documents
- Place your PDF legal documents in the `backend/` directory
- The default document is `document.pdf` (Nepal Constitution)
- Update `pdf_file` path in `vector.py` if using different documents

#### Step 6: Initialize Vector Database
```bash
# Run vector.py to create the ChromaDB index
python vector.py
```

#### Step 7: Run the Application
```bash
# Start the FastAPI server
python main.py

# Or use uvicorn directly:
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

#### Step 8: Access the Application
Open your browser and navigate to:
```
http://localhost:8000
```

### Quick Start Scripts
Use the provided batch files for easy startup (Windows):
- `start.bat` - Normal startup
- `run.bat` - Standard run script
- `restart_optimized.bat` - Restart with optimizations

## Project Structure

```
nepali_legal_app/
 backend/
 main.py # FastAPI application & API endpoints
 vector.py # Document vectorization & RAG setup
 chat_db.py # Chat history database manager
 voice_assistant.py # Speech-to-text functionality
 kokoro_tts.py # Text-to-speech engine
 requirements.txt # Python dependencies
 document.pdf # Legal document (Nepal Constitution)
 chat_history.db # SQLite database for conversations
 test_*.py # Test files for memory & flow
 new_db/ # ChromaDB vector store
 chroma.sqlite3 # Vector database
 frontend/
 templates/
 index.html # Main landing page
 conversation.html # Chat interface
 conversation_new.html # Alternative chat UI
 static/
 css/
 style.css # Main styles with Nepal theme
 conversation.css # Chat-specific styles
 js/
 script.js # Main application logic
 conversation.js # Chat functionality
 sw.js # Service worker for PWA
 new_db/ # Duplicate vector DB (for backup)
 start.bat # Windows startup script
 run.bat # Windows run script
 restart_optimized.bat # Optimized restart script
 setup.py # Python package setup
 README.md # This file
```

## Configuration

### Environment Variables
Create a `.env` file in the backend directory:

```env
# Ollama Configuration
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=qwen3:4b
EMBEDDING_MODEL=mxbai-embed-large

# Application Configuration
APP_HOST=0.0.0.0
APP_PORT=8000
DEBUG=False

# Memory Configuration
MEMORY_SIZE=10 # Number of recent messages to remember
MAX_CONTEXT_LENGTH=300 # Max characters per message in context

# Document Configuration
PDF_CHUNK_SIZE=1000 # Chunk size for document splitting
PDF_CHUNK_OVERLAP=200 # Overlap between chunks
VECTOR_DB_PATH=./new_db # Path to ChromaDB storage

# Voice Configuration
TTS_ENABLED=True # Enable/disable text-to-speech
DEFAULT_TTS_VOICE=af_sarah # Default Kokoro TTS voice
```

### Ollama Models
The application uses these Ollama models:

| Model | Purpose | Size | Speed |
|-------|---------|------|-------|
| **qwen3:4b** | Main LLM for answering questions | 4B params | Fast |
| **mxbai-embed-large** | Document embedding & retrieval | 335M params | Fast |

### Memory System Configuration
The conversation memory system can be configured via API:

```python
# Default configuration
MEMORY_SIZE = 10 # Remember last 10 messages
MAX_CONTEXT_LENGTH = 300 # Max 300 chars per message

# Adjust via API endpoint:
POST /api/config/memory
{
 "memory_size": 15, # Increase to 15 messages
 "max_context_length": 500 # Increase to 500 chars
}
```

### Voice Configuration
Configure voice features in the application:

```python
# Available TTS voices (Kokoro TTS)
- af_sarah # American Female (Sarah)
- af_nicole # American Female (Nicole)
- am_adam # American Male (Adam)
- am_michael # American Male (Michael)
- bf_emma # British Female (Emma)
- bf_isabella # British Female (Isabella)
```

## API Endpoints

### Core Endpoints

#### `GET /`
Main landing page with application overview.

#### `GET /conversation`
Interactive conversation mode interface.

#### `POST /api/ask`
Submit a legal question and get an AI-powered answer.

**Request Body:**
```json
{
 "question": "What are the fundamental rights in Nepal?",
 "session_id": "optional-session-id"
}
```

**Response:**
```json
{
 "question": "What are the fundamental rights in Nepal?",
 "answer": "According to Nepal's Constitution...",
 "sources": [
 {
 "id": 1,
 "chunk_id": "chunk_123",
 "source": "Nepal Constitution Article 16-46",
 "preview": "Part 3 deals with Fundamental Rights..."
 }
 ],
 "success": true,
 "session_id": "uuid-session-id"
}
```

#### `POST /api/ask/stream`
Stream responses token-by-token for real-time interaction.

### Chat History Endpoints

#### `POST /api/sessions`
Create a new chat session.

**Request Body:**
```json
{
 "title": "Constitutional Rights Discussion"
}
```

#### `GET /api/sessions`
Get all chat sessions with metadata.

**Response:**
```json
{
 "sessions": [
 {
 "id": "session-uuid",
 "title": "Constitutional Rights Discussion",
 "created_at": "2025-12-02T10:30:00",
 "updated_at": "2025-12-02T11:45:00",
 "message_count": 12
 }
 ]
}
```

#### `GET /api/sessions/{session_id}/messages`
Get all messages from a specific session.

#### `GET /api/sessions/{session_id}/memory`
Get recent messages for context (configurable limit).

**Parameters:**
- `limit`: Number of recent messages (default: 10)

#### `PUT /api/sessions/{session_id}`
Update session title.

**Request Body:**
```json
{
 "title": "New Session Title"
}
```

#### `DELETE /api/sessions/{session_id}`
Delete a chat session and all its messages.

#### `GET /api/search`
Search messages across all sessions.

**Parameters:**
- `q`: Search query
- `limit`: Max results (default: 20)

### Voice Assistant Endpoints

#### `POST /api/voice/start-recording`
Start voice recording for speech-to-text.

**Response:**
```json
{
 "success": true,
 "message": "Voice recording started",
 "recording": true
}
```

#### `POST /api/voice/stop-recording`
Stop recording and get transcribed text.

**Response:**
```json
{
 "success": true,
 "message": "Voice recording stopped and transcribed",
 "recording": false,
 "text": "What are the citizenship provisions?"
}
```

#### `POST /api/voice/speak`
Convert text to speech using Kokoro TTS.

**Request Body:**
```json
{
 "text": "According to Nepal's Constitution..."
}
```

#### `POST /api/voice/tts/toggle`
Toggle TTS on/off.

**Response:**
```json
{
 "success": true,
 "enabled": true,
 "message": "TTS enabled"
}
```

#### `POST /api/voice/tts/stop`
Stop current TTS playback.

#### `GET /api/voice/tts/voices`
Get available TTS voices.

**Response:**
```json
{
 "voices": ["af_sarah", "af_nicole", "am_adam", "am_michael"],
 "current_voice": "af_sarah",
 "success": true
}
```

#### `POST /api/voice/tts/voice`
Set TTS voice.

**Request Body:**
```json
{
 "voice": "af_sarah"
}
```

#### `GET /api/voice/status`
Get voice assistant status.

**Response:**
```json
{
 "available": true,
 "recording": false,
 "tts_available": true,
 "tts_enabled": true,
 "tts_speaking": false,
 "stt_available": true
}
```

#### `GET /api/voice/transcription-stream`
Server-Sent Events (SSE) endpoint for real-time transcription updates.

### Conversation Mode Endpoints

#### `POST /api/conversation/voice`
Start complete voice conversation flow (record transcribe answer speak).

#### `POST /api/conversation/process`
Process recorded voice and return complete response with auto-TTS.

#### `POST /api/conversation/stop`
Stop conversation mode and cleanup resources.

### Configuration Endpoints

#### `GET /api/config/memory`
Get current memory configuration.

**Response:**
```json
{
 "memory_size": 10,
 "max_context_length": 300,
 "description": "Remembers last 10 messages, up to 300 characters each"
}
```

#### `POST /api/config/memory`
Update memory configuration.

**Request Body:**
```json
{
 "memory_size": 15,
 "max_context_length": 500
}
```

### System Endpoints

#### `GET /api/health`
Health check with detailed status.

**Response:**
```json
{
 "status": "healthy",
 "message": "Nepal Legal Assistant API is running",
 "qa_chain": "initialized",
 "timestamp": 1701518400.123
}
```

#### `GET /api/debug`
Debug information about system status.

#### `GET /api/info`
Get API information and features.

## Usage Guide

### Text-Based Interaction

1. **Ask a Question**
 - Navigate to the conversation page
 - Type your legal question in the input box
 - Click "Send" or press Enter
 - View the AI-generated answer with source references

2. **Conversation Memory**
 - The system remembers your last 10 messages by default
 - Ask follow-up questions naturally
 - Context is automatically maintained across the conversation

3. **Manage Chat Sessions**
 - View all past conversations in the sidebar
 - Click on a session to resume
 - Rename sessions by clicking the edit icon
 - Delete sessions you no longer need
 - Search across all messages using the search feature

### Voice Interaction

1. **Voice Input**
 - Click the microphone button to start recording
 - Speak your question clearly
 - Click again to stop recording
 - The system transcribes and processes your question

2. **Voice Output**
 - Toggle TTS on/off using the speaker button
 - Responses are automatically spoken when TTS is enabled
 - Select different voices from the settings
 - Stop playback at any time using the stop button

3. **Full Voice Conversation Mode**
 - Click "Start Voice Conversation" for hands-free mode
 - System records transcribes answers speaks automatically
 - Perfect for accessibility or multitasking
 - Click "Stop Conversation" to exit

### Advanced Features

1. **Memory Configuration**
 - Adjust how many messages to remember (1-50)
 - Set max context length per message (50-1000 chars)
 - Changes take effect immediately
 - Access via `/api/config/memory` endpoint

2. **Search Conversations**
 - Use the search bar to find specific topics
 - Search across all sessions and messages
 - Results highlight matching text
 - Jump directly to relevant conversations

3. **Source Verification**
 - Each answer includes source references
 - Click on sources to see exact document excerpts
 - Verify information against original legal texts
 - Track which articles/sections were used

## Sample Questions

Try these questions to explore the capabilities:

### Constitutional Rights
- "What are the fundamental rights guaranteed in Nepal's Constitution?"
- "Explain the right to equality in Nepal"
- "What rights do children have in Nepal?"

### Legal Provisions
- "What is the penalty for marijuana possession in Nepal?"
- "How does the citizenship process work in Nepal?"
- "What are the requirements for registering a business in Nepal?"

### Government Structure
- "How does the court system work in Nepal?"
- "What is the role of the President in Nepal?"
- "Explain the federal structure of Nepal"

### Specific Articles
- "What does Article 16 of Nepal Constitution say?"
- "Explain the directive principles in Part 4"
- "What are the provisions for fundamental rights?"

### Follow-up Questions
- "Can you elaborate on that?"
- "What about exceptions to this rule?"
- "Are there any recent amendments?"

## Nepal Theme Elements

The design incorporates authentic Nepal-inspired elements:

### Visual Design
- **Colors**: Nepal flag colors (crimson red #DC143C, blue #003893, white)
- **Typography**: 
 - Noto Sans Devanagari for Nepali text
 - Inter for English text
 - Professional legal document styling
- **Visual Elements**: 
 - Mountain silhouettes inspired by the Himalayas
 - Stars representing Nepal's flag
 - Gradient overlays with national colors
 - Sunrise/sunset themes

### Cultural Integration
- **Bilingual Support**: Seamless English and Nepali language switching
- **Legal Symbolism**: Traditional scales of justice with modern Nepal aesthetics
- **Respectful Design**: Honors Nepal's legal heritage and cultural identity
- **Accessibility**: High contrast ratios and readable fonts

## Architecture

### System Architecture

```

 Browser 
 (Frontend) 

 HTTP/WebSocket
 

 FastAPI Backend 
 
 main.py 
 - API Routes 
 - Request 
 Handling 
 
 
 
 
 Chat DB Vector 
 Manager Store 
 
 

 
 
 
 
 
 Ollama Whisper Kokoro 
 LLM STT TTS 
 
```

### Data Flow

1. **Text Query Flow**
 ```
 User Input FastAPI Chat DB (save) Vector Retrieval 
 LangChain + Ollama Response Generation Chat DB (save) 
 User
 ```

2. **Voice Query Flow**
 ```
 Voice Recording Whisper STT Text Query Flow 
 Kokoro TTS Audio Output
 ```

3. **Memory Context Flow**
 ```
 New Question Retrieve Recent Messages Format Context 
 Append to Query LLM Processing Contextual Response
 ```

### Key Components

#### LegalAssistant Class
- Manages QA chain setup
- Handles async question processing
- Implements response caching
- Manages conversation context

#### Chat History System
- SQLite database for persistence
- Session management
- Message threading
- Search functionality

#### Vector Store (RAG)
- ChromaDB for semantic search
- Document chunking and embedding
- Similarity-based retrieval
- Source attribution

#### Voice System
- Faster Whisper for STT
- Kokoro TTS for speech synthesis
- Audio streaming and management
- Voice configuration

## Development

### Running Tests
```bash
# Test conversation memory
python backend/test_memory.py

# Test end-to-end memory flow
python backend/test_e2e_memory.py

# Test final memory implementation
python backend/test_final_memory.py

# Test complete conversation flow
python backend/test_flow.py
```

### Development Mode
```bash
# Run with auto-reload
uvicorn main:app --reload --host 0.0.0.0 --port 8000

# Run with debug logging
DEBUG=True python main.py
```

### Adding New Legal Documents
1. Place PDF in `backend/` directory
2. Update `vector.py` with document path
3. Run `python vector.py` to rebuild index
4. Restart the application

### Customizing the AI Model
```python
# In main.py, modify LLM setup:
self.llm = OllamaLLM(
 model="qwen3:4b", # Change model
 temperature=0.1, # Adjust creativity
 num_ctx=2048, # Context window size
)
```

### Troubleshooting

#### Ollama Connection Issues
```bash
# Check if Ollama is running
ollama list

# Restart Ollama service
# Windows: Restart from system tray
# Linux/Mac: killall ollama && ollama serve
```

#### Vector Database Issues
```bash
# Rebuild vector database
cd backend
rm -rf new_db/
python vector.py
```

#### Voice Features Not Working
```bash
# Windows: Reinstall PyAudio
pip uninstall pyaudio
pip install pipwin
pipwin install pyaudio

# Linux: Install portaudio
sudo apt-get install portaudio19-dev
pip install pyaudio
```

#### Memory/Performance Issues
```python
# Reduce memory usage in main.py:
MEMORY_SIZE = 5 # Reduce from 10
num_ctx = 1024 # Reduce context window
```

## Contributing

We welcome contributions to improve the Nepal Legal Assistant! Here's how you can help:

### Getting Started
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Make your changes
4. Test thoroughly
5. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
6. Push to the branch (`git push origin feature/AmazingFeature`)
7. Open a Pull Request

### Contribution Guidelines
- **Code Style**: Follow PEP 8 for Python code
- **Documentation**: Update README and docstrings
- **Testing**: Add tests for new features
- **Commits**: Write clear, descriptive commit messages
- **PRs**: Provide detailed description of changes

### Areas for Contribution
- **Localization**: Add more Nepali translations
- **Legal Documents**: Expand document coverage
- **UI/UX**: Improve interface and accessibility
- **Voice**: Enhance voice recognition and TTS
- **AI**: Improve prompt engineering and responses
- **Mobile**: Better mobile experience
- **Testing**: Add unit and integration tests
- **Documentation**: Improve guides and examples

## Performance Optimization

### Current Optimizations
- **Response Caching**: Frequently asked questions cached
- **Connection Pooling**: Persistent Ollama connections
- **Async Processing**: Non-blocking I/O operations
- **Memory Management**: Limited context window
- **Vector Search**: Fast ChromaDB retrieval
- **Lazy Loading**: Components loaded on demand

### Performance Metrics
- Average response time: 2-5 seconds
- Memory usage: ~2-4GB RAM
- Concurrent users: Up to 10 users
- Vector search: <100ms
- STT processing: <2 seconds per query

### Scaling Recommendations
- Use Redis for distributed caching
- Deploy with Gunicorn workers
- Implement load balancing
- Use GPU acceleration for LLM
- Add CDN for static assets

## Security Considerations

### Current Security Measures
- **Input Validation**: All inputs sanitized
- **CORS Configuration**: Controlled origin access
- **SQL Injection Prevention**: Parameterized queries
- **File Upload**: No direct file uploads
- **Error Handling**: Generic error messages

### Recommendations for Production
- Enable HTTPS/TLS
- Add rate limiting
- Implement authentication
- Use environment variables for secrets
- Regular security audits
- Keep dependencies updated

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

### MIT License Summary
- Commercial use
- Modification
- Distribution
- Private use
- Liability
- Warranty

## Acknowledgments

- Nepal Constitution and legal framework
- Ollama team for local LLM inference
- LangChain for AI integration
- FastAPI for the excellent web framework
- All contributors to open-source legal document digitization

---

**Made with for Nepal** 

*Building technology to make legal information accessible to all Nepali citizens.*
#   N e p a l i _ l e g a l _ c h a t b o t 
 
 

## Legal Disclaimer

**IMPORTANT NOTICE**: This application provides legal information for educational and informational purposes only. It is NOT a substitute for professional legal advice, legal representation, or legal services.

### Key Points
- **Educational Tool**: Designed to help users understand Nepal's legal framework
- **Not Legal Advice**: Do not rely on this for legal decisions
- **Consult Professionals**: Always seek qualified legal counsel for specific matters
- **Information Only**: Content may not reflect latest legal amendments
- **No Liability**: Developers assume no responsibility for decisions based on this tool

### When to Consult a Lawyer
- Personal legal matters or disputes
- Business legal requirements
- Court proceedings or litigation
- Contract review and drafting
- Property or family law matters
- Any situation requiring legal representation

**For professional legal assistance, contact a qualified lawyer licensed to practice in Nepal.**


## Support & Contact

### Getting Help
- **Documentation**: Check this README and inline code comments
- **Issues**: Report bugs via [GitHub Issues](https://github.com/pranavkattel/Nepali_legal_chatbot/issues)
- **Discussions**: Join discussions on GitHub
- **Email**: Contact repository maintainers

### Reporting Issues
When reporting issues, please include:
1. Operating system and version
2. Python version
3. Error messages and logs
4. Steps to reproduce
5. Expected vs actual behavior

### Feature Requests
We welcome feature requests! Please:
1. Check existing issues first
2. Describe the feature clearly
3. Explain the use case
4. Provide examples if possible


## Roadmap

### Upcoming Features
- [ ] Multi-language support (Nepali, English, Hindi)
- [ ] Advanced legal document analysis
- [ ] Case law integration
- [ ] Legal form templates
- [ ] Mobile applications (iOS/Android)
- [ ] API access tokens
- [ ] User authentication system
- [ ] Collaborative annotations
- [ ] Export conversation history
- [ ] Integration with legal databases

### Future Enhancements
- [ ] Real-time collaborative sessions
- [ ] Advanced semantic search
- [ ] Document comparison tools
- [ ] Legal timeline visualization
- [ ] Citation management
- [ ] Custom document upload
- [ ] Multi-tenant support
- [ ] Analytics dashboard

