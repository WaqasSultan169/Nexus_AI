Frontend Architecture
Project

Nexus AI

Version 1.0

Overview

The frontend is built with:

React
TypeScript
Vite
Tailwind CSS

The architecture follows a feature-based structure to improve scalability and maintainability.

Project Structure

Replace the default Vite src folder with:

frontend/
└── src/
    ├── api/
    ├── assets/
    ├── components/
    │   ├── common/
    │   ├── forms/
    │   ├── layout/
    │   └── ui/
    ├── config/
    ├── contexts/
    ├── features/
    │   ├── auth/
    │   ├── dashboard/
    │   ├── chat/
    │   ├── documents/
    │   ├── knowledge/
    │   └── settings/
    ├── hooks/
    ├── layouts/
    ├── pages/
    ├── routes/
    ├── services/
    ├── store/
    ├── styles/
    ├── types/
    ├── utils/
    ├── App.tsx
    └── main.tsx
Folder Responsibilities
api/

Axios instance and API configuration.

components/

Reusable UI components.

Examples:

Button
Modal
Card
Input
Sidebar
Navbar
features/

Business modules.

Each feature keeps its own:

Components
Hooks
API calls
Types

Example:

features/
└── chat/
    ├── components/
    ├── hooks/
    ├── services/
    ├── types.ts
    └── index.ts
hooks/

Reusable custom hooks.

Examples:

useAuth
useDebounce
useTheme
services/

Business logic and API calls.

Examples:

auth.service.ts
chat.service.ts
document.service.ts
types/

Shared TypeScript interfaces.

Example:

export interface User {
  id: string;
  name: string;
  email: string;
}
utils/

Utility functions.

Examples:

formatDate()
truncateText()
downloadFile()
Routing

We'll use React Router.

Example routes:

/

/login

/register

/dashboard

/chat

/documents

/knowledge

/settings

/profile
Layout Structure

Public Layout

Login
Register

Private Layout

Dashboard
Chat
Documents
Settings
State Management

We'll use:

React Context → Authentication & Theme
TanStack Query → Server State
Local State → UI interactions
API Layer

Create a single Axios instance:

api/
└── axios.ts

Responsibilities:

Base URL
JWT token
Request interceptor
Response interceptor
Error handling
Naming Conventions

Components:

ChatWindow.tsx

DocumentCard.tsx

Navbar.tsx

Hooks:

useAuth.ts

useChat.ts

useUpload.ts

Pages:

DashboardPage.tsx

LoginPage.tsx

ProfilePage.tsx
Styling

We'll use:

Tailwind CSS
CSS Variables
Responsive Design
Dark/Light Mode (Future)
Best Practices
Reusable components
Small component size
Feature-based organization
Strict TypeScript typing
Lazy loading for pages
Avoid duplicate logic
Frontend Flow
User

↓

React Component

↓

Custom Hook

↓

Service

↓

Axios

↓

Backend API

↓

Response

↓

UI Update