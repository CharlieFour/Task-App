# BSE-6 Task Manager

A full-stack Task Management application built to demonstrate **Database as a Service (DaaS)** and **Backend as a Service (BaaS)** using React, Vite, and Supabase.

## Features

*   **Authentication:** Secure email/password login and registration managed by Supabase Auth.
*   **Real-time Synchronization:** Tasks added or updated in one browser tab instantly appear in others via Supabase WebSockets.
*   **CRUD Operations:** Create, Read, Update (mark complete), and Delete tasks.
*   **Row Level Security (RLS):** Database-level security ensuring users can only access their own data.
*   **Modern UI:** Responsive, aesthetically pleasing interface built with custom CSS.

## Tech Stack

*   **Frontend:** React, Vite
*   **Backend/Database:** Supabase (PostgreSQL)
*   **Hosting:** Vercel (Frontend), Supabase (Backend)

## Getting Started

### Prerequisites

*   Node.js (v18 or higher)
*   A free [Supabase](https://supabase.com) account

### Setup

1.  **Clone the repository** (if you haven't already).
2.  **Install dependencies:**
    ```bash
    cd bse6-task-app
    npm install
    ```
3.  **Environment Variables:**
    Create a `.env.local` file in the root directory and add your Supabase credentials:
    ```env
    VITE_SUPABASE_URL=https://your-project-id.supabase.co
    VITE_SUPABASE_ANON_KEY=your-anon-key-here
    ```
4.  **Supabase Database Setup:**
    *   Create a `profiles` table and a `tasks` table.
    *   Enable Row Level Security (RLS) on both tables and apply the appropriate policies.
    *   Enable the Realtime publication for the `tasks` table.

### Running Locally

Start the Vite development server:
```bash
npm run dev
```
Open your browser and navigate to `http://localhost:5173`.

## Deployment

This application is configured to be deployed on **Vercel**. 
1. Import your GitHub repository to Vercel.
2. Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` to the Vercel Environment Variables settings.
3. Deploy!
4. *Important:* Ensure you add your new Vercel URL to your Supabase Authentication **Redirect URLs**.
