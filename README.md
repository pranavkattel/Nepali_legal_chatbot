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
ollama pull qwen3:4b           # Main LLM (recommended for speed)
ollama pull mxbai-embed-large  # Embedding model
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
    main.py                  # FastAPI application & API endpoints
    vector.py                # Document vectorization & RAG setup
    chat_db.py               # Chat history database manager
    voice_assistant.py       # Speech-to-text functionality
    kokoro_tts.py            # Text-to-speech engine
    requirements.txt         # Python dependencies
    document.pdf             # Legal document (Nepal Constitution)
    chat_history.db          # SQLite database for conversations
    new_db/                  # ChromaDB vector store
        chroma.sqlite3       # Vector database
 frontend/
    templates/
       index.html           # Main landing page
       conversation.html    # Chat interface
       conversation_new.html # Alternative chat UI
    static/
        css/
           style.css        # Main styles with Nepal theme
           conversation.css # Chat-specific styles
        js/
            script.js        # Main application logic
            conversation.js  # Chat functionality
            sw.js            # Service worker for PWA
 start.bat                    # Windows startup script
 run.bat                      # Windows run script
 restart_optimized.bat        # Optimized restart script
 README.md                    # This file
```

## Usage Guide

### Text-Based Interaction
1. **Ask a Question**: Type your legal question in the input box
2. **View Response**: Get AI-generated answers with source references
3. **Conversation Memory**: System remembers last 10 messages for context
4. **Manage Sessions**: Save, browse, rename, or delete conversations

### Voice Interaction
1. **Voice Input**: Click microphone button to record your question
2. **Voice Output**: Toggle TTS to hear responses automatically
3. **Voice Conversation Mode**: Hands-free interaction with automatic flow

## Sample Questions

Try these questions to explore the capabilities:

- "What are the fundamental rights guaranteed in Nepal's Constitution?"
- "Explain the right to equality in Nepal"
- "What is the penalty for marijuana possession in Nepal?"
- "How does the citizenship process work in Nepal?"
- "What are the requirements for registering a business in Nepal?"
- "How does the court system work in Nepal?"
- "What is the role of the President in Nepal?"
- "Explain the federal structure of Nepal"

## API Endpoints

### Core Endpoints
- `GET /` - Main landing page
- `GET /conversation` - Interactive conversation interface
- `POST /api/ask` - Submit a legal question
- `POST /api/ask/stream` - Stream responses in real-time

### Chat History Endpoints
- `POST /api/sessions` - Create new chat session
- `GET /api/sessions` - Get all sessions
- `GET /api/sessions/{session_id}/messages` - Get session messages
- `PUT /api/sessions/{session_id}` - Update session title
- `DELETE /api/sessions/{session_id}` - Delete session
- `GET /api/search` - Search messages

### Voice Assistant Endpoints
- `POST /api/voice/start-recording` - Start voice recording
- `POST /api/voice/stop-recording` - Stop and transcribe
- `POST /api/voice/speak` - Convert text to speech
- `POST /api/voice/tts/toggle` - Toggle TTS on/off
- `GET /api/voice/status` - Get voice assistant status

### System Endpoints
- `GET /api/health` - Health check
- `GET /api/debug` - Debug information
- `GET /api/info` - API information

## Configuration

### Memory System
- Default: Remembers last 10 messages
- Configurable via `/api/config/memory` endpoint
- Adjust `MEMORY_SIZE` and `MAX_CONTEXT_LENGTH` in environment variables

### Environment Variables
Create a `.env` file in the backend directory:
```env
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=qwen3:4b
EMBEDDING_MODEL=mxbai-embed-large
MEMORY_SIZE=10
MAX_CONTEXT_LENGTH=300
```

## Development

### Running Tests
```bash
python backend/test_memory.py
python backend/test_e2e_memory.py
python backend/test_flow.py
```

### Adding New Documents
1. Place PDF in `backend/` directory
2. Update `vector.py` with document path
3. Run `python vector.py` to rebuild index
4. Restart application

## Troubleshooting

### Ollama Connection Issues
```bash
# Check if Ollama is running
ollama list

# Restart Ollama (Windows: system tray, Linux/Mac: terminal)
```

### Vector Database Issues
```bash
# Rebuild vector database
cd backend
rm -rf new_db/
python vector.py
```

### Voice Features Not Working
```bash
# Windows: Reinstall PyAudio
pip uninstall pyaudio
pip install pipwin
pipwin install pyaudio
```

## Legal Disclaimer

**IMPORTANT**: This application provides legal information for educational purposes only. It is NOT a substitute for professional legal advice. For specific legal matters, always consult with a qualified lawyer licensed to practice in Nepal.

## Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

## License

This project is licensed under the MIT License.

## Acknowledgments

- Nepal Constitution and legal framework
- Ollama team for local LLM inference
- LangChain for AI integration
- FastAPI for the excellent web framework
- All contributors to open-source legal document digitization

---

**Made with love for Nepal**

*Building technology to make legal information accessible to all Nepali citizens.*

**Project Repository**: [github.com/pranavkattel/Nepali_legal_chatbot](https://github.com/pranavkattel/Nepali_legal_chatbot)

**Version**: 1.0.0
