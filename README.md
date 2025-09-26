# Claude Code Subagents Collection

A collection of specialized Claude Code subagents designed to enhance development workflows through intelligent task delegation and specialized functionality.

## Overview

This repository contains a curated set of Claude Code subagents that can be used to automate and streamline various aspects of software development, from architecture planning to content creation. Each agent is designed with a specific purpose and set of tools to maximize efficiency and code quality.

## Available Subagents

### Architecture & Planning
- **`backend-architect`** - Designs backend architecture for PHP/Laminas API features, database schemas, and business logic
- **`frontend-architect`** - Plans frontend architecture for React/Ant Design components
- **`homepage-architect`** - Specializes in Next.js marketing site features and SEO optimization

### Development & Implementation
- **`fotigo-implementer`** - Executes architectural plans and feature specifications across frontend and backend
- **`fotigo-tester`** - Creates comprehensive tests (PHPUnit, Jest, Playwright) for all platform components
- **`quality-implementer`** - Implements code quality improvements based on analysis reports

### Coordination & Management
- **`fotigo-coordinator`** - Analyzes user requests and delegates to appropriate specialized agents
- **`debug-agent`** - Handles complex software bugs and system performance issues
- **`quality-agent`** - Performs comprehensive code quality, security, and performance analysis

### Content & UI/UX
- **`polish-blog-writer`** - Creates natural, engaging Polish content and blog posts
- **`ui-ux-modernizer`** - Implements modern UI/UX improvements while maintaining brand consistency
- **`release-tagger`** - Manages semantic versioning and release tagging with business-friendly changelogs

## Directory Structure

```
.claude/
├── agents/          # Individual subagent definitions
├── tasks/           # Task templates and session contexts
└── knowledge-base/  # Reference materials and guidelines
```

## Usage

Each subagent is defined as a markdown file in `.claude/agents/` with:
- **Name**: Unique identifier for the agent
- **Description**: When and how to use the agent, with examples
- **Tools**: Available Claude Code tools the agent can access
- **Model**: Preferred Claude model (typically `opus` for complex tasks)

To use these subagents in your Claude Code sessions, they should be automatically available when the `.claude` directory is present in your project.

## Agent Categories

### 🏗️ Architecture Agents
Focus on system design, technical planning, and architectural decisions.

### ⚙️ Implementation Agents
Handle actual code writing, testing, and feature implementation.

### 🔍 Analysis Agents
Perform code quality analysis, debugging, and performance optimization.

### 📝 Content Agents
Manage documentation, blog posts, and user-facing content creation.

### 🎨 UI/UX Agents
Handle modern interface design and user experience improvements.

## Contributing

When adding new subagents:
1. Create a new `.md` file in `.claude/agents/`
2. Follow the existing YAML frontmatter format
3. Provide clear usage examples and commentary
4. Specify appropriate tools and model requirements
5. Update this README with the new agent description
