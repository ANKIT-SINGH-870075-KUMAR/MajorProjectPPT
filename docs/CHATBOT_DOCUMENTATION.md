# E-Book Creator Chatbot - Technical Documentation

## Overview
The E-Book Creator Chatbot is an AI-powered virtual assistant that helps users discover books, find recommendations, explore categories, learn about writers, and get word meanings. It uses Google Gemini AI for natural language processing and provides responses in a visually appealing card-based format.

---

## Architecture

### Backend (Node.js/Express)
- **File**: `backend/controllers/chatbotController.js`
- **Routes**: `backend/routes/chatbotRoutes.js`
- **AI Service**: Google Gemini (`@google/genai`)
- **Authentication**: Public (no auth required)

### Frontend (React)
- **File**: `frontend/ebookCreator_frontend/src/components/chatbot/Chatbot.jsx`
- **API Integration**: Axios with interceptors
- **UI Library**: Tailwind CSS + Lucide React icons

---

## Backend API Endpoints

### 1. POST /api/chatbot/message
**Main endpoint for all chatbot interactions**

Request:
```json
{
  "message": "Recommend me some books"
}
```

Response:
```json
{
  "response": "Here are some book recommendations...",
  "intent": "book_recommendation",
  "timestamp": "2026-04-16T00:00:00.000Z"
}
```

### 2. GET /api/chatbot/capabilities
Returns chatbot capabilities and database stats.

### 3. POST /api/chatbot/recommend
Structured book recommendations.
```json
{
  "type": "top_rated|category|writer|recent",
  "category": "fiction", // optional
  "writerName": "John", // optional
  "limit": 10
}
```

### 4. POST /api/chatbot/meaning
Get word definitions.
```json
{
  "word": "serendipity"
}
```

### 5. POST /api/chatbot/quiz
Generate quizzes.
```json
{
  "topic": "books",
  "count": 5
}
```

### 6. GET /api/chatbot/top-writers
Returns top writers by rating and book count.

### 7. GET /api/chatbot/categories
Returns all available book categories.

---

## Intent Detection (Backend)

The `determineIntent()` function analyzes user messages to identify the intent:

| Intent | Keywords | Handler |
|--------|----------|---------|
| `word_meaning` | meaning, define, dictionary, what does, what is | handleWordMeaning |
| `book_recommendation` | recommend, suggest, best, top | handleBookRecommendation |
| `category_books` | category, genre | handleBookRecommendation |
| `writer_books` | writer, author, best writer, top writer | handleBookRecommendation |
| `quiz` | quiz, test, question | handleQuiz |
| `help` | help, what can you do, commands | handleHelp |
| `greeting` | hello, hi, hey | handleGreeting |
| `thanks` | thank, thanks | handleThanks |

---

## Context Building

The `buildContext()` function constructs a database context by:
1. Fetching all published books (max 100)
2. Extracting unique categories
3. Calculating top-rated books
4. Computing top writers by average rating

---

## Frontend Flow

### 1. Component State
```javascript
const [isOpen, setIsOpen] = useState(false);        // Chat window toggle
const [messages, setMessages] = useState([]);       // Message history
const [input, setInput] = useState("");            // User input
const [isLoading, setIsLoading] = useState(false); // Loading state
```

### 2. Message Types
- `welcome` - Initial welcome card with quick actions
- `user` - User's message (right-aligned, purple gradient)
- `assistant` - AI response with type (books, writers, quiz, etc.)

### 3. Message Type Detection
```javascript
const determineMessageType = (content) => {
  // Returns: 'books', 'top_rated_books', 'writers', 'quiz', 'categories', 'meaning', 'general'
}
```

### 4. Response Parsing
- **Books**: `parseBookResponse()` extracts title and author
- **Writers**: `parseWritersResponse()` extracts name, book count, notable book

---

## UI Components

### 1. Welcome Card
- Gradient header with bot icon
- Title and subtitle
- Description text
- 4 Quick Action buttons (purple theme)
- 2 Explore More buttons (gray theme)

### 2. Quick Actions
| Action | Prompt | Icon |
|--------|--------|------|
| Recommend books | "Recommend me some books" | BookOpen |
| Top rated | "Show me top rated books" | Star |
| Best writers | "Who are the best writers" | PenTool |
| Categories | "What categories are available" | Library |

### 3. Explore More
| Action | Prompt | Icon |
|--------|--------|------|
| Fun Quizzes | "Give me a quiz" | FileQuestion |
| Word Meaning | "What is the meaning of book" | BookOpen |

### 4. Message Card Design
Each assistant message displays as a card with:
- Header: Icon + Type-specific title with gradient background
- Body: Parsed content in beautiful cards OR raw text
- Footer: "Need more help?" with "Ask more →" button

### 5. Book Card Design
- Number badge (purple)
- Book title (bold)
- Author name with pen icon
- Book icon on right (purple gradient)

### 6. Writer Card Design
- Number badge (rose/pink)
- Writer name (bold)
- Book count badge (rose)
- Notable book title
- Pen icon on right (rose gradient)

---

## Color Scheme

| Message Type | Gradient | Icon |
|--------------|----------|------|
| Books | violet → purple | BookOpen |
| Top Rated | yellow → orange | Star |
| Writers | rose → pink | PenTool |
| Quiz | green → emerald | FileQuestion |
| Categories | blue → indigo | Library |
| Meaning | cyan → blue | PenTool |
| General | violet → purple | Bot |

---

## Data Flow

```
User clicks quick action
        ↓
Input set to prompt
        ↓
Form submitted (onSubmit)
        ↓
sendMessage() called
        ↓
API POST to /api/chatbot/message
        ↓
Backend: Intent detection + AI processing
        ↓
Response received
        ↓
determineMessageType() identifies type
        ↓
Message added to state with type
        ↓
renderMessage() renders appropriate card
        ↓
User sees beautiful formatted response
```

---

## Error Handling

1. **Network Errors**: "Sorry, I encountered an error. Please try again."
2. **API Key Issues**: "AI service configuration error. Please contact support."
3. **Quota Exceeded**: "AI service quota exceeded. Please try again later."
4. **Connection Issues**: "Unable to connect to AI service. Please check your connection."

---

## Environment Variables

### Backend (.env)
```
GEMINI_API_KEY=AIzaSy...
```

---

## Dependencies

### Backend
```json
{
  "@google/genai": "^0.2.0",
  "express": "^4.18.2",
  "mongoose": "^8.0.0"
}
```

### Frontend
```json
{
  "axios": "^1.6.0",
  "lucide-react": "^0.294.0",
  "react": "^18.2.0"
}
```

---

## File Structure

```
EBOOKCREATOR/
├── backend/
│   ├── controllers/
│   │   └── chatbotController.js    # Main chatbot logic
│   ├── routes/
│   │   └── chatbotRoutes.js         # API routes
│   ├── models/
│   │   ├── Book.js                  # Book model
│   │   ├── User.js                  # User model
│   │   └── BookReview.js            # Review model
│   └── .env                         # Environment variables
│
└── frontend/
    └── ebookCreator_frontend/
        └── src/
            ├── components/
            │   └── chatbot/
            │       └── Chatbot.jsx  # React component
            └── Utils/
                └── apiPaths.js      # API endpoints
```

---

## Testing Examples

### Test Book Recommendations
```
Input: "Recommend me some books"
Expected: Books displayed in card format with titles and authors

Input: "Show me top rated books"
Expected: Top Rated Books card with rating badge
```

### Test Writers
```
Input: "Who are the best writers"
Expected: Writers displayed with name, book count, notable book
```

### Test Categories
```
Input: "What categories are available"
Expected: Categories listed in card format
```

### Test Quiz
```
Input: "Give me a quiz"
Expected: Quiz questions displayed in card format
```

### Test Word Meaning
```
Input: "What is the meaning of [word]"
Expected: Word definition displayed properly
```

---

## Future Enhancements

1. **Voice Input** - Add speech-to-text
2. **Conversation History** - Store and display chat history
3. **Book Preview** - Click on book to preview content
4. **Bookmark Books** - Save favorite books
5. **Share Recommendations** - Share book via social media
6. **Multi-language Support** - Respond in user's language
7. **Personalized Suggestions** - Based on reading history
8. **Reading Progress** - Track user's reading journey