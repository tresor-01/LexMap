You are a senior full-stack engineer. Build LexMap — a collaborative, real-time legal document analyzer for startups and legal teams in Rwanda's growing startup ecosystem.

---

## PRODUCT OVERVIEW

LexMap lets multiple users upload legal contracts, analyze them for risk using an LLM (Claude API), and collaborate live on annotations — like Google Docs, but for legal risk detection.

---

## CORE FEATURES

### 1. Document Upload & Parsing
- Users upload PDF or .docx contracts
- Backend parses and segments document into individual clauses/sections
- Each clause is stored with its position, raw text, and page reference

### 2. AI-Powered Risk Analysis (Claude API)
- On upload, each clause is sent to the Claude API with this system prompt:
  "You are a legal risk analyst. Analyze the following contract clause and return JSON with:
   { riskScore: 0-100, riskType: 'liability'|'ambiguity'|'missing'|'compliance'|'none', summary: string, suggestion: string }"
- Results are stored in PostgreSQL and displayed as color-coded highlights:
  - Green (0–30): Low risk
  - Yellow (31–60): Medium risk
  - Red (61–100): High risk
- A document-level summary card shows: total clauses, avg risk score, top 3 risky clauses

### 3. Real-Time Collaboration (WebSockets)
- Multiple users in the same document session see each other's cursors and highlights
- Annotations (comments) are created per clause
- When a user posts a comment, all collaborators in the session see it instantly
- Use socket.io for the WebSocket layer
- Session state is: { documentId, users: [{ id, name, color, cursorPosition }], annotations: [...] }

### 4. Annotation System
- Users can click any clause to open a side panel
- Side panel shows: risk analysis result, existing comments, and a text input to add new comment
- Comments include: author name, timestamp, text
- Comments are persisted in PostgreSQL

### 5. Auth (Basic)
- Email/password auth using JWT
- User has: id, name, email, avatar color (randomly assigned)

---

## TECH STACK

### Frontend: React + TypeScript + Vite
- React Router for pages: /login, /dashboard, /documents/:id
- Zustand for global state (auth, document, collaborators)
- socket.io-client for WebSocket connection
- PDF rendering via react-pdf or pdf.js
- Tailwind CSS for styling
- Design aesthetic: Dark, editorial, refined — think legal-tech product for African founders. Use a color palette of deep navy (#0D1B2A), warm white (#F4F0E6), and accent gold (#C9A84C). Typography: "DM Serif Display" for headings, "IBM Plex Mono" for clause text. Make it feel like a premium legal product, not a dev tool.

### Backend: Node.js + TypeScript + Express
- REST API for: auth, document CRUD, clause CRUD, annotations CRUD
- socket.io server for real-time collaboration
- Multer for file uploads
- pdfparse or mammoth.js for document parsing
- Anthropic SDK (@anthropic-ai/sdk) for AI analysis
- PostgreSQL via Prisma ORM

### Database: PostgreSQL (via Prisma)
- Models:
  - User { id, name, email, passwordHash, createdAt }
  - Document { id, title, uploadedBy, createdAt, status }
  - Clause { id, documentId, index, rawText, pageRef, riskScore, riskType, summary, suggestion }
  - Annotation { id, clauseId, authorId, text, createdAt }
  - DocumentSession { id, documentId, userId, joinedAt }

---

## FOLDER STRUCTURE

/lexmap
  /client          → React frontend
  /server          → Node.js backend
  /postegres sql          → postgress schema + migrations
 
  README.md

---

## API ROUTES

POST   /api/auth/register
POST   /api/auth/login
POST   /api/documents/upload        → triggers async AI analysis
GET    /api/documents/:id            → returns document + clauses
GET    /api/documents/:id/clauses    → all clauses with risk data
POST   /api/annotations              → create annotation
GET    /api/annotations/:clauseId    → get annotations for a clause

WebSocket events:
  client → server: "join-document", "cursor-move", "add-annotation"
  server → client: "user-joined", "user-left", "cursor-update", "new-annotation"

---

## DELIVERABLES

1. Full working codebase for both client and server
2. Prisma schema with seed data (2 sample users, 1 sample document with 5 clauses)
3. .env.example with all required variables (DATABASE_URL, ANTHROPIC_API_KEY, JWT_SECRET, etc.)
4. README with setup instructions and architecture diagram in ASCII
5. The AI analysis should be non-blocking — upload returns immediately, analysis runs async and pushes results via WebSocket when done

---

## CONSTRAINTS
- No mocking — use real Claude API calls
- Handle rate limits: queue clause analysis with 300ms delay between requests
- Error states: show "Analysis pending...", "Analysis failed", or risk data depending on clause status
- Mobile-responsive layout (document list + basic clause view on mobile)