# Documentation Templates

Complete templates for all documentation types. Use these as starting points and customize based on actual codebase.

---

## 01-System-Design.md

```markdown
# 01 - System Design

## Overview
[2-3 sentences describing what the system does and for whom. Include the main value proposition.]

## Architecture
[High-level architecture description covering:]
- **Frontend:** [Framework, key libraries]
- **Backend:** [Framework, key libraries]
- **Database:** [Type, ORM, key patterns]
- **External Services:** [Third-party integrations]

## System Boundaries & External Integrations
1. **[Service Name]:** [Purpose and how it integrates]
2. **[Service Name]:** [Purpose and how it integrates]
3. **[Service Name]:** [Purpose and how it integrates]

## Data Flow
1. **[Flow Name]:**
   [Step-by-step description of data flow]
   - Step 1
   - Step 2
   - Step 3

2. **[Flow Name]:**
   [Step-by-step description]

## Architecture Diagram

```text
[Component A] ──── connection ────► [Component B]
       │                                    │
       │ data flow                          │ response
       ▼                                    ▼
[Component C] ◄──────────────────── [Component D]
       │
       └──► [External Service]
```

## Current Status

| Feature | Status | Version |
|---------|--------|---------|
| [Feature 1] | ✅ Complete | v1.0.0 |
| [Feature 2] | ⏳ In Progress | v1.1.0 |
| [Feature 3] | ❌ Planned | v1.2.0 |

**Updated:** [version] - [brief change description]
```

---

## 02-Design-Patterns.md

```markdown
# 02 - Design Patterns

This project leverages several established software design patterns to ensure scalability, maintainability, and clean separation of concerns.

## 1. [Pattern Name]

- **Application:** [How it's used in this project with specific file references]
- **Why:** [Benefits and reasoning for choosing this pattern]
- **Example:**
  ```typescript
  // src/path/to/example.ts
  // Brief code example showing the pattern
  ```

## 2. [Pattern Name]

- **Application:** [How it's used]
- **Why:** [Benefits]
- **Example:**
  ```typescript
  // Code example
  ```

## Pattern Summary

| Pattern | Location | Purpose |
|---------|----------|---------|
| [Pattern 1] | `src/path/` | [Purpose] |
| [Pattern 2] | `src/path/` | [Purpose] |
```

---

## 03-Database-Design.md

```markdown
# 03 - Database Design

## Database Overview

- **Type:** [SQLite/PostgreSQL/MySQL/MongoDB]
- **ORM:** [Prisma/TypeORM/Sequelize/etc.]
- **Connection:** [Connection string pattern or location]

## Schema

### [Table Name]

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | INTEGER | PRIMARY KEY, AUTO_INCREMENT | Unique identifier |
| created_at | TIMESTAMP | DEFAULT NOW | Creation timestamp |
| updated_at | TIMESTAMP | ON UPDATE NOW | Last update timestamp |

**Indexes:**
- `idx_[table]_[column]` on `[column]` for [reason]

### [Table Name]

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| ... | ... | ... | ... |

## Relationships

```text
[User] 1 ──────< [Post] >────── 1 [Category]
  │                   │
  └────── 1 ─────< [Comment]
```

- **User → Post:** One-to-Many (user_id foreign key)
- **Post → Category:** Many-to-One (category_id foreign key)
- **User → Comment:** One-to-Many (user_id foreign key)

## Migrations

```bash
# Create migration
npm run migration:create -- --name [migration_name]

# Run migrations
npm run migration:up

# Rollback
npm run migration:down
```

## Query Patterns

### Common Queries

```typescript
// Example: Get user with posts
const userWithPosts = await prisma.user.findUnique({
  where: { id },
  include: { posts: true }
});
```

**Updated:** [version] - [brief change description]
```

---

## 04-Tech-Stack.md

```markdown
# 04 - Tech Stack

## Frontend

| Technology | Version | Purpose |
|------------|---------|---------|
| React | 19.x | UI Framework |
| Vite | 6.x | Build Tool |
| TypeScript | 5.x | Type Safety |
| TailwindCSS | 3.x | Styling |

## Backend

| Technology | Version | Purpose |
|------------|---------|---------|
| NestJS | 11.x | API Framework |
| Prisma | 5.x | ORM |
| SQLite | 3.x | Database (dev) |

## Dev Tools

| Tool | Purpose |
|------|---------|
| ESLint | Linting |
| Prettier | Formatting |
| Vitest | Testing |

## External Services

| Service | Purpose | Integration |
|---------|---------|-------------|
| Google Gemini | AI Engine | REST API |
| LINE Notify | Notifications | Webhook |

## Package Manager

- **Primary:** [npm/yarn/pnpm]
- **Lockfile:** [package-lock.json/yarn.lock/pnpm-lock.yaml]

**Updated:** [version] - [brief change description]
```

---

## 05-Project-Structure.md

```markdown
# 05 - Project Structure

```
/
├── README.md                 # Project overview and quick start
├── .env.example              # Environment variable template
├── .gitignore
├── package.json              # Dependencies and scripts
├── tsconfig.json
├── vite.config.ts
├── index.html
├── docs/                     # Documentation (you are here)
│   ├── 01-System-Design.md
│   ├── 02-Design-Patterns.md
│   └── ...
├── src/                      # Frontend source
│   ├── App.tsx
│   ├── main.tsx
│   ├── components/           # Reusable UI components
│   ├── pages/               # Route-level components
│   ├── hooks/               # Custom React hooks
│   ├── utils/               # Utility functions
│   └── types/               # TypeScript types
└── server/                  # Backend source
    ├── index.ts             # Entry point
    ├── controllers/         # Route handlers
    ├── services/            # Business logic
    └── repositories/        # Data access
```

## Directory Responsibilities

### `/src`
Core frontend application containing React components, styles, and routing logic.

### `/src/components`
Reusable UI elements not tied to specific routes.
- `Layout.tsx` - Main structural wrapper
- `Sidebar.tsx` - Navigation component

### `/src/pages`
Top-level components for each route.
- `Dashboard.tsx` - Main dashboard view
- `Settings.tsx` - User settings

### `/server`
Backend API with layered architecture.
- `controllers/` - HTTP request handling
- `services/` - Business logic
- `repositories/` - Database operations

### `/docs`
Comprehensive documentation for developers and contributors.

**Updated:** [version] - [brief change description]
```

---

## 06-API-Documentation.md

```markdown
# 06 - API Documentation

## Base URL

```
Development: http://localhost:4000/api/v1
Production: https://api.example.com/api/v1
```

## Authentication

All authenticated endpoints require a Bearer token:

```http
Authorization: Bearer <token>
```

### Get Token

```http
POST /auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "expiresIn": 3600
}
```

## Endpoints

### Users

#### GET /users

Get all users (paginated).

**Query Parameters:**
| Param | Type | Required | Description |
|-------|------|----------|-------------|
| page | int | No | Page number (default: 1) |
| limit | int | No | Items per page (default: 10) |

**Response:**
```json
{
  "data": [...],
  "total": 100,
  "page": 1,
  "limit": 10
}
```

#### POST /users

Create a new user.

**Body:**
```json
{
  "name": "John Doe",
  "email": "john@example.com"
}
```

**Response:** `201 Created`

## Error Responses

All errors follow this format:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Email is required",
    "details": {...}
  }
}
```

### Error Codes

| Code | Status | Description |
|------|--------|-------------|
| VALIDATION_ERROR | 400 | Invalid request data |
| UNAUTHORIZED | 401 | Missing or invalid token |
| FORBIDDEN | 403 | Insufficient permissions |
| NOT_FOUND | 404 | Resource not found |
| INTERNAL_ERROR | 500 | Server error |

**Updated:** [version] - [brief change description]
```

---

## 07-Setup-Installation.md

```markdown
# 07 - Setup & Installation

## Prerequisites

- Node.js 18+ (LTS recommended)
- npm 9+ or yarn 1.22+ or pnpm 8+
- [Other requirements]

## Quick Start

```bash
# Clone repository
git clone https://github.com/org/repo.git
cd repo

# Install dependencies
npm install

# Setup environment variables
cp .env.example .env

# Run database migrations
npm run db:migrate

# Start development server
npm run dev
```

## Environment Variables

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| PORT | Server port | No | 4000 |
| DATABASE_URL | Database connection | Yes | - |
| API_KEY | External API key | Yes | - |
| NODE_ENV | Environment | No | development |

## Available Scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run test` | Run tests |
| `npm run lint` | Run linter |
| `npm run db:migrate` | Run database migrations |

## Project Setup (Detailed)

### 1. Clone and Install

```bash
git clone https://github.com/org/repo.git
cd repo
npm install
```

### 2. Environment Configuration

Create `.env` file:
```env
PORT=4000
DATABASE_URL="file:./dev.db"
API_KEY="your-api-key"
```

### 3. Database Setup

```bash
npm run db:migrate
npm run db:seed  # Optional: seed test data
```

### 4. Run Development Server

```bash
npm run dev
```

Application will be available at `http://localhost:4000`

## Troubleshooting

### Common Issues

**Port already in use:**
```bash
# Find and kill process
lsof -i :4000
kill -9 <PID>
```

**Database locked:**
```bash
# Delete and re-run migrations
rm -f dev.db
npm run db:migrate
```

**Updated:** [version] - [brief change description]
```

---

## 08-Contribution-Guide.md

```markdown
# 08 - Contribution Guide

Thank you for your interest in contributing! This guide will help you get started.

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/YOUR_USERNAME/repo.git`
3. Install dependencies: `npm install`
4. Create a branch: `git checkout -b feature/my-feature`

## Development Workflow

1. **Create a branch** from `main`
2. **Make changes** following code standards
3. **Run tests:** `npm run test`
4. **Run linter:** `npm run lint`
5. **Commit changes** using conventional commits
6. **Push branch:** `git push origin feature/my-feature`
7. **Open Pull Request** with description

## Code Standards

### Linting

We use ESLint with TypeScript rules:

```bash
npm run lint        # Check for issues
npm run lint:fix    # Auto-fix issues
```

### Formatting

Prettier handles code formatting:

```bash
npm run format      # Format all files
```

### Testing

Write tests for new features:

```bash
npm run test        # Run all tests
npm run test:watch  # Watch mode
npm run test:coverage  # Coverage report
```

## Commit Convention

We follow [Conventional Commits](https://www.conventionalcommits.org/):

| Type | Description |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation changes |
| `refactor` | Code refactoring |
| `test` | Adding tests |
| `chore` | Maintenance tasks |

**Examples:**
```
feat: add user authentication
fix: resolve login redirect issue
docs: update API documentation
refactor: simplify user service
```

## Pull Request Process

1. Ensure all tests pass
2. Update documentation if needed
3. Add tests for new features
4. Request review from maintainers
5. Address review feedback

## Code Review Checklist

- [ ] Code follows project style
- [ ] Tests are included
- [ ] Documentation is updated
- [ ] No new warnings
- [ ] PR description is clear

## Need Help?

- Open a Discussion on GitHub
- Join our Discord: [link]
- Email: maintainers@example.com

**Updated:** [version] - [brief change description]
```

---

## 09-Design-System.md

```markdown
# 09 - Design System

## Color Palette

### Primary Colors

```css
--primary: #FF6B00          /* Main brand color */
--primary-light: #FF8C33    /* Hover states */
--primary-dark: #E66000     /* Active states */
```

### Secondary Colors

```css
--secondary: #00B900        /* Success/Active */
--text-main: #2D231C        /* Primary text */
--text-muted: #8A7E75       /* Secondary text */
--border: #EBE5DE           /* Borders */
--background: #FCF9F8       /* Page background */
```

### Semantic Colors

```css
--success: #10B981
--warning: #F59E0B
--error: #EF4444
--info: #3B82F6
```

## Typography

### Font Families

```css
--font-sans: 'Inter', system-ui, sans-serif;
--font-mono: 'JetBrains Mono', monospace;
```

### Font Sizes

| Name | Size | Usage |
|------|------|-------|
| xs | 12px | Captions, labels |
| sm | 14px | Body small, buttons |
| base | 16px | Body text |
| lg | 18px | Lead text |
| xl | 20px | Headings |
| 2xl | 24px | Section headers |
| 3xl | 30px | Page titles |

## Spacing

| Token | Size | Usage |
|-------|------|-------|
| 1 | 4px | Tight spacing |
| 2 | 8px | Default gap |
| 4 | 16px | Section padding |
| 6 | 24px | Card padding |
| 8 | 32px | Page margins |

## Components

### Button

```tsx
// Primary button
<button className="bg-primary text-white px-4 py-2 rounded-lg">
  Click me
</button>

// Secondary button
<button className="border border-primary text-primary px-4 py-2 rounded-lg">
  Click me
</button>
```

### Card

```tsx
<div className="bg-white rounded-lg shadow-sm border border-border p-4">
  Card content
</div>
```

## Icons

We use **Material Symbols Outlined** from Google Fonts:

```tsx
import { Home, Settings, User } from '@mui/icons-material';

<Home fontSize="small" />
<Settings fontSize="medium" />
<User fontSize="large" />
```

## Animation

### Transitions

```css
--transition-fast: 150ms ease;
--transition-base: 200ms ease;
--transition-slow: 300ms ease;
```

### Hover Effects

```css
.hover-lift {
  transition: transform 200ms ease;
}
.hover-lift:hover {
  transform: translateY(-2px);
}
```

**Updated:** [version] - [brief change description]
```

---

## BRAND-GUIDELINES.md

```markdown
# [Project Name] Brand Guidelines

## Logo System

### Logo Files

| File | Size | Usage |
|------|------|-------|
| `logo.svg` | 400x400px | App icons, splash screens |
| `logo-icon.svg` | 120x120px | Sidebar, favicon |
| `logo-horizontal.svg` | 300x80px | Email signatures, headers |

## Color Palette

### Primary Colors

```css
--primary: #XXXXXX          /* Main brand color */
--primary-light: #XXXXXX    /* Lighter variant */
--primary-dark: #XXXXXX     /* Darker variant */
```

### Gradients

```css
/* Primary gradient */
linear-gradient(135deg, #XXXXXX 0%, #XXXXXX 100%)
```

## Logo Clear Space

- **Minimum clear space:** 1/4 of logo height
- **Minimum size:** 32px height for digital

## Logo Misuse

**DON'T:**
- ❌ Change logo colors
- ❌ Stretch or distort
- ❌ Add effects (shadows, bevels)
- ❌ Rotate or flip
- ❌ Place on busy backgrounds

**DO:**
- ✅ Use provided SVG files
- ✅ Maintain clear space
- ✅ Ensure sufficient contrast

## Brand Voice

### Tone
- **Friendly:** Warm, approachable
- **Professional:** Trustworthy, competent
- **[Additional tone]:** [Description]

### Language
- Use "[ProjectName]" (not "[ProjectName] Platform" or "[ProjectName] App")
- Refer to users as "you" not "users"

### Examples
- ✅ "[ProjectName] helps you manage tasks"
- ❌ "The [ProjectName] Platform enables task management"

## Usage Examples

### Sidebar Navigation
```tsx
<div className="w-12 h-12">
  <img src="/logo-icon.svg" alt="[ProjectName]" />
</div>
```

### Email Signature
```html
<img src="logo-horizontal.svg" alt="[ProjectName]" width="180" />
```

**Last Updated:** [Date]
**Version:** [Version]
```

---

## UPDATE-SUMMARY.md

```markdown
## Documentation Update Summary

### Files Updated ([version] - [date])

1. ✅ **docs/XX-Topic.md**
   - [Change 1]
   - [Change 2]

2. ✅ **docs/YY-Topic.md**
   - [Change 1]

### New Files Created

1. ✅ **path/to/file.ts**
   - [Purpose]

2. ✅ **docs/new-topic.md**
   - [Purpose]

### Files Deleted

1. ❌ **path/to/old-file.ts**
   - [Reason]

---

All documentation has been updated to reflect:
- [Major change 1]
- [Major change 2]
- [Major change 3]
```

---

## Changelog Template (version-X.X.X.md)

```markdown
# [Project Name] Changelog - Version X.X.X

**Release Date:** [Month DD, YYYY]
**Version:** X.X.X
**Codename:** "[Codename]"

---

## Overview

[2-3 sentences about this release]

---

## Major Features

### [Feature Name]

[Detailed description of the feature]

#### Core Features
- **[Feature 1]:** [Description]
- **[Feature 2]:** [Description]
- **[Feature 3]:** [Description]

#### Technical Implementation
- **[Technology]:** [How it's used]
- **[Library]:** [Purpose]

---

## File Structure

### New Files Created

#### [Category]
- `path/to/file.ts` - [Purpose]
- `path/to/another.ts` - [Purpose]

### Files Updated

#### Core
- `src/main.ts` - [Changes]

#### Components
- `src/components/X.tsx` - [Changes]

---

## Technical Details

### [Topic] Configuration

```typescript
// Example configuration
{
  "key": "value"
}
```

### Usage Pattern

```typescript
// Example usage
import { Component } from './component';

const result = Component.doSomething();
```

---

## Testing

### Manual Testing Completed

- ✅ [Test case 1]
- ✅ [Test case 2]
- ✅ [Test case 3]

---

## Documentation Updates

### Updated Files
- `docs/path/to/file.md` - [Changes]

---

## Known Issues

[None reported / List of known issues]

---

## Next Steps ([next version])

### High Priority
1. [Task 1]
2. [Task 2]

### Medium Priority
1. [Task 1]
2. [Task 2]

---

**Full Changelog:** https://github.com/[org]/[repo]/compare/vX.X.X...vX.Y.Z
```

---

## Milestone Template

```markdown
# Milestone: [Feature Name]

**Status:** 🚧 In Progress / ✅ Completed
**Priority:** High / Medium / Low
**Version:** vX.X.X
**Created:** [Month DD, YYYY]
**Last Updated:** [Month DD, YYYY]

---

## Overview

[Detailed description of the milestone and its goals]

### Goals
- ✅ [Completed goal]
- ⏳ [In-progress goal]
- ❌ [Not-started goal]

### Non-Goals
- ❌ [Out of scope item 1]
- ❌ [Out of scope item 2]

---

## Current State Analysis

[Analysis of existing code/infrastructure before implementation]

---

## Technical Architecture

### [Component 1]

[Description and technical decisions]

```
[Code structure or diagram]
```

### [Component 2]

[Description]

---

## Implementation Plan

### Phase 1: [Name] ([Duration])

#### Tasks
- [x] [Task 1]
- [x] [Task 2]
- [ ] [Task 3]

#### Deliverables
- ✅ [Deliverable 1]
- ✅ [Deliverable 2]

### Phase 2: [Name] ([Duration])

#### Tasks
- [ ] [Task 1]
- [ ] [Task 2]

---

## Success Metrics

### Quantitative
- ✅ [Metric target 1]
- ✅ [Metric target 2]

### Qualitative
- ✅ [Quality target 1]
- ✅ [Quality target 2]

---

## Risks & Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| [Risk 1] | High/Medium/Low | [Strategy] |
| [Risk 2] | High/Medium/Low | [Strategy] |

---

## Acceptance Criteria

### Must Have
- [x] [Criteria 1]
- [x] [Criteria 2]
- [ ] [Criteria 3]

### Nice to Have
- [ ] [Criteria 1]
- [ ] [Criteria 2]

---

## Test Results

### [Test Category]

| Test | Status | Notes |
|------|--------|-------|
| [Test 1] | ✅ Pass | [Notes] |
| [Test 2] | ⏳ Pending | [Notes] |
| [Test 3] | ❌ Fail | [Notes] |

---

**Next Step:** [What happens next]
```

---

## Milestone Test Results Template

```markdown
# Test Results: [Feature Name]

**Date:** [Month DD, YYYY]
**Tester:** [Name or "Automated"]
**Environment:** Development / Staging / Production

---

## Test Summary

| Category | Passed | Failed | Skipped |
|----------|--------|--------|---------|
| Unit Tests | 10 | 0 | 0 |
| Integration Tests | 5 | 1 | 0 |
| E2E Tests | 3 | 0 | 0 |
| **Total** | **18** | **1** | **0** |

---

## Detailed Results

### Unit Tests

| Test | Status | Duration |
|------|--------|----------|
| should render component | ✅ Pass | 12ms |
| should handle click | ✅ Pass | 8ms |
| should validate input | ✅ Pass | 15ms |

### Integration Tests

| Test | Status | Duration | Notes |
|------|--------|----------|-------|
| should fetch data | ✅ Pass | 145ms | |
| should save form | ❌ Fail | 230ms | Timeout |

---

## Failed Tests

### should save form

**Error:** Timeout waiting for response

**Expected:** Form saves within 200ms
**Actual:** Request timed out after 200ms

**Fix:** Increase timeout or optimize API

---

## Recommendations

1. [Recommendation 1]
2. [Recommendation 2]

---

**Next Steps:**
- [ ] Fix failing integration test
- [ ] Add more E2E coverage
- [ ] Performance optimization
```