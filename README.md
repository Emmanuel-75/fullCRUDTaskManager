# Task Manager App (Full CRUD + API Integration)

A React task manager that syncs with a backend API. Demonstrates optimistic UI updates, PATCH & DELETE operations, rollback handling, and immutable state management. Built with Tailwind for a clean, responsive UI and structured for real-world scalability.

## Features

### Full CRUD with API

Fetch tasks from API on load
- Create → POST /todos/add
- Update → PATCH /todos/:id
- Delete → DELETE /todos/:id

### Optimistic UI Updates
- Tasks update instantly before server response
- Rollback implemented for failed requests
- Temporary IDs replaced with real backend IDs

### Data Normalization
- Backend → Frontend transformation:
{ "todo": "Task", "completed": false }
- →
{ "id": number, "title": string, "completed": boolean }

### State Management
- Immutable updates using map and filter
Clean separation of UI state (toast, error) and data - state (tasks)

### UI/UX Enhancements
- Toast notifications for actions
- Error handling with auto-clear
- Completed tasks show strike-through styling
- Smooth transitions and hover effects (Tailwind)

## Tech Stack
- React
- JavaScript (ES6+)
- Tailwind CSS
- Vite
- DummyJSON API

## Purpose
- Practice real-world CRUD with API integration
- Implement optimistic UI and rollback strategies
- Handle async state updates safely
- Structure frontend for backend scalability

## How to use

Download the file and run `npm run dev` in the terminal or Tap on the live link associated with this folder