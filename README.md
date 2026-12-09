# Docker-AWS

A modern collaborative code editor frontend built with React, Vite, and Monaco Editor. This project is containerized with Docker and configured for deployment on AWS.

## 🚀 Features
- Real-time collaborative editing using Yjs and y-socket.io
- Integrated Monaco Editor (VS Code engine) for a rich coding experience
- Styled with Tailwind CSS v4
- Fast development with Vite

## 🛠️ Tech Stack
- **Framework:** React 19 + Vite
- **Editor:** Monaco Editor (@monaco-editor/react)
- **Real-time:** Yjs, y-monaco, y-socket.io
- **Styling:** Tailwind CSS
- **Deployment:** Docker / AWS

## 📦 Prerequisites
- Node.js (v20 or higher recommended)
- npm or yarn
- Docker (optional, for containerization)

## 💻 Local Development
1. Clone the repository:

   Install dependencies:
   1. Clone the repository:
   bash

   cd Docker-AWS

bash
npm install

Install dependencies:

bash
npm install
Start the development server:

bash
npm run dev
Open http://localhost:5173 in your browser.

🐳 Docker (Optional)
If you have a Dockerfile set up, build and run the image:

bash
docker build -t docker-aws .
docker run -p 5173:5173 docker-aws
📄 License
This project is private. All rights reserved.


   ```bash
   git clone https://github.com/YOUR_USERNAME/Docker-AWS.git
   cd Docker-AWS
