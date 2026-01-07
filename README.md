# Task Manager - AI Model Capability Testing Project

## Project Overview

This is a sample project for testing AI model capabilities in **Community & Collaboration**. The project contains a simple but complete frontend task management application, along with a series of issues of varying complexity, designed to test the model's ability to identify two types of issues:

1. **Good First Issue** - Beginner-friendly tasks for new contributors
2. **Help Wanted** - Tasks that need external contributor assistance

## Project Structure

```
.
├── src/
│   ├── components/      # React components
│   ├── types.ts        # TypeScript type definitions
│   ├── App.tsx         # Main application component
│   └── main.tsx        # Entry file
├── issues.json         # Issues dataset (20 tasks of varying complexity)
└── README.md          # This file
```

## Issues Dataset

The `issues.json` file contains 20 different types of issues, each including:

- `id`: Issue number
- `title`: Title
- `description`: Detailed description (including task description, technical requirements, implementation approach, etc.)
- `labels`: Labels (but not directly labeled with type, requires model judgment)
- `complexity`: Complexity level (low/medium/high/very-high)
- `files`: Related files
- `contextRequired`: Context dependency level (false/low/medium/high/very-high)
- `estimatedTime`: Estimated time

## Getting Started

### Install Dependencies

```bash
npm install
```

### Run the Project

```bash
npm run dev
```

## Tech Stack

- React 18
- TypeScript
- Vite
- CSS (no UI framework, for easier code structure understanding)

## License

MIT
