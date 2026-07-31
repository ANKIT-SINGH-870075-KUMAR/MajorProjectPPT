# eBook Creator Platform - PowerPoint Presentation Outline

## Slide 1: Title Slide
- **eBook Creator Platform**
- AI-Powered eBook Creation, Publishing & Monetization
- MCA Final Year Project (2024-2025)
- Team Members:
  - Amit Kumar Jha - Project Manager & DevOps Manager
  - Ankit Kumar Singh - Backend Developer and Tester
  - Ankit Kumar - Frontend Developer
  - Harsh Kumar Thakur - Frontend Developer

## Slide 2: Project Overview
- Web-based platform enabling content creators to generate, publish, and monetize eBooks
- Target Users: Writers, Readers, System Administrators
- Core Technology: MERN Stack + Google Generative AI
- Deployment: Web-based Single Page Application (SPA) with RESTful backend

## Slide 3: Problem Statement
- Time-intensive eBook writing and formatting
- Limited platforms for publishing and monetization
- Difficulties in building and engaging with subscriber base
- Lack of professional cover design tools

## Slide 4: Solution
- AI Content Generation: Generate chapter content and book covers
- Intuitive Editor: Rich Markdown editor with chapter management
- Scheduled Publishing: Set future publication dates
- Subscription Model: Writers can build subscriber base
- Review & Rating System: Quality assessment mechanism
- Admin Controls: Comprehensive user and content management
- Export Capabilities: PDF and DOCX export formats

## Slide 5: Technology Stack
- **Frontend**: React.js (Vite), TailwindCSS, Lucid-React Icons
- **Backend**: Node.js, Express.js
- **Database**: MongoDB (Mongoose ODM)
- **AI Service**: Google Generative AI (Gemini API)
- **Authentication**: JWT (JSON Web Tokens)
- **File Upload**: Multer
- **Deployment**: Web-based SPA

## Slide 6: System Architecture (Context Diagram)
- Show context diagram with:
  - External Entities: Viewer, Writer, Superadmin, Google AI Service, File System
  - System Boundary: API Layer, Auth, Books, AI Services, Subscription, Inbox, Reviews, etc.
  - Database: MongoDB
  - Data flows between entities

## Slide 7: Use Case Diagram
- Actors: Viewer, Writer, Superadmin, Google Generative AI
- Key Use Cases:
  - Authentication (Register/Login/Profile)
  - Book Management (CRUD, AI Generation)
  - Publishing & Scheduling
  - Subscription Management
  - Review & Rating
  - Support System

## Slide 8: Class Diagram Overview
- Main Classes: User, Book, Chapter, Subscription, Inbox, TransferRequest, Review, Ticket
- Relationships: User ↔ Book (1:M), User ↔ Subscription (1:M), Book ↔ Chapter (embedded)
- Key Attributes for each class

## Slide 9: User Roles & Permissions
### Viewer Capabilities:
- Register/Login, Browse Books, View Content
- Subscribe to Writers, Rate/Review, Access Inbox
- Contact Support, Use Chatbot

### Writer Capabilities (Plus Viewer):
- Create/Edit/Delete Books, AI Content Generation
- Upload/Generate Cover, Schedule Publication
- Transfer Book Ownership, Manage Subscribers

### Superadmin Capabilities (Plus Writer):
- Manage Users, View All Books, Transfer Any Book
- Manage Support Tickets, View Writer Dashboards

## Slide 10: Key Features - Authentication
- User Registration and Login
- JWT-based Authentication
- Role-based Access Control (viewer/writer/superadmin)
- Profile Management

## Slide 11: Key Features - Book Management
- Create, Edit, Delete Books
- Rich Markdown Editor
- Chapter Management (Add/Delete/Reorder)
- Cover Upload & AI Generation
- Draft, Publish, Scheduled statuses

## Slide 12: Key Features - AI Integration
- AI Chapter Content Generation
- AI Book Cover Image Generation
- AI Chatbot for Customer Support
- Google Generative AI (Gemini API) integration

## Slide 13: Key Features - Subscription & Notification
- Subscribe to Writers (free/monthly/yearly plans)
- Automatic Notifications via Inbox
- Subscriber Management for Writers
- New Book/Chapter Alerts

## Slide 14: Key Features - Review System
- Rate Writers (1-5 stars)
- Rate Books (1-5 stars)
- Text Reviews with Max 500 characters
- Average Rating Calculation

## Slide 15: Key Features - Admin Panel
- User Management (View/Edit/Delete)
- Book Oversight (View/Transfer)
- Support Ticket Management
- Role Assignment

## Slide 16: Database Schema
- **User**: name, email, password, avatar, isPro, role
- **Book**: title, author, coverImage, category, chapters[], status, scheduledAt
- **Subscription**: viewerId, writerId, plan, status, dates
- **Inbox**: recipientId, senderId, subject, message, type, isRead
- **Ticket**: user, subject, category, priority, status, replies[]

## Slide 17: Sequence Diagram - Writer Creates Book
- Writer creates book → API → Database
- AI Content Generation flow
- Save and Publish workflow
- Automatic subscriber notifications

## Slide 18: Sequence Diagram - Viewer Subscription
- Browse Writers → View Profile
- Subscribe to Writer
- Receive notifications on future publications

## Slide 19: Project Modules & APIs
- **Auth API**: /api/auth (login, register, profile)
- **Books API**: /api/books (CRUD, chapters, cover)
- **Subscriptions API**: /api/subscriptions (follow, unfollow, notifications)
- **Transfer API**: /api/transfer (request, respond, ownership)
- **Reviews API**: /api/reviews (writer reviews, book reviews)
- **Admin API**: /api/admin (users, books, tickets)
- **AI API**: /api/ai (generate content, cover images)

## Slide 20: Testing & Quality Assurance
- Backend API Testing
- Frontend Component Testing
- AI Integration Testing
- Subscription Workflow Testing
- Admin Panel Testing

## Slide 21: Future Enhancements
- Mobile App Development
- Payment Integration (Stripe/PayPal)
- Advanced Analytics Dashboard
- Collaborative Writing Features
- Multi-language Support
- Enhanced AI Capabilities

## Slide 22: Conclusion
- Successfully developed AI-powered eBook creation platform
- MERN Stack with modern UI/UX
- Comprehensive feature set for all user types
- Ready for deployment and user testing

## Slide 23: Q&A
- Thank you!
- Questions and Answers