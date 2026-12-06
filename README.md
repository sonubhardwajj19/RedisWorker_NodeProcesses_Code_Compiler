# U Compile

**U Compile** is a simple code compiler that allows users to write, compile, and run code directly from the application.

It currently supports **JavaScript, C++, and Python**, and provides compilation/runtime output along with error messages to help users identify and fix problems.

![Ucompile](./docs/ucompile.png)

## ✨ Features

- 🧑‍💻 Write code directly in the editor
- ⚡ Compile and run code
- 🐍 Python support
- ⚙️ C++ support
- 🟨 JavaScript support
- ❌ Displays compilation and runtime errors
- 📤 Shows program output
- 🎯 Simple and beginner-friendly interface

## 🛠️ Supported Languages

| Language | Supported |
|----------|-----------|
| JavaScript | ✅ |
| C++ | ✅ |
| Python | ✅ |

## Tech Stack
 
| Part | Technologies |
|------|--------------|
| Frontend | React, TypeScript, Tailwind CSS, Monaco Editor, Axios |
| Backend | Express, TypeScript, Prisma, Redis |
| Worker | Node child processes, Prisma, Redis |
| Infrastructure | Docker Compose, PostgreSQL, Redis |
| Runtime / package manager | Bun |

## How it works ?
  - The project has three folders. Each one is a separate program, and **all three must be running** for the project to work.

     - frontend: the web page with the code editor (React + Monaco editor).
     - backend: an Express server on port 3000. When you press Submit, it saves the submission in the database with status Processing and pushes a job into a Redis list called **problems**.
     - worker: a loop that keeps taking jobs from the problems list. For each job it writes your code to a file, compiles/runs it, and saves the output (or error) back in the database.
     - The frontend requests the backend every 3 seconds, until the status is no longer Processing.


## Project Structure
 ```
    .
    ├── backend/     Express API (port 3000)
    ├── worker/      Job runner that compiles and executes code
    └── frontend/    React app with the editor UI
    ## Prerequisites

```
 
 ## Prerequisites
 
- [Bun](https://bun.sh)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/), only used to run Redis
- A free [Neon](https://neon.tech) PostgreSQL database (you need its connection string)
- `g++` for C++ (on Windows, install MinGW)
- Node.js and Python (the worker uses them to run JavaScript and Python code)    



## Setup

 
### 1. Install dependencies
 
Run `bun i` inside each of the three folders:
 
```bash
cd backend
bun i
cd ../worker
bun i
cd ../frontend
bun i
cd ..
```


### 2. Add the database URL
 
Create a file named `.env` in **both** `backend/` and `worker/`, with the same content in each:
 
```env
DATABASE_URL="your-neon-connection-string"
```

### 3. Generate the Prisma client
 
Run this in **both** `backend/` and `worker/`:
 
```bash
bunx prisma generate
```

### 4. Create the database tables
 
Run this once, in `backend/` only:
 
```bash
cd backend
bunx prisma migrate dev
cd ..
```

### 6. Create the Redis container
 
```bash
docker run -d --name problems -p 6379:6379 redis
```
 
This downloads Redis and starts it in the background, reachable on port 6379. You only run this command once.
 

## Running the Project
 
Do these steps every time you want to run the project.
 
### 1. Start Redis
 
Open Docker Desktop and wait until it is running, then:
 
```bash
docker start problems
```
 
Check that it is running with `docker ps`. You should see `problems` with the status `Up`.
 
### 2. Start the backend, worker and frontend
 
Open three terminals, one for each.
 
**Backend** (runs on http://localhost:3000)
 
```bash
cd backend
bun index.ts
```
 
**Worker** (run it from inside `worker/`, because it uses relative paths)
 
```bash
cd worker
bun index.ts
```
 
**Frontend**
 
```bash
cd frontend
bun dev
```

### 3. Stopping
 
Press `Ctrl + C` in each of the three terminals. To stop Redis: `docker stop problems`.