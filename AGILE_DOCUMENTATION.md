# Agile Development Methodology Documentation

## eBook Creator Project

---

## 1. Introduction to Agile Methodology

### 1.1 What is Agile?

Agile is an iterative approach to project management and software development that helps teams deliver value to their customers faster and with fewer headaches. Instead of betting everything on a "big bang" launch, an Agile team delivers work in small, but consumable, increments.

### 1.2 Why Agile for eBook Creator?

The eBook Creator project benefits from Agile methodology because:

- **Iterative Development**: Allows continuous improvement of AI features based on user feedback
- **Flexibility**: Easy to adapt to changing AI API capabilities and user requirements
- **Incremental Delivery**: Core features can be delivered in stages (auth → books → AI → export)
- **Risk Management**: Early detection of integration issues between components
- **Customer Collaboration**: Regular feedback cycles ensure the platform meets user needs

---

## 2. Agile Principles Applied to This Project

### 2.1 The Four Values

| Agile Value | Application to eBook Creator |
|------------|--------------------------|
| **Individuals and interactions** over processes and tools | Close collaboration between frontend/backend developers and AI integration |
| **Working software** over comprehensive documentation | Functional AI-powered book creation prioritized over detailed docs |
| **Customer collaboration** over contract negotiation | Regular feedback from target users on AI-generated content quality |
| **Responding to change** over following a plan | Adaptive implementation based on AI API updates and user requirements |

### 2.2 The Twelve Principles

1. **Customer Satisfaction**: Deliver a working eBook platform early and continuously improve
2. **Welcome Changing Requirements**: Adapt AI integration as new capabilities emerge
3. **Frequent Delivery**: Deploy working features every 2 weeks
4. **Daily Collaboration**: Regular standups between frontend and backend teams
5. **Motivated Individuals**: Trust team members to deliver quality AI integrations
6. **Face-to-Face Communication**: Direct communication for complex AI prompt engineering
7. **Working Software**: Functional book creation and export as primary measure of progress
8. **Sustainable Development**: Maintain consistent pace throughout the project
9. **Continuous Attention**: Regular refactoring of AI prompts and API calls
10. **Simplicity**: Focus on core AI features that add most value
11. **Self-Organizing Teams**: Trust developers to determine best implementation approaches
12. **Regular Retrospectives**: Continuous improvement of development process

---

## 3. Scrum Framework Implementation

### 3.1 Project Structure

```
+------------------------------------------------------------------+
|                    PRODUCT BACKLOG                                  |
|  (All features, bugs, technical debt prioritized by value)         |
+-------------------------------+-----------------------------------+
                               |
                               v
+------------------------------------------------------------------+
|  SPRINT 1    |   SPRINT 2    |   SPRINT 3    |   SPRINT 4      |
|  (2 weeks)  |   (2 weeks)   |   (2 weeks)   |   (2 weeks)     |
+----------+--+----------+---+----------+---+----------+---------+
        |               |               |               |
        v               v               v               v
+------------------------------------------------------------------+
|              INCREMENT (Potentially Deployable Software)         |
+------------------------------------------------------------------+
```

### 3.2 Sprint Breakdown

#### Sprint 1: Foundation (Week 1-2)
**Goal**: Establish project infrastructure and core authentication

| Task | Description | Hours | Status |
|------|------------|-------|--------|
| 1.1 | Project setup (React + Express) | 8 | Done |
| 1.2 | MongoDB configuration | 4 | Done |
| 1.3 | JWT authentication system | 16 | Done |
| 1.4 | User registration/login UI | 12 | Done |
| 1.5 | Protected routes | 8 | Done |
| 1.6 | Dashboard layout | 8 | Done |

**Deliverable**: Working authentication system with dashboard

#### Sprint 2: Book Management (Week 3-4)
**Goal**: Core book creation and management features

| Task | Description | Hours | Status |
|------|------------|-------|--------|
| 2.1 | Book CRUD API | 16 | Done |
| 2.2 | Chapter management API | 16 | Done |
| 2.3 | Book creation form UI | 12 | Done |
| 2.4 | Chapter editor UI | 16 | Done |
| 2.5 | Cover image upload | 8 | Done |
| 2.6 | Book listing dashboard | 8 | Done |

**Deliverable**: Users can create, edit, and manage books with chapters

#### Sprint 3: AI Integration (Week 5-6)
**Goal**: Integrate Google Gemini and Stability AI

| Task | Description | Hours | Status |
|------|------------|-------|--------|
| 3.1 | Gemini API setup | 8 | Done |
| 3.2 | Outline generation endpoint | 16 | Done |
| 3.3 | Content generation endpoint | 24 | Done |
| 3.4 | Stability AI cover generation | 16 | Done |
| 3.5 | AI UI components | 16 | Done |
| 3.6 | Prompt optimization | 8 | Done |

**Deliverable**: AI-powered book creation with outline, content, and cover generation

#### Sprint 4: Export & Polish (Week 7-8)
**Goal**: Export functionality and final enhancements

| Task | Description | Hours | Status |
|------|------------|-------|--------|
| 4.1 | PDF export using PDFKit | 16 | Done |
| 4.2 | DOCX export using docx | 16 | Done |
| 4.3 | Export UI | 8 | Done |
| 4.4 | Responsive design testing | 8 | Done |
| 4.5 | Bug fixing | 16 | Done |
| 4.6 | Performance optimization | 8 | Done |

**Deliverable**: Fully functional eBook export in PDF and DOCX formats

---

## 4. Roles and Responsibilities

### 4.1 Team Structure

| Role | Responsibility | For This Project |
|------|---------------|------------------|
| **Product Owner** | Prioritize features, define acceptance criteria | Defining AI feature priorities |
| **Scrum Master** | Facilitate ceremonies, remove impediments | Coordinating team meetings |
| **Development Team** | Build and test features | Full-stack developers |

### 4.2 Responsibilities by Module

```
+------------------------------------------------------------------+
|                      PRODUCT OWNER                                 |
|  Define book creation features                                    |
|  Prioritize AI capabilities                                     |
|  Set acceptance criteria for export formats                    |
|  Review deliverables                                          |
+------------------------------------------------------------------+
                              |
                              v
+------------------------------------------------------------------+
|                       SCRUM MASTER                                |
|  Organize sprint planning and reviews                           |
|  Track progress and remove blockers                             |
|  Coordinate between frontend/backend                          |
|  Manage product backlog                                       |
+------------------------------------------------------------------+
                              |
                              v
+------------------------------------------------------------------+
|                    DEVELOPMENT TEAM                               |
|  Frontend Dev    | Backend Dev     | AI Specialist           |
|  - React UI       | - Express APIs  | - Gemini API           |
|  - Vite config   | - MongoDB       | - Stability AI         |
|  - Components    | - Auth           | - Prompts              |
+------------------------------------------------------------------+
```

---

## 5. Scrum Ceremonies

### 5.1 Sprint Planning (Every 2 Weeks - Monday)

**Duration**: 1-2 hours

**Agenda**:
1. Review product backlog
2. Select sprint goal
3. Break down tasks
4. Estimate effort
5. Commit to sprint backlog

**Example Sprint Goal**:
> "Enable users to generate chapter content using AI and export as PDF"

### 5.2 Daily Standup (Every Day - 9:00 AM)

**Duration**: 15 minutes

**Format** (3 questions):
1. What did I do yesterday?
2. What will I do today?
3. Are there any blockers?

**Example Updates**:
- Yesterday: Created content generation API endpoint
- Today: Working on AI UI component
- Blocker: Need Gemini API key for testing

### 5.3 Sprint Review (End of Sprint - Friday)

**Duration**: 1 hour

**Agenda**:
1. Demonstrate working features
2. Gather stakeholder feedback
3. Update product backlog
4. Discuss upcoming sprint

**Demonstration Checklist**:
- [ ] Authentication working
- [ ] Books can be created
- [ ] Chapters can be edited
- [ ] AI generates outline
- [ ] AI generates content
- [ ] PDF export works

### 5.4 Sprint Retrospective (End of Sprint - Friday)

**Duration**: 45 minutes

**Format**: "Start, Stop, Continue"

| Category | Example |
|----------|---------|
| **Start** | Using API testing tools locally |
| **Stop** | Waiting too long to test AI integration |
| **Continue** | Daily standups for coordination |

---

## 6. Artifacts

### 6.1 Product Backlog (Sorted by Priority)

| ID | Feature | Priority | Estimate |
|----|---------|----------|----------|
| PB-1 | User authentication | P0 (Critical) | 40 hours |
| PB-2 | Book CRUD | P0 (Critical) | 40 hours |
| PB-3 | Chapter management | P0 (Critical) | 32 hours |
| PB-4 | AI outline generation | P1 (High) | 24 hours |
| PB-5 | AI content generation | P1 (High) | 32 hours |
| PB-6 | AI cover generation | P2 (Medium) | 24 hours |
| PB-7 | PDF export | P2 (Medium) | 24 hours |
| PB-8 | DOCX export | P2 (Medium) | 24 hours |
| PB-9 | Profile management | P3 (Low) | 16 hours |
| PB-10 | Support tickets | P3 (Low) | 24 hours |

### 6.2 Sprint Backlog Example (Sprint 3)

| ID | Task | Assignee | Status |
|----|------|----------|--------|
| SB-3.1 | Setup Gemini API config | Backend Dev | Done |
| SB-3.2 | Create generateOutline endpoint | Backend Dev | Done |
| SB-3.3 | Create generateContent endpoint | Backend Dev | In Progress |
| SB-3.4 | Build AI wizard UI | Frontend Dev | Todo |
| SB-3.5 | Integrate Stability AI | Backend Dev | Todo |
| SB-3.6 | Test prompts | AI Specialist | Todo |

### 6.3 Burndown Chart

```
Story Points
    |
 80 |****
 70 |    ****
 60 |        ****
 50 |            ****
 40 |                ****
 30 |                    ****
 20 |                        ****
 10 |                            **
  0 +---------------------------------------->
     Sprint 1   2    3    4   5
```

---

## 7. Definition of Done (DoD)

### 7.1 Feature Completion Criteria

For a feature to be considered "Done":

- [ ] Code written and reviewed
- [ ] Unit tests passing (>80% coverage)
- [ ] Integration tests passing
- [ ] Documentation updated
- [ ] Deployed to staging environment
- [ ] QA approved
- [ ] Product Owner accepted

### 7.2 Specific DoD by Module

#### Authentication Module
- [ ] User can register with email/password
- [ ] User can login and receive JWT
- [ ] Protected routes require valid token
- [ ] Password is hashed using bcrypt

#### Book Management Module
- [ ] User can create new book
- [ ] User can add/edit/delete chapters
- [ ] User can reorder chapters
- [ ] User can upload cover image

#### AI Module
- [ ] AI generates relevant outline
- [ ] AI generates readable content
- [ ] AI generates usable cover image
- [ ] Error handling for API failures

#### Export Module
- [ ] PDF exports with proper formatting
- [ ] DOCX exports with styles
- [ ] Export includes cover page
- [ ] Download works correctly

---

## 8. Communication Plan

### 8.1 Communication Channels

| Channel | Purpose | Frequency |
|---------|---------|----------|
| Daily Standup | Status updates | Daily |
| Sprint Review | Demo and feedback | Bi-weekly |
| Slack/Teams | Quick questions | As needed |
| Email | Formal communication | As needed |
| Documentation | Reference | Always available |

### 8.2 Reporting Structure

```
Weekly Progress Report
----------------------
Sprint: [Number]
Progress: [X]% complete
Completed: [List of completed items]
In Progress: [List of in-progress items]
Blockers: [Any blocking issues]
Next Week: [Upcoming tasks]
```

---

## 9. Risk Management

### 9.1 Identified Risks

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| AI API rate limits | High | Medium | Implement caching, queue system |
| API key exposure | Critical | Low | Use environment variables |
| MongoDB connection issues | High | Low | Implement retry logic |
| Export format errors | Medium | Medium | Comprehensive testing |
| Performance issues | Medium | Medium | Optimize queries |

### 9.2 Contingency Plans

1. **AI API Downtime**: Cache previous responses, offer user manual entry
2. **Database Issues**: Implement connection pooling, backup strategy
3. **Export Failures**: Provide fallback format options

---

## 10. Tools and Technologies

### 10.1 Development Tools

| Purpose | Tool |
|---------|------|
| Project Management | Trello/Jira/GitHub Projects |
| Version Control | Git + GitHub |
| Code Review | GitHub Pull Requests |
| CI/CD | GitHub Actions |
| Testing | Jest/Mocha |
| Documentation | Confluence/Notion |

### 10.2 Project Management Board

```
Sprint 4 Board
--------------
+---------+---------+---------+---------+
|  TO DO   | IN PROG |  REVIEW |  DONE   |
+---------+---------+---------+---------+
|PDF Exp  |DOCX Exp |Respons  |Auth    |
|         |         |Test     |Books   |
|         |         |         |Chapters|
+---------+---------+---------+---------+
```

---

## 11. Timeline Summary

### 11.1 Project Schedule

| Phase | Duration | Activities |
|-------|----------|------------|
| **Sprint 1** | Week 1-2 | Foundation & Auth |
| **Sprint 2** | Week 3-4 | Book Management |
| **Sprint 3** | Week 5-6 | AI Integration |
| **Sprint 4** | Week 7-8 | Export & Polish |
| **Buffer** | Week 9 | Testing & Deployment |

### 11.2 Milestones

| Milestone | Date | Deliverable |
|-----------|------|-------------|
| M1 | End Week 2 | Authentication System |
| M2 | End Week 4 | Book Management |
| M3 | End Week 6 | AI Features |
| M4 | End Week 8 | Export Functionality |
| M5 | End Week 9 | Production Deployment |

---

## 12. Conclusion

This Agile Development Methodology provides a structured approach to building the eBook Creator application. By following Scrum principles:

1. **Iterative Development**: Break down complex features into manageable sprints
2. **Continuous Feedback**: Regular reviews ensure the product meets user needs
3. **Adaptability**: Easy to pivot when requirements change
4. **Transparency**: Clear visibility into project progress
5. **Quality**: Definition of Done ensures consistent quality

The framework enables the development team to deliver a high-quality AI-powered eBook creation platform efficiently and effectively.

---

*Document prepared for eBook Creator MCA Final Year Project*