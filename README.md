# Novamind - Intelligent E-learning Platform

Novamind is an intelligent e-learning platform designed to enhance the learning experience through advanced technologies, real-time assessments, and adaptive learning pathways. Built with Angular for a dynamic frontend experience, Spring Boot for robust backend services, and Docker for seamless deployment, Novamind leverages cloud-based databases to ensure scalability and reliability.

## Table of Contents
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Microservices](#microservices)
- [Machine Learning Models](#machine-learning-models)
- [Database Management](#database-management)
- [Deployment](#deployment)
- [Getting Started](#getting-started)
- [Contributors](#contributors)
- [License](#license)

---

## Features
- **User Management**: Secure user registration, login, and profile management.
- **Personalized Learning Paths**: Customizable course recommendations based on learning behavior.
- **Real-Time Assessments**: Automated quizzes and grading mechanisms.
- **Advanced Reporting**: Detailed user reports with session tracking and learning analytics.
- **Sentiment Analysis for Reviews**: Emotional analysis of user reviews for deeper insights.
- **Student Failure Prediction**: Machine learning models to predict students at risk of failure.
- **Custom Email Notifications**: Personalized emails based on learning milestones and review analysis.

## Technology Stack
- **Frontend**: Angular
- **Backend**: Spring Boot
- **Machine Learning API**: Flask
- **Database**: Cloud-hosted (MySQL on Aiven)
- **Containerization**: Docker
- **Messaging and Queueing**: Kafka (if applicable)
- **Version Control**: Git

## Architecture
Novamind follows a microservices architecture where each major feature is encapsulated as an independent service. All services communicate securely via REST APIs, managed by a central API Gateway.

## Microservices
1. **User Service** - Handles user authentication, registration, and profile management.
2. **Review Service** - Manages user reviews and emotional sentiment analysis.
3. **Report Service** - Generates detailed reports for user activities, learning progress, and custom analytics.
4. **Prediction Service** - Uses Flask to serve machine learning models that predict student failure risk.
5. **Blog Service** - Manages user-created blog posts, allowing discussions and resource sharing.
6. **Reclamation Service** - Handles user complaints and reclamations to improve platform experience.
7. **Course Service** - Manages course creation, enrollment, and learning paths.
8. **Membership Service** - Manages subscription plans and user memberships.
9. **Certification Service** - Issues certifications upon course completion and skill verification.
10. **Notification Service** - Manages custom email notifications for course progress and platform updates.

Each service is designed to be loosely coupled and independently deployable for scalability and reliability.

## Machine Learning Models
Our predictive analytics are powered by:
- **K-Nearest Neighbors (KNN)** for personalized learning path suggestions.
- **Support Vector Machine (SVM)** for classifying at-risk students.
- **Logistic Regression** for evaluating conversion potential in pricing strategies.

These models are hosted on Flask and interfaced through REST APIs for seamless integration.

## Database Management
- **Cloud-Based Storage**: All data is securely stored in cloud-hosted MySQL databases managed by Aiven.
- **Data Replication & Backups**: Ensures reliability and high availability.

## Deployment
We leverage **Docker** for containerized deployments, allowing consistent environments across development, testing, and production. Services are orchestrated for seamless scaling and integration.

### Docker Compose Structure
- **Eureka Server**: Service discovery for microservices.
- **Keycloak**: Manages authentication and authorization across services.
- **User Service**: Hosted on port `8095` and registered with Eureka.
- **Course Service**: Built from `zitouniesra/Microservices-Esraa`, runs on `8088`.
- **Certification Service**: Hosted on `8089`, handles certification generation and storage.
- **Blog Service**: Manages blog interactions, available on `8086`.
- **Reclamation Service**: Handles reclamations and user complaints, available on `8087`.
- **Notification Service**: Manages email notifications and platform alerts.

## Getting Started
1. Clone the repository:
   ```bash
   git clone <repository-url>
   ```
2. Navigate to the project directory:
   ```bash
   cd novamind
   ```
3. Start Docker containers:
   ```bash
   docker-compose up
   ```
4. Access the platform at:
   ```
   http://localhost:4200
   ```

## Contributors
- **Haroun Trabelsi** - Machine Learning & Prediction Services
- **Zied Ammar** - Frontend Development
- **Olfa Hnena** - Backend Development
- **Esraa Zitouni** - Report Generation
- **Roua Badri** - Database Management
- **Wiem Rouissi** - Docker & Deployment

---

## License
MIT License
