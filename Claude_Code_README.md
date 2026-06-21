# Claude Code — Complete Guide

> **Based on the "Claude Code One Shot" course by [Telusko](https://www.youtube.com/@Telusko)**  
> Full course video: [https://www.youtube.com/watch?v=thcZa8BIRf8](https://www.youtube.com/watch?v=thcZa8BIRf8)  
> Published: Jun 15, 2026 | Duration: ~5 hours

---

## Table of Contents

1. [What is Claude Code?](#1-what-is-claude-code)
2. [Installation & Setup](#2-installation--setup)
3. [Using Claude Code for Free with Local Models](#3-using-claude-code-for-free-with-local-models)
4. [Understanding the Agentic Loop](#4-understanding-the-agentic-loop)
5. [Claude Code Memory — CLAUDE.md](#5-claude-code-memory--claudemd)
6. [Slash Commands](#6-slash-commands)
7. [Sub-Agents and Worktrees](#7-sub-agents-and-worktrees)
8. [Full-Stack App Integration](#8-full-stack-app-integration)
9. [Spec-Driven Development](#9-spec-driven-development)
10. [Securing the Application with JWT](#10-securing-the-application-with-jwt)
11. [GitHub MCP Server Integration](#11-github-mcp-server-integration)
12. [Deploying on Google Cloud](#12-deploying-on-google-cloud)
13. [Permissions & Safety Modes](#13-permissions--safety-modes)
14. [Key Concepts Reference](#14-key-concepts-reference)
15. [Resources](#15-resources)

---

## 1. What is Claude Code?

Claude Code is an **agentic AI coding tool** built by Anthropic that runs directly in your terminal. Unlike traditional copilots that only suggest completions inside an editor, Claude Code operates as a full autonomous agent — it reads your codebase, writes files, runs commands, browses documentation, and iterates until the task is done.

**Key characteristics:**
- Runs in the terminal (CLI-first tool)
- Works inside your existing project directory
- Reads, edits, creates, and deletes files autonomously
- Can run shell commands, tests, and build scripts
- Integrates with external tools via the **Model Context Protocol (MCP)**
- Maintains persistent project memory via `CLAUDE.md`
- Supports multiple concurrent workstreams via **worktrees** and **sub-agents**

Claude Code is designed for **production-oriented development workflows**, not just quick prototyping.

---

## 2. Installation & Setup

### Prerequisites

- Node.js 18+ (LTS recommended)
- npm or a compatible package manager
- An Anthropic API key (or compatible local model endpoint)

### Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

### Authenticate

```bash
claude
```

On first launch, Claude Code will prompt you to authenticate with your Anthropic account or API key.

Alternatively, set the environment variable:

```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

### Start Claude Code in Your Project

```bash
cd your-project
claude
```

This opens the interactive Claude Code session inside your project directory.

### Configuration File

Claude Code stores user-level configuration in `~/.claude/` and project-level settings in `CLAUDE.md` at the project root.

---

## 3. Using Claude Code for Free with Local Models

Claude Code supports **local model integration**, meaning you can run it without paying for Anthropic API credits by routing requests to a local LLM.

### Supported Local Model Backends

- **Ollama** — Run open-source models locally (e.g., Llama 3, Mistral, DeepSeek)
- **LM Studio** — GUI-based local model server with OpenAI-compatible API
- **Any OpenAI-compatible endpoint**

### Setting Up with Ollama

```bash
# Install Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Pull a model
ollama pull llama3

# Start Ollama server (runs on localhost:11434 by default)
ollama serve
```

### Configure Claude Code to Use Local Model

Set the following environment variables:

```bash
export ANTHROPIC_BASE_URL=http://localhost:11434/v1
export ANTHROPIC_API_KEY=ollama   # any non-empty string
```

Or configure via Claude Code settings:

```bash
claude config set apiBaseUrl http://localhost:11434/v1
```

> **Note:** Local models may have reduced capability compared to Claude Sonnet/Opus. For complex multi-file tasks, a hosted model is recommended.

---

## 4. Understanding the Agentic Loop

The **agentic loop** is the core execution model of Claude Code. When you give it a task, it doesn't just generate code once — it enters a continuous loop of planning, acting, observing, and revising.

### How the Agentic Loop Works

```
User Prompt
     │
     ▼
  Plan Task
     │
     ▼
  Execute Action (read file / write file / run command / search web)
     │
     ▼
  Observe Result
     │
     ▼
  Evaluate — Is the task done?
  ├─ No → Revise and loop back to Execute Action
  └─ Yes → Return result to user
```

### Actions Claude Code Can Take

| Action Type       | Description                                           |
|-------------------|-------------------------------------------------------|
| **Read file**     | Read source files, configs, logs                     |
| **Write file**    | Create or modify code files                          |
| **Run command**   | Execute shell commands, tests, build scripts         |
| **Search**        | Look up documentation or search the codebase        |
| **Browse**        | Fetch web pages (via tools/MCP)                      |
| **Spawn agents**  | Delegate subtasks to sub-agents running in parallel  |

### Interrupting and Guiding the Loop

- Press **Ctrl+C** to interrupt the current action
- Type a follow-up message at any time to redirect Claude Code
- Use **permission modes** to control which actions require your approval

---

## 5. Claude Code Memory — CLAUDE.md

`CLAUDE.md` is a **special Markdown file** at your project root that Claude Code automatically reads at the start of every session. It acts as persistent memory and project-specific instructions.

### What to Put in CLAUDE.md

```markdown
# Project: MyApp

## Stack
- Frontend: React 18, TypeScript, Tailwind CSS
- Backend: Node.js, Express, PostgreSQL
- Auth: JWT with refresh tokens

## Code Style
- Use ES modules (import/export)
- Prefer async/await over .then() chains
- Write unit tests for all service functions

## Folder Structure
src/
  controllers/
  services/
  models/
  routes/
  middleware/

## Important Notes
- Never commit secrets to the repo
- Run `npm test` before every commit
- Database migrations are in /migrations
```

### Multiple CLAUDE.md Files

You can have `CLAUDE.md` files in subdirectories — Claude Code reads all of them, with deeper ones taking precedence for their scope.

### Global Memory

Create a global `~/.claude/CLAUDE.md` for preferences that apply across all your projects (e.g., preferred languages, personal coding style).

---

## 6. Slash Commands

Slash commands are built-in shortcuts you type directly in the Claude Code prompt to control its behavior.

### Core Slash Commands

| Command                  | Description                                                         |
|--------------------------|---------------------------------------------------------------------|
| `/help`                  | Show all available commands                                         |
| `/clear`                 | Clear the current conversation context                              |
| `/compact`               | Summarize conversation history to save context window               |
| `/memory`                | View or edit CLAUDE.md                                              |
| `/init`                  | Initialize CLAUDE.md for current project                            |
| `/cost`                  | Show token usage and API cost for current session                   |
| `/doctor`                | Run diagnostics on your Claude Code setup                           |
| `/model`                 | Switch the underlying model mid-session                             |
| `/permissions`           | View or adjust permission settings                                  |
| `/review`                | Request a code review of recent changes                             |
| `/diff`                  | Show a git diff of pending changes                                  |
| `/undo`                  | Undo the last file change                                           |
| `/mcp`                   | Manage MCP (Model Context Protocol) servers                         |

### Creating Custom Slash Commands

Add custom commands to `.claude/commands/` in your project:

```bash
mkdir -p .claude/commands
```

Create a file `.claude/commands/deploy.md`:

```markdown
Deploy the application to Google Cloud Run.
1. Run all tests first
2. Build the Docker image
3. Push to Google Container Registry
4. Deploy to Cloud Run with the production environment variables
```

Use it with:

```
/deploy
```

---

## 7. Sub-Agents and Worktrees

### Sub-Agents

Sub-agents allow Claude Code to **parallelize complex tasks** by spawning multiple agent instances that work concurrently on different parts of the codebase.

**When Claude Code uses sub-agents:**
- Large refactors that touch many independent files
- Generating test suites for multiple modules simultaneously
- Running research and implementation in parallel
- Multi-service architecture (frontend + backend at the same time)

You can explicitly request sub-agents:

```
"Use multiple agents to simultaneously write unit tests for all service files"
```

### Git Worktrees

Git worktrees let you have **multiple checked-out branches simultaneously** in separate directories. Claude Code leverages this to work on different features without context-switching or stashing.

```bash
# Create a new worktree for a feature branch
git worktree add ../my-project-feature feature/payment-integration

# Claude Code can now work in both directories independently
```

**Benefits with Claude Code:**
- Claude Code can tackle feature A in one worktree and bug fix B in another
- No interference between concurrent tasks
- Easy to review and merge each independently

---

## 8. Full-Stack App Integration

Claude Code excels at managing **full-stack projects** end to end — from database schema to frontend components.

### Example Project Structure Claude Code Can Build

```
my-app/
├── frontend/          # React + TypeScript
│   ├── src/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── pages/
│   │   └── services/  # API clients
│   └── package.json
├── backend/           # Node.js + Express
│   ├── src/
│   │   ├── controllers/
│   │   ├── services/
│   │   ├── models/
│   │   ├── routes/
│   │   └── middleware/
│   └── package.json
├── database/
│   └── migrations/
├── CLAUDE.md
└── docker-compose.yml
```

### Typical Full-Stack Prompts

```
"Build a REST API for a content management system with users, posts, and categories. Include full CRUD operations, input validation, and error handling."
```

```
"Create a React frontend that connects to the existing Express API. Use React Query for data fetching and Tailwind CSS for styling."
```

---

## 9. Spec-Driven Development

**Spec-driven development** is a workflow where you write a detailed specification first and then have Claude Code implement it. This improves output quality and gives you better control.

### Workflow

**Step 1: Write a spec**

```markdown
# Feature Spec: User Authentication System

## Overview
Implement JWT-based authentication with access and refresh tokens.

## Requirements
- POST /auth/register — Create new user account
- POST /auth/login — Return access token (15min) + refresh token (7 days)
- POST /auth/refresh — Exchange refresh token for new access token
- POST /auth/logout — Invalidate refresh token
- Middleware to protect private routes

## Data Model
User: { id, email, passwordHash, createdAt }
RefreshToken: { id, userId, token, expiresAt }

## Security Requirements
- Passwords hashed with bcrypt (cost factor 12)
- Refresh tokens stored in DB and invalidated on logout
- Access tokens verified on every protected request
```

**Step 2: Give the spec to Claude Code**

```
"Implement the feature described in SPEC.md"
```

Claude Code will read the spec and implement everything according to it, asking for clarification only when something is ambiguous.

---

## 10. Securing the Application with JWT

### JWT Implementation Pattern

Claude Code can implement a complete JWT auth system:

```javascript
// middleware/auth.js — Generated by Claude Code
import jwt from 'jsonwebtoken';

export const authenticate = (req, res, next) => {
  const authHeader = req.headers.authorization;
  if (!authHeader?.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'No token provided' });
  }
  
  const token = authHeader.split(' ')[1];
  try {
    const payload = jwt.verify(token, process.env.JWT_SECRET);
    req.user = payload;
    next();
  } catch (err) {
    return res.status(401).json({ error: 'Invalid or expired token' });
  }
};
```

### Prompts for Security Tasks

```
"Add JWT authentication to all private routes in the Express app"
"Implement refresh token rotation with a 7-day expiry"
"Add rate limiting to auth endpoints using express-rate-limit"
"Audit the codebase for common security vulnerabilities"
```

---

## 11. GitHub MCP Server Integration

**MCP (Model Context Protocol)** is an open standard that lets Claude Code connect to external services and tools as "servers."

### Setting Up GitHub MCP

```bash
# Install the GitHub MCP server
npx @anthropic-ai/mcp-server-github

# Or configure it in Claude Code
/mcp add github
```

Configure with your GitHub token:

```bash
export GITHUB_TOKEN=ghp_your_token_here
```

### What GitHub MCP Enables

| Capability            | Description                                           |
|-----------------------|-------------------------------------------------------|
| **Read repos**        | Read files and structure from any accessible repo    |
| **Create issues**     | Open GitHub issues directly from Claude Code         |
| **Create PRs**        | Open pull requests with AI-generated descriptions    |
| **Search code**       | Search across repositories for patterns              |
| **Manage branches**   | Create and manage branches via natural language       |

### Example Prompts with GitHub MCP

```
"Create a GitHub issue for the authentication bug we just fixed"
"Open a PR with the changes we made today, write a good description"
"Search the repo for all usages of the deprecated API"
```

---

## 12. Deploying on Google Cloud

Claude Code can guide or automate deployment to **Google Cloud Run**, which is ideal for containerized applications.

### Deployment Workflow

**Step 1: Containerize with Docker**

```dockerfile
# Dockerfile (Claude Code can generate this)
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 8080
CMD ["node", "src/index.js"]
```

**Step 2: Build and Push**

```bash
gcloud auth configure-docker
docker build -t gcr.io/PROJECT_ID/my-app .
docker push gcr.io/PROJECT_ID/my-app
```

**Step 3: Deploy to Cloud Run**

```bash
gcloud run deploy my-app \
  --image gcr.io/PROJECT_ID/my-app \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated
```

### Prompts for Deployment

```
"Write a Dockerfile for this Node.js app optimized for Cloud Run"
"Create a GitHub Actions CI/CD pipeline that deploys to Cloud Run on every push to main"
"Add environment variable management for production deployment"
```

---

## 13. Permissions & Safety Modes

Claude Code has a built-in permission system to protect you from accidental destructive actions.

### Permission Levels

| Mode            | Description                                                          |
|-----------------|----------------------------------------------------------------------|
| **Default**     | Ask before running shell commands and writing new files              |
| **Auto-approve**| Automatically approve reads and writes; prompt for shell commands    |
| `--dangerously-skip-permissions` | Skip all permission prompts (use with caution)  |

### Configuring Permissions

```bash
# Allow all file operations, prompt for commands
claude --allowedTools "read,write"

# Allow specific shell commands without prompting
claude --allowedTools "read,write,Bash(npm run test)"

# Run in fully auto mode (for CI/CD pipelines)
claude --dangerously-skip-permissions
```

### Safety Best Practices

- Never run `--dangerously-skip-permissions` in production environments
- Use worktrees to isolate experimental changes
- Always review changes with `/diff` before committing
- Keep your `CLAUDE.md` updated with "never do X" rules to prevent mistakes

---

## 14. Key Concepts Reference

| Concept               | Description                                                                 |
|-----------------------|-----------------------------------------------------------------------------|
| **Agentic Loop**      | The cycle of plan → act → observe → revise that Claude Code runs            |
| **CLAUDE.md**         | Persistent project memory file read at session start                        |
| **Slash Commands**    | Built-in (`/help`, `/clear`) and custom commands for workflow control     |
| **Sub-Agents**        | Parallel Claude instances for concurrent multi-task execution                |
| **Worktrees**         | Git worktrees for isolated parallel development branches                    |
| **MCP**               | Model Context Protocol — connects Claude Code to external tools/services    |
| **Spec-Driven Dev**   | Writing a detailed spec first, then letting Claude Code implement it         |
| **Safety Modes**      | Permission levels that control what Claude Code can do without asking       |
| **Local Models**      | Run Claude Code against Ollama or LM Studio for free/private operation      |

---

## 15. Resources

- **Video Course**: [Claude Code One Shot — Telusko](https://www.youtube.com/watch?v=thcZa8BIRf8)
- **Official Docs**: [https://docs.anthropic.com/claude-code](https://docs.anthropic.com/claude-code)
- **Anthropic**: [https://anthropic.com](https://anthropic.com)
- **Project Repository**: [https://github.com/navinreddy20/conte...](https://github.com/navinreddy20/)
- **Deployed Demo App**: [https://telusko-app-923380018328.us-central1.run.app](https://telusko-app-923380018328.us-central1.run.app)
- **MCP Protocol**: [https://modelcontextprotocol.io](https://modelcontextprotocol.io)
- **Ollama (Local Models)**: [https://ollama.com](https://ollama.com)

---

*README compiled from the "Claude Code One Shot" course by Telusko (Navin Reddy). Jun 2026.*
