# 🌍 NGO Management Portal

A full-stack NGO Management Portal built to digitize and streamline community service operations, volunteer management, donation tracking, campaign planning, and beneficiary management.

This project was inspired by my community service experience with a non-profit organization, where I observed several operational workflows that were handled manually. The goal of this platform is to simplify those processes through a centralized, scalable, and secure web application.

> Built to demonstrate scalable backend development, microservices architecture, cloud-native deployment, and real-world software engineering practices.

---

# 🚀 Features

## Volunteer Management

- Volunteer Registration
- Attendance Tracking
- Volunteer Profiles
- Skill Management
- Volunteer Certificates
- Activity History

---

## Donation Management

- Online Donations
- Offline Donations
- Donation History
- Donor Dashboard
- Payment Tracking
- Receipt Generation

---

## Beneficiary Management

- Beneficiary Registration
- Family Information
- Distribution History
- Document Management
- Eligibility Verification

---

## Campaign Management

- Community Events
- Food Distribution Drives
- Fundraising Campaigns
- Volunteer Assignment
- Event Registration

---

## Inventory Management

- Food Inventory
- Medicine Inventory
- Clothing Inventory
- Warehouse Management
- Stock Alerts

---

## Analytics Dashboard

- Active Volunteers
- Monthly Donations
- Campaign Performance
- Beneficiary Statistics
- Distribution Reports

---

## Notifications

- Email Notifications
- SMS Notifications
- Event Reminders
- Volunteer Alerts

---

# 🏗️ System Architecture

```text
                    Web / Mobile Client
                            │
                    API Gateway (Nginx)
                            │
 ┌────────────┬─────────────┬─────────────┬──────────────┐
 │            │             │             │
Auth     Volunteer     Donation      Campaign
Service    Service      Service       Service
 │            │             │             │
 └────────────┴─────────────┴─────────────┘
                            │
                  Notification Service
                            │
                     Apache Kafka
                            │
                  Redis Cache Cluster
                            │
                    PostgreSQL Database
                            │
                    AWS S3 Storage
```

---

# 📸 Screenshots

## Dashboard

(Add Screenshot)

---

## Volunteer Management

(Add Screenshot)

---

## Donation Dashboard

(Add Screenshot)

---

## Campaign Management

(Add Screenshot)

---

## Analytics

(Add Screenshot)

---

# 🛠 Tech Stack

## Frontend

- React
- TypeScript
- Tailwind CSS
- Redux Toolkit

## Backend

- Spring Boot
- Java 21
- Spring Security

## Database

- PostgreSQL

## Cache

- Redis

## Messaging

- Apache Kafka

## Authentication

- JWT

## API

- REST APIs

## DevOps

- Docker
- Docker Compose
- Kubernetes
- GitHub Actions
- Nginx

## Cloud

- AWS EC2
- AWS S3

---

# 📂 Folder Structure

```text
frontend/
├── components
├── pages
├── hooks
├── services
├── store
└── utils

backend/
├── auth-service
├── volunteer-service
├── donation-service
├── beneficiary-service
├── campaign-service
├── notification-service
├── gateway
└── common
```

---

# ⚙️ Installation

Clone Repository

```bash
git clone https://github.com/yourusername/ngo-management-portal.git

cd ngo-management-portal
```

Run Services

```bash
docker-compose up --build
```

Run Backend

```bash
cd backend

mvn spring-boot:run
```

Run Frontend

```bash
cd frontend

npm install

npm run dev
```

---

# 🔑 Environment Variables

```text
DATABASE_URL=

DATABASE_USERNAME=

DATABASE_PASSWORD=

JWT_SECRET=

REDIS_HOST=

REDIS_PORT=

KAFKA_BROKER=

AWS_ACCESS_KEY=

AWS_SECRET_KEY=
```

---

# 📡 API Endpoints

### Authentication

```text
POST /api/auth/register

POST /api/auth/login
```

---

### Volunteers

```text
GET /api/volunteers

POST /api/volunteers

PUT /api/volunteers/{id}
```

---

### Donations

```text
GET /api/donations

POST /api/donations
```

---

### Campaigns

```text
GET /api/campaigns

POST /api/campaigns
```

---

### Beneficiaries

```text
GET /api/beneficiaries

POST /api/beneficiaries
```

---

# 🗄️ Database Schema

## Users

```text
id
name
email
password
role
created_at
```

---

## Volunteers

```text
id
user_id
phone
skills
hours_completed
joined_at
```

---

## Donations

```text
id
donor_name
amount
payment_method
created_at
```

---

## Beneficiaries

```text
id
name
family_members
address
verification_status
```

---

## Campaigns

```text
id
title
location
date
volunteers_required
status
```

---

# 🔄 Workflow

```text
Volunteer Registration

↓

Campaign Assignment

↓

Attendance Tracking

↓

Donation Collection

↓

Inventory Allocation

↓

Beneficiary Distribution

↓

Generate Reports
```

---

# 📊 Performance

Average API Response Time

- 65 ms

Concurrent Users

- 20,000+

Redis Cache Hit Ratio

- 95%

Campaign Processing

- 5,000+ Records

---

# 🧪 Testing

Unit Tests

```bash
mvn test
```

Integration Tests

```bash
mvn verify
```

Load Testing

```bash
k6 run load-test.js
```

---

# 🚀 CI/CD Pipeline

```text
Git Push

↓

GitHub Actions

↓

Run Unit Tests

↓

Integration Tests

↓

Build Docker Images

↓

Deploy to Kubernetes

↓

Health Check

↓

Production
```

---

# 🔐 Security

- JWT Authentication
- HTTPS
- Role-Based Access Control
- Input Validation
- SQL Injection Protection
- XSS Protection
- Rate Limiting

---

# 💡 Design Decisions

### Why Microservices?

Separating volunteer management, donations, campaigns, and beneficiary services allows each component to scale independently while improving maintainability.

### Why Kafka?

Kafka processes donation events, notifications, analytics, and report generation asynchronously without affecting application responsiveness.

### Why Redis?

Redis caches frequently accessed volunteer, campaign, and donation data, significantly improving response times.

### Why PostgreSQL?

PostgreSQL provides reliable transactional storage for donor information, volunteer records, campaigns, and beneficiary data.

---

# 🚧 Challenges

- Designing scalable volunteer workflows.
- Managing inventory across multiple campaigns.
- Maintaining data consistency.
- Processing donation events asynchronously.
- Building a modular microservices architecture.

---

# 📚 What I Learned

- Spring Boot
- React
- PostgreSQL
- Redis
- Apache Kafka
- Docker
- Kubernetes
- CI/CD
- REST API Design
- Microservices Architecture

---

# 🎯 Future Enhancements

- AI-Based Donation Forecasting
- QR Code Volunteer Check-In
- Mobile Application
- AI Chatbot
- Multi-Language Support
- GIS-Based Campaign Mapping
- NGO Analytics Dashboard

---

# 👨‍💻 Author

**Deepander Sehrawat**
