## Recent Projects

### Project 1: Developing c2c python package which helps internal teams understands and document any code file using ai and publish it to confluence page, developed the full pipeline end to end

### project 2 : Knowledgebase for teams using Gen AI
 A team-oriented document management and intelligent Q&A system that leverages RAG (Retrieval-Augmented Generation) technology to help teams organize, search, and extract insights from their
  documents using AI.

  Key Features

  Document Management
  - Multi-format document upload support (PDF, DOCX, TXT, Markdown)
  - Asynchronous document processing with background workers
  - Document list view with processing status tracking
  - Automatic text extraction and intelligent chunking

  AI-Powered Capabilities
  - Vector-based semantic search across all documents
  - RAG-powered question answering with source attribution
  - Context-aware responses using retrieved document chunks
  - Embedding generation using Sentence Transformers

  User Management
  - Secure user authentication (Register/Login)
  - JWT-based session management
  - Password hashing with bcrypt

  Technology Stack

  Backend
  - FastAPI - Modern Python web framework
  - PostgreSQL - Relational database for metadata
  - Qdrant - Vector database for embeddings
  - Redis + RQ - Background job processing
  - Groq - LLM API for answer generation
  - Sentence Transformers - Text embedding models
  - PyPDF2 & python-docx - Document text extraction

  Frontend
  - React 19 - UI framework
  - Vite - Fast build tool and dev server
  - Axios - HTTP client
  - Context API - State management

  Infrastructure & DevOps
  - Kubernetes - Container orchestration
  - Docker - Containerization
  - Nginx - Web server and reverse proxy
  - Microservices architecture with separate API and worker services

  Architecture Pattern: Microservices-based RAG application with async processing, designed for scalability and team collaboration.



### project 3 : Expense Analyzer and split management app using Gen AI
ExpenseAnalyzer is a comprehensive expense management platform that combines AI-powered bank statement analysis with collaborative expense splitting capabilities.

  Core Features

  1. AI-Powered Bank Statement Analysis
  - Upload multiple bank statement screenshots via drag-and-drop
  - Automatic expense extraction using AI vision technology (Google Gemini)
  - Multi-language support (Japanese and English)
  - Intelligent expense categorization (Food, Transport, Shopping, Bills, Entertainment, etc.)
  - Visual reports with charts showing spending breakdowns by category
  - Detailed transaction table sorted by date with currency conversion to JPY

  2. Group Expense Splitting
  - Create and manage multiple expense groups
  - Invite members by email to share expenses
  - Add expenses with customizable split ratios (not limited to equal splits)
  - Track who paid for each expense and who owes money
  - Real-time balance calculations per member
  - Settlement tracking with options to mark individual or bulk settlements
  - View complete expense history with settled/unsettled status

  3. Real-Time Synchronization
  - Instant updates across all devices and users
  - Multi-tab support with automatic refresh
  - Live balance updates when expenses are added or settled

  4. Secure User Management
  - Email/password authentication
  - Personal profile management
  - Group-based access control (only owners can manage groups)
  - Row-level security protecting user data

  Technology Stack

  Built with React, TypeScript, Supabase (backend/database), and Tailwind CSS for a modern, responsive user experience.


