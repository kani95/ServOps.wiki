
Step 1: Set Up the Project Structure

1. Create a directory for the project:
   mkdir devops-dashboard && cd devops-dashboard

2. Initialize Git for version control:
   git init

3. Create subfolders for each component:
   mkdir backend frontend database monitoring ci-cd docker k8s
   touch README.md

---

Step 2: Set Up the Backend API

1. Initialize the backend using NestJS (or Express if you prefer):
   npm i -g @nestjs/cli
   npx @nestjs/cli new backend

2. Install required dependencies:
   npm install @nestjs/config @nestjs/typeorm pg axios class-validator

3. Create a `MetricsController` to expose container stats:
   import { Controller, Get } from '@nestjs/common';
   import * as os from 'os';

   @Controller('metrics')
   export class MetricsController {
     @Get()
     getMetrics() {
       return {
         cpu_usage: os.loadavg()[0], // Mock CPU usage
         memory_usage: os.freemem() / os.totalmem(), // Mock Memory usage
         status: 'running',
       };
     }
   }

4. Run the backend API:
   npm run start

---

Step 3: Set Up the Frontend Dashboard

1. Initialize the frontend using Next.js:
   npx create-next-app frontend

2. Install necessary libraries:
   npm install axios tailwindcss @mui/material recharts

3. Fetch data from the backend API:
   import { useState, useEffect } from 'react';
   import axios from 'axios';

   export default function Dashboard() {
     const [metrics, setMetrics] = useState({});

     useEffect(() => {
       axios.get('http://localhost:3001/metrics')
         .then(res => setMetrics(res.data))
         .catch(err => console.error(err));
     }, []);

     return (
       <div className="p-6">
         <h1 className="text-xl font-bold">Container Metrics</h1>
         <p>CPU: {metrics.cpu_usage}%</p>
         <p>Memory: {metrics.memory_usage}%</p>
         <p>Status: {metrics.status}</p>
       </div>
     );
   }

4. Run the frontend:
   npm run dev

---

Step 4: Add Database (PostgreSQL)

1. Install PostgreSQL and TypeORM:
   npm install @nestjs/typeorm typeorm pg

2. Configure the PostgreSQL connection:
   Set up TypeORM to connect to the PostgreSQL database and create the necessary database schema for storing metrics.

3. Create the database schema:
   import { Entity, Column, PrimaryGeneratedColumn } from 'typeorm';

   @Entity()
   export class Metric {
     @PrimaryGeneratedColumn()
     id: number;

     @Column()
     cpu_usage: number;

     @Column()
     memory_usage: number;

     @Column()
     status: string;
   }

---

Step 5: Dockerize the Application

1. Create Dockerfiles for both frontend and backend:
   In the `backend` folder, create a `Dockerfile` to dockerize the backend API:
   FROM node:18
   WORKDIR /app
   COPY package*.json ./
   RUN npm install
   COPY . .
   CMD ["npm", "run", "start"]
   EXPOSE 3001

2. Create a `docker-compose.yml` file:
   version: '3'
   services:
     backend:
       build: ./backend
       ports:
         - "3001:3001"
       depends_on:
         - db
     frontend:
       build: ./frontend
       ports:
         - "3000:3000"
       depends_on:
         - backend
     db:
       image: postgres:latest
       environment:
         - POSTGRES_USER=user
         - POSTGRES_PASSWORD=pass
         - POSTGRES_DB=devops_dashboard
       ports:
         - "5432:5432"

3. Build and run the services:
   docker-compose up -d

---

Step 6: Add Monitoring (Prometheus & Grafana)

1. Set up Prometheus:
   Create a `prometheus.yml` configuration file to scrape metrics from the backend API.

2. Add Prometheus and Grafana to the `docker-compose.yml` file:
   prometheus:
     image: prom/prometheus
     volumes:
       - ./prometheus.yml:/etc/prometheus/prometheus.yml
     ports:
       - "9090:9090"

   grafana:
     image: grafana/grafana
     ports:
       - "3003:3000"
     depends_on:
       - prometheus

3. Run Docker Compose again:
   docker-compose up -d

4. Access Grafana:
   Go to http://localhost:3003 to access the Grafana dashboard.

---

Step 7: Set Up CI/CD with Jenkins

1. Install Jenkins via Docker:
   docker run -d -p 8080:8080 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts

2. Create a Jenkinsfile:
   pipeline {
     agent any
     stages {
       stage('Build') {
         steps {
           sh 'docker-compose build'
         }
       }
       stage('Test') {
         steps {
           sh 'docker-compose run backend npm test'
         }
       }
       stage('Deploy') {
         steps {
           sh 'docker-compose up -d'
         }
       }
     }
   }

---

Step 8: Deploy to Cloud (Optional)

1. Set up cloud deployment:
   If you want to deploy to the cloud, create Kubernetes deployment and service files and deploy to a cloud provider like AWS or GCP.

---

Step 9: Final Testing & Optimization

1. Test the full application:
   Make sure the API, frontend, database, and monitoring tools are working properly.

2. Optimize the application for production:
   Check for performance optimizations, security, and scaling.
