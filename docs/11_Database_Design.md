Database Design
Project

Nexus AI

Version 1.0

Overview

Nexus AI uses PostgreSQL as its primary relational database.

The database stores:

User Accounts
Authentication
Uploaded Files
AI Conversations
Chat History
Knowledge Base
Settings
Logs

The database is normalized to reduce duplication and improve maintainability.

Why PostgreSQL?

We chose PostgreSQL because it provides:

Excellent performance
ACID compliance
JSON support
Scalability
Strong security
Wide industry adoption
Easy integration with FastAPI
Database Design Principles
One responsibility per table
Avoid duplicated data
Use UUIDs for primary keys
Store timestamps
Use foreign keys
Soft delete where appropriate
Scalable relationships
Main Entities

Version 1 (MVP) includes:

Users

Profiles

Chats

Messages

Documents

Knowledge Base

Settings

Sessions
Entity Relationship Diagram (Version 1)
                 USERS
                   │
        ┌──────────┴──────────┐
        │                     │
        ▼                     ▼
    PROFILES              SETTINGS
        │
        │
        ▼
      CHATS
        │
        ▼
    MESSAGES
        │
        ▼
   DOCUMENTS
        │
        ▼
 KNOWLEDGE_BASE
Table 1 — Users

Purpose

Stores authentication information.

Fields

Column	Type
id	UUID
email	VARCHAR
password_hash	TEXT
is_verified	BOOLEAN
created_at	TIMESTAMP
updated_at	TIMESTAMP
Table 2 — Profiles

Stores user information.

Fields

Column	Type
id	UUID
user_id	UUID
full_name	VARCHAR
avatar	TEXT
bio	TEXT
timezone	VARCHAR

Relationship

One User → One Profile

Table 3 — Chats

Stores conversations.

Fields

Column	Type
id	UUID
user_id	UUID
title	VARCHAR
created_at	TIMESTAMP

Relationship

One User → Many Chats

Table 4 — Messages

Stores every message.

Fields

Column	Type
id	UUID
chat_id	UUID
role	VARCHAR
content	TEXT
tokens	INTEGER
created_at	TIMESTAMP

Relationship

One Chat → Many Messages

Table 5 — Documents

Stores uploaded files.

Fields

Column	Type
id	UUID
user_id	UUID
filename	VARCHAR
file_type	VARCHAR
file_size	INTEGER
storage_path	TEXT
uploaded_at	TIMESTAMP

Relationship

One User → Many Documents

Table 6 — Knowledge Base

Stores processed documents.

Fields

Column	Type
id	UUID
document_id	UUID
chunk_text	TEXT
embedding_id	VARCHAR
page_number	INTEGER

Relationship

One Document → Many Chunks

Table 7 — Settings

Stores user preferences.

Fields

Column	Type
id	UUID
user_id	UUID
theme	VARCHAR
language	VARCHAR
ai_model	VARCHAR
Sessions

Stores login sessions.

Fields

Column	Type
id	UUID
user_id	UUID
token	TEXT
expires_at	TIMESTAMP
Database Relationships
User

↓

Profile

↓

Chats

↓

Messages

↓

Documents

↓

Knowledge Base
Future Tables

Version 2

Teams
Organizations
Projects
Tasks
Notifications
AI Agents
Automations
Meetings
Emails
Analytics
Security Considerations
Passwords are hashed
JWT authentication
No plaintext passwords
Foreign key constraints
Prepared SQL queries (through ORM)
Conclusion

The database is modular and designed for future growth. New modules can be added without redesigning the existing schema.