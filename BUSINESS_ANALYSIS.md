# 3. BUSINESS AREA ANALYSIS AND REQUIREMENT ANALYSIS

## 3.1 Introduction

The **eBook Creator** is a comprehensive web-based platform designed to empower writers and content creators to create, manage, and publish professional eBooks. Built with AI-powered features, the system automates content generation, provides intelligent writing assistance, and enables seamless publishing to a subscriber base.

This section provides a detailed analysis of the existing business processes, system capabilities, functional requirements, and non-functional requirements for the eBook Creator platform.

---

## 3.2 Description of the Existing System

The **eBook Creator** is a full-stack web application that serves as a complete digital publishing platform. The system comprises:

### System Architecture

| Component | Technology | Description |
|------------|------------|-------------|
| Frontend | React 19, Vite, Tailwind CSS | Responsive user interface |
| Backend | Node.js, Express.js | RESTful API server |
| Database | MongoDB with Mongoose | Document-based data storage |
| Authentication | JWT with bcrypt | Secure token-based authentication |
| AI Integration | Google Gemini, Stability AI | Content and image generation |
| Export | PDFKit, docx library | Document format conversion |

### Core Features

1. **User Management**
   - Three-tier user roles: Viewer, Writer, Superadmin
   - Secure registration and login system
   - Profile management with avatar support

2. **Book Management**
   - Create, edit, delete books with multiple chapters
   - Chapter-level commenting and feedback
   - Drag-and-drop chapter reordering
   - Book status management (draft, published, scheduled)
   - Cover image upload and AI-generated covers

3. **AI-Powered Features**
   - Automated book outline generation
   - Chapter content generation
   - AI-based book cover creation
   - Interactive writing assistant (Chatbot)

4. **Publishing & Distribution**
   - Subscriber-based content delivery
   - Scheduled publishing with automatic release
   - Category and subcategory organization
   - Series support for book collections

5. **Reader Features**
   - Browse and discover books
   - Rating and review system
   - Subscription management
   - Inbox for notifications

6. **Business Features**
   - Subscription plans (free, monthly, yearly)
   - Revenue transfer requests
   - Admin dashboard and analytics

---

## 3.3 Activities Provided by the Existing System

### Authentication Activities
- User registration with email validation
- JWT-based login and session management
- Profile view and update
- Password management

### Book Creation Activities
- Create new book with metadata (title, subtitle, author)
- Add/edit/delete chapters
- Upload cover images
- Generate AI outlines and content
- Export to PDF/DOCX formats

### Publishing Activities
- Set book status (draft/published/scheduled)
- Schedule books for future release
- Categorize books by genre/subgenre
- Organize books into series

### Reader Activities
- Browse book catalog
- Read books with chapter navigation
- Rate and review books
- Subscribe to favorite writers
- Receive notifications

### Administrative Activities
- Manage user accounts
- View platform statistics
- Process transfer requests
- Handle support tickets

---

## 3.4 Major Functions of the Existing System

### Authentication Module
| Function | Description |
|----------|-------------|
| User Registration | Create new account with name, email, password |
| User Login | Authenticate with email/password, return JWT |
| Profile Management | View/update user profile information |
| Role Management | Assign viewer/writer/superadmin roles |

### Book Management Module
| Function | Description |
|----------|-------------|
| Create Book | Initialize book with title, author, category |
| Update Book | Modify book metadata and content |
| Delete Book | Remove book and associated data |
| Add Chapter | Create new chapter with title, description |
| Update Chapter | Edit chapter content using Markdown editor |
| Delete Chapter | Remove chapter from book |
| Reorder Chapters | Drag-and-drop chapter reorganization |
| Upload Cover | Upload or generate book cover image |
| Set Status | Configure draft/published/scheduled status |

### AI Integration Module
| Function | Description |
|----------|-------------|
| Generate Outline | Create chapter structure from topic |
| Generate Content | Write chapter content automatically |
| Generate Cover | Create book cover using AI image generation |
| Writing Assistant | Interactive chatbot for writing help |

### Export Module
| Function | Description |
|----------|-------------|
| Export as PDF | Generate formatted PDF document |
| Export as DOCX | Generate Microsoft Word document |

### Subscription Module
| Function | Description |
|----------|-------------|
| Subscribe | Subscribe to a writer's content |
| Unsubscribe | Cancel subscription |
| View Subscriptions | List active subscriptions |

### Review Module
| Function | Description |
|----------|-------------|
| Add Rating | Rate book (1-5 stars) |
| Add Review | Write text review |
| View Reviews | Display reviews and ratings |

### Communication Module
| Function | Description |
|----------|-------------|
| Contact Form | Submit inquiry to administrators |
| Support Tickets | Create and manage support requests |
| Inbox | Receive notifications and updates |

### Admin Module
| Function | Description |
|----------|-------------|
| Dashboard | View platform statistics |
| Transfer Requests | Process payment requests |
| User Management | Approve/modify user accounts |

---

## 3.5 Strength and Weakness of the Existing System

### Strengths

| Category | Strength | Description |
|----------|----------|-------------|
| **AI Integration** | Automated Content Generation | Reduces writing time significantly by generating outlines and content automatically |
| **User Experience** | Intuitive Interface | Clean, modern React-based UI with drag-and-drop functionality |
| **Flexibility** | Multiple Export Formats | Supports PDF and DOCX export for versatile publishing |
| **Scalability** | MongoDB Database | Flexible schema allows easy expansion of features |
| **Security** | JWT Authentication | Secure token-based authentication with bcrypt password hashing |
| **Features** | Complete Platform | All-in-one solution from creation to publishing |
| **Automation** | Scheduled Publishing | Automatic book release and subscriber notifications |
| **Engagement** | Review System | Reader feedback through ratings and reviews |

### Weaknesses

| Category | Weakness | Description |
|----------|----------|-------------|
| **Offline Capability** | Internet Required | AI features require active internet connection |
| **Language Support** | English Only | Currently supports only English content |
| **Collaboration** | Single Author | No multi-author collaborative editing |
| **AI Limitations** | Quality Variation | Generated content may require human editing |
| **Storage** | Local File Storage | No cloud storage integration for images |
| **Format Support** | Limited Export | No EPUB or Kindle format export |
| **Analytics** | Basic Metrics | Limited book performance analytics |

---

## 3.6 Players of the Existing System

### User Roles

| Role | Description | Permissions |
|------|-------------|-------------|
| **Viewer** | Read-only consumer | Browse, read, rate, review, subscribe |
| **Writer** | Content creator | Create, edit, publish, manage books |
| **Superadmin** | Platform administrator | Full system control, analytics, user management |

### Stakeholder Analysis

| Stakeholder | Interest | Needs |
|-------------|----------|-------|
| **Writers** | Publish content | Easy creation tools, AI assistance, audience reach |
| **Readers** | Consume content | Quality books, easy reading, subscription access |
| **Administrators** | Platform management | Analytics, user control, content moderation |
| **AI Services** | External integration | API access, usage monitoring |

---

## 3.7 Business Rule Identification

### Authentication Rules
- Email must be unique across platform
- Password minimum 6 characters
- JWT tokens expire after 24 hours
- Protected routes require valid JWT

### Book Management Rules
- Only writer role can create books
- Book must have at least one chapter to publish
- Chapter content supports Markdown formatting
- Cover image size limit: 5MB

### Publishing Rules
- Draft books are visible only to owner
- Published books visible to subscribers
- Scheduled books auto-publish at specified time
- Writer can have multiple books

### Subscription Rules
- Free tier: access to free content only
- Monthly/Yearly: full access to writer's catalog
- Subscribers receive automatic notifications
- Subscription expires if not renewed

### Review Rules
- One rating per user per book
- Review must be at least 10 characters
- Ratings: 1-5 stars scale

---

## 3.8 Evidence in the Existing System

### System Implementation Evidence

1. **User Authentication**
   - JWT tokens generated on login
   - bcrypt password hashing implemented
   - Protected route middleware in place

2. **Book Data Model**
   ```javascript
   {
     userId, title, subtitle, author,
     coverImage, category, subcategory,
     series, seriesOrder, chapters,
     status, scheduledAt, averageRating, ratingCount
   }
   ```

3. **Chapter Structure**
   ```javascript
   {
     title, description, content,
     comments: [{ text, selectedText, type, line, position, userId, userName }]
   }
   ```

4. **AI Integration**
   - Gemini API for text generation
   - Stability AI for image generation

5. **Cron Job**
   - Scheduled books published every minute
   - Automatic subscriber notifications sent

6. **Categories**
   - Pre-seeded categories: Fiction, Non-Fiction, Science, Technology, etc.
   - Subcategory support

---

## 3.9 Problems in the Existing System

### Technical Problems

| Problem | Impact | Solution |
|---------|--------|----------|
| API Rate Limits | AI service throttling | Implement caching, queue system |
| File Storage | Limited scalability | Integrate AWS S3/Cloudinary |
| Concurrent Users | Performance under load | Implement load balancing |
| Data Backup | No automated backup | Set up cloud backup system |

### Functional Problems

| Problem | Impact | Solution |
|---------|--------|----------|
| English Only | Limited audience | Add multi-language support |
| Single Author | No collaboration | Add multi-author support |
| Basic Analytics | Limited insights | Add comprehensive dashboard |
| No EPUB | Limited distribution | Add EPUB export |

### User Experience Problems

| Problem | Impact | Solution |
|---------|--------|----------|
| No Mobile App | Limited access | Develop PWA or mobile app |
| Offline AI | Feature limitation | Add offline AI model |
| Limited Templates | Creative constraint | Add book templates |

---

## 3.10 Practices to be Preserved

### Best Practices from Current System

1. **AI Integration for Content Automation**
   - Maintain AI-powered outline and content generation
   - Continue using Gemini for text, Stability for images

2. **JWT-Based Security**
   - Secure authentication with bcrypt hashing
   - Token-based protected routes

3. **Scheduled Publishing Automation**
   - Maintain automatic release system
   - Continue subscriber notifications

4. **Markdown Editor**
   - Keep Markdown support for chapter content
   - Maintain real-time preview

5. **Drag-and-Drop Interface**
   - Preserve chapter reordering functionality
   - Maintain intuitive UI

6. **Review System**
   - Keep rating and review functionality
   - Maintain engagement features

7. **Export Functionality**
   - Continue PDF and DOCX export
   - Professional formatting standards

8. **Responsive Design**
   - Maintain mobile-friendly interface
   - Continue Tailwind CSS styling

---

## 3.12 The Proposed System

### Enhanced Features Proposal

| Feature | Current State | Proposed Enhancement |
|---------|--------------|---------------------|
| Multi-language | English only | Support for 10+ languages |
| Collaboration | Single author | Multi-author editing |
| Mobile App | Web only | iOS/Android apps |
| Analytics | Basic | Comprehensive dashboard |
| Export | PDF/DOCX | Add EPUB, Kindle |
| Storage | Local | Cloud integration |
| Offline | Not available | PWA capability |
| AI Model | Gemini only | Multiple AI options |

### System Improvements

1. **Enhanced AI Capabilities**
   - Style transfer for writing genres
   - Improved content quality
   - Grammar and spell checking

2. **Advanced Publishing**
   - Direct Amazon Kindle publishing
   - ISBN generation
   - Multiple format distribution

3. **Business Features**
   - Pricing and royalty calculations
   - Sales analytics
   - Payment integration

4. **Community Features**
   - Writer forums
   - Writing contests
   - Book marketplace

---

## 3.13 Functional Requirements

### Authentication Requirements

| ID | Requirement | Priority |
|----|--------------|----------|
| FR-01 | User shall be able to register with name, email, password | Must |
| FR-02 | User shall be able to login with email and password | Must |
| FR-03 | System shall generate JWT token on successful login | Must |
| FR-04 | User shall be able to view and update profile | Must |
| FR-05 | System shall enforce role-based access control | Must |

### Book Management Requirements

| ID | Requirement | Priority |
|----|--------------|----------|
| FR-06 | Writer shall be able to create new book | Must |
| FR-07 | Writer shall be able to add/edit/delete chapters | Must |
| FR-08 | Writer shall be able to upload book cover | Must |
| FR-09 | Writer shall be able to reorder chapters | Must |
| FR-10 | Writer shall be able to set book status | Must |
| FR-11 | Writer shall be able to schedule book publication | Must |

### AI Feature Requirements

| ID | Requirement | Priority |
|----|--------------|----------|
| FR-12 | System shall generate book outline using AI | Must |
| FR-13 | System shall generate chapter content using AI | Should |
| FR-14 | System shall generate book cover using AI | Should |
| FR-15 | Writer shall receive AI writing assistance | Should |

### Export Requirements

| ID | Requirement | Priority |
|----|--------------|----------|
| FR-16 | User shall be able to export book as PDF | Must |
| FR-17 | User shall be able to export book as DOCX | Must |
| FR-18 | Export shall maintain formatting | Must |

### Subscription Requirements

| ID | Requirement | Priority |
|----|--------------|----------|
| FR-19 | Reader shall be able to subscribe to writer | Must |
| FR-20 | Reader shall be able to unsubscribe | Must |
| FR-21 | System shall notify subscribers of new content | Must |

### Review Requirements

| ID | Requirement | Priority |
|----|--------------|----------|
| FR-22 | Reader shall be able to rate books | Must |
| FR-23 | Reader shall be able to write reviews | Must |
| FR-24 | System shall calculate average ratings | Should |

### Communication Requirements

| ID | Requirement | Priority |
|----|--------------|----------|
| FR-25 | User shall be able to contact administrators | Should |
| FR-26 | User shall be able to create support tickets | Should |
| FR-27 | System shall deliver notifications | Must |

### Admin Requirements

| ID | Requirement | Priority |
|----|--------------|----------|
| FR-28 | Admin shall view platform statistics | Must |
| FR-29 | Admin shall manage user accounts | Must |
| FR-30 | Admin shall process transfer requests | Must |

---

## 3.14 Non-Functional Requirements

### 3.14.1 Correctness

| Requirement | Description |
|-------------|-------------|
| ACC-01 | System shall generate accurate AI content based on user prompts |
| ACC-02 | Export documents shall match book content exactly |
| ACC-03 | Calculations (ratings, subscriptions) shall be mathematically accurate |
| ACC-04 | JWT tokens shall validate correctly across requests |

### 3.14.2 User Friendly/System Interface

| Requirement | Description |
|-------------|-------------|
| UFI-01 | Interface shall be intuitive and require minimal training |
| UFI-02 | All features shall be accessible within 3 clicks |
| UFI-03 | Error messages shall be clear and actionable |
| UFI-04 | Loading states shall be indicated to users |

### 3.14.3 Response Time

| Requirement | Description |
|-------------|-------------|
| RT-01 | Page load time shall be under 3 seconds |
| RT-02 | API response time shall be under 500ms |
| RT-03 | AI content generation shall complete within 30 seconds |
| RT-04 | File upload shall complete within 10 seconds for images under 5MB |

### 3.14.4 Reliability

| Requirement | Description |
|-------------|-------------|
| REL-01 | System shall maintain 99.5% uptime |
| REL-02 | Auto-save shall occur every 30 seconds |
| REL-03 | Data shall be persisted correctly |
| REL-04 | Scheduled publishing shall execute reliably |

### 3.14.5 Performance

| Requirement | Description |
|-------------|-------------|
| PER-01 | System shall handle 1000 concurrent users |
| PER-02 | Database queries shall execute efficiently |
| PER-03 | Search results shall return within 1 second |
| PER-04 | File exports shall complete within 60 seconds |

### 3.14.6 Robustness

| Requirement | Description |
|-------------|-------------|
| ROB-01 | System shall handle invalid input gracefully |
| ROB-02 | System shall recover from API failures |
| ROB-03 | Failed operations shall not corrupt data |
| ROB-04 | System shall handle network timeout |

### 3.14.7 Maintainability

| Requirement | Description |
|-------------|-------------|
| MNT-01 | Code shall follow established naming conventions |
| MNT-02 | RESTful API design for loose coupling |
| MNT-03 | Modular architecture for easy updates |
| MNT-04 | Logging for error diagnosis |

### 3.14.8 Effectiveness

| Requirement | Description |
|-------------|-------------|
| EFF-01 | AI shall reduce writing time by at least 50% |
| EFF-02 | Export shall produce professional-quality documents |
| EFF-03 | Subscription system shall work seamlessly |
| EFF-04 | Notifications shall reach subscribers reliably |

### 3.14.9 Efficiency

| Requirement | Description |
|-------------|-------------|
| EFFI-01 | AI API calls shall be optimized for minimal usage |
| EFFI-02 | Database operations shall use appropriate indexing |
| EFFI-03 | File storage shall use compression where appropriate |
| EFFI-04 | Caches shall reduce redundant operations |

### 3.14.10 Portability

| Requirement | Description |
|-------------|-------------|
| POR-01 | Application shall work on Chrome, Firefox, Safari, Edge |
| POR-02 | System shall support mobile and tablet views |
| POR-03 | Backend shall run on cloud platforms |
| POR-04 | Database shall support migration |

### 3.14.11 Development Costs

| Requirement | Description |
|-------------|-------------|
| DC-01 | Use open-source technologies to minimize licensing |
| DC-02 | Modular design to reduce development time |
| DC-03 | Reusable components across pages |
| DC-04 | Clear documentation for faster onboarding |

### 3.14.12 Operational Costs

| Requirement | Description |
|-------------|-------------|
| OC-01 | MongoDB Atlas free tier for development |
| OC-02 | Pay-per-use AI API to control costs |
| OC-03 | Efficient code to reduce server requirements |
| OC-04 | Automated processes to reduce manual work |

### 3.14.13 Security

| Requirement | Description |
|-------------|-------------|
| SEC-01 | Passwords shall be hashed with bcrypt |
| SEC-02 | JWT tokens shall expire appropriately |
| SEC-03 | Protected routes shall verify authentication |
| SEC-04 | Input shall be validated and sanitized |
| SEC-05 | CORS shall be properly configured |

### 3.14.14 Compatibility

| Requirement | Description |
|-------------|-------------|
| COM-01 | Frontend compatible with modern browsers |
| COM-02 | PDF export compatible with Adobe Reader |
| COM-03 | DOCX export compatible with MS Word |
| COM-04 | API follows REST conventions |

### 3.14.15 Availability

| Requirement | Description |
|-------------|-------------|
| AV-01 | System available 24/7 except maintenance |
| AV-02 | Cloud hosting for redundancy |
| AV-03 | Error handling for graceful degradation |
| AV-04 | Support ticket system for issues |

---

## Summary

The **eBook Creator** platform provides a comprehensive solution for digital book creation and publishing. The system successfully addresses the core challenges of traditional eBook creation through AI-powered automation, intuitive interfaces, and flexible publishing options.

This requirements specification serves as the foundation for system development and testing, ensuring all functional and non-functional requirements are clearly defined and achievable.

---

*Document Version: 1.0*
*Date: 2026-04-19*
*Project: eBook Creator - MCA Final Year Project*