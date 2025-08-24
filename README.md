# Todo App - Next.js + MySQL

Beautiful todo application built with Next.js 14, TypeScript, MySQL, and Tailwind CSS.

## Features

- ✅ Add new todos
- ✅ Mark todos as complete/incomplete
- ✅ Delete todos
- ✅ Beautiful gradient UI with glassmorphism
- ✅ Responsive design
- ✅ MySQL database integration

## Setup Instructions

### 1. Install Dependencies
```bash
npm install
```

### 2. Database Setup
1. Install MySQL on your system
2. Create database using the provided SQL file:
```bash
mysql -u root -p < database.sql
```

### 3. Environment Configuration
Update `.env.local` with your MySQL credentials:
```
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=todo_app
```

### 4. Run the Application
```bash
npm run dev
```

Visit `http://localhost:3000` to see your todo app!

## Tech Stack

- **Frontend**: Next.js 14, React, TypeScript
- **Styling**: Tailwind CSS
- **Database**: MySQL
- **Icons**: Lucide React
- **API**: Next.js API Routes

## Project Structure

```
todo_sql/
├── app/
│   ├── api/todos/          # API routes
│   ├── globals.css         # Global styles
│   ├── layout.tsx          # Root layout
│   └── page.tsx           # Main page
├── components/
│   ├── AddTodo.tsx        # Add todo component
│   └── TodoItem.tsx       # Todo item component
├── lib/
│   └── db.ts             # Database connection
└── database.sql          # Database schema
```