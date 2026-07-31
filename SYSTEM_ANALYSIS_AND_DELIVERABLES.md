# SYSTEM ANALYSIS AND DESIGN DOCUMENTATION
## eBook Creator Platform

---

## Table of Contents
1. [Case Study of Proposed System](#41-case-study-of-proposed-system)
2. [Context Diagram of the System](#42-context-diagram-of-the-system)
3. [Use Case Diagram](#43-use-case-diagram-of-the-system)
   - 3.1 [Description of Actors](#431-description-of-actors)
   - 3.2 [System Use Cases](#432-system-use-case)
   - 3.3 [Description of Actors and Use Cases](#433-description-of-actors-and-use-case)
   - 3.4 [Use Case Diagram](#434-use-case-diagram)
4. [Identification of Good and Bad Classes](#45-identification-of-good-and-bad-classes)
5. [Data Dictionary](#46-data-dictionary)
6. [Class Diagram](#47-class-diagram)
7. [Object Diagram](#48-object-diagram)
8. [Sequence Diagrams](#49-sequence-diagram)
   - 8.1 [Level 1 System Sequence Diagrams](#491-level-1-up-to-n-level-sequence-diagram-of-proposed-system)
9. [User Interface Prototype](#410-user-interface-prototype-of-the-new-system)

---

## 4.1 Case Study of Proposed System

### 4.1.1 System Overview
The **eBook Creator Platform** is a web-based application that enables content creators to generate, publish, and monetize eBooks using artificial intelligence. The platform serves three primary user types:

| **Aspect** | **Description** |
| --- | --- |
| **System Name** | eBook Creator Platform |
| **Purpose** | AI-powered eBook creation, publishing, and distribution |
| **Target Users** | Content creators (Writers), Readers (Viewers), System Administrators |
| **Core Technology** | MERN Stack (MongoDB, Express.js, React, Node.js) with Google Generative AI |
| **Deployment** | Web-based Single Page Application (SPA) with RESTful backend |

### 4.1.2 Problem Statement
Content creators face multiple challenges:
- Time-intensive eBook writing and formatting
- Limited platforms for publishing and monetization
- Difficulties in building and engaging with subscriber base
- Lack of professional cover design tools

### 4.1.3 Solution
The platform provides:
- **AI Content Generation**: Generate chapter content and book covers
- **Intuitive Editor**: Rich Markdown editor with chapter management
- **Scheduled Publishing**: Set future publication dates
- **Subscription Model**: Writers can build subscriber base
- **Review & Rating System**: Quality assessment mechanism
- **Admin Controls**: Comprehensive user and content management
- **Export Capabilities**: PDF and DOCX export formats

### 4.1.4 Key Features Overview

| **Module** | **Features** | **Target Users** |
| --- | --- | --- |
| **Authentication** | Registration, Login, Profile Management | All Users |
| **Dashboard** | View all books, Create new books, Book management | Writers, Superadmin |
| **Editor** | Chapter editing, AI generation, Cover upload/generation | Writers |
| **Book Browsing** | Search, Filter, Category browsing, View books | Viewers, Writers |
| **Book Reading** | Full content view, Chapter navigation | Viewers, Writers |
| **Subscription** | Subscribe/Unsubscribe to writers, Notification inbox | Viewers |
| **Reviews** | Rate writers, Rate books, Leave feedback | Viewers |
| **Transfer System** | Request and respond to book transfers | Writers |
| **Admin Panel** | User management, Ticket resolution, Book oversight | Superadmin |
| **Support System** | Contact form, Ticket creation, Ticket tracking | Viewers, Writers |
| **Chatbot** | AI-powered customer assistance | All Users |

---

## 4.2 Context Diagram of the System

```mermaid
graph TB
    %% External Entities
    V[Viewer/Reader]
    W[Writer/Content Creator]
    A[Super Administrator]
    AI[Google Generative AI Service]
    FS[File System<br/>Upload Directory]
    
    %% System Boundary
    subgraph "eBook Creator Platform"
        APILayer[API Layer - Express.js]
        Auth[Auth Module]
        Books[Book Management<br/>CRUD, Scheduling]
        AI_Module[AI Services<br/>Content/Cover Gen]
        Subs[Subscription Module]
        Inbox[Inbox Notifications]
        Reviews[Review & Rating]
        Transfer[Transfer Requests]
        Admin[Admin Management]
        Support[Support Tickets]
        Chatbot[AI Chatbot]
        Export[Export PDF/DOC]
    end
    
    %% Database
    DB[(MongoDB<br/>Database)]
    
    %% Data Flows
    V -->|"Login/Register,<br/>Browse, Subscribe, Review"| APILayer
    W -->|"Create/Edit Books,<br/>AI Generate, Subscribe"| APILayer
    A -->|"Manage Users,<br/>Transfer Books,<br/>Oversee Platform"| APILayer
    
    APILayer -->|AI Content Requests| AI
    AI -->|Generated Text/Images| AI_Module
    
    APILayer -->|"Store/Retrieve"| DB
    Auth -.->|"User Credentials"| DB
    Books -.->|"Book Data"| DB
    Subs -.->|"Subscription Data"| DB
    Reviews -.->|"Review Data"| DB
    Transfer -.->|"Transfer Requests"| DB
    Inbox -.->|"Messages"| DB
    Admin -.->|"User/Ban Data"| DB
    Support -.->|"Tickets"| DB
    
    APILayer -->|"Read Content"| Reader
    APILayer -->|"Store Covers"| FS
    FS -->|"Stream Images"| Reader
    
    style V fill:#e3f2fd
    style W fill:#f3e5f5
    style A fill:#ffebee
    style API fill:#fafafa
    style DB fill:#fff3e0
    style AI fill:#e8f5e9
    
```

### Context Diagram Data Flows

| **From** | **To** | **Data** | **Description** |
| --- | --- | --- | --- |
| Viewer | System | Login credentials, Search queries, Reviews | User authentication, book discovery, feedback |
| Writer | System | Book data, AI prompts, Schedule parameters | Book creation, content generation, publishing schedule |
| Superadmin | System | User IDs, Transfer commands, Ticket updates | User management, book transfers, support oversight |
| System | Google AI API | Content prompts, Image parameters | AI-generated text and images |
| System | MongoDB | All CRUD operations | Persistent data storage |
| System | File System | Uploaded images, Generated covers | Static asset storage |

---

## 4.3 Use Case Diagram of the System

### 4.3.1 Description of Actors

| **Actor** | **Type** | **Description** |
| --- | --- | --- |
| **Viewer** | Primary | Registered users who consume content, subscribe to writers, provide feedback |
| **Writer** | Primary | Content creators who write, edit, publish eBooks, and build subscriber base |
| **Superadmin** | Primary | System administrators with full platform control and oversight |
| **Google Generative AI** | External | AI service providing content and image generation capabilities |
| **Guest User** | Secondary | Unregistered users limited to viewing landing page only |

#### Actor Roles and Permissions

##### Viewer Capabilities
- Register/Login
- Browse published books (search, filter)
- View complete book content
- Subscribe to writers (free/monthly/yearly)
- Unsubscribe from writers
- Rate and review writers
- Rate and review books
- Access inbox for notifications
- Contact support
- Create and track support tickets
- Use AI chatbot for assistance
- Update personal profile
- Export books as PDF/DOCX (if permitted by book owner)

##### Writer Capabilities (Viewer +)
- Create new books
- Edit books (title, author, chapters, cover)
- Delete books
- Generate AI chapter content
- Generate AI cover images
- Upload custom cover images
- Schedule book publication
- Cancel scheduled books
- Transfer book ownership (to other writers via admin mediation)
- Reorder chapters
- Add/Remove chapters
- Write comments on chapters
- View transfer requests
- Accept/Reject incoming transfers
- Manage own subscriber list (view subscribers)
- Export own books as PDF/DOCX

##### Superadmin Capabilities (Writer +)
- View all users
- Change user roles
- Delete users
- View all books (all writers)
- Transfer any book to any writer
- View and manage all support tickets
- Access writer dashboards as "view writer"
- System configuration and oversight

### 4.3.2 System Use Cases

```mermaid
flowchart TD
    UC[Main System Use Cases]
    
    %% Authentication & User Management
    Auth[Authentication<br/>Register/Login/Profile]
    BookMgmt[Book Management<br/>CRUD Operations]
    AI_Gen[AI Content Generation<br/>Chapters & Covers]
    PubMgmt[Publishing & Scheduling<br/>Draft/Publish/Schedule]
    Subs[Subscription Management<br/>Subscribe/Notify/Inbox]
    Review[Review & Rating System<br/>Writer & Book Reviews]
    Transfer[Book Transfer System<br/>Request & Transfer Books]
    Browse[Content Discovery<br/>Browse/Search/Filter]
    Support[Support System<br/>Tickets & Contact]
    Admin[Admin Panel<br/>User/Book/Ticket Management]
    Chat[AI Chatbot<br/>Customer Support]
    Export[Export Books<br/>PDF & DOCX Formats]
    
    Auth --> BookMgmt
    Auth --> Subs
    Auth --> Review
    Auth --> Support
    Auth --> Transfer
    Auth --> Browse
    Auth --> Admin
    Auth --> Chat
    Auth --> Export
    
    BookMgmt --> AI_Gen
    BookMgmt --> PubMgmt
    BookMgmt --> Transfer
    
    Subs --> Inbox[Inbox Notifications]
    PubMgmt --> Inbox
    
    style Auth fill:#e1f5fe
    style BookMgmt fill:#fce4ec
    style AI_Gen fill:#f1f8e9
    style PubMgmt fill:#fff3e0
    style Subs fill:#f3e5f5
    style Review fill:#fff9c4
    style Transfer fill:#ffebee
    style Browse fill:#e0f7fa
    style Support fill:#fafafa
    style Admin fill:#ffccbc
    style Chat fill:#e8f5e9
    style Export fill:#f3e5f5
```

### 4.3.3 Description of Actors and Use Cases

#### Primary Actor: Viewer

| **Use Case** | **Description** | **Preconditions** | **Postconditions** | **Main Flow** |
| --- | --- | --- | --- | --- |
| UC-01: Register Account | Create new user account | User not registered, valid email | User created with "viewer" role | Register → Verify email → Auto-login → Profile setup |
| UC-02: Login | Authenticate user | Valid credentials | Valid JWT token | Enter email/password → Validate → Token issued → Redirect to dashboard |
| UC-03: Browse Books | Discover available eBooks | Logged in | Book list displayed | Search OR filter OR browse by category → Results shown → Click to view |
| UC-04: View Book Content | Read a book | Book exists, user logged in | Book content displayed | Navigate to book → Read chapters OR scroll through content |
| UC-05: Subscribe to Writer | Get notified of new releases | Writer exists, not already subscribed | Subscription activated, inbox enabled | Select plan → Confirm → Subscription created → Inbox receives notifications |
| UC-06: Unsubscribe from Writer | Stop receiving notifications | Active subscription exists | Subscription removed, no more notifications | Go to writer profile → Click unsubscribe → Confirm → Subscription deleted |
| UC-07: Rate/Review Writer | Provide feedback on writer | Interaction completed, not previously reviewed | Writer rating updated | Write rating + optional review → Submit → Average rating recalculated |
| UC-08: Rate/Review Book | Provide feedback on specific book | Read book, not previously reviewed | Book rating updated | Open review modal → Select stars → Submit → Book average rating updated |
| UC-09: Access Inbox | View notification messages | Logged in | Inbox displayed with unread/read status | Navigate to inbox → View messages → Mark read OR delete |
| UC-10: Contact Support | Submit inquiry | Valid contact details provided | Ticket created | Fill form → Submit → Ticket created with "open" status |
| UC-11: Use Chatbot | Get instant answers | Chatbot available | Response provided | Open chatbot → Type question → Receive response |
| UC-12: Update Profile | Modify personal info | Logged in | Profile updated | Edit fields → Save changes → Changes persisted |

#### Primary Actor: Writer

| **Use Case** | **Description** | **Preconditions** | **Postconditions** | **Main Flow** |
| --- | --- | --- | --- | --- |
| UC-13: Create New Book | Initialize new eBook | Logged in, writer role | New draft book created | Click create → Enter title/author → Book created → Redirect to editor |
| UC-14: Edit Book | Modify book details/chapters | Book exists, owned by writer | Book updated | Open editor → Modify chapters/details → Save → Notify subscribers if new chapter |
| UC-15: Delete Book | Remove book from platform | Book exists, owned by writer | Book deleted permanently | Select delete → Confirm → Book removed |
| UC-16: Upload Cover Image | Add custom cover | Image file available | Cover uploaded and displayed | Choose image → Upload → Preview → Save |
| UC-17: Generate AI Cover | Create AI-generated cover | Title and author provided | Cover image generated | Enter title/author/theme → Generate → Preview → Save |
| UC-18: Generate AI Chapter | Auto-generate chapter content | Chapter title provided | Content populated | Select AI style → Generate → Content inserted → Save |
| UC-19: Add Chapter | Append new chapter | Book exists | Chapter added at end OR specified position | Click Add → Enter title → Chapter created |
| UC-20: Delete Chapter | Remove chapter | Chapter exists, at least 1 chapter remains | Chapter removed | Select chapter → Delete → Chapter removed |
| UC-21: Reorder Chapters | Change chapter sequence | Multiple chapters exist | Chapters reordered | Drag/drop OR use arrows → New order saved |
| UC-22: Schedule Book | Set future publication | Book in draft status, valid future date | Book scheduled | Select date/time → Confirm → Book status = "scheduled" |
| UC-23: Cancel Schedule | Remove scheduled publication | Book is scheduled | Book reverted to draft | Cancel confirmation → Book status = "draft" |
| UC-24: Transfer Book | Offer book to another writer | Book exists, admin assistance required | Transfer request created OR book transferred | Admin creates request → Target writer responds |
| UC-25: View Transfer Requests | See incoming transfer offers | Transfer requests exist | Transfer requests displayed | Dashboard → Review requests → Accept OR reject |
| UC-26: Accept Transfer | Take ownership of transferred book | Transfer request pending | Book ownership changed | Accept → Book transferred to writer |

#### Primary Actor: Superadmin

| **Use Case** | **Description** | **Preconditions** | **Postconditions** | **Main Flow** |
| --- | --- | --- | --- | --- |
| UC-27: Manage Users | View/Edit/Delete user accounts | Superadmin logged in | User list displayed/managed | Select user tab → View all users → Change role OR delete |
| UC-28: Manage Books | View all books, Transfer ownership | Superadmin logged in | All books visible | Select books tab → View all → Transfer to writer |
| UC-29: Manage Tickets | View and respond to support tickets | Tickets exist | Ticket list displayed | Select tickets tab → Click ticket → View replies → Respond |
| UC-30: View Writer Dashboard | Inspect specific writer's content | Writer ID provided | Writer's books/chapters displayed | Admin → Books → Click "Eye" icon → Writer dashboard loaded |
| UC-31: Register Admin | Create new admin account | Superadmin creating new admin | New superadmin user created | Register with role="superadmin" → Account created |

#### External Actor: AI Service

| **Use Case** | **Description** | **Input** | **Output** |
| --- | --- | --- | --- |
| UC-32: Generate Chapter Content | Write chapter text based on title/description | Chapter title, style preferences, book context | Generated chapter content (Markdown) |
| UC-33: Generate Book Cover | Create cover image | Title, author, genre, color scheme, style | Generated cover image (URL or base64) |
| UC-34: Chatbot Responses | Answer user questions | User query, chat history | Text response with helpful information |

### 4.3.4 Use Case Diagram

```mermaid
graph LR
    %% Actors
    V[Viewer]
    W[Writer]
    A[Superadmin]
    AI[Google GenAI<br/>External Service]
    SYS[(eBook Creator<br/>Platform)]
    
    %% Viewer Use Cases
    V1[Register Account]
    V2[Login]
    V3[Browse Books]
    V4[View Book Content]
    V5[Subscribe to Writer]
    V6[Unsubscribe]
    V7[Rate/Review Writer]
    V8[Rate/Review Book]
    V9[Access Inbox]
    V10[Contact Support]
    V11[Use Chatbot]
    V12[Update Profile]
    
    %% Writer Use Cases (includes Viewer's)
    W1[Create New Book]
    W2[Edit Book]
    W3[Delete Book]
    W4[Upload Cover Image]
    W5[Generate AI Cover]
    W6[Generate AI Chapter]
    W7[Add/Delete/Reorder Chapters]
    W8[Schedule Book]
    W9[Cancel Schedule]
    W10[Transfer Book]
    W11[View Transfer Requests]
    W12[Accept/Reject Transfer]
    W13[View Subscribers]
    W14[Export Books]
    
    %% Superadmin Use Cases (includes Writer's)
    A1[Manage Users]
    A2[View All Books]
    A3[Transfer Any Book]
    A4[Manage Support Tickets]
    A5[View Writer Dashboard]
    
    %% External AI Use Cases
    AI1[Generate Chapter Content]
    AI2[Generate Cover Image]
    AI3[Provide Chat Responses]
    
    %% Relationships
    
    %% Viewer associations
    V --> V1 & V2 & V3 & V4 & V5 & V6 & V7 & V8 & V9 & V10 & V11 & V12
    
    %% Writer associations (includes all viewer use cases)
    W -->|includes| V
    W --> W1 & W2 & W3 & W4 & W5 & W6 & W7 & W8 & W9 & W10 & W11 & W12 & W13 & W14
    
    %% Superadmin associations (includes writer use cases)
    A -->|includes| W
    A --> A1 & A2 & A3 & A4 & A5
    
    %% System interactions with AI
    SYS -.->|invokes| AI
    AI -.->|returns| AI1 & AI2 & AI3
    SYS -.->|provides| AI
    AI -.->|delivers results| SYS
    
    %% Data flow from View/Write to System
    V -.->|performs| SYS
    W -.->|performs| SYS
    A -.->|performs| SYS
    
    style SYS fill:#fafafa,stroke:#333,stroke-width:2px
    style V fill:#e3f2fd
    style W fill:#f3e5f5
    style A fill:#ffebee
    style AI fill:#e8f5e9,stroke:#666,dash-dot:5 5
    
```

---

## 4.5 Identification of Good and Bad Classes

### 4.5.1 Definition
**Good Classes** adhere to SOLID principles, high cohesion, low coupling, and clear single responsibility.  
**Bad Classes** violate these principles, have multiple responsibilities, tight coupling, or poor encapsulation.

### 4.5.2 Good Classes in the System

| **Class** | **Why Good?** | **SOLID Principles Applied** |
| --- | --- | --- |
| `User` (`models/User.js`) | **Single Responsibility:** Only handles user data and authentication. ✅ High cohesion (all fields for user profile). ✅ Password hashing via middleware. ✅ Method `matchPassword` for authentication | **SRP**, **OCP** (schema extensible) |
| `Book` (`models/Book.js`) | **Single Responsibility:** Only manages book content and metadata. ✅ Nested `chapterSchema` for object composition. ✅ Only related fields present. | **SRP**, **DIP** (doesn't depend on concrete implementations) |
| `Subscription` (`models/Subscription.js`) | **Single Responsibility:** Manages subscription relationships only. ✅ Proper indexing for performance (`viewerId + writerId` unique). | **SRP**, **ISP** |
| `Inbox` (`models/Inbox.js`) | **Single Responsibility:** Handles messaging between users. ✅ Type discriminator (`type` field). ✅ Clear foreign key references. | **SRP** |
| `AuthController` | **Separation of Concerns:** Auth logic separated from other features. ✅ Reusable `generateToken` function. ✅ Clean error handling. | **SRP** |
| `BookController` | **Single Responsibility:** Only handles book-related operations. ✅ Email notifications separated from core logic. ✅ Proper middleware checks. | **SRP**, **OCP** |

### 4.5.3 Good Architectural Patterns

#### Model Layer (Mongoose Schemas)
- **Schema-first design** - All data models defined with clear types and validation
- **Indexes** - Unique constraints (`Subscription` `viewerId+writerId`) improve query performance
- **References** - Proper use of `ref` for MongoDB population
- **Timestamps** - All models include automatic timestamp tracking

#### Controller Layer (Route Handlers)
- **Separation of concerns** - Each controller focuses on single domain
- **Middleware protection** - `protect`, `authorize` checks enforce access control
- **Error handling** - Try-catch blocks with consistent response format
- **Notifications extracted** - Inbox messages sent as side-effect after book/chapter creation

#### Middleware Design
```javascript
// Good: Single responsibility middleware
- authMiddleware.js: JWT verification only
- uploadMiddleware.js: Multer file upload configuration
- cors config: CORS headers only
```

### 4.5.4 Bad Classes / Areas for Refactoring

| **Component** | **Issue** | **Why It's Bad** | **Suggested Refactor** |
| --- | --- | --- | --- |
| `server.js` | **God Object anti-pattern** - Too many responsibilities | File handles: DB connection, cron job, routes registration, static file serving, middleware configuration | Extract to separate modules: `app.js` for Express, `cronJobs.js` for scheduled tasks |
| `TransferRequest` controller/routes | **Incomplete feature** - Only model exists, routes not implemented | Model defined but no routes like `GET /transfer`, `POST /transfer`, `respond` appear to be missing | Implement full CRUD routes and controller |
| `Review` and `BookReview` models | **Possible merging** - Similar structure | Two separate schemas with identical fields (except references) | Consider polymorphic relationship OR create single `Review` model with `reviewableType` ("writer"/"book") |
| `Inbox` creation logic | **Business logic duplication** | Same notification code in `bookController.createBook` AND `bookController.updateBook` | Extract to separate `NotificationService.createBookNotifications()` |
| `bookRoutes.js` line 20 | **Inconsistent route** - `transfer` on book routes instead of separate transfer routes | API clarity issue | Move to dedicated `/transfer` routes for consistency |
| `AuthController.updateUserProfile` | **Missing fields** - Only updates `name`, ignores avatar/isPro | Partial update only | Add support for avatar updates, email changes |
| Email service (`utils/emailService.js`) | **Only referenced, not shown** - May have implementation issues | Need to verify email template structure | Ensure consistent template usage across Notification, Contact, Ticket |
| `Book` schema | **No validation on chapters array length** | Zero chapters could break "at least one" UI requirement | Add `validate` on chapters: `chapters: { minlength: 1 }` |

### 4.5.5 Refactoring Recommendations

#### Extract Service Layer
```javascript
// Proposed: services/NotificationService.js
- sendBookPublishedNotification(writerId, bookId)
- sendChapterAddedNotification(writerId, bookId, chapterTitle)
- sendScheduledBookNotification(writerId, bookId, scheduledAt)

// Proposed: services/AIService.js
- generateChapterContent({title, description, style})
- generateBookCover({title, author, genre, colors})

// Proposed: services/ExportService.js
- exportToPDF(bookId)
- exportToDOCX(bookId)
```

#### Extract Configuration
```javascript
// config/constants.js
exports.BOOK_STATUS = ['draft', 'published', 'scheduled'];
exports.SUBSCRIPTION_PLANS = ['free', 'monthly', 'yearly'];
```

#### Streamline Error Handling
```javascript
// middleware/errorHandler.js
// Centralized error formatting instead of scattered try-catch in every controller
```

---

## 4.6 Data Dictionary

### 4.6.1 Entity Definitions

#### **USER**

| **Attribute** | **Data Type** | **Constraints** | **Description** |
| --- | --- | --- | --- |
| `_id` | ObjectId | Primary Key | Unique user identifier |
| `name` | String | Required, Max 255 | Full name of user |
| `email` | String | Required, Unique, Lowercase | Email address, used for login |
| `password` | String | Required, Min 6, Select: false | Hashed password (never returned in queries) |
| `avatar` | String | Default: '' | Profile picture URL/path |
| `isPro` | Boolean | Default: false | Premium account status flag |
| `role` | Enum | Required, Default: 'viewer' | One of: 'viewer', 'writer', 'superadmin' |
| `createdAt` | Date | Auto | When account was created |
| `updatedAt` | Date | Auto | Last profile update |
| **Indexes** | `email` (unique), `role` | | Optimize login and role-based queries |

**Example Document:**
```json
{
  "_id": "507f1f77bcf86cd799439011",
  "name": "John Doe",
  "email": "john@example.com",
  "avatar": "/uploads/avatars/john.jpg",
  "isPro": false,
  "role": "writer",
  "createdAt": "2024-01-15T10:30:00.000Z",
  "updatedAt": "2024-02-20T14:22:00.000Z"
}
```

---

#### **BOOK**

| **Attribute** | **Data Type** | **Constraints** | **Description** |
| --- | --- | --- | --- |
| `_id` | ObjectId | Primary Key | Unique book identifier |
| `userId` | ObjectId | Required, Ref: User | Author/writer of the book |
| `title` | String | Required, Max 255 | Book title |
| `subtitle` | String | Optional | Book subtitle |
| `author` | String | Required, Max 255 | Display author name (can differ from writer name) |
| `coverImage` | String | Default: '' | Cover image file path |
| `category` | String | Default: '' | Primary category (e.g., "Fiction") |
| `subcategory` | String | Default: '' | Subcategory (e.g., "Science Fiction") |
| `series` | String | Default: '' | Series name if part of series |
| `seriesOrder` | Number | Default: null | Order number in series |
| `chapters` | Array[ChapterSchema] | Embedded | Array of chapter objects |
| `status` | Enum | Default: 'draft' | One of: 'draft', 'published', 'scheduled' |
| `scheduledAt` | Date | Default: null | When book should auto-publish |
| `averageRating` | Number | Default: 0, Min 0, Max 5 | Calculated average from reviews |
| `ratingCount` | Number | Default: 0 | Total number of ratings received |
| **Indexes** | `userId`, `status`, `createdAt` | | Efficient lookups |

**Chapter Sub-Schema:**
```javascript
chapterSchema = {
  title: { type: String, required: true },
  description: { type: String, default: '' },
  content: { type: String, default: '' },  // Markdown content
  comments: [{
    text: String,           // Comment content
    selectedText: String,   // Original text being commented
    type: Enum['word','line','text'], // Comment type
    line: Number,           // Line number in content
    position: Number,       // Byte/character position
    userId: ObjectId,       // Ref: User
    userName: String,        // Cached username
    createdAt: Date         // Timestamp
  }]
}
```

**Example Document:**
```json
{
  "_id": "64a1b2c3d4e5f67890123456",
  "userId": "607f1f77bcf86cd799439022",
  "title": "The Art of Programming",
  "author": "Jane Smith",
  "coverImage": "/uploads/covers/cover123.jpg",
  "category": "Technology",
  "subcategory": "Programming",
  "status": "draft",
  "chapters": [
    {
      "title": "Introduction",
      "description": "Getting started with code",
      "content": "# Chapter 1\n\nWelcome to programming...",
      "comments": []
    }
  ],
  "averageRating": 4.5,
  "ratingCount": 24,
  "createdAt": "2024-01-15T10:30:00.000Z"
}
```

---

#### **SUBSCRIPTION**

| **Attribute** | **Data Type** | **Constraints** | **Description** |
| --- | --- | --- | --- |
| `_id` | ObjectId | Primary Key | Unique subscription ID |
| `viewerId` | ObjectId | Required, Ref: User | Subscriber (viewer) |
| `writerId` | ObjectId | Required, Ref: User | Target writer being followed |
| `plan` | Enum | Default: 'free' | Subscription tier: 'free', 'monthly', 'yearly' |
| `status` | Enum | Default: 'active' | Current status: 'active', 'cancelled', 'expired' |
| `startDate` | Date | Default: Date.now | When subscription began |
| `endDate` | Date | Default: null | When paid subscription expires (null for free) |
| **Indexes** | `{viewerId: 1, writerId: 1}` | Unique compound index | Prevent duplicate subscriptions |

**Example Document:**
```json
{
  "_id": "507f1f77bcf86cd799439033",
  "viewerId": "607f1f77bcf86cd799439011",
  "writerId": "607f1f77bcf86cd799439022",
  "plan": "monthly",
  "status": "active",
  "startDate": "2024-01-15T00:00:00.000Z",
  "endDate": "2024-02-15T00:00:00.000Z",
  "createdAt": "2024-01-15T00:00:00.000Z"
}
```

---

#### **INBOX (Notification)**

| **Attribute** | **Data Type** | **Constraints** | **Description** |
| --- | --- | --- | --- |
| `_id` | ObjectId | Primary Key | Unique message ID |
| `recipientId` | ObjectId | Required, Ref: User | Message recipient |
| `senderId` | ObjectId | Required, Ref: User | Message sender |
| `bookId` | ObjectId | Optional, Ref: Book | Related book (if any) |
| `subject` | String | Required | Message subject line |
| `message` | String | Required | Full message body |
| `isRead` | Boolean | Default: false | Read status |
| `type` | Enum | Default: 'general' | Type discriminator: 'subscription', 'book', 'general' |
| `createdAt` | Date | Auto | When message was created |

**Example Transcript:**
```json
{
  "_id": "64a1b2c3d4e5f67890123457",
  "recipientId": "607f1f77bcf86cd799439011",
  "senderId": "607f1f77bcf86cd799439022",
  "bookId": "64a1b2c3d4e5f67890123456",
  "subject": "New Chapter Release: Advanced Topics",
  "message": "A new chapter has been added to 'The Art of Programming' by Jane Smith.",
  "isRead": false,
  "type": "book",
  "createdAt": "2024-02-20T14:22:00.000Z"
}
```

---

#### **TRANSFER REQUEST**

| **Attribute** | **Data Type** | **Constraints** | **Description** |
| --- | --- | --- | --- |
| `_id` | ObjectId | Primary Key | Transfer request ID |
| `bookId` | ObjectId | Required, Ref: Book | Book being transferred |
| `fromUserId` | ObjectId | Required, Ref: User | Current owner (typically admin after registration) |
| `toUserId` | ObjectId | Required, Ref: User | Target new owner (writer) |
| `status` | Enum | Default: 'pending' | Request state: 'pending', 'accepted', 'rejected' |
| **Indexes** | `bookId`, `status` | | Efficient querying of pending transfers |

**Example Document:**
```json
{
  "_id": "64a1b2c3d4e5f67890123458",
  "bookId": "64a1b2c3d4e5f67890123456",
  "fromUserId": "607f1f77bcf86cd799439000",
  "toUserId": "607f1f77bcf86cd799439022",
  "status": "pending",
  "createdAt": "2024-02-20T15:00:00.000Z"
}
```

---

#### **CATEGORY**

| **Attribute** | **Data Type** | **Constraints** | **Description** |
| --- | --- | --- | --- |
| `_id` | ObjectId | Primary Key | Unique category ID |
| `name` | String | Required, Unique | Category name ("Fiction", "Technology", etc.) |
| `subcategories` | Array[String] | Optional | List of subcategory strings |
| **Indexes** | `name` (unique) | | Quick category lookup |

**Example Document:**
```json
{
  "_id": "64a1b2c3d4e5f67890123459",
  "name": "Science Fiction",
  "subcategories": [
    "Space Opera",
    "Cyberpunk",
    "Time Travel",
    "Post-Apocalyptic"
  ],
  "createdAt": "2024-01-01T00:00:00.000Z"
}
```

---

#### **BOOK REVIEW**

| **Attribute** | **Data Type** | **Constraints** | **Description** |
| --- | --- | --- | --- |
| `_id` | ObjectId | Primary Key | Unique review ID |
| `bookId` | ObjectId | Required, Ref: Book | Book being reviewed |
| `viewerId` | ObjectId | Required, Ref: User | Reviewer |
| `rating` | Number | Required, Min 1, Max 5 | Star rating (1-5) |
| `review` | String | Optional, Max 500 | Text comment |
| **Indexes** | `{bookId: 1, viewerId: 1}` | Unique | One review per user per book |

---

#### **WRITER REVIEW**

| **Attribute** | **Data Type** | **Constraints** | **Description** |
| --- | --- | --- | --- |
| `_id` | ObjectId | Primary Key | Unique review ID |
| `writerId` | ObjectId | Required, Ref: User | Writer being reviewed |
| `viewerId` | ObjectId | Required, Ref: User | Reviewer |
| `rating` | Number | Required, Min 1, Max 5 | Star rating (1-5) |
| `review` | String | Optional, Max 500 | Text comment |
| **Indexes** | `{writerId: 1, viewerId: 1}` | Unique | One review per user per writer |

---

#### **TICKET**

| **Attribute** | **Data Type** | **Constraints** | **Description** |
| --- | --- | --- | --- |
| `_id` | ObjectId | Primary Key | Unique ticket ID |
| `user` | ObjectId | Required, Ref: User | Ticket creator |
| `subject` | String | Required, Max 255 | Ticket summary |
| `category` | Enum | Default: 'general' | Support category: 'technical', 'billing', 'feature_request', 'bug_report', 'general' |
| `priority` | Enum | Default: 'medium' | Priority: 'low', 'medium', 'high', 'urgent' |
| `description` | String | Required | Detailed issue description |
| `status` | Enum | Default: 'open' | Status: 'open', 'in_progress', 'resolved', 'closed' |
| `replies` | Array[ReplySchema] | Embedded | Admin/user messages |
| **Indexes** | `user`, `status` | | Efficient user ticket lookup |

**Reply Sub-Schema:**
```javascript
reply = {
  user: ObjectId,      // Ref: User (responder)
  message: String,     // Reply text
  isAdmin: Boolean,    // True if from admin
  createdAt: Date      // Auto-generated
}
```

---

#### **CONTACT FORM**

| **Attribute** | **Data Type** | **Constraints** | **Description** |
| --- | --- | --- | --- |
| `_id` | ObjectId | Primary Key | Unique contact submission ID |
| `name` | String | Required | Sender name |
| `email` | String | Required | Sender email |
| `subject` | String | Required | Message subject |
| `message` | String | Required | Message body |
| `status` | Enum | Default: 'unread' | Status: 'unread', 'read', 'replied' |
| **Indexes** | `status` | | Filter unread contacts |

---

### 4.6.2 Relationship Summary

| **Entity** | **Relationship** | **Cardinality** | **Type** | **Through** |
| --- | --- | --- | --- | --- |
| User → Book | Authorship | 1:M | One-to-Many | User._id ← Book.userId |
| User → Subscription | Viewer Subscription | 1:M | One-to-Many | User._id ← Subscription.viewerId |
| User → Subscription | Writer Following | 1:M | One-to-Many | User._id ← Subscription.writerId |
| User → Inbox | Message Recipient | 1:M | One-to-Many | User._id ← Inbox.recipientId |
| User → Inbox | Message Sender | 1:M | One-to-Many | User._id ← Inbox.senderId |
| Book → Inbox | Notification Reference | 1:M | One-to-Many | Book._id ← Inbox.bookId |
| Book → Chapter | Content Structure | 1:M | Embedded | chapters[] array |
| Book → TransferRequest | Source for Transfer | 1:M | One-to-Many | Book._id ← TransferRequest.bookId |
| User → TransferRequest | Sender | 1:M | One-to-Many | User._id ← TransferRequest.fromUserId |
| User → TransferRequest | Receiver | 1:M | One-to-Many | User._id ← TransferRequest.toUserId |

---

## 4.7 Class Diagram

```mermaid
classDiagram
    %% ========== Abstract/Shared Classes ==========
    class BaseSchema {
        <<abstract>>
        +timestamps: true
        +toJSON(): Object
    }

    %% ========== User Class ==========
    class User {
        +String name
        +String email (unique, lowercase)
        +String password (hashed, select: false)
        +String avatar (default: '')
        +Boolean isPro (default: false)
        +Enum role: 'viewer' | 'writer' | 'superadmin' (default: 'viewer')
        +Date createdAt
        +Date updatedAt
        +matchPassword(enteredPassword): Boolean
    }
    
    User ..> BaseSchema : extends

    %% ========== Book and Embedded Chapter ==========
    class Book {
        +ObjectId userId (required, Ref: User)
        +String title (required)
        +String subtitle
        +String author (required)
        +String coverImage (default: '')
        +String category (default: '')
        +String subcategory (default: '')
        +String series (default: '')
        +Number seriesOrder (default: null)
        +Array~Chapter~ chapters
        +Enum status: 'draft' | 'published' | 'scheduled' (default: 'draft')
        +Date scheduledAt (default: null)
        +Number averageRating (default: 0)
        +Number ratingCount (default: 0)
        +Date createdAt
        +Date updatedAt
    }
    
    Book ..> BaseSchema : extends
    Book *-- "1..*" Chapter : contains

    class Chapter {
        +String title (required)
        +String description
        +String content
        +Array~Comment~ comments
    }

    class Comment {
        +String text (required)
        +String selectedText
        +Enum type: 'word' | 'line' | 'text' (default: 'line')
        +Number line (default: 0)
        +Number position (default: 0)
        +ObjectId userId (Ref: User)
        +String userName
        +Date createdAt (default: now)
    }

    Chapter *-- "0..*" Comment : contains

    %% ========== Subscription ==========
    class Subscription {
        +ObjectId viewerId (required, Ref: User)
        +ObjectId writerId (required, Ref: User)
        +Enum plan: 'free' | 'monthly' | 'yearly' (default: 'free')
        +Enum status: 'active' | 'cancelled' | 'expired' (default: 'active')
        +Date startDate (default: now)
        +Date? endDate (default: null)
        +Date createdAt
        +Date updatedAt
    }
    
    Subscription ..> BaseSchema : extends
    Subscription --> User : viewer
    Subscription --> User : writer

    %% ========== Inbox ==========
    class Inbox {
        +ObjectId recipientId (required, Ref: User)
        +ObjectId senderId (required, Ref: User)
        +ObjectId? bookId (Ref: Book)
        +String subject (required)
        +String message (required)
        +Boolean isRead (default: false)
        +Enum type: 'subscription' | 'book' | 'general' (default: 'general')
        +Date createdAt
        +Date updatedAt
    }
    
    Inbox ..> BaseSchema : extends
    Inbox --> User : recipient
    Inbox --> User : sender
    Inbox --> Book : related

    %% ========== Transfer Request ==========
    class TransferRequest {
        +ObjectId bookId (required, Ref: Book)
        +ObjectId fromUserId (required, Ref: User)
        +ObjectId toUserId (required, Ref: User)
        +Enum status: 'pending' | 'accepted' | 'rejected' (default: 'pending')
        +Date createdAt
        +Date updatedAt
    }
    
    TransferRequest ..> BaseSchema : extends
    TransferRequest --> Book : book
    TransferRequest --> User : fromUser
    TransferRequest --> User : toUser

    %% ========== Category ==========
    class Category {
        +String name (required, unique)
        +Array~String~ subcategories
        +Date createdAt
        +Date updatedAt
    }
    
    Category ..> BaseSchema : extends

    %% ========== Reviews ==========
    class Review {
        +ObjectId writerId (required, Ref: User)
        +ObjectId viewerId (required, Ref: User)
        +Number rating (required, min:1, max:5)
        +String review (maxlength: 500)
        +Date createdAt
        +Date updatedAt
    }
    
    Review ..> BaseSchema : extends
    Review --> User : writer
    Review --> User : viewer

    class BookReview {
        +ObjectId bookId (required, Ref: Book)
        +ObjectId viewerId (required, Ref: User)
        +Number rating (required, min:1, max:5)
        +String review (maxlength: 500)
        +Date createdAt
        +Date updatedAt
    }
    
    BookReview ..> BaseSchema : extends
    BookReview --> Book : book
    BookReview --> User : viewer

    %% ========== Support ==========
    class Ticket {
        +ObjectId user (required, Ref: User)
        +String subject (required)
        +Enum category: 'technical' | 'billing' | 'feature_request' | 'bug_report' | 'general' (default: 'general')
        +Enum priority: 'low' | 'medium' | 'high' | 'urgent' (default: 'medium')
        +String description (required)
        +Enum status: 'open' | 'in_progress' | 'resolved' | 'closed' (default: 'open')
        +Array~Reply~ replies
        +Date createdAt
        +Date updatedAt
    }
    
    Ticket ..> BaseSchema : extends
    Ticket *-- "0..*" Reply : contains
    Ticket --> User : reporter

    class Reply {
        +ObjectId user (required, Ref: User)
        +String message (required)
        +Boolean isAdmin (default: false)
        +Date createdAt
    }

    class Contact {
        +String name (required)
        +String email (required)
        +String subject (required)
        +String message (required)
        +Enum status: 'unread' | 'read' | 'replied' (default: 'unread')
        +Date createdAt
        +Date updatedAt
    }
    
    Contact ..> BaseSchema : extends

    %% ========== Relationships Indicated ==========
    User "1" -- "0..*" Book : writes
    User "1" -- "0..*" Book : owns
    User "1" -- "0..*" Review : receives
    User "1" -- "0..*" Review : writes
    User "1" -- "0..*" BookReview : writes
    User "1" -- "0..*" Inbox : receives
    User "1" -- "0..*" Inbox : sends
    User "1" -- "0..*" Subscription : follows
    User "1" -- "0..*" Ticket : creates
    Book "1" -- "0..*" BookReview : has
    Book "1" -- "0..*" Inbox : referenced in
    Book "1" -- "0..*" TransferRequest : involved in

```

---

## 4.8 Object Diagram

### 4.8.1 Sample Object Instance: Writer Publishing a Book

This diagram shows concrete object instances and their relationships in memory during a book creation scenario.

```mermaid
graph TB
    %% Objects (Instances)
    user1[User<br/><b>writer1</b><br/>_id: "U1"<br/>name: "Alice Writer"<br/>email: "alice@ebook.com"<br/>role: "writer"]
    
    book1[Book<br/><b>My First eBook</b><br/>_id: "B1"<br/>title: "AI Adventures"<br/>author: "Alice Writer"<br/>status: "draft"<br/>chapters: 1]
    
    chapter1[Chapter<br/><b>Chapter 1</b><br/>title: "Introduction"<br/>content: "Markdown content..."<br/>comments: []]
    
    sub1[Subscription<br/><b>sub1</b><br/>viewerId: "V1"<br/>writerId: "U1"<br/>plan: "monthly"]
    
    inbox1[Inbox<br/><b>notif1</b><br/>recipientId: "V1"<br/>senderId: "U1"<br/>type: "book"]
    
    inbox2[Inbox<br/><b>notif2</b><br/>recipientId: "V2"<br/>senderId: "U1"<br/>type: "book"]
    
    %% Object Composition
    book1 --> chapter1 : has_chapter
    
    %% Object Links
    user1 --> book1 : creates/writes
    user1 --> sub1 : is_writer_of
    user1 --> inbox1 : sends
    user1 --> inbox2 : sends
    
    sub1 --> inbox1 : triggers
    sub1 --> inbox2 : triggers
    
    book1 --> inbox1 : notifies_about
    book1 --> inbox2 : notifies_about
    
    %% Associations
    sub1 -.->|viewerId| user_1[User<br/><b>viewer1</b><br/>_id: "V1"<br/>role: "viewer"]
    inbox1 -.->|recipientId| user_1
    inbox2 -.->|recipientId| user_2[User<br/><b>viewer2</b><br/>_id: "V2"<br/>role: "viewer"]
    
    %% Styling
    classDef object fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    classDef relation fill:#f5f5f5,stroke:#666,stroke-width:1px,stroke-dasharray: 5 5
    
    class user1,user_1,user_2,book1,chapter1,sub1,inbox1,inbox2 object
    style sub1 fill:#f3e5f5
    style inbox1,inbox2 fill:#fff9c4
```

**Legend:**
- Solid arrow lines represent direct object composition (has-a relationship)
- Dashed arrow lines represent object references/mappings (pointer relationships)

**Key Object Instances:**
- `writer1`: A Writer user with ID `U1`
- `book1`: Draft book created by `writer1`
- `chapter1`: First chapter of the book
- `sub1`: Viewer `V1`'s subscription to writer `U1`
- `inbox1`, `inbox2`: Notifications sent to all subscribers automatically upon book creation

### 4.8.2 Object Diagram: Subscription & Notification Flow

```mermaid
graph LR
    %% Creator Objects
    w[Writer Object<br/>id: W1<br/>name: "Jane Doe"]
    
    %% Book Object
    b[Book Object<br/>id: B100<br/>title: "Mastering AI"<br/>status: "published"]
    
    %% Subscriptions Array (multiple objects)
    s1[Subscription Object<br/>viewer: V1<br/>plan: "free"]
    s2[Subscription Object<br/>viewer: V2<br/>plan: "monthly"]
    s3[Subscription Object<br/>viewer: V3<br/>plan: "yearly"]
    
    %% Inbox Messages
    i1[Inbox Object<br/>recipient: V1<br/>subject: "New Book!"]
    i2[Inbox Object<br/>recipient: V2<br/>subject: "New Book!"]
    i3[Inbox Object<br/>recipient: V3<br/>subject: "New Book!"]
    
    %% Viewers
    v1[Viewer Object<br/>id: V1<br/>name: "Sam"]
    v2[Viewer Object<br/>id: V2<br/>name: "Lee"]
    v3[Viewer Object<br/>id: V3<br/>name: "Kim"]
    
    %% Relations
    w -->|has_written| b
    b -->|triggered_creation_of| i1 & i2 & i3
    w -->|has_subscribers| s1 & s2 & s3
    s1 -->|notifies| i1
    s2 -->|notifies| i2
    s3 -->|notifies| i3
    
    i1 -->|delivered_to| v1
    i2 -->|delivered_to| v2
    i3 -->|delivered_to| v3
    
    %% Notes
    note1[Note: Subscription service iterates through<br/>all active subscriptions and creates<br/>Inbox objects in bulk insertion]
    note1 -.-> i1 & i2 & i3
    
    style w fill:#f3e5f5
    style b fill:#fce4ec
    style s1,s2,s3 fill:#fff9c4
    style i1,i2,i3 fill:#e8f5e9
    style v1,v2,v3 fill:#e3f2fd
```

---

## 4.9 Sequence Diagrams

### 4.9.1 Level 1: High-Level System Interactions

#### Sequence Diagram: Writer Creates and Publishes a Book (AI-Assisted)

```mermaid
sequenceDiagram
    actor Writer as Writer (Alice)
    participant UI as React Frontend
    participant API as Express REST API
    participant DB[(MongoDB)]
    participant AI as Google GenAI
    participant Inbox as Inbox Service
    participant Email as Email Service (optional)
    
    %% Step 1: Create Book
    Writer->>UI: Click "Create eBook"
    UI->>API: POST /api/books { title, author }
    API->>DB: Create Book (status: draft)
    DB-->>API: Book object (id: B1)
    API-->>UI: 201 Created
    UI->>Writer: Redirect to editor /editor/B1
    
    %% Step 2: Add Chapter
    Writer->>UI: Enter chapter title "Intro"
    UI->>API: PUT /api/books/B1 (update chapter)
    API->>DB: Update Book.chapters[]
    DB-->>API: Updated Book
    API-->>UI: 200 OK
    
    %% Step 3: AI Content Generation
    Writer->>UI: Click "Generate with AI"
    UI->>API: POST /api/ai/generate-chapter {title, description, style}
    API->>AI: Request generated content
    AI-->>API: Generated Markdown text
    API-->>UI: 200 OK {content}
    UI->>Writer: Display generated content
    
    %% Step 4: Save Book
    Writer->>UI: Click "Save Changes"
    UI->>API: PUT /api/books/B1 (full update)
    API->>DB: Update Book document
    DB-->>API: Success
    API-->>UI: 200 OK
    
    %% Step 5: Publish Book
    Writer->>UI: Click "Publish"
    UI->>API: PUT /api/books/B1 (status: "published")
    API->>DB: Update status to published
    DB-->>API: Success
    API->>Inbox: Query for active subscriptions
    Inbox->>DB: Find subscriberIds for writer
    
    %% Step 6: Notify Subscribers
    loop For each subscriber
        Inbox->>Inbox: Create Inbox message
    end
    Inbox->>DB: InsertMany(Inbox messages)
    DB-->>Inbox: Success
    
    %% Optional email notifications
    opt Email enabled
        Inbox->>Email: Send email notifications
        Email-->>Inbox: Sent
    end
    
    Inbox-->>API: Notifications sent
    API-->>UI: 200 OK
    UI->>Writer: Book published! (toast)
```

**Notes:**
- Time spent in AI generation: 3-10 seconds typical
- Publisher automatically sends Inbox notifications to all active subscribers
- System uses bulk InsertMany to optimize notification delivery

---

#### Sequence Diagram: Viewer Subscribes to Writer

```mermaid
sequenceDiagram
    actor Viewer as Viewer (Sam)
    participant UI as React Frontend
    participant API as Express REST API
    participant DB[(MongoDB)]
    participant Inbox as Inbox Service
    
    %% Step 1: Browse Writers
    Viewer->>UI: Navigate to /writers
    UI->>API: GET /api/subscriptions/writers
    API->>DB: Find all users with role: "writer"
    DB-->>API: Writers list
    API-->>UI: 200 OK [writers]
    UI->>Viewer: Display writers grid
    
    %% Step 2: View Writer Profile
    Viewer->>UI: Click on writer profile
    UI->>API: GET /api/users/:writerId
    UI->>API: GET /api/books/user/:writerId
    UI->>API: GET /api/subscriptions/subscribers/:writerId/count
    API->>DB: Fetch writer, books, subscriber count
    DB-->>API: Data
    API-->>UI: Responses
    UI->>Viewer: Show profile page
    
    %% Step 3: Subscribe
    Viewer->>UI: Click "Subscribe (Free)"
    UI->>API: POST /api/subscriptions { writerId, plan: "free" }
    API->>DB: Check existing subscription
    
    alt Subscription exists
        DB-->>API: Existing sub found
        API->>DB: Update plan, status, dates
    else New subscription
        API->>DB: Insert new Subscription
    end
    
    DB-->>API: Subscription saved
    API-->>UI: 201 Created
    UI->>Inbox: Optional: Welcome notification
    Inbox->>DB: Create inbox message (welcome)
    UI->>Viewer: "Subscribed!" toast
    
    %% Step 4: Receive notifications when writer publishes
    Note over Viewer,DB: Later, when writer publishes book...
    DB->>Inbox: Triggered by Book controller
    Inbox->>DB: Insert notification for subscriber
    DB-->>Inbox: Stored
```

**Key Decisions:**
- Free subscriptions get no `endDate` (indefinite)
- Paid subscriptions (`monthly`/`yearly`) have calculated `endDate`
- Duplicate subscriptions prevented by unique index on `(viewerId, writerId)`

---

#### Sequence Diagram: Admin Transfers a Book to Writer

```mermaid
sequenceDiagram
    actor Admin as Superadmin
    participant UI as Admin Dashboard
    participant API as Express API
    participant DB[(MongoDB)]
    participant Book as Book Collection
    participant Writer as Writer (Target)
    
    %% Step 1: Admin wants to transfer book
    Admin->>UI: Navigate to Admin → Books tab
    UI->>API: GET /api/books/all
    API->>DB: Find all books + populate writer
    DB-->>API: Books with writerId
    API-->>UI: 200 OK [books]
    UI->>Admin: Display books table
    
    %% Step 2: Select transfer target
    Admin->>UI: Click "Transfer" on book B1
    UI->>Admin: Show modal "Select writer"
    Admin->>UI: Choose writer "Jane Doe"
    UI->>API: POST /api/transfer { bookId: B1, toUserId: W1 }
    API->>DB: Validate book exists, target is writer
    DB-->>API: Book found, Writer valid
    
    %% Step 3: Create transfer request
    API->>DB: Insert TransferRequest (status: pending)
    DB-->>API: TransferRequest saved
    API-->>UI: 201 Created
    UI->>Admin: "Transfer request sent!"
    
    %% Step 4: Writer sees request
    Note over Writer,API: Next time writer loads dashboard...
    Writer->>UI: Navigate to /dashboard
    UI->>API: GET /api/transfer/my
    API->>DB: Find transfers where toUserId = W1 AND status = pending
    DB-->>API: TransferRequest list
    API-->>UI: 200 OK [pending transfers]
    UI->>Writer: Show transfer request banner
    
    %% Step 5: Writer responds
    Writer->>UI: Click "Accept" on transfer request
    UI->>API: PUT /api/transfer/:requestId/respond { action: "accepted" }
    API->>DB: Update TransferRequest status → "accepted"
    API->>DB: Update Book.userId = W1
    DB-->>API: Book transferred
    API-->>UI: 200 OK
    UI->>Writer: "Transfer accepted!" toast
    UI->>Admin: (optional) Notification of acceptance
```

**Implementation Notes:**
- TransferRequest model stores the两张 sides of transaction
- Two-step process: create request → target responds
- Only admins can create transfers, only target writers can accept/reject
- Optional notifications sent to both parties

---

#### Sequence Diagram: Viewer Reads a Book with Comments

```mermaid
sequenceDiagram
    actor Viewer as Viewer
    participant UI as ViewBookPage
    participant API as Express API
    participant DB[(MongoDB)]
    participant Book as Book Service
    
    %% Step 1: Load book
    Viewer->>UI: Navigate to /view-book/:bookId
    UI->>API: GET /api/books/:id
    API->>DB: Book.findById(bookId).populate('userId')
    DB-->>API: Book document with nested chapters
    API-->>UI: 200 OK {book}
    UI->>Viewer: Render book title, author, content
    
    %% Step 2: Load existing comments
    UI->>API: GET /api/book-reviews?bookId=:bookId (actually: book comments)
    API->>DB: Find comments where bookId = bookId
    DB-->>API: Comment array
    API-->>UI: 200 OK [comments]
    UI->>Viewer: Display comment indicators
    
    %% Step 3: Highlight text and add comment
    Viewer->>UI: Selects text → Clicks "Add Comment"
    UI->>Viewer: Prompt comment text
    Viewer->>UI: Enters comment → Submit
    UI->>API: POST /api/comments { bookId, chapterIndex, selectedText, type, comment }
    API->>DB: Push comment to book.chapters[].comments[]
    DB-->>API: Updated book
    API-->>UI: 200 OK
    UI->>Viewer: Comment added to UI
```

---

### 4.9.2 Level 2: Detailed Service Interactions

#### Sequence Diagram: AI Chapter Generation with Style Selection

```mermaid
sequenceDiagram
    actor Writer as Writer
    participant UI as EditorPage.jsx
    participant API as bookController
    participant AI as AIController + GenAI
    participant DB as MongoDB
    
    Writer->>UI: Select chapter, choose "Generate Content"
    UI->>UI: Show loading spinner
    
    loop Until generation complete
        UI->>API: POST /api/ai/generate-chapter
        activate API
        
        API->>AI: Extract chapter title + description
        AI->>AI: Construct prompt with style
        AI->>GenAI: Call google-genai.generateContent()
        
        GenAI-->>AI: Streamed tokens (partial)
        AI-->>API: Accumulate/wrap content
        deactivate AI
        
        API->>DB: PUT /api/books/:id { chapter.content }
        DB-->>API: Book updated
        API-->UI: Return {content: "..."}
        deactivate API
        
        UI->>Writer: Update editor pane
    end
```

---

#### Sequence Diagram: Scheduled Book Auto-Publishing (Cron Job)

```mermaid
sequenceDiagram
    participant Cron as setInterval (1 min)
    participant Server as server.js
    participant DB[(MongoDB)]
    participant Book as Book Model
    participant Sub as Subscription Model
    participant Inbox as Inbox Model
    
    Cron->>Server: Every minute
    Server->>DB: Book.find({ status: "scheduled", scheduledAt <= now })
    DB-->>Server: [Scheduled books]
    
    loop For each scheduled book
        Server->>Book: book.status = "published", book.scheduledAt = null
        Book->>DB: book.save()
        
        Server->>DB: Subscription.find({ writerId: book.userId, status: "active" })
        DB-->>Server: [Subscribers]
        
        alt Has subscribers
            loop For each subscriber
                Server->>Inbox: Create message {recipientId, senderId, bookId, "New book released"}
            end
            Inbox->>DB: InsertMany
        end
    end
    
    DB-->>Server: Success
```

---

## 4.10 User Interface Prototype of the New System

### 4.10.1 UI/UX Design System

#### Color Palette
| **Role** | **Primary** | **Secondary** | **Accent** |
| --- | --- | --- | --- |
| Brand | Violet (#8b5cf6 / violet-600) | Purple (#9333ea / violet-700) | Gradient #8b5cf6→#9333ea |
| Success | Green (#22c55e / green-600) | - | - |
| Warning | Yellow (#eab308 / yellow-500) | - | - |
| Error | Red (#ef4444 / red-600) | - | - |
| Neutral | Gray (#64748b / slate-500) | Slate (#f1f5f9 / slate-100) | - |

#### Typography
- Font Family: **Inter** (UI), **Roboto** (fallback)
- Base size: 16px (1rem)
- Headings scale: 1.25, 1.5, 1.875, 2.25, 3rem
- Body copy: Regular 400 weight
- Buttons: Semi-bold 600 weight

#### Component Library
- **Button**: Primary (violet), Secondary (slate), Destructive (red)
- **Card**: White background, subtle border, hover shadow
- **Modal**: Fixed overlay, centered with rounded corners
- **Input/Select**: Bordered, focused ring (violet)
- **Dropdown**: Floating menu with items
- **Badge/Tag**: Rounded pill shape for status/category

---

### 4.10.2 Page Wireframes & Descriptions

#### **1. Landing Page**
```
┌─────────────────────────────────────────────┐
│  [Logo: eBook Creator] [Sign Up] [Login]   │
├─────────────────────────────────────────────┤
│                                             │
│       "Create AI-Powered eBooks in Minutes"│
│               [Get Started]                │
│                                             │
│  ┌─────────┐  ┌─────────┐  ┌──────────┐   │
│  │ AI      │  │ Publish │  │ Monetize │   │
│  │ Writing │  │ Easily  │  │ Grow     │   │
│  └─────────┘  └─────────┘  └──────────┘   │
│                                             │
│  ┌─────────────┐  ┌─────────────┐          │
│  │ Featured    │  │ Top Writers │          │
│  │ Writers     │  │             │          │
│  └─────────────┘  └─────────────┘          │
│                                             │
│  [Testimonials] [FAQ]                       │
├─────────────────────────────────────────────┤
│ [Footer: About | Contact | Terms | Privacy] │
└─────────────────────────────────────────────┘
```

**UI Components:**
- Hero banner with CTA
- Feature cards (3-column grid)
- Writers carousel (horizontal scroll)
- Call-to-action buttons

---

#### **2. Login Page**
```
┌─────────────────────────────────────────┐
│ [Back to Home]                           │
├─────────────────────────────────────────┤
│                                         │
│  ┌───────────────────────────────┐     │
│  │        Welcome Back!          │     │
│  │   Sign in to your account     │     │
│  └───────────────────────────────┘     │
│                                         │
│  Email: [________________________]     │
│  Password: [______________________]     │
│           [Show/Hide]                  │
│                                         │
│  [Sign In (violet button)]              │
│                                         │
│  ─────────── OR ───────────             │
│                                         │
│  Don't have an account? [Sign Up]      │
│                                         │
└─────────────────────────────────────────┘
```

---

#### **3. Dashboard Page (Writer View)**
```
┌─────────────────────────────────────────────┐
│ [Logo] [Dashboard] [Browse] [Inbox] [Profile] [Admin?] [Logout]
├─────────────────────────────────────────────┤
│  h1: "My eBooks"                            │
│  p: "Create, edit, and manage your books"   │
│                                             │
│  [Button: + Create New eBook]               │
│                                             │
│  Transfer Requests [BANNER if any]          │
│  ┌───────────────────────────────────────┐ │
│  │ Book: "XYZ" (from: Admin)             │ │
│  │ [Accept] [Reject]                      │ │
│  └───────────────────────────────────────┘ │
│                                             │
│  ┌─────────────┐ ┌─────────────┐           │
│  │ Cover Image │ │ Title       │           │
│  │ (16:25)     │ │ Author      │           │
│  │             │ │ Status: draft│ [Edit]   │
│  └─────────────┘ └─────────────┘ [Delete]  │
│                                             │
│  Grid of 4×N book cards                     │
│  Each card: cover, title, status, actions   │
└─────────────────────────────────────────────┘
```

**Features:**
- Responsive grid (2 columns mobile → 4 columns desktop)
- Book card: cover image, title, status badge
- Writers with `superadmin` role can view other writer dashboards via `/writer/:writerId`
- Transfer request banner shown only to writers with pending transfers

---

#### **4. Editor Page (Book Editing)**
```
┌─────────────────────────────────────────────────────────────────┐
│  [← Dashboard]  [Editor] [Book Details]  [Save] [Export ▾]    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────┬──────────────────────────────────────────┐ │
│  │ Chapters        │                                          │ │
│  │ • Chap 1 Intro  │  Chapter Editor Tab:                    │ │
│  │   [Gen AI]      │  [Chapter Title: "Introduction"]        │ │
│  │ • Chap 2        │  [Description (optional)]               │ │
│  │ • + Add Chapter │                                          │ │
│  │                 │  ┌──────────────────────────────────┐  │ │
│  │                 │  │  # Markdown Editor Area          │  │ │
│  │                 │  │                                  │  │ │
│  │                 │  │  Generated or manual content     │  │ │
│  │                 │  │  Real-time preview               │  │ │
│  │                 │  └──────────────────────────────────┘  │ │
│  │                 │                                          │ │
│  │                 │  [Generate AI Content]  [Add Comment]  │ │
│  │                 │                                          │ │
│  └─────────────────┴──────────────────────────────────────────┘ │
│                                                                 │
│  Your AI-Generated Content Comments Sidebar:                    │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │ • User1: "Great explanation!" [Reply] [Delete]             │ │
│  │ • User2: "Can you clarify..."                              │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘

Book Details Tab:
┌─────────────────────────────────────────────────────────────────┐
│  Title: [____________________________]                        │
│  Subtitle: [_________________________]                        │
│  Author: [___________________________]                        │
│  Category: [Fiction ▼]   Subcategory: [___________________]   │
│  Series: [___________________] Order: [__]                    │
│                                                                 │
│  Cover Image:                                                 │
│  [Current Cover]  [Upload New]  [Generate with AI]           │
│  AI Prompt: Title + Author + Themes + Colors                  │
│                                                                 │
│  [Save Changes]                                                │
└─────────────────────────────────────────────────────────────────┘
```

**Key Interactions:**
- **Sidebar**: Chapter list with drag-to-reorder, AI generation per chapter
- **Tabbed interface**: Editor (markdown) vs. Details (metadata + cover)
- **Export dropdown**: PDF, DOCX
- **AI generation**: Call Google GenAI with style preferences
- **Comments**: Threaded, attached to selected text/line

---

#### **5. Book Browser / BrowseBooksPage**
```
┌─────────────────────────────────────────────────────────────────┐
│  h1: "Browse All eBooks"                                        │
│  p: "Explore eBooks created by writers"                         │
│                                                                 │
│  Search: [________________________] [Filters ▼]                │
│                                                                 │
│  FILTERS PANEL (expanded):                                     │
│  Writer:   [All Writers ▼]                                     │
│  Category: [Science Fiction ▼]                                 │
│  Subcat:   [Space Opera ▼] (conditional)                       │
│  Status:   [Published] [All]                                   │
│                                                                 │
│  Showing 12 of 150 books  [Reset Filters]                      │
│                                                                 │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌───────────┐│
│  │ Cover Img   │ │ Cover Img   │ │ Cover Img   │ │ Cover Img ││
│  │ Gradient   │ │ Gradient   │ │ Gradient   │ │ Gradient  ││
│  │ Title       │ │ Title       │ │ Title       │ │ Title     ││
│  │ Author Name │ │ Author Name │ │ Author Name │ │ Author    ││
│  │ Category    │ │ Category    │ │ Category    │ │ Category  ││
│  │ ⭐ 4.5 (23)│ │ ⭐ 4.2 (18)│ │ ⭐ 4.8 (45)│ │ ⭐ 3.9 (8)││
│  └─────────────┘ └─────────────┘ └─────────────┘ └───────────┘│
│  [more grid cards...]                                          │
└─────────────────────────────────────────────────────────────────┘
```

**Features:**
- Search by title/ author/ writer name
- Multi-filter: writer, category, subcategory, status
- Real-time result count
- Hover effect: tools (eye icon to read, star icon to review)
- Cards display: cover, title, author, category, rating

---

#### **6. View Book Page (Reader)**
```
┌─────────────────────────────────────────────────────────────────┐
│  [← Back to Browse]                                            │
│                                                                 │
│  ┌─────────────────────┬──────────────────────────────────────┐│
│  │ Cover (large)       │  h1: Book Title                    ││
│  │                     │  p: by Author Name                  ││
│  │                     │  ⭐ 4.5       [Write a Review]     ││
│  │                     │  Category: Fiction                 ││
│  │                     │  Series: Galaxy Tales (#2)          ││
│  │                     │  Status: Published                 ││
│  └─────────────────────┴──────────────────────────────────────┘│
│                                                                 │
│  Chapters: [Chapter 1: Introduction] [Chapter 2: ...] ...     │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │  Chapter 1: Introduction                                   ││
│  │                                                             ││
│  │  📖 Content scrolls...                                     ││
│  │  (Markdown rendered as HTML)                               ││
│  │                                                             ││
│  │  [Was this helpful? Star Rating] [Add Comment]             ││
│  └─────────────────────────────────────────────────────────────┘│
│                                                                 │
│  Comments on this chapter:                                    │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │ @User1: "Great explanation!"                               ││
│  │         Replies: [Reply] [Delete]                           ││
│  └─────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
```

---

#### **7. Writer Profile Page**
```
┌─────────────────────────────────────────────────────────────────┐
│  [← Back to Writers]                                           │
│                                                                 │
│  ┌───── Profile Header ─────┐  [Subscribe (Free)] [Monthly]  │
│  │  [Avatar/Initials]       │  [Yearly] [Unsubscribe]        │
│  │  Jane Doe                │                                 │
│  │  📧 jane@ebook.com       │  Stats Grid:                   │
│  │  📅 Joined Jan 2024      │  ┌────┐  ┌────┐  ┌────┐     │
│  └──────────────────────────┘  │ 50 │  │120 │  │4.2 │     │
│                                │ Bks │  │Subs│  │Rtg │     │
│                                └────┘  └────┘  └────┘     │
│                                                                 │
│  Books by Jane Doe:                                            │
│  ┌─────────────┐ ┌─────────────┐                               │
│  │ Cover       │ │ Cover       │                               │
│  │ Title       │ │ Title       │                               │
│  │ [View]      │ │ [View]      │                               │
│  └─────────────┘ └─────────────┘                               │
│                                                                 │
│  Reviews from Readers:                                         │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │ @UserA: ⭐⭐⭐⭐⭐ "Amazing writer!"                          ││
│  │ @UserB: ⭐⭐⭐⭐ "Good content"                               ││
│  └─────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
```

---

#### **8. Inbox Page**
```
┌─────────────────────────────────────────────────────────────────┐
│  h1: Inbox  [Mark all read]                                     │
├──────────────┬───────────────────────────────────────────────────┤
│ Unread (3)   │                                               │
│              │  ✉️ NEW: "New Book Release"                  │
│  ● Chap X    │  From: Alice Writer                          │
│    "New..."  │  "Scheduled book 'X' is now live..."         │
│              │  [2h ago]  [Mark read]                        │
│  ● Your sub  │                                               │
│    renewed   │  ✉️ Your subscription to Bob expired         │
│              │  "Your monthly plan ended..."                │
│  ○ Old msg   │  [1d ago]                                    │
│              │                                               │
└──────────────┴───────────────────────────────────────────────────┘
```

---

#### **9. Admin Panel**
```
┌─────────────────────────────────────────────────────────────────┐
│  h1: Admin Panel                                                │
│  [Users] [Books] [Tickets] (tabbed view)                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ── Users Tab ──                                                │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │ User    │ Email           │ Role  │ Actions               ││
│  ├─────────┼─────────────────┼───────┼───────────────────────┤│
│  │ Jane    │ jane@...        │ Writer│ [👁] [🗑]             ││
│  │ Bob     │ bob@...         │ Viewer│ [👁] [🗑]             ││
│  │ Admin   │ admin@...       │Super  │ —                     ││
│  └─────────┴─────────────────┴───────┴───────────────────────┘│
│                                                                 │
│  ── Books Tab ──                                                │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │ Book         │ Author  │ Writer  │ Status │ Actions         ││
│  ├──────────────┼─────────┼─────────┼────────┼─────────────────┤│
│  │ My First eBook│ Alice  │ Alice   │ Draft  │ [Transfer]     ││
│  │ AI Tales     │ Bob    │ Bob     │Pub.    │ [Transfer]     ││
│  └──────────────┴─────────┴─────────┴────────┴─────────────────┘│
│                                                                 │
│  ── Tickets Tab ──                                              │
│  Card list: Subject, status badge, category, last activity     │
└─────────────────────────────────────────────────────────────────┘
```

---

#### **10. Chatbot Widget**
```
┌─────────────────────────────────────────────────────────────────┐
│  Chatbot floating icon (bottom right)                          │
│                                                                 │
│  Click → Modal opens:                                          │
│  ╔═══════════════════════════════════════════════════╗         │
│  ║ Chatbot Assistant                                 ║         │
│  ║───────────────────────────────────────────────────║         │
│  ║ Hi! I can help with:                              ║         │
│  ║ • Creating books                                 ║         │
│  ║ • Managing subscriptions                         ║         │
│  ║ • Exporting                                      ║         │
│  ║                                                   ║         │
│  ║ You: "How do I publish?"                          ║         │
│  ║ Bot: "Go to Dashboard → Edit → Publish button"    ║         │
│  ╚═══════════════════════════════════════════════════╝         │
│  [Input field] [Send]                                          │
└─────────────────────────────────────────────────────────────────┘
```

---

### 4.10.3 Responsive Design Notes

| **Breakpoint** | **Grid Columns** | **Sidebar** | **Notes** |
| --- | --- | --- | --- |
| Mobile (< 640px) | 1-2 columns | Hidden (hamburger) | Stacked layout, drawer navigation |
| Tablet (640px-1024px) | 2 columns | Hidden or icon-only | Horizontal filter bar |
| Desktop (> 1024px) | 3-4 columns | Visible | Full-width sidebar |

---

### 4.10.4 UI State Diagrams (Key Flows)

#### State Flow: Book Lifecycle
```mermaid
stateDiagram-v2
    [*] --> Draft: Create Book
    Draft --> Draft: Edit & Save
    Draft --> Scheduled: "Schedule" + set date
    Draft --> Published: "Publish Now"
    Scheduled --> Draft: "Cancel Schedule"
    Scheduled --> Published: "Scheduled time reached"
    Published --> Draft: "Unpublish"
    
    note right of Draft
      Writer edits content
      AI generates text
      Upload cover
    end note
    
    note right of Scheduled
      Set: scheduledAt date
      Cron job publishes
      Notify subscribers
    end note
    
    note right of Published
      Visible to all
      Viewers can read
      Receives reviews
    end note
```

#### State Flow: Subscription
```mermaid
stateDiagram-v2
    [*] --> NotSubscribed
    NotSubscribed --> Active: Subscribe (Free)
    NotSubscribed --> Active: Subscribe (Monthly)
    NotSubscribed --> Active: Subscribe (Yearly)
    Active --> Expired: Monthly plan ends (30 days)
    Active --> Expired: Yearly plan ends (365 days)
    Expired --> NotSubscribed: Auto-cleanup
    Active --> Cancelled: Manual unsubscribe
    Cancelled --> NotSubscribed: Confirmed
```

#### State Flow: Transfer Request
```mermaid
stateDiagram-v2
    [*] --> Pending: Admin creates transfer
    Pending --> Accepted: Writer accepts
    Pending --> Rejected: Writer rejects
    Rejected --> [*]
    Accepted --> [*]
```

---

## APPENDIX A: API Endpoint Summary

| **Resource** | **Method** | **Route** | **Access** | **Description** |
| --- | --- | --- | --- | --- |
| Auth | POST | `/api/auth/register` | Public | Register user |
| Auth | POST | `/api/auth/login` | Public | Login |
| Auth | GET | `/api/auth/profile` | Private | Get own profile |
| Books | GET | `/api/books` | Private | Get user's books |
| Books | GET | `/api/books/all` | Private | Get all published books |
| Books | GET | `/api/books/:id` | Private | Get single book |
| Books | POST | `/api/books` | Writer/Admin | Create book |
| Books | PUT | `/api/books/:id` | Writer/Admin | Update book |
| Books | DELETE | `/api/books/:id` | Writer/Admin | Delete book |
| Books | PUT | `/api/books/cover/:id` | Writer/Admin | Update cover |
| Books | PUT | `/api/books/schedule/:id` | Writer/Admin | Schedule publication |
| Books | PUT | `/api/books/schedule/cancel/:id` | Writer/Admin | Cancel schedule |
| Books | PUT | `/api/books/transfer/:id` | Admin | Transfer ownership |
| Books | GET | `/api/books/user/:userId` | Private | Get books by user |
| Subscription | GET | `/api/subscriptions/writers` | Private | List all writers |
| Subscription | POST | `/api/subscriptions` | Private | Subscribe to writer |
| Subscription | GET | `/api/subscriptions/my` | Private | Get my subscriptions |
| Subscription | DELETE | `/api/subscriptions/:id` | Private | Cancel subscription |
| Subscription | GET | `/api/subscriptions/:writerId/count` | Private | Subscriber count |
| Reviews | GET | `/api/reviews/writer/:writerId` | Private | Get writer reviews |
| Reviews | POST | `/api/reviews` | Viewer | Rate writer |
| BookReviews | GET | `/api/book-reviews/:bookId` | Private | Get book reviews |
| BookReviews | POST | `/api/book-reviews` | Viewer | Rate book |
| Chatbot | POST | `/api/chatbot/message` | Private | Send message |
| Inbox | GET | `/api/inbox` | Private | Get user inbox |
| Tickets | GET | `/api/tickets` | Private | My tickets |
| Tickets | POST | `/api/tickets` | Private | Create ticket |
| Tickets | GET | `/api/admin/tickets` | Admin | All tickets |
| Transfer | GET | `/api/transfer/my` | Writer | My pending transfers |
| Transfer | POST | `/api/transfer` | Admin | Create transfer request |
| Transfer | PUT | `/api/transfer/:id/respond` | Writer | Accept/reject |
| Admin | GET | `/api/admin/users` | Admin | All users |
| Admin | PUT | `/api/admin/users/:id/role` | Admin | Change role |
| Admin | DELETE | `/api/admin/users/:id` | Admin | Delete user |
| Export | GET | `/api/export/pdf/:id` | Private | Download PDF |
| Export | GET | `/api/export/doc/:id` | Private | Download DOCX |
| AI | POST | `/api/ai/generate-cover` | Private | Generate cover image |
| AI | POST | `/api/ai/generate-chapter` | Private | Generate chapter text |

---

## APPENDIX B: Technology Stack Summary

| **Layer** | **Technology** | **Purpose** |
| --- | --- | --- |
| Frontend | React 18, React Router v6, Vite | Client-side SPA |
| UI Library | Custom CSS (Tailwind-like utility classes), Lucide icons | Styling |
| State | useState, useEffect, Context API | Component state and auth context |
| HTTP Client | Axios with interceptors | API communication |
| Backend | Node.js, Express.js | REST API server |
| Database | MongoDB (Mongoose ODM) | Data persistence |
| Authentication | JWT (jsonwebtoken) + bcryptjs | Session management |
| Authorization | Custom middleware (protect, authorize) | Role-based access control |
| AI | Google Generative AI SDK (@google/genai) | Text & image generation |
| File Upload | Multer middleware | Cover image uploads |
| Email | Nodemailer (utils/emailService.js) | Email notifications |
| Scheduled Tasks | setInterval (cron) | Auto-publish scheduled books |
| Validation | Mongoose schema validation | Data integrity |

---

## CONCLUSION

The eBook Creator Platform is a well-structured MERN application demonstrating:
- Clear separation of concerns (models, controllers, routes, UI)
- Solid database modeling with proper references and indexes
- Comprehensive user roles with fine-grained permissions
- AI integration for content generation
- Notification-driven arch architecture
- Publisher-subscriber pattern (subscriptions → inbox)
- Reusable middleware for auth and file handling

**Key Strengths:**
- Clean MVC-like structure
- Comprehensive feature set covering complete writer & reader workflows
- Scalable data model with proper indexing
- Extensible via AI services
- Admin oversight capabilities

**Areas of Improvement:**
- Extract service layer for better testability
- Add centralized error handling middleware
- Implement validation on frontend forms
- Split `server.js` into modular components
- Consider GraphQL for complex data fetching (instead of multiple REST calls)
- Add pagination for large datasets (book list, inbox, etc.)

This documentation provides full analysis from high-level context down to object sequences, ready for development handoff or academic review.
