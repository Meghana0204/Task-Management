# Task Manager

A modern, feature-rich task management application built with React and Vite. Efficiently organize, track, and manage your tasks with an intuitive user interface.

## Setup Instructions

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd tskmgmt/taskmanagment
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```
   The application will be available at `http://localhost:5173`

4. **Build for production**
   ```bash
   npm run build
   ```

5. **Preview production build**
   ```bash
   npm run preview
   ```

## Features

- **User Authentication**
  - Secure login system
  - User profile management
  - Personalized welcome messages

- **Task Management**
  - Create, read, update, and delete tasks
  - Assign tasks to team members
  - Track task status (In Progress, Completed, On Hold)
  - Search and filter tasks

- **Task Statistics**
  - View total tasks at a glance
  - Track tasks by status
  - Monitor task completion progress
  - Real-time statistics dashboard

- **User-Friendly Interface**
  - Clean and modern design
  - Responsive layout for all devices
  - Smooth animations and transitions
  - Intuitive navigation

- **Advanced Filtering**
  - Filter tasks by status
  - Search tasks by name or assignee
  - Quick access to different task categories

- **Edit & Delete Operations**
  - Edit existing tasks inline
  - Delete tasks with confirmation
  - Update task details seamlessly

- **Loading States**
  - Loading spinners for async operations
  - Error handling and user feedback
  - Smooth state transitions

## Project Structure

```
src/
├── components/        # Reusable UI components
├── context/          # React context for state management
├── pages/            # Page components
├── routes/           # Route definitions
├── services/         # API and service calls
├── data/             # JSON data files
├── hooks/            # Custom React hooks
├── utils/            # Utility functions and constants
└── assets/           # Images and static files
```

## Technologies Used

- **React** - UI library
- **Vite** - Build tool and dev server
- **CSS3** - Styling with gradients and animations
- **JavaScript (ES6+)** - Programming language
- **Context API** - State management

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## License

This project is licensed under the MIT License.
