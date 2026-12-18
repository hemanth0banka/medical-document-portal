# Medical Document Portal

A full-stack application for managing medical documents in PDF format. The React frontend communicates with a Node.js and Express backend that exposes document-management APIs.

## Features

- Upload PDF documents.
- View the list of uploaded documents.
- Download a stored document.
- Delete a document that is no longer needed.

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React, HTML, CSS, Vite |
| Backend | Node.js, Express |
| Database | MySQL, Sequelize |
| File handling | Local server-side storage |

## Getting Started

### Prerequisites

- Node.js and npm
- MySQL server

### 1. Clone the repository

```bash
git clone https://github.com/hemanth0banka/medical-document-portal.git
cd medical-document-portal
```

### 2. Configure and start the backend

```bash
cd server
npm install
```

Create a `.env` file in the server directory with the database and server settings:

```env
PORT=1000
db_name=mydb
db_username=your_mysql_username
db_password=your_mysql_password
host=127.0.0.1
dialect=mysql
```

Replace the example database values with your local MySQL configuration. Do not commit credentials.

Start the backend:

```bash
npm start
```

The backend runs on port `1000` in the documented development setup.

### 3. Configure and start the frontend

Open a second terminal:

```bash
cd frontend
npm install
```

Create a `.env` file in the frontend directory:

```env
VITE_apiUrl=http://localhost:1000
```

Start the Vite development server:

```bash
npm run dev
```

Open the local URL printed by Vite (the documented default is [http://localhost:5173](http://localhost:5173)).

## API Examples

Upload a PDF:

```bash
curl -X POST http://localhost:1000/documents/upload \
  -F "file=@file.pdf"
```

List documents:

```bash
curl http://localhost:1000/documents
```

Download a document by ID:

```bash
curl -O http://localhost:1000/documents/1
```

Delete a document by ID:

```bash
curl -X DELETE http://localhost:1000/documents/1
```

## Current Limitations

- PDF files are the supported document format.
- The current application is designed around a single-user workflow.
- Uploaded files are stored locally on the server; persistent/shared cloud storage is not configured in this project.
- The frontend and backend run as separate development servers.

## Author

Hemanth Kumar Banka · [GitHub](https://github.com/hemanth0banka)
