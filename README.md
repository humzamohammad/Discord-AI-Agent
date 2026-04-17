## Overview

Discord AI agent that combines cutting-edge language model capabilities with practical tools for real-time information retrieval and conversation.

## Features

**Tools**:
- `get_weather` - Real-time weather information for any location
- `web_search` - Google AI-powered search with advanced query support
- `clock` - Current date and time retrieval  
- `calculate` - Mathematical expression evaluation with math functions
- `search_chat_history` - Advanced conversation search with boolean operators
- `read_webpage` - Web content extraction using Trafilatura + BeautifulSoup

**Context Awareness**:
- Contextual awareness - Maintains conversation history and thread context
- File attachment processing - Reads and processes `message.txt` attachments
- Reply chain tracking - Understands message replies and references
- Thread-aware responses - Responds when mentioned in threads
- Message splitting - Automatically handles Discord's 2000-character limit

---