
DevOps Dashboard API Structure

The API should expose relevant metrics, container stats, and control endpoints (for managing services or containers). 
Here is an outline of the API endpoints and their functionality:

1. **GET /metrics** - Retrieves metrics (CPU usage, memory usage, container status, etc.).
2. **GET /services** - Retrieves the status of services.
3. **GET /containers** - Provides information about the status of individual containers (if Docker or Kubernetes integration is used).
4. **POST /containers/start** - Starts a container (or service).
5. **POST /containers/stop** - Stops a container (or service).
6. **GET /logs** - Retrieves logs of containers or services (integrating with logging systems).

---

### **File Structure**:

/backend
   |-- src
       |-- app.controller.ts
       |-- app.module.ts
       |-- metrics
           |-- metrics.controller.ts
           |-- metrics.service.ts
       |-- entities
           |-- metric.entity.ts
   |-- package.json
   |-- Dockerfile
   |-- tsconfig.json

---

### **API Design Example**:

1. **metrics.controller.ts** - Controller to handle the `GET /metrics` request.

```typescript
import { Controller, Get } from '@nestjs/common';
import { MetricsService } from './metrics.service';

@Controller('metrics')
export class MetricsController {
  constructor(private readonly metricsService: MetricsService) {}

  @Get()
  async getMetrics() {
    return await this.metricsService.getMetrics();
  }
}
```

2. **metrics.service.ts** - Service that returns mock container stats.

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class MetricsService {
  async getMetrics() {
    // Mock data for CPU, memory usage, and status
    return {
      cpu_usage: 50, // Mock data for CPU usage in percentage
      memory_usage: 30, // Mock data for Memory usage in percentage
      status: 'running',
    };
  }
}
```

3. **metric.entity.ts** - Entity representing the structure of the data stored in the database (PostgreSQL in this case). You may want to persist metrics data into a database.

```typescript
import { Entity, PrimaryGeneratedColumn, Column } from 'typeorm';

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
```

4. **app.module.ts** - NestJS module that registers the `MetricsController` and `MetricsService`.

```typescript
import { Module } from '@nestjs/common';
import { MetricsController } from './metrics/metrics.controller';
import { MetricsService } from './metrics/metrics.service';
import { TypeOrmModule } from '@nestjs/typeorm';
import { Metric } from './entities/metric.entity';

@Module({
  imports: [TypeOrmModule.forFeature([Metric])],
  controllers: [MetricsController],
  providers: [MetricsService],
})
export class AppModule {}
```

5. **app.controller.ts** - Basic controller for the app, if needed for general routing.

```typescript
import { Controller, Get } from '@nestjs/common';

@Controller()
export class AppController {
  @Get()
  getHello(): string {
    return 'Welcome to the DevOps Dashboard API!';
  }
}
```

---

### **API Response Example**:

1. **GET /metrics**:
When you call `GET /metrics`, the backend API will return mock metrics data.

Example Response:
```json
{
  "cpu_usage": 50,
  "memory_usage": 30,
  "status": "running"
}
```

2. **GET /services**:
Example of a service endpoint to get the status of services (mocked):
```json
[
  {
    "service_name": "backend",
    "status": "running",
    "uptime": "24h"
  },
  {
    "service_name": "frontend",
    "status": "running",
    "uptime": "24h"
  }
]
```

3. **GET /containers**:
If you're working with Docker or Kubernetes, this endpoint might look like:
```json
[
  {
    "container_id": "abcd1234",
    "name": "backend-container",
    "status": "running",
    "cpu_usage": 60,
    "memory_usage": 45
  },
  {
    "container_id": "efgh5678",
    "name": "frontend-container",
    "status": "running",
    "cpu_usage": 30,
    "memory_usage": 40
  }
]
```

4. **POST /containers/start** and **POST /containers/stop**:
These endpoints can be used to start and stop containers. For now, they would mock the behavior.

**Request Body (for starting a container)**:
```json
{
  "container_name": "backend-container"
}
```

**Response**:
```json
{
  "message": "Container backend-container started successfully!"
}
```

---

### **Dependencies**:

1. **NestJS** - Backend framework.
2. **TypeORM** - ORM to interact with the PostgreSQL database.
3. **PostgreSQL** - Used for storing metrics data.
4. **Axios** (optional) - For making HTTP requests to other services or container APIs (like Docker or Kubernetes).

---

### **Steps to Integrate with Docker/Kubernetes**:

1. **Docker Integration**: You can fetch container stats using Docker’s Remote API or the Docker SDK.
2. **Kubernetes Integration**: You can use Kubernetes API (via a client like `@kubernetes/client-node`) to fetch the status of pods and containers.

---

### Final Thoughts:
- Start by mocking the data to simulate metrics and container status.
- Once your API is ready, you can implement real-time metrics collection (using Docker or Kubernetes APIs).
- Ensure to handle authentication and security if you're exposing these endpoints publicly.
- You can add logging and monitoring for your API using tools like **Winston** or **Pino** for better observability.
