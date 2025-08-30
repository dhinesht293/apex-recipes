# FundCentr - High-Level System Architecture

This document outlines the high-level system architecture for FundCentr, a privacy-first investment portfolio analysis application.

## 1. System Components and Interactions

The FundCentr system is designed as a modular, service-oriented architecture. The primary components are:

*   **Frontend (Web Application)**: A Single Page Application (SPA) built with React and Next.js. This is the user's entry point for interacting with FundCentr.
    *   **Responsibilities**: User interface, data entry forms, data visualization, and interaction with the backend API.
*   **Backend (API Gateway & Core Services)**: A set of RESTful services built with Java Spring Boot. This is the brain of the application.
    *   **API Gateway**: A single entry point for all client requests. It routes requests to the appropriate microservice, handles authentication, and can provide rate limiting.
    *   **Portfolio Analysis Service**: The core service responsible for all business logic related to portfolio analysis (diversification, overlap, risk, cost).
    *   **User & Portfolio Management Service**: Handles user data (though minimal and anonymized) and CRUD operations for user portfolios.
*   **Data Stores**:
    *   **PostgreSQL Database**: The primary relational database for storing user portfolio data.
    *   **Redis Cache**: An in-memory data store for caching frequently accessed data, such as market data or analysis results, to improve performance.
*   **External Services**:
    *   **Market Data Provider**: A third-party API (e.g., Alpha Vantage, IEX Cloud) to fetch real-time and historical market data for securities.

### Component Interaction (Text-based Diagram)

```
[User] <--> [Browser (React/Next.js Frontend)] <--> [API Gateway]
                                                     |
                      +------------------------------+------------------------------+
                      |                              |                              |
[User & Portfolio Mgmt Svc] <--> [PostgreSQL]   [Portfolio Analysis Svc] <--> [Redis Cache]
                                                     |
                                             [Market Data Provider]
```

**Interaction Patterns:**

*   **Client-Backend**: The frontend communicates with the backend via synchronous REST API calls over HTTPS.
*   **Internal Services**: Services will communicate with each other via REST APIs or a message queue (like RabbitMQ) for asynchronous tasks in the future. For the MVP, direct REST calls are sufficient.
*   **Data Access**: Services do not access each other's databases directly. They expose data through their APIs.

## 2. Data Flow Architecture

1.  **User Input**: The user manually enters their investment holdings (e.g., Ticker Symbol, quantity, purchase price) into the React frontend. No brokerage connections are made.
2.  **Data Submission**: The frontend sends this portfolio data as a JSON payload to the backend API Gateway.
3.  **Data Storage**: The API Gateway routes the request to the User & Portfolio Management Service, which validates and persists the portfolio data in the PostgreSQL database. A unique, non-identifiable ID is generated for the portfolio.
4.  **Analysis Request**: The user requests an analysis of their portfolio. The frontend sends the portfolio ID to the API Gateway.
5.  **Data Enrichment & Analysis**:
    *   The request is routed to the Portfolio Analysis Service.
    *   The service retrieves the portfolio from the User & Portfolio Management Service.
    *   It fetches the latest market data (prices, sector information, etc.) for the securities in the portfolio from the Market Data Provider. This data is cached in Redis to reduce latency on subsequent requests.
    *   The service performs the analysis: diversification checks, cost analysis, risk assessment, and identifies overlaps.
6.  **Response**: The analysis results and recommendations are sent back to the frontend, which then visualizes the information for the user.

## 3. Security Architecture

Security is paramount, especially given the privacy-first nature of the application.

*   **Data in Transit**: All communication between the client and the backend, and between internal services, will be encrypted using TLS 1.3.
*   **Data at Rest**: Portfolio data stored in PostgreSQL will be encrypted.
*   **Authentication & Authorization**:
    *   Since there are no traditional user accounts, we will use a session-based approach. When a user first enters data, the backend will generate a secure, httpOnly cookie containing a unique session identifier. This identifier will be used to retrieve the user's portfolio on subsequent visits. This avoids storing any PII.
    *   The API Gateway will be responsible for validating this session token for all requests that require access to portfolio data.
*   **Infrastructure Security**:
    *   The application will be deployed within a Virtual Private Cloud (VPC).
    *   Network access controls (security groups) will restrict communication between components to only what is necessary.
    *   Regular security patching of the operating system and dependencies.
*   **Input Validation**: All user input will be strictly validated on both the frontend and backend to prevent injection attacks (XSS, SQLi).

## 4. Deployment Architecture

A containerized deployment using Docker is proposed for consistency across environments.

*   **Containerization**: Each component (Frontend, Backend Services) will be packaged as a Docker container.
*   **Orchestration**: Kubernetes (or a simpler alternative like Docker Compose for the MVP) will be used to manage and scale the containers.
*   **Cloud Provider**: A major cloud provider like AWS, GCP, or Azure will be used for hosting.
*   **CI/CD**: A CI/CD pipeline (e.g., using GitHub Actions, Jenkins) will be set up to automate testing and deployment.
*   **Environment Isolation**: Separate environments for development, staging, and production will be maintained.

### Example AWS Deployment:

*   **Frontend**: Deployed to AWS S3 and served via CloudFront (CDN) for low latency.
*   **Backend Services**: Deployed on Amazon EKS (Elastic Kubernetes Service).
*   **Database**: Amazon RDS for PostgreSQL.
*   **Cache**: Amazon ElastiCache for Redis.
*   **Networking**: All components within a VPC.

## 5. Key Technology Choices and Rationale

| Technology        | Choice                  | Rationale                                                                                                                                                             |
| ----------------- | ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Frontend**      | React with Next.js      | Rich ecosystem, component-based architecture, and Next.js provides benefits like server-side rendering (good for a future landing page) and a great developer experience. |
| **Backend**       | Java Spring Boot        | Robust, mature framework with excellent support for building REST APIs. The strong typing and performance of the JVM make it suitable for financial calculations.        |
| **Primary DB**    | PostgreSQL              | Powerful, open-source relational database with strong support for complex queries and data integrity. Good for structured portfolio data.                               |
| **Caching**       | Redis                   | High-performance in-memory data store, perfect for caching market data and session information to reduce latency and load on the primary database.                      |
| **Deployment**    | Docker & Kubernetes     | Industry standard for containerization and orchestration. Provides scalability, resilience, and portability across different cloud providers.                           |

## Scalability and Performance Considerations

*   **Stateless Services**: Backend services will be designed to be stateless, allowing for horizontal scaling by simply adding more container instances.
*   **Caching**: Aggressive caching of market data and analysis results in Redis will be key to meeting the <10-second response time requirement.
*   **Asynchronous Processing**: For future, more complex analyses (Phase 2/3), we can introduce a message queue to process these tasks asynchronously, preventing the user from waiting for a long-running HTTP request to complete.
*   **Database Scaling**: PostgreSQL can be scaled vertically (more powerful instance) or horizontally (read replicas) if needed.
*   **CDN for Frontend**: Using a CDN like CloudFront will ensure the frontend assets are delivered quickly to users globally.

This architecture provides a solid foundation for the FundCentr MVP while being flexible enough to accommodate future growth and features. It prioritizes privacy, security, and performance as core tenants of the design.
